---
id: "3.6"
title: "Przegląd: Drift"
difficulty: "intermediate"
section: "03-sqlite"
prerequisites:
  - "Współbieżność i wydajność"
---

# 3.6 Przegląd: Drift *(opcjonalny)*

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Współbieżność i wydajność](05-wydajnosc.md)
- **Cele nauki:**
  1. Wiedzieć, czym Drift różni się od czystego SQL-a w `package:sqlite3`
  2. Zobaczyć definicję tabel, zapytania i złączenia w Drift na działającym przykładzie
  3. Znać pułapki: daty, generacja kodu, ukryte zapytania
  4. Umieć zdecydować, kiedy biblioteka z typowanymi zapytaniami się opłaca

Ten moduł jest opcjonalny: tablica zadań zostaje przy czystym SQL-u. Przykład to osobny projekt, który możesz zbudować obok.

---

## 1. Przykład

W modułach 3.1–3.5 cały dostęp do bazy to napisy SQL i ręczne mapowanie wierszy: `row['done'] == 1`, `dateFromJson(row['updated_at'])`. Działa, ale literówkę w nazwie kolumny albo zły typ parametru zobaczysz dopiero w działaniu, w najlepszym razie w teście. Drift to popularna w ekosystemie Darta biblioteka, która przenosi te błędy na etap kompilacji: schemat opisujesz klasami Darta, a generator tworzy z nich typowane zapytania i klasy danych.

Żeby ocenić, ile to daje i ile kosztuje, zbudujemy mały osobny projekt `drift_demo`: uproszczone projekty i zadania jak w tablicy zadań, kilka zapytań i jedno złączenie. Potem pułapka z datami (sekcja 2) i odpowiedź na pytanie, kiedy Drift się opłaca (sekcja 3).

```bash
dart create -t console drift_demo && cd drift_demo
dart pub add drift
dart pub add dev:drift_dev dev:build_runner
```

Tabele definiuje się jako klasy z getterami kolumn. Zapytania pisze się metodami, a nie napisami. Plik `database.dart` zawiera:

- **tabele** `Projects` i `Tasks`: każdy getter to kolumna z typem i ograniczeniami (`autoIncrement`, `withLength`, `references` z kaskadą, `withDefault`, `nullable`),
- **klasę bazy** `AppDatabase` z adnotacją `@DriftDatabase`, która dziedziczy po generowanej klasie `_$AppDatabase`, oraz konstruktor bazy w pamięci,
- **dwa zapytania**: `openTasks` (filtr i sortowanie) i `taskCounts` (złączenie z grupowaniem).

```dart nocheck
// Plik: drift_demo/lib/database.dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';

part 'database.g.dart';

class Projects extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text().withLength(min: 1, max: 100)();
}

class Tasks extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get projectId =>
      integer().references(Projects, #id, onDelete: KeyAction.cascade)();
  TextColumn get title => text()();
  BoolColumn get done => boolean().withDefault(const Constant(false))();
  DateTimeColumn get due => dateTime().nullable()();
}

@DriftDatabase(tables: [Projects, Tasks])
class AppDatabase extends _$AppDatabase {
  AppDatabase(super.executor);

  AppDatabase.inMemory() : this(NativeDatabase.memory());

  @override
  int get schemaVersion => 1;

  /// Otwarte zadania projektu, posortowane po terminie.
  Future<List<Task>> openTasks(int projectId) =>
      (select(tasks)
            ..where((t) => t.projectId.equals(projectId) & t.done.not())
            ..orderBy([(t) => OrderingTerm(expression: t.due)]))
          .get();

  /// Liczba zadań w każdym projekcie: złączenie i grupowanie.
  Future<Map<String, int>> taskCounts() async {
    final count = tasks.id.count();
    final join = leftOuterJoin(tasks, tasks.projectId.equalsExp(projects.id));
    final query = select(projects).join([join])
      ..addColumns([count])
      ..groupBy([projects.id]);
    return {
      for (final row in await query.get())
        row.readTable(projects).name: row.read(count)!,
    };
  }
}
```

Plik `database.g.dart` (wskazany przez `part`) generuje `build_runner`. U mnie ma ponad 1100 linii: klasy danych `Project` i `Task`, „companiony” do wstawiania i zmian, mapowanie wierszy, tworzenie tabel.

```yaml
# Plik: drift_demo/build.yaml
targets:
  $default:
    builders:
      drift_dev:
        options:
          store_date_time_values_as_text: true
```

```bash
dart run build_runner build
```

Pierwsze uruchomienie trwało u mnie około 15 sekund, kolejne poniżej sekundy. W trakcie pracy wygodniej uruchomić `dart run build_runner watch`, które generuje kod po każdej zmianie.

Program korzysta z wygenerowanych klas: wstawia dwa projekty i trzy zadania (jedno z terminem, jedno zrobione), wypisuje otwarte zadania projektu „Dom” i liczbę zadań w projektach, a na koniec próbuje wstawić projekt z pustą nazwą, żeby pokazać walidację. Omówienie jest pod wynikiem:

```dart nocheck
// Plik: drift_demo/bin/drift_demo.dart
import 'package:drift/drift.dart';
import 'package:drift_demo/database.dart';

Future<void> main() async {
  final db = AppDatabase.inMemory();

  final dom = await db
      .into(db.projects)
      .insertReturning(ProjectsCompanion.insert(name: 'Dom'));
  await db.into(db.projects).insert(ProjectsCompanion.insert(name: 'Praca'));

  await db.batch((batch) {
    batch.insertAll(db.tasks, [
      TasksCompanion.insert(projectId: dom.id, title: 'Mleko'),
      TasksCompanion.insert(
        projectId: dom.id,
        title: 'Rachunki',
        due: Value(DateTime.utc(2026, 12, 10)),
      ),
      TasksCompanion.insert(
        projectId: dom.id,
        title: 'Prezenty',
        done: const Value(true),
      ),
    ]);
  });

  for (final task in await db.openTasks(dom.id)) {
    print('${task.id}: ${task.title} done=${task.done} due=${task.due}');
  }
  print(await db.taskCounts());

  // Błędy typów wychodzą w czasie kompilacji, nie w działaniu:
  // db.tasks.done.equals('tak'); // ❌ The argument type 'String' can't be
  //                              // assigned to the parameter type 'bool'.

  try {
    await db.into(db.projects).insert(ProjectsCompanion.insert(name: ''));
  } on InvalidDataException catch (e) {
    print('walidacja: ${e.message.split('\n').first}');
  }
  await db.close();
}
```

```bash
dart run bin/drift_demo.dart
```

```
1: Mleko done=false due=null
2: Rachunki done=false due=2026-12-10 00:00:00.000Z
{Dom: 3, Praca: 0}
walidacja: Sorry, ProjectsCompanion(id: Value.absent(), name: Value()) cannot be used for that because:
```

Co tu widać:

- **Typowane zapytania.** `t.projectId.equals(projectId) & t.done.not()` to kod Darta: literówka w nazwie kolumny albo porównanie `bool` z napisem (`db.tasks.done.equals('tak')`) to błąd kompilacji: `The argument type 'String' can't be assigned to the parameter type 'bool'`.
- **Companiony.** `TasksCompanion.insert(...)` wymaga pól obowiązkowych, a opcjonalne przyjmuje jako `Value(...)`. `Value.absent()` oznacza „nie podano”, czyli ta sama różnica między brakiem a `null`, którą w module 2.2 robił rekord `({T? value})?`.
- **Walidacja długości** (`withLength`) działa w Darcie, przed wysłaniem zapytania, i rzuca `InvalidDataException`.
- **Kolejność `NULL`.** „Mleko” bez terminu jest pierwsze: przy sortowaniu rosnącym SQLite stawia `NULL` przed wartościami. Jeśli ma być inaczej, `OrderingTerm` ma parametr `nulls: NullsOrder.last`.

## 2. Pułapka: daty

Bez pliku `build.yaml` Drift zapisuje daty jako liczby (czas uniksowy) i przy odczycie zwraca je jako czas **lokalny**. Ten sam program bez `build.yaml` wypisał u mnie (strefa Europe/Warsaw):

```
2: Rachunki done=false due=2026-12-10 01:00:00.000
```

To ten sam moment w czasie, ale `DateTime` straciło informację o UTC. Porównanie z datą z API przez `==` zwróci `false`, a `toIso8601String()` wyśle datę bez `Z` (moduł 2.2). Opcja `store_date_time_values_as_text: true` zapisuje daty jako tekst ISO 8601 i zachowuje UTC. W nowym projekcie warto ją włączyć od pierwszego dnia, bo późniejsza zmiana wymaga migracji danych.

## 3. Kiedy Drift?

**Za Driftem:**

- Wiele tabel i zapytań, gdzie typowanie oszczędza realne błędy.
- Aplikacja Flutter z lokalną bazą: `watch()` zamienia zapytanie w strumień, który odświeża widok po każdej zmianie danych. To najmocniejsza strona Drifta i główny powód jego popularności po stronie klienta, np. przy synchronizacji offline (moduł 6.2).
- Zespół, który woli kod Darta niż SQL.

**Za czystym SQL-em:**

- Mały schemat (tablica zadań ma kilka tabel).
- Funkcje SQLite, których warstwa abstrakcji nie wspiera albo wspiera gorzej: FTS5 z własnymi triggerami, indeksy częściowe, `RETURNING` z warunkiem wersji.
- Pełna kontrola nad tym, jakie zapytanie trafia do bazy, co ułatwia czytanie planów (moduł 3.5).
- Brak `build_runner` w każdym pakiecie, który zmienia schemat.

Drift pozwala też pisać zapytania w czystym SQL-u w plikach `.drift` i generuje dla nich typowane metody. To dobry środek, gdy chcesz SQL-a, ale z typami.

**Pułapka:** abstrakcja ukrywa liczbę zapytań. Pętla po projektach z osobnym `select(tasks)` dla każdego to wzorzec „N+1 zapytań”, łatwy do przeoczenia w kodzie Darta i oczywisty w SQL-u. W SQLite pojedyncze zapytania są tanie (moduł 3.1), ale po przejściu na bazę sieciową jak PostgreSQL każde zapytanie to podróż przez sieć. `taskCounts` w przykładzie robi to dobrze: jedno złączenie z grupowaniem.

---

## Ściągawka

| | `package:sqlite3` (czysty SQL) | Drift |
|-|-------------------------------|-------|
| Zapytania | napisy SQL, wyniki jako `Row` (mapa `Object?`) | typowany kod Darta albo SQL sprawdzany przy generacji |
| Błąd w nazwie kolumny | wyjątek w działaniu | błąd kompilacji |
| Mapowanie na modele | ręczne | generowane klasy danych |
| Migracje | własne (moduł 3.2) | `schemaVersion` + `MigrationStrategy`, narzędzia do testowania migracji |
| Strumienie zmian | brak | `watch()`: zapytanie jako `Stream`, odświeżane po zmianach |
| Koszt | zero zależności | `build_runner`, generowany kod, nauka API |
| Daty | jak zapiszesz | domyślnie liczby i czas **lokalny**; opcja `store_date_time_values_as_text` |

## Podsumowanie

- Drift generuje typowane klasy i zapytania z definicji tabel w Darcie. Błędy nazw i typów wychodzą przy kompilacji.
- Kosztem jest `build_runner`, generowany kod i warstwa abstrakcji nad SQL-em.
- Domyślnie daty są liczbami i wracają jako czas lokalny. `store_date_time_values_as_text: true` zachowuje UTC.
- Najmocniejsza strona Drifta to `watch()` w aplikacjach Flutter. Na serwerze z małym schematem czysty SQL jest prostszy.

---

## Ćwiczenia

### Ćwiczenie 1: Zapytanie na żywo (Zadanie)

W projekcie `drift_demo` dopisz metodę `Stream<List<Task>> watchOpenTasks(int projectId)` (`.watch()` zamiast `.get()`). W `main` zasubskrybuj strumień, wypisuj liczbę otwartych zadań przy każdej zmianie, a potem dodaj zadanie i oznacz jedno jako zrobione. Ile razy strumień wyemituje wartość?

<details><summary>Wskazówki</summary>

Strumień emituje bieżący wynik od razu po subskrypcji, a potem po każdej zmianie w tabeli `tasks`, także takiej, która nie zmienia wyniku (Drift śledzi tabele, a nie wiersze). Między zmianami trzeba oddać sterowanie (`await Future.delayed(Duration.zero)`), bo Drift wysyła powiadomienia asynchronicznie. Ten mechanizm we Flutterze zasila `StreamBuilder`: widok listy odświeża się sam po każdej zmianie w lokalnej bazie.

</details>

### Ćwiczenie 2: Przepisz repozytorium (Zadanie, na dłużej)

Przepisz `SqliteRepository` tablicy zadań na Drift w osobnej gałęzi i uruchom na nim testy kontraktowe z modułu 3.3. Które testy wymagały zmian w repozytorium, a które w schemacie? Jak potraktujesz FTS5 i warunek wersji w `UPDATE`?

<details><summary>Wskazówki</summary>

Testy kontraktowe są tu najcenniejsze: mówią, czy nowa implementacja zachowuje się tak samo. FTS5 da się zdefiniować w pliku `.drift` (`CREATE VIRTUAL TABLE ... USING fts5`), a triggery przenieść do migracji. Warunek wersji to `update(tasks)..where((t) => t.id.equals(id) & t.version.equals(expected))` i sprawdzenie liczby zmienionych wierszy. `RETURNING` Drift obsługuje przez `writeReturning`. Daty z opcją `store_date_time_values_as_text` są zgodne z formatem, który zapisuje obecne repozytorium, więc istniejące bazy dałoby się otworzyć bez migracji danych, pod warunkiem identycznych nazw tabel i kolumn.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Współbieżność i wydajność](05-wydajnosc.md) · **Następny moduł:** [TLS: szyfrowanie transportu](../04-security/01-tls.md) · [Spis treści](../README.md)
