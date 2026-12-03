---
id: "3.2"
title: "Schemat i migracje"
difficulty: "intermediate"
section: "03-sqlite"
prerequisites:
  - "package:sqlite3"
---

# 3.2 Schemat i migracje

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [package:sqlite3](01-sqlite3.md)
- **Cele nauki:**
  1. Zaprojektować schemat tablicy zadań z kluczami obcymi i ograniczeniami `CHECK`
  2. Zmieniać schemat działającej bazy migracjami numerowanymi przez `PRAGMA user_version`
  3. Wykonywać każdy krok migracji atomowo, razem z numerem wersji
  4. Bezpiecznie przebudowywać tabele, czego SQLite nie potrafi zrobić przez `ALTER TABLE`, bez uruchamiania kaskadowego usuwania

---

## 1. Schemat tablicy zadań

W module 3.1 baza miała jedną tabelę tworzoną w przykładzie od ręki. Serwer potrzebuje czegoś więcej: schematu, który odwzorowuje projekty i zadania z modułu 2.2 i sam pilnuje podstawowych reguł. Do tego dochodzi problem, który pojawia się dopiero po pierwszym wdrożeniu: baza ma już dane, a schemat musi się dalej zmieniać. Ten moduł rozwiązuje oba.

Zaczynamy od schematu w czystym SQL-u. Dwie tabele, `projects` i `tasks`, połączone kluczem obcym:

```sql
CREATE TABLE projects (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL CHECK (length(trim(name)) > 0),
  created_at TEXT NOT NULL
) STRICT;

CREATE TABLE tasks (
  id INTEGER PRIMARY KEY,
  project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
  title TEXT NOT NULL CHECK (length(trim(title)) > 0),
  done INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
  due TEXT,
  version INTEGER NOT NULL DEFAULT 1,
  updated_at TEXT NOT NULL
) STRICT;
```

Decyzje projektowe:

- **`INTEGER PRIMARY KEY`** to w SQLite alias wewnętrznego identyfikatora wiersza: najszybszy możliwy klucz, nadawany automatycznie.
- **`REFERENCES projects (id) ON DELETE CASCADE`**: zadanie nie może wskazywać nieistniejącego projektu, a usunięcie projektu usuwa jego zadania. Działa tylko z `PRAGMA foreign_keys = ON` (moduł 3.1).
- **`CHECK`** powtarza najważniejsze reguły walidacji (niepusty tytuł, `done` równe 0 albo 1). Walidacja w kodzie (moduł 2.3) daje użytkownikowi czytelne błędy, a `CHECK` chroni dane przed błędem w kodzie, ręczną poprawką przez CLI `sqlite3` czy przyszłym skryptem importującym. Pełną regułę (np. limit 200 znaków liczony w punktach kodowych) zostawiamy w kodzie, a w bazie bronimy tylko podstawowych niezmienników.
- **Nazwy kolumn w `snake_case`**, czyli konwencja SQL. Zamianę na `projectId` i `updatedAt` z JSON-a robi repozytorium (moduł 3.3).

Kolumna `version` na razie tylko czeka: przyda się w module 3.4 do wykrywania równoczesnych edycji.

### Co zbudujemy

1. **Schemat** (sekcja 1): tabele projektów i zadań, powyżej.
2. **Mechanizm migracji** (sekcja 2): plik `migrations.dart` z listą kroków schematu i funkcją `migrate`, która doprowadza bazę do najnowszej wersji. Przy okazji poznasz pułapkę przebudowy tabel, przez którą `migrate` wyłącza klucze obce.
3. **Testy migracji** (sekcja 3): każda zasada z sekcji 2 dostaje test.

Do serwera migracje podłączymy w module 3.3.

## 2. Migracje

Schemat się zmienia: dojdą indeksy i wyszukiwanie (moduł 3.5), użytkownicy (4.2), członkostwo w projektach (4.5). Baza w produkcji ma dane, więc nie można jej usunąć i stworzyć od nowa. Zmiany wprowadza się **migracjami**: ponumerowanymi krokami, z których każdy przeprowadza schemat z wersji `n` do `n + 1`.

Numer bieżącej wersji SQLite przechowuje w nagłówku pliku bazy: `PRAGMA user_version`, w `package:sqlite3` dostępny jako `db.userVersion`. Nowa baza ma wersję `0`. Program przy starcie porównuje ją z liczbą znanych kroków i wykonuje brakujące.

Plik `migrations.dart` ma dwie części:

- **listę `migrations`**: kroki schematu jako napisy SQL; na razie jeden, z tabelami z sekcji 1,
- **funkcję `migrate`**: odczytuje bieżącą wersję, wykonuje brakujące kroki, każdy w osobnej transakcji, i zwraca numery wykonanych kroków.

Dwa elementy `migrate` mogą na pierwszy rzut oka dziwić: wyłączanie kluczy obcych na czas migracji i `PRAGMA foreign_key_check` przed `COMMIT`. Oba wyjaśnia pułapka pod zasadami.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/migrations.dart
import 'package:sqlite3/sqlite3.dart';

/// Kolejne kroki schematu bazy. Krok o indeksie `i` prowadzi do wersji
/// `i + 1`. Raz wdrożonego kroku NIGDY się nie zmienia: zmiany schematu
/// to zawsze nowy krok dopisany na końcu.
const migrations = <String>[
  // 1: projekty i zadania
  '''
  CREATE TABLE projects (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    created_at TEXT NOT NULL
  ) STRICT;

  CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
    title TEXT NOT NULL CHECK (length(trim(title)) > 0),
    done INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
    due TEXT,
    version INTEGER NOT NULL DEFAULT 1,
    updated_at TEXT NOT NULL
  ) STRICT;
  ''',
];

/// Doprowadza schemat do najnowszej wersji i zwraca numery wykonanych
/// kroków. Każdy krok to osobna transakcja: albo wykona się w całości
/// razem ze zmianą `user_version`, albo wcale.
///
/// Na czas migracji klucze obce są wyłączone. Przy włączonych kluczach
/// przebudowa tabeli nadrzędnej (`DROP TABLE projects`) uruchomiłaby
/// kaskadę `ON DELETE CASCADE` i usunęła wszystkie zadania. Spójność
/// sprawdza `PRAGMA foreign_key_check` przed zatwierdzeniem kroku.
List<int> migrate(Database db, {List<String> steps = migrations}) {
  final current = db.userVersion;
  if (current > steps.length) {
    throw StateError(
      'Baza ma schemat w wersji $current, a program zna tylko '
      '${steps.length}. Czy uruchamiasz starszą wersję serwera?',
    );
  }
  final applied = <int>[];
  // PRAGMA foreign_keys nie działa wewnątrz transakcji.
  db.execute('PRAGMA foreign_keys = OFF');
  try {
    for (var version = current + 1; version <= steps.length; version++) {
      db.execute('BEGIN IMMEDIATE');
      try {
        db.execute(steps[version - 1]);
        final violations = db.select('PRAGMA foreign_key_check');
        if (violations.isNotEmpty) {
          throw StateError('Krok $version narusza klucze obce: $violations');
        }
        db.userVersion = version;
        db.execute('COMMIT');
      } catch (_) {
        db.execute('ROLLBACK');
        rethrow;
      }
      applied.add(version);
    }
  } finally {
    db.execute('PRAGMA foreign_keys = ON');
  }
  return applied;
}
```

Najważniejsze zasady:

1. **Kroków nie zmienia się po wdrożeniu.** Baza produkcyjna w wersji 1 nigdy nie wykona kroku 1 ponownie, więc zmiana w nim trafiłaby tylko do nowych baz (twojej lokalnej, testowej). Schematy rozjechałyby się po cichu. Zmiana to zawsze nowy krok na końcu listy.
2. **Każdy krok atomowo, razem z wersją.** `user_version` jest zapisywane w tej samej transakcji co zmiany schematu i cofa się razem z nimi. Krok, który wywróci się w połowie, nie zostawi bazy w stanie „trochę wersja 1, trochę 2”.
3. **Baza nowsza niż program to błąd.** Po wycofaniu wdrożenia do starszej wersji serwera stary kod mógłby pisać do bazy w schemacie, którego nie rozumie. Lepiej odmówić startu z czytelnym komunikatem.
4. **`BEGIN IMMEDIATE`** od razu rezerwuje prawo zapisu (moduł 3.3). Dwa procesy uruchamiające migracje jednocześnie nie wykonają tego samego kroku dwa razy.

### Pułapka: przebudowa tabeli a kaskada

`ALTER TABLE` w SQLite umie dodać, usunąć i zmienić nazwę kolumny, ale nie umie zmienić typu kolumny, dodać ograniczenia `CHECK` do istniejącej kolumny ani zmienić klucza obcego. Wtedy tabelę się **przebudowuje**: tworzy nową, kopiuje dane, usuwa starą i zmienia nazwę nowej.

Przy tabeli **nadrzędnej** czeka tu pułapka. `DROP TABLE projects` przy włączonych kluczach obcych to dla SQLite usunięcie wszystkich projektów, więc `ON DELETE CASCADE` usuwa wszystkie zadania:

```dart
import 'package:sqlite3/sqlite3.dart';

const przebudowa = '''
  CREATE TABLE projects_new (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    archived INTEGER NOT NULL DEFAULT 0
  ) STRICT;
  INSERT INTO projects_new (id, name) SELECT id, name FROM projects;
  DROP TABLE projects;
  ALTER TABLE projects_new RENAME TO projects;
''';

void main() {
  for (final kluczeObce in ['ON', 'OFF']) {
    final db = sqlite3.openInMemory()
      ..execute('PRAGMA foreign_keys = $kluczeObce')
      ..execute('''
        CREATE TABLE projects (id INTEGER PRIMARY KEY, name TEXT NOT NULL) STRICT;
        CREATE TABLE tasks (
          id INTEGER PRIMARY KEY,
          project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE
        ) STRICT;
        INSERT INTO projects VALUES (1, 'Dom');
        INSERT INTO tasks (project_id) VALUES (1), (1), (1);
      ''');

    db.execute('BEGIN IMMEDIATE');
    db.execute(przebudowa);
    db.execute('COMMIT');

    final zadania = db.select('SELECT count(*) AS n FROM tasks').single['n'];
    print(
      'foreign_keys = $kluczeObce: zadań po przebudowie projektów: $zadania',
    );
    db.close();
  }
}
// Oczekiwane wyjście:
// foreign_keys = ON: zadań po przebudowie projektów: 0
// foreign_keys = OFF: zadań po przebudowie projektów: 3
```

Dlatego `migrate` wyłącza klucze obce na czas migracji. Musi to zrobić **przed** transakcją, bo wewnątrz transakcji `PRAGMA foreign_keys` jest ignorowane. Przed każdym `COMMIT` sprawdza spójność przez `PRAGMA foreign_key_check`, które zwraca listę wierszy wskazujących nieistniejące rekordy. To procedura zalecana w dokumentacji SQLite.

## 3. Testy migracji

Migracje wykonują się w produkcji raz, na prawdziwych danych, więc błąd w nich jest drogi. Testy sprawdzają po kolei każdą zasadę z sekcji 2 na bazie w pamięci:

| Test | Sprawdza |
|------|----------|
| pusta baza dostaje wszystkie kroki; ponowne uruchomienie niczego nie robi | podstawowe działanie `user_version` |
| nieudany krok cofa się razem z wersją | zasadę 2: atomowość kroku |
| baza nowsza niż program to błąd | zasadę 3 |
| usunięcie projektu usuwa jego zadania; ograniczenia `CHECK` | schemat z sekcji 1 |
| przebudowa tabeli nadrzędnej nie uruchamia kaskady; krok naruszający klucze obce jest cofany | pułapkę z sekcji 2 |

Jak testy podstawiają własne kroki, wyjaśniamy pod kodem.

```dart nocheck
// Plik: packages/taskboard_server/test/migrations_test.dart
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/data/database.dart';
import 'package:taskboard_server/src/data/migrations.dart';
import 'package:test/test.dart';

void main() {
  late Database db;

  setUp(() => db = openDatabase(':memory:'));
  tearDown(() => db.close());

  test('pusta baza dostaje wszystkie kroki', () {
    expect(migrate(db), [for (var v = 1; v <= migrations.length; v++) v]);
    expect(db.userVersion, migrations.length);
  });

  test('ponowne uruchomienie niczego nie robi', () {
    migrate(db);
    expect(migrate(db), isEmpty);
  });

  test('nieudany krok cofa się razem z wersją', () {
    final steps = [
      'CREATE TABLE a (x INTEGER) STRICT',
      'CREATE TABLE b (y INTEGER) STRICT; CREATE TABLE a (z INTEGER) STRICT',
    ];
    expect(() => migrate(db, steps: steps), throwsA(isA<SqliteException>()));
    expect(db.userVersion, 1);
    final tables = db.select(
      "SELECT name FROM sqlite_schema WHERE type = 'table'",
    );
    expect([for (final t in tables) t['name']], ['a']); // tabeli b nie ma
  });

  test('baza nowsza niż program to błąd', () {
    db.userVersion = migrations.length + 1;
    expect(() => migrate(db), throwsStateError);
  });

  test('usunięcie projektu usuwa jego zadania', () {
    migrate(db);
    db.execute('''
      INSERT INTO projects (id, name, created_at) VALUES (1, 'Dom', 'x');
      INSERT INTO tasks (project_id, title, updated_at) VALUES (1, 'Mleko', 'x');
      DELETE FROM projects WHERE id = 1;
    ''');
    expect(db.select('SELECT count(*) AS n FROM tasks').single['n'], 0);
  });

  test('ograniczenia CHECK chronią dane niezależnie od kodu', () {
    migrate(db);
    db.execute(
      "INSERT INTO projects (id, name, created_at) VALUES (1, 'Dom', 'x')",
    );
    expect(
      () => db.execute(
        "INSERT INTO tasks (project_id, title, updated_at) VALUES (1, '  ', 'x')",
      ),
      throwsA(isA<SqliteException>()),
    );
    expect(
      () => db.execute(
        "INSERT INTO tasks (project_id, title, updated_at) VALUES (2, 'x', 'x')",
      ),
      throwsA(isA<SqliteException>()), // nie ma projektu 2
    );
  });

  test('przebudowa tabeli nadrzędnej nie uruchamia kaskady', () {
    final steps = [
      migrations.first,
      '''
      CREATE TABLE projects_new (
        id INTEGER PRIMARY KEY,
        name TEXT NOT NULL,
        created_at TEXT NOT NULL,
        archived INTEGER NOT NULL DEFAULT 0
      ) STRICT;
      INSERT INTO projects_new (id, name, created_at)
        SELECT id, name, created_at FROM projects;
      DROP TABLE projects;
      ALTER TABLE projects_new RENAME TO projects;
      ''',
    ];
    migrate(db, steps: steps.sublist(0, 1));
    db.execute('''
      INSERT INTO projects (id, name, created_at) VALUES (1, 'Dom', 'x');
      INSERT INTO tasks (project_id, title, updated_at) VALUES (1, 'Mleko', 'x');
    ''');
    migrate(db, steps: steps);
    expect(db.select('SELECT count(*) AS n FROM tasks').single['n'], 1);
    expect(db.select('PRAGMA foreign_keys').single['foreign_keys'], 1);
  });

  test('krok naruszający klucze obce jest cofany', () {
    final steps = [
      migrations.first,
      "INSERT INTO tasks (project_id, title, updated_at) VALUES (99, 'x', 'x')",
    ];
    expect(() => migrate(db, steps: steps), throwsStateError);
    expect(db.userVersion, 1);
    expect(db.select('SELECT count(*) AS n FROM tasks').single['n'], 0);
  });
}
```

Testy przekazują własną listę kroków przez parametr `steps`, więc mogą sprawdzić przypadki, których nie ma w prawdziwej liście: krok, który się wywraca, przebudowę tabeli nadrzędnej, naruszenie kluczy obcych. Test „nieudany krok cofa się razem z wersją” pokazuje atomowość: drugi krok tworzy tabelę `b`, a potem wywraca się na duplikacie `a`. Po błędzie nie ma ani tabeli `b`, ani wersji 2.

Test „przebudowa tabeli nadrzędnej nie uruchamia kaskady” wywróciłby się w wersji `migrate` bez wyłączania kluczy obcych: zadanie zniknęłoby razem ze starą tabelą projektów.

Od tego modułu testy serwera uruchamiaj **z katalogu pakietu**:

```bash
cd packages/taskboard_server && dart test; cd ../..
```

```
00:05 +66: All tests passed!
```

**Pułapka:** `dart test packages/taskboard_server` z katalogu głównego workspace'u kończy się teraz błędem `Failed to load dynamic library '.../libsqlite3.dylib'`. Biblioteka SQLite trafia do programu przez build hooks (moduł 3.1), a uruchomiony z katalogu głównego runner testów nie przygotowuje zasobów natywnych dla pakietów członkowskich. `dart run taskboard_server:server` z katalogu głównego działa normalnie. Pakietu `taskboard_shared` to nie dotyczy, bo nie korzysta z SQLite.

Migracje uruchomi serwer przy starcie w module 3.3, gdy przejdzie z repozytorium w pamięci na SQLite.

---

## Ściągawka

| Zagadnienie | W SQLite | Na co uważać |
|-------------|----------|--------------|
| Wersja schematu | `PRAGMA user_version` (w Darcie: `db.userVersion`) | Liczba całkowita w nagłówku pliku bazy, domyślnie `0`. |
| Migracje | lista kroków SQL; krok `i` prowadzi do wersji `i + 1` | Wdrożonego kroku **nigdy** się nie zmienia, tylko dopisuje nowe. |
| Atomowość | `BEGIN IMMEDIATE` … zmiana schematu + `user_version` … `COMMIT` | Zmiana `user_version` cofa się razem z `ROLLBACK`. |
| Nowa kolumna | `ALTER TABLE ... ADD COLUMN` | Kolumna `NOT NULL` wymaga `DEFAULT`. |
| Inne zmiany | przebudowa: nowa tabela, kopia danych, `DROP`, `RENAME` | `DROP TABLE` tabeli nadrzędnej przy włączonych kluczach obcych **usuwa kaskadowo** dane z tabel podrzędnych. |
| Spójność | `PRAGMA foreign_key_check` przed `COMMIT` | `PRAGMA foreign_keys` nie działa wewnątrz transakcji. |
| Ograniczenia | `CHECK`, `NOT NULL`, `REFERENCES ... ON DELETE CASCADE` | Baza pilnuje reguł także wtedy, gdy kod ma błąd. |

## Podsumowanie

- Schemat chroni podstawowe niezmienniki (`NOT NULL`, `CHECK`, klucze obce) niezależnie od kodu.
- Migracje to lista kroków numerowanych przez `PRAGMA user_version`. Wdrożonych kroków się nie zmienia.
- Każdy krok jest osobną transakcją razem ze zmianą wersji.
- Przebudowa tabeli nadrzędnej przy włączonych kluczach obcych usuwa kaskadowo dane. Klucze wyłącza się przed transakcją, a spójność sprawdza `PRAGMA foreign_key_check`.
- Baza w wersji nowszej niż program to błąd startu, a nie sytuacja do zignorowania.

---

## Ćwiczenia

### Ćwiczenie 1: Nowa kolumna (Przewidź wynik)

```dart
import 'package:sqlite3/sqlite3.dart';

void main() {
  final db = sqlite3.openInMemory()
    ..execute('''
      CREATE TABLE tasks (id INTEGER PRIMARY KEY, title TEXT NOT NULL) STRICT;
      INSERT INTO tasks (title) VALUES ('Mleko');
    ''');

  for (final sql in [
    'ALTER TABLE tasks ADD COLUMN priority INTEGER NOT NULL',
    'ALTER TABLE tasks ADD COLUMN priority INTEGER NOT NULL DEFAULT 2',
  ]) {
    try {
      db.execute(sql);
      print('OK: $sql');
    } on SqliteException catch (e) {
      print('BŁĄD: ${e.message}');
    }
  }
  print(db.select('SELECT * FROM tasks').single);
  db.close();
}
```

<details><summary>Odpowiedź</summary>

```
BŁĄD: Cannot add a NOT NULL column with default value NULL
OK: ALTER TABLE tasks ADD COLUMN priority INTEGER NOT NULL DEFAULT 2
{id: 1, title: Mleko, priority: 2}
```

Kolumna `NOT NULL` bez wartości domyślnej nie ma czego wpisać do istniejących wierszy, więc SQLite odmawia. Z `DEFAULT 2` istniejące wiersze dostają wartość domyślną. Jeśli wartość dla starych wierszy ma zależeć od innych danych, dodaj kolumnę z `DEFAULT`, a w tym samym kroku migracji wykonaj `UPDATE`, który ją wypełni.

</details>

### Ćwiczenie 2: Poprawka w starym kroku (Znajdź błąd)

Programistka zauważa, że w kroku 1 brakuje kolumny `description` w tabeli `tasks`. Dopisuje ją w kroku 1 (`description TEXT`), uruchamia testy (przechodzą) i swój serwer lokalnie (działa). Po wdrożeniu serwer produkcyjny wywraca się przy każdym zapisie zadania z błędem `table tasks has no column named description`. Dlaczego? Jak należało to zrobić?

<details><summary>Odpowiedź</summary>

Testy i jej lokalna baza tworzą schemat od zera, więc wykonują **zmieniony** krok 1. Baza produkcyjna miała już `user_version = 1`, więc `migrate` uznał ją za aktualną i niczego nie wykonał. Kod zakłada istnienie kolumny, której w produkcji nie ma.

Poprawnie: nowy krok 2 `ALTER TABLE tasks ADD COLUMN description TEXT`, a krok 1 bez zmian. Pomaga też test, który tworzy bazę w **starej** wersji (np. `migrate(db, steps: migrations.sublist(0, 1))`), wstawia dane i migruje do najnowszej. Taki test przechodzi tę samą ścieżkę co produkcja.

</details>

### Ćwiczenie 3: Status zamiast `done` (Zadanie)

Aplikacja ma dostać trzy stany zadania: `todo`, `doing`, `done`. Napisz krok migracji, który zastępuje kolumnę `done` kolumną `status TEXT NOT NULL CHECK (status IN ('todo', 'doing', 'done'))` i przenosi dane (`1` → `done`, `0` → `todo`). Sprawdź go testem: baza po kroku 1 z dwoma zadaniami, migracja, odczyt statusów, a na koniec usunięcie projektu (czy kaskada nadal działa?). Nie dodawaj tego kroku do projektu: tablica zadań zostaje przy `done`.

<details><summary>Rozwiązanie</summary>

```dart nocheck
const doneToStatus = '''
  CREATE TABLE tasks_new (
    id INTEGER PRIMARY KEY,
    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
    title TEXT NOT NULL CHECK (length(trim(title)) > 0),
    status TEXT NOT NULL DEFAULT 'todo' CHECK (status IN ('todo', 'doing', 'done')),
    due TEXT,
    version INTEGER NOT NULL DEFAULT 1,
    updated_at TEXT NOT NULL
  ) STRICT;
  INSERT INTO tasks_new (id, project_id, title, status, due, version, updated_at)
    SELECT id, project_id, title,
           CASE done WHEN 1 THEN 'done' ELSE 'todo' END,
           due, version, updated_at
    FROM tasks;
  DROP TABLE tasks;
  ALTER TABLE tasks_new RENAME TO tasks;
''';

test('done → status', () {
  final db = openDatabase(':memory:');
  migrate(db);
  db.execute("""
    INSERT INTO projects VALUES (1, 'Dom', 'x');
    INSERT INTO tasks (project_id, title, done, updated_at)
      VALUES (1, 'a', 1, 'x'), (1, 'b', 0, 'x');
  """);
  expect(migrate(db, steps: [...migrations, doneToStatus]), [2]);
  expect(
    [for (final r in db.select('SELECT status FROM tasks ORDER BY id')) r['status']],
    ['done', 'todo'],
  );
  db.execute('DELETE FROM projects');
  expect(db.select('SELECT count(*) AS n FROM tasks').single['n'], 0);
});
```

Identyfikatory przechodzą do nowej tabeli bez zmian (`INSERT ... SELECT id, ...`), więc linki, kursory i odwołania z innych tabel pozostają ważne. Klucz obcy w `tasks_new` wskazuje `projects`, więc kaskada działa także po przebudowie, co sprawdza ostatnia asercja. Przy prawdziwej zmianie trzeba by też zmienić `Task` w pakiecie wspólnym, a to zmiana kontraktu API ze wszystkimi konsekwencjami z modułu 6.1.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [`package:sqlite3`](01-sqlite3.md) · **Następny moduł:** [Repozytorium i transakcje](03-repozytorium.md) · [Spis treści](../README.md)
