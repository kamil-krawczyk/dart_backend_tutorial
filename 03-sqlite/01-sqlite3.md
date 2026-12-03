---
id: "3.1"
title: "package:sqlite3"
difficulty: "intermediate"
section: "03-sqlite"
prerequisites:
  - "Walidacja i obsługa błędów"
---

# 3.1 `package:sqlite3`

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Walidacja i obsługa błędów](../02-rest/03-walidacja-bledy.md); podstawy SQL (`CREATE TABLE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`)
- **Cele nauki:**
  1. Wiedzieć, dlaczego SQLite to dobry wybór dla wielu backendów i gdzie są jego granice
  2. Otwierać bazę, wykonywać zapytania i czytać wyniki przez `package:sqlite3`
  3. Przekazywać dane **wyłącznie** parametrami i rozumieć, co robi SQL injection
  4. Znać mapowanie typów SQLite ↔ Dart i reakcję bazy na złamane ograniczenia
  5. Wiedzieć, której wersji SQLite naprawdę używa serwer

---

## 1. Dlaczego SQLite?

Do tej pory serwer trzymał projekty i zadania w `InMemoryRepository` (moduł 2.2): po każdym restarcie dane znikały. Ta część kursu zastępuje je prawdziwą bazą danych. Zanim podłączymy ją do serwera (moduł 3.3), trzeba poznać samo narzędzie: jak z Darta otworzyć bazę, wykonać zapytanie, odczytać wynik i nie zostawić przy tym furtki dla SQL injection.

SQLite to baza danych w postaci biblioteki: nie ma osobnego serwera, a cała baza to jeden plik. Dla backendu tablicy zadań to rozsądny wybór, i nie tylko na czas nauki:

- **Zero administracji.** Nie ma serwera bazy do instalowania, aktualizowania, monitorowania i zabezpieczania. Kopia zapasowa to kopia pliku (moduł 8.3).
- **Szybkość.** Zapytanie to wywołanie funkcji w tym samym procesie, bez przesyłania przez sieć. Proste zapytania trwają mikrosekundy.
- **Pełny SQL:** transakcje, klucze obce, JSON, wyszukiwanie pełnotekstowe (FTS5), okna, CTE.
- **Wystarczająca skala dla większości aplikacji:** dziesiątki tysięcy odczytów na sekundę na jednym serwerze i bazy rzędu dziesiątek gigabajtów.

Granice są równie jasne. SQLite ma **jednego pisarza naraz** (odczyty mogą iść równolegle, moduł 3.5), a baza leży na dysku jednej maszyny, więc kilka instancji serwera na różnych maszynach nie może dzielić bazy. Gdy aplikacja wyrośnie z jednego serwera, naturalnym następcą jest PostgreSQL (moduł 10.1). Dzięki interfejsowi repozytorium z modułu 2.2 zmiana dotknie jednej warstwy.

### Co zbudujemy

Większość modułu to ćwiczenia w osobnym projekcie `proba`. Do serwera trafia tylko mały fundament pod kolejne moduły:

1. **Instalacja** (sekcja 2): pakiet `sqlite3` i pytanie, której wersji SQLite używa program.
2. **Podstawy API** (sekcja 3): zapytania, odczyt wyników, typy i błędy, na przykładzie w `proba`.
3. **SQL injection** (sekcja 4): co się dzieje, gdy dane trafiają do tekstu zapytania, i jak tego uniknąć.
4. **Pierwszy plik serwera** (sekcja 5): funkcja `openDatabase`, która otwiera bazę z włączonymi kluczami obcymi, i test, który tego pilnuje.

## 2. Instalacja i wersja

```bash
cd packages/taskboard_server && dart pub add sqlite3 && cd ../..
```

`package:sqlite3` od wersji 3 korzysta z **build hooks**: przy pierwszym `dart run` czy `dart test` pobiera i dołącza bibliotekę SQLite do programu. Nie musisz niczego instalować w systemie, a program zawsze korzysta z wersji, z którą pakiet był testowany.

To ma konsekwencję zapowiedzianą w module 0.2: CLI `sqlite3` w systemie to **inna** kopia biblioteki.

```bash
sqlite3 --version
```

```
3.54.0 2026-04-09 12:25:13 8fa8248e303219400c646a885e36dfc52eae33d83f4412e3f369b2be5373aapl (64-bit)
```

A program w Darcie (pierwsza linia przykładu z sekcji 3) zgłasza 3.54.1. Gdy funkcja SQL działa w CLI, a nie działa w programie (albo odwrotnie), zacznij od porównania wersji.

## 3. Podstawy

Przykład w projekcie `proba` (`dart pub add sqlite3`) przechodzi przez cały podstawowy cykl na bazie w pamięci: tworzy tabelę, wstawia wiersze trzema sposobami (`execute`, `RETURNING`, `prepare`), czyta je i na koniec celowo łamie dwa ograniczenia, żeby pokazać, jak wygląda błąd. Najważniejsze elementy omawiamy pod kodem:

```dart
import 'package:sqlite3/sqlite3.dart';

void main() {
  print('SQLite ${sqlite3.version.libVersion}');
  final db = sqlite3.openInMemory();

  db.execute('''
    CREATE TABLE tasks (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL,
      done INTEGER NOT NULL DEFAULT 0,
      due TEXT
    ) STRICT
  ''');

  db.execute('INSERT INTO tasks (title, done) VALUES (?, ?)', ['Mleko', true]);
  print('nowe id: ${db.lastInsertRowId}, zmienione wiersze: ${db.updatedRows}');

  // RETURNING zwraca wiersz od razu, bez drugiego zapytania.
  final row = db.select('INSERT INTO tasks (title) VALUES (?) RETURNING *', [
    'Chleb',
  ]).single;
  print('RETURNING: $row');

  final result = db.select('SELECT id, title, done FROM tasks ORDER BY id');
  print('kolumny: ${result.columnNames}');
  for (final row in result) {
    final done = row['done'] as int; // bool zapisany jako 0/1
    print('${row['id']}: ${row['title']} done=${done == 1}');
  }

  // Prepared statement: kompilowany raz, wykonywany wiele razy.
  final insert = db.prepare('INSERT INTO tasks (title) VALUES (?)');
  for (final title in ['Masło', 'Ser']) {
    insert.execute([title]);
  }
  insert.close();
  print(
    'liczba zadań: ${db.select('SELECT count(*) AS n FROM tasks').single['n']}',
  );

  // Błędy ograniczeń to SqliteException z kodem.
  for (final sql in [
    'INSERT INTO tasks (title) VALUES (NULL)',
    "INSERT INTO tasks (title, done) VALUES ('x', 'tak')",
  ]) {
    try {
      db.execute(sql);
    } on SqliteException catch (e) {
      print('${e.extendedResultCode}: ${e.message}');
    }
  }
  db.close();
}
// Oczekiwane wyjście:
// SQLite 3.54.1
// nowe id: 1, zmienione wiersze: 1
// RETURNING: {id: 2, title: Chleb, done: 0, due: null}
// kolumny: [id, title, done]
// 1: Mleko done=true
// 2: Chleb done=false
// liczba zadań: 4
// 1299: NOT NULL constraint failed: tasks.title
// 3091: cannot store TEXT value in INTEGER column tasks.done
```

Najważniejsze elementy:

- **`execute`** wykonuje instrukcje, które nie zwracają wierszy. Po nim `lastInsertRowId` podaje identyfikator ostatnio wstawionego wiersza, a `updatedRows` liczbę zmienionych.
- **`select`** zwraca `ResultSet`: listę wierszy `Row`, z których każdy działa jak `Map<String, Object?>`. Wartości mają typ `Object?`, więc trzeba je rzutować (`row['done'] as int`).
- **`RETURNING *`** w `INSERT`, `UPDATE` czy `DELETE` zwraca zmienione wiersze jak `SELECT`. Repozytorium w module 3.3 dostanie nowe zadanie z identyfikatorem i wartościami domyślnymi w jednym zapytaniu.
- **`prepare`** kompiluje zapytanie raz. Wielokrotne wykonanie jest wtedy szybsze, a parametry przekazuje się przy każdym wykonaniu. Statement trzeba zamknąć (`close()`).

### Typy

SQLite ma pięć typów wartości. W tabelach `STRICT` kolumna przyjmuje tylko swój typ:

| SQLite | Dart przy odczycie | Zapis z Darta |
|--------|-------------------|---------------|
| `INTEGER` | `int` | `int`, `bool` (jako `0`/`1`) |
| `REAL` | `double` | `double` |
| `TEXT` | `String` | `String` |
| `BLOB` | `Uint8List` | `List<int>`, `Uint8List` |
| `NULL` | `null` | `null` |

Brakuje typu logicznego i typu daty:

- **`bool`** zapisuje się jako `0`/`1` i przy odczycie dostaje się `int`. Konwersję robi repozytorium (`done == 1`).
- **Daty** zapisujemy jako tekst ISO 8601 w UTC, tak jak w JSON-ie (moduł 2.2). Taki tekst sortuje się poprawnie leksykograficznie, a funkcje SQLite (`datetime`, `strftime`) go rozumieją.

**Tabele `STRICT`.** Bez `STRICT` SQLite stosuje „powinowactwo typów”: kolumna `INTEGER` przyjmie napis `'tak'` i zapisze go bez słowa skargi. Z `STRICT` dostajesz błąd `3091: cannot store TEXT value in INTEGER column`, jak w przykładzie. W nowym projekcie nie ma powodu tworzyć tabel bez `STRICT`.

### Błędy

Złamane ograniczenie daje `SqliteException` z kodem rozszerzonym, np. `1299` dla `NOT NULL` czy `787` dla klucza obcego. Repozytorium powinno takich wyjątków **nie** przepuszczać do handlerów w surowej postaci. Albo zapobiega im walidacją wcześniej (pusty tytuł odrzuca już moduł 2.3), albo zamienia je na wyjątki domenowe (moduł 3.4).

## 4. SQL injection

Dane od użytkownika **nigdy** nie mogą trafić do tekstu zapytania. Zobacz, co się dzieje, gdy trafią:

```dart
import 'package:sqlite3/sqlite3.dart';

void main() {
  final db = sqlite3.openInMemory()
    ..execute('''
      CREATE TABLE users (name TEXT NOT NULL, admin INTEGER NOT NULL) STRICT;
      INSERT INTO users VALUES ('ala', 1), ('olek', 0);
    ''');

  // Dane „od użytkownika”, np. z parametru zapytania ?name=...
  const nazwa = "nikt' OR '1'='1";

  // ❌ sklejanie SQL-a z danymi
  final zle = db.select("SELECT name FROM users WHERE name = '$nazwa'");
  print('sklejanie:  ${zle.map((r) => r['name']).toList()}');

  // ✅ parametr: wartość nigdy nie staje się częścią składni SQL
  final dobrze = db.select('SELECT name FROM users WHERE name = ?', [nazwa]);
  print('parametr:   ${dobrze.map((r) => r['name']).toList()}');

  // execute() wykonuje WSZYSTKIE instrukcje z napisu
  const tytul = "x'); DROP TABLE users; --";
  db.execute(
    "CREATE TABLE notes (title TEXT); INSERT INTO notes VALUES ('$tytul')",
  );
  final tabele = db.select(
    "SELECT name FROM sqlite_schema WHERE type = 'table'",
  );
  print('tabele po execute: ${tabele.map((r) => r['name']).toList()}');
  db.close();
}
// Oczekiwane wyjście:
// sklejanie:  [ala, olek]
// parametr:   []
// tabele po execute: [notes]
```

1. Nazwa `nikt' OR '1'='1` zamknęła cudzysłów i dopisała warunek prawdziwy dla każdego wiersza. Zapytanie „znajdź użytkownika o tej nazwie” zwróciło wszystkich. W prawdziwym systemie tak omija się logowanie.
2. Z parametrem `?` ta sama wartość jest **daną**, a nie fragmentem SQL-a. Zapytanie szuka użytkownika o dziwnej nazwie i go nie znajduje.
3. `execute` wykonuje **wszystkie** instrukcje z napisu. „Tytuł notatki” zamknął instrukcję `INSERT` i dodał `DROP TABLE users`. Tabela `users` zniknęła.

Zasada nie ma wyjątków: **wartości zawsze przez parametry**. Parametry nie działają jednak dla **nazw** (tabel, kolumn, kierunku sortowania). Gdy nazwa zależy od żądania, np. `?sort=title`, wybierz ją z białej listy:

```dart nocheck
final column = switch (query['sort']) {
  null || 'id' => 'id',
  'title' => 'title',
  'due' => 'due',
  final other => throw BadRequest('Nie można sortować po: $other'),
};
db.select('SELECT * FROM tasks ORDER BY $column'); // bezpieczne: wartość z listy
```

## 5. Baza tablicy zadań

Serwer będzie otwierał bazę jedną funkcją, która od razu ustawia potrzebne opcje:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/database.dart
import 'package:sqlite3/sqlite3.dart';

/// Otwiera bazę SQLite z ustawieniami, których oczekuje reszta serwera.
/// Ścieżka `:memory:` daje bazę w pamięci (testy).
Database openDatabase(String path) {
  final db = path == ':memory:' ? sqlite3.openInMemory() : sqlite3.open(path);
  // Klucze obce są w SQLite domyślnie WYŁĄCZONE, i to dla każdego
  // połączenia osobno.
  db.execute('PRAGMA foreign_keys = ON');
  return db;
}
```

**Pułapka:** klucze obce są w SQLite domyślnie **wyłączone**, ze względu na zgodność ze starymi bazami. `FOREIGN KEY ... ON DELETE CASCADE` w schemacie niczego nie robi, dopóki połączenie nie wykona `PRAGMA foreign_keys = ON`, i to **przy każdym otwarciu** bazy, bo ustawienie nie jest zapisywane w pliku. Bez tego usunięcie projektu zostawiłoby jego zadania, a test sprawdzający kaskadę przechodziłby tylko przypadkiem albo wcale.

Pierwszy test bazy jest krótki: otwiera bazę w pamięci przez `openDatabase` i pyta SQLite, czy klucze obce są włączone. Gdyby ktoś kiedyś usunął `PRAGMA` z `openDatabase`, ten test od razu to wyłapie:

```dart nocheck
// Plik: packages/taskboard_server/test/database_test.dart
import 'package:taskboard_server/src/data/database.dart';
import 'package:test/test.dart';

void main() {
  test('klucze obce są włączone', () {
    final db = openDatabase(':memory:');
    addTearDown(db.close);
    expect(db.select('PRAGMA foreign_keys').single['foreign_keys'], 1);
  });
}
```

W kolejnych modułach dochodzą: schemat i migracje (3.2), repozytorium SQLite zastępujące to w pamięci (3.3), wykrywanie równoczesnych edycji (3.4) i ustawienia wydajności (3.5).

---

## Ściągawka

| Zadanie | W `package:sqlite3` | Na co uważać |
|---------|---------------------|--------------|
| Otwarcie bazy | `sqlite3.open('plik.db')`, `sqlite3.openInMemory()` | API jest **synchroniczne**: każde zapytanie blokuje isolate (moduł 3.5). |
| Zmiana danych | `db.execute(sql, [parametry])` | `execute` wykonuje **wszystkie** instrukcje z napisu. |
| Odczyt | `db.select(sql, [parametry])` → `ResultSet` z wierszami `Row` | Wiersz to mapa: `row['title']`; typy trzeba rzutować. |
| Dane od użytkownika | **zawsze** `?` i lista parametrów | Interpolacja `'$x'` w SQL-u to SQL injection. |
| Wiele wykonań | `db.prepare(sql)` → `stmt.execute([...])`, na końcu `stmt.close()` | Niezamknięte statementy trzymają zasoby. |
| Wynik zmiany | `db.lastInsertRowId`, `db.updatedRows`, `RETURNING *` | |
| `bool`, daty | `bool` → `0/1`; daty jako tekst ISO 8601 | Odczyt `bool` daje `int`. |
| Ograniczenia | `NOT NULL`, `CHECK`, `FOREIGN KEY`, tabele `STRICT` | Klucze obce są domyślnie **wyłączone**. |
| Błąd bazy | `SqliteException` z `extendedResultCode` | |

## Podsumowanie

- SQLite to baza w bibliotece: jeden plik, zero administracji, pełny SQL. Ograniczeniem jest jeden pisarz naraz i jedna maszyna.
- `package:sqlite3` dołącza własną kopię SQLite przez build hooks. Wersja w programie może różnić się od CLI.
- `execute` do zmian, `select` do odczytu, `prepare` do wielokrotnego wykonania, `RETURNING` do odczytu zmienionych wierszy.
- Wartości wyłącznie przez parametry `?`. Nazwy kolumn z białej listy.
- `bool` jako `0`/`1`, daty jako tekst ISO 8601 w UTC, tabele `STRICT`.
- `PRAGMA foreign_keys = ON` przy każdym otwarciu bazy.

---

## Ćwiczenia

### Ćwiczenie 1: Co zwróci zapytanie? (Przewidź wynik)

Tabela `tasks (id INTEGER PRIMARY KEY, title TEXT NOT NULL, done INTEGER NOT NULL) STRICT` zawiera `(1, 'Mleko', 1)` i `(2, 'Chleb', 0)`. Co zwróci każde wywołanie?

1. `db.select('SELECT done FROM tasks WHERE id = ?', [1]).single['done']`
2. `db.select('SELECT * FROM tasks WHERE done = ?', [false]).length`
3. `db.select('SELECT * FROM tasks WHERE title = ?', ["Mleko' OR 'x'='x"]).length`
4. `db.execute('UPDATE tasks SET done = 1 WHERE done = 0'); db.updatedRows`
5. `db.select('SELECT title FROM tasks WHERE id = ?', ['1']).length`

<details><summary>Odpowiedź</summary>

1. `1` (`int`, nie `true`): SQLite nie ma typu logicznego.
2. `1`: `false` jako parametr zamienia się na `0`.
3. `0`: wartość parametru nie jest częścią składni, więc szukamy zadania o takim dziwnym tytule.
4. `1`: zmieniono jeden wiersz (Chleb).
5. `1`: `'1'` to tekst, a `id` to `INTEGER`. SQLite przy porównaniu z kolumną `INTEGER` zamienia tekst wyglądający jak liczba na liczbę (powinowactwo typów działa przy porównaniach także w tabelach `STRICT`). Nie warto jednak na tym polegać: parametry powinny mieć typ kolumny.

</details>

### Ćwiczenie 2: Wyszukiwarka (Znajdź błąd)

```dart nocheck
List<Task> search(Database db, String phrase, String sortBy) {
  final rows = db.select(
    "SELECT * FROM tasks WHERE title LIKE '%$phrase%' ORDER BY $sortBy",
  );
  return [for (final row in rows) taskFromRow(row)];
}
```

`phrase` pochodzi z `?q=`, a `sortBy` z `?sort=`. Wskaż oba problemy bezpieczeństwa i popraw funkcję.

<details><summary>Rozwiązanie</summary>

Obie wartości trafiają do SQL-a bez kontroli. `phrase` równe `%' OR 1=1 --` zwróci wszystkie zadania wszystkich użytkowników (po module 4.5 także cudze). `sortBy` równe `(SELECT CASE WHEN ...)` pozwala zadawać bazie dowolne pytania i wyciągać dane bit po bicie.

```dart nocheck
List<Task> search(Database db, String phrase, String sortBy) {
  final column = switch (sortBy) {
    'title' => 'title',
    'due' => 'due',
    _ => 'id',
  };
  final rows = db.select(
    "SELECT * FROM tasks WHERE title LIKE ? ESCAPE '\\' ORDER BY $column",
    ['%${phrase.replaceAllMapped(RegExp(r'[%_\\]'), (m) => '\\${m[0]}')}%'],
  );
  return [for (final row in rows) taskFromRow(row)];
}
```

Wartość idzie parametrem, a kolumna sortowania z białej listy. Znaki `%` i `_` mają w `LIKE` specjalne znaczenie (dowolny ciąg, dowolny znak), więc wyszukiwanie frazy `50%` bez ich escapowania znalazłoby też „500 zł”. Dlatego escapujemy je i wskazujemy znak ucieczki przez `ESCAPE`. To już nie kwestia bezpieczeństwa, tylko poprawności. Moduł 3.5 zastąpi `LIKE` wyszukiwaniem pełnotekstowym.

</details>

### Ćwiczenie 3: Wiele instrukcji (Zadanie)

Napisz program, który na bazie w pamięci tworzy tabelę `tasks` i wstawia 10 000 zadań dwoma sposobami: `db.execute` w pętli oraz jedno `db.prepare` wykonywane w pętli. Oba warianty powtórz wewnątrz jawnej transakcji (`BEGIN` … `COMMIT`). Zmierz czasy `Stopwatch`em i wyjaśnij różnice.

<details><summary>Wskazówki do wyników</summary>

Na bazie w pamięci zysk z `prepare` to głównie brak ponownej kompilacji zapytania: kilkadziesiąt procent. Na bazie **w pliku** różnicę robi transakcja. Bez niej każdy `INSERT` jest osobną transakcją, a każda transakcja czeka, aż dysk potwierdzi zapis (`fsync`). Z jedną transakcją dysk potwierdza zapis raz. Różnica sięga dwóch rzędów wielkości. Dokładne liczby zależą od komputera i dysku, dlatego to ćwiczenie nie ma „oczekiwanego wyjścia”. Ważne są proporcje. Transakcjami zajmuje się moduł 3.3, a trybem zapisu WAL, który dodatkowo zmniejsza koszt `fsync`, moduł 3.5.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Pliki i zewnętrzne API](../02-rest/05-pliki-zewnetrzne-api.md) · **Następny moduł:** [Schemat i migracje](02-migracje.md) · [Spis treści](../README.md)
