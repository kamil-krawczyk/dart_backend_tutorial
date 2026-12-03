---
id: "5.1"
title: "Podstawy WebSocket"
difficulty: "intermediate"
section: "05-live"
prerequisites:
  - "Bezpieczeństwo w praktyce"
  - "Strumienie (Stream) i async* (samouczek Darta, 8.2)"
---

# 5.1 Podstawy WebSocket

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Bezpieczeństwo w praktyce](../04-security/06-bezpieczenstwo-w-praktyce.md), z pierwszego samouczka: [Strumienie](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/02-streams.md)
- **Cele nauki:**
  1. Rozumieć, czym WebSocket różni się od HTTP i kiedy go używać
  2. Dodać endpoint WebSocket do serwera shelf i połączyć się z nim klientem w Darcie, także po TLS (`wss://`)
  3. Wiedzieć, jak WebSocket współpracuje z middleware (przejmowanie połączenia) i nie zepsuć tego obsługą błędów
  4. Zamykać połączenia właściwymi kodami i wykrywać zerwane połączenia pingiem
  5. Testować WebSockety na prawdziwym serwerze na porcie 0

---

## 1. Dlaczego WebSocket?

HTTP to model „żądanie → odpowiedź”: klient pyta, serwer odpowiada. Gdy Ala zmieni zadanie, telefon Olka dowie się o tym dopiero, gdy sam zapyta. Odpytywanie co kilka sekund (*polling*) marnuje baterię i transfer, a i tak daje opóźnienie.

**WebSocket** to trwałe, dwukierunkowe połączenie. Zaczyna się jak zwykłe żądanie HTTP z nagłówkami `Upgrade: websocket` i `Connection: Upgrade`, serwer odpowiada `101 Switching Protocols`, a od tej chwili ta sama gotowa sesja TCP (z TLS, jeśli był) przenosi wiadomości w obie strony, w dowolnej chwili.

| | HTTP | WebSocket |
|-|------|-----------|
| Kto zaczyna | zawsze klient | obie strony, w dowolnej chwili |
| Połączenie | krótkie (z ponownym użyciem) | trwałe, minuty i godziny |
| Narzut na wiadomość | nagłówki przy każdym żądaniu | kilka bajtów ramki |
| Pamięć podręczna, proxy, `curl` | wszędzie | ograniczone |
| Gdy aplikacja jest w tle | — | połączenie znika (moduł 6.4) |

W tablicy zadań WebSocket nie zastępuje REST-a. Zmiany nadal idą przez `POST`/`PATCH`, z walidacją, uprawnieniami i wersjami. WebSocket służy do **powiadamiania** innych klientów, że coś się zmieniło (moduł 5.3).

### Co zbudujemy

W tym module jeszcze nic nie powiadamiamy. Budujemy sam kanał i sprawdzamy, że działa od serwera po CLI:

1. **Endpoint `/api/live`** (sekcja 2): serwer wita klienta i odpowiada na ping aplikacyjny. Przy okazji naprawimy middleware błędów, które psuło przejmowanie połączenia, i ustalimy kody zamknięcia.
2. **Testy** (sekcja 3) na prawdziwym serwerze na porcie 0.
3. **Klient** (sekcja 4): polecenie `live-ping` w CLI, które mierzy czas odpowiedzi, także przez `wss://`.

Cała wymiana w tym module wygląda tak:

```mermaid
sequenceDiagram
    participant C as Klient
    participant S as Serwer /api/live
    C->>S: GET /api/live z nagłówkiem Upgrade: websocket
    S-->>C: 101 Switching Protocols
    Note over C,S: od tej chwili ramki WebSocket w obie strony
    S-->>C: welcome, apiVersion 1
    C->>S: ping, id 7
    S-->>C: pong, id 7
    C->>S: zamknięcie, kod 1000
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Serwer

```bash
cd packages/taskboard_server && dart pub add shelf_web_socket web_socket_channel && cd ../..
```

`webSocketHandler` z pakietu `shelf_web_socket` tworzy zwykły handler shelf. Dla żądania z prawidłowym nagłówkiem `Upgrade` przejmuje połączenie i wywołuje naszą funkcję z kanałem `WebSocketChannel`: `socket.stream` to strumień przychodzących wiadomości, a `socket.sink` miejsce na wychodzące.

Nowy plik `live_handler.dart` ma trzy części:

- **`CloseCodes`**: nazwane kody zamknięcia połączenia (dlaczego właśnie takie liczby, wyjaśnia pułapka niżej),
- **funkcję przekazaną do `webSocketHandler`**: wysyła powitanie, a potem dla każdej wiadomości sprawdza, czy to tekst i poprawny JSON, i odpowiada na `ping`; wszystko inne dostaje wiadomość `error`,
- **zewnętrzny handler** zwracany przez `liveHandler`: zanim odda żądanie do `webSocketHandler`, sprawdza nagłówek `Upgrade` (sekcja „Zwykłe żądanie pod adresem WebSocket”).

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/live_handler.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import '../http/errors.dart';

/// Kody zamknięcia połączenia. Aplikacja może użyć tylko 1000 (normalne
/// zamknięcie) albo kodów 3000–4999; resztę zastrzega RFC 6455.
/// Kody 4xxx naśladują statusy HTTP, żeby łatwo je było zapamiętać.
abstract final class CloseCodes {
  static const normal = 1000;
  static const invalidMessage = 4400;
  static const unauthorized = 4401;
  static const forbidden = 4403;
  static const authTimeout = 4408;
  static const serverShutdown = 4503;
}

/// Kanał na żywo pod `/api/live`. Na razie: powitanie i ping aplikacyjny.
///
/// [pingInterval] to ping na poziomie protokołu WebSocket: wykrywa
/// zerwane połączenia (telefon bez zasięgu nie wyśle „zamykam”).
Handler liveHandler({Duration pingInterval = const Duration(seconds: 20)}) {
  final upgrade = webSocketHandler((WebSocketChannel socket, String? _) {
    void send(Map<String, Object?> message) =>
        socket.sink.add(jsonEncode(message));

    send({'type': 'welcome', 'apiVersion': apiVersion});

    socket.stream.listen((message) {
      if (message is! String) {
        socket.sink.close(CloseCodes.invalidMessage, 'Oczekiwano tekstu');
        return;
      }
      final Object? json;
      try {
        json = jsonDecode(message);
      } on FormatException {
        socket.sink.close(CloseCodes.invalidMessage, 'Niepoprawny JSON');
        return;
      }
      switch (json) {
        case {'type': 'ping', 'id': final int id}:
          send({'type': 'pong', 'id': id});
        default:
          send({'type': 'error', 'message': 'Nieznana wiadomość'});
      }
    });
  }, pingInterval: pingInterval);

  return (Request request) {
    // Bez tego zwykłe żądanie HTTP dostałoby od shelf_web_socket stronę
    // HTML z kodem 404, a nie błąd API.
    if (request.headers['upgrade']?.toLowerCase() != 'websocket') {
      throw const BadRequest('Oczekiwano połączenia WebSocket');
    }
    return upgrade(request);
  };
}
```

Protokół w tym module jest najprostszy możliwy:

| Kierunek | Wiadomość |
|----------|-----------|
| serwer → klient, zaraz po połączeniu | `{"type": "welcome", "apiVersion": 1}` |
| klient → serwer | `{"type": "ping", "id": 7}` |
| serwer → klient | `{"type": "pong", "id": 7}` |
| serwer → klient, przy nieznanej wiadomości | `{"type": "error", "message": "..."}` |

Moduł 5.2 zamieni te mapy na typowane klasy we wspólnym pakiecie.

Endpoint trafia do routera **publicznego**: uwierzytelnianie w kanale na żywo wymaga osobnego rozwiązania (moduł 5.3), bo przeglądarkowe API WebSocket nie pozwala ustawić nagłówka `Authorization`.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/security_headers.dart';
+import 'live/live_handler.dart';
 import 'openapi.dart';
@@ buildHandler(...) @@
   final api = Router()
     ..methods('/info', {'GET': _info})
+    ..methods('/live', {'GET': liveHandler()})
     ..methods('/openapi.json', {
```

Uzgodnienie WebSocket to żądanie `GET`, więc trasa jest zwykłą trasą `GET` z handlerem z `liveHandler()`. Ponieważ stoi w routerze `/api`, przechodzi przez ten sam pipeline middleware co reszta API. To ma znaczenie w następnej pułapce.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (112 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'auth/accounts.dart';
import 'auth/oidc.dart';
import 'auth/sessions.dart';
import 'data/repository.dart';
import 'files/attachment_store.dart';
import 'http/authentication.dart';
import 'http/cors.dart';
import 'http/errors.dart';
import 'http/etag.dart';
import 'http/json.dart';
import 'http/limits.dart';
import 'http/middleware.dart';
import 'http/rate_limit.dart';
import 'http/routing.dart';
import 'http/security_headers.dart';
import 'live/live_handler.dart';
import 'openapi.dart';
import 'routes/attachment_routes.dart';
import 'routes/auth_routes.dart';
import 'routes/project_routes.dart';
import 'routes/session_routes.dart';
import 'routes/task_routes.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({
  required TaskboardRepository repository,
  required AttachmentStore attachments,
  required AccountService accounts,
  required SessionService sessions,
  OidcVerifier? oidc,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
  Set<String> corsOrigins = const {},
  TokenBuckets? rateLimiter,
}) {
  // Trasy chronione: wszystko, czego nie ma na liście publicznej.
  final protected = Router(notFoundHandler: _apiNotFound);
  addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
  addTaskRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
  addAttachmentRoutes(protected, repository, attachments);
  addSessionRoutes(protected, sessions);

  // Trasy publiczne, a pod nimi (mount '/') chronione za requireUser.
  final api = Router()
    ..methods('/info', {'GET': _info})
    ..methods('/live', {'GET': liveHandler()})
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
  addAuthRoutes(api, accounts);
  addLoginRoutes(api, accounts, sessions, oidc: oidc);
  api.mount(
    '/',
    const Pipeline().addMiddleware(requireUser()).addHandler(protected.call),
  );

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

  var pipeline = const Pipeline().addMiddleware(logRequests());
  if (tls) pipeline = pipeline.addMiddleware(hsts());
  pipeline = pipeline
      .addMiddleware(requestId())
      // Na zewnątrz obsługi błędów: nagłówki trafiają też do odpowiedzi
      // 4xx/5xx. Bez CORS na błędach aplikacja webowa nie odczyta ich treści.
      .addMiddleware(securityHeaders())
      .addMiddleware(cors(corsOrigins))
      .addMiddleware(errorHandling());
  if (rateLimiter != null) {
    pipeline = pipeline.addMiddleware(
      rateLimit(rateLimiter, (request) => request.clientAddress),
    );
  }
  return pipeline
      .addMiddleware(limitBody(maxBodyBytes))
      .addMiddleware(serverTiming())
      .addMiddleware(conditionalGet())
      .addMiddleware(authentication(sessions))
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

### Pułapka: `HijackException`

shelf przejmuje połączenie (*hijack*) w nietypowy sposób: handler zamiast zwrócić odpowiedź **rzuca** `HijackException`. Wyjątek wędruje przez wszystkie middleware do `shelf_io`, które wie, że połączenie należy już do WebSocketu. Nasz middleware błędów z modułu 2.3 łapie jednak **każdy** wyjątek. Przy pierwszej próbie połączenia przez pełny pipeline w logu pojawiło się:

```
[f4246cec4653994576fe19e8601fe136] GET /api/ws-echo: A shelf request's underlying data stream was hijacked.
2026-12-03T18:56:18.797625  0:00:00.009166 GET     [500] /api/ws-echo
  Exception: Got a response for hijacked request GET http://localhost:54975/api/ws-echo:
```

`errorHandling` zamienił sygnał przejęcia w odpowiedź `500`, a `shelf_io` słusznie zaprotestowało, bo na przejęte połączenie nie da się już wysłać odpowiedzi. Poprawka: `HijackException` przepuszczamy dalej, przed ogólnym `catch`:

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
@@ errorHandling() @@
     return (Request request) async {
       try {
         return await inner(request);
+      } on HijackException {
+        // To nie błąd: shelf przejął połączenie (np. WebSocket) i sygnalizuje
+        // to wyjątkiem, który musi dotrzeć do shelf_io. Odpowiedź na
+        // przejęte połączenie to błąd.
+        rethrow;
       } on ApiError catch (error) {
```

Klauzule `on` są sprawdzane po kolei, więc ta musi stać przed ogólnymi. `rethrow` rzuca ten sam wyjątek dalej, w górę pipeline'u.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (141 linii)</summary>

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

/// Brak albo niepoprawny token: `401` z `www-authenticate: Bearer`.
final class Unauthorized extends ApiError {
  const Unauthorized(super.detail);
}

final class TooManyRequests extends ApiError {
  final Duration retryAfter;

  const TooManyRequests(super.detail, {required this.retryAfter});
}

/// Wiadomo, kim jest użytkownik, ale nie wolno mu tego zrobić.
final class Forbidden extends ApiError {
  const Forbidden(super.detail);
}

final class NotFound extends ApiError {
  const NotFound(super.detail);
}

final class Conflict extends ApiError {
  final String title;

  const Conflict(super.detail, {this.title = 'Konflikt wersji'});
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
    Unauthorized() => (401, 'about:blank', 'Unauthorized'),
    Forbidden() => (403, 'about:blank', 'Forbidden'),
    NotFound() => (404, 'about:blank', 'Not Found'),
    Conflict(title: final conflictTitle) => (409, 'conflict', conflictTitle),
    PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
    UnsupportedMediaType() => (415, 'about:blank', 'Unsupported Media Type'),
    ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
    TooManyRequests() => (429, 'about:blank', 'Too Many Requests'),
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

Response problemResponse(
  Problem problem, {
  Map<String, String> headers = const {},
}) => Response(
  problem.status,
  body: jsonEncode(problem.toJson()),
  headers: {...headers, 'content-type': '$problemContentType; charset=utf-8'},
);

/// Nagłówki, których wymaga dany rodzaj błędu.
Map<String, String> headersFor(ApiError error) => switch (error) {
  Unauthorized() => const {'www-authenticate': 'Bearer'},
  TooManyRequests(:final retryAfter) => {
    // Zaokrąglamy w górę: 0,4 s to „spróbuj za 1 s”, nie „za 0 s”.
    'retry-after': '${(retryAfter.inMilliseconds / 1000).ceil()}',
  },
  _ => const {},
};

/// Zamienia wyjątki z warstw wewnętrznych na odpowiedzi Problem Details.
/// [ApiError] to błąd klienta; każdy inny wyjątek to `500`, a szczegóły
/// trafiają tylko do logu serwera.
Middleware errorHandling() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } on HijackException {
        // To nie błąd: shelf przejął połączenie (np. WebSocket) i sygnalizuje
        // to wyjątkiem, który musi dotrzeć do shelf_io. Odpowiedź na
        // przejęte połączenie to błąd.
        rethrow;
      } on ApiError catch (error) {
        return problemResponse(
          problemFor(error, requestId: request.requestId),
          headers: headersFor(error),
        );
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

Pozostałe nasze middleware tylko czekają na wynik (`await inner(request)`), więc wyjątek przechodzi przez nie sam. Przy okazji: przejęte połączenie nie pojawia się w logu `logRequests`, bo nie ma odpowiedzi, której status można by zapisać. Moduł 8.1 doda własne logi połączeń.

### Pułapka: kody zamknięcia

RFC 6455 definiuje wiele kodów zamknięcia (1001 „odchodzę”, 1003 „nieobsługiwane dane”, 1007 „niepoprawne dane”, 1008 „naruszenie zasad”…). Pierwsza wersja handlera używała 1007 dla zepsutego JSON-a. Test czekał 30 sekund na zamknięcie połączenia, a w logu pojawiło się:

```
Invalid argument(s): Invalid argument: 1007, close code must be 1000 or in the range 3000-4999
```

`web_socket_channel` 3.x, podobnie jak przeglądarkowe API WebSocket, pozwala aplikacji zamknąć połączenie tylko kodem **1000** (normalne zamknięcie) albo kodem z zakresu **3000–4999**. Pozostałe są zarezerwowane dla samego protokołu. Gorzej, że błąd jest **asynchroniczny**: `sink.close(1007)` nie rzuca wyjątku od razu, więc `try` wokół niego nic nie złapie, a połączenie w ogóle się nie zamyka i klient czeka, aż zadziała ping. Tablica zadań używa więc własnych kodów 4xxx, naśladujących statusy HTTP (`CloseCodes` w kodzie powyżej): `4400` niepoprawna wiadomość, `4401` brak uwierzytelnienia i tak dalej. Kolejne moduły będą z nich korzystać.

### Zwykłe żądanie pod adresem WebSocket

Dla żądania bez nagłówka `Upgrade` `shelf_web_socket` zwraca stronę HTML z kodem `404`. W API mówiącym JSON-em to myląca odpowiedź, więc handler najpierw sprawdza nagłówek i zgłasza `BadRequest`.

### Ping i martwe połączenia

Telefon, który wjechał do tunelu, nie wyśle ramki zamykającej. Po stronie serwera połączenie wygląda na otwarte, ale wiadomości trafiają w próżnię, a pamięć i miejsce na liście połączeń są zajęte. `pingInterval: Duration(seconds: 20)` sprawia, że serwer co 20 sekund wysyła ramkę *ping* na poziomie protokołu, a klient (każda biblioteka WebSocket robi to automatycznie) odpowiada ramką *pong*. Brak odpowiedzi kończy połączenie. To coś innego niż nasz `{"type": "ping"}`, który mierzy czas odpowiedzi **aplikacji**.

## 3. Testy

WebSocket wymaga prawdziwego połączenia TCP, więc testy uruchamiają serwer na porcie 0 (moduł 0.1). Serwer z `testHandler()` startuje przed każdym testem i zamyka się po nim. Cztery testy odpowiadają czterem zachowaniom handlera:

- powitanie, a po `ping` odpowiedź `pong` z tym samym `id`,
- niepoprawny JSON zamyka połączenie kodem `4400` z powodem „Niepoprawny JSON”,
- dane binarne zamykają je tym samym kodem z powodem „Oczekiwano tekstu”,
- zwykłe żądanie HTTP dostaje `400` w formacie Problem Details.

W testach zamknięcia `socket.stream.drain()` czeka, aż serwer zamknie połączenie. Dopiero potem `closeCode` i `closeReason` mają wartości.

```dart nocheck
// Plik: packages/taskboard_server/test/live_test.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/live/live_handler.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/io.dart';

import 'helpers.dart';

void main() {
  late HttpServer server;
  late Uri live;

  // WebSocket wymaga prawdziwego połączenia: serwer na porcie 0.
  setUp(() async {
    server = await shelf_io.serve(testHandler(), 'localhost', 0);
    live = Uri.parse('ws://localhost:${server.port}/api/live');
  });
  tearDown(() => server.close(force: true));

  test('powitanie i ping aplikacyjny', () async {
    final socket = IOWebSocketChannel.connect(live);
    final messages = socket.stream.map((m) => jsonDecode(m as String));
    final queue = StreamIterator(messages);

    expect(await queue.moveNext(), isTrue);
    expect(queue.current, {'type': 'welcome', 'apiVersion': 1});
    socket.sink.add(jsonEncode({'type': 'ping', 'id': 7}));
    expect(await queue.moveNext(), isTrue);
    expect(queue.current, {'type': 'pong', 'id': 7});

    await socket.sink.close(CloseCodes.normal);
  });

  test('niepoprawny JSON zamyka połączenie kodem 4400', () async {
    final socket = IOWebSocketChannel.connect(live);
    socket.sink.add('{to nie json');
    await socket.stream.drain<void>();
    expect(socket.closeCode, CloseCodes.invalidMessage);
    expect(socket.closeReason, 'Niepoprawny JSON');
  });

  test('dane binarne też zamykają połączenie kodem 4400', () async {
    final socket = IOWebSocketChannel.connect(live);
    socket.sink.add([1, 2, 3]);
    await socket.stream.drain<void>();
    expect(socket.closeCode, CloseCodes.invalidMessage);
    expect(socket.closeReason, 'Oczekiwano tekstu');
  });

  test('zwykłe żądanie HTTP pod adres WebSocket to 400 w JSON-ie', () async {
    final response = await http.get(
      Uri.parse('http://localhost:${server.port}/api/live'),
    );
    expect(response.statusCode, 400);
    expect(response.headers['content-type'], startsWith('application/problem'));
  });
}
```

`StreamIterator` pozwala czytać kolejne wiadomości po jednej (`moveNext`) w zwykłym kodzie sekwencyjnym, zamiast w `listen`. W testach protokołu „wyślij, poczekaj na odpowiedź, sprawdź” to dużo czytelniejsze.

```
00:05 +166: All tests passed!
```

## 4. Klient

```bash
cd packages/taskboard_client && dart pub add web_socket_channel && cd ../..
```

Klient potrzebuje dwóch rzeczy: adresu kanału i połączenia, które ufa temu samemu CA co zwykłe żądania HTTPS. Obie trafiają do małego pliku `live.dart` w pakiecie CLI:

```dart nocheck
// Plik: packages/taskboard_client/lib/src/live.dart
import 'dart:io';

import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Adres kanału na żywo dla adresu serwera: http → ws, https → wss.
Uri liveUri(Uri server) => server
    .replace(scheme: server.scheme == 'https' ? 'wss' : 'ws')
    .resolve('/api/live');

/// Połączenie WebSocket; z [caFile] ufa też certyfikatom tego CA.
WebSocketChannel connectLive(Uri server, {String? caFile}) {
  HttpClient? client;
  if (caFile != null) {
    client = HttpClient(
      context: SecurityContext(withTrustedRoots: true)
        ..setTrustedCertificates(caFile),
    );
  }
  return IOWebSocketChannel.connect(liveUri(server), customClient: client);
}
```

Adres `ws://` albo `wss://` wynika z adresu serwera. Z `--ca` klient używa `HttpClient` z zaufanym CA z modułu 4.1. `IOWebSocketChannel` korzysta z `dart:io`, więc to kod CLI, a nie pakietu wspólnego. We Flutter Web użyłoby się `WebSocketChannel.connect`, które działa na API przeglądarki.

W CLI dochodzi polecenie `live-ping [liczba]`. Łączy się z kanałem, wypisuje powitanie, a potem wysyła kolejne pingi i mierzy stoperem (`Stopwatch`) czas do odpowiedzi. Wiadomości czyta przez `StreamIterator`, tak jak testy. Błąd połączenia (np. odrzucony certyfikat) przychodzi jako `WebSocketChannelException`, więc `main` dostaje dla niego osobną gałąź z tym samym kodem wyjścia co inne problemy z połączeniem:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
+import 'dart:async';
 import 'dart:convert';
@@ … @@
+import 'package:taskboard_client/src/live.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
+import 'package:web_socket_channel/web_socket_channel.dart';
@@ main(...) @@
     exitCode = 69; // EX_UNAVAILABLE
+  } on WebSocketChannelException catch (e) {
+    stderr.writeln('Błąd połączenia na żywo: ${e.message}');
+    exitCode = 69; // EX_UNAVAILABLE
   } on http.ClientException catch (e) {
@@ … @@
       print('Dołączono ${attachment.name} (${attachment.size} B)');
+    case ['live-ping', ...final rest]:
+      final count = rest.isEmpty ? 3 : int.parse(rest.single);
+      final socket = connectLive(
+        Uri.parse(args.option('server')!),
+        caFile: args.option('ca'),
+      );
+      final messages = StreamIterator(
+        socket.stream.map((m) => jsonDecode(m as String) as Map),
+      );
+      await messages.moveNext();
+      print('Połączono: ${messages.current}');
+      for (var id = 1; id <= count; id++) {
+        final stopwatch = Stopwatch()..start();
+        socket.sink.add(jsonEncode({'type': 'ping', 'id': id}));
+        await messages.moveNext();
+        print(
+          'pong ${messages.current['id']}: ${stopwatch.elapsedMicroseconds} µs',
+        );
+      }
+      await socket.sink.close(1000, 'koniec');
     default:
```

`StreamIterator` pochodzi z `dart:async`, stąd nowy import. Wzorzec `['live-ping', ...final rest]` dopasowuje polecenie z dowolną liczbą dalszych argumentów, a `rest.single` rzuci błąd, jeśli podasz więcej niż jedną liczbę. Diff pomija też linię w tekście pomocy (`_usage`).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (295 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';
import 'package:taskboard_client/src/file_token_store.dart';
import 'package:taskboard_client/src/live.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt] <polecenie>

  health                       stan serwera
  register <e-mail>            załóż konto (hasło ze standardowego wejścia)
  verify-email <token>         potwierdź adres e-mail
  reset-request <e-mail>       poproś o link do resetu hasła
  reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
  login <e-mail> [--device=nazwa]
                               zaloguj (hasło ze standardowego wejścia)
  login-oidc <e-mail> [--idp=URL]
                               zaloguj przez lokalnego dostawcę tożsamości
  logout | logout-all          wyloguj to urządzenie | wszystkie
  sessions                     zalogowane urządzenia
  session-rm <sesja>           wyloguj wskazane urządzenie
  info                         wersja API i czas serwera
  projects                     lista projektów (z twoją rolą)
  members <projekt>            członkowie projektu
  member-add <projekt> <e-mail> viewer|editor|owner
                               dodaj członka albo zmień rolę
  member-rm <projekt> <użytkownik>
                               usuń członka (albo odejdź z projektu)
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
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)
  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
    ..addOption('idp', defaultsTo: 'https://localhost:9443')
    ..addOption('device', defaultsTo: 'CLI (${Platform.localHostname})');
  final ArgResults args;
  try {
    args = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln('${e.message}\n\n$_usage');
    exitCode = 64; // EX_USAGE
    return;
  }

  final api = TaskboardApi(
    Uri.parse(args.option('server')!),
    client: httpClient(args.option('ca')),
    tokens: FileTokenStore.standard(),
  );
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln('Błąd API: $e');
    exitCode = 1;
  } on FormatException catch (e) {
    stderr.writeln('Niepoprawny argument: ${e.message} (${e.source})');
    exitCode = 64; // EX_USAGE
  } on HandshakeException catch (e) {
    stderr.writeln('Błąd TLS: ${(e.osError?.message ?? e.message).trim()}');
    exitCode = 69; // EX_UNAVAILABLE
  } on WebSocketChannelException catch (e) {
    stderr.writeln('Błąd połączenia na żywo: ${e.message}');
    exitCode = 69; // EX_UNAVAILABLE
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
    case ['register', final email]:
      final password = readPassword('Hasło: ');
      print(await api.register(Credentials(email: email, password: password)));
    case ['verify-email', final token]:
      await api.verifyEmail(token);
      print('Adres e-mail potwierdzony');
    case ['reset-request', final email]:
      await api.requestPasswordReset(email);
      print('Jeśli konto istnieje, link do resetu jest w drodze');
    case ['reset-password', final token]:
      await api.resetPassword(token, readPassword('Nowe hasło: '));
      print('Hasło zmienione');
    case ['login', final email]:
      final password = readPassword('Hasło: ');
      await api.login(
        LoginRequest(
          Credentials(email: email, password: password),
          device: args.option('device')!,
        ),
      );
      print('Zalogowano jako ${normalizeEmail(email)}');
    case ['login-oidc', final email]:
      // Prawdziwa aplikacja otworzyłaby stronę logowania dostawcy
      // (Authorization Code + PKCE). Lokalny dostawca ma skrót /dev/login.
      final idp = httpClient(args.option('ca'));
      final response = await idp.post(
        Uri.parse(args.option('idp')!).resolve('/dev/login'),
        body: jsonEncode({'email': email, 'audience': 'taskboard'}),
      );
      idp.close();
      final idToken = (jsonDecode(response.body) as Map)['id_token'] as String;
      await api.loginWithIdToken(
        OidcLoginRequest(idToken, device: args.option('device')!),
      );
      print('Zalogowano przez dostawcę tożsamości jako $email');
    case ['logout']:
      await api.logout();
      print('Wylogowano');
    case ['logout-all']:
      await api.logoutEverywhere();
      print('Wylogowano ze wszystkich urządzeń');
    case ['sessions']:
      for (final s in await api.listSessions()) {
        final mark = s.current ? '*' : ' ';
        print(
          '$mark ${s.id}\t${s.device}\tostatnio: ${dateToJson(s.lastUsedAt)}',
        );
      }
    case ['session-rm', final id]:
      await api.revokeSession(int.parse(id));
      print('Wylogowano sesję $id');
    case ['projects']:
      for (final project in await api.listProjects()) {
        print('${project.id}\t${project.name}\t(${project.role.name})');
      }
    case ['members', final projectId]:
      for (final m in await api.listMembers(int.parse(projectId))) {
        print('${m.userId}\t${m.email}\t${m.role.name}');
      }
    case ['member-add', final projectId, final email, final role]:
      final member = await api.setMember(
        int.parse(projectId),
        MemberRequest(email: email, role: ProjectRole.fromJson(role)),
      );
      print('${member.email} ma teraz rolę ${member.role.name}');
    case ['member-rm', final projectId, final userId]:
      await api.removeMember(int.parse(projectId), int.parse(userId));
      print('Usunięto użytkownika $userId z projektu $projectId');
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
    case ['live-ping', ...final rest]:
      final count = rest.isEmpty ? 3 : int.parse(rest.single);
      final socket = connectLive(
        Uri.parse(args.option('server')!),
        caFile: args.option('ca'),
      );
      final messages = StreamIterator(
        socket.stream.map((m) => jsonDecode(m as String) as Map),
      );
      await messages.moveNext();
      print('Połączono: ${messages.current}');
      for (var id = 1; id <= count; id++) {
        final stopwatch = Stopwatch()..start();
        socket.sink.add(jsonEncode({'type': 'ping', 'id': id}));
        await messages.moveNext();
        print(
          'pong ${messages.current['id']}: ${stopwatch.elapsedMicroseconds} µs',
        );
      }
      await socket.sink.close(1000, 'koniec');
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

/// Klient HTTP; z [caFile] ufa dodatkowo certyfikatom podpisanym przez to CA.
http.Client httpClient(String? caFile) {
  if (caFile == null) return http.Client();
  final context = SecurityContext(withTrustedRoots: true)
    ..setTrustedCertificates(caFile);
  return IOClient(HttpClient(context: context));
}

/// Czyta hasło ze standardowego wejścia. W terminalu bez echa, żeby nie
/// było widać go na ekranie ani w historii powłoki.
String readPassword(String prompt) {
  final terminal = stdin.hasTerminal;
  if (terminal) {
    stdout.write(prompt);
    stdin.echoMode = false;
  }
  try {
    return stdin.readLineSync() ?? '';
  } finally {
    if (terminal) {
      stdin.echoMode = true;
      stdout.writeln();
    }
  }
}
```

</details>

### Sprawdzenie

```bash
dart run taskboard_client live-ping 3
```

```
Połączono: {type: welcome, apiVersion: 1}
pong 1: 5243 µs
pong 2: 230 µs
pong 3: 244 µs
```

Pierwszy ping trwa dłużej, bo w maszynie wirtualnej Darta po obu stronach kod wykonuje się po raz pierwszy. Kolejne to około ćwierć milisekundy: tyle kosztuje wiadomość po gotowym połączeniu, bez nagłówków HTTP.

Zwykłe żądanie HTTP pod tym adresem:

```bash
curl -i localhost:8080/api/live
```

```
HTTP/1.1 400 Bad Request
...
{"type":"about:blank","title":"Bad Request","status":400,"detail":"Oczekiwano połączenia WebSocket","requestId":"c6d462e1009342a2c8f65a25a4c64be7"}
```

Przez TLS (serwer z `TLS_CERT`/`TLS_KEY` na porcie 8443):

```bash
dart run taskboard_client --server https://localhost:8443 --ca certs/ca.crt live-ping 1
dart run taskboard_client --server https://localhost:8443 live-ping 1
```

```
Połączono: {type: welcome, apiVersion: 1}
pong 1: 5545 µs
Błąd połączenia na żywo: HandshakeException: Handshake error in client (OS Error: 
	CERTIFICATE_VERIFY_FAILED: application verification failure(handshake.cc:319))
```

`wss://` to WebSocket w TLS, z tą samą weryfikacją certyfikatu co HTTPS.

---

## Ściągawka

| Element | W Darcie | Na co uważać |
|---------|----------|--------------|
| Serwer | `webSocketHandler((WebSocketChannel socket, String? protocol) {...})` z `shelf_web_socket` | To zwykły handler shelf, ale przejmuje połączenie. |
| Przejęcie połączenia | shelf rzuca `HijackException` | Middleware łapiący „wszystko” musi go przepuścić. |
| Klient | `IOWebSocketChannel.connect(uri)` z `web_socket_channel` | Na webie `WebSocketChannel.connect` (bez `dart:io`). |
| Wiadomości | `socket.stream` (odbiór), `socket.sink.add` (wysyłka) | Tekst (`String`) albo dane binarne (`List<int>`). |
| Zamknięcie | `socket.sink.close(kod, powód)` | Aplikacja może użyć tylko 1000 albo 3000–4999. |
| Martwe połączenia | `pingInterval` w `webSocketHandler` | Telefon bez zasięgu nie wyśle „zamykam”. |
| TLS | `wss://` + `customClient` z zaufanym CA | Ta sama kontrola certyfikatów co przy HTTPS (moduł 4.1). |
| Zwykłe HTTP pod adresem WS | domyślnie strona HTML z `404` | Lepiej `400` w JSON-ie. |

## Podsumowanie

- WebSocket to trwałe, dwukierunkowe połączenie rozpoczynane żądaniem HTTP z `Upgrade`. W tablicy zadań służy do powiadomień, a zmiany nadal idą przez REST.
- `webSocketHandler` to zwykły handler shelf, który przejmuje połączenie, sygnalizując to wyjątkiem `HijackException`. Middleware łapiący wszystkie wyjątki musi go przepuścić.
- Aplikacja zamyka połączenia kodem 1000 albo własnymi kodami 3000–4999.
- `pingInterval` wykrywa martwe połączenia. Własny ping aplikacyjny mierzy czas odpowiedzi.
- Testy WebSocketów wymagają serwera na porcie 0. `StreamIterator` ułatwia czytanie wiadomości po kolei.

---

## Ćwiczenia

### Ćwiczenie 1: Który kod? (Przewidź wynik)

Które wywołania `socket.sink.close(...)` po stronie serwera zamkną połączenie i jaki kod zobaczy klient?

1. `close(1000, 'koniec')`
2. `close(1001, 'serwer się wyłącza')`
3. `close(4401, 'brak tokenu')`
4. `close(2999)`
5. `close()`

<details><summary>Odpowiedź</summary>

Sprawdziłem wszystkie pięć: 1, 3 i 5 zamykają połączenie, a klient widzi kody 1000, 4401 i **1005**. `close()` bez kodu wysyła ramkę bez kodu, a 1005 to umowna wartość „brak kodu”. 2 i 4 kończą się asynchronicznym `ArgumentError`, którego `try` wokół `close` nie złapie, a połączenie się **nie zamyka**: klient czeka. 1001 jest zarezerwowany dla protokołu (choć znaczy dokładnie to, co chcemy), a 2999 leży poniżej zakresu kodów aplikacji. Dlatego `CloseCodes.serverShutdown` to 4503, a nie 1001.

</details>

### Ćwiczenie 2: Uniwersalna siatka (Znajdź błąd)

Middleware błędów z innego projektu:

```dart nocheck
Middleware catchAll() => (inner) => (request) async {
  try {
    return await inner(request);
  } catch (e, stack) {
    log.severe('Błąd', e, stack);
    return Response.internalServerError();
  }
};
```

Po dodaniu WebSocketów aplikacja „prawie działa”: klient się łączy i dostaje wiadomości, ale w logach przy każdym połączeniu jest błąd `500`, a monitoring alarmuje o skoku błędów serwera. Wyjaśnij i popraw.

<details><summary>Odpowiedź</summary>

`webSocketHandler` przejmuje połączenie i rzuca `HijackException`. `catchAll` łapie go jak każdy błąd, loguje i zwraca `500`. Połączenie już należy do WebSocketu, więc działa, ale `shelf_io` dostaje odpowiedź dla przejętego żądania i zgłasza błąd, a log i monitoring widzą `500` przy każdym połączeniu. Poprawka: `on HijackException { rethrow; }` przed `catch`. To jedno z niewielu miejsc, w których wyjątek nie oznacza błędu, tylko jest mechanizmem sterującym.

</details>

### Ćwiczenie 3: Pokój rozmów (Zadanie)

Napisz w projekcie `proba` (`dart pub add shelf_web_socket web_socket_channel`) serwer WebSocket, który każdą wiadomość od klienta rozsyła do **pozostałych** połączonych klientów. Sprawdź go w tym samym programie dwoma klientami. Co się stanie z listą połączeń, gdy klient się rozłączy?

<details><summary>Rozwiązanie</summary>

```dart
import 'dart:async';
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

Future<void> main() async {
  // Wszystkie otwarte połączenia; każda wiadomość trafia do pozostałych.
  final clients = <WebSocketChannel>{};
  final handler = webSocketHandler((WebSocketChannel socket, String? _) {
    clients.add(socket);
    socket.stream.listen(
      (message) {
        for (final other in clients) {
          if (other != socket) other.sink.add(message);
        }
      },
      onDone: () => clients.remove(socket), // bez tego: wyciek i błędy
    );
  });
  final server = await shelf_io.serve(handler, InternetAddress.loopbackIPv4, 0);
  final url = Uri.parse('ws://localhost:${server.port}');

  final ala = IOWebSocketChannel.connect(url);
  final olek = IOWebSocketChannel.connect(url);
  await Future.wait([ala.ready, olek.ready]);
  await Future<void>.delayed(const Duration(milliseconds: 50));

  final odebrane = olek.stream.first;
  ala.sink.add('cześć od Ali');
  print('Olek dostał: ${await odebrane}');

  await ala.sink.close();
  await Future<void>.delayed(const Duration(milliseconds: 50));
  print('otwarte połączenia: ${clients.length}');

  await olek.sink.close();
  await server.close(force: true);
}
// Oczekiwane wyjście:
// Olek dostał: cześć od Ali
// otwarte połączenia: 1
```

Kluczowy jest `onDone`: bez niego zamknięte połączenia zostałyby w zbiorze na zawsze. Lista rosłaby (wyciek pamięci), a wysyłanie do zamkniętego kanału kończyłoby się błędami. W module 5.3 ten sam pomysł rozwiniemy w „pokoje” per projekt, z uwierzytelnianiem i sprawdzaniem uprawnień.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Bezpieczeństwo w praktyce](../04-security/06-bezpieczenstwo-w-praktyce.md) · **Następny moduł:** [Protokół wiadomości w `shared`](02-protokol.md) · [Spis treści](../README.md)
