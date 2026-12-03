---
id: "2.3"
title: "Walidacja i obsługa błędów"
difficulty: "intermediate"
section: "02-rest"
prerequisites:
  - "Modele i JSON we wspólnym pakiecie"
  - "Modyfikatory klas i klasy zapieczętowane (samouczek Darta, 5.5)"
---

# 2.3 Walidacja i obsługa błędów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Modele i JSON](02-modele-json.md), z pierwszego samouczka: [Modyfikatory klas i klasy zapieczętowane](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Rozróżniać błędy klienta (`400`, `415`, `422`, `404`) od błędów serwera (`500`) i odpowiadać na każdy właściwie
  2. Zwracać błędy w standardowym formacie Problem Details (RFC 9457)
  3. Pisać reguły walidacji raz, we wspólnym pakiecie, dla formularza w aplikacji i dla serwera
  4. Zgłaszać błędy z handlerów wyjątkami z zapieczętowanej hierarchii `ApiError` i zamieniać je na odpowiedzi w jednym middleware
  5. Korzystać z API przez typowany klient, który zamienia błędy na wyjątki z pełnym opisem

---

## 1. Kto zawinił?

Moduł 2.2 skończył się trzema odpowiedziami `500` na błędy klienta. Każdy błąd ma swojego „winowajcę”, a status musi go wskazywać:

| Klient wysłał | Winowajca | Status | Co klient może zrobić |
|---------------|-----------|--------|----------------------|
| `text/plain` do endpointu JSON | kod klienta | `415` | poprawić kod |
| `{"title": "Bez cudzysłowu}` | kod klienta | `400` | poprawić kod |
| `{"title": 42}` | kod klienta albo stara wersja aplikacji | `422` | poprawić kod |
| `{"title": ""}` | **użytkownik** | `422` z polami | pokazać błąd przy polu „tytuł” |
| `GET /api/tasks/999` | nikt: zasobu nie ma albo go usunięto | `404` | odświeżyć widok |
| poprawne żądanie, ale serwer rzucił wyjątek | **serwer** | `500` | spróbować później, zgłosić błąd |

Tylko ostatni wiersz to błąd serwera. Wszystkie pozostałe muszą dostać status `4xx` i opis, który pozwala klientowi zareagować.

### Co zbudujemy

1. **Format błędu** (sekcja 2): model `Problem` we wspólnym pakiecie, zgodny ze standardem Problem Details.
2. **Reguły walidacji** (sekcja 3): funkcje `validateNewProject`, `validateNewTask` i `validateTaskPatch`, również we wspólnym pakiecie, żeby aplikacja mogła ich użyć w formularzach.
3. **Obsługa błędów na serwerze** (sekcja 4): hierarchia wyjątków `ApiError`, middleware `errorHandling`, funkcja `readBody`, która czyta i sprawdza treść żądania, oraz handlery przerobione tak, żeby zgłaszały błędy wyjątkami.
4. **Typowany klient** (sekcja 5): `TaskboardApi`, który zamienia odpowiedzi z błędem na wyjątek `ApiException`, i klient CLI przepisany na niego.

Tak będzie wyglądać droga błędu walidacji od handlera do kodu klienta:

```mermaid
sequenceDiagram
    participant K as TaskboardApi
    participant R as requestId
    participant E as errorHandling
    participant H as handler POST tasks
    K->>R: POST /api/projects/1/tasks, title pusty
    R->>E: żądanie z identyfikatorem
    E->>H: żądanie, dalej przez serverTiming i conditionalGet
    Note over H: readBody, validateNewTask:<br/>throw ValidationFailed
    H-->>E: wyjątek
    Note over E: problemFor:<br/>422, type validation
    E-->>R: odpowiedź application/problem+json
    R-->>K: 422 z nagłówkiem x-request-id
    Note over K: Problem.fromJson,<br/>throw ApiException
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Problem Details (RFC 9457)

Zamiast wymyślać własny format błędów, używamy standardu **Problem Details**. To obiekt JSON z typem treści `application/problem+json` i kilkoma znanymi polami:

```json
{
  "type": "validation",
  "title": "Niepoprawne dane",
  "status": 422,
  "errors": [{"field": "title", "message": "nie może być puste"}],
  "requestId": "e8166332ae5fa4af30bf3db15242b1c7"
}
```

| Pole | Znaczenie |
|------|-----------|
| `type` | identyfikator rodzaju błędu, po którym klient może rozgałęzić logikę; `about:blank` = „wystarczy status” |
| `title` | krótki opis rodzaju błędu, ten sam dla wszystkich wystąpień |
| `status` | kopia statusu HTTP (przydatna, gdy treść błędu jest logowana albo przekazywana dalej) |
| `detail` | opis tego konkretnego wystąpienia |
| `errors`, `requestId` | **rozszerzenia**: standard pozwala dodawać własne pola |

Standard zaleca, żeby `type` był adresem URI wskazującym dokumentację błędu, np. `https://taskboard.example/problems/validation`. W tablicy zadań używamy krótkich nazw, bo dokumentacji pod adresem nie mamy. Ważne jest, że `type` to stabilny identyfikator, którego klient używa w kodzie, a `title` i `detail` to tekst dla ludzi, który może się zmieniać.

Model błędu trafia do pakietu wspólnego, bo serwer go wysyła, a klienci odczytują. Plik zawiera stałą `problemContentType` z typem treści i klasę `Problem` z polami z tabeli powyżej. Poza znanymi już `fromJson` i `toJson` ma `toString`, które składa czytelny, wielowierszowy opis błędu. Użyje go klient CLI w sekcji 5:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/problem.dart
import 'validation.dart';

/// Typ treści błędów API (RFC 9457).
const problemContentType = 'application/problem+json';

/// Opis błędu API w formacie Problem Details (RFC 9457).
final class Problem {
  /// Identyfikator rodzaju błędu, np. `validation`; `about:blank`, gdy
  /// wystarcza sam status.
  final String type;
  final String title;
  final int status;
  final String? detail;
  final List<FieldError> errors;
  final String? requestId;

  const Problem({
    this.type = 'about:blank',
    required this.title,
    required this.status,
    this.detail,
    this.errors = const [],
    this.requestId,
  });

  factory Problem.fromJson(Map<String, Object?> json) => switch (json) {
    {'title': String title, 'status': int status} => Problem(
      type: json['type'] as String? ?? 'about:blank',
      title: title,
      status: status,
      detail: json['detail'] as String?,
      errors: [
        for (final e in json['errors'] as List? ?? const [])
          FieldError.fromJson(e as Map<String, Object?>),
      ],
      requestId: json['requestId'] as String?,
    ),
    _ => throw FormatException('Niepoprawny opis błędu', json),
  };

  Map<String, Object?> toJson() => {
    'type': type,
    'title': title,
    'status': status,
    'detail': ?detail,
    if (errors.isNotEmpty) 'errors': [for (final e in errors) e.toJson()],
    'requestId': ?requestId,
  };

  @override
  String toString() => [
    '$status $title',
    ?detail,
    for (final e in errors) '  - $e',
    if (requestId != null) '(id żądania: $requestId)',
  ].join('\n');
}
```

`'detail': ?detail` to **element z warunkiem `null`** (Dart 3.8): wpis trafia do mapy tylko wtedy, gdy wartość nie jest `null`. To samo w liście w `toString`: `?detail` dodaje element tylko wtedy, gdy istnieje. Dzięki temu `toJson` nie wysyła pól `"detail": null`.

## 3. Reguły walidacji we wspólnym pakiecie

Reguła „tytuł zadania ma 1–200 znaków” obowiązuje w formularzu aplikacji i na serwerze. Piszemy ją **raz**, w pliku `validation.dart`:

- stałe z maksymalnymi długościami nazwy projektu i tytułu zadania,
- klasa `FieldError`: błąd jednego pola (nazwa pola i komunikat), z JSON-em w obie strony, bo trafia do pola `errors` w `Problem`,
- prywatna funkcja `_text`, która sprawdza jedno pole tekstowe,
- trzy funkcje walidujące, po jednej na każdy model wejściowy.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/validation.dart
import 'models/project.dart';
import 'models/task.dart';

const maxProjectNameLength = 100;
const maxTaskTitleLength = 200;

/// Błąd jednego pola, np. do pokazania przy polu formularza.
final class FieldError {
  final String field;
  final String message;

  const FieldError(this.field, this.message);

  factory FieldError.fromJson(Map<String, Object?> json) => switch (json) {
    {'field': String field, 'message': String message} => FieldError(
      field,
      message,
    ),
    _ => throw FormatException('Niepoprawny błąd pola', json),
  };

  Map<String, Object?> toJson() => {'field': field, 'message': message};

  @override
  String toString() => '$field: $message';
}

FieldError? _text(String field, String value, int max) {
  final length = value.trim().runes.length;
  if (length == 0) return FieldError(field, 'nie może być puste');
  if (length > max) return FieldError(field, 'może mieć najwyżej $max znaków');
  return null;
}

List<FieldError> validateNewProject(NewProject input) => [
  ?_text('name', input.name, maxProjectNameLength),
];

List<FieldError> validateNewTask(NewTask input) => [
  ?_text('title', input.title, maxTaskTitleLength),
];

List<FieldError> validateTaskPatch(TaskPatch patch) => [
  if (patch.isEmpty) const FieldError('', 'brak pól do zmiany'),
  if (patch.title case final title?) ?_text('title', title, maxTaskTitleLength),
];
```

Kilka szczegółów:

- **Długość w znakach, nie w jednostkach UTF-16.** `String.length` liczy jednostki UTF-16, więc każde emoji liczy się podwójnie. Użytkownik, który wpisał 200 znaków, zobaczyłby „za długie”. `runes.length` liczy punkty kodowe Unicode (moduł 1.4 pierwszego samouczka).
- **`trim()` przed sprawdzeniem pustości.** Tytuł z samych spacji to też pusty tytuł.
- **Funkcje zwracają listę błędów, a nie pierwszy błąd.** Formularz może pokazać wszystkie naraz.
- **`?_text(...)`** w literale listy dodaje element tylko wtedy, gdy funkcja zwróciła błąd.

Oba nowe pliki, `problem.dart` i `validation.dart`, trzeba dopisać do eksportów biblioteki `packages/taskboard_shared/lib/taskboard_shared.dart`, tak jak modele w module 2.2. W tym samym miejscu dochodzi eksport klienta API z sekcji 5:

```dart nocheck
export 'src/client/taskboard_api.dart';
export 'src/problem.dart';
export 'src/validation.dart';
```

Testy walidacji sprawdzają przypadki brzegowe: tytuł z samych białych znaków, długość liczoną w znakach (200 emoji przechodzi, 201 znaków już nie), pusty `PATCH`, a na koniec zapis i odczyt `Problem`:

```dart nocheck
// Plik: packages/taskboard_shared/test/validation_test.dart
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  test('poprawne zadanie nie ma błędów', () {
    expect(validateNewTask(const NewTask(title: 'Kupić mleko')), isEmpty);
  });

  test('pusty albo biały tytuł', () {
    final errors = validateNewTask(const NewTask(title: '  \n '));
    expect(errors.single.field, 'title');
    expect(errors.single.message, 'nie może być puste');
  });

  test('długość liczona w znakach, nie w jednostkach UTF-16', () {
    final emoji = '👍' * maxTaskTitleLength; // 400 jednostek UTF-16
    expect(validateNewTask(NewTask(title: emoji)), isEmpty);
    expect(validateNewTask(NewTask(title: '$emoji!')), hasLength(1));
  });

  test('pusty PATCH i zły tytuł w PATCH', () {
    expect(
      validateTaskPatch(const TaskPatch()).single.message,
      'brak pól do zmiany',
    );
    expect(validateTaskPatch(const TaskPatch(title: '')).single.field, 'title');
    expect(validateTaskPatch(const TaskPatch(done: true)), isEmpty);
  });

  test('Problem: JSON w obie strony', () {
    const problem = Problem(
      type: 'validation',
      title: 'Niepoprawne dane',
      status: 422,
      errors: [FieldError('title', 'nie może być puste')],
      requestId: 'abc',
    );
    final copy = Problem.fromJson(problem.toJson());
    expect(copy.toJson(), problem.toJson());
    expect(problem.toJson().containsKey('detail'), isFalse);
  });
}
```

**We Flutterze:** te same funkcje służą do walidacji formularza, zanim cokolwiek pójdzie do serwera. Pole `TextFormField` dostaje `validator: (value) => validateNewTask(NewTask(title: value ?? '')).firstOrNull?.message`. Użytkownik widzi błąd od razu, a serwer i tak sprawdzi dane ponownie, bo żądanie może przyjść z dowolnego źródła (moduł 0.3).

## 4. Hierarchia błędów na serwerze

Handler, który wykrył błąd klienta, **rzuca wyjątek**, zamiast budować odpowiedź. Dzięki temu funkcje pomocnicze (np. „pobierz projekt albo zgłoś 404”) mogą przerwać obsługę żądania z dowolnej głębokości, a format odpowiedzi powstaje w jednym miejscu.

Plik `errors.dart` ma cztery części:

- **`ApiError`**: zapieczętowana (`sealed`) klasa bazowa z opcjonalnym opisem `detail` i cztery podklasy: `BadRequest`, `NotFound`, `UnsupportedMediaType` i `ValidationFailed` (ta ostatnia niesie też listę błędów pól),
- **`problemFor`**: zamienia wyjątek na `Problem` z odpowiednim statusem, typem i tytułem,
- **`problemResponse`**: buduje z `Problem` odpowiedź HTTP z typem `application/problem+json`,
- **`errorHandling`**: middleware, który łapie wyjątki z warstw wewnętrznych i zamienia je na takie odpowiedzi.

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

final class UnsupportedMediaType extends ApiError {
  const UnsupportedMediaType(super.detail);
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

Dlaczego `sealed`? `problemFor` mapuje każdy rodzaj błędu na status wyrażeniem `switch` **bez gałęzi domyślnej**. Gdy w module 3.4 dodamy `Conflict` (409), a w 4.3 `Unauthorized` (401), kompilator wskaże `problemFor` jako miejsce, którego zapomnieliśmy zaktualizować. To kontrola wyczerpywalności z [modułu 5.5 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/05-oop/05-class-modifiers.md) w praktyce.

`errorHandling()` łapie najpierw `ApiError`, czyli błędy klienta, z pełnym opisem w odpowiedzi. Potem łapie **wszystko inne** (`catch` bez typu), także `Error`, np. `TypeError` czy `StateError`. Te kończą się neutralnym `500`, a szczegóły i stos wywołań trafiają tylko do `stderr`, czyli do logu serwera. Ćwiczenie 2 pokazuje, co się dzieje, gdy łapie się tylko `Exception`.

### Odczyt treści żądania

Wszystkie kroki od surowych bajtów do zwalidowanego modelu zbiera jedna funkcja. Jest generyczna: dostaje fabrykę `fromJson` modelu i opcjonalnie funkcję walidującą, a zwraca gotowy model albo rzuca odpowiedni `ApiError`:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/body.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'errors.dart';

/// Czyta treść żądania jako obiekt JSON i zamienia ją w model.
///
/// * zły `content-type` → `415`,
/// * zepsuty JSON albo nie-obiekt → `400`,
/// * poprawny JSON o złym kształcie (`fromJson` rzuca) → `422`,
/// * dane niezgodne z regułami ([validate]) → `422` z listą pól.
Future<T> readBody<T>(
  Request request,
  T Function(Map<String, Object?>) fromJson, {
  List<FieldError> Function(T)? validate,
}) async {
  if (request.mimeType != 'application/json') {
    throw const UnsupportedMediaType('Oczekiwano application/json');
  }
  final Object? json;
  try {
    json = jsonDecode(await request.readAsString());
  } on FormatException catch (e) {
    throw BadRequest('Niepoprawny JSON: ${e.message}');
  }
  if (json is! Map<String, Object?>) {
    throw const BadRequest('Oczekiwano obiektu JSON');
  }
  final T value;
  try {
    value = fromJson(json);
  } on FormatException catch (e) {
    throw ValidationFailed(const [], e.message);
  }
  final errors = validate?.call(value) ?? const [];
  if (errors.isNotEmpty) throw ValidationFailed(errors);
  return value;
}
```

Kolejność sprawdzeń odpowiada tabeli z sekcji 1. Pierwszy błąd przerywa obsługę: nie ma sensu walidować pól JSON-a, który się nie parsuje.

### Endpointy po zmianach

Funkcje `notFound` i `badRequest` z modułu 2.2 znikają z `json.dart`. Ich rolę przejmują wyjątki `NotFound` i `BadRequest`.

Plik `packages/taskboard_server/lib/src/http/json.dart`:

```diff
     headers: {...headers, 'content-type': jsonContentType},
   );
 }
-
-/// `404` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
-Response notFound(String message) =>
-    jsonResponse({'error': message}, statusCode: 404);
-
-/// `400` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
-Response badRequest(String message) =>
-    jsonResponse({'error': message}, statusCode: 400);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/json.dart</code> (19 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/json.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';

const jsonContentType = 'application/json; charset=utf-8';

/// Odpowiedź z treścią JSON i jawnie ustawionym `content-type`.
Response jsonResponse(
  Object? body, {
  int statusCode = 200,
  Map<String, String> headers = const {},
}) {
  return Response(
    statusCode,
    body: jsonEncode(body),
    headers: {...headers, 'content-type': jsonContentType},
  );
}
```

</details>

Handlery rzucają wyjątki i czytają treść przez `readBody`. W projektach widać obie zmiany w czystej postaci. `POST` zamiast `jsonDecode` i rzutowania woła `readBody` z fabryką i walidacją, a `GET` i `DELETE` zamiast zwracać `notFound(...)` rzucają `NotFound`. Import `dart:convert` nie jest już potrzebny.

Plik `packages/taskboard_server/lib/src/routes/project_routes.dart`:

```diff
-import 'dart:convert';
-
 import 'package:shelf/shelf.dart';
@@ … @@
 import '../data/repository.dart';
+import '../http/body.dart';
+import '../http/errors.dart';
 import '../http/json.dart';
@@ … @@
       'POST': (Request request) async {
-        final json = jsonDecode(await request.readAsString());
-        final project = await repo.createProject(
-          NewProject.fromJson(json as Map<String, Object?>),
+        final input = await readBody(
+          request,
+          NewProject.fromJson,
+          validate: validateNewProject,
         );
+        final project = await repo.createProject(input);
@@ … @@
       'GET': (Request request, String id) async {
         final project = await repo.getProject(int.parse(id));
-        return project == null
-            ? notFound('Nie ma projektu $id')
-            : jsonResponse(project.toJson());
+        if (project == null) throw NotFound('Nie ma projektu $id');
+        return jsonResponse(project.toJson());
       },
       'DELETE': (Request request, String id) async {
-        final deleted = await repo.deleteProject(int.parse(id));
-        return deleted ? Response(204) : notFound('Nie ma projektu $id');
+        if (!await repo.deleteProject(int.parse(id))) {
+          throw NotFound('Nie ma projektu $id');
+        }
+        return Response(204);
       },
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/project_routes.dart</code> (46 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/project_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

void addProjectRoutes(Router api, TaskboardRepository repo) {
  api
    ..methods('/projects', {
      'GET': (Request request) async {
        final projects = await repo.listProjects();
        return jsonResponse([for (final p in projects) p.toJson()]);
      },
      'POST': (Request request) async {
        final input = await readBody(
          request,
          NewProject.fromJson,
          validate: validateNewProject,
        );
        final project = await repo.createProject(input);
        return jsonResponse(
          project.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/projects/${project.id}'},
        );
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final project = await repo.getProject(int.parse(id));
        if (project == null) throw NotFound('Nie ma projektu $id');
        return jsonResponse(project.toJson());
      },
      'DELETE': (Request request, String id) async {
        if (!await repo.deleteProject(int.parse(id))) {
          throw NotFound('Nie ma projektu $id');
        }
        return Response(204);
      },
    });
}
```

</details>

W zadaniach handlery `POST`, `GET`, `PATCH` i `DELETE` zmieniają się dokładnie tak samo jak w projektach (te same importy, `readBody` z `validateNewTask` albo `validateTaskPatch`, `throw NotFound`). Diff całego pliku miałby prawie 80 zmienionych linii, więc pokazujemy tylko to, co nowe. Powtarzane w dwóch handlerach sprawdzenie „czy projekt istnieje” trafia do funkcji lokalnej `existingProject`, a parametr `done` wraca do wyrażenia `switch`:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart` (wybrane fragmenty):

```diff
 void addTaskRoutes(Router api, TaskboardRepository repo) {
+  Future<int> existingProject(String id) async {
+    final projectId = int.parse(id);
+    if (await repo.getProject(projectId) == null) {
+      throw NotFound('Nie ma projektu $id');
+    }
+    return projectId;
+  }
+
   api
     ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
       'GET': (Request request, String id) async {
-        final projectId = int.parse(id);
-        if (await repo.getProject(projectId) == null) {
-          return notFound('Nie ma projektu $id');
-        }
+        final projectId = await existingProject(id);
         final query = request.url.queryParameters;
-        final bool? done;
-        switch (query['done']) {
-          case null:
-            done = null;
-          case 'true':
-            done = true;
-          case 'false':
-            done = false;
-          case final other:
-            return badRequest('done musi być true albo false, jest: $other');
-        }
+        final done = switch (query['done']) {
+          null => null,
+          'true' => true,
+          'false' => false,
+          final other => throw BadRequest(
+            'done musi być true albo false, jest: $other',
+          ),
+        };
         final cursor = query['cursor'];
         final afterId = decodeCursor(cursor);
         if (cursor != null && afterId == null) {
-          return badRequest('Niepoprawny kursor');
+          throw const BadRequest('Niepoprawny kursor');
         }
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (95 linii)</summary>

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

void addTaskRoutes(Router api, TaskboardRepository repo) {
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
        final task = await repo.updateTask(int.parse(id), patch);
        if (task == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(task.toJson());
      },
      'DELETE': (Request request, String id) async {
        if (!await repo.deleteTask(int.parse(id))) {
          throw NotFound('Nie ma zadania $id');
        }
        return Response(204);
      },
    });
}
```

</details>

Parametr `done` znów jest parsowany wyrażeniem `switch`. W module 2.2 nie było to możliwe, bo potrzebny był `return`. Teraz nieznana wartość kończy się `throw`, a `throw` **jest** wyrażeniem i może stać w gałęzi `switch`.

Funkcja lokalna `existingProject` zastępuje powtarzany kod „pobierz projekt albo 404”. Rzucony w niej `NotFound` przerywa handler, który ją wywołał.

### Miejsce w pipeline

Middleware `errorHandling` trafia do pipeline'u zaraz za `requestId`. Zmienia się też `_apiNotFound`: zamiast zwracać odpowiedź, rzuca `NotFound`. Funkcja o typie zwracanym `Response` może tak zrobić, bo `throw` jest wyrażeniem.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'data/repository.dart';
+import 'http/errors.dart';
 import 'http/etag.dart';
@@ buildHandler(...) @@
       .addMiddleware(logRequests())
       .addMiddleware(requestId())
+      .addMiddleware(errorHandling())
       .addMiddleware(serverTiming())
@@ _apiNotFound(...) @@
 Response _apiNotFound(Request request) =>
-    notFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
+    throw NotFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (61 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'data/repository.dart';
import 'http/errors.dart';
import 'http/etag.dart';
import 'http/json.dart';
import 'http/middleware.dart';
import 'http/routing.dart';
import 'routes/project_routes.dart';
import 'routes/task_routes.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({
  required TaskboardRepository repository,
  String? publicDir,
}) {
  final api = Router(notFoundHandler: _apiNotFound)
    ..methods('/info', {'GET': _info});
  addProjectRoutes(api, repository);
  addTaskRoutes(api, repository);

  final root = publicDir == null
      ? Router()
      : Router(
          notFoundHandler: createStaticHandler(
            publicDir,
            defaultDocument: 'index.html',
          ),
        );
  root
    ..get(healthPath, _health)
    ..mount('$apiPrefix/', api.call);

  return const Pipeline()
      .addMiddleware(logRequests())
      .addMiddleware(requestId())
      .addMiddleware(errorHandling())
      .addMiddleware(serverTiming())
      .addMiddleware(conditionalGet())
      .addHandler(root.call);
}

Response _health(Request request) {
  return jsonResponse({'status': 'ok', 'apiVersion': apiVersion});
}

Response _info(Request request) {
  return jsonResponse({
    'apiVersion': apiVersion,
    'serverTime': DateTime.now().toUtc().toIso8601String(),
  });
}

Response _apiNotFound(Request request) =>
    throw NotFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

</details>

`errorHandling()` stoi **wewnątrz** `requestId()`. Wyjątek zamienia się w odpowiedź, zanim dotrze do warstwy identyfikatora, więc odpowiedź `500` też dostaje nagłówek `x-request-id`. To rozwiązanie problemu opisanego w module 1.2. Jest też wewnątrz `logRequests()`, więc log żądań pokazuje status `500` zamiast wyjątku.

`_apiNotFound` też rzuca `NotFound`, a w odpowiedź zamienia go ten sam middleware.

### Testy błędów

Testy wysyłają do prawdziwego `buildHandler` po jednym żądaniu na każdy wiersz tabeli z sekcji 1 i sprawdzają status oraz treść błędu odczytaną jako `Problem`. Ostatni test buduje osobny pipeline z handlerem, który zawsze rzuca `StateError`, żeby sprawdzić ścieżkę `500`:

```dart nocheck
// Plik: packages/taskboard_server/test/errors_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/http/errors.dart';
import 'package:taskboard_server/src/http/middleware.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  final handler = buildHandler(repository: InMemoryRepository());

  setUpAll(() async {
    await handler(
      Request(
        'POST',
        Uri.parse('http://localhost/api/projects'),
        headers: {'content-type': 'application/json'},
        body: '{"name": "Dom"}',
      ),
    );
  });

  Future<(Response, Problem)> post(String body, {String? type}) async {
    final response = await handler(
      Request(
        'POST',
        Uri.parse('http://localhost/api/projects/1/tasks'),
        headers: {'content-type': type ?? 'application/json'},
        body: body,
      ),
    );
    final json = jsonDecode(await response.readAsString());
    return (response, Problem.fromJson(json as Map<String, Object?>));
  }

  test('zły content-type to 415', () async {
    final (response, problem) = await post('{}', type: 'text/plain');
    expect(response.statusCode, 415);
    expect(response.mimeType, problemContentType);
    expect(problem.status, 415);
  });

  test('zepsuty JSON to 400', () async {
    final (response, problem) = await post('{"title": ');
    expect(response.statusCode, 400);
    expect(problem.detail, startsWith('Niepoprawny JSON'));
  });

  test('JSON, który nie jest obiektem, to 400', () async {
    final (response, _) = await post('[1, 2]');
    expect(response.statusCode, 400);
  });

  test('zły kształt danych to 422', () async {
    final (response, problem) = await post('{"title": 42}');
    expect(response.statusCode, 422);
    expect(problem.type, 'validation');
  });

  test('złamane reguły to 422 z listą pól', () async {
    final (response, problem) = await post('{"title": "   "}');
    expect(response.statusCode, 422);
    expect(problem.errors.single.field, 'title');
  });

  test('nieoczekiwany wyjątek to 500 bez szczegółów, z id żądania', () async {
    final failing = const Pipeline()
        .addMiddleware(requestId(generate: () => 'id-123'))
        .addMiddleware(errorHandling())
        .addHandler((request) => throw StateError('tajne dane'));
    final response = await failing(
      Request('GET', Uri.parse('http://localhost/')),
    );
    final text = await response.readAsString();
    expect(response.statusCode, 500);
    expect(response.headers['x-request-id'], 'id-123');
    expect(text, isNot(contains('tajne')));
    expect(
      Problem.fromJson(jsonDecode(text) as Map<String, Object?>),
      isA<Problem>().having((p) => p.requestId, 'requestId', 'id-123'),
    );
  });
}
```

Ostatni test sprawdza trzy rzeczy, które łatwo zepsuć: status `500`, obecność identyfikatora żądania i **brak** treści wyjątku w odpowiedzi. Dotychczasowe testy dostały dwie poprawki: `api_test.dart` wysyła teraz nagłówek `content-type: application/json` (bez niego serwer słusznie odpowiada `415`), a `routing_test.dart` w obu testach nieznanej ścieżki API (`404` i „nie trafia do plików”) oczekuje typu `problemContentType` (z `package:taskboard_shared`) zamiast `application/json`.

---

## 5. Typowany klient API

Skoro serwer opisuje błędy w standardowy sposób, klient może zamieniać je na wyjątki z pełną informacją. `TaskboardApi` w pakiecie wspólnym opakowuje wszystkie endpointy w metody z typami z modelu. W pliku są:

- **`ApiException`**: wyjątek z obiektem `Problem` w środku i skrótem `status`,
- **`TaskboardApi`**: po jednej metodzie na każdy endpoint z kontraktu (moduł 2.1), np. `createTask(int projectId, NewTask input)` zwraca `Future<Task>`,
- **`_send`**: jedyne miejsce, które naprawdę wysyła żądanie, koduje treść do JSON-a i rzuca `ApiException` dla statusów `4xx` i `5xx`,
- **`_problemFrom`**: odczytuje z odpowiedzi `Problem` albo, gdy odpowiedź nie pochodzi z naszego API, buduje go ze statusu.

Klient przyjmuje opcjonalny `http.Client`. W aplikacji nie trzeba go podawać, a test w tej sekcji podstawia klienta bez sieci:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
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
    String? cursor,
    int? limit,
  }) async {
    final query = {
      if (done != null) 'done': '$done',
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

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) async {
    final request = http.Request(method, baseUrl.resolve(path));
    request.headers['accept'] = 'application/json';
    if (body != null) {
      request.headers['content-type'] = 'application/json; charset=utf-8';
      request.body = jsonEncode(body);
    }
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

Pakiet wspólny zależy teraz od `package:http`:

```bash
cd packages/taskboard_shared && dart pub add http && cd ../..
```

`package:http` nie łamie zasady z modułu 0.3. Sam importuje `dart:io` tylko warunkowo, a pod Flutter Web używa API przeglądarki. Test platformy przechodzi, bo `lib/` naszego pakietu nadal nie importuje `dart:io`.

Klient wysyła `accept: application/json`, a odpowiedzi błędów zamienia na `ApiException` z obiektem `Problem`. Gdy błąd przychodzi spoza API (np. `502` z reverse proxy, z HTML-em w treści), klient buduje `Problem` ze statusu, więc kod wywołujący zawsze dostaje ten sam typ wyjątku.

Klienta da się przetestować przeciwko prawdziwemu handlerowi serwera **bez sieci**. `MockClient` z `package:http/testing.dart` przyjmuje funkcję, która zamienia żądanie `package:http` w odpowiedź, a my przekazujemy je do handlera shelf:

```dart nocheck
// Plik: packages/taskboard_server/test/client_test.dart
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

/// Klient HTTP, który zamiast sieci wywołuje handler shelf bezpośrednio.
http.Client clientFor(Handler handler) => MockClient((request) async {
  final response = await handler(
    Request(
      request.method,
      request.url,
      headers: request.headers,
      body: request.bodyBytes,
    ),
  );
  return http.Response.bytes(
    await response.read().expand((chunk) => chunk).toList(),
    response.statusCode,
    headers: response.headers,
  );
});

void main() {
  late TaskboardApi api;

  setUp(() {
    final handler = buildHandler(repository: InMemoryRepository());
    api = TaskboardApi(
      Uri.parse('http://localhost:8080'),
      client: clientFor(handler),
    );
  });

  test('typowany klient: pełny scenariusz', () async {
    final project = await api.createProject(const NewProject(name: 'Dom'));
    final task = await api.createTask(
      project.id,
      NewTask(title: 'Kupić mleko', due: DateTime.utc(2026, 12, 24)),
    );
    final updated = await api.updateTask(
      task.id,
      const TaskPatch(done: true, due: (value: null)),
    );
    expect(updated.done, isTrue);
    expect(updated.due, isNull);

    final page = await api.listTasks(project.id, done: true);
    expect(page.items.single.id, task.id);
  });

  test('błędy API jako ApiException z opisem', () async {
    final project = await api.createProject(const NewProject(name: 'Dom'));
    await expectLater(
      api.createTask(project.id, const NewTask(title: '')),
      throwsA(
        isA<ApiException>()
            .having((e) => e.status, 'status', 422)
            .having((e) => e.problem.errors.single.field, 'pole', 'title'),
      ),
    );
    await expectLater(
      api.getTask(999),
      throwsA(isA<ApiException>().having((e) => e.status, 'status', 404)),
    );
  });
}
```

Ten test sprawdza zgodność obu stron kontraktu: serwer i klient używają tych samych modeli, a test przechodzi przez pełne kodowanie JSON i HTTP po obu stronach.

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:00 +51: All tests passed!
```

### Klient CLI na typowanym kliencie

Klient CLI z modułu 1.3 umiał tylko `health` i `info` i sam składał żądania przez `http.get`. Teraz korzysta z `TaskboardApi` i obsługuje cały kontrakt. Zmienia się prawie cały plik, więc zamiast diffu krótki przewodnik:

- **`_usage`** opisuje wszystkie polecenia: projekty, zadania, dodawanie, oznaczanie jako zrobione i usuwanie,
- **`main`** dostaje opcje `--done` i `--due`, tworzy `TaskboardApi` i w jednym miejscu zamienia wyjątki na komunikaty i kody wyjścia,
- **`run`** to `switch` po argumentach, w którym każde polecenie woła jedną metodę klienta API, a wynik zwraca jako kod wyjścia,
- **`printTask`** wypisuje zadanie w jednej linii.

Najwięcej daje obsługa błędów w `main`. Każdy rodzaj porażki ma osobny komunikat i kod wyjścia, a `finally` zamyka klienta HTTP niezależnie od wyniku:

```dart nocheck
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
```

`FormatException` pochodzi tu z argumentów użytkownika: `int.parse` dla identyfikatora albo `dateFromJson` dla `--due`. `Błąd API: $e` korzysta z `Problem.toString` z sekcji 2.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (117 linii)</summary>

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
  task-rm <zadanie>            usuń zadanie''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due');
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
    case ['task-rm', final id]:
      await api.deleteTask(int.parse(id));
      print('Usunięto zadanie $id');
    default:
      stderr.writeln(_usage);
      return 64; // EX_USAGE
  }
  return 0;
}

void printTask(Task task) {
  final due = task.due == null ? '' : '  (termin: ${dateToJson(task.due!)})';
  print('${task.id}\t[${task.done ? 'x' : ' '}] ${task.title}$due');
}
```

</details>

Polecenie `tasks` pobiera wszystkie strony w pętli `do`/`while` aż do `nextCursor == null`. Błędy mają osobne kody wyjścia: `1` dla błędu API, `64` dla złych argumentów, `69` dla braku połączenia.

### Sprawdzenie

```bash
dart run taskboard_client project-add Dom
dart run taskboard_client task-add 1 'Kupić mleko' --due=2026-12-24T18:00:00Z
dart run taskboard_client task-add 1 'Wynieść śmieci'
dart run taskboard_client task-done 1
dart run taskboard_client tasks 1
dart run taskboard_client tasks 1 --done=false
```

```
Utworzono projekt 1: Dom
1	[ ] Kupić mleko  (termin: 2026-12-24T18:00:00.000Z)
2	[ ] Wynieść śmieci
1	[x] Kupić mleko  (termin: 2026-12-24T18:00:00.000Z)
1	[x] Kupić mleko  (termin: 2026-12-24T18:00:00.000Z)
2	[ ] Wynieść śmieci
2	[ ] Wynieść śmieci
```

Błędy po stronie klienta:

```bash
dart run taskboard_client task-add 1 '   '
dart run taskboard_client task-rm 99
dart run taskboard_client task-add 1 x --due=2026-12-24
```

```
Błąd API: 422 Niepoprawne dane
  - title: nie może być puste
(id żądania: a0fc3b06832256437967f7d58110d0c7)
Błąd API: 404 Not Found
Nie ma zadania 99
(id żądania: 439078429082044498bcc1595f558578)
Niepoprawny argument: Oczekiwano daty ISO 8601 w UTC (2026-12-24)
```

I te same błędy przez `curl` (pomijam stałe nagłówki):

```bash
curl -i --json '{"title": "Bez cudzysłowu}' localhost:8080/api/projects/1/tasks
```

```
HTTP/1.1 400 Bad Request
content-length: 153
content-type: application/problem+json; charset=utf-8
x-request-id: e4b144adf0238802668101fd02fabda7

{"type":"about:blank","title":"Bad Request","status":400,"detail":"Niepoprawny JSON: Unterminated string","requestId":"e4b144adf0238802668101fd02fabda7"}
```

```bash
curl -i --json '{"title": ""}' localhost:8080/api/projects/1/tasks
```

```
HTTP/1.1 422 Status 422
content-length: 170
content-type: application/problem+json; charset=utf-8
x-request-id: e8166332ae5fa4af30bf3db15242b1c7

{"type":"validation","title":"Niepoprawne dane","status":422,"errors":[{"field":"title","message":"nie może być puste"}],"requestId":"e8166332ae5fa4af30bf3db15242b1c7"}
```

`Status 422` w linii statusu to nie błąd: `dart:io` nie ma wbudowanej nazwy dla tego kodu. Klienci HTTP patrzą wyłącznie na liczbę, a w HTTP/2 nazw statusów w ogóle nie ma.

```bash
curl -H 'content-type: text/plain' -d 'x' localhost:8080/api/projects/1/tasks
curl --json '{"title": 42}' localhost:8080/api/projects/1/tasks
```

```
{"type":"about:blank","title":"Unsupported Media Type","status":415,"detail":"Oczekiwano application/json","requestId":"f3b135eba228f2f523025345489cebd3"}
{"type":"validation","title":"Niepoprawne dane","status":422,"detail":"Oczekiwano {\"title\": \"...\"}","requestId":"c8693919b330d282c0b1086c710c77aa"}
```

---

## Ściągawka

| Sytuacja | Status | Na co uważać |
|----------|--------|--------------|
| `content-type` inny niż JSON | `415 Unsupported Media Type` | Bez sprawdzenia formularz HTML czy przypadkowy tekst trafi do parsera JSON. |
| Zepsuty JSON, JSON niebędący obiektem | `400 Bad Request` | `jsonDecode` rzuca `FormatException`, a bez obsługi wychodzi z tego `500`. |
| Poprawny JSON o złym kształcie (`"title": 42`) | `422 Unprocessable Content` | Błąd danych, nie składni. |
| Złamane reguły (pusty tytuł) | `422` z listą pól | Klient pokazuje błędy przy konkretnych polach formularza. |
| Brak zasobu | `404` | |
| Każdy inny wyjątek | `500` | Bez treści wyjątku w odpowiedzi, ze szczegółami i stosem w logu serwera. |
| Format błędu | `application/problem+json` (RFC 9457) | Zawsze z `requestId`, żeby zgłoszenie od użytkownika dało się znaleźć w logach. |
| Hierarchia błędów | `sealed class ApiError` + wyczerpujący `switch` | Middleware łapiący tylko `Exception` przepuści `TypeError` i inne `Error`. |

---

## Podsumowanie

- Status wskazuje winowajcę: `415`/`400`/`422`/`404` to błędy klienta z opisem, `500` to błąd serwera bez szczegółów.
- Błędy idą w formacie Problem Details (`application/problem+json`): `type`, `title`, `status`, `detail` oraz rozszerzenia `errors` i `requestId`.
- Reguły walidacji leżą w pakiecie wspólnym. Aplikacja używa ich w formularzach, serwer sprawdza dane ponownie.
- Handlery rzucają wyjątki z zapieczętowanej hierarchii `ApiError`. Wyczerpujący `switch` w `problemFor` pilnuje, żeby każdy rodzaj miał swój status.
- Middleware błędów stoi wewnątrz `requestId`, łapie **wszystko** (nie tylko `Exception`) i nie ujawnia treści nieoczekiwanych wyjątków.
- Typowany klient w pakiecie wspólnym zamienia błędy na `ApiException`. Test z `MockClient` sprawdza zgodność klienta i serwera bez sieci.

---

## Ćwiczenia

### Ćwiczenie 1: Który status? (Przewidź wynik)

Serwer ma jeden projekt o identyfikatorze 1 i zadanie 1. Jaki status dostanie każde żądanie?

1. `POST /api/projects/1/tasks`, `content-type: application/json`, treść `{"title": "Mleko", "due": "jutro"}`
2. `POST /api/projects/2/tasks`, `content-type: application/json`, treść `{"title": `
3. `PATCH /api/tasks/1`, treść `{"done": true}`, **bez** nagłówka `content-type`
4. `PATCH /api/tasks/1`, `content-type: application/json; charset=utf-8`, treść `{}`
5. `POST /api/projects`, `content-type: application/json`, treść `"Dom"`

<details><summary>Odpowiedź</summary>

1. **`422`**: JSON jest poprawny, ale `nullableDateFromJson` rzuca `FormatException` dla `"jutro"`, a `readBody` zamienia go na `422` z `detail` „Oczekiwano daty ISO 8601 w UTC”.
2. **`404`**: handler najpierw sprawdza istnienie projektu (`existingProject`), więc do zepsutego JSON-a w ogóle nie dochodzi. Kolejność sprawdzeń decyduje o tym, który błąd klient zobaczy jako pierwszy.
3. **`415`**: brak `content-type` to `mimeType == null`, a to nie `application/json`.
4. **`422`** z błędem „brak pól do zmiany”: `charset` nie przeszkadza, bo `mimeType` pomija parametry, a pusty `PATCH` zatrzymuje się na walidacji.
5. **`400`**: `"Dom"` to poprawny JSON, ale nie obiekt, a `readBody` wymaga obiektu.

</details>

### Ćwiczenie 2: Siatka na wyjątki (Znajdź błąd)

```dart
import 'package:shelf/shelf.dart';

Middleware errorHandling() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } on Exception catch (e) {
        return Response.internalServerError(body: 'obsłużone: $e');
      }
    };
  };
}

Future<Response> handler(Request request) async {
  final json = <String, Object?>{'limit': '10'};
  final limit = json['limit'] as int; // TypeError
  return Response.ok('limit=$limit');
}

Future<void> main() async {
  final app = const Pipeline()
      .addMiddleware(errorHandling())
      .addHandler(handler);
  try {
    final response = await app(Request('GET', Uri.parse('http://localhost/')));
    print(await response.readAsString());
  } catch (e) {
    print('wyciekło: ${e.runtimeType}');
    print(e is Exception);
    print(e is Error);
  }
}
```

Co wypisze program? Co zobaczy klient HTTP, gdyby taki middleware działał w serwerze?

<details><summary>Odpowiedź</summary>

```
wyciekło: _TypeError
false
true
```

`json['limit'] as int` dla napisu rzuca `TypeError`, który jest `Error`, a nie `Exception`. `on Exception` go nie łapie, więc wyjątek wylatuje z middleware. W prawdziwym serwerze złapałoby go dopiero `shelf_io` i odpowiedziało gołym `500 Internal Server Error` w `text/plain`: bez Problem Details, bez `requestId` w treści i bez wpisu w naszym formacie logu.

Middleware z tego modułu używa `catch (error, stack)` bez typu, bo jego zadaniem jest zamienić **każdy** wyjątek na kontrolowaną odpowiedź. To jedno z niewielu miejsc, w których łapanie `Error` jest uzasadnione: nie po to, żeby błąd „naprawić”, tylko żeby go zalogować i odpowiedzieć klientowi w przewidywalnym formacie.

</details>

### Ćwiczenie 3: Wszystkie strony jako strumień (Zadanie)

Polecenie `tasks` w kliencie CLI pobiera strony w pętli. Dodaj do `TaskboardApi` rozszerzenie z metodą `Stream<Task> allTasks(int projectId, {bool? done})`, która pobiera kolejne strony **dopiero wtedy**, gdy odbiorca strumienia potrzebuje kolejnych zadań. Sprawdź w teście (jak w `client_test.dart`), że dla 45 zadań strumień zwraca wszystkie 45, a `allTasks(...).take(3)` wykonuje tylko jedno żądanie.

<details><summary>Rozwiązanie</summary>

```dart nocheck
extension AllTasks on TaskboardApi {
  Stream<Task> allTasks(int projectId, {bool? done}) async* {
    String? cursor;
    do {
      final page = await listTasks(projectId, done: done, cursor: cursor);
      yield* Stream.fromIterable(page.items);
      cursor = page.nextCursor;
    } while (cursor != null);
  }
}
```

Generator `async*` (moduł 8.2 pierwszego samouczka) wstrzymuje się na `yield*`, dopóki odbiorca nie zażąda kolejnych elementów. `take(3)` po trzecim elemencie anuluje subskrypcję, więc generator nigdy nie dochodzi do drugiego `listTasks`. W aplikacji Flutter to naturalny model dla listy z doczytywaniem: kolejne strony pobierają się, gdy użytkownik przewija.

Żeby sprawdzić liczbę żądań w teście, opakuj `MockClient` licznikiem: funkcja przekazana do `MockClient` może zwiększać zmienną przed wywołaniem handlera.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Modele i JSON we wspólnym pakiecie](02-modele-json.md) · **Następny moduł:** [Dokumentacja API: OpenAPI](04-openapi.md) · [Spis treści](../README.md)
