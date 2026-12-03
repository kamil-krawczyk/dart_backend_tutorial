---
id: "5.2"
title: "Protokół wiadomości w shared"
difficulty: "intermediate"
section: "05-live"
prerequisites:
  - "Podstawy WebSocket"
  - "Modyfikatory klas i klasy zapieczętowane (samouczek Darta, 5.5)"
---

# 5.2 Protokół wiadomości w `shared`

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Podstawy WebSocket](01-websocket.md), z pierwszego samouczka: [Klasy zapieczętowane](../../dart_programming_tutorial/05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Opisać protokół kanału na żywo jako zapieczętowane hierarchie wiadomości we wspólnym pakiecie
  2. Kodować wiadomości jako „kopertę” JSON z polem `type` i odczytywać je wzorcami
  3. Projektować protokół odporny na zmiany: nowe wiadomości nie psują starszych klientów
  4. Wiedzieć, kiedy podbić wersję protokołu, a kiedy nie trzeba

## W pigułce

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Koperta | `{"type": "...", ...pola}` | Jedno pole rozróżnia rodzaj wiadomości. |
| Model | `sealed class ClientMessage` i `sealed class ServerMessage` | Wyczerpujący `switch`: nowa wiadomość = błąd kompilacji tam, gdzie trzeba ją obsłużyć. |
| Odczyt | `switch` ze wzorcami map | Znany typ o złym kształcie też trafi do gałęzi „nieznany”, jeśli jest ona ogólna. |
| Nieznana wiadomość od serwera | `UnknownServerMessage`, klient ją ignoruje | Klient, który rzuca wyjątek, wywróci się po aktualizacji serwera. |
| Nieznana wiadomość od klienta | `LiveError('bad_message')`, połączenie trwa | Serwer może dostać wiadomość od nowszej wersji aplikacji. |
| Wersja | `liveProtocolVersion` w powitaniu | Podbijaj tylko przy zmianach niezgodnych wstecz. |

---

## 1. Koperta i zapieczętowane hierarchie

Każda wiadomość to obiekt JSON z polem `type`, które mówi, jak czytać resztę:

```json
{"type": "subscribe", "projectId": 1, "since": 41}
{"type": "taskChanged", "seq": 42, "projectId": 1, "change": "updated", "taskId": 3, "task": {...}}
```

W Darcie dwa kierunki to dwie zapieczętowane hierarchie we wspólnym pakiecie. Serwer i aplikacja używają **tych samych** klas, więc nie mogą się rozjechać co do nazw pól, tak jak modele REST w module 2.2. Moduł opisuje od razu cały protokół, także wiadomości, których serwer zacznie używać w modułach 5.3 (uwierzytelnianie, subskrypcje, zmiany zadań) i 5.4 (numery zdarzeń, resynchronizacja):

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/live/messages.dart
import '../models/task.dart';

/// Wersja protokołu kanału na żywo. Rośnie przy zmianach niezgodnych
/// wstecz; dodanie nowej wiadomości jej nie zmienia (sekcja 4 modułu 5.2).
const liveProtocolVersion = 1;

// ─── klient → serwer ────────────────────────────────────────────────────

/// Wiadomość od klienta. Każda ma pole `type`.
sealed class ClientMessage {
  const ClientMessage();

  Map<String, Object?> toJson();

  /// Odczytuje wiadomość; [FormatException] dla nieznanego typu albo
  /// złego kształtu (serwer odpowiada wtedy błędem).
  static ClientMessage fromJson(Object? json) => switch (json) {
    {'type': 'authenticate', 'accessToken': final String token} => Authenticate(
      token,
    ),
    {'type': 'subscribe', 'projectId': final int projectId} => Subscribe(
      projectId,
      since: json['since'] as int?,
    ),
    {'type': 'unsubscribe', 'projectId': final int projectId} => Unsubscribe(
      projectId,
    ),
    {'type': 'ping', 'id': final int id} => Ping(id),
    _ => throw FormatException('Nieznana wiadomość', json),
  };
}

/// Pierwsza wiadomość po połączeniu: token dostępu (moduł 5.3).
final class Authenticate extends ClientMessage {
  final String accessToken;
  const Authenticate(this.accessToken);

  @override
  Map<String, Object?> toJson() => {
    'type': 'authenticate',
    'accessToken': accessToken,
  };
}

/// Prośba o zdarzenia projektu; [since] to numer ostatniego znanego
/// zdarzenia (moduł 5.4).
final class Subscribe extends ClientMessage {
  final int projectId;
  final int? since;
  const Subscribe(this.projectId, {this.since});

  @override
  Map<String, Object?> toJson() => {
    'type': 'subscribe',
    'projectId': projectId,
    'since': ?since,
  };
}

final class Unsubscribe extends ClientMessage {
  final int projectId;
  const Unsubscribe(this.projectId);

  @override
  Map<String, Object?> toJson() => {
    'type': 'unsubscribe',
    'projectId': projectId,
  };
}

final class Ping extends ClientMessage {
  final int id;
  const Ping(this.id);

  @override
  Map<String, Object?> toJson() => {'type': 'ping', 'id': id};
}

// ─── serwer → klient ────────────────────────────────────────────────────

/// Wiadomość od serwera.
sealed class ServerMessage {
  const ServerMessage();

  Map<String, Object?> toJson();

  /// Odczytuje wiadomość. Nieznany typ to [UnknownServerMessage], a nie
  /// błąd: starsza aplikacja musi przeżyć nowe wiadomości serwera.
  static ServerMessage fromJson(Object? json) => switch (json) {
    {'type': 'welcome', 'protocolVersion': final int version} => Welcome(
      version,
    ),
    {'type': 'authenticated', 'userId': final int userId} => Authenticated(
      userId,
    ),
    {
      'type': 'subscribed',
      'projectId': final int id,
      'lastSeq': final int seq,
    } =>
      Subscribed(id, lastSeq: seq),
    {'type': 'pong', 'id': final int id} => Pong(id),
    {
      'type': 'taskChanged',
      'seq': final int seq,
      'projectId': final int projectId,
      'change': final String change,
      'taskId': final int taskId,
    } =>
      TaskChanged(
        seq: seq,
        projectId: projectId,
        change: TaskChange.values.byName(change),
        taskId: taskId,
        task: switch (json['task']) {
          final Map<String, Object?> task => Task.fromJson(task),
          _ => null,
        },
      ),
    {'type': 'resyncRequired', 'projectId': final int projectId} =>
      ResyncRequired(projectId),
    {'type': 'error', 'code': final String code, 'message': final String m} =>
      LiveError(code, m),
    {'type': final String type} => UnknownServerMessage(type),
    _ => throw FormatException('Niepoprawna wiadomość serwera', json),
  };
}

final class Welcome extends ServerMessage {
  final int protocolVersion;
  const Welcome(this.protocolVersion);

  @override
  Map<String, Object?> toJson() => {
    'type': 'welcome',
    'protocolVersion': protocolVersion,
  };
}

final class Authenticated extends ServerMessage {
  final int userId;
  const Authenticated(this.userId);

  @override
  Map<String, Object?> toJson() => {'type': 'authenticated', 'userId': userId};
}

/// Potwierdzenie subskrypcji z numerem ostatniego zdarzenia projektu.
final class Subscribed extends ServerMessage {
  final int projectId;
  final int lastSeq;
  const Subscribed(this.projectId, {required this.lastSeq});

  @override
  Map<String, Object?> toJson() => {
    'type': 'subscribed',
    'projectId': projectId,
    'lastSeq': lastSeq,
  };
}

final class Pong extends ServerMessage {
  final int id;
  const Pong(this.id);

  @override
  Map<String, Object?> toJson() => {'type': 'pong', 'id': id};
}

enum TaskChange { created, updated, deleted }

/// Zmiana zadania. [seq] rośnie w obrębie całego serwera; [task] jest
/// `null` dla usuniętego zadania.
final class TaskChanged extends ServerMessage {
  final int seq;
  final int projectId;
  final TaskChange change;
  final int taskId;
  final Task? task;

  const TaskChanged({
    required this.seq,
    required this.projectId,
    required this.change,
    required this.taskId,
    this.task,
  });

  @override
  Map<String, Object?> toJson() => {
    'type': 'taskChanged',
    'seq': seq,
    'projectId': projectId,
    'change': change.name,
    'taskId': taskId,
    'task': task?.toJson(),
  };
}

/// Klient był offline zbyt długo: brakujących zdarzeń już nie ma, trzeba
/// pobrać stan projektu przez REST (moduł 5.4).
final class ResyncRequired extends ServerMessage {
  final int projectId;
  const ResyncRequired(this.projectId);

  @override
  Map<String, Object?> toJson() => {
    'type': 'resyncRequired',
    'projectId': projectId,
  };
}

final class LiveError extends ServerMessage {
  final String code;
  final String message;
  const LiveError(this.code, this.message);

  @override
  Map<String, Object?> toJson() => {
    'type': 'error',
    'code': code,
    'message': message,
  };
}

/// Wiadomość nowszego serwera, której ta wersja klienta nie zna.
final class UnknownServerMessage extends ServerMessage {
  final String type;
  const UnknownServerMessage(this.type);

  @override
  Map<String, Object?> toJson() => {'type': type};
}
```

Pakiet eksportuje protokół:

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
export 'src/auth.dart';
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

| Klient → serwer | Znaczenie |
|-----------------|-----------|
| `authenticate` | token dostępu: pierwsza wiadomość po połączeniu (5.3) |
| `subscribe` / `unsubscribe` | zdarzenia projektu, opcjonalnie od numeru `since` (5.3, 5.4) |
| `ping` | ping aplikacyjny |

| Serwer → klient | Znaczenie |
|-----------------|-----------|
| `welcome` | powitanie z wersją protokołu |
| `authenticated` | potwierdzenie tożsamości (5.3) |
| `subscribed` | potwierdzenie subskrypcji z numerem ostatniego zdarzenia (5.4) |
| `taskChanged` | zadanie utworzone, zmienione albo usunięte (5.3) |
| `resyncRequired` | brakujących zdarzeń już nie ma, pobierz stan przez REST (5.4) |
| `pong`, `error` | odpowiedź na ping, błąd |

## 2. Wyczerpujący `switch`

Serwer obsługuje wiadomości klienta jednym `switch` bez gałęzi domyślnej:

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
    void send(ServerMessage message) =>
        socket.sink.add(jsonEncode(message.toJson()));

    send(const Welcome(liveProtocolVersion));

    socket.stream.listen((data) {
      final ClientMessage message;
      try {
        if (data is! String) throw const FormatException('Oczekiwano tekstu');
        message = ClientMessage.fromJson(jsonDecode(data));
      } on FormatException catch (e) {
        // Zły kształt wiadomości: odpowiadamy błędem, ale połączenia nie
        // zrywamy — to może być nowsza wiadomość, której jeszcze nie znamy.
        send(LiveError('bad_message', e.message));
        return;
      }
      switch (message) {
        case Ping(:final id):
          send(Pong(id));
        case Authenticate() || Subscribe() || Unsubscribe():
          send(const LiveError('not_supported', 'Jeszcze nieobsługiwane'));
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

Na razie serwer odpowiada tylko na `ping`, a pozostałe wiadomości dostają `not_supported`. Gdyby ktoś dodał do protokołu nową wiadomość klienta i zapomniał o serwerze, kompilator zatrzyma się na tym `switch`, podobnie jak przy `ApiError` w module 2.3. Wzorzec `Authenticate() || Subscribe() || Unsubscribe()` łączy kilka typów w jednej gałęzi.

Zmiana w stosunku do modułu 5.1: zła wiadomość **nie** zamyka już połączenia. Odpowiedź `LiveError('bad_message', ...)` wystarczy, bo nieznana wiadomość może pochodzić od nowszej wersji aplikacji, która mówi trochę bogatszym protokołem. Zerwanie połączenia kazałoby jej łączyć się w kółko.

## 3. Odporność na zmiany

Aplikacje mobilne aktualizują się z opóźnieniem: po wdrożeniu nowej wersji serwera przez tygodnie łączą się z nim stare wersje aplikacji (moduł 6.1). Protokół musi to wytrzymać w obie strony:

- **Serwer wysyła wiadomość, której klient nie zna.** `ServerMessage.fromJson` zwraca wtedy `UnknownServerMessage`, a klient ją ignoruje. Gdyby rzucał wyjątek, każda nowa funkcja serwera (np. `commentAdded`) psułaby kanał na żywo wszystkim starszym aplikacjom.
- **Serwer dodaje pole do istniejącej wiadomości.** Wzorce map ignorują nieznane klucze, więc starszy klient nadal czyta wiadomość.
- **Klient wysyła wiadomość, której serwer nie zna.** Serwer odpowiada błędem, ale nie zrywa połączenia.

Kiedy więc podbić `liveProtocolVersion`? Tylko przy zmianach **niezgodnych wstecz**: usunięcie albo zmiana znaczenia pola, zmiana kolejności wiadomości (np. uwierzytelnianie w innym miejscu). Dodawanie wiadomości i pól wersji nie zmienia. Klient, który dostanie w `welcome` wersję, której nie obsługuje, może poprosić użytkownika o aktualizację aplikacji (moduł 6.1).

## 4. Testy

```dart nocheck
// Plik: packages/taskboard_shared/test/messages_test.dart
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

/// JSON w obie strony, przez prawdziwe kodowanie.
Object? roundTrip(Map<String, Object?> json) => jsonDecode(jsonEncode(json));

void main() {
  final task = Task(
    id: 3,
    projectId: 1,
    title: 'Mleko',
    done: false,
    due: null,
    version: 2,
    updatedAt: DateTime.utc(2026, 12, 3),
  );

  test('wiadomości klienta w obie strony', () {
    for (final message in <ClientMessage>[
      const Authenticate('token'),
      const Subscribe(1, since: 41),
      const Subscribe(2),
      const Unsubscribe(1),
      const Ping(7),
    ]) {
      final copy = ClientMessage.fromJson(roundTrip(message.toJson()));
      expect(copy.toJson(), message.toJson());
    }
  });

  test('wiadomości serwera w obie strony', () {
    for (final message in <ServerMessage>[
      const Welcome(1),
      const Authenticated(5),
      const Subscribed(1, lastSeq: 42),
      const Pong(7),
      TaskChanged(
        seq: 42,
        projectId: 1,
        change: TaskChange.updated,
        taskId: 3,
        task: task,
      ),
      const TaskChanged(
        seq: 43,
        projectId: 1,
        change: TaskChange.deleted,
        taskId: 3,
      ),
      const ResyncRequired(1),
      const LiveError('bad_message', 'Nieznana wiadomość'),
    ]) {
      final copy = ServerMessage.fromJson(roundTrip(message.toJson()));
      expect(copy.toJson(), message.toJson());
    }
  });

  test('nieznana wiadomość serwera nie jest błędem', () {
    final message = ServerMessage.fromJson({'type': 'commentAdded', 'id': 1});
    expect(message, isA<UnknownServerMessage>());
  });

  test('nieznana wiadomość klienta to FormatException', () {
    expect(
      () => ClientMessage.fromJson({'type': 'teleport'}),
      throwsFormatException,
    );
  });
}
```

Test serwera sprawdza teraz, że zła wiadomość nie zrywa połączenia:

```dart nocheck
// Plik: packages/taskboard_server/test/live_test.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/live/live_handler.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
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
    expect(queue.current, {'type': 'welcome', 'protocolVersion': 1});
    socket.sink.add(jsonEncode({'type': 'ping', 'id': 7}));
    expect(await queue.moveNext(), isTrue);
    expect(queue.current, {'type': 'pong', 'id': 7});

    await socket.sink.close(CloseCodes.normal);
  });

  test('zła wiadomość: błąd, ale połączenie trwa', () async {
    final socket = IOWebSocketChannel.connect(live);
    final queue = StreamIterator(
      socket.stream.map((m) => jsonDecode(m as String)),
    );
    await queue.moveNext(); // welcome
    for (final bad in ['{to nie json', '{"type": "teleport"}', '[1, 2]']) {
      socket.sink.add(bad);
      await queue.moveNext();
      expect(queue.current, containsPair('code', 'bad_message'), reason: bad);
    }
    socket.sink.add(jsonEncode(const Ping(1).toJson()));
    await queue.moveNext();
    expect(queue.current, {'type': 'pong', 'id': 1});
    await socket.sink.close(CloseCodes.normal);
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

```
00:00 +23: All tests passed!
```

```
00:06 +165: All tests passed!
```

Klient CLI czyta wiadomości przez `ServerMessage.fromJson`, a odpowiedź na ping rozpoznaje wzorcem `Pong(id: final pongId)`:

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

```bash
dart run taskboard_client live-ping 2
```

```
Połączono: {type: welcome, protocolVersion: 1}
pong 1: 5587 µs
pong 2: 227 µs
```

(Czasy u ciebie będą inne.)

---

## Podsumowanie

- Protokół to dwie zapieczętowane hierarchie (`ClientMessage`, `ServerMessage`) we wspólnym pakiecie, kodowane jako koperta JSON z polem `type`.
- Wyczerpujący `switch` po stronie odbiorcy wymusza obsługę każdej nowej wiadomości.
- Nieznane wiadomości od serwera klient ignoruje, a serwer na nieznane wiadomości klienta odpowiada błędem bez zrywania połączenia.
- Dodawanie wiadomości i pól jest zgodne wstecz. Wersję protokołu podbija się tylko przy zmianach niezgodnych.

---

## Ćwiczenia

### Ćwiczenie 1: Co rozpozna klient? (Przewidź wynik)

Program w `packages/taskboard_shared/example/` (albo w `proba` z zależnością od `taskboard_shared`):

```dart
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';

void main() {
  final inputs = <Object?>[
    {'type': 'pong', 'id': 3},
    {'type': 'pong', 'id': '3'},
    {'type': 'commentAdded', 'text': 'Nowa wiadomość z serwera 2.0'},
    {'type': 'subscribed', 'projectId': 1, 'lastSeq': 0, 'extra': true},
    ['pong', 3],
  ];
  for (final json in inputs) {
    try {
      final message = ServerMessage.fromJson(json);
      final opis = switch (message) {
        Pong(:final id) => 'Pong($id)',
        Subscribed(:final projectId) => 'Subscribed($projectId)',
        UnknownServerMessage(:final type) => 'nieznana: $type',
        _ => message.runtimeType.toString(),
      };
      print('${jsonEncode(json)} → $opis');
    } on FormatException catch (e) {
      print('${jsonEncode(json)} → FormatException: ${e.message}');
    }
  }
}
```

<details><summary>Odpowiedź</summary>

```
{"type":"pong","id":3} → Pong(3)
{"type":"pong","id":"3"} → nieznana: pong
{"type":"commentAdded","text":"Nowa wiadomość z serwera 2.0"} → nieznana: commentAdded
{"type":"subscribed","projectId":1,"lastSeq":0,"extra":true} → Subscribed(1)
["pong",3] → FormatException: Niepoprawna wiadomość serwera
```

Druga linia jest najciekawsza: `pong` z identyfikatorem jako **napisem** nie pasuje do wzorca `Pong` (`'id': final int id`), ale pasuje do ogólnej gałęzi `{'type': final String type}`, więc staje się „nieznaną” wiadomością i klient ją zignoruje. To kompromis: odporność na zmiany kosztem cichego ignorowania błędów. Gdybyś chciał je wykrywać, gałąź `UnknownServerMessage` mogłaby sprawdzać, czy `type` należy do znanych typów, i wtedy zgłaszać błąd formatu. Dodatkowe pole `extra` w czwartej linii nie przeszkadza, a tablica w piątej to nie koperta, więc `FormatException`.

</details>

### Ćwiczenie 2: Rygorystyczny klient (Znajdź błąd)

```dart nocheck
void handle(Map<String, Object?> json) {
  switch (json['type']) {
    case 'taskChanged': onTaskChanged(json);
    case 'pong': onPong(json);
    default: throw StateError('Nieznana wiadomość: ${json['type']}');
  }
}
```

Aplikacja z tym kodem działała przez rok. Po wdrożeniu serwera z nową wiadomością `commentAdded` część użytkowników zgłasza, że „lista się nie odświeża”. Co się stało?

<details><summary>Odpowiedź</summary>

`StateError` wylatuje z obsługi strumienia WebSocket. Zależnie od tego, jak aplikacja nasłuchuje (`listen` bez `onError`, `cancelOnError`), subskrypcja się kończy albo wyjątek ląduje w obsłudze błędów strefy. Tak czy inaczej aplikacja przestaje przetwarzać wiadomości. Nowsze wersje aplikacji znają `commentAdded`, a te sprzed aktualizacji nie. Poprawnie: nieznana wiadomość to zwykły przypadek, który trzeba zignorować, jak `UnknownServerMessage`. Druga warstwa ochrony należy do serwera: nowe rodzaje wiadomości może wysyłać tylko klientom, którzy zadeklarowali, że je rozumieją (wersja aplikacji, moduł 6.1).

</details>

### Ćwiczenie 3: Nowa wiadomość (Zadanie)

Projekty dostają możliwość zmiany nazwy, a aplikacja ma od razu zobaczyć nową nazwę. Zaprojektuj wiadomość serwera `projectRenamed`. Które pliki trzeba zmienić? Czy trzeba podbić `liveProtocolVersion`? Co zobaczy stara wersja aplikacji?

<details><summary>Rozwiązanie</summary>

- `messages.dart`: nowa klasa `ProjectRenamed extends ServerMessage` z `projectId` i `name`, z `toJson`, i gałąź w `ServerMessage.fromJson`, **przed** ogólną gałęzią nieznanego typu.
- Serwer: wysyłka po zmianie nazwy (moduł 5.3 pokaże mechanizm publikacji).
- Klient: obsługa w swoim `switch`. Jeśli klient przełącza się po `ServerMessage` bez gałęzi domyślnej, kompilator sam wskaże to miejsce.
- Test w `messages_test.dart`: JSON w obie strony.

Wersji protokołu **nie** podbijamy: to nowa wiadomość, a nie zmiana istniejącej. Stara aplikacja dostanie `UnknownServerMessage('projectRenamed')`, zignoruje ją i pokaże nową nazwę dopiero po odświeżeniu listy przez REST. To akceptowalna degradacja.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Podstawy WebSocket](01-websocket.md) · **Następny moduł:** [Rozgłaszanie i stan połączeń](03-rozglaszanie.md) · [Spis treści](../README.md)
