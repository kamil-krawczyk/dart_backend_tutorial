---
id: "3.4"
title: "Optimistic locking"
difficulty: "intermediate"
section: "03-sqlite"
prerequisites:
  - "Repozytorium i transakcje"
---

# 3.4 Optimistic locking

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Repozytorium i transakcje](03-repozytorium.md)
- **Cele nauki:**
  1. Rozpoznawać problem utraconej aktualizacji przy równoczesnej edycji przez wielu użytkowników
  2. Wykrywać nieaktualne zmiany numerem wersji zasobu (*optimistic locking*) i odpowiadać `409 Conflict`
  3. Zaimplementować warunek wersji w jednym zapytaniu SQL, bez transakcji i bez blokad
  4. Wiedzieć, jak klient powinien zareagować na konflikt, i kiedy w ogóle wysyłać wersję

---

## 1. Utracona aktualizacja

Ala i Olek mają otwartą tę samą listę zakupów. Oboje widzą zadanie „Mleko” w wersji 1:

1. Ala zmienia tytuł na „Mleko 2%” i zapisuje.
2. Olek, nie wiedząc o zmianie Ali, zmienia tytuł na „Mleko owsiane” i zapisuje.

Bez żadnej ochrony serwer przyjmuje obie zmiany, a wygrywa ta, która przyszła później. Zmiana Ali znika bez śladu i nikt nie dostaje komunikatu. To **utracona aktualizacja** (*lost update*).

Są dwa sposoby obrony:

- **Blokada pesymistyczna:** kto otworzy zadanie do edycji, blokuje je dla innych. W aplikacji mobilnej to zły pomysł: blokada musiałaby przetrwać zamknięcie aplikacji i utratę sieci, a ktoś musiałby ją zwalniać.
- **Blokada optymistyczna:** każdy edytuje swobodnie, a serwer przy zapisie sprawdza, czy zasób zmienił się od chwili, gdy klient go pobrał. Jeśli tak, odrzuca zapis z `409 Conflict`. Nie ma blokad do zwalniania, a konflikt kosztuje tylko wtedy, gdy naprawdę wystąpi.

Do sprawdzenia „czy zasób się zmienił” służy pole `version`, obecne w modelu od modułu 2.1 i liczone przez bazę od modułu 3.3.

Scenariusz Ali i Olka z blokadą optymistyczną wygląda tak:

```mermaid
sequenceDiagram
    participant A as Ala
    participant S as serwer
    participant O as Olek
    A->>S: GET /api/tasks/1
    S-->>A: Mleko, version 1
    O->>S: GET /api/tasks/1
    S-->>O: Mleko, version 1
    A->>S: PATCH title Mleko 2%, version 1
    Note over S: wersja się zgadza:<br/>zapis, version 2
    S-->>A: 200, version 2
    O->>S: PATCH title Mleko owsiane, version 1
    Note over S: aktualna wersja to 2:<br/>nic nie zapisujemy
    S-->>O: 409 Conflict, type conflict
    O->>S: GET /api/tasks/1
    S-->>O: Mleko 2%, version 2
    Note over O: Olek widzi zmianę Ali<br/>i decyduje, co dalej
```

### Co zbudujemy

Mechanizm przechodzi przez wszystkie warstwy, od modelu po klienta CLI, ale w każdej to kilka linii:

1. **Wersja w żądaniu** (sekcja 2): opcjonalne pole `version` w `TaskPatch` we wspólnym pakiecie.
2. **Warunek w bazie** (sekcja 3): `UPDATE` z warunkiem na wersję i wyjątek domenowy `VersionConflict` w repozytorium.
3. **Odpowiedź HTTP** (sekcja 4): nowy błąd `Conflict` → `409`, obsługa w handlerze `PATCH`, specyfikacja OpenAPI, testy i polecenie `task-title` w CLI do sprawdzenia w dwóch terminalach.
4. **Zasady** (sekcja 5): kiedy klient powinien wysyłać wersję, a kiedy nie.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Wersja w żądaniu

Klient przesyła w `PATCH` wersję, którą widział:

```json
{"title": "Mleko owsiane", "version": 1}
```

`TaskPatch` dostaje pole `version`. Zmiana dotyka trzech miejsc: pola z konstruktorem, odczytu z JSON-a i zapisu do JSON-a:

Plik `packages/taskboard_shared/lib/src/models/task.dart`:

```diff
   final ({DateTime? value})? due;
 
-  const TaskPatch({this.title, this.done, this.due});
+  /// Wersja zadania, którą klient widział przed zmianą. Gdy jest podana,
+  /// a zadanie ma już inną wersję, serwer odrzuca zmianę (`409`).
+  final int? version;
 
+  const TaskPatch({this.title, this.done, this.due, this.version});
+
+  /// Czy zmiana niczego nie zmienia (sama [version] to nie zmiana).
   bool get isEmpty => title == null && done == null && due == null;
@@ TaskPatch.fromJson(...) @@
         : null,
+    version: switch (json['version']) {
+      null => null,
+      int version => version,
+      final other => throw FormatException('version musi być liczbą', other),
+    },
   );
@@ toJson() @@
       'due': value == null ? null : dateToJson(value),
+    'version': ?version,
   };
```

Odczyt idzie tym samym wzorcem co pozostałe pola: brak klucza albo `null` to brak wersji, liczba to wersja, a wszystko inne (np. `"3"` jako tekst) to `FormatException`, którą odczyt treści żądania zamienia na `422` (moduł 2.3). Przy zapisie `'version': ?version` pomija klucz, gdy wersji nie ma (element z warunkiem `null`, moduł 2.3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/models/task.dart</code> (125 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/task.dart
import 'json.dart';

/// Zadanie w projekcie.
final class Task {
  final int id;
  final int projectId;
  final String title;
  final bool done;
  final DateTime? due;
  final int version;
  final DateTime updatedAt;

  const Task({
    required this.id,
    required this.projectId,
    required this.title,
    required this.done,
    required this.due,
    required this.version,
    required this.updatedAt,
  });

  factory Task.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'id': int id,
      'projectId': int projectId,
      'title': String title,
      'done': bool done,
      'due': final Object? due,
      'version': int version,
      'updatedAt': Object updatedAt,
    } =>
      Task(
        id: id,
        projectId: projectId,
        title: title,
        done: done,
        due: nullableDateFromJson(due),
        version: version,
        updatedAt: dateFromJson(updatedAt),
      ),
    _ => throw FormatException('Niepoprawne zadanie', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'projectId': projectId,
    'title': title,
    'done': done,
    'due': due == null ? null : dateToJson(due!),
    'version': version,
    'updatedAt': dateToJson(updatedAt),
  };
}

/// Dane nowego zadania, wysyłane przez klienta.
final class NewTask {
  final String title;
  final DateTime? due;

  const NewTask({required this.title, this.due});

  factory NewTask.fromJson(Map<String, Object?> json) => switch (json) {
    {'title': String title} => NewTask(
      title: title,
      due: nullableDateFromJson(json['due']),
    ),
    _ => throw FormatException('Oczekiwano {"title": "..."}', json),
  };

  Map<String, Object?> toJson() => {
    'title': title,
    if (due != null) 'due': dateToJson(due!),
  };
}

/// Częściowa zmiana zadania (`PATCH`). Pole `null` oznacza „bez zmian”.
///
/// Termin jest wyjątkiem, bo `null` to też poprawna nowa wartość („usuń
/// termin”). Dlatego [due] jest rekordem: `null` = bez zmian,
/// `(value: null)` = usuń termin, `(value: data)` = ustaw termin.
final class TaskPatch {
  final String? title;
  final bool? done;
  final ({DateTime? value})? due;

  /// Wersja zadania, którą klient widział przed zmianą. Gdy jest podana,
  /// a zadanie ma już inną wersję, serwer odrzuca zmianę (`409`).
  final int? version;

  const TaskPatch({this.title, this.done, this.due, this.version});

  /// Czy zmiana niczego nie zmienia (sama [version] to nie zmiana).
  bool get isEmpty => title == null && done == null && due == null;

  factory TaskPatch.fromJson(Map<String, Object?> json) => TaskPatch(
    title: switch (json['title']) {
      null => null,
      String title => title,
      final other => throw FormatException('title musi być napisem', other),
    },
    done: switch (json['done']) {
      null => null,
      bool done => done,
      final other => throw FormatException('done musi być true/false', other),
    },
    due: json.containsKey('due')
        ? (value: nullableDateFromJson(json['due']))
        : null,
    version: switch (json['version']) {
      null => null,
      int version => version,
      final other => throw FormatException('version musi być liczbą', other),
    },
  );

  Map<String, Object?> toJson() => {
    if (title != null) 'title': title,
    if (done != null) 'done': done,
    if (due case (:final value))
      'due': value == null ? null : dateToJson(value),
    'version': ?version,
  };
}
```

</details>

Wersja jest **opcjonalna**, a sama wersja to nie zmiana: `isEmpty` jej nie liczy, więc `{"version": 3}` wciąż jest pustym `PATCH`-em (`422`). O tym, kiedy jej nie wysyłać, mówi sekcja 5.

## 3. Warunek w jednym zapytaniu

Najprostsza implementacja („odczytaj zadanie, porównaj wersje, zapisz”) ma tę samą wadę co problem, który rozwiązuje: między odczytem a zapisem ktoś może zmienić zadanie. Zamiast tego warunek wersji trafia do samego `UPDATE`:

```sql
UPDATE tasks SET ..., version = version + 1
WHERE id = ?6 AND (?7 IS NULL OR version = ?7)
RETURNING *
```

Porównanie i zmiana są jedną, atomową instrukcją. Gdy wersja się nie zgadza, `UPDATE` nie zmienia żadnego wiersza i `RETURNING` nic nie zwraca. Dopiero wtedy repozytorium sprawdza, czy zadanie w ogóle istnieje (`404`), czy tylko ma inną wersję (konflikt).

W `updateTask` dochodzi więc nowy parametr `?7` z wersją z żądania i nowe zakończenie metody. Warunek `(?7 IS NULL OR version = ?7)` to ten sam wzorzec filtra opcjonalnego co w `listTasks` (moduł 3.3): bez wersji w żądaniu sprawdzenia nie ma.

Plik `packages/taskboard_server/lib/src/data/sqlite_repository.dart`:

```diff
     // Jedno UPDATE: niezmienione pola zostają dzięki coalesce, a wersja
-    // rośnie atomowo w bazie, nie w kodzie.
+    // rośnie atomowo w bazie, nie w kodzie. Warunek na wersję sprawia, że
+    // zmiana oparta na nieaktualnych danych nie zmienia żadnego wiersza.
@@ updateTask(...) @@
         updated_at = ?5
-      WHERE id = ?6
+      WHERE id = ?6 AND (?7 IS NULL OR version = ?7)
       RETURNING *
@@ … @@
         id,
+        patch.version,
       ],
     );
-    return rows.map(_task).firstOrNull;
+    if (rows.isNotEmpty) return _task(rows.single);
+    // Nic nie zmieniono: albo zadania nie ma, albo wersja się nie zgadza.
+    final current = await getTask(id);
+    if (current == null) return null;
+    throw VersionConflict(current);
   }
```

Drugi odczyt (`getTask`) jest potrzebny tylko w rzadkim przypadku, gdy nic się nie zmieniło. Szczęśliwa ścieżka nadal kosztuje jedno zapytanie. Wyjątek niesie aktualny stan zadania, żeby wyższa warstwa mogła powiedzieć klientowi, jaka wersja jest aktualna.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/sqlite_repository.dart</code> (156 linii)</summary>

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
```

</details>

Repozytorium zgłasza konflikt własnym wyjątkiem `VersionConflict`. To wyjątek **domenowy**, niezwiązany z HTTP: repozytorium nie wie nic o statusach i Problem Details. Zamiana na odpowiedź należy do warstwy HTTP. Wyjątek mieszka obok interfejsu repozytorium, bo jest częścią jego kontraktu: każda implementacja ma go rzucać w tej samej sytuacji, co opisuje też komentarz przy `updateTask`:

Plik `packages/taskboard_server/lib/src/data/repository.dart`:

```diff
-  /// Zwraca `null`, gdy zadania nie ma.
+  /// Zwraca `null`, gdy zadania nie ma. Gdy [TaskPatch.version] jest
+  /// podane i różni się od wersji zadania, rzuca [VersionConflict].
   Future<Task?> updateTask(int id, TaskPatch patch);
   Future<bool> deleteTask(int id);
 }
+
+/// Zmiana oparta na nieaktualnej wersji zasobu.
+final class VersionConflict implements Exception {
+  final Task current;
+
+  const VersionConflict(this.current);
+}
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/repository.dart</code> (37 linii)</summary>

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

## 4. `409 Conflict`

Zapieczętowana hierarchia błędów dostaje kolejną podklasę i znów kompilator pilnuje, żeby `problemFor` ją obsłużył:

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
+final class Conflict extends ApiError {
+  const Conflict(super.detail);
+}
+
 final class UnsupportedMediaType extends ApiError {
@@ problemFor(...) @@
     NotFound() => (404, 'about:blank', 'Not Found'),
+    Conflict() => (409, 'conflict', 'Konflikt wersji'),
     PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
```

W przeciwieństwie do `404` typ błędu nie jest `about:blank`, tylko własny: `conflict` (więcej o nim pod kodem handlera).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (99 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/errors.dart
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'middleware.dart';

/// Błąd, który handler zgłasza klientowi. Rzucony w dowolnym miejscu
/// obsługi żądania, zamienia się w odpowiedź Problem Details.
sealed class ApiError implements Exception {
  final String? detail;

  const ApiError([this.detail]);
}

final class BadRequest extends ApiError {
  const BadRequest(super.detail);
}

final class NotFound extends ApiError {
  const NotFound(super.detail);
}

final class Conflict extends ApiError {
  const Conflict(super.detail);
}

final class UnsupportedMediaType extends ApiError {
  const UnsupportedMediaType(super.detail);
}

final class PayloadTooLarge extends ApiError {
  const PayloadTooLarge(super.detail);
}

final class ValidationFailed extends ApiError {
  final List<FieldError> errors;

  const ValidationFailed(this.errors, [super.detail]);
}

/// Opis błędu dla danego wyjątku. Wyczerpujący `switch`: nowa podklasa
/// [ApiError] bez obsługi tutaj to błąd kompilacji.
Problem problemFor(ApiError error, {String? requestId}) {
  final (status, type, title) = switch (error) {
    BadRequest() => (400, 'about:blank', 'Bad Request'),
    NotFound() => (404, 'about:blank', 'Not Found'),
    Conflict() => (409, 'conflict', 'Konflikt wersji'),
    PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
    UnsupportedMediaType() => (415, 'about:blank', 'Unsupported Media Type'),
    ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
  };
  return Problem(
    type: type,
    title: title,
    status: status,
    detail: error.detail,
    errors: switch (error) {
      ValidationFailed(:final errors) => errors,
      _ => const [],
    },
    requestId: requestId,
  );
}

Response problemResponse(Problem problem) => Response(
  problem.status,
  body: jsonEncode(problem.toJson()),
  headers: {'content-type': '$problemContentType; charset=utf-8'},
);

/// Zamienia wyjątki z warstw wewnętrznych na odpowiedzi Problem Details.
/// [ApiError] to błąd klienta; każdy inny wyjątek to `500`, a szczegóły
/// trafiają tylko do logu serwera.
Middleware errorHandling() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } on ApiError catch (error) {
        return problemResponse(problemFor(error, requestId: request.requestId));
      } catch (error, stack) {
        stderr.writeln(
          '[${request.requestId}] ${request.method} '
          '${request.requestedUri.path}: $error\n$stack',
        );
        return problemResponse(
          Problem(
            title: 'Internal Server Error',
            status: 500,
            requestId: request.requestId,
          ),
        );
      }
    };
  };
}
```

</details>

Handler `PATCH` tłumaczy wyjątek domenowy na `Conflict`. Komunikat podaje obie wersje, wysłaną i aktualną, więc człowiek czytający błąd od razu widzi, co się stało:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
           validate: validateTaskPatch,
         );
-        final task = await repo.updateTask(int.parse(id), patch);
-        if (task == null) throw NotFound('Nie ma zadania $id');
-        return jsonResponse(task.toJson());
+        try {
+          final task = await repo.updateTask(int.parse(id), patch);
+          if (task == null) throw NotFound('Nie ma zadania $id');
+          return jsonResponse(task.toJson());
+        } on VersionConflict catch (e) {
+          throw Conflict(
+            'Zadanie zmieniło się w międzyczasie: wysłano wersję '
+            '${patch.version}, aktualna to ${e.current.version}',
+          );
+        }
       },
```

`Conflict` rzucony w handlerze trafia, jak każdy `ApiError`, do middleware obsługi błędów, który zamienia go na odpowiedź Problem Details (moduł 2.3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (110 linii)</summary>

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

`type: conflict` w odpowiedzi to stabilny identyfikator, po którym klient rozpozna konflikt niezależnie od treści komunikatu.

### Specyfikacja i jej test

Po dodaniu pola `version` do `TaskPatch` test zgodności specyfikacji z modułu 2.4 wywrócił się, zanim ktokolwiek zajrzał do dokumentacji:

```
00:00 +44 -1: test/openapi_test.dart: schematy mają dokładnie pola z toJson() [E]
  Expected: Set:['title', 'done', 'due']
    Actual: Set:['title', 'done', 'due', 'version']
```

Specyfikacja dostała pole `version` w schemacie `TaskPatch` i status `409` w odpowiedziach `PATCH`:

Plik `packages/taskboard_server/lib/src/openapi.dart`:

```diff
         ok: _ref('Task'),
-        errors: [404, 422],
+        errors: [404, 409, 422],
       ),
@@ … @@
           'description': 'null usuwa termin, brak pola = bez zmian',
         },
+        'version': {
+          ..._int,
+          'description': 'wersja, którą klient widział; inna aktualna = 409',
+        },
       }, required: []),
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/openapi.dart</code> (180 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/openapi.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Specyfikacja API w formacie OpenAPI 3.1, serwowana pod
/// `/api/openapi.json`. Testy pilnują, żeby zgadzała się z routerem
/// i z modelami.
Map<String, Object?> openApiSpec() => {
  'openapi': '3.1.0',
  'info': {'title': 'Tablica zadań', 'version': '$apiVersion'},
  'paths': {
    '$apiPrefix/projects': {
      'get': _op('Lista projektów', ok: _arrayOf('Project')),
      'post': _op(
        'Nowy projekt',
        body: 'NewProject',
        created: 'Project',
        errors: [422],
      ),
    },
    '$apiPrefix/projects/{id}': {
      'parameters': [_idParam],
      'get': _op('Jeden projekt', ok: _ref('Project'), errors: [404]),
      'delete': _op('Usunięcie projektu z zadaniami', errors: [404]),
    },
    '$apiPrefix/projects/{id}/tasks': {
      'parameters': [_idParam],
      'get': _op(
        'Zadania projektu, stronicowane kursorem',
        params: [
          _query('done', {'type': 'boolean'}),
          _query('cursor', {'type': 'string'}),
          _query('limit', {'type': 'integer', 'minimum': 1, 'maximum': 100}),
        ],
        ok: _ref('TaskPage'),
        errors: [400, 404],
      ),
      'post': _op(
        'Nowe zadanie',
        body: 'NewTask',
        created: 'Task',
        errors: [404, 422],
      ),
    },
    '$apiPrefix/tasks/{id}': {
      'parameters': [_idParam],
      'get': _op('Jedno zadanie', ok: _ref('Task'), errors: [404]),
      'patch': _op(
        'Zmiana części pól zadania',
        body: 'TaskPatch',
        ok: _ref('Task'),
        errors: [404, 409, 422],
      ),
      'delete': _op('Usunięcie zadania', errors: [404]),
    },
  },
  'components': {
    'schemas': {
      'Project': _object({'id': _int, 'name': _string, 'createdAt': _dateTime}),
      'NewProject': _object({
        'name': {..._string, 'maxLength': maxProjectNameLength},
      }),
      'Task': _object({
        'id': _int,
        'projectId': _int,
        'title': _string,
        'done': {'type': 'boolean'},
        'due': {
          'type': ['string', 'null'],
          'format': 'date-time',
        },
        'version': _int,
        'updatedAt': _dateTime,
      }),
      'NewTask': _object(
        {
          'title': {..._string, 'maxLength': maxTaskTitleLength},
          'due': _dateTime,
        },
        required: ['title'],
      ),
      'TaskPatch': _object({
        'title': {..._string, 'maxLength': maxTaskTitleLength},
        'done': {'type': 'boolean'},
        'due': {
          'type': ['string', 'null'],
          'format': 'date-time',
          'description': 'null usuwa termin, brak pola = bez zmian',
        },
        'version': {
          ..._int,
          'description': 'wersja, którą klient widział; inna aktualna = 409',
        },
      }, required: []),
      'TaskPage': _object({
        'items': _arrayOf('Task'),
        'nextCursor': {
          'type': ['string', 'null'],
        },
      }),
      'Problem': _object(
        {
          'type': _string,
          'title': _string,
          'status': _int,
          'detail': _string,
          'errors': {
            'type': 'array',
            'items': _object({'field': _string, 'message': _string}),
          },
          'requestId': _string,
        },
        required: ['title', 'status'],
      ),
    },
  },
};

const _int = {'type': 'integer'};
const _string = {'type': 'string'};
const _dateTime = {'type': 'string', 'format': 'date-time'};

const _idParam = {'name': 'id', 'in': 'path', 'required': true, 'schema': _int};

Map<String, Object?> _ref(String schema) => {
  r'$ref': '#/components/schemas/$schema',
};

Map<String, Object?> _arrayOf(String schema) => {
  'type': 'array',
  'items': _ref(schema),
};

Map<String, Object?> _query(String name, Map<String, Object?> schema) => {
  'name': name,
  'in': 'query',
  'schema': schema,
};

/// Obiekt JSON; domyślnie wszystkie pola są wymagane.
Map<String, Object?> _object(
  Map<String, Object?> properties, {
  List<String>? required,
}) => {
  'type': 'object',
  'properties': properties,
  'required': required ?? properties.keys.toList(),
};

Map<String, Object?> _op(
  String summary, {
  List<Map<String, Object?>> params = const [],
  String? body,
  Map<String, Object?>? ok,
  String? created,
  List<int> errors = const [],
}) {
  Map<String, Object?> json(Object? schema) => {
    'content': {
      'application/json': {'schema': schema},
    },
  };
  return {
    'summary': summary,
    if (params.isNotEmpty) 'parameters': params,
    if (body != null) 'requestBody': {'required': true, ...json(_ref(body))},
    'responses': {
      if (ok != null) '200': {'description': 'OK', ...json(ok)},
      if (created != null)
        '201': {'description': 'Utworzono', ...json(_ref(created))},
      if (ok == null && created == null) '204': {'description': 'Bez treści'},
      for (final status in errors)
        '$status': {
          'description': 'Błąd',
          'content': {
            problemContentType: {'schema': _ref('Problem')},
          },
        },
    },
  };
}
```

</details>

A przykład w teście zgodności dostał wersję (`version: 1` w `const TaskPatch(...)` w `openapi_test.dart`).

### Testy

Testy sprawdzają mechanizm na trzech poziomach: repozytorium, API i modelu.

Nowy test kontraktu repozytorium sprawdza wszystkie trzy wyniki `updateTask` z wersją: aktualna wersja przechodzi, nieaktualna rzuca `VersionConflict` z aktualnym stanem i niczego nie zmienia, a brak zadania to nadal `null`:

Plik `packages/taskboard_server/test/repository_contract_test.dart`:

```diff
     expect(await repo.updateTask(999, const TaskPatch(done: true)), isNull);
   });
 
+  test('zmiana z aktualną wersją przechodzi, z nieaktualną nie', () async {
+    final task = await repo.createTask(project.id, const NewTask(title: 'a'));
+    final first = await repo.updateTask(
+      task.id,
+      const TaskPatch(title: 'b', version: 1),
+    );
+    expect(first?.version, 2);
+
+    await expectLater(
+      repo.updateTask(task.id, const TaskPatch(title: 'c', version: 1)),
+      throwsA(
+        isA<VersionConflict>().having((e) => e.current.title, 'title', 'b'),
+      ),
+    );
+    expect((await repo.getTask(task.id))?.title, 'b'); // bez zmian
+    expect(
+      await repo.updateTask(999, const TaskPatch(title: 'x', version: 1)),
+      isNull,
+    );
+  });
```

`updateTask` zwraca `Future`, więc wyjątek sprawdzamy przez `expectLater` z `await`: test czeka, aż `Future` zakończy się błędem. `having` zagląda do wnętrza wyjątku i sprawdza, że niesie stan po pierwszej zmianie.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/repository_contract_test.dart</code> (148 linii)</summary>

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

  test('zmiana z aktualną wersją przechodzi, z nieaktualną nie', () async {
    final task = await repo.createTask(project.id, const NewTask(title: 'a'));
    final first = await repo.updateTask(
      task.id,
      const TaskPatch(title: 'b', version: 1),
    );
    expect(first?.version, 2);

    await expectLater(
      repo.updateTask(task.id, const TaskPatch(title: 'c', version: 1)),
      throwsA(
        isA<VersionConflict>().having((e) => e.current.title, 'title', 'b'),
      ),
    );
    expect((await repo.getTask(task.id))?.title, 'b'); // bez zmian
    expect(
      await repo.updateTask(999, const TaskPatch(title: 'x', version: 1)),
      isNull,
    );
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

</details>

Scenariusz Ali i Olka jako test API (na końcu `api_test.dart`). Sprawdza cały łańcuch: status `409`, typ `conflict` w treści i to, że zmiana Ali przetrwała:

Plik `packages/taskboard_server/test/api_test.dart`:

```diff
+  test('równoczesna edycja: druga zmiana z tą samą wersją to 409', () async {
+    await call('POST', '/api/projects', {'name': 'Dom'});
+    await call('POST', '/api/projects/1/tasks', {'title': 'Mleko'});
+
+    // Ala i Olek pobrali zadanie w wersji 1 i edytują je jednocześnie.
+    final (alaStatus, ala, _) = await call('PATCH', '/api/tasks/1', {
+      'title': 'Mleko 2%',
+      'version': 1,
+    });
+    expect(alaStatus, 200);
+    expect(ala, containsPair('version', 2));
+
+    final (olekStatus, olek, _) = await call('PATCH', '/api/tasks/1', {
+      'title': 'Mleko owsiane',
+      'version': 1,
+    });
+    expect(olekStatus, 409);
+    expect(olek, containsPair('type', 'conflict'));
+
+    final (_, current, _) = await call('GET', '/api/tasks/1');
+    expect(current, containsPair('title', 'Mleko 2%'));
+  });
 }
```

W pełnym pliku poniżej widać też zmiany z wcześniejszych modułów, które dotąd nie miały pełnego listingu tego pliku: `testHandler()` zamiast `buildHandler(...)` (moduł 2.5) i nagłówek `content-type` przy żądaniach z treścią (moduł 2.3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/api_test.dart</code> (129 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/api_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  late Handler handler;

  setUp(() => handler = testHandler());

  Future<(int, Object?, Map<String, String>)> call(
    String method,
    String path, [
    Object? body,
  ]) async {
    final response = await handler(
      Request(
        method,
        Uri.parse('http://localhost$path'),
        body: body == null ? null : jsonEncode(body),
        headers: {if (body != null) 'content-type': 'application/json'},
      ),
    );
    final text = await response.readAsString();
    return (
      response.statusCode,
      text.isEmpty ? null : jsonDecode(text),
      response.headers,
    );
  }

  test('projekt: utworzenie, odczyt, usunięcie', () async {
    final (status, body, headers) = await call('POST', '/api/projects', {
      'name': 'Dom',
    });
    expect(status, 201);
    expect(headers['location'], '/api/projects/1');
    expect(body, containsPair('name', 'Dom'));

    expect((await call('GET', '/api/projects/1')).$1, 200);
    expect((await call('DELETE', '/api/projects/1')).$1, 204);
    expect((await call('GET', '/api/projects/1')).$1, 404);
  });

  test('zadanie: utworzenie, PATCH, usunięcie', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    final (status, created, headers) = await call(
      'POST',
      '/api/projects/1/tasks',
      {'title': 'Kupić mleko', 'due': '2026-12-24T18:00:00Z'},
    );
    expect(status, 201);
    expect(headers['location'], '/api/tasks/1');
    expect(created, containsPair('version', 1));

    final (_, patched, _) = await call('PATCH', '/api/tasks/1', {
      'done': true,
      'due': null,
    });
    expect(patched, containsPair('done', true));
    expect(patched, containsPair('due', null));
    expect(patched, containsPair('title', 'Kupić mleko'));
    expect(patched, containsPair('version', 2));

    expect((await call('DELETE', '/api/tasks/1')).$1, 204);
    expect((await call('DELETE', '/api/tasks/1')).$1, 404);
  });

  test('lista zadań: filtr done i stronicowanie kursorem', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    for (var i = 1; i <= 5; i++) {
      await call('POST', '/api/projects/1/tasks', {'title': 'Zadanie $i'});
    }
    await call('PATCH', '/api/tasks/2', {'done': true});

    final (_, page1, _) = await call('GET', '/api/projects/1/tasks?limit=2');
    page1 as Map<String, Object?>;
    expect([for (final t in page1['items'] as List) (t as Map)['id']], [1, 2]);

    final cursor = page1['nextCursor'];
    final (_, page2, _) = await call(
      'GET',
      '/api/projects/1/tasks?limit=2&done=false&cursor=$cursor',
    );
    page2 as Map<String, Object?>;
    expect([for (final t in page2['items'] as List) (t as Map)['id']], [3, 4]);
    expect(page2['nextCursor'], isNotNull);
  });

  test('błędne parametry listy to 400', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    expect((await call('GET', '/api/projects/1/tasks?done=tak')).$1, 400);
    expect((await call('GET', '/api/projects/1/tasks?cursor=xyz')).$1, 400);
  });

  test('zadania nieistniejącego projektu to 404', () async {
    expect((await call('GET', '/api/projects/9/tasks')).$1, 404);
    expect(
      (await call('POST', '/api/projects/9/tasks', {'title': 'x'})).$1,
      404,
    );
  });

  test('równoczesna edycja: druga zmiana z tą samą wersją to 409', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    await call('POST', '/api/projects/1/tasks', {'title': 'Mleko'});

    // Ala i Olek pobrali zadanie w wersji 1 i edytują je jednocześnie.
    final (alaStatus, ala, _) = await call('PATCH', '/api/tasks/1', {
      'title': 'Mleko 2%',
      'version': 1,
    });
    expect(alaStatus, 200);
    expect(ala, containsPair('version', 2));

    final (olekStatus, olek, _) = await call('PATCH', '/api/tasks/1', {
      'title': 'Mleko owsiane',
      'version': 1,
    });
    expect(olekStatus, 409);
    expect(olek, containsPair('type', 'conflict'));

    final (_, current, _) = await call('GET', '/api/tasks/1');
    expect(current, containsPair('title', 'Mleko 2%'));
  });
}
```

</details>

I test modelu w pakiecie wspólnym: odczyt i zapis wersji oraz reguła, że sama wersja to pusta zmiana:

Plik `packages/taskboard_shared/test/models_test.dart`:

```diff
       expect(() => TaskPatch.fromJson({'done': 'tak'}), throwsFormatException);
     });
+
+    test('wersja: odczyt, zapis i brak wpływu na isEmpty', () {
+      final patch = TaskPatch.fromJson({'done': true, 'version': 3});
+      expect(patch.version, 3);
+      expect(patch.toJson(), {'done': true, 'version': 3});
+      expect(const TaskPatch(version: 3).isEmpty, isTrue);
+    });
   });
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/test/models_test.dart</code> (78 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/test/models_test.dart
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  final task = Task(
    id: 42,
    projectId: 7,
    title: 'Kupić mleko',
    done: false,
    due: DateTime.utc(2026, 12, 24, 18),
    version: 1,
    updatedAt: DateTime.utc(2026, 12, 3, 16, 30),
  );

  test('Task: toJson i fromJson są odwrotne', () {
    final json = jsonDecode(jsonEncode(task.toJson())) as Map<String, Object?>;
    expect(json['due'], '2026-12-24T18:00:00.000Z');
    expect(Task.fromJson(json).toJson(), task.toJson());
  });

  test('Task: brak wymaganego pola to FormatException', () {
    final json = task.toJson()..remove('title');
    expect(() => Task.fromJson(json), throwsFormatException);
  });

  test('Task: zły typ pola to FormatException', () {
    final json = task.toJson()..['done'] = 'nie';
    expect(() => Task.fromJson(json), throwsFormatException);
  });

  test('data bez strefy czasowej jest odrzucana', () {
    expect(() => dateFromJson('2026-12-24T18:00:00'), throwsFormatException);
    expect(
      dateFromJson('2026-12-24T18:00:00Z'),
      DateTime.utc(2026, 12, 24, 18),
    );
  });

  group('TaskPatch', () {
    test('brak pola due = bez zmian', () {
      expect(TaskPatch.fromJson({'done': true}).due, isNull);
    });

    test('due: null = usuń termin', () {
      final patch = TaskPatch.fromJson({'due': null});
      expect(patch.due, isNotNull);
      expect(patch.due!.value, isNull);
    });

    test('toJson zachowuje różnicę', () {
      expect(const TaskPatch(done: true).toJson(), {'done': true});
      expect(const TaskPatch(due: (value: null)).toJson(), {'due': null});
    });

    test('zły typ to FormatException', () {
      expect(() => TaskPatch.fromJson({'done': 'tak'}), throwsFormatException);
    });

    test('wersja: odczyt, zapis i brak wpływu na isEmpty', () {
      final patch = TaskPatch.fromJson({'done': true, 'version': 3});
      expect(patch.version, 3);
      expect(patch.toJson(), {'done': true, 'version': 3});
      expect(const TaskPatch(version: 3).isEmpty, isTrue);
    });
  });

  test('Page: odczyt z JSON-a', () {
    final page = Page.fromJson({
      'items': [task.toJson()],
      'nextCursor': null,
    }, Task.fromJson);
    expect(page.items.single.title, 'Kupić mleko');
    expect(page.nextCursor, isNull);
  });
}
```

</details>

```
00:05 +79: All tests passed!
```

```
00:00 +16: All tests passed!
```

### Sprawdzenie w dwóch terminalach

Klient CLI dostał polecenie `task-title` z opcją `--version` i wypisuje wersję każdego zadania. Opcja jest tekstem, więc przed wysłaniem zamieniamy ją na liczbę; bez opcji `version` zostaje `null` i serwer nie sprawdza wersji:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
   task-done <zadanie>          oznacz jako zrobione
+  task-title <zadanie> <tytuł> [--version=N]
+                               zmień tytuł (z wersją: tylko jeśli aktualna)
   task-rm <zadanie>            usuń zadanie
@@ … @@
     ..addOption('done', allowed: ['true', 'false'])
-    ..addOption('due');
+    ..addOption('due')
+    ..addOption('version');
@@ … @@
+    case ['task-title', final id, final title]:
+      final version = switch (args.option('version')) {
+        null => null,
+        final v => int.parse(v),
+      };
+      printTask(
+        await api.updateTask(
+          int.parse(id),
+          TaskPatch(title: title, version: version),
+        ),
+      );
     case ['task-rm', final id]:
@@ printTask(...) @@
-  print('${task.id}\t[${task.done ? 'x' : ' '}] ${task.title}$due');
+  print(
+    '${task.id}\t[${task.done ? 'x' : ' '}] ${task.title}$due  v${task.version}',
+  );
 }
```

Konflikt nie wymaga w CLI osobnej obsługi: `ApiException` z `409` wypisuje ogólna obsługa błędów API, co widać poniżej.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (147 linii)</summary>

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
  tasks <projekt> [--done=true|false]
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

Na świeżej bazie:

```bash
dart run taskboard_client project-add Dom
dart run taskboard_client task-add 1 'Mleko'
dart run taskboard_client task-title 1 'Mleko 2%' --version=1        # Ala
dart run taskboard_client task-title 1 'Mleko owsiane' --version=1   # Olek
```

```
Utworzono projekt 1: Dom
1	[ ] Mleko  v1
1	[ ] Mleko 2%  v2
Błąd API: 409 Konflikt wersji
Zadanie zmieniło się w międzyczasie: wysłano wersję 1, aktualna to 2
(id żądania: 58114fbb960157d1b7d445c3c216ac48)
```

Olek widzi konflikt, odświeża dane i świadomie decyduje:

```bash
dart run taskboard_client task-title 1 'Mleko owsiane' --version=2
dart run taskboard_client task-title 1 'Bez wersji'
```

```
1	[ ] Mleko owsiane  v3
1	[ ] Bez wersji  v4
```

Zmiana bez `--version` przechodzi zawsze. I to samo przez `curl`:

```bash
curl -i -X PATCH --json '{"done": true, "version": 1}' localhost:8080/api/tasks/1
```

```
HTTP/1.1 409 Conflict
content-length: 190
content-type: application/problem+json; charset=utf-8
...

{"type":"conflict","title":"Konflikt wersji","status":409,"detail":"Zadanie zmieniło się w międzyczasie: wysłano wersję 1, aktualna to 4","requestId":"abfc9f454b78f8ae4d5f6aeeca4034e3"}
```

## 5. Kiedy wysyłać wersję?

Wersja w każdym `PATCH` brzmi bezpiecznie, ale bywa uciążliwa. Odhaczenie „zrobione” na liście zakupów nie powinno kończyć się konfliktem tylko dlatego, że ktoś w międzyczasie poprawił literówkę w tytule. Rozsądny podział:

| Zmiana | Wersja? | Dlaczego |
|--------|---------|----------|
| edycja tekstu (tytuł, opis) w formularzu | **tak** | nadpisanie cudzego tekstu to realna strata |
| przełączenie `done` jednym dotknięciem | nie | ostatnie kliknięcie oddaje intencję, a konflikt tylko by irytował |
| zmiana terminu w kalendarzu | tak | dwie osoby przesuwające termin powinny o sobie wiedzieć |
| synchronizacja offline (moduł 6.2) | **tak** | zmiany sprzed godzin nie mogą po cichu nadpisać nowszych |

**We Flutterze:** reakcja na `409` zależy od tego, co zmienił użytkownik i co zmienił ktoś inny. Jeśli zmiany dotyczą **różnych** pól (Ala zmieniła tytuł, Olek odhaczył „zrobione”), aplikacja może je scalić sama: pobrać aktualny stan i ponowić `PATCH` z nową wersją (ćwiczenie 3). Jeśli dotyczą tych samych pól, decyzja należy do użytkownika: dialog „Ktoś zmienił to zadanie. Twoja wersja: … Aktualna: …” z wyborem.

### `ETag` i `if-match`

HTTP ma dla tego samego mechanizmu standardowe nagłówki. Serwer zwraca wersję w `etag` (np. `W/"v3"`, ćwiczenie 3 z modułu 2.1), a klient przy zmianie wysyła `if-match: W/"v3"`. Niezgodność daje `412 Precondition Failed`, a brak nagłówka tam, gdzie jest wymagany, daje `428 Precondition Required`. To podejście lepiej współpracuje z ogólnymi narzędziami HTTP (proxy, biblioteki). Wersja w treści jest prostsza w aplikacji, bo klient i tak trzyma model z polem `version`, a w synchronizacji offline (moduł 6.2) wersja podróżuje razem z danymi. Tablica zadań zostaje przy wersji w treści.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Problem | dwie osoby edytują to samo zadanie; ostatni zapis wygrywa i kasuje pierwszy | W aplikacji z aktualizacjami na żywo (sekcja 5) zdarza się to częściej, niż się wydaje. |
| Wersja | kolumna `version`, rośnie przy każdej zmianie | Musi rosnąć w bazie (`version + 1`), nie w kodzie Darta. |
| Sprawdzenie | `UPDATE ... WHERE id = ? AND version = ?` | Zero zmienionych wierszy: albo zasobu nie ma, albo wersja jest nieaktualna. |
| Odpowiedź | `409 Conflict` z aktualną wersją w opisie | Nie nadpisuj po cichu. |
| Opcjonalność | wersja w `PATCH` jest opcjonalna | Bez wersji obowiązuje „ostatni zapis wygrywa”. Czasem to właściwe zachowanie. |
| Klient | po `409`: pobierz aktualny stan, scal albo zapytaj użytkownika | Automatyczne scalanie tylko dla zmian w **różnych** polach. |
| Alternatywa HTTP | `ETag` + `if-match` → `412 Precondition Failed` | Ten sam mechanizm w nagłówkach zamiast w treści. |

## Podsumowanie

- Bez ochrony równoczesne edycje kończą się utraconą aktualizacją: ostatni zapis wygrywa po cichu.
- Blokada optymistyczna porównuje wersję widzianą przez klienta z aktualną i odrzuca nieaktualne zmiany z `409 Conflict`.
- Warunek `AND version = ?` w samym `UPDATE` czyni sprawdzenie i zapis jedną atomową instrukcją. Zero zmienionych wierszy oznacza brak zasobu albo konflikt.
- Repozytorium zgłasza wyjątek domenowy (`VersionConflict`), a warstwa HTTP zamienia go na `409`.
- Wersja jest opcjonalna. Wysyłaj ją przy edycji treści, a nie przy prostych przełącznikach.
- Klient przy `409` scala zmiany w różnych polach sam, a o zmianach w tych samych polach decyduje użytkownik.

---

## Ćwiczenia

### Ćwiczenie 1: Kto wygra? (Przewidź wynik)

Zadanie ma wersję 5. Po kolei przychodzą żądania:

1. `PATCH {"done": true, "version": 5}`
2. `PATCH {"title": "Ser", "version": 5}`
3. `PATCH {"title": "Ser"}`
4. `PATCH {"version": 7}`
5. `PATCH {"title": "Masło", "version": 7}`

Jaki status dostanie każde z nich i jaka będzie końcowa wersja zadania?

<details><summary>Odpowiedź</summary>

1. `200`, wersja 6.
2. `409`: klient widział wersję 5, a aktualna to 6.
3. `200`, wersja 7: bez wersji nie ma sprawdzenia.
4. `422`: pusta zmiana („brak pól do zmiany”), bo `version` sama nie jest zmianą. Walidacja zatrzymuje żądanie, zanim dotrze do bazy.
5. `200`, wersja 8.

Końcowa wersja: 8, tytuł „Masło”, `done = true`.

</details>

### Ćwiczenie 2: Bezpieczne usuwanie? (Znajdź błąd)

Ktoś proponuje: „Dodajmy wersję także do `DELETE /api/tasks/{id}?version=3`, żeby nikt nie usunął zadania, które ktoś inny właśnie zmienił”. Inna osoba odpowiada: „Wtedy po każdym `409` przy usuwaniu użytkownik musi odświeżyć widok i usunąć zadanie jeszcze raz, i to tylko po to, żeby i tak je usunąć”. Kto ma rację? Od czego to zależy?

<details><summary>Odpowiedź</summary>

Oboje mają rację, w różnych sytuacjach. Pytanie brzmi: czy zmiana, o której użytkownik nie wiedział, mogłaby zmienić jego decyzję o usunięciu? Gdy ktoś dopisał do zadania ważny komentarz albo przypisał je komuś innemu, warto, żeby usuwający to zobaczył. Gdy ktoś odhaczył „zrobione”, usunięcie i tak ma sens. W tablicy zadań `DELETE` nie sprawdza wersji. Po module 4.5 usuwać może tylko właściciel albo edytor projektu, więc ryzyko jest ograniczone. W systemach, w których usunięcie jest nieodwracalne i kosztowne (dokumenty, faktury), wersja przy usuwaniu albo „miękkie” usuwanie z możliwością przywrócenia (tombstones, moduł 6.2) to dobra praktyka.

</details>

### Ćwiczenie 3: Automatyczne scalanie (Zadanie)

Napisz funkcję `Future<Task> save(TaskboardApi api, Task before, Task edited)`, która zapisuje zmiany użytkownika (`edited` względem `before`) z wersją `before.version`. Przy `409` pobiera aktualne zadanie. Jeśli ktoś inny zmienił **inne** pola niż użytkownik, ponawia zapis z aktualną wersją. Jeśli te same, przekazuje `ApiException` dalej. Sprawdź oba przypadki w teście z `clientFor` (moduł 2.3).

<details><summary>Rozwiązanie</summary>

```dart nocheck
/// Pola zmienione między [a] i [b].
Set<String> changed(Task a, Task b) => {
  if (a.title != b.title) 'title',
  if (a.done != b.done) 'done',
  if (a.due != b.due) 'due',
};

Future<Task> save(TaskboardApi api, Task before, Task edited) async {
  TaskPatch patchFor(int version) => TaskPatch(
    title: edited.title != before.title ? edited.title : null,
    done: edited.done != before.done ? edited.done : null,
    due: edited.due != before.due ? (value: edited.due) : null,
    version: version,
  );
  try {
    return await api.updateTask(before.id, patchFor(before.version));
  } on ApiException catch (e) {
    if (e.status != 409) rethrow;
    final current = await api.getTask(before.id);
    final both = changed(before, edited).intersection(changed(before, current));
    if (both.isNotEmpty) rethrow; // te same pola: decyzja użytkownika
    return api.updateTask(before.id, patchFor(current.version));
  }
}
```

W moim teście: ktoś inny odhacza „zrobione” (wersja 2), a użytkownik zmienia tytuł na podstawie wersji 1. `save` scala zmiany i zwraca „Mleko 2%, done=true, v3”. Gdy potem ktoś inny zmienia tytuł, a użytkownik też zmienia tytuł, `save` przekazuje dalej `409`.

Ponowiony zapis też może dostać `409`, jeśli w międzyczasie zmieniono zadanie jeszcze raz. Ta implementacja wtedy przekazuje błąd dalej, a pętla z limitem prób byłaby naturalnym rozszerzeniem. Zwróć uwagę, że `patchFor` wysyła tylko pola zmienione przez użytkownika (pomysł z ćwiczenia 3 modułu 2.2). Gdyby wysyłał całe zadanie, ponowienie nadpisałoby zmianę drugiej osoby starymi wartościami.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Repozytorium i transakcje](03-repozytorium.md) · **Następny moduł:** [Współbieżność i wydajność](05-wydajnosc.md) · [Spis treści](../README.md)
