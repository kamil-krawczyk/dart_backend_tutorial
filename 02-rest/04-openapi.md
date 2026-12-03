---
id: "2.4"
title: "Dokumentacja API: OpenAPI"
difficulty: "intermediate"
section: "02-rest"
prerequisites:
  - "Walidacja i obsługa błędów"
---

# 2.4 Dokumentacja API: OpenAPI

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Walidacja i obsługa błędów](03-walidacja-bledy.md)
- **Cele nauki:**
  1. Rozumieć, do czego służy specyfikacja OpenAPI, skoro klient w Darcie i tak współdzieli modele z serwerem
  2. Opisać API tablicy zadań w OpenAPI 3.1: ścieżki, parametry, treści, odpowiedzi i schematy
  3. Serwować specyfikację z serwera
  4. Pilnować testami, żeby specyfikacja nie rozjechała się z routerem i modelami

---

## 1. Po co, skoro mamy wspólne modele?

Aplikacja Flutter i klient CLI korzystają z `TaskboardApi` i modeli z `taskboard_shared`. Dla nich kontraktem jest **kod**. Specyfikacja OpenAPI przydaje się wszędzie poza tym kręgiem:

- **Klienci w innych językach.** Panel administracyjny w TypeScripcie, skrypt w Pythonie, integracja partnera. Z OpenAPI generują własnych klientów (np. narzędziem `openapi-generator`) i nie muszą zgadywać formatu.
- **Dokumentacja dla ludzi.** Narzędzia takie jak Swagger UI czy Redoc zamieniają specyfikację w przeglądalną stronę z formularzami do wysyłania żądań.
- **Testy kontraktowe i bramy API.** Narzędzia mogą sprawdzać, czy odpowiedzi serwera zgadzają się z opisem, albo odrzucać niepoprawne żądania przed serwerem.
- **Przegląd zmian.** Diff specyfikacji w code review pokazuje zmiany w API bez czytania handlerów.

### Co zbudujemy

1. **Specyfikację** (sekcja 2): plik `openapi.dart` z funkcją `openApiSpec()`, która zwraca opis całego API jako mapę Darta.
2. **Endpoint** (sekcja 2): `GET /api/openapi.json`, który ją serwuje.
3. **Testy zgodności** (sekcja 3): sprawdzenie, że każda operacja z dokumentacji istnieje w routerze, a schematy mają dokładnie te pola, które wysyłają modele.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Specyfikacja jako kod

Specyfikację można pisać ręcznie w YAML-u albo generować z adnotacji w kodzie. W ekosystemie Darta generatory dla shelf są niszowe, więc wybieramy środek: **mapa Darta** z kilkoma funkcjami pomocniczymi, zwracana jako JSON. Daje to trzy zalety: stałe takie jak `maxTaskTitleLength` pochodzą z pakietu wspólnego, więc limit w dokumentacji zawsze równa się limitowi w walidacji. Specyfikacja kompiluje się do binarki razem z serwerem. A przede wszystkim można ją **testować** jak każdy inny kod.

Plik ma 176 linii, ale prawie wszystko to opis endpointów i schematów. Zanim do niego przejdziesz, kilka słów o formacie. Najważniejsze elementy specyfikacji OpenAPI:

| Element | Znaczenie |
|---------|-----------|
| `paths` | ścieżki API; w nawiasach klamrowych parametry ścieżki (`{id}`) |
| `parameters` na poziomie ścieżki | parametry wspólne dla wszystkich metod tej ścieżki |
| `get`, `post`, `patch`, `delete` | operacje: `summary`, `parameters`, `requestBody`, `responses` |
| `responses` | odpowiedzi według statusu, z typem treści i schematem |
| `components.schemas` | schematy wielokrotnego użytku, wskazywane przez `$ref` |
| `"type": ["string", "null"]` | w OpenAPI 3.1 (JSON Schema) tak opisuje się pole, które może być `null` |

Funkcja `openApiSpec()` zwraca mapę o dokładnie takiej budowie. Żeby opis każdej operacji nie zajmował kilkunastu linii, plik ma funkcje pomocnicze: `_op` buduje operację, `_object` schemat obiektu, `_ref` odwołanie do schematu, `_arrayOf` tablicę elementów danego schematu, a `_query` parametr zapytania. Ścieżka z dwiema operacjami wygląda dzięki nim tak:

```dart nocheck
    '$apiPrefix/projects': {
      'get': _op('Lista projektów', ok: _arrayOf('Project')),
      'post': _op(
        'Nowy projekt',
        body: 'NewProject',
        created: 'Project',
        errors: [422],
      ),
    },
```

`_op` zamienia te argumenty na pełny obiekt operacji. Z `ok` robi odpowiedź `200`, z `created` odpowiedź `201`, a gdy nie ma żadnej z nich, przyjmuje `204` bez treści. Każdy status z listy `errors` dostaje odpowiedź z typem `application/problem+json` i schematem `Problem`:

```dart nocheck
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
```

Schematy w `components.schemas` odpowiadają modelom ze wspólnego pakietu. Limity długości pochodzą wprost ze stałych walidacji, a pole, które może być `null`, ma dwa typy:

```dart nocheck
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
```

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/openapi.dart</code> (176 linii)</summary>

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
        errors: [404, 422],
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

Błędy mają typ treści `application/problem+json` i schemat `Problem` z modułu 2.3. Funkcja `_object` domyślnie oznacza wszystkie pola jako wymagane, co zgadza się z modelami odpowiedzi. Dla danych wejściowych `NewTask` i `TaskPatch` listę wymaganych pól podajemy jawnie.

Specyfikację serwuje router API pod `/openapi.json`, czyli `/api/openapi.json` po zamontowaniu. Handler jest jednolinijkowy, więc zapisujemy go od razu w definicji trasy.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/routing.dart';
+import 'openapi.dart';
 import 'routes/project_routes.dart';
@@ buildHandler(...) @@
   final api = Router(notFoundHandler: _apiNotFound)
-    ..methods('/info', {'GET': _info});
+    ..methods('/info', {'GET': _info})
+    ..methods('/openapi.json', {
+      'GET': (Request request) => jsonResponse(openApiSpec()),
+    });
   addProjectRoutes(api, repository);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (65 linii)</summary>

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
import 'openapi.dart';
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
    ..methods('/info', {'GET': _info})
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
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

```bash
curl -s localhost:8080/api/openapi.json | head -c 120
```

```
{"openapi":"3.1.0","info":{"title":"Tablica zadań","version":"1"},"paths":{"/api/projects":{"get":{"summary":"Lista projektów"
```

Do czytania całości przyda się formatowanie, np. `curl -s localhost:8080/api/openapi.json | python3 -m json.tool` albo `jq`, jeśli go masz. Żeby obejrzeć specyfikację w Swagger UI czy Redoc, zapisz ją do pliku i otwórz w jednym z tych narzędzi (np. przez rozszerzenie OpenAPI do VS Code). Wymagają one jednak instalacji lub dostępu do sieci, więc nie są częścią ćwiczeń.

## 3. Testy zgodności

Dokumentacja, której nic nie pilnuje, rozjeżdża się z kodem po kilku tygodniach. Dwa testy łapią najczęstsze rozjazdy, a trzeci sprawdza, że specyfikacja jest dostępna przez HTTP. Testy czytają specyfikację wprost z `openApiSpec()`, a funkcja pomocnicza `propertiesOf` wyciąga z niej nazwy pól schematu. Szczegóły obu głównych testów są opisane pod kodem:

```dart nocheck
// Plik: packages/taskboard_server/test/openapi_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/openapi.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  final spec = openApiSpec();
  final paths = spec['paths'] as Map<String, Object?>;
  final schemas =
      (spec['components'] as Map)['schemas'] as Map<String, Object?>;

  Set<String> propertiesOf(String schema) =>
      ((schemas[schema] as Map)['properties'] as Map).keys.toSet().cast();

  group('każda operacja ze specyfikacji istnieje w routerze', () {
    final handler = buildHandler(repository: InMemoryRepository());
    for (final MapEntry(key: path, value: item) in paths.entries) {
      for (final method in (item as Map).keys.where((k) => k != 'parameters')) {
        test('${method.toUpperCase()} $path', () async {
          final response = await handler(
            Request(
              method.toUpperCase(),
              Uri.parse('http://localhost${path.replaceAll('{id}', '1')}'),
            ),
          );
          final body = await response.readAsString();
          // Trasa istnieje, jeśli nie dostaliśmy 405 ani 404 „nie ma
          // takiego zasobu API” (404 „nie ma projektu 1” jest w porządku).
          expect(response.statusCode, isNot(405));
          expect(body, isNot(contains('Nie ma takiego zasobu API')));
        });
      }
    }
  });

  test('schematy mają dokładnie pola z toJson()', () {
    final task = Task(
      id: 1,
      projectId: 1,
      title: 't',
      done: false,
      due: DateTime.utc(2026),
      version: 1,
      updatedAt: DateTime.utc(2026),
    );
    final project = Project(id: 1, name: 'p', createdAt: DateTime.utc(2026));
    const problem = Problem(
      title: 't',
      status: 422,
      detail: 'd',
      errors: [FieldError('f', 'm')],
      requestId: 'r',
    );
    expect(propertiesOf('Task'), task.toJson().keys.toSet());
    expect(propertiesOf('Project'), project.toJson().keys.toSet());
    expect(propertiesOf('Problem'), problem.toJson().keys.toSet());
    expect(
      propertiesOf('NewTask'),
      NewTask(title: 't', due: DateTime.utc(2026)).toJson().keys.toSet(),
    );
    expect(
      propertiesOf('TaskPatch'),
      const TaskPatch(
        title: 't',
        done: true,
        due: (value: null),
      ).toJson().keys.toSet(),
    );
  });

  test('specyfikacja jest dostępna pod /api/openapi.json', () async {
    final handler = buildHandler(repository: InMemoryRepository());
    final response = await handler(
      Request('GET', Uri.parse('http://localhost/api/openapi.json')),
    );
    expect(response.statusCode, 200);
    final json = jsonDecode(await response.readAsString()) as Map;
    expect(json['openapi'], '3.1.0');
  });
}
```

1. **Każda operacja ze specyfikacji istnieje w routerze.** Test wysyła żądanie dla każdej pary metoda + ścieżka (z `{id}` zamienionym na `1`) i sprawdza, że nie dostał `405` ani „nie ma takiego zasobu API”. `404` „nie ma projektu 1” jest w porządku: trasa istnieje, tylko brak danych. Grupa testów generuje się w pętli z samej specyfikacji, więc nowa ścieżka w dokumentacji automatycznie dostaje swój test.
2. **Pola schematów to dokładnie klucze z `toJson()`.** Nowe pole w `Task` bez aktualizacji specyfikacji (albo odwrotnie) wywróci test.

Sprawdziłem, że testy naprawdę działają: po zmianie w specyfikacji `/api/tasks/{id}` na `/api/task/{id}` i usunięciu `version` ze schematu `Task` wywróciły się cztery testy:

```
00:00 +6 -1: każda operacja ze specyfikacji istnieje w routerze GET /api/task/{id} [E]
  Expected: not contains 'Nie ma takiego zasobu API'
...
00:00 +6 -4: schematy mają dokładnie pola z toJson() [E]
  Expected: Set:['id', 'projectId', 'title', 'done', 'due', 'version', 'updatedAt']
    Actual: Set:['id', 'projectId', 'title', 'done', 'due', 'updatedAt']
```

Test w drugą stronę, czyli „każda trasa routera jest w specyfikacji”, wymagałby listy tras, a `shelf_router` jej nie udostępnia. Można ją zbierać w rozszerzeniu `methods` z modułu 1.3. To ćwiczenie 3.

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:00 +62: All tests passed!
```

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Po co OpenAPI? | kontrakt czytelny dla ludzi i narzędzi spoza Darta | Dokumentacja pisana osobno od kodu **zawsze** się rozjeżdża, jeśli nic tego nie pilnuje. |
| Format | OpenAPI 3.1 (JSON Schema 2020-12) | Pole, które może być `null`, opisuje się jako `"type": ["string", "null"]`. |
| Gdzie trzymać | w kodzie serwera, jako mapa Darta | Kompiluje się do binarki: nie ma problemu ze ścieżką do pliku (moduł 1.3). |
| Serwowanie | `GET /api/openapi.json` | Specyfikacja ujawnia całe API, więc nie umieszczaj w niej niczego, czego nie pokazałbyś klientom. |
| Zgodność ze ścieżkami | test: każda operacja ze specyfikacji trafia do istniejącej trasy | |
| Zgodność ze schematami | test: pola schematu = klucze `toJson()` | |

---

## Podsumowanie

- OpenAPI jest kontraktem dla wszystkiego, co nie korzysta z pakietu wspólnego: klientów w innych językach, dokumentacji, narzędzi.
- Specyfikacja w kodzie Darta korzysta ze stałych z pakietu wspólnego i kompiluje się razem z serwerem.
- OpenAPI 3.1 opisuje pola dopuszczające `null` jako `"type": ["typ", "null"]`, a błędy jako `application/problem+json`.
- Testy zgodności (trasy i pola schematów) sprawiają, że dokumentacja nie może się po cichu rozjechać z kodem.

---

## Ćwiczenia

### Ćwiczenie 1: Który test się wywróci? (Przewidź wynik)

Dla każdej zmiany powiedz, czy testy z sekcji 3 ją wyłapią:

1. W `Task.toJson` ktoś zmienia klucz `due` na `dueDate`, a w specyfikacji nie.
2. Ktoś dodaje endpoint `POST /api/tasks/{id}/comments`, ale nie dopisuje go do specyfikacji.
3. W specyfikacji `TaskPage.nextCursor` ma typ `string`, bez `null`.
4. Ktoś zmienia w specyfikacji status odpowiedzi `POST /api/projects` z `201` na `200`.

<details><summary>Odpowiedź</summary>

1. **Tak**: zbiór pól schematu `Task` przestaje zgadzać się z kluczami `toJson()`.
2. **Nie**: testy sprawdzają specyfikację względem routera, a nie odwrotnie. Brak trasy w dokumentacji przejdzie niezauważony. Ćwiczenie 3 zamyka tę lukę.
3. **Nie**: testy porównują nazwy pól, a nie typy. Klient wygenerowany z takiej specyfikacji (np. w TypeScripcie) uzna `nextCursor` za zawsze obecny napis i wywróci się na ostatniej stronie. Pełna walidacja typów wymagałaby walidatora JSON Schema, którego nie dodajemy.
4. **Nie**: testy nie wysyłają poprawnych danych, więc nie sprawdzają kodów sukcesu. Takie rzeczy wyłapuje dopiero test kontraktowy, który wykonuje prawdziwe scenariusze i porównuje odpowiedzi ze specyfikacją.

Wniosek: proste testy łapią rozjazdy najczęstsze i najtańsze w wykryciu, ale nie zastąpią przeglądu zmian w specyfikacji.

</details>

### Ćwiczenie 2: Niewinne `null` (Znajdź błąd)

Fragment specyfikacji:

```json
"Task": {
  "type": "object",
  "properties": {
    "due": {"type": "string", "format": "date-time"}
  },
  "required": ["due"]
}
```

Zespół aplikacji webowej wygenerował z niej klienta w TypeScripcie. Działa, dopóki pierwszy użytkownik nie usunie terminu zadania. Co się dzieje?

<details><summary>Odpowiedź</summary>

Schemat mówi, że `due` jest **zawsze** napisem z datą, a serwer zwraca `"due": null` dla zadań bez terminu. Wygenerowany klient (zależnie od generatora) albo odrzuci odpowiedź jako niezgodną ze schematem, albo przepuści `null` do kodu, który wywoła na nim metodę daty i się wywróci. Poprawnie: `{"type": ["string", "null"], "format": "date-time"}`, jak w specyfikacji tablicy zadań. Pole może zostać w `required`: klucz `due` jest zawsze obecny, tylko jego wartość bywa `null`. To ta sama różnica co w module 2.2, tylko w JSON Schema.

</details>

### Ćwiczenie 3: Trasy, których nie ma w dokumentacji (Zadanie)

Rozszerz `MethodRouting.methods` tak, żeby zapisywało każdą zarejestrowaną parę metoda + trasa (np. w globalnym `Set<String>` dostępnym w testach), i napisz test, który sprawdza, że każda trasa API jest w specyfikacji. Uwzględnij różnice w zapisie parametrów: `<id|[0-9]{1,18}>` w routerze, `{id}` w OpenAPI.

<details><summary>Rozwiązanie</summary>

```dart nocheck
// w routing.dart
final registeredRoutes = <String>{};

extension MethodRouting on Router {
  void methods(String route, Map<String, Function> handlers) {
    handlers.forEach((method, handler) {
      add(method, route, handler);
      registeredRoutes.add('$method $route');
    });
    ...
  }
}
```

```dart nocheck
// w openapi_test.dart
test('każda trasa routera jest w specyfikacji', () {
  buildHandler(repository: InMemoryRepository()); // rejestruje trasy
  final documented = {
    for (final MapEntry(key: path, value: item) in paths.entries)
      for (final method in (item as Map).keys.where((k) => k != 'parameters'))
        '${method.toUpperCase()} ${path.replaceFirst(apiPrefix, '')}',
  };
  for (final route in registeredRoutes) {
    final normalized = route.replaceAllMapped(
      RegExp(r'<(\w+)\|[^>]*>'),
      (match) => '{${match[1]}}',
    );
    expect(documented, contains(normalized));
  }
});
```

`replaceAllMapped` jest tu konieczne: w przeciwieństwie do wielu innych języków `replaceAll` w Darcie nie rozumie odwołań `$1` w napisie zastępującym i wstawiłby je dosłownie. Trasy w routerze API są zapisane bez prefiksu `/api` (router jest zamontowany), więc test usuwa prefiks ze ścieżek specyfikacji. Test od razu wskaże `GET /openapi.json` i `GET /info`, których specyfikacja nie opisuje. Trzeba je dopisać albo jawnie wykluczyć. Globalny zbiór to uproszczenie: w testach równoległych, budujących wiele routerów, lepiej zwracać listę tras z `buildHandler`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Walidacja i obsługa błędów](03-walidacja-bledy.md) · **Następny moduł:** [Pliki i zewnętrzne API](05-pliki-zewnetrzne-api.md) · [Spis treści](../README.md)
