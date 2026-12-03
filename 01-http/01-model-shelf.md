---
id: "1.1"
title: "Model shelf: Handler, Request, Response"
difficulty: "beginner"
section: "01-http"
prerequisites:
  - "Monorepo i wspólny kod"
  - "Strumienie (Stream) i async* (samouczek Darta, 8.2)"
---

# 1.1 Model shelf: Handler, Request, Response

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Monorepo i wspólny kod](../00-start/03-monorepo-i-wspolny-kod.md), z pierwszego samouczka: [Strumienie (Stream) i async*](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/02-streams.md)
- **Cele nauki:**
  1. Rozumieć, że handler w shelf to zwykła funkcja, i wywoływać ją bezpośrednio, bez sieci
  2. Odczytywać z `Request` metodę, ścieżkę, parametry zapytania, nagłówki i treść, unikając pułapek z `url` i jednokrotnym odczytem treści
  3. Tworzyć odpowiedzi z właściwym statusem, nagłówkami i treścią (tekst, bajty, strumień)
  4. Wiedzieć, jak shelf dobiera `content-type` i dlaczego trzeba go ustawiać jawnie
  5. Wiedzieć, co dzieje się z wyjątkiem rzuconym w handlerze

Szkielet z modułu 0.3 ma jeden endpoint i działa, ale większość jego kodu wzięliśmy z szablonu „na wiarę”. Zanim dojdą kolejne endpointy, warto dokładnie poznać trzy elementy, na których opiera się każdy serwer w shelf: handler, żądanie (`Request`) i odpowiedź (`Response`). Większość błędów w pierwszych serwerach to nie błędy logiki, tylko nieporozumienia na tym poziomie: ścieżka porównana z ukośnikiem na początku, treść żądania przeczytana dwa razy, odpowiedź bez `content-type`, która w przeglądarce zamienia się w pobieranie pliku.

Ten moduł przechodzi po tych elementach na krótkich przykładach, które uruchamiasz bez sieci, a na końcu wykorzystuje zdobytą wiedzę w tablicy zadań.

---

## 1. Handler to funkcja

Cały model shelf opiera się na jednej definicji typu:

```dart nocheck
typedef Handler = FutureOr<Response> Function(Request request);
```

Handler dostaje żądanie i zwraca odpowiedź, od razu albo jako `Future`. Nie ma tu kontrolera, klasy bazowej ani rejestracji. Każda funkcja o tej sygnaturze jest handlerem, a `shelf_io.serve` tylko łączy ją z gniazdem sieciowym. Skoro to zwykła funkcja, można ją wywołać bezpośrednio:

```dart
import 'package:shelf/shelf.dart';

Response powitanie(Request request) => Response.ok('Witaj\n');

Future<Response> pozniej(Request request) async {
  await Future<void>.delayed(const Duration(milliseconds: 10));
  return Response.ok('Witaj później\n');
}

Future<void> main() async {
  final handlers = <Handler>[powitanie, pozniej];
  for (final handler in handlers) {
    final request = Request('GET', Uri.parse('http://localhost/'));
    final response = await handler(request);
    print('${response.statusCode} ${await response.readAsString()}'.trim());
  }
}
// Oczekiwane wyjście:
// 200 Witaj
// 200 Witaj później
```

Obie funkcje pasują do typu `Handler`, choć jedna jest synchroniczna, a druga asynchroniczna. To zasługa `FutureOr<Response>`, czyli „`Response` albo `Future<Response>`”. `await` działa na obu.

Ten przykład pokazuje też najważniejszą technikę samouczka: **handler testuje się bez sieci**. Tworzysz `Request`, wywołujesz funkcję, sprawdzasz `Response`. Bez portów, bez procesów, w milisekundach. Wszystkie przykłady w tym module działają w ten sposób i uruchamiasz je w projekcie `proba` przez `dart run bin/przyklad.dart`.

**Pułapka:** konstruktor `Request` wymaga **pełnego** adresu z hostem. `Request('GET', Uri.parse('/'))` kończy się błędem `Invalid argument (requestedUri): must be an absolute URL.`.

### Co zbudujemy

Sekcje 1–4 to przegląd modelu shelf na przykładach w projekcie `proba`. Do tablicy zadań trafia z tego jedna, ale ważna rzecz (sekcja 5):

1. Funkcja pomocnicza `jsonResponse`, która **zawsze** ustawia `content-type` z kodowaniem, w nowym pliku `lib/src/http/json.dart`.
2. Endpoint `/health` przepisany na tę funkcję.
3. Test, który sprawdza ją na tekście z polskimi znakami.

---

## 2. Anatomia żądania

```dart
import 'package:shelf/shelf.dart';

Future<void> main() async {
  final request = Request(
    'POST',
    Uri.parse('http://localhost:8080/api/tasks/7?sort=title&tag=a&tag=b'),
    headers: {
      'Content-Type': 'application/json; charset=utf-8',
      'X-Tags': ['pilne', 'dom'],
    },
    body: '{"title":"Kup mleko"}',
  );

  print('method:       ${request.method}');
  print('requestedUri: ${request.requestedUri}');
  print('url:          ${request.url}');
  print('url.path:     ${request.url.path}');
  print('segmenty:     ${request.url.pathSegments}');
  print('handlerPath:  ${request.handlerPath}');
  print('query:        ${request.url.queryParameters}');
  print('queryAll:     ${request.url.queryParametersAll}');
  print('content-type: ${request.headers['CONTENT-TYPE']}');
  print('x-tags:       ${request.headers['x-tags']}');
  print('x-tags (all): ${request.headersAll['x-tags']}');
  print('mimeType:     ${request.mimeType}');
  print('encoding:     ${request.encoding?.name}');
  print('length:       ${request.contentLength}');
  print('body:         ${await request.readAsString()}');
}
// Oczekiwane wyjście:
// method:       POST
// requestedUri: http://localhost:8080/api/tasks/7?sort=title&tag=a&tag=b
// url:          api/tasks/7?sort=title&tag=a&tag=b
// url.path:     api/tasks/7
// segmenty:     [api, tasks, 7]
// handlerPath:  /
// query:        {sort: title, tag: b}
// queryAll:     {sort: [title], tag: [a, b]}
// content-type: application/json; charset=utf-8
// x-tags:       pilne,dom
// x-tags (all): [pilne, dom]
// mimeType:     application/json
// encoding:     utf-8
// length:       21
// body:         {"title":"Kup mleko"}
```

Najważniejsze pola i ich pułapki:

- **`requestedUri`** to pełny adres, o który prosił klient. **`url`** to adres **względem handlera**, bez początkowego `/`. Gdy handler jest zamontowany pod prefiksem (np. pod `/api/`, moduł 1.3), `handlerPath` wynosi `/api/`, a `url` zaczyna się od tego, co jest *po* prefiksie. Dzięki temu ten sam handler działa niezależnie od tego, gdzie go zamontujesz. Do routingu używaj `url`, do budowania linków bezwzględnych `requestedUri`.
- **`url.path`** nie zaczyna się od `/`: porównanie `request.url.path == '/health'` nigdy nie będzie prawdziwe. Poprawnie: `request.url.path == 'health'`, a jeszcze lepiej router (moduł 1.3).
- **`queryParameters`** przy powtórzonym kluczu (`?tag=a&tag=b`) zwraca tylko **ostatnią** wartość. Jeśli parametr może się powtarzać, użyj `queryParametersAll`.
- **`headers`** to mapa, w której wielkość liter kluczy nie ma znaczenia (`CONTENT-TYPE` i `content-type` dają to samo). Nagłówek występujący kilka razy jest sklejany przecinkiem. Pojedyncze wartości odczytasz z `headersAll`.
- **`mimeType`** i **`encoding`** shelf wyciąga z nagłówka `content-type`. `encoding` decyduje, jak `readAsString` zamieni bajty na tekst. Bez parametru `charset` shelf przyjmuje UTF-8.
- **`contentLength`** pochodzi z nagłówka `content-length` i może być `null`, np. gdy klient wysyła dane we fragmentach (`transfer-encoding: chunked`). Nie polegaj na nim przy limitach rozmiaru (moduł 2.5).

### Treść żądania można przeczytać tylko raz

Treść żądania to strumień bajtów płynący z gniazda sieciowego. Shelf nie trzyma jej w pamięci, więc po przeczytaniu strumień jest wyczerpany. Druga próba kończy się wyjątkiem:

```dart
import 'package:shelf/shelf.dart';

Future<void> main() async {
  final request = Request(
    'POST',
    Uri.parse('http://localhost/notatki'),
    body: 'treść notatki',
  );

  final tekst = await request.readAsString();
  print(tekst);
  try {
    await request.readAsString();
  } on StateError catch (e) {
    print(e.message);
  }

  // Gdy treść jest potrzebna dalej: kopia żądania z treścią z pamięci.
  final kopia = request.change(body: tekst);
  print(await kopia.readAsString());
}
// Oczekiwane wyjście:
// treść notatki
// The 'read' method can only be called once on a shelf.Request/shelf.Response object.
// treść notatki
```

W samym handlerze rozwiązanie jest proste: czytaj treść **raz**, do zmiennej, i przekazuj zmienną dalej. Problem robi się realny w middleware (moduł 1.2), np. przy logowaniu treści żądań. Middleware, który przeczyta treść „tylko żeby ją zalogować”, zostawi handlerowi pusty strumień. Musi wtedy przekazać dalej `request.change(body: tekst)`, czyli żądanie z treścią odtworzoną z pamięci.

Duże dane (pliki, eksporty) czyta się strumieniowo przez `request.read()`, który zwraca `Stream<List<int>>`. Tę samą zasadę jednokrotnego odczytu ma też `Response`.

### Niezmienność i `change`

`Request` i `Response` są niezmienne. Nie da się dopisać nagłówka do istniejącego żądania. `change` tworzy **nowy** obiekt z podmienionymi elementami, a pozostałe przepisuje. To fundament middleware: każda warstwa dostaje żądanie, może przekazać dalej jego zmienioną kopię i zrobić to samo z odpowiedzią.

| Wywołanie | Co zmienia |
|-----------|------------|
| `request.change(headers: {...})` | dodaje lub nadpisuje nagłówki |
| `request.change(context: {...})` | dodaje wpisy do `context` (poniżej) |
| `request.change(path: 'api/')` | przesuwa prefiks z `url` do `handlerPath` (tego używa `mount`) |
| `request.change(body: ...)` | podmienia treść |
| `response.change(headers: {...})` | dodaje lub nadpisuje nagłówki odpowiedzi |

**`context`** to niezmienna mapa `String → Object?` na dane przekazywane między warstwami w obrębie jednego żądania. Typowe zastosowanie: middleware uwierzytelniający ustala, kim jest użytkownik, i dokłada go do kontekstu, a handler go odczytuje (moduł 4.3). Klucze zwyczajowo poprzedza się nazwą pakietu, np. `taskboard.user`, żeby nie kolidowały z kluczami z innych bibliotek.

---

## 3. Odpowiedź

Najczęstsze konstruktory:

| Konstruktor | Status | Uwagi |
|-------------|--------|-------|
| `Response.ok(body)` | 200 | |
| `Response(201, body: ...)` | dowolny | ogólny konstruktor, np. `201 Created` |
| `Response(204)` | 204 | odpowiedź bez treści |
| `Response.badRequest(body: ...)` | 400 | treść jako argument **nazwany** |
| `Response.unauthorized(body)` | 401 | |
| `Response.forbidden(body)` | 403 | |
| `Response.notFound(body)` | 404 | |
| `Response.internalServerError()` | 500 | domyślna treść: `Internal Server Error` |
| `Response.found('/x')`, `seeOther`, `movedPermanently` | 302, 303, 301 | ustawiają nagłówek `location` |
| `Response.notModified()` | 304 | moduł 2.1 (`ETag`) |

Każdy przyjmuje też `headers:`. Ich znaczenie i dobór omawia moduł 2.1.

Treść odpowiedzi może mieć trzy postaci:

| Typ treści | `content-length` | Kiedy |
|------------|------------------|-------|
| `String` | liczony automatycznie, w bajtach UTF-8 | tekst, JSON |
| `List<int>` | liczony automatycznie | dane binarne, gotowe bajty |
| `Stream<List<int>>` | nieznany: odpowiedź idzie jako `transfer-encoding: chunked` | duże pliki, eksporty, generowanie na bieżąco |

Strumień pozwala wysłać odpowiedź większą niż dostępna pamięć: dane płyną do klienta w miarę powstawania. Ze strumienia odpowiedzi skorzystamy przy pobieraniu plików (moduł 2.5) i przy Server-Sent Events (moduł 5.5).

### Pułapka: `content-type` dobierany po cichu

Nagłówek `content-type` mówi klientowi, jak interpretować treść. Gdy go nie ustawisz, wynik zależy od **treści**. Ta sama linijka kodu daje różne nagłówki dla różnych napisów:

```dart
import 'package:shelf/shelf.dart';

void main() {
  for (final tekst in ['Gotowe', 'Gotowe ✓', 'Zażółć']) {
    final response = Response.ok(tekst);
    print('$tekst -> ${response.headers['content-type']}');
  }
}
// Oczekiwane wyjście:
// Gotowe -> null
// Gotowe ✓ -> application/octet-stream; charset=utf-8
// Zażółć -> application/octet-stream; charset=utf-8
```

Co się dzieje: gdy tekst zawiera wyłącznie znaki ASCII, shelf nie dotyka nagłówków, a `HttpServer` z `dart:io` dokłada swój domyślny `text/plain; charset=utf-8` (stąd `text/plain` w module 0.2). Gdy tekst zawiera inne znaki, shelf koduje go w UTF-8 i musi gdzieś zapisać `charset=utf-8`. Nie zna jednak typu treści, więc wpisuje `application/octet-stream`, czyli „nieokreślone dane binarne”. Przez sieć wygląda to tak:

```bash
curl -i localhost:8080/tekst    # handler: Response.ok('Zażółć')
```

```
HTTP/1.1 200 OK
content-length: 10
content-type: application/octet-stream; charset=utf-8
...

Zażółć
```

`curl` wypisze tekst poprawnie, ale przeglądarka zaproponuje **pobranie pliku**, a klient, który sprawdza typ treści, odrzuci odpowiedź. Błąd ujawnia się dopiero przy pierwszym polskim znaku, więc łatwo go przeoczyć w testach na danych typu „test123”.

Zasada: **zawsze ustawiaj `content-type` jawnie.** Najwygodniej przez funkcję pomocniczą, którą za chwilę dodamy do tablicy zadań. Z jawnym nagłówkiem shelf tylko dopisuje kodowanie, gdy jest potrzebne:

| Wywołanie | `content-type` w odpowiedzi |
|-----------|-----------------------------|
| `Response.ok('x', headers: {'content-type': 'text/plain'})` | `text/plain` |
| `Response.ok('ż', headers: {'content-type': 'text/plain'})` | `text/plain; charset=utf-8` |

---

## 4. Wyjątek w handlerze

Co się stanie, gdy handler rzuci wyjątek?

```dart nocheck
Future<Response> handler(Request request) async {
  ...
  throw StateError('coś poszło nie tak');
}
```

`shelf_io` łapie każdy wyjątek z handlera i odsyła klientowi neutralną odpowiedź:

```bash
curl -i localhost:8080/wyjatek
```

```
HTTP/1.1 500 Internal Server Error
content-length: 21
content-type: text/plain
...

Internal Server Error
```

a w terminalu serwera zapisuje szczegóły:

```
ERROR - 2026-12-03 17:15:59.521656
GET /wyjatek
Error thrown by handler.
Bad state: coś poszło nie tak
bin/wire.dart 13:21  handler
```

Serwer działa dalej i obsługuje kolejne żądania. Klient nie dostaje treści wyjątku ani stosu wywołań i tak ma być, bo komunikaty wyjątków potrafią zdradzić strukturę bazy, ścieżki plików czy fragmenty danych. Klient nie dostaje jednak też żadnej informacji, co zrobił źle. Rozróżnienie „błąd klienta, który trzeba mu wyjaśnić” (400, 404, 409) od „błędu serwera, który trzeba tylko zalogować” (500) to temat modułu 2.3.

---

## 5. Tablica zadań: odpowiedzi JSON

Endpoint `/health` z modułu 0.3 ustawia `content-type` ręcznie. Kolejne endpointy też będą zwracać JSON, więc wydzielamy funkcję pomocniczą, która **zawsze** ustawia nagłówek z kodowaniem.

Trafia do nowego katalogu `lib/src/http/`, w którym będą odtąd lądować elementy warstwy HTTP serwera (middleware, routing, obsługa błędów). Plik zawiera dwie rzeczy: stałą `jsonContentType`, której użyją też testy, i funkcję `jsonResponse`, która koduje dowolną wartość do JSON-a i składa z niej `Response` z podanym statusem i nagłówkami:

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

`content-type` jest wpisany **po** rozwinięciu `...headers`, więc wywołujący nie nadpisze go przypadkiem. Handler `/health` się upraszcza: zamiast ręcznego `jsonEncode` i nagłówka wywołuje `jsonResponse`. Import `dart:convert` przestaje być potrzebny, dochodzi import nowego pliku.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
-import 'dart:convert';
-
 import 'package:shelf/shelf.dart';
 import 'package:shelf_router/shelf_router.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
 
+import 'http/json.dart';
+
@@ _health(...) @@
 Response _health(Request request) {
-  return Response.ok(
-    jsonEncode({'status': 'ok', 'apiVersion': apiVersion}),
-    headers: {'content-type': 'application/json'},
-  );
+  return jsonResponse({'status': 'ok', 'apiVersion': apiVersion});
 }
```

Import względny `'http/json.dart'` działa, bo `app.dart` leży w `lib/src/`, obok katalogu `http/`. Plik nie jest eksportowany z `taskboard_server.dart`: to szczegół implementacji serwera, nie część jego publicznego API.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (16 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'http/json.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
Handler buildHandler() {
  final router = Router()..get(healthPath, _health);
  return const Pipeline().addMiddleware(logRequests()).addHandler(router.call);
}

Response _health(Request request) {
  return jsonResponse({'status': 'ok', 'apiVersion': apiVersion});
}
```

</details>

I test, który sprawdza funkcję pomocniczą na danych, które wcześniej dałyby `application/octet-stream`. Drugi przypadek sprawdza też, że podany przez wywołującego `content-type: text/html` zostaje nadpisany:

```dart nocheck
// Plik: packages/taskboard_server/test/json_test.dart
import 'dart:convert';

import 'package:taskboard_server/src/http/json.dart';
import 'package:test/test.dart';

void main() {
  test('jsonResponse zawsze ustawia content-type z kodowaniem', () async {
    final response = jsonResponse({'title': 'Zażółć gęślą jaźń'});

    expect(response.statusCode, 200);
    expect(response.headers['content-type'], jsonContentType);
    expect(jsonDecode(await response.readAsString()), {
      'title': 'Zażółć gęślą jaźń',
    });
  });

  test('status i dodatkowe nagłówki', () {
    final response = jsonResponse(
      {'id': 1},
      statusCode: 201,
      headers: {'location': '/api/tasks/1', 'content-type': 'text/html'},
    );

    expect(response.statusCode, 201);
    expect(response.headers['location'], '/api/tasks/1');
    expect(response.headers['content-type'], jsonContentType);
  });
}
```

Test importuje `package:taskboard_server/src/...` bezpośrednio. Wewnątrz własnego pakietu (w jego katalogu `test/`) to w porządku. Zakaz importowania `src/` dotyczy innych pakietów.

```bash
dart test packages/taskboard_server
```

```
00:00 +5: All tests passed!
```

**Jeśli zrobiłeś ćwiczenie 3 z modułu 0.3:** twój `health_test.dart` sprawdza `content-type` równy `application/json`. Po tej zmianie odpowiedź ma `application/json; charset=utf-8`, więc zamień oczekiwaną wartość na `jsonContentType` (z importem `package:taskboard_server/src/http/json.dart`). Test przy zmianie zachowania zrobił dokładnie to, co powinien: wskazał każde miejsce, które od niej zależy.

Po restarcie serwera:

```bash
curl -i localhost:8080/health
```

```
HTTP/1.1 200 OK
x-powered-by: Dart with package:shelf
date: Thu, 03 Dec 2026 16:18:36 GMT
content-length: 30
x-frame-options: SAMEORIGIN
content-type: application/json; charset=utf-8
x-xss-protection: 1; mode=block
x-content-type-options: nosniff

{"status":"ok","apiVersion":1}
```

---

## Ściągawka

| Element | W shelf | Na co uważać |
|---------|---------|--------------|
| Handler | `typedef Handler = FutureOr<Response> Function(Request)` | Zwykła funkcja: w testach wywołujesz ją bezpośrednio. |
| Metoda i adres | `request.method`, `request.url`, `request.requestedUri` | `url` jest **względny** i **bez** początkowego `/`. |
| Parametry zapytania | `url.queryParameters`, `url.queryParametersAll` | `queryParameters` przy powtórzonym kluczu daje **ostatnią** wartość. |
| Nagłówki | `request.headers['content-type']` | Wielkość liter nie ma znaczenia; wartości powtórzone są sklejane przecinkiem. |
| Treść żądania | `await request.readAsString()` albo `request.read()` | Można ją przeczytać **tylko raz**. |
| Zmiana żądania | `request.change(headers:, context:, path:, body:)` | `Request` i `Response` są niezmienne: `change` tworzy nowy obiekt. |
| Odpowiedź | `Response.ok(...)`, `Response.notFound(...)`, `Response(201, ...)` | Treść: `String`, `List<int>` albo `Stream<List<int>>`. |
| `content-type` | ustawiany jawnie w `headers:` | Tekst z polskimi znakami bez `content-type` idzie jako `application/octet-stream`. |
| Wyjątek w handlerze | `shelf_io` zwraca `500 Internal Server Error` i loguje stos | Klient nie widzi treści wyjątku i dobrze. |

---

## Podsumowanie

- Handler to funkcja `Request → FutureOr<Response>`. W testach i przykładach wywołujesz ją bezpośrednio, bez sieci.
- `request.url` jest względny (bez `/` na początku) i liczony od `handlerPath`. Pełny adres to `requestedUri`.
- `queryParameters` daje ostatnią wartość powtórzonego klucza, wszystkie daje `queryParametersAll`. Nagłówki nie rozróżniają wielkości liter.
- Treść żądania i odpowiedzi czyta się **raz**. Gdy jest potrzebna dalej, przekazuje się `change(body: tekst)`.
- `Request` i `Response` są niezmienne: `change` tworzy kopię. `context` przenosi dane między warstwami w obrębie jednego żądania.
- Treść odpowiedzi to `String`, bajty albo strumień. Strumień idzie jako `chunked`, bez `content-length`.
- `content-type` ustawiaj jawnie. Tekst z polskimi znakami bez tego nagłówka trafia do klienta jako `application/octet-stream`.
- Wyjątek w handlerze to `500` z neutralną treścią i stos wywołań w logu serwera.

---

## Ćwiczenia

### Ćwiczenie 1: Co widzi handler? (Przewidź wynik)

```dart
import 'package:shelf/shelf.dart';

void main() {
  final request = Request(
    'GET',
    Uri.parse('http://localhost/api/tasks?tag=dom&tag=pilne&limit=10'),
    headers: {'Accept': 'application/json'},
  );
  final mounted = request.change(path: 'api/');

  print(request.url.path == '/api/tasks');
  print(mounted.handlerPath);
  print(mounted.url.path);
  print(mounted.requestedUri.path);
  print(mounted.url.queryParameters['tag']);
  print(mounted.url.queryParametersAll['tag']);
  print(mounted.headers['accept']);
}
```

<details><summary>Odpowiedź</summary>

```
false
/api/
tasks
/api/tasks
pilne
[dom, pilne]
application/json
```

1. `false`: `url.path` nie zaczyna się od `/` (to `api/tasks`).
2. `change(path: 'api/')` przesuwa prefiks do `handlerPath`, który zawsze zaczyna się i kończy znakiem `/`.
3. W zmienionym żądaniu `url` jest liczony od nowego `handlerPath`, więc zostaje `tasks`.
4. `requestedUri` się nie zmienia: to zawsze pełny adres z żądania klienta.
5. `queryParameters` dla powtórzonego `tag` zwraca ostatnią wartość.
6. `queryParametersAll` zwraca wszystkie, w kolejności z adresu.
7. Nagłówki nie rozróżniają wielkości liter: `Accept` jest dostępny jako `accept`.

</details>

### Ćwiczenie 2: Logowanie, które psuje API (Znajdź błąd)

Handler zapisuje notatkę, a dla diagnostyki loguje treść każdego żądania:

```dart nocheck
Future<Response> zapiszNotatke(Request request) async {
  print('Żądanie: ${await request.readAsString()}');
  final tresc = await request.readAsString();
  if (tresc.trim().isEmpty) {
    return Response.badRequest(body: 'Pusta notatka');
  }
  notatki.add(tresc);
  return Response(201, body: 'Zapisano');
}
```

Klient wysyła `curl -i --data 'Kup mleko' localhost:8080/notatki` i dostaje `500 Internal Server Error`. Co się dzieje i jak to naprawić? Jaki drugi problem ma ten handler?

<details><summary>Odpowiedź</summary>

Pierwsze `readAsString()` wyczerpuje strumień treści, więc drugie rzuca `StateError: The 'read' method can only be called once...`. Wyjątek wychodzi z handlera i `shelf_io` odpowiada `500`. Poprawka: czytać raz, do zmiennej.

```dart nocheck
Future<Response> zapiszNotatke(Request request) async {
  final tresc = await request.readAsString();
  print('Żądanie: $tresc');
  if (tresc.trim().isEmpty) {
    return Response.badRequest(
      body: 'Pusta notatka',
      headers: {'content-type': 'text/plain; charset=utf-8'},
    );
  }
  notatki.add(tresc);
  return Response(
    201,
    body: 'Zapisano',
    headers: {'content-type': 'text/plain; charset=utf-8'},
  );
}
```

Drugi problem: odpowiedzi nie mają jawnego `content-type`. `'Pusta notatka'` i `'Zapisano'` są czystym ASCII, więc dziś przypadkiem dostaną `text/plain`. Wystarczy jednak, że ktoś zmieni komunikat na `'Zapisano ✓'` albo `'Pusta treść'`, i odpowiedź zmieni typ na `application/octet-stream`.

Trzeci, subtelniejszy problem: logowanie pełnej treści żądań. Gdy przez ten handler zaczną płynąć hasła czy tokeny, trafią do logów. Moduł 8.1 wraca do tego, co wolno logować.

</details>

### Ćwiczenie 3: Odwracanie tekstu (Zadanie)

Napisz handler `odwroc` dla projektu `proba`:

1. Akceptuje tylko żądania z `content-type` typu `text/plain` (dowolny `charset`). Dla innego typu zwraca `415 Unsupported Media Type` z komunikatem `Oczekiwano text/plain`.
2. Zwraca tekst z treści żądania odwrócony znak po znaku, z `content-type: text/plain; charset=utf-8`.
3. Poprawnie obsługuje polskie znaki i emoji.

Sprawdź go bez sieci, wywołując bezpośrednio dla `Kajak ż 👍` w `text/plain`, dla `{"a":1}` w `application/json` i dla żądania bez treści.

<details><summary>Rozwiązanie</summary>

```dart
import 'package:shelf/shelf.dart';

const _tekst = {'content-type': 'text/plain; charset=utf-8'};

Future<Response> odwroc(Request request) async {
  if (request.mimeType != 'text/plain') {
    return Response(415, body: 'Oczekiwano text/plain\n', headers: _tekst);
  }
  final tekst = await request.readAsString();
  final odwrocony = String.fromCharCodes(tekst.runes.toList().reversed);
  return Response.ok(odwrocony, headers: _tekst);
}

Future<void> main() async {
  Future<void> wyslij(String typ, String tresc) async {
    final response = await odwroc(
      Request(
        'POST',
        Uri.parse('http://localhost/odwroc'),
        headers: {'content-type': typ},
        body: tresc,
      ),
    );
    final wynik = await response.readAsString();
    print('${response.statusCode} ${response.headers['content-type']}');
    print('  "${wynik.trim()}"');
  }

  await wyslij('text/plain; charset=utf-8', 'Kajak ż 👍');
  await wyslij('application/json', '{"a":1}');
  await wyslij('text/plain', '');
}
// Oczekiwane wyjście:
// 200 text/plain; charset=utf-8
//   "👍 ż kajaK"
// 415 text/plain; charset=utf-8
//   "Oczekiwano text/plain"
// 200 text/plain; charset=utf-8
//   ""
```

`request.mimeType` porównuje sam typ, bez parametrów takich jak `charset`, więc `text/plain` i `text/plain; charset=utf-8` przechodzą tak samo. Odwracanie po `runes` (punktach kodowych), a nie po `split('')` (jednostkach UTF-16), nie rozbija emoji na połówki. Szczegóły w [module 1.4 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/01-basics/04-strings.md). Złożone emoji, np. flagi czy emoji z odcieniem skóry, składają się jednak z kilku punktów kodowych i po `runes` też się rozpadną. Pełna obsługa wymaga podziału na grafemy, który zapewnia `package:characters`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Monorepo i wspólny kod](../00-start/03-monorepo-i-wspolny-kod.md) · **Następny moduł:** [Pipeline i middleware](02-pipeline-middleware.md) · [Spis treści](../README.md)
