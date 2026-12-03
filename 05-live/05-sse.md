---
id: "5.5"
title: "Server-Sent Events"
difficulty: "intermediate"
section: "05-live"
prerequisites:
  - "Ponowne łączenie i nadrabianie"
---

# 5.5 Server-Sent Events *(opcjonalny)*

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Ponowne łączenie i nadrabianie](04-nadrabianie.md)
- **Cele nauki:**
  1. Wiedzieć, kiedy Server-Sent Events wystarczą zamiast WebSocketu
  2. Wysyłać w shelf odpowiedź bez końca: strumień, wyłączone buforowanie, heartbeat
  3. Wznawiać strumień od `Last-Event-ID` tym samym mechanizmem co `since` z modułu 5.4
  4. Rozpoznać middleware, które zawiesza odpowiedź strumieniową
  5. Czytać strumień SSE w Darcie i curlem

---

## 1. WebSocket czy SSE?

W modułach 5.1–5.4 zbudowaliśmy kanał WebSocket. Do powiadamiania o zmianach używamy go jednak tylko w jedną stronę: serwer wysyła zdarzenia, a klient zmienia dane przez REST. Do tego wystarczy prostszy mechanizm: **Server-Sent Events** (SSE). To zwykłe żądanie `GET`, na które serwer odpowiada typem `text/event-stream` i nigdy nie kończy odpowiedzi, tylko dopisuje do niej kolejne zdarzenia.

| | WebSocket | SSE |
|---|-----------|-----|
| Kierunek | w obie strony | tylko serwer → klient |
| Protokół | własny, po *upgrade* | zwykłe HTTP |
| Uwierzytelnianie | pierwsza wiadomość (moduł 5.3) | nagłówek `Authorization`, jak każde żądanie REST |
| Middleware (CORS, limity, logi) | tylko przy nawiązaniu połączenia | działa normalnie |
| Wznowienie | własne pole `since` | standardowy nagłówek `Last-Event-ID` |
| Ponowne łączenie w przeglądarce | ręcznie (moduł 5.4) | wbudowane w `EventSource` |
| Dane binarne | tak | nie, tylko tekst |
| Przez proxy i firewalle | czasem blokowany | jak zwykłe HTTP |

SSE jest dobrym wyborem, gdy klient tylko słucha: powiadomienia, postęp długiej operacji, kanał aktualności. WebSocket jest lepszy, gdy klient też dużo wysyła (czat, gra) albo potrzebny jest własny protokół z pingami i subskrypcjami wielu projektów w jednym połączeniu.

W tym module dodamy SSE obok WebSocketu, korzystając z tego samego centrum i dziennika zdarzeń. Moduł jest opcjonalny: dalsze moduły nie zależą od SSE.

### Co zbudujemy

1. **Uogólnione centrum** (sekcja 3): `LiveHub` obsługuje odbiorców, którzy nie są gniazdem WebSocket, i dostaje metodę `watch`, zwracającą zdarzenia jednego projektu jako strumień.
2. **Trasę** `GET /api/projects/{id}/events` (sekcja 4), która zamienia ten strumień na odpowiedź `text/event-stream`, oraz poprawkę w middleware ETag, bez której odpowiedź by zawisła.
3. **Testy serwera** (sekcja 5) i sprawdzenie curlem (sekcja 6).
4. **Klienta w Darcie** (sekcja 7): parser SSE i polecenie `events` w CLI.

Przebieg wznowienia strumienia od zdarzenia 3:

```mermaid
sequenceDiagram
    participant K as Klient
    participant T as Trasa SSE
    participant H as LiveHub
    K->>T: GET /api/projects/1/events, Last-Event-ID: 3
    Note over T: requireUser, rola w projekcie
    T->>H: watch(user, 1, since: 3)
    Note over H: nowy odbiorca,<br/>zaległości z dziennika do strumienia
    T-->>K: 200 text/event-stream, retry: 3000
    H-->>T: taskChanged seq 4, seq 5
    T-->>K: id: 4 ... id: 5
    Note over T: co 15 s komentarz ping
    H-->>T: taskChanged seq 6, na żywo
    T-->>K: id: 6
    Note over K,T: rozłączenie klienta:<br/>onCancel usuwa odbiorcę z centrum
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Format strumienia

Strumień SSE to tekst UTF-8 podzielony na zdarzenia. Każde zdarzenie składa się z linii `pole: wartość` i kończy pustą linią:

```
retry: 3000

id: 5
event: taskChanged
data: {"type":"taskChanged","seq":5, ...}

: ping

```

- **`data`:** treść zdarzenia. Kilka linii `data` łączy się znakiem nowej linii. My wysyłamy JSON w jednej linii, ten sam co w kanale WebSocket.
- **`event`:** typ zdarzenia. Bez niego typem jest `message`.
- **`id`:** identyfikator. Klient go zapamiętuje i po zerwaniu połączenia wysyła w nagłówku `Last-Event-ID`. U nas to `seq` z dziennika.
- **`retry`:** po ilu milisekundach klient ma się połączyć ponownie.
- **Linia od `:`** to komentarz. Klient ją pomija, więc nadaje się na heartbeat.

## 3. Centrum: odbiorca bez WebSocketu

Centrum z modułów 5.3–5.4 pracuje na połączeniach `_Connection`, które wysyłają wiadomości przez gniazdo WebSocket. Strumień SSE też jest odbiorcą: ma użytkownika, obserwuje projekt, dostaje zdarzenia i może zostać zamknięty po wylogowaniu. Zamiast drugiej, równoległej listy odbiorców uogólniamy `_Connection`: zamiast gniazda dostaje dwie funkcje, `send` i `close`.

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
-/// Jedno połączenie kanału na żywo i jego stan.
+/// Jedno połączenie kanału na żywo i jego stan: WebSocket albo strumień
+/// SSE (moduł 5.5). Centrum nie musi wiedzieć, którym z nich wysyła.
 class _Connection {
-  final WebSocketChannel socket;
+  final void Function(ServerMessage) _send;
+  final void Function(int code, String reason) _close;
   AuthUser? user;
   final projects = <int>{};
   Timer? authTimer;
+  var _closed = false;
 
-  _Connection(this.socket);
+  /// Strumień SSE obserwuje jeden projekt: bez niego nie ma po co trwać.
+  final bool endsWithLastProject;
 
-  void send(ServerMessage message) =>
-      socket.sink.add(jsonEncode(message.toJson()));
+  _Connection(this._send, this._close, {this.endsWithLastProject = false});
+
+  _Connection.socket(WebSocketChannel socket)
+    : this(
+        (message) => socket.sink.add(jsonEncode(message.toJson())),
+        (code, reason) => socket.sink.close(code, reason),
+      );
+
+  /// Po zamknięciu nic nie wysyła: `publish` mógł wybrać to połączenie,
+  /// zanim zostało zamknięte, a zapis do zamkniętego ujścia rzuca błąd.
+  void send(ServerMessage message) {
+    if (!_closed) _send(message);
+  }
 
   void close(int code, String reason) {
+    if (_closed) return;
+    _closed = true;
     authTimer?.cancel();
-    socket.sink.close(code, reason);
+    _close(code, reason);
   }
 }
@@ accept(...) @@
-    final connection = _Connection(socket);
+    final connection = _Connection.socket(socket);
```

Dotychczasowe zachowanie dla WebSocketu odtwarza konstruktor nazwany `_Connection.socket`. Przekierowuje do głównego konstruktora (`: this(...)`) z dwiema funkcjami, które robią dokładnie to, co wcześniej robiły `send` i `close`. W `accept` zmienia się tylko wywołanie konstruktora. Reszta centrum korzysta z `send` i `close`, więc nie zauważa różnicy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/hub.dart</code> (226 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/hub.dart
import 'dart:async';
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import '../auth/sessions.dart';
import '../data/repository.dart';
import 'event_log.dart';
import 'live_handler.dart' show CloseCodes;

/// Jedno połączenie kanału na żywo i jego stan: WebSocket albo strumień
/// SSE (moduł 5.5). Centrum nie musi wiedzieć, którym z nich wysyła.
class _Connection {
  final void Function(ServerMessage) _send;
  final void Function(int code, String reason) _close;
  AuthUser? user;
  final projects = <int>{};
  Timer? authTimer;
  var _closed = false;

  /// Strumień SSE obserwuje jeden projekt: bez niego nie ma po co trwać.
  final bool endsWithLastProject;

  _Connection(this._send, this._close, {this.endsWithLastProject = false});

  _Connection.socket(WebSocketChannel socket)
    : this(
        (message) => socket.sink.add(jsonEncode(message.toJson())),
        (code, reason) => socket.sink.close(code, reason),
      );

  /// Po zamknięciu nic nie wysyła: `publish` mógł wybrać to połączenie,
  /// zanim zostało zamknięte, a zapis do zamkniętego ujścia rzuca błąd.
  void send(ServerMessage message) {
    if (!_closed) _send(message);
  }

  void close(int code, String reason) {
    if (_closed) return;
    _closed = true;
    authTimer?.cancel();
    _close(code, reason);
  }
}

/// Centrum kanału na żywo: połączenia, uwierzytelnianie, subskrypcje
/// projektów i rozsyłanie zmian.
class LiveHub {
  final TaskboardRepository _repo;
  final SessionService _sessions;
  final EventLog events;
  final Duration authTimeout;
  final _connections = <_Connection>{};

  LiveHub(
    this._repo,
    this._sessions,
    this.events, {
    this.authTimeout = const Duration(seconds: 5),
  });

  int get connectionCount => _connections.length;

  /// Obsługuje nowe połączenie WebSocket.
  void accept(WebSocketChannel socket) {
    final connection = _Connection.socket(socket);
    _connections.add(connection);
    connection.send(const Welcome(liveProtocolVersion));
    // Kto nie przedstawi się w czasie, zostaje rozłączony: niezalogowane
    // połączenia nie mogą wisieć w nieskończoność.
    connection.authTimer = Timer(authTimeout, () {
      if (connection.user == null) {
        connection.close(CloseCodes.authTimeout, 'Brak uwierzytelnienia');
      }
    });
    socket.stream.listen(
      (data) => _onMessage(connection, data),
      onDone: () {
        connection.authTimer?.cancel();
        _connections.remove(connection);
      },
      onError: (Object _) {}, // zerwane połączenie: onDone posprząta
    );
  }

  Future<void> _onMessage(_Connection connection, Object? data) async {
    final ClientMessage message;
    try {
      if (data is! String) throw const FormatException('Oczekiwano tekstu');
      message = ClientMessage.fromJson(jsonDecode(data));
    } on FormatException catch (e) {
      connection.send(LiveError('bad_message', e.message));
      return;
    }

    final user = connection.user;
    switch (message) {
      case Ping(:final id):
        connection.send(Pong(id));
      case Authenticate(:final accessToken):
        final authenticated = _sessions.authenticate(accessToken);
        if (authenticated == null) {
          connection.close(CloseCodes.unauthorized, 'Nieprawidłowy token');
          return;
        }
        connection
          ..user = authenticated
          ..authTimer?.cancel();
        connection.send(Authenticated(authenticated.userId));
      case Subscribe() || Unsubscribe() when user == null:
        connection.close(CloseCodes.unauthorized, 'Najpierw authenticate');
      case Subscribe(:final projectId, :final since):
        if (await _repo.roleFor(projectId, user!.userId) == null) {
          // Jak w REST: cudzy projekt wygląda jak nieistniejący.
          connection.send(LiveError('not_found', 'Nie ma projektu $projectId'));
          return;
        }
        // Od tego miejsca do końca gałęzi nie ma `await`: nowe zdarzenie
        // nie wejdzie między odtworzenie zaległych a dopisanie subskrypcji,
        // więc nic nie zginie i nic nie przyjdzie dwa razy.
        connection.projects.add(projectId);
        if (since case final since?) _catchUp(connection, projectId, since);
        connection.send(
          Subscribed(projectId, lastSeq: events.lastSeq(projectId)),
        );
      case Unsubscribe(:final projectId):
        connection.projects.remove(projectId);
    }
  }

  /// Zdarzenia projektu dla odbiorcy spoza WebSocketu (SSE, moduł 5.5).
  /// Rolę w projekcie sprawdza wywołujący. Jak przy `subscribe`: od
  /// dopisania odbiorcy do odtworzenia zaległości nie ma `await`.
  Stream<ServerMessage> watch(AuthUser user, int projectId, {int? since}) {
    final controller = StreamController<ServerMessage>();
    final connection =
        _Connection(
            controller.add,
            (_, _) => controller.close(),
            endsWithLastProject: true,
          )
          ..user = user
          ..projects.add(projectId);
    // Wywoływane po rozłączeniu klienta (shelf anuluje subskrypcję
    // strumienia) i po zamknięciu przez centrum (po zdarzeniu „koniec”).
    controller.onCancel = () => _connections.remove(connection);
    _connections.add(connection);
    if (since case final since?) _catchUp(connection, projectId, since);
    return controller.stream;
  }

  /// Najwięcej zaległych zdarzeń odtwarzanych przy subskrypcji. Przy
  /// większej zaległości taniej pobrać stan projektu przez REST.
  static const maxCatchUp = 500;

  /// Wysyła zdarzenia o numerach większych niż [since] albo prośbę
  /// o resynchronizację, gdy części z nich już nie ma w dzienniku.
  void _catchUp(_Connection connection, int projectId, int since) {
    final oldest = events.oldestSeq(projectId);
    final missed = events.since(projectId, since, limit: maxCatchUp + 1);
    // Zdarzenia sprzed `oldest` zostały usunięte (moduł 8.3): nie wiemy,
    // co klient przegapił.
    final pruned = oldest != null && since < oldest - 1;
    if (pruned || missed.length > maxCatchUp) {
      connection.send(ResyncRequired(projectId));
      return;
    }
    missed.forEach(connection.send);
  }

  /// Zamyka wszystkie połączenia (np. przy wyłączaniu serwera, moduł 8.1).
  void closeAll(int code, String reason) {
    for (final connection in [..._connections]) {
      connection.close(code, reason);
    }
  }

  /// Zapisuje zmianę w dzienniku i rozsyła ją subskrybentom projektu.
  Future<void> publish(
    int projectId,
    TaskChange change,
    int taskId, {
    Task? task,
  }) async {
    final event = events.append(projectId, change, taskId, task: task);
    // Odbiorców wybieramy od razu po zapisie, przed pierwszym `await`.
    // Kto zasubskrybuje później, dostanie to zdarzenie w odtworzeniu
    // zaległości; gdyby trafił też tutaj, dostałby je dwa razy.
    final recipients = [
      for (final connection in _connections)
        if (connection.projects.contains(projectId)) connection,
    ];
    for (final connection in recipients) {
      final user = connection.user!; // subskrybuje tylko uwierzytelniony
      // Uprawnienia sprawdzamy przy KAŻDYM zdarzeniu: sesja mogła się
      // skończyć, a użytkownik mógł zostać usunięty z projektu.
      if (!_sessions.isActive(user.sessionId)) {
        connection.close(CloseCodes.unauthorized, 'Sesja wygasła');
      } else if (await _repo.roleFor(projectId, user.userId) == null) {
        connection.projects.remove(projectId);
        if (connection.projects.isEmpty && connection.endsWithLastProject) {
          connection.close(CloseCodes.forbidden, 'Brak dostępu do projektu');
        }
      } else {
        connection.send(event);
      }
    }
  }

  /// Zamyka połączenia sesji (wylogowanie z jednego urządzenia).
  void closeSession(int sessionId) =>
      _closeWhere((user) => user.sessionId == sessionId);

  /// Zamyka połączenia użytkownika (wylogowanie ze wszystkich urządzeń).
  void closeUser(int userId) => _closeWhere((user) => user.userId == userId);

  void _closeWhere(bool Function(AuthUser) test) {
    for (final connection in [..._connections]) {
      if (connection.user case final user? when test(user)) {
        connection.close(CloseCodes.unauthorized, 'Wylogowano');
      }
    }
  }
}
```

</details>

Dzięki temu `publish`, `closeSession`, `closeUser` i `closeAll` działają dla obu rodzajów odbiorców bez zmian. Nowa metoda `watch` zwraca strumień wiadomości dla jednego projektu. Rolę w projekcie sprawdza trasa, zanim ją wywoła, a odtworzenie zaległości działa jak przy `subscribe`, bez `await` między dopisaniem odbiorcy a odczytem dziennika.

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
+  /// Zdarzenia projektu dla odbiorcy spoza WebSocketu (SSE, moduł 5.5).
+  /// Rolę w projekcie sprawdza wywołujący. Jak przy `subscribe`: od
+  /// dopisania odbiorcy do odtworzenia zaległości nie ma `await`.
+  Stream<ServerMessage> watch(AuthUser user, int projectId, {int? since}) {
+    final controller = StreamController<ServerMessage>();
+    final connection =
+        _Connection(
+            controller.add,
+            (_, _) => controller.close(),
+            endsWithLastProject: true,
+          )
+          ..user = user
+          ..projects.add(projectId);
+    // Wywoływane po rozłączeniu klienta (shelf anuluje subskrypcję
+    // strumienia) i po zamknięciu przez centrum (po zdarzeniu „koniec”).
+    controller.onCancel = () => _connections.remove(connection);
+    _connections.add(connection);
+    if (since case final since?) _catchUp(connection, projectId, since);
+    return controller.stream;
+  }
```

Odbiorca SSE od razu jest „uwierzytelniony” (`user` przychodzi z middleware, bo to zwykłe żądanie HTTP) i od razu obserwuje projekt, więc pomija całą wymianę `authenticate`/`subscribe`. Wysyłanie to `controller.add`, a zamknięcie to `controller.close()`. Kod i powód zamknięcia (`(_, _)`) są tu bez znaczenia, bo strumień SSE nie ma kodów zamknięcia. Zaległości trafiają do kontrolera, zanim ktokolwiek zacznie go słuchać. `StreamController` przechowuje je do tego momentu.

Przy okazji pojawiły się dwie zmiany, które przydają się obu rodzajom połączeń:

- **`_closed`:** `publish` wybiera odbiorców przed pierwszym `await`, więc połączenie może zostać zamknięte, zanim dostanie zdarzenie. Zapis do zamkniętego ujścia (`sink.add` po `sink.close`, `controller.add` po `controller.close`) rzuca `StateError`. Błąd wyleciałby z `publish`, a więc z trasy REST, która już zapisała zmianę w bazie.
- **`endsWithLastProject`:** połączenie WebSocket bez obserwowanych projektów nadal ma sens, bo klient może zasubskrybować inny projekt. Strumień SSE obserwuje jeden projekt, więc po utracie dostępu zamyka się:

```diff
       } else if (await _repo.roleFor(projectId, user.userId) == null) {
         connection.projects.remove(projectId);
+        if (connection.projects.isEmpty && connection.endsWithLastProject) {
+          connection.close(CloseCodes.forbidden, 'Brak dostępu do projektu');
+        }
       } else {
```

## 4. Trasa SSE

Trasa łączy centrum z HTTP. Handler `GET /projects/{id}/events` robi po kolei:

1. sprawdza rolę w projekcie (co najmniej `viewer`) tą samą funkcją `requireProjectRole` co trasy REST,
2. odczytuje numer wznowienia z nagłówka `Last-Event-ID` albo parametru `since` (funkcja `_since`, niepoprawna liczba to `400`),
3. wywołuje `hub.watch` i przepisuje każdą wiadomość na tekst w formacie SSE (funkcja `_format`) do strumienia bajtów `out`,
4. uruchamia heartbeat i ustawia sprzątanie przy rozłączeniu,
5. zwraca `Response.ok` ze strumieniem `out` jako treścią. Odpowiedź nigdy się nie kończy, chyba że centrum zamknie strumień.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/sse_routes.dart
import 'dart:async';
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/errors.dart';
import '../http/routing.dart';
import 'hub.dart';

/// `GET /projects/{id}/events`: zmiany zadań projektu jako Server-Sent
/// Events. Zwykłe żądanie HTTP z nagłówkiem `Authorization`, odpowiedź
/// bez końca. Wznowienie od numeru: nagłówek `Last-Event-ID` (wysyła go
/// przeglądarka po zerwaniu połączenia) albo parametr `since`.
void addSseRoutes(
  Router api,
  TaskboardRepository repo,
  LiveHub hub, {
  Duration heartbeat = const Duration(seconds: 15),
}) {
  api.methods('/projects/<id|[0-9]{1,18}>/events', {
    'GET': (Request request, String id) async {
      final projectId = int.parse(id);
      final user = request.requiredUser;
      await requireProjectRole(repo, projectId, user, ProjectRole.viewer);
      final since = _since(request);

      final messages = hub.watch(user, projectId, since: since);
      final out = StreamController<List<int>>();
      void write(String text) => out.add(utf8.encode(text));
      // Komentarz (linia od „:”) co [heartbeat]: proxy nie zamknie
      // „bezczynnego” połączenia, a serwer szybciej zauważy rozłączenie.
      final timer = Timer.periodic(heartbeat, (_) => write(': ping\n\n'));
      final subscription = messages.listen(
        (message) => write(_format(message)),
        onDone: () {
          timer.cancel();
          out.close();
        },
      );
      // Klient się rozłączył: shelf anuluje naszą odpowiedź.
      out.onCancel = () {
        timer.cancel();
        return subscription.cancel();
      };
      write('retry: 3000\n\n'); // po zerwaniu: ponowna próba za 3 s

      return Response.ok(
        out.stream,
        headers: {
          'content-type': 'text/event-stream; charset=utf-8',
          'cache-control': 'no-store',
        },
        // Bez tego dart:io trzymałby małe porcje w buforze.
        context: {'shelf.io.buffer_output': false},
      );
    },
  });
}

int? _since(Request request) {
  final raw =
      request.headers['last-event-id'] ?? request.url.queryParameters['since'];
  if (raw == null) return null;
  return int.tryParse(raw) ??
      (throw const BadRequest('Last-Event-ID / since: oczekiwano liczby'));
}

/// Jedno zdarzenie w formacie SSE: pola `id`, `event`, `data`, pusta
/// linia na końcu. `data` to JSON w jednej linii (`jsonEncode` nie
/// wstawia znaków nowej linii), taki sam jak w kanale WebSocket.
String _format(ServerMessage message) {
  final id = switch (message) {
    TaskChanged(:final seq) => 'id: $seq\n',
    _ => '',
  };
  final type = message.toJson()['type'];
  return '${id}event: $type\ndata: ${jsonEncode(message.toJson())}\n\n';
}
```

Kilka szczegółów, które łatwo przeoczyć:

- **`shelf.io.buffer_output: false`.** `shelf_io` domyślnie buforuje wyjście (`HttpResponse.bufferOutput`), żeby wysyłać mniej, a większych pakietów. Dla strumienia zdarzeń to błąd: krótkie zdarzenie mogłoby czekać w buforze.
- **Heartbeat.** Serwer nie dowiaduje się o rozłączeniu klienta, dopóki czegoś nie zapisze. W cichym projekcie martwy odbiorca wisiałby w centrum bez końca. Komentarz `: ping` co 15 sekund rozwiązuje ten problem, a przy okazji podtrzymuje połączenie w proxy, które zamykają bezczynne połączenia (często po 30–60 s).
- **`cache-control: no-store`.** Proxy nie może buforować ani przechowywać strumienia.
- **`onCancel`.** Gdy klient się rozłącza, shelf anuluje subskrypcję strumienia odpowiedzi. Anulujemy wtedy subskrypcję centrum, której `onCancel` usuwa odbiorcę, i zatrzymujemy Timer.
- **`Last-Event-ID` albo `since`.** Przeglądarka po zerwaniu połączenia sama wysyła nagłówek z ostatnim `id`. Parametr w adresie przydaje się do ręcznych testów.

> **Pułapka:** middleware `conditionalGet` z modułu 2.1 czyta **całą** treść odpowiedzi, żeby policzyć ETag. Strumień SSE nie ma końca, więc odpowiedź zawisłaby na zawsze: klient dostałby połączenie, ale ani nagłówków, ani zdarzeń. Middleware musi pomijać takie odpowiedzi:

Plik `packages/taskboard_server/lib/src/http/etag.dart`:

```diff
       final response = await inner(request);
-      if (request.method != 'GET' || response.statusCode != 200) {
+      if (request.method != 'GET' ||
+          response.statusCode != 200 ||
+          // Strumień zdarzeń (moduł 5.5) nie ma końca: czekanie na całą
+          // treść, żeby policzyć skrót, zawiesiłoby odpowiedź na zawsze.
+          response.mimeType == 'text/event-stream') {
         return response;
       }
```

`mimeType` to typ z nagłówka `content-type` bez parametrów, więc `charset=utf-8` nie przeszkadza w porównaniu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/etag.dart</code> (33 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/etag.dart
import 'package:crypto/crypto.dart';
import 'package:shelf/shelf.dart';

/// Warunkowy GET: dodaje do udanych odpowiedzi na `GET` nagłówek `etag`
/// (skrót treści) i odpowiada `304 Not Modified`, gdy klient przysłał
/// w `if-none-match` ten sam znacznik.
Middleware conditionalGet() {
  return (Handler inner) {
    return (Request request) async {
      final response = await inner(request);
      if (request.method != 'GET' ||
          response.statusCode != 200 ||
          // Strumień zdarzeń (moduł 5.5) nie ma końca: czekanie na całą
          // treść, żeby policzyć skrót, zawiesiłoby odpowiedź na zawsze.
          response.mimeType == 'text/event-stream') {
        return response;
      }
      final bytes = await response.read().expand((chunk) => chunk).toList();
      final etag = 'W/"${sha256.convert(bytes).toString().substring(0, 16)}"';
      if (_matches(request.headers['if-none-match'], etag)) {
        return Response.notModified(headers: {'etag': etag});
      }
      return response.change(body: bytes, headers: {'etag': etag});
    };
  };
}

bool _matches(String? ifNoneMatch, String etag) {
  if (ifNoneMatch == null) return false;
  return ifNoneMatch == '*' ||
      ifNoneMatch.split(',').map((tag) => tag.trim()).contains(etag);
}
```

</details>

To samo dotyczy każdego middleware, które czyta treść odpowiedzi: kompresji, logowania treści, podpisywania. Przy strumieniach trzeba je wyłączyć albo przerobić na przetwarzanie strumieniowe.

Trasa trafia do chronionego routera, więc działają przed nią `requireUser`, CORS, limity i logi:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'live/live_handler.dart';
+import 'live/sse_routes.dart';
 import 'openapi.dart';
@@ buildHandler(...) @@
   addAttachmentRoutes(protected, repository, attachments);
+  addSseRoutes(protected, repository, live);
   addSessionRoutes(
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (128 linii)</summary>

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
import 'live/hub.dart';
import 'live/live_handler.dart';
import 'live/sse_routes.dart';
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
  required LiveHub live,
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
  addTaskRoutes(
    protected,
    repository,
    onTaskDeleted: attachments.deleteAll,
    onTaskChanged: (projectId, change, taskId, task) =>
        live.publish(projectId, change, taskId, task: task),
  );
  addAttachmentRoutes(protected, repository, attachments);
  addSseRoutes(protected, repository, live);
  addSessionRoutes(
    protected,
    sessions,
    onSessionsRevoked: (userId, sessionId) => sessionId == null
        ? live.closeUser(userId)
        : live.closeSession(sessionId),
  );

  // Trasy publiczne, a pod nimi (mount '/') chronione za requireUser.
  final api = Router()
    ..methods('/info', {'GET': _info})
    ..methods('/live', {'GET': liveHandler(live, allowedOrigins: corsOrigins)})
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

## 5. Testy serwera

Testy, jak w module 5.3, uruchamiają prawdziwy serwer na wolnym porcie. Strumień czytają linia po linii, a funkcja pomocnicza `nextEvent` zbiera linie do najbliższej pustej, czyli jedno zdarzenie SSE. Wszystkie czekania mają limit czasu, bo błąd w strumieniu objawia się zwykle tym, że nic nie przychodzi.

| Test | Sprawdza |
|------|----------|
| zdarzenia: odtworzenie od `Last-Event-ID`, potem na żywo | `watch` z `since`, format `id:`/`event:`/`data:` |
| rozłączenie klienta usuwa go z centrum | sprzątanie w `onCancel` |
| wylogowanie kończy strumień | `closeSession` działa też dla odbiorców SSE |
| cudzy projekt: `404`, zły `Last-Event-ID`: `400` | `requireProjectRole` i `_since` |

```dart nocheck
// Plik: packages/taskboard_server/test/sse_test.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  late Database db;
  late SessionService sessions;
  late LiveHub hub;
  late HttpServer server;
  late String ala, olek;
  final client = HttpClient();

  Future<HttpClientResponse> send(
    String token,
    String method,
    String path, {
    Object? body,
    Map<String, String> headers = const {},
  }) async {
    final request = await client.openUrl(
      method,
      Uri.parse('http://localhost:${server.port}$path'),
    );
    request.headers.set('authorization', 'Bearer $token');
    headers.forEach(request.headers.set);
    if (body != null) {
      request.headers.contentType = ContentType.json;
      request.write(jsonEncode(body));
    }
    return request.close();
  }

  Future<void> rest(String token, String method, String path, [Object? body]) =>
      send(token, method, path, body: body).then((r) => r.drain<void>());

  /// Linie strumienia SSE, czytane po kolei.
  Future<StreamIterator<String>> events(
    String token, {
    String? lastEventId,
  }) async {
    final response = await send(
      token,
      'GET',
      '/api/projects/1/events',
      headers: {'last-event-id': ?lastEventId},
    );
    expect(response.statusCode, 200);
    expect(response.headers.contentType?.mimeType, 'text/event-stream');
    return StreamIterator(
      response.transform(utf8.decoder).transform(const LineSplitter()),
    );
  }

  /// Linie do najbliższej pustej (jedno zdarzenie); `null`: koniec strumienia.
  Future<List<String>?> nextEvent(StreamIterator<String> lines) async {
    final event = <String>[];
    while (await lines.moveNext().timeout(const Duration(seconds: 2))) {
      if (lines.current.isEmpty) return event;
      event.add(lines.current);
    }
    return null;
  }

  setUp(() async {
    db = testDatabase();
    sessions = testSessions(db);
    final repo = testRepository(db);
    hub = LiveHub(repo, sessions, EventLog(db));
    server = await shelf_io.serve(
      testHandler(db: db, repository: repo, sessions: sessions, live: hub),
      'localhost',
      0,
    );
    ala = await loginAs(db, sessions, email: 'ala@example.com');
    olek = await loginAs(db, sessions, email: 'olek@example.com');
    await rest(ala, 'POST', '/api/projects', {'name': 'Dom'});
    await rest(ala, 'POST', '/api/projects/1/tasks', {'title': 'Mleko'});
  });
  tearDown(() => server.close(force: true));

  test('zdarzenia: odtworzenie od Last-Event-ID, potem na żywo', () async {
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': true}); // seq 2
    final lines = await events(ala, lastEventId: '1');
    expect(await nextEvent(lines), ['retry: 3000']);

    final replayed = await nextEvent(lines);
    expect(replayed!.take(2), ['id: 2', 'event: taskChanged']);
    final data = jsonDecode(replayed[2].substring('data: '.length));
    expect(data, containsPair('change', 'updated'));

    await rest(ala, 'POST', '/api/projects/1/tasks', {'title': 'Chleb'});
    expect((await nextEvent(lines))!.first, 'id: 3');
    await lines.cancel();
  });

  test('rozłączenie klienta usuwa go z centrum', () async {
    final lines = await events(ala);
    await nextEvent(lines);
    expect(hub.connectionCount, 1);
    await lines.cancel(); // zamyka połączenie
    await Future<void>.delayed(const Duration(milliseconds: 100));
    expect(hub.connectionCount, 1); // serwer jeszcze nie wie
    // Dowie się przy najbliższym zapisie: zdarzeniu albo heartbeacie.
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': true});
    await Future<void>.delayed(const Duration(milliseconds: 100));
    expect(hub.connectionCount, 0);
  });

  test('wylogowanie kończy strumień', () async {
    final lines = await events(ala);
    await nextEvent(lines);
    await rest(ala, 'POST', '/api/auth/logout');
    expect(await nextEvent(lines), isNull);
    expect(hub.connectionCount, 0);
  });

  test('cudzy projekt: 404, zły Last-Event-ID: 400', () async {
    final foreign = await send(olek, 'GET', '/api/projects/1/events');
    expect(foreign.statusCode, 404);
    await foreign.drain<void>();
    final bad = await send(
      ala,
      'GET',
      '/api/projects/1/events',
      headers: {'last-event-id': 'abc'},
    );
    expect(bad.statusCode, 400);
    await bad.drain<void>();
    expect(hub.connectionCount, 0);
  });
}
```

Test „rozłączenie klienta usuwa go z centrum” pokazuje zachowanie z sekcji 4: po rozłączeniu klienta centrum nadal liczy jedno połączenie. Dopiero zapis kolejnego zdarzenia ujawnia zamknięte gniazdo. W produkcji robi to heartbeat.

Czy test z pułapki ETag coś sprawdza? Po usunięciu warunku `text/event-stream` z `conditionalGet`:

```
00:30 +0 -1: zdarzenia: odtworzenie od Last-Event-ID, potem na żywo [E]
01:00 +0 -2: rozłączenie klienta usuwa go z centrum [E]
```

Testy kończą się po 30 sekundach limitem czasu: odpowiedź nigdy nie dotarła.

```
00:06 +180: All tests passed!
```

## 6. Sprawdzenie curlem

SSE to zwykłe HTTP, więc wystarczy curl. Opcja `-N` wyłącza buforowanie wyjścia curla. Bez niej zdarzenia pojawiałyby się z opóźnieniem. Token dostępu można wziąć z pliku sesji CLI:

```bash
TOKEN=$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.taskboard_session.json')))['accessToken'])")
curl -N -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/projects/1/events
# w drugim terminalu:
dart run taskboard_client task-title 3 'Ser żółty'
```

```
retry: 3000

id: 5
event: taskChanged
data: {"type":"taskChanged","seq":5,"projectId":1,"change":"updated","taskId":3,"task":{"id":3,"projectId":1,"title":"Ser żółty","done":false,"due":null,"version":2,"updatedAt":"2026-12-03T21:44:01.702550Z"}}

```

Wznowienie od zdarzenia 3, z nagłówkami odpowiedzi (`-i`):

```bash
curl -N -i -H "Authorization: Bearer $TOKEN" -H 'Last-Event-ID: 3' \
  http://localhost:8080/api/projects/1/events
```

```
HTTP/1.1 200 OK
cache-control: no-store
date: Thu, 03 Dec 2026 21:44:02 GMT
transfer-encoding: chunked
vary: origin
referrer-policy: no-referrer
server-timing: app;dur=3.6
x-frame-options: SAMEORIGIN
content-type: text/event-stream; charset=utf-8
x-xss-protection: 0
x-content-type-options: nosniff
x-request-id: 6f9afd9a5dcb79facfc9ae523b122cb3

retry: 3000

id: 4
event: taskChanged
data: {"type":"taskChanged","seq":4,"projectId":1,"change":"created","taskId":3,"task":{"id":3,"projectId":1,"title":"Ser","done":false,"due":null,"version":1,"updatedAt":"2026-12-03T21:43:52.479986Z"}}

id: 5
event: taskChanged
data: {"type":"taskChanged","seq":5,"projectId":1,"change":"updated","taskId":3,"task":{"id":3,"projectId":1,"title":"Ser żółty","done":false,"due":null,"version":2,"updatedAt":"2026-12-03T21:44:01.702550Z"}}

```

Brak `content-length` i `transfer-encoding: chunked`: serwer nie zna długości odpowiedzi, bo ta się nie kończy. Wszystkie nagłówki bezpieczeństwa z modułu 4.6 są na miejscu, bo to zwykła odpowiedź shelf. Bez tokenu dostajemy `401`, jak przy każdym chronionym endpoincie.

## 7. Klient w Darcie

Parser SSE jest krótki, ale ma swoje subtelności. Porcje danych z sieci nie pokrywają się z liniami ani nawet ze znakami UTF-8. `utf8.decoder` i `LineSplitter` jako transformatory strumienia składają je poprawnie.

Funkcja `parseSse` zamienia strumień bajtów na rekordy `(id, event, data)`. Zbiera pola do pustej linii, pomija komentarze (więc heartbeat nie dociera do aplikacji) i łączy kilka linii `data`. `id` nie jest zerowane po zdarzeniu: zgodnie ze specyfikacją to „ostatnie znane id”, które klient wyśle przy wznowieniu.

```dart nocheck
// Plik: packages/taskboard_client/lib/src/sse.dart
import 'dart:async';
import 'dart:convert';

/// Jedno zdarzenie Server-Sent Events.
typedef SseEvent = ({String? id, String event, String data});

/// Zamienia strumień bajtów odpowiedzi `text/event-stream` na zdarzenia,
/// według specyfikacji HTML: linie `pole: wartość`, pusta linia kończy
/// zdarzenie, linie od `:` to komentarze (np. heartbeat).
Stream<SseEvent> parseSse(Stream<List<int>> bytes) async* {
  String? id;
  var event = 'message';
  final data = <String>[];
  await for (final line
      in bytes.transform(utf8.decoder).transform(const LineSplitter())) {
    if (line.isEmpty) {
      if (data.isNotEmpty) {
        yield (id: id, event: event, data: data.join('\n'));
      }
      event = 'message';
      data.clear();
      continue;
    }
    if (line.startsWith(':')) continue;
    final colon = line.indexOf(':');
    final field = colon == -1 ? line : line.substring(0, colon);
    var value = colon == -1 ? '' : line.substring(colon + 1);
    if (value.startsWith(' ')) value = value.substring(1);
    switch (field) {
      case 'id':
        id = value; // zostaje do następnej zmiany: to „ostatnie id”
      case 'event':
        event = value;
      case 'data':
        data.add(value);
    }
  }
}
```

Test parsera nie potrzebuje serwera: podaje gotowy tekst jako strumień bajtów.

```dart nocheck
// Plik: packages/taskboard_client/test/sse_test.dart
import 'dart:convert';

import 'package:taskboard_client/src/sse.dart';
import 'package:test/test.dart';

void main() {
  test(
    'parseSse: pola, komentarze, wiele linii data, podział na porcje',
    () async {
      const text =
          'retry: 3000\n\n'
          ': ping\n\n'
          'id: 7\nevent: taskChanged\ndata: {"tytuł":"Żółty ser"}\n\n'
          'data: linia 1\ndata: linia 2\n\n';
      // Porcje po 5 bajtów: linie i znaki UTF-8 bywają przecięte w połowie.
      final bytes = utf8.encode(text);
      final chunks = [
        for (var i = 0; i < bytes.length; i += 5)
          bytes.sublist(i, i + 5 > bytes.length ? bytes.length : i + 5),
      ];
      final events = await parseSse(Stream.fromIterable(chunks)).toList();
      expect(events, [
        (id: '7', event: 'taskChanged', data: '{"tytuł":"Żółty ser"}'),
        (id: '7', event: 'message', data: 'linia 1\nlinia 2'),
      ]);
    },
  );
}
```

Test dzieli tekst na porcje po 5 bajtów, więc „ł” i „Ż” (po 2 bajty w UTF-8) wypadają czasem na granicy porcji. Gdyby każdą porcję dekodować osobno (`utf8.decode(chunk)`), test by to wychwycił.

```
00:00 +1: All tests passed!
```

Polecenie `events` w CLI wysyła żądanie przez `http.Client.send`, który zwraca `StreamedResponse`. Treść przychodzi wtedy jako strumień, zamiast czekać na całość jak `client.get`:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
 import 'package:taskboard_client/src/live.dart';
+import 'package:taskboard_client/src/sse.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
@@ … @@
-  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)''';
+  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)
+  events <projekt> [--since=N] to samo przez Server-Sent Events''';
@@ … @@
     ..addOption('version')
+    ..addOption('since')
@@ … @@
       await sigint.cancel();
+    case ['events', final id]:
+      final projectId = int.parse(id);
+      await api.listTasks(projectId); // dostęp + ewentualne odświeżenie
+      final tokens = await api.tokens.read();
+      final client = httpClient(args.option('ca'));
+      final request = http.Request(
+        'GET',
+        api.baseUrl.resolve('/api/projects/$projectId/events'),
+      )..headers['authorization'] = 'Bearer ${tokens!.accessToken}';
+      if (args.option('since') case final since?) {
+        request.headers['last-event-id'] = since;
+      }
+      final response = await client.send(request);
+      if (response.statusCode != 200) {
+        stderr.writeln('Błąd: HTTP ${response.statusCode}');
+        return 1;
+      }
+      print('Obserwuję projekt $projectId przez SSE');
+      await for (final event in parseSse(response.stream)) {
+        final message = ServerMessage.fromJson(jsonDecode(event.data));
+        if (message case TaskChanged(
+          :final seq,
+          :final change,
+          :final taskId,
+        )) {
+          print('#$seq ${change.name} zadanie $taskId');
+        } else {
+          print('${event.event}: ${event.data}');
+        }
+      }
+      client.close();
```

Żądanie idzie z pominięciem `TaskboardApi`, więc nagłówek `Authorization` trzeba ustawić ręcznie. Wcześniejsze `api.listTasks` służy temu samemu co w `watch` z modułu 5.3: sprawdza dostęp i w razie potrzeby odświeża token, zanim go odczytamy. Opcja `--since` trafia do nagłówka `Last-Event-ID`, tego samego, który przeglądarka wysyła po zerwaniu połączenia. To polecenie nie łączy się ponownie: po zakończeniu strumienia (np. wylogowanie) po prostu się kończy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (372 linii)</summary>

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
import 'package:taskboard_client/src/sse.dart';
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
  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi
  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)
  events <projekt> [--since=N] to samo przez Server-Sent Events''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
    ..addOption('since')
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
    case ['watch', final id]:
      final projectId = int.parse(id);
      final watcher = LiveWatcher(
        api,
        projectId,
        connect: (uri) => connectLive(uri, caFile: args.option('ca')),
      );
      // Ctrl+C: zamykamy połączenie porządnie, kodem 1000.
      final sigint = ProcessSignal.sigint.watch().listen((_) => watcher.stop());
      await for (final update in watcher.updates) {
        switch (update) {
          case LiveConnected(:final lastSeq):
            print(
              'Obserwuję projekt $projectId (ostatnie zdarzenie: $lastSeq)',
            );
          case LiveTaskChanged(
            event: TaskChanged(
              :final seq,
              :final change,
              :final taskId,
              :final task,
            ),
          ):
            print(
              '#$seq ${change.name} zadanie $taskId'
              '${task == null ? '' : ': ${task.title} [${task.done ? 'x' : ' '}]'}',
            );
          case LiveResyncNeeded():
            print('Za dużo zaległości: pobieram zadania od nowa');
            final page = await api.listTasks(projectId);
            page.items.forEach(printTask);
          case LiveDisconnected(:final retryIn):
            print('Rozłączono; ponowna próba za ${retryIn.inMilliseconds} ms');
          case LiveSessionEnded():
            print('Sesja wygasła: zaloguj się ponownie');
            await sigint.cancel();
            return 1;
        }
      }
      await sigint.cancel();
    case ['events', final id]:
      final projectId = int.parse(id);
      await api.listTasks(projectId); // dostęp + ewentualne odświeżenie
      final tokens = await api.tokens.read();
      final client = httpClient(args.option('ca'));
      final request = http.Request(
        'GET',
        api.baseUrl.resolve('/api/projects/$projectId/events'),
      )..headers['authorization'] = 'Bearer ${tokens!.accessToken}';
      if (args.option('since') case final since?) {
        request.headers['last-event-id'] = since;
      }
      final response = await client.send(request);
      if (response.statusCode != 200) {
        stderr.writeln('Błąd: HTTP ${response.statusCode}');
        return 1;
      }
      print('Obserwuję projekt $projectId przez SSE');
      await for (final event in parseSse(response.stream)) {
        final message = ServerMessage.fromJson(jsonDecode(event.data));
        if (message case TaskChanged(
          :final seq,
          :final change,
          :final taskId,
        )) {
          print('#$seq ${change.name} zadanie $taskId');
        } else {
          print('${event.event}: ${event.data}');
        }
      }
      client.close();
    case ['live-ping', ...final rest]:
      final count = rest.isEmpty ? 3 : int.parse(rest.single);
      final socket = connectLive(
        liveUri(Uri.parse(args.option('server')!)),
        caFile: args.option('ca'),
      );
      final messages = StreamIterator(
        socket.stream.map(
          (m) => ServerMessage.fromJson(jsonDecode(m as String)),
        ),
      );
      await messages.moveNext();
      print('Połączono: ${messages.current.toJson()}');
      for (var id = 1; id <= count; id++) {
        final stopwatch = Stopwatch()..start();
        socket.sink.add(jsonEncode(Ping(id).toJson()));
        await messages.moveNext();
        if (messages.current case Pong(id: final pongId)) {
          print('pong $pongId: ${stopwatch.elapsedMicroseconds} µs');
        }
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

```bash
dart run taskboard_client events 1 --since=3
# w drugim terminalu:
dart run taskboard_client task-done 3
```

```
Obserwuję projekt 1 przez SSE
#4 created zadanie 3
#5 updated zadanie 3
#6 updated zadanie 3
```

Zdarzenia 4 i 5 pochodzą z odtworzenia, a 6 przyszło na żywo.

> **We Flutterze:** w aplikacji mobilnej i desktopowej SSE czyta się tak samo jak w CLI (`http.Client.send` + `parseSse`). W przeglądarce standardowe `EventSource` nie pozwala ustawić nagłówka `Authorization`. Typowe obejścia to sesja w ciasteczku (z ochroną CSRF) albo krótko żyjący, jednorazowy token w adresie, wydawany specjalnie do otwarcia strumienia. Dla Flutter Web prościej zostać przy WebSocketcie z modułu 5.3.

> **W produkcji:** przeglądarki pozwalają na kilka (zwykle 6) równoczesnych połączeń HTTP/1.1 do jednej domeny. Każda karta z otwartym strumieniem SSE zajmuje jedno. Przy HTTP/2, który proxy przed serwerem zwykle obsługuje (moduł 8.3), problem znika, bo wszystkie strumienie dzielą jedno połączenie.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Czym jest SSE | zwykłe `GET`, odpowiedź `text/event-stream`, która się nie kończy | Tylko serwer → klient. Klient pisze przez REST. |
| Format | `id:`, `event:`, `data:`, pusta linia kończy zdarzenie | `data` w jednej linii: `jsonEncode` tego pilnuje. |
| Uwierzytelnianie | nagłówek `Authorization`, jak w REST | Przeglądarkowe `EventSource` nie ustawia nagłówków. |
| Wznowienie | `Last-Event-ID` (albo `?since=`) → odtworzenie z dziennika | `id:` tylko przy zdarzeniach z numerem. |
| Buforowanie | `context: {'shelf.io.buffer_output': false}` | Inaczej zdarzenia czekają w buforze. |
| Heartbeat | komentarz `: ping` co 15 s | Serwer wykrywa rozłączenie dopiero przy zapisie. |
| ETag | middleware pomija `text/event-stream` | Liczenie skrótu z całej treści zawiesza strumień na zawsze. |
| Rozłączenie | shelf anuluje strumień odpowiedzi → `onCancel` | Bez sprzątania centrum rozsyła do martwych odbiorców. |

## Podsumowanie

- SSE to zwykłe `GET` z odpowiedzią `text/event-stream`, która się nie kończy. Wystarcza, gdy klient tylko słucha.
- Uwierzytelnianie, CORS, limity i logi działają jak w REST, bo to zwykłe żądanie HTTP.
- `id:` z numerem `seq` i nagłówek `Last-Event-ID` dają wznawianie tym samym dziennikiem co `since` w WebSocketcie.
- Strumień w shelf wymaga wyłączenia buforowania, heartbeatu (serwer wykrywa rozłączenie dopiero przy zapisie) i sprzątania w `onCancel`.
- Middleware czytające całą treść odpowiedzi (ETag, kompresja) musi pomijać strumienie.

---

## Ćwiczenia

### Ćwiczenie 1: Co zobaczy klient? (Przewidź wynik)

Serwer wysyła taki strumień:

```
: witaj

data: pierwsza
data: druga

event: taskChanged
id: 10
data: {"seq":10}

id: 11
data:

event: ping

data: koniec
```

Jakie zdarzenia (`id`, `event`, `data`) zwróci `parseSse`, jeśli połączenie zamknie się po ostatniej linii?

<details><summary>Odpowiedź</summary>

1. `(id: null, event: message, data: "pierwsza\ndruga")`. Komentarz `: witaj` jest pomijany.
2. `(id: "10", event: taskChanged, data: '{"seq":10}')`.
3. `(id: "11", event: message, data: "")`. Linia `data:` z pustą wartością dodaje pustą linię, więc zdarzenie **jest** wysyłane. Lista `data` nie jest pusta, zawiera jeden pusty napis.
4. Blok `event: ping` nie ma `data`, więc żadne zdarzenie nie powstaje (tak mówi też specyfikacja HTML).
5. `data: koniec` bez kończącej pustej linii: zdarzenie nie jest wysyłane. Niedokończone zdarzenie na końcu strumienia przepada.

</details>

### Ćwiczenie 2: Strumień, który nie działa (Znajdź błąd)

```dart nocheck
router.get('/projects/<id>/events', (Request request, String id) async {
  final projectId = int.parse(id);
  final messages = hub.watch(request.requiredUser, projectId);
  return Response.ok(
    messages.map((m) => 'data: ${jsonEncode(m.toJson())}\n'),
    headers: {'content-type': 'text/event-stream'},
  );
});
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Brak sprawdzenia roli:** każdy zalogowany obserwuje dowolny projekt (IDOR).
2. **Treść to `Stream<String>`:** `Response` przyjmuje `Stream<List<int>>`, więc trzeba zakodować tekst przez `utf8.encode`.
3. **Brak pustej linii po zdarzeniu:** `\n` zamiast `\n\n`, więc klient nigdy nie dostanie żadnego zdarzenia, bo czeka na koniec bieżącego.
4. **Brak `id:`:** wznowienie od `Last-Event-ID` nie zadziała, a trasa i tak go nie czyta.
5. **Brak `shelf.io.buffer_output: false`:** zdarzenia mogą czekać w buforze.
6. **Brak heartbeatu:** martwe połączenia w cichym projekcie wiszą w centrum bez końca.
7. **Nie widać, czy ETag/kompresja nie czytają całej odpowiedzi:** jeśli tak, strumień zawiśnie.

</details>

### Ćwiczenie 3: Postęp długiej operacji (Zadanie)

Dodaj endpoint `POST /projects/{id}/export`, który zwraca `202 Accepted` z adresem zadania eksportu, oraz `GET /exports/{jobId}/events`, który przez SSE wysyła postęp (`event: progress`, `data: {"percent": 40}`) i na końcu `event: done` z adresem pliku. Co powinno się stać, gdy klient połączy się już po zakończeniu eksportu?

<details><summary>Propozycja rozwiązania</summary>

- Zadanie eksportu trzyma stan (`percent`, `done`, `fileUrl`) w pamięci albo w tabeli. Każda zmiana trafia do `StreamController.broadcast` danego zadania.
- Trasa SSE najpierw wysyła **bieżący** stan, potem kolejne zmiany. Klient, który połączy się po zakończeniu, dostaje od razu `done` i serwer zamyka strumień (`out.close()`).
- Zamknięcie strumienia przez serwer przeglądarka uzna za zerwanie i połączy się ponownie po `retry`. Aby tego uniknąć, po `done` klient sam zamyka `EventSource`. Można też odpowiadać `204` na ponowne połączenie do zakończonego zadania, bo `EventSource` przestaje próbować po odpowiedzi innej niż `200`.
- Uprawnienia: zadanie eksportu należy do użytkownika (albo projektu), więc trasa sprawdza je jak każda inna.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Ponowne łączenie i nadrabianie](04-nadrabianie.md) · **Następny moduł:** [Wersjonowanie API i wymuszanie aktualizacji](../06-apps/01-wersjonowanie.md) · [Spis treści](../README.md)
