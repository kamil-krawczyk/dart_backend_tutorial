---
id: "3.3"
title: "Repozytorium i transakcje"
difficulty: "intermediate"
section: "03-sqlite"
prerequisites:
  - "Schemat i migracje"
---

# 3.3 Repozytorium i transakcje

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Schemat i migracje](02-migracje.md)
- **Cele nauki:**
  1. Zaimplementować repozytorium na SQLite za tym samym interfejsem co repozytorium w pamięci
  2. Mapować wiersze bazy na modele i z powrotem, łącznie z `bool`, datami i `null`
  3. Używać transakcji tam, gdzie kilka instrukcji musi być atomowych, i rozumieć, dlaczego w transakcji nie wolno używać `await`
  4. Sprawdzać obie implementacje jednym zestawem testów kontraktowych
  5. Przełączyć serwer na trwałą bazę z migracjami przy starcie

---

## 1. Repozytorium SQLite

Mamy już bazę z kluczami obcymi (moduł 3.1) i schemat z migracjami (moduł 3.2), ale serwer nadal trzyma dane w `InMemoryRepository` i traci je przy każdym restarcie. W tym module podłączamy SQLite do serwera.

Większość pracy wykonał już interfejs `TaskboardRepository` z modułu 2.2. Handlery znają tylko jego, więc wystarczy napisać drugą implementację, `SqliteRepository`, i podać ją przy starcie zamiast repozytorium w pamięci. Handlery nie muszą wiedzieć, z którą implementacją rozmawiają.

### Co zbudujemy

1. **`SqliteRepository`** (sekcja 1): te same metody co w pamięci, ale jako zapytania SQL, plus mapowanie wierszy na modele.
2. **Transakcje** (sekcja 2): pomocnik `transaction` dla operacji z kilku instrukcji i pułapka, przez którą nie wolno w nim używać `await`.
3. **Testy kontraktowe** (sekcja 3): jeden zestaw testów dla każdej implementacji repozytorium. Repozytorium w pamięci po tej sekcji znika.
4. **Serwer na SQLite** (sekcja 4): ścieżka bazy w konfiguracji, migracje przy starcie i sprawdzenie, że dane przetrwają restart.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

### Jedna zmiana w interfejsie

Interfejs z modułu 2.2 zostaje bez zmian z jednym wyjątkiem: `deleteProject` zwraca teraz identyfikatory usuniętych zadań (albo `null`, gdy projektu nie było) zamiast `bool`. Dzięki temu handler może posprzątać ich załączniki, co rozwiązuje problem z ćwiczenia 3 modułu 2.5. Zmiana typu w interfejsie pociąga za sobą poprawki w kodzie, który go implementuje i używa. Pokazujemy je zaraz pod interfejsem.

Plik `packages/taskboard_server/lib/src/data/repository.dart`:

```diff
   Future<Project> createProject(NewProject input);
 
-  /// Zwraca `false`, gdy projektu nie było.
-  Future<bool> deleteProject(int id);
+  /// Usuwa projekt razem z zadaniami i zwraca identyfikatory usuniętych
+  /// zadań (np. do posprzątania załączników) albo `null`, gdy projektu
+  /// nie było.
+  Future<List<int>?> deleteProject(int id);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/repository.dart</code> (29 linii)</summary>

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
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    int? afterId,
    required int limit,
  });
  Future<Task?> getTask(int id);
  Future<Task> createTask(int projectId, NewTask input);

  /// Zwraca `null`, gdy zadania nie ma.
  Future<Task?> updateTask(int id, TaskPatch patch);
  Future<bool> deleteTask(int id);
}
```

</details>

### Co pociąga za sobą zmiana typu

Kompilator nie pozwoli zostawić starego `bool` w żadnym miejscu, które implementuje albo wywołuje `deleteProject`. Takie miejsca są trzy.

**Repozytorium w pamięci** implementuje ten sam interfejs, więc musi zwracać listę identyfikatorów. Potrzebujemy go jeszcze w tym module: testy kontraktowe z sekcji 3 uruchamiają się dla obu implementacji. Identyfikatory zbieramy, zanim usuniemy zadania z mapy:

Plik `packages/taskboard_server/lib/src/data/in_memory_repository.dart`:

```diff
   @override
-  Future<bool> deleteProject(int id) async {
+  Future<List<int>?> deleteProject(int id) async {
+    if (_projects.remove(id) == null) return null;
+    final taskIds = [
+      for (final task in _tasks.values)
+        if (task.projectId == id) task.id,
+    ];
     _tasks.removeWhere((_, task) => task.projectId == id);
-    return _projects.remove(id) != null;
+    return taskIds;
   }
```

**Handler `DELETE /projects/{id}`** dostaje listę zamiast `bool`. `null` nadal oznacza `404`, a każde usunięte zadanie trafia do funkcji zwrotnej `onTaskDeleted`. Działa ona tak samo jak w `addTaskRoutes` z modułu 2.5: trasy nie wiedzą nic o załącznikach, tylko informują, że zadanie zniknęło:

Plik `packages/taskboard_server/lib/src/routes/project_routes.dart`:

```diff
-void addProjectRoutes(Router api, TaskboardRepository repo) {
+/// [onTaskDeleted] dostaje identyfikator każdego zadania usuniętego
+/// razem z projektem.
+void addProjectRoutes(
+  Router api,
+  TaskboardRepository repo, {
+  Future<void> Function(int taskId)? onTaskDeleted,
+}) {
@@ … @@
       'DELETE': (Request request, String id) async {
-        if (!await repo.deleteProject(int.parse(id))) {
-          throw NotFound('Nie ma projektu $id');
+        final taskIds = await repo.deleteProject(int.parse(id));
+        if (taskIds == null) throw NotFound('Nie ma projektu $id');
+        for (final taskId in taskIds) {
+          await onTaskDeleted?.call(taskId);
         }
         return Response(204);
       },
```

**`buildHandler`** przekazuje trasom projektów tę samą funkcję, którą trasy zadań dostały w module 2.5, czyli metodę `deleteAll` magazynu załączników:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
-  addProjectRoutes(api, repository);
+  addProjectRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
   addTaskRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
```

Pliki są usuwane dopiero po zakończeniu transakcji w bazie, czyli w kolejności zalecanej w rozwiązaniu ćwiczenia 3 modułu 2.5. Zostaje też opisane tam ryzyko: jeśli serwer padnie między usunięciem danych a usunięciem plików, na dysku zostaną osierocone katalogi.

### Implementacja: `SqliteRepository`

Klasa ma trzy rodzaje elementów:

- **konstruktor** z połączeniem do bazy i opcjonalnym zegarem `now`; zegar podmieniają testy, żeby sprawdzać dokładne daty,
- **metody interfejsu**: każda to jedno zapytanie SQL, poza `deleteProject`, które potrzebuje transakcji (sekcja 2),
- **statyczne funkcje mapujące** `_project` i `_task`: wiersz bazy w `snake_case` → model w `camelCase`, z zamianą `0`/`1` na `bool` i tekstu na `DateTime`.

Większość metod to proste `SELECT`, `INSERT` i `DELETE`. Uwagi wymagają trzy miejsca.

**Lista zadań z opcjonalnymi filtrami.** Numerowane parametry `?1`, `?2` pozwalają użyć tej samej wartości kilka razy. `(?2 IS NULL OR done = ?2)` to filtr opcjonalny w jednym zapytaniu: gdy `done` jest `null`, warunek jest zawsze prawdziwy. Nie trzeba sklejać SQL-a z kawałków, co przy bardziej złożonych filtrach prowadzi do błędów i pokusy interpolacji (moduł 3.1).

```dart nocheck
    final rows = _db.select(
      '''
      SELECT * FROM tasks
      WHERE project_id = ?1
        AND (?2 IS NULL OR done = ?2)
        AND (?3 IS NULL OR id > ?3)
      ORDER BY id
      LIMIT ?4
      ''',
      [projectId, done, afterId, limit],
    );
```

**Częściowa zmiana jednym `UPDATE`.** `coalesce(?1, title)` zwraca pierwszy argument różny od `NULL`, czyli nową wartość albo starą. Termin wymaga osobnego parametru (`?3`: czy zmieniać), bo `NULL` jest dla niego poprawną nową wartością (moduł 2.2). `RETURNING *` oddaje od razu zmieniony wiersz, a gdy zadania nie ma, lista wierszy jest pusta i metoda zwraca `null`.

```dart nocheck
    final rows = _db.select(
      '''
      UPDATE tasks SET
        title = coalesce(?1, title),
        done = coalesce(?2, done),
        due = CASE WHEN ?3 THEN ?4 ELSE due END,
        version = version + 1,
        updated_at = ?5
      WHERE id = ?6
      RETURNING *
      ''',
      [
        patch.title?.trim(),
        patch.done,
        due != null,
        _date(due?.value),
        _timestamp(),
        id,
      ],
    );
```

**Mapowanie wiersza na model.** Wartości z bazy mają typ `Object?`, więc każdą trzeba rzutować. `done` przychodzi jako `0`/`1`, a daty jako tekst ISO 8601 (moduł 3.1), który zamienia `dateFromJson` ze wspólnego pakietu:

```dart nocheck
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
```

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/data/sqlite_repository.dart</code> (150 linii)</summary>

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
    int? afterId,
    required int limit,
  }) async {
    final rows = _db.select(
      '''
      SELECT * FROM tasks
      WHERE project_id = ?1
        AND (?2 IS NULL OR done = ?2)
        AND (?3 IS NULL OR id > ?3)
      ORDER BY id
      LIMIT ?4
      ''',
      [projectId, done, afterId, limit],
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
    // rośnie atomowo w bazie, nie w kodzie.
    final rows = _db.select(
      '''
      UPDATE tasks SET
        title = coalesce(?1, title),
        done = coalesce(?2, done),
        due = CASE WHEN ?3 THEN ?4 ELSE due END,
        version = version + 1,
        updated_at = ?5
      WHERE id = ?6
      RETURNING *
      ''',
      [
        patch.title?.trim(),
        patch.done,
        due != null,
        _date(due?.value),
        _timestamp(),
        id,
      ],
    );
    return rows.map(_task).firstOrNull;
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
```

</details>

Jeszcze kilka decyzji widocznych w pełnym pliku:

- **`RETURNING *`** w `INSERT` i `UPDATE` oddaje gotowy wiersz z identyfikatorem, wartościami domyślnymi i nową wersją. Bez tego potrzebne byłoby drugie zapytanie.
- **`version = version + 1` w SQL-u.** Gdyby wersję liczył Dart (odczyt, +1, zapis), dwa równoczesne żądania mogłyby obie odczytać wersję 1 i obie zapisać 2. W SQL-u zwiększenie jest częścią jednej, atomowej instrukcji. Moduł 3.4 rozwinie ten wątek.
- **`trim()` w repozytorium**, a nie tylko w walidacji: do bazy trafia oczyszczona wartość, bez względu na to, kto wywołał repozytorium.

## 2. Transakcje

Pojedyncza instrukcja SQL jest w SQLite zawsze atomowa. Transakcja jest potrzebna, gdy **kilka** instrukcji ma się wykonać razem albo wcale. W repozytorium robi to `deleteProject`: odczytuje identyfikatory zadań i usuwa projekt. Bez transakcji ktoś mógłby dodać zadanie między odczytem a `DELETE`. Usunęłaby je kaskada, ale handler nie wiedziałby o nim i nie posprzątałby jego załączników.

Pomocnik `transaction` to rozszerzenie (`extension`) typu `Database`, więc wywołuje się go jak metodę bazy: `_db.transaction(() { ... })`. Otwiera transakcję, wykonuje przekazaną funkcję i zatwierdza wynik albo, gdy funkcja rzuci wyjątek, wycofuje wszystko i przekazuje wyjątek dalej. Nietypowy jest tylko warunek `result is Future`; wyjaśnia go pułapka pod kodem.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/transactions.dart
import 'dart:async';

import 'package:sqlite3/sqlite3.dart';

extension Transactions on Database {
  /// Wykonuje [action] w transakcji: `COMMIT`, gdy się uda, `ROLLBACK`,
  /// gdy rzuci wyjątek.
  ///
  /// [action] musi być SYNCHRONICZNA. Serwer ma jedno połączenie z bazą,
  /// a `await` w środku transakcji oddałby sterowanie innym żądaniom,
  /// których zapytania trafiłyby do NASZEJ otwartej transakcji.
  T transaction<T>(T Function() action) {
    execute('BEGIN IMMEDIATE');
    try {
      final result = action();
      if (result is Future) {
        throw ArgumentError('Transakcja nie może zawierać kodu async');
      }
      execute('COMMIT');
      return result;
    } catch (_) {
      execute('ROLLBACK');
      rethrow;
    }
  }
}
```

`BEGIN IMMEDIATE` od razu rezerwuje prawo zapisu w bazie. Zwykłe `BEGIN` (`DEFERRED`) robi to dopiero przy pierwszym zapisie. Gdy dwa połączenia (np. dwa procesy, moduł 8.2) zaczną transakcje odczytem, a potem obie spróbują pisać, jedna dostanie błąd `SQLITE_BUSY`, którego nie da się naprawić czekaniem. Przy `IMMEDIATE` druga transakcja czeka na starcie (moduł 3.5, `busy_timeout`).

### Pułapka: `await` w transakcji

Serwer ma **jedno** połączenie z bazą, a transakcja to stan tego połączenia. Każde zapytanie wykonane w czasie, gdy transakcja jest otwarta, staje się jej częścią, **niezależnie od tego, które żądanie je wysłało**. Gdy handler w środku transakcji wykona `await`, pętla zdarzeń zajmie się innymi żądaniami (moduł 0.1), a ich zapytania wpadną do cudzej transakcji:

```dart
import 'package:sqlite3/sqlite3.dart';

final db = sqlite3.openInMemory()
  ..execute('CREATE TABLE log (msg TEXT NOT NULL) STRICT');

/// Żądanie A: transakcja, która w środku na coś czeka i się wycofuje.
Future<void> zadanieA() async {
  db.execute('BEGIN');
  db.execute("INSERT INTO log VALUES ('A: początek')");
  await Future<void>.delayed(const Duration(milliseconds: 10)); // np. HTTP
  db.execute('ROLLBACK'); // coś poszło nie tak
  print('A: wycofano swoją transakcję');
}

/// Żądanie B: zwykły zapis, który „się udał”.
Future<void> zadanieB() async {
  db.execute("INSERT INTO log VALUES ('B: ważny wpis')");
  print('B: zapisano, odpowiadam 201');
}

Future<void> main() async {
  await Future.wait([zadanieA(), zadanieB()]);
  final wpisy = db.select('SELECT msg FROM log').map((r) => r['msg']);
  print('w bazie: ${wpisy.toList()}');
}
// Oczekiwane wyjście:
// B: zapisano, odpowiadam 201
// A: wycofano swoją transakcję
// w bazie: []
```

Ten sam przebieg krok po kroku:

```mermaid
sequenceDiagram
    participant A as żądanie A
    participant DB as połączenie z bazą
    participant B as żądanie B
    A->>DB: BEGIN
    A->>DB: INSERT 'A: początek'
    Note over A: await, pętla zdarzeń<br/>oddaje sterowanie
    B->>DB: INSERT 'B: ważny wpis'
    Note over DB: transakcja A jest otwarta,<br/>więc wpis B trafia do niej
    B-->>B: odpowiedź 201
    A->>DB: ROLLBACK
    Note over DB: znikają oba wpisy
```

Żądanie B dostało potwierdzenie zapisu (klient zobaczyłby `201`), a jego wpis zniknął razem z wycofaną transakcją żądania A. Taki błąd jest niemal niemożliwy do odtworzenia w testach, bo zależy od dokładnego przeplotu żądań.

Dlatego `transaction` przyjmuje funkcję **synchroniczną** i odrzuca taką, która zwraca `Future`. To bezpiecznik dla oczywistej pomyłki. Ćwiczenie 1 pokazuje, dlaczego nie zabezpiecza w pełni. Zasada brzmi: transakcja zawiera tylko zapytania do bazy. Wszystko, na co trzeba czekać (HTTP, pliki), dzieje się przed nią albo po niej.

Testy pomocnika sprawdzają trzy zachowania: udana transakcja zapisuje wszystko, wyjątek wycofuje wszystko (i zamyka transakcję, co widać po `db.autocommit`), a funkcja `async` jest odrzucana. Wystarcza im goła baza w pamięci z jedną tabelą, bez schematu tablicy zadań:

```dart nocheck
// Plik: packages/taskboard_server/test/transactions_test.dart
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/data/transactions.dart';
import 'package:test/test.dart';

void main() {
  late Database db;

  setUp(() {
    db = sqlite3.openInMemory()..execute('CREATE TABLE t (x INTEGER) STRICT');
  });
  tearDown(() => db.close());

  int count() => db.select('SELECT count(*) AS n FROM t').single['n'] as int;

  test('udana transakcja zapisuje wszystko', () {
    db.transaction(() {
      db.execute('INSERT INTO t VALUES (1)');
      db.execute('INSERT INTO t VALUES (2)');
    });
    expect(count(), 2);
  });

  test('wyjątek wycofuje wszystko', () {
    expect(
      () => db.transaction(() {
        db.execute('INSERT INTO t VALUES (1)');
        throw StateError('bum');
      }),
      throwsStateError,
    );
    expect(count(), 0);
    expect(db.autocommit, isTrue); // transakcja zamknięta
  });

  test('kod async jest odrzucany', () {
    expect(
      () => db.transaction(() async => db.execute('INSERT INTO t VALUES (1)')),
      throwsArgumentError,
    );
    expect(count(), 0);
  });
}
```

## 3. Testy kontraktowe

Repozytorium w pamięci i repozytorium SQLite obiecują to samo. Najlepszy sposób, żeby to sprawdzić, to **jeden zestaw testów** uruchamiany dla każdej implementacji:

```dart nocheck
final implementations = <String, TaskboardRepository Function()>{
  'w pamięci': () => InMemoryRepository(now: now),
  'SQLite': () { ... },
};
implementations.forEach((name, create) {
  group(name, () => repositoryContract(create));
});
```

Dla obu implementacji przechodziło 12 testów. Potem dopisałem test „nazwy i tytuły bez białych znaków na brzegach”:

```
00:00 +2 -1: w pamięci nazwy i tytuły bez białych znaków na brzegach [E]
  Expected: 'Praca'
    Actual: '  Praca '
```

Repozytorium SQLite przycina spacje, a repozytorium w pamięci nie. Bez testu kontraktowego ta różnica wyszłaby dopiero wtedy, gdy ktoś przełączyłby implementację i zauważył inne dane.

W tym miejscu repozytorium w pamięci kończy swoją rolę: SQLite w pamięci (`:memory:`) jest równie szybkie w testach i zachowuje się dokładnie jak produkcja. Usuwamy `in_memory_repository.dart`, a w mapie implementacji zostaje SQLite. Struktura testów zostaje: gdy w przyszłości dojdzie np. repozytorium PostgreSQL (moduł 10.1), wystarczy dopisać jedną linię.

Plik ma dwie części. `main` buduje mapę implementacji i dla każdej tworzy grupę testów. Każda implementacja to funkcja, która tworzy świeże repozytorium: dla SQLite to nowa baza w pamięci z migracjami, zamykana po teście przez `addTearDown`. Funkcja `repositoryContract` zawiera same scenariusze i nie wie, którą implementację sprawdza: projekty, wartości domyślne nowego zadania, przycinanie spacji, filtry i kursor listy, częściową zmianę z licznikiem wersji oraz oba rodzaje usuwania.

```dart nocheck
// Plik: packages/taskboard_server/test/repository_contract_test.dart
import 'package:taskboard_server/src/data/database.dart';
import 'package:taskboard_server/src/data/migrations.dart';
import 'package:taskboard_server/src/data/repository.dart';
import 'package:taskboard_server/src/data/sqlite_repository.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

final clock = DateTime.utc(2026, 12, 3, 12);
DateTime now() => clock;

/// Ten sam zestaw scenariuszy dla każdej implementacji repozytorium.
void main() {
  final implementations = <String, TaskboardRepository Function()>{
    'SQLite': () {
      final db = openDatabase(':memory:');
      migrate(db);
      addTearDown(db.close);
      return SqliteRepository(db, now: now);
    },
  };
  implementations.forEach((name, create) {
    group(name, () => repositoryContract(create));
  });
}

void repositoryContract(TaskboardRepository Function() create) {
  late TaskboardRepository repo;
  late Project project;

  setUp(() async {
    repo = create();
    project = await repo.createProject(const NewProject(name: 'Dom'));
  });

  test('projekt: utworzenie i odczyt', () async {
    expect(project.name, 'Dom');
    expect(project.createdAt, clock);
    expect((await repo.getProject(project.id))?.name, 'Dom');
    expect(await repo.getProject(999), isNull);
    expect([for (final p in await repo.listProjects()) p.id], [project.id]);
  });

  test('nowe zadanie: wartości domyślne', () async {
    final task = await repo.createTask(
      project.id,
      NewTask(title: 'Mleko', due: DateTime.utc(2026, 12, 24)),
    );
    expect(task.projectId, project.id);
    expect(task.done, isFalse);
    expect(task.version, 1);
    expect(task.due, DateTime.utc(2026, 12, 24));
    expect(task.updatedAt, clock);
    expect((await repo.getTask(task.id))?.title, 'Mleko');
  });

  test('nazwy i tytuły bez białych znaków na brzegach', () async {
    final p = await repo.createProject(const NewProject(name: '  Praca '));
    final t = await repo.createTask(p.id, const NewTask(title: ' Raport\n'));
    expect(p.name, 'Praca');
    expect(t.title, 'Raport');
  });

  test('lista: filtr, kursor i limit', () async {
    final ids = [
      for (var i = 0; i < 5; i++)
        (await repo.createTask(project.id, NewTask(title: 'Z$i'))).id,
    ];
    await repo.updateTask(ids[1], const TaskPatch(done: true));

    List<int> idsOf(List<Task> tasks) => [for (final t in tasks) t.id];
    expect(
      idsOf(await repo.listTasks(project.id, limit: 2)),
      ids.sublist(0, 2),
    );
    expect(
      idsOf(await repo.listTasks(project.id, afterId: ids[2], limit: 10)),
      ids.sublist(3),
    );
    expect(idsOf(await repo.listTasks(project.id, done: true, limit: 10)), [
      ids[1],
    ]);
    expect(
      (await repo.listTasks(project.id, done: false, limit: 10)).length,
      4,
    );
  });

  test('PATCH zmienia tylko podane pola i zwiększa wersję', () async {
    final task = await repo.createTask(
      project.id,
      NewTask(title: 'Mleko', due: DateTime.utc(2026, 12, 24)),
    );
    final renamed = await repo.updateTask(
      task.id,
      const TaskPatch(title: 'Ser'),
    );
    expect(renamed?.title, 'Ser');
    expect(renamed?.due, DateTime.utc(2026, 12, 24));
    expect(renamed?.version, 2);

    final cleared = await repo.updateTask(
      task.id,
      const TaskPatch(due: (value: null)),
    );
    expect(cleared?.due, isNull);
    expect(cleared?.title, 'Ser');
    expect(cleared?.version, 3);

    expect(await repo.updateTask(999, const TaskPatch(done: true)), isNull);
  });

  test('usunięcie zadania', () async {
    final task = await repo.createTask(project.id, const NewTask(title: 'x'));
    expect(await repo.deleteTask(task.id), isTrue);
    expect(await repo.deleteTask(task.id), isFalse);
    expect(await repo.getTask(task.id), isNull);
  });

  test('usunięcie projektu zwraca usunięte zadania', () async {
    final a = await repo.createTask(project.id, const NewTask(title: 'a'));
    final b = await repo.createTask(project.id, const NewTask(title: 'b'));
    expect(await repo.deleteProject(project.id), unorderedEquals([a.id, b.id]));
    expect(await repo.getTask(a.id), isNull);
    expect(await repo.deleteProject(project.id), isNull);
  });
}
```

Zegar jest stały (`now: now`), więc test może sprawdzić dokładne wartości `createdAt` i `updatedAt`.

## 4. Serwer na SQLite

Repozytorium jest gotowe i przetestowane. Zostaje podłączyć je do serwera: konfiguracja musi wiedzieć, gdzie leży plik bazy, a start serwera musi otworzyć bazę i uruchomić migracje.

### Konfiguracja: `DATABASE`

Konfiguracja dostaje ścieżkę bazy ze zmiennej `DATABASE`, domyślnie plik `taskboard.db` w katalogu danych. Domyślnej wartości nie da się zapisać jako zwykłej wartości domyślnej parametru, bo zależy od innego pola (`dataDir`). Dlatego konstruktor przyjmuje `String? databasePath` i wylicza pole na liście inicjalizacyjnej:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final int maxBodyBytes;
 
+  /// Plik bazy SQLite; `:memory:` daje bazę w pamięci.
+  final String databasePath;
+
   const ServerConfig({
@@ … @@
     this.maxBodyBytes = 10 * 1024 * 1024,
-  });
+    String? databasePath,
+  }) : databasePath = databasePath ?? '$dataDir/taskboard.db';
 
-  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR` i `MAX_BODY_BYTES`.
+  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`
+  /// i `DATABASE`.
@@ fromEnvironment @@
       maxBodyBytes: number('MAX_BODY_BYTES', 1024, 1 << 30) ?? 10 * 1024 * 1024,
+      databasePath: text('DATABASE'),
     );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (63 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/config.dart
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

/// Konfiguracja serwera odczytana ze zmiennych środowiskowych.
class ServerConfig {
  final InternetAddress host;
  final int port;

  /// Katalog z plikami statycznymi serwowanymi pod `/` albo `null`.
  final String? publicDir;

  /// Katalog na dane serwera: załączniki, a od sekcji 3 baza danych.
  final String dataDir;

  /// Największa dopuszczalna treść żądania w bajtach.
  final int maxBodyBytes;

  /// Plik bazy SQLite; `:memory:` daje bazę w pamięci.
  final String databasePath;

  const ServerConfig({
    required this.host,
    required this.port,
    this.publicDir,
    this.dataDir = 'data',
    this.maxBodyBytes = 10 * 1024 * 1024,
    String? databasePath,
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`
  /// i `DATABASE`.
  /// Przyjmuje mapę zamiast sięgać do `Platform.environment`, żeby dało się
  /// ją przetestować.
  factory ServerConfig.fromEnvironment(Map<String, String> env) {
    String? text(String name) => switch (env[name]) {
      null || '' => null,
      final value => value,
    };
    int? number(String name, int min, int max) => switch (text(name)) {
      null => null,
      final value => switch (int.tryParse(value)) {
        final n? when n >= min && n <= max => n,
        _ => throw FormatException('$name musi być liczbą $min–$max', value),
      },
    };

    return ServerConfig(
      host: switch (text('HOST')) {
        null => InternetAddress.loopbackIPv4,
        final value =>
          InternetAddress.tryParse(value) ??
              (throw FormatException('HOST musi być adresem IP', value)),
      },
      port: number('PORT', 0, 65535) ?? defaultPort,
      publicDir: text('PUBLIC_DIR'),
      dataDir: text('DATA_DIR') ?? 'data',
      maxBodyBytes: number('MAX_BODY_BYTES', 1024, 1 << 30) ?? 10 * 1024 * 1024,
      databasePath: text('DATABASE'),
    );
  }
}
```

</details>

Test nowego pola sprawdza wszystkie trzy przypadki: wartość domyślną, wartość zależną od `DATA_DIR` i jawną ścieżkę:

Plik `packages/taskboard_server/test/config_test.dart`:

```diff
       throwsFormatException,
     );
   });
+
+  test('baza domyślnie w DATA_DIR', () {
+    expect(ServerConfig.fromEnvironment({}).databasePath, 'data/taskboard.db');
+    expect(
+      ServerConfig.fromEnvironment({'DATA_DIR': '/srv/tb'}).databasePath,
+      '/srv/tb/taskboard.db',
+    );
+    expect(
+      ServerConfig.fromEnvironment({'DATABASE': ':memory:'}).databasePath,
+      ':memory:',
+    );
+  });
 }
```

### Start serwera: baza i migracje

`main` tworzy katalog danych, otwiera bazę i uruchamia migracje, zanim zbuduje handler. Repozytorium w pamięci zastępuje `SqliteRepository` na otwartej bazie. Baza w wersji nowszej niż program (moduł 3.2) kończy start z kodem 78, tym samym co błędna konfiguracja:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
     return;
   }
 
+  Directory(config.dataDir).createSync(recursive: true);
+  final db = openDatabase(config.databasePath);
+  try {
+    final applied = migrate(db);
+    if (applied.isNotEmpty) print('Migracje schematu: ${applied.join(', ')}');
+  } on StateError catch (e) {
+    stderr.writeln('Błąd bazy danych: ${e.message}');
+    db.close();
+    exitCode = 78;
+    return;
+  }
+
   final handler = buildHandler(
-    repository: InMemoryRepository(),
+    repository: SqliteRepository(db),
     attachments: AttachmentStore(config.dataDir),
```

`migrate` zgłasza wyjątkiem `StateError` dwie sytuacje z modułu 3.2: bazę nowszą niż program i krok naruszający klucze obce. Obie zamieniamy na czytelny komunikat. Błąd SQL w samym kroku migracji (`SqliteException`) nie jest łapany, więc przerwie start z pełnym śladem stosu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (44 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

Future<void> main() async {
  final ServerConfig config;
  try {
    config = ServerConfig.fromEnvironment(Platform.environment);
  } on FormatException catch (e) {
    stderr.writeln('Błędna konfiguracja: ${e.message} (podano: ${e.source})');
    exitCode = 78; // EX_CONFIG
    return;
  }
  if (config.publicDir case final dir? when !Directory(dir).existsSync()) {
    stderr.writeln(
      'Błędna konfiguracja: PUBLIC_DIR nie istnieje (podano: $dir)',
    );
    exitCode = 78;
    return;
  }

  Directory(config.dataDir).createSync(recursive: true);
  final db = openDatabase(config.databasePath);
  try {
    final applied = migrate(db);
    if (applied.isNotEmpty) print('Migracje schematu: ${applied.join(', ')}');
  } on StateError catch (e) {
    stderr.writeln('Błąd bazy danych: ${e.message}');
    db.close();
    exitCode = 78;
    return;
  }

  final handler = buildHandler(
    repository: SqliteRepository(db),
    attachments: AttachmentStore(config.dataDir),
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
  );
  final server = await shelf_io.serve(handler, config.host, config.port);
  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
}
```

</details>

`Directory(...).createSync` i synchroniczne otwarcie bazy w `main` są w porządku, bo serwer jeszcze nie przyjmuje żądań.

Tryb deweloperski otwiera bazę **raz**, poza funkcją `build`. Hot reload przebudowuje handler, ale połączenie i dane zostają:

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
   final config = ServerConfig.fromEnvironment(Platform.environment);
-  // Repozytorium tworzymy raz: hot reload nie kasuje danych.
-  final repository = InMemoryRepository();
+  Directory(config.dataDir).createSync(recursive: true);
+  // Baza i magazyn plików powstają raz: hot reload nie zamyka połączenia.
+  final db = openDatabase(config.databasePath);
+  migrate(db);
+  final repository = SqliteRepository(db);
   final attachments = AttachmentStore(config.dataDir);
```

W trybie deweloperskim migracje nie mają osobnej obsługi błędu: wyjątek po prostu zatrzyma program.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (38 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

Future<void> main() async {
  final config = ServerConfig.fromEnvironment(Platform.environment);
  Directory(config.dataDir).createSync(recursive: true);
  // Baza i magazyn plików powstają raz: hot reload nie zamyka połączenia.
  final db = openDatabase(config.databasePath);
  migrate(db);
  final repository = SqliteRepository(db);
  final attachments = AttachmentStore(config.dataDir);
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
  );

  var handler = build();
  await HotReloader.create(
    onAfterReload: (ctx) {
      handler = build(); // routing zbudowany od nowa, z nowym kodem
      print('Hot reload: ${ctx.result.name}');
    },
  );

  final server = await shelf_io.serve(
    (Request request) => handler(request),
    config.host,
    config.port,
  );
  print('Serwer (dev) na http://${server.address.host}:${server.port}');
}
```

</details>

### Eksporty i pomocnik testowy

Biblioteka pakietu eksportuje teraz to, czego potrzebują `main`, `dev.dart` i testy. Z migracji wystawiamy tylko funkcję `migrate` (`show migrate`); lista kroków zostaje wewnętrzna, a testy migracji importują plik bezpośrednio. Eksport repozytorium w pamięci znika razem z jego plikiem:

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/config.dart';
-export 'src/data/in_memory_repository.dart';
+export 'src/data/database.dart';
+export 'src/data/migrations.dart' show migrate;
 export 'src/data/repository.dart';
+export 'src/data/sqlite_repository.dart';
 export 'src/files/attachment_store.dart' show AttachmentStore;
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (11 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/app.dart';
export 'src/config.dart';
export 'src/data/database.dart';
export 'src/data/migrations.dart' show migrate;
export 'src/data/repository.dart';
export 'src/data/sqlite_repository.dart';
export 'src/files/attachment_store.dart' show AttachmentStore;
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

</details>

Pomocnik testowy `testHandler` (moduł 2.5) tworzył dotąd nowe repozytorium w pamięci. Teraz tworzy świeżą bazę SQLite w pamięci ze schematem, dzięki nowej funkcji `testRepository`. Testy, które wołają `testHandler()`, nie wymagają żadnej zmiany:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
 import 'package:taskboard_server/taskboard_server.dart';
 
-/// Handler aplikacji do testów: repozytorium w pamięci i załączniki
-/// w świeżym katalogu tymczasowym.
+/// Repozytorium na świeżej bazie SQLite w pamięci, ze schematem.
+SqliteRepository testRepository() {
+  final db = openDatabase(':memory:');
+  migrate(db);
+  return SqliteRepository(db);
+}
+
+/// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
+/// katalogu tymczasowym.
 Handler testHandler({
@@ … @@
 }) => buildHandler(
-  repository: repository ?? InMemoryRepository(),
+  repository: repository ?? testRepository(),
   attachments: AttachmentStore(
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (27 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/helpers.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';

/// Repozytorium na świeżej bazie SQLite w pamięci, ze schematem.
SqliteRepository testRepository() {
  final db = openDatabase(':memory:');
  migrate(db);
  return SqliteRepository(db);
}

/// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
/// katalogu tymczasowym.
Handler testHandler({
  TaskboardRepository? repository,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
}) => buildHandler(
  repository: repository ?? testRepository(),
  attachments: AttachmentStore(
    Directory.systemTemp.createTempSync('taskboard_test').path,
  ),
  publicDir: publicDir,
  maxBodyBytes: maxBodyBytes,
);
```

</details>

Plik bazy i załączniki nie powinny trafić do repozytorium:

```
# Plik: .gitignore
.dart_tool/
.env
data/
*.db
*.db-*
```

Pełny plik testów konfiguracji z nowym testem ścieżki bazy:

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/config_test.dart</code> (41 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/config_test.dart
import 'dart:io';

import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

void main() {
  test('domyślnie localhost:8080', () {
    final config = ServerConfig.fromEnvironment({});
    expect(config.host, InternetAddress.loopbackIPv4);
    expect(config.port, 8080);
  });

  test('HOST i PORT ze zmiennych środowiskowych', () {
    final config = ServerConfig.fromEnvironment({
      'HOST': '0.0.0.0',
      'PORT': '9000',
    });
    expect(config.host, InternetAddress.anyIPv4);
    expect(config.port, 9000);
  });

  test('błędny PORT to FormatException', () {
    expect(
      () => ServerConfig.fromEnvironment({'PORT': '99999'}),
      throwsFormatException,
    );
  });

  test('baza domyślnie w DATA_DIR', () {
    expect(ServerConfig.fromEnvironment({}).databasePath, 'data/taskboard.db');
    expect(
      ServerConfig.fromEnvironment({'DATA_DIR': '/srv/tb'}).databasePath,
      '/srv/tb/taskboard.db',
    );
    expect(
      ServerConfig.fromEnvironment({'DATABASE': ':memory:'}).databasePath,
      ':memory:',
    );
  });
}
```

</details>

```
00:05 +77: All tests passed!
```

### Sprawdzenie: dane przetrwają restart

```bash
dart run taskboard_server:server
```

```
Migracje schematu: 1
Serwer nasłuchuje na http://127.0.0.1:8080
```

```bash
dart run taskboard_client project-add Dom
dart run taskboard_client task-add 1 'Kupić mleko' --due=2026-12-24T18:00:00Z
dart run taskboard_client task-add 1 '  Wynieść śmieci  '
dart run taskboard_client task-done 1
```

Zatrzymaj serwer (`Ctrl+C`) i uruchom ponownie. Tym razem nie ma komunikatu o migracjach, bo schemat jest aktualny:

```
Serwer nasłuchuje na http://127.0.0.1:8080
```

```bash
dart run taskboard_client tasks 1
```

```
1	[x] Kupić mleko  (termin: 2026-12-24T18:00:00.000Z)
2	[ ] Wynieść śmieci
```

I podgląd bazy z CLI (moduł 0.2):

```bash
sqlite3 data/taskboard.db 'PRAGMA user_version' '.tables'
sqlite3 -box data/taskboard.db 'SELECT id, title, done, due, version FROM tasks'
```

```
1
projects     tasks
╭────┬────────────────┬──────┬──────────────────────────┬─────────╮
│ id │     title      │ done │           due            │ version │
╞════╪════════════════╪══════╪══════════════════════════╪═════════╡
│  1 │ Kupić mleko    │    1 │ 2026-12-24T18:00:00.000Z │       2 │
│  2 │ Wynieść śmieci │    0 │                          │       1 │
╰────┴────────────────┴──────┴──────────────────────────┴─────────╯
```

Spacje wokół „Wynieść śmieci” zniknęły w repozytorium, a `version` pierwszego zadania wynosi 2 po oznaczeniu go jako zrobione.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Mapowanie | statyczne funkcje `Row → Task`, `snake_case` → `camelCase` | `done` w bazie to `0`/`1`, daty to tekst. |
| Zapis z odczytem | `INSERT/UPDATE ... RETURNING *` | Jedno zapytanie zamiast dwóch. |
| Częściowa zmiana | `SET title = coalesce(?, title)` | `coalesce` nie odróżni „usuń” od „bez zmian”, stąd osobny parametr dla `due`. |
| Licznik wersji | `version = version + 1` w SQL-u | Liczony w bazie, a nie w kodzie Darta: atomowo. |
| Transakcja | `db.transaction(() { ... })` z `BEGIN IMMEDIATE` | **Żadnego `await` w środku.** Jedno połączenie = cudze zapytania trafią do twojej transakcji. |
| Testy | ten sam zestaw scenariuszy dla każdej implementacji | Kontrakt wyłapie różnice, np. przycinanie spacji. |
| Testy na bazie | `openDatabase(':memory:')` + `migrate` | Świeża baza w każdym teście, w milisekundach. |

## Podsumowanie

- Repozytorium SQLite implementuje ten sam interfejs co wersja w pamięci, więc handlery nie musiały się dowiadywać o SQLite. Zmieniła się tylko obsługa `DELETE /projects/{id}`, bo `deleteProject` zwraca teraz identyfikatory usuniętych zadań, a ich załączniki sprząta `onTaskDeleted`.
- `RETURNING *`, numerowane parametry i `coalesce` pozwalają robić zmiany jednym zapytaniem, a licznik wersji liczy baza.
- Transakcja jest potrzebna, gdy kilka instrukcji musi być atomowych. `BEGIN IMMEDIATE` rezerwuje zapis od razu.
- Na jednym połączeniu `await` w transakcji wpuszcza do niej zapytania innych żądań. Transakcja zawiera tylko synchroniczne zapytania do bazy.
- Testy kontraktowe sprawdzają każdą implementację tym samym zestawem scenariuszy i wyłapują różnice w zachowaniu.
- Serwer otwiera bazę i uruchamia migracje przy starcie. Dane przetrwają restart.

---

## Ćwiczenia

### Ćwiczenie 1: Co przetrwa? (Przewidź wynik)

Program używa pomocnika `transaction` z tego modułu, ale przekazuje mu funkcję `async`:

```dart
import 'package:sqlite3/sqlite3.dart';

extension on Database {
  T transaction<T>(T Function() action) {
    execute('BEGIN IMMEDIATE');
    try {
      final result = action();
      if (result is Future) {
        throw ArgumentError('Transakcja nie może zawierać kodu async');
      }
      execute('COMMIT');
      return result;
    } catch (_) {
      execute('ROLLBACK');
      rethrow;
    }
  }
}

Future<void> main() async {
  final db = sqlite3.openInMemory()
    ..execute('CREATE TABLE log (msg TEXT NOT NULL) STRICT');

  try {
    db.transaction(() async {
      db.execute("INSERT INTO log VALUES ('przed await')");
      await Future<void>.delayed(Duration.zero);
      db.execute("INSERT INTO log VALUES ('po await')");
    });
  } on ArgumentError catch (e) {
    print('błąd: ${e.message}');
  }
  await Future<void>.delayed(const Duration(milliseconds: 10));
  print(db.select('SELECT msg FROM log').map((r) => r['msg']).toList());
}
```

<details><summary>Odpowiedź</summary>

```
błąd: Transakcja nie może zawierać kodu async
[po await]
```

Funkcja `async` wykonuje się synchronicznie aż do pierwszego `await`, więc „przed await” trafia do transakcji. Potem zwraca `Future`, pomocnik to wykrywa, wycofuje transakcję i rzuca `ArgumentError`. Reszta funkcji wykonuje się jednak **później**, już po wycofaniu, bez transakcji, w trybie automatycznego zatwierdzania. „Po await” zostaje w bazie.

Bezpiecznik wykrywa pomyłkę od razu, więc wyjdzie w pierwszym teście, ale nie cofa skutków dalszej części funkcji. Dlatego zasada „żadnego `async` w transakcji” obowiązuje niezależnie od bezpiecznika.

</details>

### Ćwiczenie 2: Licznik w Darcie (Znajdź błąd)

```dart nocheck
Future<Task?> markDone(int id) async {
  final task = await getTask(id);
  if (task == null) return null;
  await audit.log('Zadanie $id oznaczone jako zrobione'); // zapis do zewnętrznej usługi
  _db.execute(
    'UPDATE tasks SET done = 1, version = ? WHERE id = ?',
    [task.version + 1, id],
  );
  return getTask(id);
}
```

Dwie osoby jednocześnie wywołują `markDone(7)` dla zadania w wersji 3, a trzecia w tym samym czasie zmienia jego tytuł przez `updateTask`. Jaka będzie wersja zadania na końcu i co może pójść nie tak?

<details><summary>Odpowiedź</summary>

Oba wywołania `markDone` odczytują wersję 3, a potem czekają na `audit.log`. W tym czasie `updateTask` zmienia tytuł i ustawia wersję 4 (w SQL-u, atomowo). Gdy wrócą wywołania `markDone`, każde zapisze `version = 4`, czyli 3 + 1 z odczytu. Po trzech zmianach wersja wynosi 4 zamiast 6. Dwie różne treści zadania miały więc tę samą wersję 4, a klient, który zapamiętał wersję 4 po zmianie tytułu, uzna nowy stan (ze zmienionym `done`) za znany i go nie pobierze. To zjawisko nazywa się **utraconą aktualizacją** (*lost update*).

Poprawka: `version = version + 1` w SQL-u, jak w `updateTask`, i `RETURNING *` zamiast drugiego `getTask`. Ogólna zasada: nie licz w Darcie wartości, które baza może policzyć sama w jednej instrukcji, zwłaszcza gdy między odczytem a zapisem jest `await`.

</details>

### Ćwiczenie 3: Kopia projektu (Zadanie)

Dodaj do `SqliteRepository` metodę `Future<Project?> copyProject(int id, String name)`, która tworzy nowy projekt o podanej nazwie i kopiuje do niego wszystkie zadania źródłowego projektu jako **niezrobione**, w wersji 1. Gdy projektu źródłowego nie ma, zwraca `null`. Całość ma być atomowa.

<details><summary>Rozwiązanie</summary>

```dart nocheck
Future<Project?> copyProject(int id, String name) async =>
    _db.transaction(() {
      if (_db.select('SELECT 1 FROM projects WHERE id = ?', [id]).isEmpty) {
        return null;
      }
      final copy = _project(
        _db.select(
          'INSERT INTO projects (name, created_at) VALUES (?, ?) RETURNING *',
          [name.trim(), _timestamp()],
        ).single,
      );
      _db.execute(
        '''
        INSERT INTO tasks (project_id, title, due, updated_at)
        SELECT ?, title, due, ? FROM tasks WHERE project_id = ? ORDER BY id
        ''',
        [copy.id, _timestamp(), id],
      );
      return copy;
    });
```

`INSERT ... SELECT` kopiuje wszystkie zadania jedną instrukcją, bez przenoszenia danych do Darta. `done` i `version` dostają wartości domyślne ze schematu (`0` i `1`). Transakcja gwarantuje, że przy błędzie (np. złamanym `CHECK` w nazwie) nie zostanie pusty projekt bez zadań. Sprawdziłem to rozwiązanie testem: projekt z zadaniami `a` i zrobionym `b` daje kopię `[a:false:1, b:false:1]`, a dla nieistniejącego projektu wynik to `null`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Schemat i migracje](02-migracje.md) · **Następny moduł:** [Optimistic locking](04-optimistic-locking.md) · [Spis treści](../README.md)
