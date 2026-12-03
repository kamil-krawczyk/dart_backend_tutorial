---
id: "3.5"
title: "Współbieżność i wydajność"
difficulty: "advanced"
section: "03-sqlite"
prerequisites:
  - "Optimistic locking"
  - "Isolate'y — prawdziwa równoległość (samouczek Darta, 8.4)"
---

# 3.5 Współbieżność i wydajność

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Optimistic locking](04-optimistic-locking.md), z pierwszego samouczka: [Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)
- **Cele nauki:**
  1. Mierzyć, jak synchroniczne zapytania SQLite blokują pętlę zdarzeń serwera
  2. Czytać plany zapytań (`EXPLAIN QUERY PLAN`) i dobierać indeksy
  3. Skonfigurować SQLite do pracy serwerowej: tryb WAL, `synchronous`, `busy_timeout`
  4. Dodać wyszukiwanie pełnotekstowe FTS5, które radzi sobie z polskimi znakami i nie daje się zepsuć tekstem od użytkownika
  5. Wiedzieć, kiedy przenieść bazę do osobnego isolate'u

---

## 1. Ile kosztuje zapytanie?

`package:sqlite3` wykonuje zapytania synchronicznie: wywołanie wraca dopiero z wynikiem. Przez ten czas isolate serwera nie robi nic innego. Dla zapytań trwających mikrosekundy to bez znaczenia, bo wywołanie asynchroniczne kosztowałoby więcej. Problem robią zapytania wolne.

Przykład tworzy 500 000 zadań w 5 000 projektach i wykonuje 100 zapytań o pierwszą stronę zadań projektu, najpierw bez indeksu, potem z nim. Timer co milisekundę mierzy najdłuższą przerwę, w której pętla zdarzeń nie dostała sterowania, czyli czas, w którym serwer nie odpowiedziałby nikomu:

```dart
import 'dart:async';

import 'package:sqlite3/sqlite3.dart';

void main() async {
  final db = sqlite3.openInMemory()
    ..execute('''
      CREATE TABLE tasks (
        id INTEGER PRIMARY KEY,
        project_id INTEGER NOT NULL,
        title TEXT NOT NULL
      ) STRICT;
      -- 500 000 zadań w 5 000 projektach
      WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 500000)
      INSERT INTO tasks (project_id, title) SELECT i % 5000, 'Zadanie ' || i FROM n;
    ''');

  const sql =
      'SELECT * FROM tasks WHERE project_id = ? AND id > ? ORDER BY id LIMIT 20';

  void zmierz(String etykieta) {
    final plan = db.select('EXPLAIN QUERY PLAN $sql', [42, 0]);
    print('$etykieta: plan = ${plan.map((r) => r['detail']).join(' | ')}');

    // Timer co 1 ms: sprawdza, jak długo pętla zdarzeń nie dostała sterowania.
    final stoper = Stopwatch()..start();
    var najdluzszaPrzerwa = 0;
    var ostatni = 0;
    final timer = Timer.periodic(const Duration(milliseconds: 1), (_) {
      final teraz = stoper.elapsedMilliseconds;
      if (teraz - ostatni > najdluzszaPrzerwa) {
        najdluzszaPrzerwa = teraz - ostatni;
      }
      ostatni = teraz;
    });

    final start = Stopwatch()..start();
    for (var i = 0; i < 100; i++) {
      db.select(sql, [i, 0]);
    }
    print('$etykieta: 100 zapytań w ${start.elapsedMilliseconds} ms');
    Future<void>.delayed(const Duration(milliseconds: 20), () {
      timer.cancel();
      print('$etykieta: pętla zdarzeń zablokowana na $najdluzszaPrzerwa ms');
    });
  }

  zmierz('bez indeksu');
  await Future<void>.delayed(const Duration(milliseconds: 50));
  db.execute('CREATE INDEX tasks_by_project ON tasks (project_id)');
  zmierz('z indeksem');
  await Future<void>.delayed(const Duration(milliseconds: 50));
  db.close();
}
```

Wynik na moim komputerze (czasy u ciebie będą inne, ale proporcje podobne):

```
bez indeksu: plan = SEARCH tasks USING INTEGER PRIMARY KEY (rowid>?)
bez indeksu: 100 zapytań w 113 ms
bez indeksu: pętla zdarzeń zablokowana na 115 ms
z indeksem: plan = SEARCH tasks USING INDEX tasks_by_project (project_id=? AND rowid>?)
z indeksem: 100 zapytań w 3 ms
z indeksem: pętla zdarzeń zablokowana na 3 ms
```

Bez indeksu każde zapytanie przegląda tabelę po kolei i pętla zdarzeń stoi ponad 100 ms. Gdyby to były żądania stu użytkowników, ostatni czekałby tyle samo, a w tym czasie nawet `/health` by nie odpowiedział. Z indeksem całość trwa kilka milisekund.

Wniosek: przy SQLite w serwerze Darta **pierwszą linią obrony są indeksy i limity** (stronicowanie, moduł 2.1), a nie asynchroniczność.

### Co zbudujemy

1. **Indeks** (sekcja 2): drugi krok migracji z indeksem zadań projektu i test, który pilnuje, że zapytanie z niego korzysta.
2. **Ustawienia bazy** (sekcja 3): `openDatabase` włącza dla bazy w pliku tryb WAL, `synchronous = NORMAL` i `busy_timeout`.
3. **Wyszukiwanie** (sekcja 4): tabela FTS5 w tym samym kroku migracji, filtr `q` w liście zadań, od repozytorium przez handler po klienta i CLI.
4. **Osobny isolate** (sekcja 5): kiedy warto przenieść bazę poza główny isolate. Tu tylko omówienie, bez kodu.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Plany zapytań i indeksy

`EXPLAIN QUERY PLAN` pokazuje, jak SQLite zamierza wykonać zapytanie:

| Fragment planu | Znaczenie |
|----------------|-----------|
| `SCAN tasks` | przegląd całej tabeli: koszt rośnie liniowo z liczbą wierszy |
| `SEARCH tasks USING INTEGER PRIMARY KEY (rowid=?)` | bezpośrednie odczytanie wiersza po kluczu |
| `SEARCH tasks USING INDEX tasks_by_project (project_id=?)` | wyszukanie przez indeks |
| `USE TEMP B-TREE FOR ORDER BY` | sortowanie wyniku w pamięci; tanie dla małych wyników, drogie dla dużych |

W tablicy zadań najczęstsze zapytanie to lista zadań projektu: `WHERE project_id = ? AND id > ? ORDER BY id`. Indeks na `project_id` obsługuje je w całości, bo każdy indeks w SQLite zawiera też `rowid`, czyli nasze `id`, więc kolejność i warunek kursora są „za darmo”. Ten sam indeks przyspiesza kaskadowe usuwanie zadań przy usuwaniu projektu. Bez niego każde `DELETE FROM projects` przeglądałoby całą tabelę zadań. **Kolumny kluczy obcych prawie zawsze potrzebują indeksu.**

Indeks trafia do nowego kroku migracji (moduł 3.2). Kroku 1 nie zmieniamy, tylko dopisujemy krok 2 na końcu listy. Ten sam krok tworzy od razu tabelę wyszukiwania `tasks_fts` i triggery, które ją aktualizują. To część sekcji 4; tam wyjaśniamy, skąd `replace(... 'ł', 'l' ...)` i po co triggery. Na razie ważna jest pierwsza instrukcja, `CREATE INDEX`:

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
     updated_at TEXT NOT NULL
   ) STRICT;
   ''',
+
+  // 2: indeks zadań projektu i wyszukiwanie pełnotekstowe
+  '''
+  CREATE INDEX tasks_by_project ON tasks (project_id);
+
+  -- Kopia tytułów do wyszukiwania. remove_diacritics zdejmuje znaki
+  -- diakrytyczne (ż→z, ó→o), ale „ł” to osobna litera: zamieniamy ją sami.
+  CREATE VIRTUAL TABLE tasks_fts USING fts5(
+    title,
+    tokenize = 'unicode61 remove_diacritics 2'
+  );
+  INSERT INTO tasks_fts (rowid, title)
+    SELECT id, replace(replace(title, 'ł', 'l'), 'Ł', 'L') FROM tasks;
+
+  CREATE TRIGGER tasks_fts_insert AFTER INSERT ON tasks BEGIN
+    INSERT INTO tasks_fts (rowid, title)
+      VALUES (new.id, replace(replace(new.title, 'ł', 'l'), 'Ł', 'L'));
+  END;
+  CREATE TRIGGER tasks_fts_update AFTER UPDATE OF title ON tasks BEGIN
+    UPDATE tasks_fts SET title = replace(replace(new.title, 'ł', 'l'), 'Ł', 'L')
+      WHERE rowid = new.id;
+  END;
+  CREATE TRIGGER tasks_fts_delete AFTER DELETE ON tasks BEGIN
+    DELETE FROM tasks_fts WHERE rowid = old.id;
+  END;
+  ''',
 ];
```

Funkcja `migrate` się nie zmienia: widzi dwa kroki zamiast jednego i na bazie w wersji 1 wykona tylko drugi.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (94 linii)</summary>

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

  // 2: indeks zadań projektu i wyszukiwanie pełnotekstowe
  '''
  CREATE INDEX tasks_by_project ON tasks (project_id);

  -- Kopia tytułów do wyszukiwania. remove_diacritics zdejmuje znaki
  -- diakrytyczne (ż→z, ó→o), ale „ł” to osobna litera: zamieniamy ją sami.
  CREATE VIRTUAL TABLE tasks_fts USING fts5(
    title,
    tokenize = 'unicode61 remove_diacritics 2'
  );
  INSERT INTO tasks_fts (rowid, title)
    SELECT id, replace(replace(title, 'ł', 'l'), 'Ł', 'L') FROM tasks;

  CREATE TRIGGER tasks_fts_insert AFTER INSERT ON tasks BEGIN
    INSERT INTO tasks_fts (rowid, title)
      VALUES (new.id, replace(replace(new.title, 'ł', 'l'), 'Ł', 'L'));
  END;
  CREATE TRIGGER tasks_fts_update AFTER UPDATE OF title ON tasks BEGIN
    UPDATE tasks_fts SET title = replace(replace(new.title, 'ł', 'l'), 'Ł', 'L')
      WHERE rowid = new.id;
  END;
  CREATE TRIGGER tasks_fts_delete AFTER DELETE ON tasks BEGIN
    DELETE FROM tasks_fts WHERE rowid = old.id;
  END;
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

</details>

Test pilnuje, żeby nikt przypadkiem nie usunął indeksu albo nie zmienił zapytania tak, że przestanie go używać. To jedna z niewielu sytuacji, w których warto testować **plan**, a nie wynik. Drugi nowy test sprawdza, że trigger usuwania działa także przy kaskadzie: po usunięciu projektu w indeksie wyszukiwania nie zostają tytuły nieistniejących zadań:

Plik `packages/taskboard_server/test/migrations_test.dart`:

```diff
     expect(db.select('SELECT count(*) AS n FROM tasks').single['n'], 0);
   });
+
+  test('lista zadań projektu korzysta z indeksu', () {
+    migrate(db);
+    final plan = db
+        .select(
+          'EXPLAIN QUERY PLAN '
+          'SELECT * FROM tasks WHERE project_id = ? AND id > ? ORDER BY id',
+          [1, 0],
+        )
+        .map((row) => row['detail'])
+        .join('\n');
+    expect(plan, contains('USING INDEX tasks_by_project'));
+  });
+
+  test('kaskadowe usunięcie czyści indeks wyszukiwania', () {
+    migrate(db);
+    db.execute('''
+      INSERT INTO projects (id, name, created_at) VALUES (1, 'Dom', 'x');
+      INSERT INTO tasks (project_id, title, updated_at) VALUES (1, 'Mleko', 'x');
+      DELETE FROM projects WHERE id = 1;
+    ''');
+    expect(db.select('SELECT count(*) AS n FROM tasks_fts').single['n'], 0);
+  });
 }
```

`EXPLAIN QUERY PLAN` zwraca plan jako wiersze z kolumną `detail`. Test skleja je w jeden tekst i szuka nazwy indeksu, więc nie zależy od dokładnego brzmienia reszty planu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/migrations_test.dart</code> (128 linii)</summary>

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

  test('lista zadań projektu korzysta z indeksu', () {
    migrate(db);
    final plan = db
        .select(
          'EXPLAIN QUERY PLAN '
          'SELECT * FROM tasks WHERE project_id = ? AND id > ? ORDER BY id',
          [1, 0],
        )
        .map((row) => row['detail'])
        .join('\n');
    expect(plan, contains('USING INDEX tasks_by_project'));
  });

  test('kaskadowe usunięcie czyści indeks wyszukiwania', () {
    migrate(db);
    db.execute('''
      INSERT INTO projects (id, name, created_at) VALUES (1, 'Dom', 'x');
      INSERT INTO tasks (project_id, title, updated_at) VALUES (1, 'Mleko', 'x');
      DELETE FROM projects WHERE id = 1;
    ''');
    expect(db.select('SELECT count(*) AS n FROM tasks_fts').single['n'], 0);
  });
}
```

</details>

## 3. WAL, `synchronous`, `busy_timeout`

Domyślne ustawienia SQLite są dobrane pod aplikacje jednoosobowe. Na serwerze zmieniamy trzy. Wszystkie trafiają do `openDatabase` z modułu 3.1, która rozdziela się teraz na dwie ścieżki: baza w pamięci dostaje tylko klucze obce, a baza w pliku cały zestaw ustawień. Instrukcje `PRAGMA` idą jednym wywołaniem `execute`, które wykonuje wszystkie instrukcje z napisu (moduł 3.1); tu to zaleta, bo napis jest stały, bez danych od użytkownika:

Plik `packages/taskboard_server/lib/src/data/database.dart`:

```diff
 Database openDatabase(String path) {
-  final db = path == ':memory:' ? sqlite3.openInMemory() : sqlite3.open(path);
-  // Klucze obce są w SQLite domyślnie WYŁĄCZONE, i to dla każdego
-  // połączenia osobno.
-  db.execute('PRAGMA foreign_keys = ON');
-  return db;
+  if (path == ':memory:') {
+    return sqlite3.openInMemory()..execute('PRAGMA foreign_keys = ON');
+  }
+  return sqlite3.open(path)..execute('''
+    -- Klucze obce są w SQLite domyślnie WYŁĄCZONE, dla każdego połączenia.
+    PRAGMA foreign_keys = ON;
+    -- WAL: odczyty nie czekają na zapis, zapis nie czeka na odczyty.
+    PRAGMA journal_mode = WAL;
+    -- W trybie WAL bezpieczne i znacznie szybsze niż domyślne FULL.
+    PRAGMA synchronous = NORMAL;
+    -- Gdy baza jest zajęta przez inny proces, czekaj do 5 s, zamiast
+    -- od razu zgłaszać SQLITE_BUSY.
+    PRAGMA busy_timeout = 5000;
+  ''');
 }
```

Co robi każde ustawienie, wyjaśniamy pod pełnym plikiem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/database.dart</code> (21 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/database.dart
import 'package:sqlite3/sqlite3.dart';

/// Otwiera bazę SQLite z ustawieniami, których oczekuje reszta serwera.
/// Ścieżka `:memory:` daje bazę w pamięci (testy).
Database openDatabase(String path) {
  if (path == ':memory:') {
    return sqlite3.openInMemory()..execute('PRAGMA foreign_keys = ON');
  }
  return sqlite3.open(path)..execute('''
    -- Klucze obce są w SQLite domyślnie WYŁĄCZONE, dla każdego połączenia.
    PRAGMA foreign_keys = ON;
    -- WAL: odczyty nie czekają na zapis, zapis nie czeka na odczyty.
    PRAGMA journal_mode = WAL;
    -- W trybie WAL bezpieczne i znacznie szybsze niż domyślne FULL.
    PRAGMA synchronous = NORMAL;
    -- Gdy baza jest zajęta przez inny proces, czekaj do 5 s, zamiast
    -- od razu zgłaszać SQLITE_BUSY.
    PRAGMA busy_timeout = 5000;
  ''');
}
```

</details>

- **`journal_mode = WAL`** (*write-ahead log*): zmiany trafiają najpierw do pliku `taskboard.db-wal`, a do bazy głównej później, w tle. Czytelnicy widzą spójny stan sprzed zapisu i **nie czekają** na pisarza, a pisarz nie czeka na czytelników. To ustawienie jest zapisywane w pliku bazy na stałe. Obok bazy pojawiają się pliki `-wal` i `-shm`, które należą do bazy: kopia samego `taskboard.db` bez nich może być niekompletna (moduł 8.3, kopie zapasowe).
- **`synchronous = NORMAL`**: w trybie WAL baza nie czeka na potwierdzenie zapisu na dysku po każdej transakcji, tylko przy przenoszeniu zmian do pliku głównego. Spójność jest zachowana zawsze. Po awarii **zasilania** (nie samego procesu) można stracić ostatnie zatwierdzone transakcje. Dla tablicy zadań to rozsądna cena za kilkukrotnie szybsze zapisy.
- **`busy_timeout = 5000`**: gdy bazę blokuje zapis z innego połączenia (np. skrypt administracyjny, CLI `sqlite3` czy drugi proces serwera z modułu 8.2), połączenie czeka do 5 sekund, zamiast od razu zgłosić `SQLITE_BUSY`.

Dla bazy w pamięci (`:memory:`) te ustawienia nie mają sensu, więc testy ich nie dostają. Test na prawdziwym pliku w katalogu tymczasowym, sprzątanym po teście przez `addTearDown`:

Plik `packages/taskboard_server/test/database_test.dart`:

```diff
+import 'dart:io';
+
 import 'package:taskboard_server/src/data/database.dart';
@@ … @@
     expect(db.select('PRAGMA foreign_keys').single['foreign_keys'], 1);
   });
+
+  test('baza w pliku: WAL, synchronous NORMAL, busy_timeout', () {
+    final dir = Directory.systemTemp.createTempSync('taskboard_db');
+    addTearDown(() => dir.deleteSync(recursive: true));
+    final db = openDatabase('${dir.path}/test.db');
+    addTearDown(db.close);
+
+    expect(db.select('PRAGMA journal_mode').single['journal_mode'], 'wal');
+    expect(db.select('PRAGMA synchronous').single['synchronous'], 1);
+    expect(db.select('PRAGMA busy_timeout').single['timeout'], 5000);
+  });
 }
```

`PRAGMA synchronous` zwraca poziom jako liczbę; `1` to `NORMAL`. `addTearDown` wykonuje sprzątanie w odwrotnej kolejności rejestracji, więc baza zostanie zamknięta przed usunięciem katalogu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/database_test.dart</code> (24 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/database_test.dart
import 'dart:io';

import 'package:taskboard_server/src/data/database.dart';
import 'package:test/test.dart';

void main() {
  test('klucze obce są włączone', () {
    final db = openDatabase(':memory:');
    addTearDown(db.close);
    expect(db.select('PRAGMA foreign_keys').single['foreign_keys'], 1);
  });

  test('baza w pliku: WAL, synchronous NORMAL, busy_timeout', () {
    final dir = Directory.systemTemp.createTempSync('taskboard_db');
    addTearDown(() => dir.deleteSync(recursive: true));
    final db = openDatabase('${dir.path}/test.db');
    addTearDown(db.close);

    expect(db.select('PRAGMA journal_mode').single['journal_mode'], 'wal');
    expect(db.select('PRAGMA synchronous').single['synchronous'], 1);
    expect(db.select('PRAGMA busy_timeout').single['timeout'], 5000);
  });
}
```

</details>

## 4. Wyszukiwanie pełnotekstowe: FTS5

`LIKE '%mleko%'` zawsze robi `SCAN`: indeks nie pomoże, gdy szukany fragment może być w środku tekstu. Nie radzi sobie też z polskimi znakami („zolty” nie znajdzie „Żółty”). SQLite ma wbudowane wyszukiwanie pełnotekstowe **FTS5**: osobną tabelę wirtualną z indeksem słów.

### Polskie znaki

Tokenizer `unicode61` z opcją `remove_diacritics 2` sprowadza tekst do małych liter i zdejmuje znaki diakrytyczne: „Żółty” staje się „zolty”, „gęślą” staje się „gesla”. Przy testach wyszła jednak pułapka: **„ł” zostaje**. W Unicode „ł” to osobna litera, a nie „l” ze znakiem diakrytycznym, więc „lodz” nie znajduje „Łódź”, a „zolty” nie znajduje „Żółty” (jest tam „ł”). Dlatego krok migracji zamienia `ł`/`Ł` na `l`/`L` przy indeksowaniu, a repozytorium robi to samo z wyszukiwanym tekstem.

Tabela `tasks_fts` przechowuje przetworzone tytuły pod tym samym `rowid` co zadania. Triggery utrzymują ją w zgodzie z tabelą `tasks` przy każdej zmianie, także przy kaskadowym usuwaniu projektu.

### Tekst od użytkownika

Wyrażenie `MATCH` ma własną składnię: `AND`, `OR`, `NOT`, cudzysłowy, nawiasy, `*`, `NEAR`. Wpisany przez użytkownika tekst `mleko"` albo samo `AND` to błąd składni (`unterminated string`, `fts5: syntax error near "AND"`), czyli wyjątek i odpowiedź `500`. Funkcja `ftsQuery` zamienia każde słowo w cudzysłowie na zwykły tekst i dokleja `*`, czyli dopasowanie początku słowa. Dzięki temu „mle” znajduje „mleko”.

W repozytorium dochodzą więc dwie rzeczy: parametr `query` w `listTasks`, który zamienia się w kolejny opcjonalny warunek zapytania, i funkcja `ftsQuery` na końcu pliku:

Plik `packages/taskboard_server/lib/src/data/sqlite_repository.dart`:

```diff
@@ listTasks(...) @@
     bool? done,
+    String? query,
     int? afterId,
@@ … @@
         AND (?3 IS NULL OR id > ?3)
+        AND (?5 IS NULL OR id IN (
+          SELECT rowid FROM tasks_fts WHERE tasks_fts MATCH ?5))
       ORDER BY id
       LIMIT ?4
       ''',
-      [projectId, done, afterId, limit],
+      [projectId, done, afterId, limit, ftsQuery(query)],
     );
@@ … @@
+/// Zamienia tekst od użytkownika na bezpieczne zapytanie FTS5: każde słowo
+/// w cudzysłowie (operatory i znaki specjalne tracą znaczenie) z `*`
+/// (dopasowanie początku słowa). Zwraca `null` dla pustego tekstu.
+String? ftsQuery(String? text) {
+  final words = (text ?? '')
+      .replaceAll('ł', 'l')
+      .replaceAll('Ł', 'L')
+      .split(RegExp(r'\s+'))
+      .where((word) => word.isNotEmpty);
+  if (words.isEmpty) return null;
+  return words.map((word) => '"${word.replaceAll('"', '""')}"*').join(' ');
+}
```

Podzapytanie szuka w `tasks_fts` pasujących `rowid`, a te są identyfikatorami zadań, bo tak je zapisują triggery z migracji. Cudzysłów wewnątrz słowa podwaja się (`""`), bo tak FTS5 zapisuje cudzysłów w tekście ujętym w cudzysłowy. `ftsQuery` jest publiczna (poza klasą), żeby dało się ją przetestować osobno. Pusty tekst albo same spacje dają `null`, a więc brak filtra.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/sqlite_repository.dart</code> (172 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/sqlite_repository.dart
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'repository.dart';
import 'transactions.dart';

/// Repozytorium na bazie SQLite. Metody są `async` tylko z nazwy:
/// `package:sqlite3` działa synchronicznie (moduł 3.5).
class SqliteRepository implements TaskboardRepository {
  final Database _db;
  final DateTime Function() _now;

  SqliteRepository(this._db, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  String _timestamp() => dateToJson(_now());

  @override
  Future<List<Project>> listProjects() async => [
    for (final row in _db.select('SELECT * FROM projects ORDER BY id'))
      _project(row),
  ];

  @override
  Future<Project?> getProject(int id) async => _db
      .select('SELECT * FROM projects WHERE id = ?', [id])
      .map(_project)
      .firstOrNull;

  @override
  Future<Project> createProject(NewProject input) async => _project(
    _db.select(
      'INSERT INTO projects (name, created_at) VALUES (?, ?) RETURNING *',
      [input.name.trim(), _timestamp()],
    ).single,
  );

  @override
  Future<List<int>?> deleteProject(int id) async => _db.transaction(() {
    // Identyfikatory zadań odczytane w tej samej transakcji co usunięcie:
    // nikt nie doda zadania między odczytem a DELETE.
    final taskIds = [
      for (final row in _db.select(
        'SELECT id FROM tasks WHERE project_id = ?',
        [id],
      ))
        row['id'] as int,
    ];
    _db.execute('DELETE FROM projects WHERE id = ?', [id]);
    return _db.updatedRows == 0 ? null : taskIds;
  });

  @override
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    String? query,
    int? afterId,
    required int limit,
  }) async {
    final rows = _db.select(
      '''
      SELECT * FROM tasks
      WHERE project_id = ?1
        AND (?2 IS NULL OR done = ?2)
        AND (?3 IS NULL OR id > ?3)
        AND (?5 IS NULL OR id IN (
          SELECT rowid FROM tasks_fts WHERE tasks_fts MATCH ?5))
      ORDER BY id
      LIMIT ?4
      ''',
      [projectId, done, afterId, limit, ftsQuery(query)],
    );
    return [for (final row in rows) _task(row)];
  }

  @override
  Future<Task?> getTask(int id) async => _db
      .select('SELECT * FROM tasks WHERE id = ?', [id])
      .map(_task)
      .firstOrNull;

  @override
  Future<Task> createTask(int projectId, NewTask input) async => _task(
    _db
        .select(
          '''
      INSERT INTO tasks (project_id, title, due, updated_at)
      VALUES (?, ?, ?, ?)
      RETURNING *
      ''',
          [projectId, input.title.trim(), _date(input.due), _timestamp()],
        )
        .single,
  );

  @override
  Future<Task?> updateTask(int id, TaskPatch patch) async {
    final due = patch.due;
    // Jedno UPDATE: niezmienione pola zostają dzięki coalesce, a wersja
    // rośnie atomowo w bazie, nie w kodzie. Warunek na wersję sprawia, że
    // zmiana oparta na nieaktualnych danych nie zmienia żadnego wiersza.
    final rows = _db.select(
      '''
      UPDATE tasks SET
        title = coalesce(?1, title),
        done = coalesce(?2, done),
        due = CASE WHEN ?3 THEN ?4 ELSE due END,
        version = version + 1,
        updated_at = ?5
      WHERE id = ?6 AND (?7 IS NULL OR version = ?7)
      RETURNING *
      ''',
      [
        patch.title?.trim(),
        patch.done,
        due != null,
        _date(due?.value),
        _timestamp(),
        id,
        patch.version,
      ],
    );
    if (rows.isNotEmpty) return _task(rows.single);
    // Nic nie zmieniono: albo zadania nie ma, albo wersja się nie zgadza.
    final current = await getTask(id);
    if (current == null) return null;
    throw VersionConflict(current);
  }

  @override
  Future<bool> deleteTask(int id) async {
    _db.execute('DELETE FROM tasks WHERE id = ?', [id]);
    return _db.updatedRows > 0;
  }

  static String? _date(DateTime? date) =>
      date == null ? null : dateToJson(date);

  static Project _project(Row row) => Project(
    id: row['id'] as int,
    name: row['name'] as String,
    createdAt: dateFromJson(row['created_at']),
  );

  static Task _task(Row row) => Task(
    id: row['id'] as int,
    projectId: row['project_id'] as int,
    title: row['title'] as String,
    done: row['done'] == 1,
    due: switch (row['due']) {
      null => null,
      final due => dateFromJson(due),
    },
    version: row['version'] as int,
    updatedAt: dateFromJson(row['updated_at']),
  );
}

/// Zamienia tekst od użytkownika na bezpieczne zapytanie FTS5: każde słowo
/// w cudzysłowie (operatory i znaki specjalne tracą znaczenie) z `*`
/// (dopasowanie początku słowa). Zwraca `null` dla pustego tekstu.
String? ftsQuery(String? text) {
  final words = (text ?? '')
      .replaceAll('ł', 'l')
      .replaceAll('Ł', 'L')
      .split(RegExp(r'\s+'))
      .where((word) => word.isNotEmpty);
  if (words.isEmpty) return null;
  return words.map((word) => '"${word.replaceAll('"', '""')}"*').join(' ');
}
```

</details>

Warunek wyszukiwania jest kolejnym opcjonalnym filtrem `(?5 IS NULL OR id IN (...))`, więc łączy się ze stronicowaniem i filtrem `done`.

Testy wyszukiwania są w nowym pliku. Pracują na prawdziwym repozytorium z bazą w pamięci i sprawdzają to, co obiecuje ta sekcja: wyszukiwanie bez polskich znaków (także „ł”), dopasowanie początku słowa, odporność na składnię FTS5 w tekście od użytkownika, aktualizację indeksu po zmianie tytułu i usunięciu zadania oraz samą funkcję `ftsQuery`:

```dart nocheck
// Plik: packages/taskboard_server/test/search_test.dart
import 'package:taskboard_server/src/data/sqlite_repository.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  late SqliteRepository repo;
  late int projectId;

  setUp(() async {
    repo = testRepository();
    projectId = (await repo.createProject(const NewProject(name: 'Dom'))).id;
    for (final title in [
      'Żółty ser',
      'Kupić mleko',
      'Mleko owsiane',
      'Bilety do Łodzi',
      'Raport "Q4" AND podsumowanie',
    ]) {
      await repo.createTask(projectId, NewTask(title: title));
    }
  });

  Future<List<String>> search(String query) async => [
    for (final task in await repo.listTasks(projectId, query: query, limit: 10))
      task.title,
  ];

  test('bez polskich znaków i wielkości liter', () async {
    expect(await search('zolty'), ['Żółty ser']);
    expect(await search('LODZI'), ['Bilety do Łodzi']);
    expect(await search('łodzi'), ['Bilety do Łodzi']);
  });

  test('początek słowa i kilka słów naraz', () async {
    expect(await search('mle'), ['Kupić mleko', 'Mleko owsiane']);
    expect(await search('mleko ows'), ['Mleko owsiane']);
  });

  test('znaki specjalne FTS5 są zwykłym tekstem', () async {
    expect(await search('"Q4"'), ['Raport "Q4" AND podsumowanie']);
    expect(await search('AND'), ['Raport "Q4" AND podsumowanie']);
    // Niedomknięty cudzysłów nie psuje zapytania; tokenizer go pomija.
    expect(await search('mleko"'), ['Kupić mleko', 'Mleko owsiane']);
  });

  test('indeks nadąża za zmianami tytułu i usunięciami', () async {
    final task = (await repo.listTasks(
      projectId,
      query: 'ser',
      limit: 1,
    )).single;
    await repo.updateTask(task.id, const TaskPatch(title: 'Masło'));
    expect(await search('ser'), isEmpty);
    expect(await search('maslo'), ['Masło']);

    await repo.deleteTask(task.id);
    expect(await search('maslo'), isEmpty);
  });

  test('ftsQuery', () {
    expect(ftsQuery(null), isNull);
    expect(ftsQuery('   '), isNull);
    expect(ftsQuery('Łódź  "x"'), '"Lódź"* """x"""*');
  });
}
```

Handler przyjmuje parametr `q` (najwyżej 100 znaków) i przekazuje go do repozytorium. Limit długości to zwykła walidacja, a nie ochrona przed składnią FTS5; tym zajmuje się `ftsQuery`:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
         };
+        final search = query['q'];
+        if (search != null && search.length > 100) {
+          throw const BadRequest('q może mieć najwyżej 100 znaków');
+        }
         final cursor = query['cursor'];
@@ … @@
           done: done,
+          query: search,
           afterId: afterId,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (115 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/task_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/pagination.dart';
import '../http/routing.dart';

/// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
/// np. jego załączniki.
void addTaskRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
}) {
  Future<int> existingProject(String id) async {
    final projectId = int.parse(id);
    if (await repo.getProject(projectId) == null) {
      throw NotFound('Nie ma projektu $id');
    }
    return projectId;
  }

  api
    ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
      'GET': (Request request, String id) async {
        final projectId = await existingProject(id);
        final query = request.url.queryParameters;
        final done = switch (query['done']) {
          null => null,
          'true' => true,
          'false' => false,
          final other => throw BadRequest(
            'done musi być true albo false, jest: $other',
          ),
        };
        final search = query['q'];
        if (search != null && search.length > 100) {
          throw const BadRequest('q może mieć najwyżej 100 znaków');
        }
        final cursor = query['cursor'];
        final afterId = decodeCursor(cursor);
        if (cursor != null && afterId == null) {
          throw const BadRequest('Niepoprawny kursor');
        }
        final limit = parseLimit(query['limit']);

        // Pobieramy o jeden więcej, żeby wiedzieć, czy jest następna strona.
        final tasks = await repo.listTasks(
          projectId,
          done: done,
          query: search,
          afterId: afterId,
          limit: limit + 1,
        );
        final page = Page(
          items: tasks.take(limit).toList(),
          nextCursor: tasks.length > limit
              ? encodeCursor(tasks[limit - 1].id)
              : null,
        );
        return jsonResponse(page.toJson((task) => task.toJson()));
      },
      'POST': (Request request, String id) async {
        final projectId = await existingProject(id);
        final input = await readBody(
          request,
          NewTask.fromJson,
          validate: validateNewTask,
        );
        final task = await repo.createTask(projectId, input);
        return jsonResponse(
          task.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/tasks/${task.id}'},
        );
      },
    })
    ..methods('/tasks/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final task = await repo.getTask(int.parse(id));
        if (task == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(task.toJson());
      },
      'PATCH': (Request request, String id) async {
        final patch = await readBody(
          request,
          TaskPatch.fromJson,
          validate: validateTaskPatch,
        );
        try {
          final task = await repo.updateTask(int.parse(id), patch);
          if (task == null) throw NotFound('Nie ma zadania $id');
          return jsonResponse(task.toJson());
        } on VersionConflict catch (e) {
          throw Conflict(
            'Zadanie zmieniło się w międzyczasie: wysłano wersję '
            '${patch.version}, aktualna to ${e.current.version}',
          );
        }
      },
      'DELETE': (Request request, String id) async {
        final taskId = int.parse(id);
        if (!await repo.deleteTask(taskId)) {
          throw NotFound('Nie ma zadania $id');
        }
        await onTaskDeleted?.call(taskId);
        return Response(204);
      },
    });
}
```

</details>

Interfejs repozytorium dostał parametr `query`:

Plik `packages/taskboard_server/lib/src/data/repository.dart`:

```diff
   /// Zadania projektu o id większym niż [afterId], rosnąco po id.
+  /// [query] to słowa do wyszukania w tytule (każde jako początek słowa).
   Future<List<Task>> listTasks(
     int projectId, {
     bool? done,
+    String? query,
     int? afterId,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/repository.dart</code> (39 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/repository.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Dostęp do danych tablicy zadań. Handlery znają tylko ten interfejs,
/// więc magazyn danych (pamięć, SQLite) można podmienić bez ich zmiany.
abstract interface class TaskboardRepository {
  Future<List<Project>> listProjects();
  Future<Project?> getProject(int id);
  Future<Project> createProject(NewProject input);

  /// Usuwa projekt razem z zadaniami i zwraca identyfikatory usuniętych
  /// zadań (np. do posprzątania załączników) albo `null`, gdy projektu
  /// nie było.
  Future<List<int>?> deleteProject(int id);

  /// Zadania projektu o id większym niż [afterId], rosnąco po id.
  /// [query] to słowa do wyszukania w tytule (każde jako początek słowa).
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    String? query,
    int? afterId,
    required int limit,
  });
  Future<Task?> getTask(int id);
  Future<Task> createTask(int projectId, NewTask input);

  /// Zwraca `null`, gdy zadania nie ma. Gdy [TaskPatch.version] jest
  /// podane i różni się od wersji zadania, rzuca [VersionConflict].
  Future<Task?> updateTask(int id, TaskPatch patch);
  Future<bool> deleteTask(int id);
}

/// Zmiana oparta na nieaktualnej wersji zasobu.
final class VersionConflict implements Exception {
  final Task current;

  const VersionConflict(this.current);
}
```

</details>

Specyfikacja OpenAPI dostała parametr `q` w `GET /api/projects/{id}/tasks` (`_query('q', {'type': 'string', 'maxLength': 100})`). Klient ma parametr `search`, wysyłany jako `q` tylko wtedy, gdy jest podany:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
     bool? done,
+    String? search,
     String? cursor,
@@ … @@
       if (done != null) 'done': '$done',
+      'q': ?search,
       'cursor': ?cursor,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (152 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
import '../models/attachment.dart';
import '../models/page.dart';
import '../models/project.dart';
import '../models/task.dart';
import '../problem.dart';

/// Błąd zwrócony przez API: status `4xx` albo `5xx` z opisem [problem].
final class ApiException implements Exception {
  final Problem problem;

  const ApiException(this.problem);

  int get status => problem.status;

  @override
  String toString() => problem.toString();
}

/// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
/// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
class TaskboardApi {
  final Uri baseUrl;
  final http.Client _http;

  TaskboardApi(this.baseUrl, {http.Client? client})
    : _http = client ?? http.Client();

  void close() => _http.close();

  Future<Map<String, Object?>> health() async =>
      await _send('GET', healthPath) as Map<String, Object?>;

  Future<Map<String, Object?>> info() async =>
      await _send('GET', infoPath) as Map<String, Object?>;

  Future<List<Project>> listProjects() async => [
    for (final p in await _send('GET', '$apiPrefix/projects') as List)
      Project.fromJson(p as Map<String, Object?>),
  ];

  Future<Project> createProject(NewProject input) async => Project.fromJson(
    await _send('POST', '$apiPrefix/projects', input.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteProject(int id) =>
      _send('DELETE', '$apiPrefix/projects/$id');

  Future<Page<Task>> listTasks(
    int projectId, {
    bool? done,
    String? search,
    String? cursor,
    int? limit,
  }) async {
    final query = {
      if (done != null) 'done': '$done',
      'q': ?search,
      'cursor': ?cursor,
      if (limit != null) 'limit': '$limit',
    };
    final path = Uri(
      path: '$apiPrefix/projects/$projectId/tasks',
      queryParameters: query.isEmpty ? null : query,
    ).toString();
    return Page.fromJson(
      await _send('GET', path) as Map<String, Object?>,
      Task.fromJson,
    );
  }

  Future<Task> getTask(int id) async => Task.fromJson(
    await _send('GET', '$apiPrefix/tasks/$id') as Map<String, Object?>,
  );

  Future<Task> createTask(int projectId, NewTask input) async => Task.fromJson(
    await _send('POST', '$apiPrefix/projects/$projectId/tasks', input.toJson())
        as Map<String, Object?>,
  );

  Future<Task> updateTask(int id, TaskPatch patch) async => Task.fromJson(
    await _send('PATCH', '$apiPrefix/tasks/$id', patch.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');

  Future<List<Attachment>> listAttachments(int taskId) async => [
    for (final a
        in await _send('GET', '$apiPrefix/tasks/$taskId/attachments') as List)
      Attachment.fromJson(a as Map<String, Object?>),
  ];

  /// Wysyła plik jako `multipart/form-data` w polu `file`.
  Future<Attachment> uploadAttachment(
    int taskId,
    String filename,
    List<int> bytes,
  ) async {
    final request =
        http.MultipartRequest(
            'POST',
            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
          )
          ..files.add(
            http.MultipartFile.fromBytes('file', bytes, filename: filename),
          );
    return Attachment.fromJson(
      await _sendRequest(request) as Map<String, Object?>,
    );
  }

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) {
    final request = http.Request(method, baseUrl.resolve(path));
    if (body != null) {
      request.headers['content-type'] = 'application/json; charset=utf-8';
      request.body = jsonEncode(body);
    }
    return _sendRequest(request);
  }

  Future<Object?> _sendRequest(http.BaseRequest request) async {
    request.headers['accept'] = 'application/json';
    final response = await http.Response.fromStream(await _http.send(request));
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
  }

  Problem _problemFrom(http.Response response, String text) {
    final type = response.headers['content-type'] ?? '';
    if (type.startsWith(problemContentType)) {
      return Problem.fromJson(jsonDecode(text) as Map<String, Object?>);
    }
    // Błąd spoza naszego API, np. z proxy: budujemy opis ze statusu.
    return Problem(
      title: response.reasonPhrase ?? 'Błąd HTTP',
      status: response.statusCode,
      detail: text.isEmpty ? null : text,
    );
  }
}
```

</details>

A CLI opcję `--q`, przekazaną jako `search`:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
-  tasks <projekt> [--done=true|false]
+  tasks <projekt> [--done=true|false] [--q=słowa]
                                zadania projektu
@@ … @@
     ..addOption('due')
+    ..addOption('q')
     ..addOption('version');
@@ … @@
           },
+          search: args.option('q'),
           cursor: cursor,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (149 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] <polecenie>

  health                       stan serwera
  info                         wersja API i czas serwera
  projects                     lista projektów
  project-add <nazwa>          nowy projekt
  tasks <projekt> [--done=true|false] [--q=słowa]
                               zadania projektu
  task-add <projekt> <tytuł> [--due=2026-12-24T18:00:00Z]
                               nowe zadanie
  task-done <zadanie>          oznacz jako zrobione
  task-title <zadanie> <tytuł> [--version=N]
                               zmień tytuł (z wersją: tylko jeśli aktualna)
  task-rm <zadanie>            usuń zadanie
  attachments <zadanie>        załączniki zadania
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version');
  final ArgResults args;
  try {
    args = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln('${e.message}\n\n$_usage');
    exitCode = 64; // EX_USAGE
    return;
  }

  final api = TaskboardApi(Uri.parse(args.option('server')!));
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln('Błąd API: $e');
    exitCode = 1;
  } on FormatException catch (e) {
    stderr.writeln('Niepoprawny argument: ${e.message} (${e.source})');
    exitCode = 64; // EX_USAGE
  } on http.ClientException catch (e) {
    stderr.writeln('Nie można połączyć się z serwerem: ${e.message}');
    exitCode = 69; // EX_UNAVAILABLE
  } finally {
    api.close();
  }
}

Future<int> run(TaskboardApi api, ArgResults args) async {
  switch (args.rest) {
    case ['health']:
      final health = await api.health();
      print('status=${health['status']} apiVersion=${health['apiVersion']}');
    case ['info']:
      final info = await api.info();
      final serverTime = dateFromJson(info['serverTime']);
      final skew = DateTime.now().difference(serverTime);
      print(
        'apiVersion=${info['apiVersion']} '
        'serverTime=${info['serverTime']} '
        'różnica zegarów=${skew.inMilliseconds} ms',
      );
    case ['projects']:
      for (final project in await api.listProjects()) {
        print('${project.id}\t${project.name}');
      }
    case ['project-add', final name]:
      final project = await api.createProject(NewProject(name: name));
      print('Utworzono projekt ${project.id}: ${project.name}');
    case ['tasks', final projectId]:
      String? cursor;
      do {
        final page = await api.listTasks(
          int.parse(projectId),
          done: switch (args.option('done')) {
            null => null,
            final done => done == 'true',
          },
          search: args.option('q'),
          cursor: cursor,
        );
        page.items.forEach(printTask);
        cursor = page.nextCursor;
      } while (cursor != null);
    case ['task-add', final projectId, final title]:
      final task = await api.createTask(
        int.parse(projectId),
        NewTask(
          title: title,
          due: switch (args.option('due')) {
            null => null,
            final due => dateFromJson(due),
          },
        ),
      );
      printTask(task);
    case ['task-done', final id]:
      printTask(
        await api.updateTask(int.parse(id), const TaskPatch(done: true)),
      );
    case ['task-title', final id, final title]:
      final version = switch (args.option('version')) {
        null => null,
        final v => int.parse(v),
      };
      printTask(
        await api.updateTask(
          int.parse(id),
          TaskPatch(title: title, version: version),
        ),
      );
    case ['task-rm', final id]:
      await api.deleteTask(int.parse(id));
      print('Usunięto zadanie $id');
    case ['attachments', final id]:
      for (final a in await api.listAttachments(int.parse(id))) {
        print('${a.name}\t${a.contentType}\t${a.size} B');
      }
    case ['attach', final id, final path]:
      final file = File(path);
      final attachment = await api.uploadAttachment(
        int.parse(id),
        file.uri.pathSegments.last,
        await file.readAsBytes(),
      );
      print('Dołączono ${attachment.name} (${attachment.size} B)');
    default:
      stderr.writeln(_usage);
      return 64; // EX_USAGE
  }
  return 0;
}

void printTask(Task task) {
  final due = task.due == null ? '' : '  (termin: ${dateToJson(task.due!)})';
  print(
    '${task.id}\t[${task.done ? 'x' : ' '}] ${task.title}$due  v${task.version}',
  );
}
```

</details>

```
00:05 +87: All tests passed!
```

### Sprawdzenie

Na świeżej bazie serwer wykonuje oba kroki migracji:

```
Migracje schematu: 1, 2
Serwer nasłuchuje na http://127.0.0.1:8080
```

Na istniejącej bazie z modułu 3.4 wykonałby tylko krok 2, a `INSERT INTO tasks_fts ... SELECT ... FROM tasks` zaindeksowałby istniejące zadania.

```bash
dart run taskboard_client project-add Dom
for t in 'Żółty ser' 'Kupić mleko' 'Mleko owsiane' 'Bilety do Łodzi'; do
  dart run taskboard_client task-add 1 "$t"
done
dart run taskboard_client tasks 1 --q=zolty
dart run taskboard_client tasks 1 --q=mle
dart run taskboard_client tasks 1 --q='lodz bil'
```

```
1	[ ] Żółty ser  v1
2	[ ] Kupić mleko  v1
3	[ ] Mleko owsiane  v1
4	[ ] Bilety do Łodzi  v1
```

(Pierwsza linia to wynik pierwszego wyszukiwania, dwie kolejne drugiego, ostatnia trzeciego.)

```bash
ls data
```

```
taskboard.db
taskboard.db-shm
taskboard.db-wal
```

## 5. Baza w osobnym isolacie?

Gdy zapytania są z natury długie (raporty, eksporty, złożone agregacje) i indeksy nie pomagają, pracę z bazą można przenieść poza główny isolate:

- **`package:sqlite_async`** utrzymuje pulę połączeń w osobnych isolate'ach: jeden pisarz i kilku czytelników (tryb WAL pozwala czytać równolegle). API jest asynchroniczne (`await db.getAll(...)`).
- **Własny isolate** z połączeniem i komunikacją przez `SendPort`/`ReceivePort` (moduł 8.4 pierwszego samouczka). Uwaga: obiektu `Database` nie da się przekazać do innego isolate'u, bo to uchwyt do pamięci natywnej. Isolate musi otworzyć bazę sam.

Koszt: każde zapytanie to przesłanie argumentów i wyników między isolate'ami (kopiowanie danych) i kilkadziesiąt mikrosekund narzutu. Dla krótkich zapytań to więcej niż samo zapytanie. Dlatego interfejs repozytorium jest asynchroniczny od początku (moduł 2.2): gdy pomiary pokażą, że trzeba, implementację można zmienić bez dotykania handlerów. Dla tablicy zadań, z indeksami i stronicowaniem, jedno połączenie w głównym isolacie wystarcza.

Do diagnozy w produkcji przydaje się pomiar czasu zapytań i logowanie tych powyżej progu, np. 50 ms (moduł 8.1).

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Synchroniczne API | każde zapytanie blokuje isolate na czas wykonania | Wolne zapytanie spowalnia **wszystkie** żądania (moduł 0.1). |
| Diagnoza | `EXPLAIN QUERY PLAN` | `SCAN` = przegląd całej tabeli; `SEARCH ... USING INDEX` = indeks. |
| Indeksy | `CREATE INDEX` na kolumnach z `WHERE` i kluczach obcych | Funkcja na kolumnie (`project_id + 0`) wyłącza indeks. |
| WAL | `PRAGMA journal_mode = WAL` | Odczyty nie czekają na zapis. Obok bazy pojawiają się pliki `-wal` i `-shm`. |
| Trwałość | `PRAGMA synchronous = NORMAL` | W WAL bezpieczne dla spójności; przy awarii zasilania można stracić ostatnie transakcje. |
| Zajęta baza | `PRAGMA busy_timeout = 5000` | Bez tego drugi proces dostaje `SQLITE_BUSY` od razu. |
| Wyszukiwanie | FTS5 z `unicode61 remove_diacritics 2` | „ł” nie jest zdejmowane: zamień je samodzielnie. |
| Zapytanie FTS | słowa w cudzysłowie + `*` | Surowy tekst użytkownika w `MATCH` to błąd składni i `500`. |
| Osobny isolate | `sqlite_async` albo własny isolate z portami | Potrzebny dopiero, gdy zapytania trwają długo, a indeksy nie pomagają. |

## Podsumowanie

- Synchroniczne zapytanie blokuje cały serwer na czas wykonania. Indeksy i stronicowanie to pierwsza linia obrony.
- `EXPLAIN QUERY PLAN` pokazuje `SCAN` (cała tabela) albo `SEARCH ... USING INDEX`. Kolumny kluczy obcych potrzebują indeksów.
- Na serwerze: `journal_mode = WAL`, `synchronous = NORMAL`, `busy_timeout`. Pliki `-wal` i `-shm` należą do bazy.
- FTS5 z `remove_diacritics 2` wyszukuje bez polskich znaków, ale „ł” trzeba zamienić samemu. Tekst użytkownika zamienia się w słowa w cudzysłowie z `*`.
- Osobny isolate dla bazy to rozwiązanie dla długich zapytań. Asynchroniczny interfejs repozytorium pozwala je wprowadzić bez zmian w handlerach.

---

## Ćwiczenia

### Ćwiczenie 1: Czytanie planów (Przewidź wynik)

Tabela `tasks (id INTEGER PRIMARY KEY, project_id, title, done, due)` ma tylko indeks `tasks_by_project (project_id)`. Jaki plan dostanie każde zapytanie?

1. `SELECT * FROM tasks WHERE id = 7`
2. `SELECT * FROM tasks WHERE title = ?`
3. `SELECT * FROM tasks WHERE project_id = ? AND done = 0`
4. `SELECT * FROM tasks WHERE project_id = ? ORDER BY due`
5. `SELECT * FROM tasks WHERE project_id + 0 = ?`

<details><summary>Odpowiedź</summary>

```
SELECT * FROM tasks WHERE id = 7
  SEARCH tasks USING INTEGER PRIMARY KEY (rowid=?)
SELECT * FROM tasks WHERE title = ?
  SCAN tasks
SELECT * FROM tasks WHERE project_id = ? AND done = 0
  SEARCH tasks USING INDEX tasks_by_project (project_id=?)
SELECT * FROM tasks WHERE project_id = ? ORDER BY due
  SEARCH tasks USING INDEX tasks_by_project (project_id=?)
  USE TEMP B-TREE FOR ORDER BY
SELECT * FROM tasks WHERE project_id + 0 = ?
  SCAN tasks
```

1. Odczyt po kluczu głównym, najtańszy możliwy.
2. `SCAN`: nie ma indeksu na `title`.
3. Indeks zawęża wiersze do projektu, a warunek `done = 0` jest sprawdzany na tych wierszach. Dla projektów z setkami zadań to w zupełności wystarcza. Indeks złożony `(project_id, done)` opłaca się dopiero przy tysiącach zadań w projekcie.
4. Indeks dla `WHERE`, ale sortowanie po `due` w pamięci (`TEMP B-TREE`). Dla jednej strony zadań projektu jest tanie. Pomógłby indeks `(project_id, due)`.
5. `SCAN`: wyrażenie na kolumnie (`project_id + 0`) wyłącza indeks, bo indeks zna wartości `project_id`, a nie `project_id + 0`. Ten sam problem dają `lower(title) = ?` czy `date(due) = ?`.

</details>

### Ćwiczenie 2: Szybkie wyszukiwanie (Znajdź błąd)

```dart nocheck
final rows = db.select(
  'SELECT * FROM tasks WHERE id IN '
  '(SELECT rowid FROM tasks_fts WHERE tasks_fts MATCH ?)',
  ['$q*'],
);
```

Wartość idzie parametrem, więc SQL injection nie ma. Co jednak stanie się dla `q` równego `mleko OR`, `"Q4` albo `NEAR(a b)`? A dla `Łódź`?

<details><summary>Odpowiedź</summary>

Parametr chroni składnię **SQL**, ale `MATCH` ma własną składnię **FTS5**, a tekst trafia do niej bez zmian. `mleko OR*`, `"Q4*` i `NEAR(a b)*` to błędy składni FTS5: `SqliteException`, a więc `500`. Atakujący nie wykradnie tak danych, ale dowolny użytkownik może wywołać błąd serwera, a złożone zapytania z `NEAR` i wieloma `*` potrafią być kosztowne. `Łódź*` nie znajdzie niczego, bo w indeksie jest „lodz”. Funkcja `ftsQuery` rozwiązuje oba problemy: zamienia „ł” i ujmuje każde słowo w cudzysłów.

</details>

### Ćwiczenie 3: Indeks dla terminów (Zadanie)

Aplikacja dostaje widok „najbliższe terminy”: zadania projektu z ustawionym terminem, posortowane rosnąco po `due`, pierwsze 20. Napisz zapytanie, sprawdź jego plan przed i po dodaniu indeksu i zaproponuj krok migracji. Dlaczego **nie** dopisujesz indeksu do kroku 2?

<details><summary>Rozwiązanie</summary>

```sql
SELECT * FROM tasks
WHERE project_id = ? AND due IS NOT NULL
ORDER BY due
LIMIT 20;
```

Z samym `tasks_by_project` plan to `SEARCH ... USING INDEX tasks_by_project (project_id=?)` i `USE TEMP B-TREE FOR ORDER BY`: SQLite pobiera wszystkie zadania projektu i sortuje je w pamięci, żeby zwrócić 20. Krok migracji:

```sql
-- 3: najbliższe terminy
CREATE INDEX tasks_by_project_due ON tasks (project_id, due) WHERE due IS NOT NULL;
```

Teraz plan to `SEARCH tasks USING INDEX tasks_by_project_due (project_id=? AND due>?)` bez `TEMP B-TREE`: wiersze są czytane od razu w kolejności terminów i SQLite kończy po 20. `WHERE due IS NOT NULL` tworzy **indeks częściowy**: zadania bez terminu w ogóle do niego nie trafiają. Indeks jest mniejszy, a SQLite użyje go tylko dla zapytań z tym samym warunkiem.

Kroku 2 nie zmieniamy, bo bazy, które już go wykonały, nigdy nie dostałyby nowego indeksu (moduł 3.2, ćwiczenie 2). Zmiana schematu to zawsze nowy krok.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Optimistic locking](04-optimistic-locking.md) · **Następny moduł:** [Przegląd: Drift](06-drift.md) · [Spis treści](../README.md)
