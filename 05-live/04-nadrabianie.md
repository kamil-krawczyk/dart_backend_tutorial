---
id: "5.4"
title: "Ponowne łączenie i nadrabianie"
difficulty: "advanced"
section: "05-live"
prerequisites:
  - "Rozgłaszanie i stan połączeń"
---

# 5.4 Ponowne łączenie i nadrabianie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Rozgłaszanie i stan połączeń](03-rozglaszanie.md)
- **Cele nauki:**
  1. Odtwarzać przegapione zdarzenia z dziennika na podstawie numeru `seq`, bez dziur i bez duplikatów
  2. Rozpoznawać sytuację, w której nadrobić się nie da, i prosić klienta o resynchronizację
  3. Łączyć się ponownie z wykładniczym odstępem i losowym rozrzutem (*backoff with jitter*)
  4. Odświeżać token, gdy kanał na żywo go odrzucił, i kończyć obserwację, gdy sesja wygasła
  5. Umieścić logikę ponownego łączenia we wspólnym pakiecie, gotowym dla CLI i Fluttera

---

## 1. Co się dzieje po zerwaniu połączenia?

Połączenie WebSocket z telefonu zrywa się często: wjazd do tunelu, przełączenie z Wi-Fi na sieć komórkową, uśpienie aplikacji, restart serwera przy wdrożeniu. Aplikacja z modułu 5.3 dowiedziałaby się o tym i… na tym koniec. Lista zadań na ekranie przestaje być aktualna, a użytkownik o tym nie wie.

Samo ponowne połączenie nie wystarczy. Zmiany, które zaszły w przerwie, już zostały rozesłane, a klienta wtedy nie było. Potrzebujemy dwóch rzeczy:

1. **Po stronie serwera:** sposobu, żeby klient zapytał „co się stało od zdarzenia nr N?”.
2. **Po stronie klienta:** pętli, która łączy się ponownie, nie zalewając serwera, i pamięta ostatni numer.

Dziennik `task_events` z modułu 5.3 został pomyślany właśnie pod to. Każde zdarzenie ma trwały, rosnący numer `seq`, a wiadomość `subscribe` od modułu 5.2 ma opcjonalne pole `since`.

> **Pułapka:** `seq` jest wspólny dla wszystkich projektów. Klient obserwujący projekt 1 może dostać zdarzenia 4, 7, 12, bo numery 5, 6, 8–11 należą do innych projektów. Przerwa w numeracji **nie** oznacza, że coś zginęło. Dlatego serwer nie może wykrywać dziur, porównując kolejne numery. Robi to inaczej (sekcja 3).

### Co zbudujemy

1. **Nadrabianie na serwerze** (sekcja 2): `LiveHub` obsługuje pole `since` i przed potwierdzeniem subskrypcji wysyła zdarzenia, które klient przegapił.
2. **Bezpiecznik** (sekcja 3): gdy zaległości jest za dużo albo część dziennika usunięto, serwer zamiast zdarzeń wysyła `resyncRequired`.
3. **Testy serwera** (sekcja 4), w tym symulowany restart serwera.
4. **Klienta, który sam wraca** (sekcje 5–6): `LiveWatcher` we wspólnym pakiecie łączy się ponownie z rosnącym odstępem, pamięta ostatni numer i odświeża token, gdy serwer go odrzuci.
5. **CLI na nowym obserwatorze** (sekcje 7–8) i sprawdzenie na prawdziwym restarcie serwera.

Docelowy przebieg po zerwaniu połączenia:

```mermaid
sequenceDiagram
    participant W as LiveWatcher (lastSeq 1)
    participant H as LiveHub
    Note over W,H: połączenie zerwane, np. restart serwera
    Note over W: LiveDisconnected,<br/>czekanie z backoffem
    W->>H: połączenie WebSocket
    H-->>W: welcome
    W->>H: authenticate { accessToken }
    H-->>W: authenticated
    W->>H: subscribe { projectId: 1, since: 1 }
    Note over H: odtworzenie z dziennika:<br/>zdarzenia projektu o seq większym niż 1
    H-->>W: taskChanged { seq: 2 }
    H-->>W: taskChanged { seq: 3 }
    H-->>W: subscribed { lastSeq: 3 }
    Note over W: LiveConnected, licznik prób od zera,<br/>dalej zdarzenia na żywo
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Nadrabianie po stronie serwera

Klient, który był połączony, pamięta numer ostatniego zdarzenia. Po ponownym połączeniu wysyła:

```json
{"type": "subscribe", "projectId": 1, "since": 3}
```

Serwer odpowiada zdarzeniami o numerach większych niż 3, a na końcu potwierdzeniem `subscribed` z aktualnym `lastSeq`. Klient bez `since` (pierwsze uruchomienie) dostaje tylko `subscribed`, a stan projektu pobiera przez REST.

Kluczowa jest kolejność operacji w gałęzi `Subscribe` centrum. Gałąź odczytuje teraz także pole `since` i, jeśli klient je podał, wywołuje `_catchUp` (omówione w sekcji 3), zanim wyśle `subscribed`:

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
-      case Subscribe(:final projectId):
+      case Subscribe(:final projectId, :final since):
         if (await _repo.roleFor(projectId, user!.userId) == null) {
           // Jak w REST: cudzy projekt wygląda jak nieistniejący.
           connection.send(LiveError('not_found', 'Nie ma projektu $projectId'));
           return;
         }
+        // Od tego miejsca do końca gałęzi nie ma `await`: nowe zdarzenie
+        // nie wejdzie między odtworzenie zaległych a dopisanie subskrypcji,
+        // więc nic nie zginie i nic nie przyjdzie dwa razy.
         connection.projects.add(projectId);
+        if (since case final since?) _catchUp(connection, projectId, since);
         connection.send(
           Subscribed(projectId, lastSeq: events.lastSeq(projectId)),
         );
```

`if (since case final since?)` to wzorzec *null-check*: warunek jest spełniony tylko dla niepustego `since`, a wewnątrz nowa zmienna `since` ma już typ `int`. Pełny plik zawiera też zmiany omawiane dalej: w `publish` (poniżej) oraz `_catchUp` i `closeAll` (sekcja 3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/hub.dart</code> (185 linii)</summary>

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

/// Jedno połączenie kanału na żywo i jego stan.
class _Connection {
  final WebSocketChannel socket;
  AuthUser? user;
  final projects = <int>{};
  Timer? authTimer;

  _Connection(this.socket);

  void send(ServerMessage message) =>
      socket.sink.add(jsonEncode(message.toJson()));

  void close(int code, String reason) {
    authTimer?.cancel();
    socket.sink.close(code, reason);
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
    final connection = _Connection(socket);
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

Dlaczego między `connection.projects.add(projectId)` a wysłaniem `subscribed` nie może być żadnego `await`? Dart jest jednowątkowy, ale `await` oddaje sterowanie pętli zdarzeń. Gdyby odczyt zaległości był asynchroniczny, mogłoby się zdarzyć:

| Kolejność | Skutek |
|-----------|--------|
| odczyt zaległości → *(await: przychodzi zmiana nr 5, połączenie nie jest jeszcze subskrybentem)* → dopisanie subskrypcji | zdarzenie 5 **zginęło** |
| dopisanie subskrypcji → *(await: zmiana nr 5 trafia do połączenia)* → odczyt zaległości (zawiera 5) | zdarzenie 5 przyszło **dwa razy**, w złej kolejności |

Pakiet `sqlite3` jest synchroniczny, więc `events.since(...)` wykonuje się w całości, zanim jakikolwiek inny kod dostanie sterowanie.

Jedyny `await` w tej gałęzi, sprawdzenie roli, jest **przed** dopisaniem subskrypcji, a w tym miejscu nie szkodzi: zdarzenia z tego czasu są już w dzienniku, więc odtworzenie je obejmie.

Druga strona tej samej umowy jest w `publish`. W module 5.3 pętla rozsyłająca sprawdzała `connection.projects.contains(projectId)` dopiero przy każdym połączeniu, a między kolejnymi połączeniami jest `await` (sprawdzenie roli). Klient, który w tym czasie zasubskrybował z `since`, dostawał zdarzenie w odtworzeniu, bo było już w dzienniku, a chwilę później drugi raz z pętli. Teraz `publish` wybiera odbiorców od razu po zapisie, przed pierwszym `await`. Kto zasubskrybuje później, dostanie zdarzenie tylko w odtworzeniu.

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
     final event = events.append(projectId, change, taskId, task: task);
-    for (final connection in [..._connections]) {
-      final user = connection.user;
-      if (user == null || !connection.projects.contains(projectId)) continue;
+    // Odbiorców wybieramy od razu po zapisie, przed pierwszym `await`.
+    // Kto zasubskrybuje później, dostanie to zdarzenie w odtworzeniu
+    // zaległości; gdyby trafił też tutaj, dostałby je dwa razy.
+    final recipients = [
+      for (final connection in _connections)
+        if (connection.projects.contains(projectId)) connection,
+    ];
+    for (final connection in recipients) {
+      final user = connection.user!; // subskrybuje tylko uwierzytelniony
       // Uprawnienia sprawdzamy przy KAŻDYM zdarzeniu: sesja mogła się
```

Lista `recipients` jest przy okazji kopią, więc zamykanie połączeń w pętli nie zmienia zbioru, po którym iterujemy (ten sam powód co `[..._connections]` w module 5.3). Wykrzyknik w `connection.user!` jest bezpieczny, bo do `projects` trafia tylko połączenie uwierzytelnione: gałąź `Subscribe() || Unsubscribe() when user == null` zamyka pozostałe.

> **W produkcji:** przy bazie sieciowej (PostgreSQL) zapytania są asynchroniczne i ta sztuczka nie działa. Typowe rozwiązanie: dopisać subskrypcję, buforować zdarzenia na żywo, odczytać zaległości, wysłać je, a z bufora wysłać tylko te o `seq` większym niż ostatnie odtworzone.

## 3. Kiedy nadrobić się nie da

Są dwie sytuacje, w których odtworzenie zaległości nie ma sensu:

1. **Zaległość jest za duża.** Telefon leżał tydzień w szufladzie, a w projekcie zaszło 20 000 zmian. Wysłanie ich po kolei trwałoby dłużej niż pobranie aktualnej listy zadań jednym żądaniem REST. Limit `maxCatchUp = 500` jest umowny.
2. **Część dziennika usunięto.** Dziennik nie może rosnąć bez końca. W module 8.3 dodamy zadanie, które usuwa stare zdarzenia. Jeśli klient zna `since = 3`, a najstarszy zachowany wpis projektu ma numer 10, nie wiadomo, czy zdarzenia 4–9 dotyczyły tego projektu.

W obu przypadkach serwer wysyła `resyncRequired`. Klient pobiera stan przez REST i od następnego `subscribed` jest znowu na bieżąco.

Oba warunki sprawdza nowa metoda `_catchUp`, wywoływana z gałęzi `Subscribe` (sekcja 2):

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
+  /// Najwięcej zaległych zdarzeń odtwarzanych przy subskrypcji. Przy
+  /// większej zaległości taniej pobrać stan projektu przez REST.
+  static const maxCatchUp = 500;
+
+  /// Wysyła zdarzenia o numerach większych niż [since] albo prośbę
+  /// o resynchronizację, gdy części z nich już nie ma w dzienniku.
+  void _catchUp(_Connection connection, int projectId, int since) {
+    final oldest = events.oldestSeq(projectId);
+    final missed = events.since(projectId, since, limit: maxCatchUp + 1);
+    // Zdarzenia sprzed `oldest` zostały usunięte (moduł 8.3): nie wiemy,
+    // co klient przegapił.
+    final pruned = oldest != null && since < oldest - 1;
+    if (pruned || missed.length > maxCatchUp) {
+      connection.send(ResyncRequired(projectId));
+      return;
+    }
+    missed.forEach(connection.send);
+  }
+
+  /// Zamyka wszystkie połączenia (np. przy wyłączaniu serwera, moduł 8.1).
+  void closeAll(int code, String reason) {
+    for (final connection in [..._connections]) {
+      connection.close(code, reason);
+    }
+  }
```

Metody `since` i `oldestSeq` dziennika czekały na ten moment od modułu 5.3. Limit `maxCatchUp + 1` to zwykła sztuczka: wystarczy odczytać o jedno zdarzenie więcej niż limit, żeby wiedzieć, że zaległość go przekracza, bez liczenia wszystkich wierszy.

Warunek `since < oldest - 1` zasługuje na komentarz. Jeśli klient zna zdarzenie 9, a najstarszy zachowany wpis to 10, nic nie zginęło. Jeśli zna 8, zdarzenie 9 mogło należeć do tego projektu i zostać usunięte. Wynik może być fałszywym alarmem, gdy 9 należało do innego projektu, ale fałszywy alarm kosztuje tylko jedno żądanie REST. Przeoczona zmiana kosztowałaby nieaktualne dane na ekranie.

> **Pułapka:** odwrotny błąd jest groźniejszy. Gdyby serwer w takiej sytuacji po prostu wysłał to, co ma (zdarzenia od 10), klient uznałby, że jest na bieżąco, i nigdy nie dowiedziałby się o zmianach 4–9.

`closeAll` zamyka wszystkie połączenia. W module 8.1 użyjemy jej przy wyłączaniu serwera; dziś przyda się w testach do symulowania restartu.

## 4. Testy serwera

Trzy nowe testy:

- **„po ponownym połączeniu nadrabia przegapione zdarzenia”:** `closeAll` zrywa połączenie, w przerwie zachodzą dwie zmiany, a klient z `since` dostaje obie, w kolejności, przed `subscribed`.
- **„usunięte zdarzenia: resync_required zamiast dziury”:** po usunięciu wpisów 1–2 klient znający tylko `seq` 1 dostaje `resyncRequired`. Klient znający 2 nie stracił niczego i dostaje zdarzenie 3.
- **„LiveWatcher łączy się ponownie i nadrabia zaległości”:** sprawdza klienta ze wspólnego pakietu (sekcja 6) z prawdziwym serwerem.

Żeby symulować restart serwera, testy muszą wywołać `closeAll`, więc centrum z `setUp` trafia do zmiennej widocznej w całym `main`. Poniżej ta zmiana i pierwszy z nowych testów. Pozostałe dwa są w pełnym pliku:

Plik `packages/taskboard_server/test/hub_test.dart`:

```diff
   late SessionService sessions;
+  late LiveHub hub;
   late HttpServer server;
@@ … @@
     final repo = testRepository(db);
-    final hub = LiveHub(
+    hub = LiveHub(
       repo,
@@ … @@
+  test('po ponownym połączeniu nadrabia przegapione zdarzenia', () async {
+    var watcher = await connect(token: ala);
+    watcher.send(const Subscribe(1));
+    final seen = (await watcher.next() as Subscribed).lastSeq;
+
+    hub.closeAll(CloseCodes.serverShutdown, 'Restart');
+    expect(await watcher.next(), isNull);
+    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});
+    await rest(olek, 'POST', '/api/projects/1/tasks', {'title': 'Chleb'});
+
+    watcher = await connect(token: ala);
+    watcher.send(Subscribe(1, since: seen));
+    final missed = [await watcher.next(), await watcher.next()];
+    expect(
+      [for (final e in missed.cast<TaskChanged>()) (e.seq, e.change)],
+      [(2, TaskChange.updated), (3, TaskChange.created)],
+    );
+    expect(
+      await watcher.next(),
+      isA<Subscribed>().having((s) => s.lastSeq, 'lastSeq', 3),
+    );
+    await watcher.close();
+  });
```

Test „usunięte zdarzenia” nie czeka na sprzątanie z modułu 8.3, tylko usuwa wiersze dziennika wprost zapytaniem `DELETE`. Test `LiveWatcher` czyta zdarzenia obserwatora przez `StreamIterator` z limitem czasu 3 s. Pierwsza ponowna próba następuje najwcześniej po 250 ms, więc zmiana Olka trafia w przerwę i musi przyjść w odtworzeniu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/hub_test.dart</code> (272 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/hub_test.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/live/live_handler.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import 'helpers.dart';

/// Klient kanału na żywo do testów: wiadomości czytane po kolei.
class LiveClient {
  final IOWebSocketChannel socket;
  final StreamIterator<ServerMessage> _messages;

  LiveClient(this.socket)
    : _messages = StreamIterator(
        socket.stream.map(
          (m) => ServerMessage.fromJson(jsonDecode(m as String)),
        ),
      );

  void send(ClientMessage message) =>
      socket.sink.add(jsonEncode(message.toJson()));

  /// Następna wiadomość albo `null`, gdy połączenie się zamknęło.
  Future<ServerMessage?> next() async =>
      await _messages.moveNext().timeout(const Duration(seconds: 2))
      ? _messages.current
      : null;

  Future<void> close() => socket.sink.close(CloseCodes.normal);
}

void main() {
  late Database db;
  late SessionService sessions;
  late LiveHub hub;
  late HttpServer server;
  late String ala, olek;

  Future<void> rest(
    String token,
    String method,
    String path, [
    Object? body,
  ]) async {
    final client = HttpClient();
    final request = await client.openUrl(
      method,
      Uri.parse('http://localhost:${server.port}$path'),
    );
    request.headers.set('authorization', 'Bearer $token');
    if (body != null) {
      request.headers.contentType = ContentType.json;
      request.write(jsonEncode(body));
    }
    await (await request.close()).drain<void>();
    client.close();
  }

  Future<LiveClient> connect({String? token, String? origin}) async {
    final client = LiveClient(
      IOWebSocketChannel.connect(
        'ws://localhost:${server.port}/api/live',
        headers: {'origin': ?origin},
      ),
    );
    expect(await client.next(), isA<Welcome>());
    if (token != null) {
      client.send(Authenticate(token));
      expect(await client.next(), isA<Authenticated>());
    }
    return client;
  }

  setUp(() async {
    db = testDatabase();
    sessions = testSessions(db);
    final repo = testRepository(db);
    hub = LiveHub(
      repo,
      sessions,
      EventLog(db),
      authTimeout: const Duration(milliseconds: 300),
    );
    server = await shelf_io.serve(
      testHandler(
        db: db,
        repository: repo,
        sessions: sessions,
        live: hub,
        corsOrigins: {'http://localhost:5000'},
      ),
      'localhost',
      0,
    );
    ala = await loginAs(db, sessions, email: 'ala@example.com');
    olek = await loginAs(db, sessions, email: 'olek@example.com');
    await rest(ala, 'POST', '/api/projects', {'name': 'Dom'});
    await rest(ala, 'POST', '/api/projects/1/members', {
      'email': 'olek@example.com',
      'role': 'editor',
    });
    await rest(ala, 'POST', '/api/projects/1/tasks', {'title': 'Mleko'});
  });
  tearDown(() => server.close(force: true));

  test('brak uwierzytelnienia w czasie: 4408', () async {
    final client = await connect();
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.authTimeout);
  });

  test('zły token: 4401', () async {
    final client = await connect();
    client.send(const Authenticate('śmieci'));
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
  });

  test('subskrypcja przed uwierzytelnieniem: 4401', () async {
    final client = await connect();
    client.send(const Subscribe(1));
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
  });

  test('zmiana przez REST trafia do subskrybentów projektu', () async {
    final watcher = await connect(token: ala);
    watcher.send(const Subscribe(1));
    final subscribed = await watcher.next() as Subscribed;
    expect(subscribed.lastSeq, 1); // utworzenie „Mleko” w setUp

    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});
    final event = await watcher.next() as TaskChanged;
    expect(event.change, TaskChange.updated);
    expect(event.seq, 2);
    expect(event.task?.done, isTrue);

    await rest(olek, 'DELETE', '/api/tasks/1');
    final deleted = await watcher.next() as TaskChanged;
    expect((deleted.change, deleted.task), (TaskChange.deleted, null));
    await watcher.close();
  });

  test('cudzy projekt: not_found', () async {
    final eve = await loginAs(db, sessions, email: 'ewa@example.com');
    final client = await connect(token: eve);
    client.send(const Subscribe(1));
    expect(
      await client.next(),
      isA<LiveError>().having((e) => e.code, 'code', 'not_found'),
    );
    await client.close();
  });

  test('wylogowanie zamyka połączenie tej sesji', () async {
    final client = await connect(token: ala);
    await rest(ala, 'POST', '/api/auth/logout');
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
    expect(client.socket.closeReason, 'Wylogowano');
  });

  test('usunięty z projektu przestaje dostawać zdarzenia', () async {
    final watcher = await connect(token: olek);
    watcher.send(const Subscribe(1));
    expect(await watcher.next(), isA<Subscribed>());
    await rest(ala, 'DELETE', '/api/projects/1/members/2');
    await rest(ala, 'PATCH', '/api/tasks/1', {'title': 'Ser'});
    watcher.send(const Ping(1));
    expect(await watcher.next(), isA<Pong>()); // a nie TaskChanged
    await watcher.close();
  });

  test('połączenie z obcego originu jest odrzucane', () async {
    final foreign = IOWebSocketChannel.connect(
      'ws://localhost:${server.port}/api/live',
      headers: {'origin': 'https://zla-strona.example'},
    );
    await expectLater(
      foreign.ready,
      throwsA(
        isA<WebSocketChannelException>().having(
          (e) => e.message,
          'message',
          contains('403'),
        ),
      ),
    );
    final allowed = await connect(origin: 'http://localhost:5000');
    await allowed.close();
  });
  test('po ponownym połączeniu nadrabia przegapione zdarzenia', () async {
    var watcher = await connect(token: ala);
    watcher.send(const Subscribe(1));
    final seen = (await watcher.next() as Subscribed).lastSeq;

    hub.closeAll(CloseCodes.serverShutdown, 'Restart');
    expect(await watcher.next(), isNull);
    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});
    await rest(olek, 'POST', '/api/projects/1/tasks', {'title': 'Chleb'});

    watcher = await connect(token: ala);
    watcher.send(Subscribe(1, since: seen));
    final missed = [await watcher.next(), await watcher.next()];
    expect(
      [for (final e in missed.cast<TaskChanged>()) (e.seq, e.change)],
      [(2, TaskChange.updated), (3, TaskChange.created)],
    );
    expect(
      await watcher.next(),
      isA<Subscribed>().having((s) => s.lastSeq, 'lastSeq', 3),
    );
    await watcher.close();
  });

  test('usunięte zdarzenia: resync_required zamiast dziury', () async {
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': true}); // seq 2
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': false}); // seq 3
    db.execute('DELETE FROM task_events WHERE seq <= 2');

    final watcher = await connect(token: ala);
    watcher.send(const Subscribe(1, since: 1)); // klient zna tylko seq 1
    expect(await watcher.next(), isA<ResyncRequired>());
    expect(await watcher.next(), isA<Subscribed>());

    watcher.send(const Subscribe(1, since: 2)); // tu niczego nie brakuje
    final event = await watcher.next() as TaskChanged;
    expect(event.seq, 3);
    await watcher.close();
  });

  test('LiveWatcher łączy się ponownie i nadrabia zaległości', () async {
    final api = TaskboardApi(
      Uri.parse('http://localhost:${server.port}'),
      tokens: MemoryTokenStore(),
    );
    await api.tokens.write(
      TokenPair(accessToken: ala, refreshToken: '-', expiresIn: 900),
    );
    final watcher = LiveWatcher(api, 1);
    final updates = StreamIterator(watcher.updates);
    Future<LiveUpdate> next() async {
      expect(
        await updates.moveNext().timeout(const Duration(seconds: 3)),
        isTrue,
      );
      return updates.current;
    }

    expect(await next(), isA<LiveConnected>());
    hub.closeAll(CloseCodes.serverShutdown, 'Restart');
    // Pierwsza próba najwcześniej za 250 ms: zmiana trafi w przerwę.
    expect(await next(), isA<LiveDisconnected>());
    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});

    final missed = await next() as LiveTaskChanged;
    expect(missed.event.seq, 2);
    expect(await next(), isA<LiveConnected>());
    expect(watcher.lastSeq, 2);
    await watcher.stop();
    api.close();
  });
}
```

</details>

Czy testy coś sprawdzają? Wystarczy zakomentować wywołanie `_catchUp` w centrum:

```
00:03 +8 -1: po ponownym połączeniu nadrabia przegapione zdarzenia [E]
00:03 +8 -2: usunięte zdarzenia: resync_required zamiast dziury [E]
00:03 +8 -3: LiveWatcher łączy się ponownie i nadrabia zaległości [E]
00:03 +8 -3: Some tests failed.
```

```
00:05 +176: All tests passed!
```

## 5. Ponowne łączenie: ile czekać?

Najprostsza pętla, „po rozłączeniu połącz się od razu”, jest niebezpieczna. Gdy serwer leży, każdy klient próbuje setki razy na sekundę: zużywa baterię telefonu i zasypuje serwer w chwili, gdy ten próbuje wstać.

Standardem jest **wykładniczy odstęp** (*exponential backoff*): 0,5 s, 1 s, 2 s, 4 s… aż do górnej granicy, u nas 30 s. To jednak nie wystarczy. Gdy serwer restartuje się przy wdrożeniu, wszystkie 10 000 połączonych telefonów traci połączenie **w tej samej chwili**. Z czystym backoffem wszystkie spróbują ponownie po dokładnie 0,5 s, potem po dokładnie 1 s… Serwer dostaje 10 000 połączeń naraz, kilka razy z rzędu. To tzw. *thundering herd*.

Rozwiązaniem jest **losowy rozrzut** (*jitter*): każdy klient czeka losowo od 50% do 100% wyliczonego odstępu. Te same 10 000 prób rozkłada się wtedy na całe okno czasu.

| Próba | Bez rozrzutu | Z rozrzutem 50–100% |
|-------|--------------|---------------------|
| 1 | 500 ms | 250–500 ms |
| 2 | 1 s | 0,5–1 s |
| 3 | 2 s | 1–2 s |
| 7 i dalej | 30 s | 15–30 s |

Licznik prób zerujemy dopiero po `subscribed`, a nie po samym otwarciu gniazda. Serwer, który przyjmuje połączenie i od razu je zamyka (np. przeciążony), inaczej powodowałby szybką pętlę połączeń.

## 6. Wspólny obserwator: `LiveWatcher`

Logika ponownego łączenia jest taka sama w CLI i w aplikacji Flutter, więc trafia do `taskboard_shared`. Pakiet nie może importować `dart:io` (zasada z modułu 0.3), dlatego łączy się przez `WebSocketChannel.connect` z pakietu `web_socket_channel`, które działa w VM i w przeglądarce. Funkcję `liveUri` przenosimy tu z CLI.

Plik `pubspec.yaml` pakietu dostaje więc zależność `web_socket_channel` (`http` jest w nim od modułu 2.3):

```yaml
# Plik: packages/taskboard_shared/pubspec.yaml
name: taskboard_shared
description: Kod wspólny dla serwera i klientów tablicy zadań.
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  http: ^1.6.0
  web_socket_channel: ^3.0.3

dev_dependencies:
  test: ^1.25.6
```

Biblioteka pakietu eksportuje nowy plik obserwatora:

```diff
 export 'src/auth.dart';
+export 'src/client/live_watcher.dart';
 export 'src/client/taskboard_api.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (19 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
export 'src/auth.dart';
export 'src/client/live_watcher.dart';
export 'src/client/taskboard_api.dart';
export 'src/live/messages.dart';
export 'src/models/attachment.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/task.dart';
export 'src/problem.dart';
export 'src/validation.dart';
```

</details>

`TaskboardApi` dostaje publiczną metodę do odświeżania tokenów. Korzysta z istniejącego mechanizmu „jedno odświeżanie naraz” z modułu 4.3:

```dart nocheck
  /// Odświeża tokeny (np. gdy kanał na żywo odrzucił token). `false`:
  /// sesja się skończyła, trzeba zalogować się ponownie.
  Future<bool> refreshSession() => _refreshTokens();
```

Sam obserwator ma około 170 linii. Składa się z trzech części: zdarzeń, które zgłasza aplikacji, pętli połączeń i wyliczania odstępu. Do tego `liveUri`, przeniesione z CLI bez zmian.

**Co widzi aplikacja.** Zamknięta hierarchia `LiveUpdate` ma pięć przypadków:

- `LiveConnected(lastSeq)`: połączono i nadrobiono zaległości, dane są aktualne,
- `LiveTaskChanged(event)`: zmiana zadania, na żywo albo z odtworzenia,
- `LiveResyncNeeded`: serwer przysłał `resyncRequired`, trzeba pobrać stan przez REST,
- `LiveDisconnected(retryIn)`: połączenie zerwane, następna próba za podany czas,
- `LiveSessionEnded`: sesja się skończyła, obserwator przestaje działać.

**Pętla połączeń.** Metoda `_run` działa, dopóki nikt nie wywoła `stop()`. Jeden obieg pętli to jedno połączenie. W środku jest ten sam `switch` po wiadomościach serwera, który w module 5.3 był w CLI, z dwiema różnicami: `subscribe` wysyła `since: lastSeq`, a każde zdarzenie aktualizuje `lastSeq`:

```dart nocheck
            case Authenticated():
              send(Subscribe(projectId, since: lastSeq));
            // Zdarzenie, które już znamy (np. z odtworzenia), pomijamy.
            case TaskChanged event when event.seq <= (lastSeq ?? 0):
              break;
            case TaskChanged event:
              lastSeq = event.seq;
              _updates.add(LiveTaskChanged(event));
```

Przy pierwszym połączeniu `lastSeq` jest `null` (chyba że aplikacja podała je w konstruktorze), więc `subscribe` idzie bez `since`, tak jak dotąd. Po każdym kolejnym połączeniu klient prosi o zaległości.

**Po rozłączeniu.** Gdy strumień się skończy albo połączenie w ogóle się nie uda (`WebSocketChannelException`), pętla decyduje, co dalej:

```dart nocheck
      if (_stopped) return;
      if (socket.closeCode == 4401 && !await _refreshSession()) {
        return _end(); // token odrzucony, a odświeżenie się nie udało
      }
      final delay = _backoff(attempt++);
      _updates.add(LiveDisconnected(delay));
      final retry = _retry = Completer<void>();
      _retryTimer = Timer(delay, retry.complete);
      await retry.future;
```

Czekanie odbywa się przez `Completer` zakończany przez `Timer`, a nie przez `Future.delayed`. Dzięki temu `stop()` może przerwać czekanie od razu: anuluje Timer i sam kończy `Completer`.

**Odświeżenie tokenu.** `api.refreshSession()` zwraca `false`, gdy serwer odrzucił token odświeżania, ale przy braku sieci rzuca wyjątek (`ClientException`, `TimeoutException`). Taki wyjątek wyszedłby poza metodę `_run`, na której wynik nikt nie czeka (`unawaited`), i obserwator przestałby działać bez żadnego zdarzenia dla aplikacji. Dlatego pętla woła małą metodę pomocniczą, która brak sieci traktuje jak zwykłe rozłączenie:

```dart nocheck
  Future<bool> _refreshSession() async {
    try {
      return await api.refreshSession();
    } on Exception {
      return true;
    }
  }
```

Po odstępie obserwator łączy się ponownie. Jeśli sieć wróciła, serwer znów odrzuci stary token (`4401`) i odświeżenie zostanie powtórzone.

**Odstęp.** `_backoff` liczy `initialBackoff · 2ⁿ`, przycina do `maxBackoff` i mnoży przez losowy współczynnik od 0,5 do 1, czyli dokładnie według tabeli z sekcji 5. `min(attempt, 16)` w wykładniku chroni przed bardzo dużymi liczbami po wielu nieudanych próbach. Wynik i tak zostaje przycięty do 30 s.

<details><summary>Pełny plik: <code>packages/taskboard_shared/lib/src/client/live_watcher.dart</code> (169 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/live_watcher.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:web_socket_channel/web_socket_channel.dart';

import '../live/messages.dart';
import 'taskboard_api.dart';

/// Adres kanału na żywo dla adresu serwera: http → ws, https → wss.
Uri liveUri(Uri server) => server
    .replace(scheme: server.scheme == 'https' ? 'wss' : 'ws')
    .resolve('/api/live');

/// Co obserwator projektu zgłasza aplikacji.
sealed class LiveUpdate {
  const LiveUpdate();
}

/// Połączono i nadrobiono zaległości: dane są aktualne.
final class LiveConnected extends LiveUpdate {
  final int lastSeq;
  const LiveConnected(this.lastSeq);
}

final class LiveTaskChanged extends LiveUpdate {
  final TaskChanged event;
  const LiveTaskChanged(this.event);
}

/// Zaległości są za duże albo usunięte: pobierz stan projektu przez REST.
final class LiveResyncNeeded extends LiveUpdate {
  const LiveResyncNeeded();
}

/// Połączenie zerwane; następna próba za [retryIn].
final class LiveDisconnected extends LiveUpdate {
  final Duration retryIn;
  const LiveDisconnected(this.retryIn);
}

/// Sesja się skończyła: obserwator przestaje działać, trzeba się zalogować.
final class LiveSessionEnded extends LiveUpdate {
  const LiveSessionEnded();
}

/// Obserwuje projekt na żywo: łączy się ponownie po zerwaniu połączenia
/// (z rosnącym, losowo rozrzuconym odstępem) i nadrabia przegapione
/// zdarzenia od ostatniego znanego numeru.
class LiveWatcher {
  final TaskboardApi api;
  final int projectId;
  final WebSocketChannel Function(Uri) _connect;
  final Duration initialBackoff;
  final Duration maxBackoff;
  final _random = Random();
  final _updates = StreamController<LiveUpdate>();

  /// Numer ostatniego zdarzenia, które dotarło do aplikacji.
  int? lastSeq;

  WebSocketChannel? _socket;
  var _stopped = false;
  Timer? _retryTimer;
  Completer<void>? _retry;

  LiveWatcher(
    this.api,
    this.projectId, {
    WebSocketChannel Function(Uri)? connect,
    this.initialBackoff = const Duration(milliseconds: 500),
    this.maxBackoff = const Duration(seconds: 30),
    this.lastSeq,
  }) : _connect = connect ?? WebSocketChannel.connect;

  /// Zdarzenia dla aplikacji. Obserwacja zaczyna się przy subskrypcji.
  Stream<LiveUpdate> get updates {
    if (!_updates.hasListener) unawaited(_run());
    return _updates.stream;
  }

  Future<void> stop() async {
    if (_stopped) return;
    _stopped = true;
    // Przerywamy czekanie na ponowną próbę: aktywny Timer nie pozwoliłby
    // programowi się zakończyć.
    _retryTimer?.cancel();
    if (_retry case final retry? when !retry.isCompleted) retry.complete();
    // Zamknięcie czeka na odpowiedź serwera, której może nie być.
    await _socket?.sink
        .close(1000)
        .timeout(const Duration(seconds: 1), onTimeout: () {});
    // Bez `await`: przyszłość z close() kończy się dopiero, gdy słuchacz
    // odbierze koniec strumienia, a wstrzymany słuchacz nie odbierze go nigdy.
    unawaited(_updates.close());
  }

  Future<void> _run() async {
    var attempt = 0;
    while (!_stopped) {
      final socket = _socket = _connect(liveUri(api.baseUrl));
      void send(ClientMessage m) => socket.sink.add(jsonEncode(m.toJson()));
      try {
        // Bez `await ready` błąd połączenia byłby nieobsłużonym wyjątkiem.
        await socket.ready;
        await for (final data in socket.stream) {
          switch (ServerMessage.fromJson(jsonDecode(data as String))) {
            case Welcome():
              final tokens = await api.tokens.read();
              if (tokens == null) return _end();
              send(Authenticate(tokens.accessToken));
            case Authenticated():
              send(Subscribe(projectId, since: lastSeq));
            // Zdarzenie, które już znamy (np. z odtworzenia), pomijamy.
            case TaskChanged event when event.seq <= (lastSeq ?? 0):
              break;
            case TaskChanged event:
              lastSeq = event.seq;
              _updates.add(LiveTaskChanged(event));
            case ResyncRequired():
              _updates.add(const LiveResyncNeeded());
            case Subscribed(lastSeq: final seq):
              attempt = 0; // udane połączenie zeruje odstęp
              lastSeq = seq;
              _updates.add(LiveConnected(seq));
            case Pong() || LiveError() || UnknownServerMessage():
              break;
          }
        }
      } on WebSocketChannelException {
        // nie udało się połączyć: spróbujemy ponownie
      }
      if (_stopped) return;
      if (socket.closeCode == 4401 && !await _refreshSession()) {
        return _end(); // token odrzucony, a odświeżenie się nie udało
      }
      final delay = _backoff(attempt++);
      _updates.add(LiveDisconnected(delay));
      final retry = _retry = Completer<void>();
      _retryTimer = Timer(delay, retry.complete);
      await retry.future;
    }
  }

  /// Odstęp rośnie dwukrotnie z każdą próbą, do [maxBackoff], z losowym
  /// rozrzutem 50–100%: po awarii serwera tysiące telefonów nie połączą
  /// się ponownie w tej samej milisekundzie.
  Duration _backoff(int attempt) {
    final base = initialBackoff * pow(2, min(attempt, 16));
    final capped = base > maxBackoff ? maxBackoff : base;
    return capped * (0.5 + _random.nextDouble() * 0.5);
  }

  /// `false`: sesja się skończyła. Błąd sieci przy odświeżaniu jej nie
  /// kończy: obserwator spróbuje ponownie po zwykłym odstępie.
  Future<bool> _refreshSession() async {
    try {
      return await api.refreshSession();
    } on Exception {
      return true;
    }
  }

  void _end() {
    _updates.add(const LiveSessionEnded());
    unawaited(stop());
  }
}
```

</details>

Najważniejsze decyzje:

- **Aplikacja dostaje `LiveUpdate`, nie surowe wiadomości protokołu.** Uwierzytelnianie, subskrypcja, pingi i numery `seq` to szczegóły, którymi ekran nie musi się zajmować. Zamknięta hierarchia (`sealed`) sprawia, że `switch` w aplikacji musi obsłużyć każdy przypadek.
- **Zdarzenie o numerze nie większym niż `lastSeq` jest pomijane.** Serwer nie powinien wysłać go dwa razy, ale sprawdzenie kosztuje jedno porównanie i chroni aplikację przed podwójnym zastosowaniem tej samej zmiany, np. gdyby błąd w serwerze albo ponowiona subskrypcja przysłały je jeszcze raz.
- **`lastSeq` jest publiczne i można je podać w konstruktorze.** Aplikacja, która zapisuje dane lokalnie (moduł 6.2), może zapisać też `lastSeq` i po ponownym uruchomieniu nadrobić zaległości zamiast pobierać wszystko.
- **`4401` przy uwierzytelnianiu** oznacza zwykle wygasły token dostępu, który żyje 15 minut. Obserwator odświeża tokeny i próbuje ponownie. Jeśli odświeżenie zawodzi, bo sesja została wylogowana albo wygasła, obserwator zgłasza `LiveSessionEnded` i kończy pracę.
- **`connect` można podmienić.** CLI podaje własną funkcję z certyfikatem CA (moduł 4.1), a test mógłby podać kanał w pamięci.

> **Pułapka:** dwie rzeczy w `stop()` wyszły dopiero w testach. Po pierwsze, `StreamController.close()` zwraca przyszłość, która kończy się, gdy słuchacz odbierze koniec strumienia. Test czyta zdarzenia przez `StreamIterator`, który między odczytami wstrzymuje subskrypcję, więc `await _updates.close()` czekał w nieskończoność. Po drugie, `Completer` ponownej próby mógł być już zakończony przez Timer, a drugie `complete()` rzuca `StateError`. Stąd `unawaited(...)` i warunek `!retry.isCompleted`.

> **Pułapka:** bez `await socket.ready` w bloku `try` nieudane połączenie (serwer leży) kończy program nieobsłużonym wyjątkiem `WebSocketChannelException`. Błąd jest zgłaszany przez przyszłość `ready`, a nie tylko przez strumień, a przyszłość z błędem, na którą nikt nie czeka, jest w Dart błędem nieobsłużonym.

> **We Flutterze:** obserwator żyje tyle co ekran projektu. Tworzy się go w `initState` i zatrzymuje w `dispose`. Warto też reagować na cykl życia aplikacji (`AppLifecycleListener`): po przejściu w tło zatrzymać obserwatora (system i tak zerwie połączenie), a po powrocie utworzyć nowego z zapamiętanym `lastSeq`. `LiveResyncNeeded` oznacza „odśwież listę z REST-a”, a `LiveDisconnected` to dobry moment, żeby pokazać dyskretny pasek „Łączenie…”.

## 7. Klient CLI

`watch` korzysta teraz z obserwatora, a w `lib/src/live.dart` zostaje tylko połączenie z własnym certyfikatem CA. `liveUri` przeniosło się do wspólnego pakietu, więc `connectLive` przyjmuje gotowy adres kanału, a nie adres serwera. W takim kształcie da się je podać obserwatorowi jako funkcję `connect`:

Plik `packages/taskboard_client/lib/src/live.dart`:

```diff
-/// Adres kanału na żywo dla adresu serwera: http → ws, https → wss.
-Uri liveUri(Uri server) => server
-    .replace(scheme: server.scheme == 'https' ? 'wss' : 'ws')
-    .resolve('/api/live');
-
-/// Połączenie WebSocket; z [caFile] ufa też certyfikatom tego CA.
-WebSocketChannel connectLive(Uri server, {String? caFile}) {
+/// Połączenie WebSocket pod adres [uri] (np. z `liveUri` ze wspólnego
+/// pakietu); z [caFile] ufa też certyfikatom tego CA.
+WebSocketChannel connectLive(Uri uri, {String? caFile}) {
@@ … @@
-  return IOWebSocketChannel.connect(liveUri(server), customClient: client);
+  return IOWebSocketChannel.connect(uri, customClient: client);
 }
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/lib/src/live.dart</code> (18 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/lib/src/live.dart
import 'dart:io';

import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Połączenie WebSocket pod adres [uri] (np. z `liveUri` ze wspólnego
/// pakietu); z [caFile] ufa też certyfikatom tego CA.
WebSocketChannel connectLive(Uri uri, {String? caFile}) {
  HttpClient? client;
  if (caFile != null) {
    client = HttpClient(
      context: SecurityContext(withTrustedRoots: true)
        ..setTrustedCertificates(caFile),
    );
  }
  return IOWebSocketChannel.connect(uri, customClient: client);
}
```

</details>

W poleceniu `watch` cała obsługa protokołu znika. Zostaje `switch` po zdarzeniach obserwatora, z jedną gałęzią na każdy przypadek `LiveUpdate`. Nie ma już też żądania REST przed połączeniem: token odświeża sam obserwator, gdy serwer go odrzuci. Polecenie `live-ping` korzysta teraz z `liveUri` ze wspólnego pakietu:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
     case ['watch', final id]:
       final projectId = int.parse(id);
-      // Zwykłe żądanie przed połączeniem: sprawdza dostęp i w razie
-      // potrzeby odświeża token (moduł 4.3).
-      await api.listMembers(projectId);
-      final tokens = await api.tokens.read();
-      final socket = connectLive(
-        Uri.parse(args.option('server')!),
-        caFile: args.option('ca'),
+      final watcher = LiveWatcher(
+        api,
+        projectId,
+        connect: (uri) => connectLive(uri, caFile: args.option('ca')),
       );
-      void send(ClientMessage m) => socket.sink.add(jsonEncode(m.toJson()));
-      await for (final data in socket.stream) {
-        switch (ServerMessage.fromJson(jsonDecode(data as String))) {
-          case Welcome():
-            send(Authenticate(tokens!.accessToken));
-          case Authenticated():
-            send(Subscribe(projectId));
-          case Subscribed(:final lastSeq):
+      // Ctrl+C: zamykamy połączenie porządnie, kodem 1000.
+      final sigint = ProcessSignal.sigint.watch().listen((_) => watcher.stop());
+      await for (final update in watcher.updates) {
+        switch (update) {
+          case LiveConnected(:final lastSeq):
             print(
               'Obserwuję projekt $projectId (ostatnie zdarzenie: $lastSeq)',
             );
-          case TaskChanged(
-            :final seq,
-            :final change,
-            :final taskId,
-            :final task,
+          case LiveTaskChanged(
+            event: TaskChanged(
+              :final seq,
+              :final change,
+              :final taskId,
+              :final task,
+            ),
           ):
             print(
               '#$seq ${change.name} zadanie $taskId'
               '${task == null ? '' : ': ${task.title} [${task.done ? 'x' : ' '}]'}',
             );
-          case LiveError(:final code, :final message):
-            print('Błąd: $code $message');
-          case Pong() || ResyncRequired() || UnknownServerMessage():
-            break;
+          case LiveResyncNeeded():
+            print('Za dużo zaległości: pobieram zadania od nowa');
+            final page = await api.listTasks(projectId);
+            page.items.forEach(printTask);
+          case LiveDisconnected(:final retryIn):
+            print('Rozłączono; ponowna próba za ${retryIn.inMilliseconds} ms');
+          case LiveSessionEnded():
+            print('Sesja wygasła: zaloguj się ponownie');
+            await sigint.cancel();
+            return 1;
         }
       }
-      print('Połączenie zamknięte: ${socket.closeCode} ${socket.closeReason}');
+      await sigint.cancel();
     case ['live-ping', ...final rest]:
       final count = rest.isEmpty ? 3 : int.parse(rest.single);
       final socket = connectLive(
-        Uri.parse(args.option('server')!),
+        liveUri(Uri.parse(args.option('server')!)),
         caFile: args.option('ca'),
```

Wzorzec `LiveTaskChanged(event: TaskChanged(...))` jest zagnieżdżony: jednym zapisem dopasowuje zdarzenie obserwatora i wyciąga pola z wiadomości w środku. `sigint.cancel()` przed wyjściem jest potrzebne z tego samego powodu co anulowanie Timera w `stop()`: aktywna subskrypcja sygnału nie pozwoliłaby programowi się zakończyć.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (338 linii)</summary>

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
  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi
  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)''';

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

Ctrl+C wywołuje `watcher.stop()`, który zamyka połączenie kodem `1000`, więc serwer widzi porządne rozłączenie, a nie zerwane gniazdo.

## 8. Sprawdzenie: restart serwera

Ala obserwuje projekt. W trakcie zatrzymujemy serwer (Ctrl+C w jego terminalu), uruchamiamy go ponownie, a Olek od razu zmienia zadania:

```bash
# terminal Ali
dart run taskboard_client watch 1
# terminal serwera: Ctrl+C, potem
dart run bin/server.dart
# terminal Olka, zaraz po starcie serwera
dart run taskboard_client task-done 1
dart run taskboard_client task-add 1 Chleb
# ...po chwili
dart run taskboard_client task-add 1 Ser
```

W terminalu Ali:

```
Obserwuję projekt 1 (ostatnie zdarzenie: 1)
Rozłączono; ponowna próba za 273 ms
Rozłączono; ponowna próba za 874 ms
Rozłączono; ponowna próba za 1411 ms
Rozłączono; ponowna próba za 3409 ms
#2 updated zadanie 1: Mleko [x]
#3 created zadanie 2: Chleb [ ]
Obserwuję projekt 1 (ostatnie zdarzenie: 3)
#4 created zadanie 3: Ser [ ]
```

Odstępy rosną (z rozrzutem, więc u ciebie liczby będą inne). Zmiany 2 i 3 zaszły, zanim obserwator zdążył się połączyć, i przyszły w odtworzeniu, **przed** komunikatem „Obserwuję”. Zmiana 4 przyszła już na żywo.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Co klient przegapił? | `subscribe` z `since` = ostatni znany `seq` | `seq` jest globalny: w projekcie numery mają przerwy. |
| Odtworzenie | zdarzenia `seq > since` przed `subscribed` | Bez `await` między odtworzeniem a dopisaniem subskrypcji. |
| Za dużo zaległości | `resyncRequired` powyżej 500 zdarzeń | Pobranie stanu przez REST jest wtedy tańsze. |
| Usunięty dziennik | `resyncRequired`, gdy `since` jest starszy niż najstarszy wpis | Inaczej klient nie zauważy dziury. |
| Odstęp między próbami | 0,5 s · 2ⁿ, najwyżej 30 s, losowo 50–100% | Bez rozrzutu wszyscy klienci uderzą w serwer naraz. |
| Odrzucony token (`4401`) | odświeżenie i ponowna próba; nieudane odświeżenie kończy obserwację | Wylogowanie też daje `4401`, ale odświeżenie wtedy zawodzi. |
| Udane połączenie | zeruje licznik prób | Liczy się `subscribed`, nie samo otwarcie gniazda. |
| `stop()` | anuluje Timer ponownej próby | Aktywny Timer nie pozwala programowi się zakończyć. |

## Podsumowanie

- Klient pamięta ostatni `seq` i wysyła go jako `since`. Serwer odtwarza zaległe zdarzenia przed `subscribed`.
- Odtworzenie i dopisanie subskrypcji dzieje się bez `await` pomiędzy, a `publish` wybiera odbiorców tuż po zapisie zdarzenia, więc nic nie ginie i nic się nie powtarza. Klient i tak pomija numery, które już zna.
- Przy zbyt dużej zaległości albo usuniętym dzienniku serwer wysyła `resyncRequired`, a klient pobiera stan przez REST.
- Ponowne łączenie: wykładniczy odstęp z górną granicą i losowym rozrzutem, zerowany dopiero po udanej subskrypcji.
- `LiveWatcher` we wspólnym pakiecie ukrywa protokół przed aplikacją, odświeża token po `4401` i kończy pracę, gdy sesja wygasła.

---

## Ćwiczenia

### Ćwiczenie 1: Co dostanie klient? (Przewidź wynik)

Dziennik zawiera zdarzenia o numerach: projekt 1 → 3, 5, 6, 9; projekt 2 → 4, 7, 8. Wpisy 1 i 2 (oba z projektu 1) usunięto. Co dostaje klient po wysłaniu kolejno:

1. `subscribe {projectId: 1}`
2. `subscribe {projectId: 1, since: 6}`
3. `subscribe {projectId: 1, since: 2}`
4. `subscribe {projectId: 1, since: 1}`
5. `subscribe {projectId: 2, since: 3}`

<details><summary>Odpowiedź</summary>

1. Bez `since`: tylko `subscribed` z `lastSeq: 9`.
2. `taskChanged` 9, potem `subscribed` 9. Przerwy 7–8 to zdarzenia projektu 2.
3. Najstarszy wpis projektu 1 to 3, a `2 < 3 - 1` jest fałszem: klient zna 2, więc nic nie zginęło. Dostaje 3, 5, 6, 9 i `subscribed` 9.
4. `1 < 3 - 1`: zdarzenie 2 usunięto, a mogło dotyczyć tego projektu (i dotyczyło). `resyncRequired`, potem `subscribed` 9.
5. Najstarszy wpis projektu 2 to 4, a `3 < 4 - 1` jest fałszem. Dostaje 4, 7, 8 i `subscribed` 8. Warunek patrzy tylko na dziennik tego projektu, więc usunięte wpisy projektu 1 nie mają tu znaczenia.

</details>

### Ćwiczenie 2: Prostsze ponowne łączenie (Znajdź błąd)

```dart nocheck
Future<void> watchForever(TaskboardApi api, int projectId) async {
  while (true) {
    final socket = WebSocketChannel.connect(liveUri(api.baseUrl));
    await for (final data in socket.stream) {
      switch (ServerMessage.fromJson(jsonDecode(data as String))) {
        case Welcome():
          final tokens = await api.tokens.read();
          socket.sink.add(jsonEncode(Authenticate(tokens!.accessToken).toJson()));
        case Authenticated():
          socket.sink.add(jsonEncode(Subscribe(projectId).toJson()));
        case TaskChanged event:
          show(event);
        case _:
          break;
      }
    }
    await Future<void>.delayed(const Duration(seconds: 1));
  }
}
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Brak `since`:** zmiany z czasu przerwy giną, a lista na ekranie po cichu przestaje być aktualna.
2. **Stały odstęp 1 s bez rozrzutu:** po restarcie serwera wszyscy klienci uderzają w niego co sekundę, równocześnie.
3. **Brak obsługi `4401`:** po 15 minutach token dostępu wygasa, serwer zamyka połączenie, a pętla w nieskończoność łączy się z tym samym, nieważnym tokenem. Po wylogowaniu dzieje się to samo.
4. **Brak `await socket.ready` w `try`:** przy leżącym serwerze program kończy się nieobsłużonym wyjątkiem.
5. **Brak obsługi `resyncRequired`** i brak sposobu na zatrzymanie pętli (`while (true)`).

</details>

### Ćwiczenie 3: Zapamiętany `lastSeq` (Zadanie)

Dodaj do CLI opcję `watch <projekt> --since=N` i zapisuj ostatni `seq` w pliku obok pliku sesji, np. `~/.taskboard_seq_<projekt>`. Ponowne uruchomienie `watch` po przerwie powinno wypisać zmiany, które zaszły, gdy CLI nie działało. Co wypisze pierwsze uruchomienie bez pliku?

<details><summary>Propozycja rozwiązania</summary>

- `LiveWatcher(api, projectId, lastSeq: zapisany, connect: ...)`. Konstruktor już przyjmuje `lastSeq`.
- Po każdym `LiveTaskChanged` i `LiveConnected` zapisz `watcher.lastSeq` do pliku. Zapis przy każdym zdarzeniu jest prosty; przy dużym ruchu wystarczy zapis co kilka sekund i przy `stop()`.
- Pierwsze uruchomienie (brak pliku, `lastSeq == null`): `subscribe` bez `since`, więc tylko „Obserwuję projekt 1 (ostatnie zdarzenie: N)”, bez historii.
- Przy `LiveResyncNeeded` CLI już wypisuje pełną listę zadań, a następne `LiveConnected` ustawi aktualny `lastSeq`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Rozgłaszanie i stan połączeń](03-rozglaszanie.md) · **Następny moduł:** [Server-Sent Events](05-sse.md) · [Spis treści](../README.md)
