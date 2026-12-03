---
id: "5.3"
title: "Rozgłaszanie i stan połączeń"
difficulty: "advanced"
section: "05-live"
prerequisites:
  - "Protokół wiadomości w shared"
  - "Autoryzacja"
---

# 5.3 Rozgłaszanie i stan połączeń

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Protokół wiadomości](02-protokol.md), [Autoryzacja](../04-security/05-autoryzacja.md)
- **Cele nauki:**
  1. Uwierzytelniać połączenia WebSocket bez nagłówka `Authorization` i bez tokenu w adresie
  2. Prowadzić stan połączeń: kto jest połączony, jaką sesją i które projekty obserwuje
  3. Rozsyłać zmiany z endpointów REST do subskrybentów, z kontrolą uprawnień przy każdym zdarzeniu
  4. Zamykać połączenia po wylogowaniu i odrzucać połączenia z obcych originów
  5. Zapisywać zdarzenia w dzienniku z rosnącym numerem, który przyda się w module 5.4

---

## 1. Jak uwierzytelnić WebSocket?

Po module 5.2 kanał na żywo ma już wspólny protokół, ale serwer umie tylko odpowiedzieć na `ping`. Na `authenticate` i `subscribe` odsyła `not_supported`. W tym module kanał zaczyna robić to, po co powstał: gdy Olek zmieni zadanie przez REST, Ala, która ma otwarty ten projekt, dostaje zmianę od razu, bez odpytywania serwera.

Żeby to działało bezpiecznie, serwer musi wiedzieć o każdym połączeniu trzy rzeczy: **kto** jest po drugiej stronie, **którą sesją** się zalogował (żeby wylogowanie mogło je zamknąć) i **które projekty** obserwuje. A zanim cokolwiek wyśle, musi sprawdzić, czy ten ktoś nadal ma prawo to zobaczyć. Pierwsze pytanie brzmi więc: jak połączenie WebSocket ma się przedstawić?

REST dostaje token w nagłówku `Authorization` (moduł 4.3). Przy WebSockecie to nie zawsze możliwe: przeglądarkowe API (`new WebSocket(url)`) **nie pozwala** ustawić własnych nagłówków. Do wyboru są trzy sposoby:

| Sposób | Ocena |
|--------|-------|
| token w adresie: `wss://.../api/live?token=...` | **nie**: pełne adresy trafiają do logów serwera, reverse proxy i historii przeglądarki, a token z logu działa przez 15 minut |
| token w nagłówku `Sec-WebSocket-Protocol` | działa w przeglądarkach, ale to nadużycie nagłówka przeznaczonego do wyboru podprotokołu, a niektóre proxy go logują |
| **pierwsza wiadomość** `{"type": "authenticate", "accessToken": "..."}` | token idzie zaszyfrowanym kanałem, nie ląduje w logach i działa w każdym kliencie |

Tablica zadań wybiera trzeci sposób. Serwer daje 5 sekund na uwierzytelnienie. Po tym czasie zamyka połączenie kodem `4408`, a przy złym tokenie kodem `4401`. Kodem `4401` kończy się też `subscribe` albo `unsubscribe` wysłane przed uwierzytelnieniem. `ping` działa zawsze, a wiadomość, której serwer nie umie odczytać, dostaje błąd `bad_message` i połączenie trwa dalej.

### Co zbudujemy

1. **Dziennik zdarzeń** (sekcja 2): tabela `task_events`, w której każda zmiana zadania dostaje kolejny numer. Na razie numer trafia tylko do wiadomości, w module 5.4 posłuży do nadrabiania.
2. **Centrum kanału na żywo** `LiveHub` (sekcja 3): trzyma stan połączeń, obsługuje uwierzytelnianie i subskrypcje, rozsyła zmiany i zamyka połączenia po wylogowaniu. Handler WebSocket z modułu 5.1 tylko przekazuje mu połączenia.
3. **Podłączenie REST-a** (sekcja 4): trasy zadań zgłaszają udane zmiany, trasy sesji zgłaszają wylogowania, a `buildHandler` kieruje jedno i drugie do `LiveHub`.
4. **Testy i klient** (sekcje 5–6): testy na prawdziwym serwerze i polecenie `watch` w CLI.

Cała wymiana wygląda tak:

```mermaid
sequenceDiagram
    participant A as Ala (watch)
    participant H as LiveHub
    participant R as trasy REST
    participant O as Olek (REST)
    A->>H: połączenie WebSocket
    H-->>A: welcome
    A->>H: authenticate { accessToken }
    H-->>A: authenticated
    A->>H: subscribe { projectId: 1 }
    Note over H: rola Ali w projekcie 1?
    H-->>A: subscribed { lastSeq }
    O->>R: PATCH /api/tasks/1
    Note over R: zmiana zapisana w bazie
    R->>H: publish(1, updated, ...)
    Note over H: zapis w task_events,<br/>sesja aktywna? rola nadal jest?
    H-->>A: taskChanged { seq, task }
    R-->>O: 200
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Dziennik zdarzeń

Każda zmiana zadania trafia do tabeli z rosnącym numerem. Klient dowie się z niego, ile zdarzeń przegapił (moduł 5.4), a synchronizacja offline (moduł 6.2) zbuduje na nim listę zmian.

Tabela powstaje w nowej, siódmej migracji (mechanizm migracji znasz z modułu 3.2). Jeden wiersz to jedna zmiana: projekt, rodzaj zmiany, zadanie i jego stan po zmianie:

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX project_members_by_user ON project_members (user_id);
   ''',
+
+  // 7: dziennik zmian zadań dla kanału na żywo i synchronizacji
+  '''
+  CREATE TABLE task_events (
+    seq INTEGER PRIMARY KEY AUTOINCREMENT,
+    project_id INTEGER NOT NULL,
+    change TEXT NOT NULL CHECK (change IN ('created', 'updated', 'deleted')),
+    task_id INTEGER NOT NULL,
+    task TEXT,
+    created_at TEXT NOT NULL
+  ) STRICT;
+  CREATE INDEX task_events_by_project ON task_events (project_id, seq);
+  ''',
 ];
```

Kolumna `task` jest pusta dla zdarzenia `deleted`, bo usuniętego zadania nie ma już czego opisać. Z tego samego powodu `project_id` i `task_id` nie są kluczami obcymi: zdarzenie `deleted` opisuje zadanie, którego w tabeli `tasks` już nie ma. Indeks `(project_id, seq)` pasuje do zapytań, które zadaje dziennik: „ostatni numer w projekcie” i „zdarzenia projektu po numerze N”.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (170 linii)</summary>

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

  // 3: konta użytkowników i jednorazowe tokeny z e-maili
  '''
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    email_verified INTEGER NOT NULL DEFAULT 0 CHECK (email_verified IN (0, 1)),
    created_at TEXT NOT NULL
  ) STRICT;

  -- W bazie tylko SKRÓT tokenu: wyciek bazy nie pozwala go użyć.
  CREATE TABLE account_tokens (
    token_hash TEXT PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    purpose TEXT NOT NULL CHECK (purpose IN ('verify_email', 'reset_password')),
    expires_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX account_tokens_by_user ON account_tokens (user_id);
  ''',

  // 4: sesje urządzeń i rotowane tokeny odświeżania
  '''
  CREATE TABLE sessions (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    device TEXT NOT NULL,
    created_at TEXT NOT NULL,
    last_used_at TEXT NOT NULL,
    expires_at TEXT NOT NULL,
    revoked INTEGER NOT NULL DEFAULT 0 CHECK (revoked IN (0, 1))
  ) STRICT;
  CREATE INDEX sessions_by_user ON sessions (user_id);

  CREATE TABLE refresh_tokens (
    token_hash TEXT PRIMARY KEY,
    session_id INTEGER NOT NULL REFERENCES sessions (id) ON DELETE CASCADE,
    used INTEGER NOT NULL DEFAULT 0 CHECK (used IN (0, 1))
  ) STRICT;
  CREATE INDEX refresh_tokens_by_session ON refresh_tokens (session_id);
  ''',

  // 5: konta zewnętrznych dostawców tożsamości (OIDC)
  '''
  CREATE TABLE user_identities (
    issuer TEXT NOT NULL,
    subject TEXT NOT NULL,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    PRIMARY KEY (issuer, subject)
  ) STRICT;
  CREATE INDEX user_identities_by_user ON user_identities (user_id);
  ''',

  // 6: członkowie projektów i ich role
  '''
  CREATE TABLE project_members (
    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('viewer', 'editor', 'owner')),
    PRIMARY KEY (project_id, user_id)
  ) STRICT;
  CREATE INDEX project_members_by_user ON project_members (user_id);
  ''',

  // 7: dziennik zmian zadań dla kanału na żywo i synchronizacji
  '''
  CREATE TABLE task_events (
    seq INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL,
    change TEXT NOT NULL CHECK (change IN ('created', 'updated', 'deleted')),
    task_id INTEGER NOT NULL,
    task TEXT,
    created_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX task_events_by_project ON task_events (project_id, seq);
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

`AUTOINCREMENT` w SQLite gwarantuje, że numer nigdy się nie powtórzy, nawet gdy najnowsze wiersze zostaną usunięte. Zwykłe `INTEGER PRIMARY KEY` mogłoby wtedy wydać ten sam numer ponownie, a klient, który pamięta numer 42, uznałby nowe zdarzenie 42 za już widziane.

Dostęp do tabeli zamyka klasa `EventLog`. Ma cztery metody:

- `append` zapisuje zmianę i zwraca gotową wiadomość `TaskChanged` z nadanym numerem (`RETURNING seq` oddaje numer w tym samym zapytaniu co `INSERT`),
- `lastSeq` podaje numer ostatniego zdarzenia projektu; serwer wysyła go w odpowiedzi `subscribed`,
- `since` i `oldestSeq` czytają zdarzenia po danym numerze i najstarszy zachowany numer. W tym module nikt ich jeszcze nie wywołuje, przydadzą się do nadrabiania w module 5.4.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/event_log.dart
import 'dart:convert';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Dziennik zmian zadań w bazie. Każde zdarzenie dostaje kolejny numer
/// `seq` (AUTOINCREMENT: numery nigdy się nie powtarzają, także po
/// usunięciu najnowszych wierszy).
class EventLog {
  final Database _db;
  final DateTime Function() _now;

  EventLog(this._db, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  TaskChanged append(
    int projectId,
    TaskChange change,
    int taskId, {
    Task? task,
  }) {
    final row = _db.select(
      'INSERT INTO task_events (project_id, change, task_id, task, created_at) '
      'VALUES (?, ?, ?, ?, ?) RETURNING seq',
      [
        projectId,
        change.name,
        taskId,
        task == null ? null : jsonEncode(task.toJson()),
        dateToJson(_now()),
      ],
    ).single;
    return TaskChanged(
      seq: row['seq'] as int,
      projectId: projectId,
      change: change,
      taskId: taskId,
      task: task,
    );
  }

  /// Numer ostatniego zdarzenia projektu (0, gdy nie było żadnego).
  int lastSeq(int projectId) =>
      _db.select(
            'SELECT coalesce(max(seq), 0) AS seq FROM task_events '
            'WHERE project_id = ?',
            [projectId],
          ).single['seq']
          as int;

  /// Zdarzenia projektu o numerach większych niż [afterSeq], rosnąco.
  List<TaskChanged> since(int projectId, int afterSeq, {int limit = 500}) => [
    for (final row in _db.select(
      'SELECT * FROM task_events WHERE project_id = ? AND seq > ? '
      'ORDER BY seq LIMIT ?',
      [projectId, afterSeq, limit],
    ))
      TaskChanged(
        seq: row['seq'] as int,
        projectId: projectId,
        change: TaskChange.values.byName(row['change'] as String),
        taskId: row['task_id'] as int,
        task: switch (row['task']) {
          final String json => Task.fromJson(
            jsonDecode(json) as Map<String, Object?>,
          ),
          _ => null,
        },
      ),
  ];

  /// Najstarszy przechowywany numer zdarzenia projektu (`null`: brak).
  int? oldestSeq(int projectId) =>
      _db.select(
            'SELECT min(seq) AS seq FROM task_events WHERE project_id = ?',
            [projectId],
          ).single['seq']
          as int?;
}
```

Zdarzenie przechowuje pełny stan zadania po zmianie (`task` jako JSON), więc klient nie musi dopytywać o szczegóły przez REST.

## 3. `LiveHub`

Centrum kanału na żywo trzyma zbiór połączeń, a dla każdego: użytkownika i sesję (po uwierzytelnieniu), zbiór obserwowanych projektów i licznik czasu na uwierzytelnienie.

W module 5.2 obsługa wiadomości siedziała w `liveHandler`, w funkcji przekazanej do `webSocketHandler`. Każde połączenie żyło tam osobno i nic nie wiedziało o pozostałych. Do rozsyłania potrzebne jest miejsce, które zna **wszystkie** połączenia, więc pętla obsługi wiadomości przenosi się do nowej klasy `LiveHub`. Plik ma niecałe 150 linii. Przejdźmy przez cztery jego części.

**Stan jednego połączenia.** Prywatna klasa `_Connection` to kanał WebSocket i to, czego serwer dowiedział się o nim do tej pory:

```dart nocheck
class _Connection {
  final WebSocketChannel socket;
  AuthUser? user;
  final projects = <int>{};
  Timer? authTimer;
```

`user` jest `null`, dopóki klient się nie uwierzytelni. `AuthUser` to ten sam typ, który middleware uwierzytelniania wkłada do żądań REST, z polami `userId` i `sessionId`. Dzięki `sessionId` da się później zamknąć połączenia jednej konkretnej sesji.

**Przyjęcie połączenia.** `accept` dodaje połączenie do zbioru, wysyła `welcome` i uruchamia licznik czasu na uwierzytelnienie. Sprzątanie jest w jednym miejscu, w `onDone`, które strumień wywołuje niezależnie od tego, kto zamknął połączenie:

```dart nocheck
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
```

**Obsługa wiadomości.** `_onMessage` odczytuje wiadomość tak jak dotąd `liveHandler` (zły kształt: `bad_message`, połączenie trwa), a potem rozdziela przypadki w `switch`. Ważna jest kolejność gałęzi:

```dart nocheck
      case Subscribe() || Unsubscribe() when user == null:
        connection.close(CloseCodes.unauthorized, 'Najpierw authenticate');
      case Subscribe(:final projectId):
        if (await _repo.roleFor(projectId, user!.userId) == null) {
          // Jak w REST: cudzy projekt wygląda jak nieistniejący.
          connection.send(LiveError('not_found', 'Nie ma projektu $projectId'));
          return;
        }
```

Pierwsza gałąź wyłapuje subskrypcję przed uwierzytelnieniem, więc w drugiej `user` na pewno nie jest `null` i wykrzyknik w `user!` jest bezpieczny. Rola w projekcie pochodzi z tej samej metody `roleFor`, której używają trasy REST (moduł 4.5).

**Rozsyłanie.** `publish` zapisuje zdarzenie w dzienniku, a potem przechodzi po połączeniach i dla każdego subskrybenta projektu podejmuje jedną z trzech decyzji:

```dart nocheck
      if (!_sessions.isActive(user.sessionId)) {
        connection.close(CloseCodes.unauthorized, 'Sesja wygasła');
      } else if (await _repo.roleFor(projectId, user.userId) == null) {
        connection.projects.remove(projectId);
      } else {
        connection.send(event);
      }
```

Sesja wygasła lub unieważniona: zamknięcie połączenia. Brak roli w projekcie: połączenie trwa, ale ten projekt znika z jego subskrypcji. W pozostałych przypadkach: wysłanie zdarzenia. Metody `closeSession` i `closeUser` na końcu pliku zamykają połączenia wybranej sesji albo wszystkich sesji użytkownika. Wywołują je trasy wylogowania (sekcja 4).

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/live/hub.dart</code> (149 linii)</summary>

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
      case Subscribe(:final projectId):
        if (await _repo.roleFor(projectId, user!.userId) == null) {
          // Jak w REST: cudzy projekt wygląda jak nieistniejący.
          connection.send(LiveError('not_found', 'Nie ma projektu $projectId'));
          return;
        }
        connection.projects.add(projectId);
        connection.send(
          Subscribed(projectId, lastSeq: events.lastSeq(projectId)),
        );
      case Unsubscribe(:final projectId):
        connection.projects.remove(projectId);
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
    for (final connection in [..._connections]) {
      final user = connection.user;
      if (user == null || !connection.projects.contains(projectId)) continue;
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

Najważniejsze decyzje:

- **Uprawnienia przy każdym zdarzeniu, a nie tylko przy subskrypcji.** Połączenie żyje godzinami. W tym czasie sesja może wygasnąć albo zostać unieważniona, a właściciel może usunąć użytkownika z projektu. `publish` sprawdza sesję (`isActive`) i rolę przed wysłaniem. To dwa zapytania po kluczu na odbiorcę, w SQLite tanie (moduł 3.5). Przy tysiącach odbiorców warto by trzymać role w pamięci i unieważniać je przy zmianach.
- **Kopia zbioru w pętli** (`[..._connections]`): zamknięcie połączenia w pętli wywołuje `onDone`, które usuwa je ze zbioru. Modyfikacja zbioru w trakcie iteracji po nim kończy się wyjątkiem `ConcurrentModificationError`.
- **`onError: (_) {}`** przy nasłuchu: zerwane połączenie (telefon stracił zasięg) zgłasza błąd strumienia. Bez obsługi trafiłby do strefy jako nieobsłużony błąd. Sprzątaniem zajmuje się `onDone`.
- **Przypadki w `switch`:** `Subscribe() || Unsubscribe() when user == null` stoi **przed** właściwymi gałęziami `Subscribe` i `Unsubscribe`. Wygrywa pierwsza pasująca gałąź, więc niezalogowany klient nie dojdzie do subskrypcji.

Sesje dostały metodę `isActive`, której `publish` używa przy każdym zdarzeniu. To jedno zapytanie z tymi samymi warunkami co przy logowaniu tokenem: sesja nie jest unieważniona i jeszcze nie wygasła.

Plik `packages/taskboard_server/lib/src/auth/sessions.dart`:

```diff
     return null;
   }
 
+  /// Czy sesja nadal działa (nie wygasła i nie została unieważniona).
+  bool isActive(int sessionId) => _db.select(
+    'SELECT 1 FROM sessions WHERE id = ? AND revoked = 0 AND expires_at > ?',
+    [sessionId, dateToJson(_now())],
+  ).isNotEmpty;
+
   List<SessionInfo> list(int userId, {required int currentSessionId}) => [
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/auth/sessions.dart</code> (160 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/sessions.dart
import 'dart:convert';
import 'dart:io';
import 'dart:math';

import 'package:crypto/crypto.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/transactions.dart';
import 'jwt.dart';

/// Tożsamość z poprawnego tokenu dostępu.
final class AuthUser {
  final int userId;
  final int sessionId;

  const AuthUser({required this.userId, required this.sessionId});
}

/// Sesje urządzeń: krótkie tokeny dostępu (JWT) i długie, rotowane
/// tokeny odświeżania przechowywane w bazie jako skróty.
class SessionService {
  final Database _db;
  final JwtSigner _jwt;
  final DateTime Function() _now;
  final Duration accessTokenTtl;
  final Duration sessionTtl;
  final _random = Random.secure();

  SessionService(
    this._db,
    this._jwt, {
    this.accessTokenTtl = const Duration(minutes: 15),
    this.sessionTtl = const Duration(days: 30),
    DateTime Function()? now,
  }) : _now = now ?? (() => DateTime.now().toUtc());

  /// Nowa sesja po udanym logowaniu.
  TokenPair start(int userId, String device) => _db.transaction(() {
    final now = _now();
    _db.execute(
      'INSERT INTO sessions (user_id, device, created_at, last_used_at, expires_at) '
      'VALUES (?, ?, ?, ?, ?)',
      [userId, device, dateToJson(now), dateToJson(now), _expiry(now)],
    );
    return _issue(userId, _db.lastInsertRowId);
  });

  /// Wymienia token odświeżania na nową parę. `null`: token nieznany,
  /// sesja wygasła albo unieważniona. Ponowne użycie zużytego tokenu
  /// oznacza kradzież — unieważnia całą sesję.
  TokenPair? refresh(String refreshToken) => _db.transaction(() {
    final row = _db.select(
      'SELECT rt.used, s.id, s.user_id, s.revoked, s.expires_at '
      'FROM refresh_tokens rt JOIN sessions s ON s.id = rt.session_id '
      'WHERE rt.token_hash = ?',
      [_hash(refreshToken)],
    ).firstOrNull;
    if (row == null) return null;
    final sessionId = row['id'] as int;
    final now = _now();
    if (row['revoked'] == 1 || dateFromJson(row['expires_at']).isBefore(now)) {
      return null;
    }
    if (row['used'] == 1) {
      // Ten sam token odświeżania drugi raz: ktoś ma jego kopię.
      // Nie wiemy, kto jest prawowitym właścicielem, więc kończymy sesję.
      _db.execute('UPDATE sessions SET revoked = 1 WHERE id = ?', [sessionId]);
      stderr.writeln('Ponowne użycie tokenu odświeżania, sesja $sessionId');
      return null;
    }
    _db.execute('UPDATE refresh_tokens SET used = 1 WHERE token_hash = ?', [
      _hash(refreshToken),
    ]);
    _db.execute(
      'UPDATE sessions SET last_used_at = ?, expires_at = ? WHERE id = ?',
      [dateToJson(now), _expiry(now), sessionId],
    );
    return _issue(row['user_id'] as int, sessionId);
  });

  /// Tożsamość z tokenu dostępu albo `null`. Sprawdza też, czy sesja nie
  /// została unieważniona — wylogowanie działa od razu, nie po 15 min.
  AuthUser? authenticate(String accessToken) {
    final claims = _jwt.verify(accessToken, now: _now());
    if (claims case {'sub': final String sub, 'sid': final int sid}) {
      final active = _db.select(
        'SELECT 1 FROM sessions WHERE id = ? AND revoked = 0 AND expires_at > ?',
        [sid, dateToJson(_now())],
      );
      if (active.isEmpty) return null;
      return AuthUser(userId: int.parse(sub), sessionId: sid);
    }
    return null;
  }

  /// Czy sesja nadal działa (nie wygasła i nie została unieważniona).
  bool isActive(int sessionId) => _db.select(
    'SELECT 1 FROM sessions WHERE id = ? AND revoked = 0 AND expires_at > ?',
    [sessionId, dateToJson(_now())],
  ).isNotEmpty;

  List<SessionInfo> list(int userId, {required int currentSessionId}) => [
    for (final row in _db.select(
      'SELECT * FROM sessions WHERE user_id = ? AND revoked = 0 AND expires_at > ? '
      'ORDER BY last_used_at DESC',
      [userId, dateToJson(_now())],
    ))
      SessionInfo(
        id: row['id'] as int,
        device: row['device'] as String,
        createdAt: dateFromJson(row['created_at']),
        lastUsedAt: dateFromJson(row['last_used_at']),
        current: row['id'] == currentSessionId,
      ),
  ];

  /// Unieważnia sesję użytkownika; `false`, gdy nie ma takiej sesji.
  bool revoke(int userId, int sessionId) {
    _db.execute(
      'UPDATE sessions SET revoked = 1 WHERE id = ? AND user_id = ? AND revoked = 0',
      [sessionId, userId],
    );
    return _db.updatedRows > 0;
  }

  /// Wylogowanie ze wszystkich urządzeń.
  void revokeAll(int userId) => _db.execute(
    'UPDATE sessions SET revoked = 1 WHERE user_id = ?',
    [userId],
  );

  TokenPair _issue(int userId, int sessionId) {
    final now = _now();
    final refreshToken = base64Url
        .encode(List<int>.generate(32, (_) => _random.nextInt(256)))
        .replaceAll('=', '');
    _db.execute(
      'INSERT INTO refresh_tokens (token_hash, session_id) VALUES (?, ?)',
      [_hash(refreshToken), sessionId],
    );
    final accessToken = _jwt.sign({
      'sub': '$userId',
      'sid': sessionId,
      'iat': now.millisecondsSinceEpoch ~/ 1000,
      'exp': now.add(accessTokenTtl).millisecondsSinceEpoch ~/ 1000,
    });
    return TokenPair(
      accessToken: accessToken,
      refreshToken: refreshToken,
      expiresIn: accessTokenTtl.inSeconds,
    );
  }

  String _expiry(DateTime now) => dateToJson(now.add(sessionTtl));

  static String _hash(String token) =>
      sha256.convert(utf8.encode(token)).toString();
}
```

</details>

Handler WebSocket przekazuje połączenia do centrum i odrzuca obce originy. Z pliku znika cała pętla obsługi wiadomości z modułu 5.2 (jest teraz w `LiveHub._onMessage`), razem z importami, których już nie potrzebuje. Zmienia się większość pliku, więc pokazujemy go w całości. Nowe są trzy rzeczy:

- parametr `hub`: funkcja przekazana do `webSocketHandler` tylko woła `hub.accept(socket)`,
- parametr `allowedOrigins`, przekazany dalej do `webSocketHandler` (o originach za chwilę),
- pusty zbiór zamieniany na `null`: dla `webSocketHandler` `null` oznacza „bez sprawdzania originu”, czyli dotychczasowe zachowanie, gdy lista CORS jest pusta.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/live_handler.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import '../http/errors.dart';
import 'hub.dart';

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

/// Kanał na żywo pod `/api/live`: protokół obsługuje [hub].
///
/// [pingInterval] to ping na poziomie protokołu WebSocket: wykrywa
/// zerwane połączenia (telefon bez zasięgu nie wyśle „zamykam”).
/// [allowedOrigins] (z CORS, moduł 4.6) ogranicza połączenia
/// z przeglądarek; klienci natywni nie wysyłają nagłówka `Origin`.
Handler liveHandler(
  LiveHub hub, {
  Duration pingInterval = const Duration(seconds: 20),
  Set<String> allowedOrigins = const {},
}) {
  final upgrade = webSocketHandler(
    (WebSocketChannel socket, String? _) => hub.accept(socket),
    pingInterval: pingInterval,
    allowedOrigins: allowedOrigins.isEmpty ? null : allowedOrigins,
  );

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

### Origin

Przeglądarka dołącza do każdego połączenia WebSocket nagłówek `Origin`. Polityka tego samego pochodzenia (moduł 4.6) **nie** obejmuje WebSocketów: skrypt z dowolnej strony może połączyć się z twoim serwerem. Przy uwierzytelnianiu ciasteczkami to klasyczna luka (*Cross-Site WebSocket Hijacking*): przeglądarka dołączyłaby ciasteczko ofiary. Tablica zadań wymaga tokenu w wiadomości, więc zła strona i tak niczego nie odczyta. `allowedOrigins` z listy CORS to druga warstwa: połączenie z obcego originu kończy się `403` przy próbie przejścia na WebSocket. Klienci natywni (CLI, aplikacje mobilne) nie wysyłają `Origin` i są wpuszczani.

## 4. Publikacja z REST-a

Trasy zadań wywołują `onTaskChanged` po każdej **udanej** zmianie, a `buildHandler` przekazuje tam `live.publish`. Zmiana, która się nie udała (walidacja, konflikt wersji, brak uprawnień), nie wywołuje zdarzenia, bo wyjątek przerywa handler wcześniej.

`onTaskChanged` to opcjonalna funkcja zwrotna, tak jak `onTaskDeleted` z modułu 2.5. Trasy zadań nie importują więc `LiveHub` i nie wiedzą o kanale na żywo. Testy tras, które nie przekazują funkcji, działają bez zmian.

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
 /// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
 /// np. jego załączniki.
+/// [onTaskChanged] dostaje każdą udaną zmianę (kanał na żywo, moduł 5.3).
 void addTaskRoutes(
   Router api,
   TaskboardRepository repo, {
   Future<void> Function(int taskId)? onTaskDeleted,
+  Future<void> Function(
+    int projectId,
+    TaskChange change,
+    int taskId,
+    Task? task,
+  )?
+  onTaskChanged,
 }) {
@@ … @@
         final task = await repo.createTask(projectId, input);
+        await onTaskChanged?.call(projectId, TaskChange.created, task.id, task);
         return jsonResponse(
@@ … @@
           final updated = await repo.updateTask(taskId, patch);
           if (updated == null) throw NotFound('Nie ma zadania $id');
+          await onTaskChanged?.call(
+            updated.projectId,
+            TaskChange.updated,
+            updated.id,
+            updated,
+          );
           return jsonResponse(updated.toJson());
@@ … @@
       'DELETE': (Request request, String id) async {
         final taskId = await task(request, id, ProjectRole.editor);
+        final projectId = await repo.projectOfTask(taskId);
         if (!await repo.deleteTask(taskId)) {
           throw NotFound('Nie ma zadania $id');
         }
         await onTaskDeleted?.call(taskId);
+        await onTaskChanged?.call(projectId!, TaskChange.deleted, taskId, null);
         return Response(204);
```

Przy usuwaniu projekt trzeba odczytać **przed** `deleteTask`: po usunięciu zadania nie da się już ustalić, do którego projektu należało. Wykrzyknik w `projectId!` jest bezpieczny, bo `task(...)` sprawdził wcześniej rolę w projekcie zadania, więc zadanie istnieje. Zdarzenie dla usuniętego zadania nie ma treści (`null`), zgodnie z pustą kolumną `task` w dzienniku.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (143 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/task_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/pagination.dart';
import '../http/routing.dart';

/// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
/// np. jego załączniki.
/// [onTaskChanged] dostaje każdą udaną zmianę (kanał na żywo, moduł 5.3).
void addTaskRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
  Future<void> Function(
    int projectId,
    TaskChange change,
    int taskId,
    Task? task,
  )?
  onTaskChanged,
}) {
  /// Identyfikator projektu, w którym użytkownik ma co najmniej [minimum].
  Future<int> project(Request request, String id, ProjectRole minimum) async {
    final projectId = int.parse(id);
    await requireProjectRole(repo, projectId, request.requiredUser, minimum);
    return projectId;
  }

  /// Identyfikator zadania z projektu, w którym użytkownik ma [minimum].
  Future<int> task(Request request, String id, ProjectRole minimum) async {
    final taskId = int.parse(id);
    await requireTaskRole(repo, taskId, request.requiredUser, minimum);
    return taskId;
  }

  api
    ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
      'GET': (Request request, String id) async {
        final projectId = await project(request, id, ProjectRole.viewer);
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
        final projectId = await project(request, id, ProjectRole.editor);
        final input = await readBody(
          request,
          NewTask.fromJson,
          validate: validateNewTask,
        );
        final task = await repo.createTask(projectId, input);
        await onTaskChanged?.call(projectId, TaskChange.created, task.id, task);
        return jsonResponse(
          task.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/tasks/${task.id}'},
        );
      },
    })
    ..methods('/tasks/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final found = await repo.getTask(
          await task(request, id, ProjectRole.viewer),
        );
        if (found == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(found.toJson());
      },
      'PATCH': (Request request, String id) async {
        final taskId = await task(request, id, ProjectRole.editor);
        final patch = await readBody(
          request,
          TaskPatch.fromJson,
          validate: validateTaskPatch,
        );
        try {
          final updated = await repo.updateTask(taskId, patch);
          if (updated == null) throw NotFound('Nie ma zadania $id');
          await onTaskChanged?.call(
            updated.projectId,
            TaskChange.updated,
            updated.id,
            updated,
          );
          return jsonResponse(updated.toJson());
        } on VersionConflict catch (e) {
          throw Conflict(
            'Zadanie zmieniło się w międzyczasie: wysłano wersję '
            '${patch.version}, aktualna to ${e.current.version}',
          );
        }
      },
      'DELETE': (Request request, String id) async {
        final taskId = await task(request, id, ProjectRole.editor);
        final projectId = await repo.projectOfTask(taskId);
        if (!await repo.deleteTask(taskId)) {
          throw NotFound('Nie ma zadania $id');
        }
        await onTaskDeleted?.call(taskId);
        await onTaskChanged?.call(projectId!, TaskChange.deleted, taskId, null);
        return Response(204);
      },
    });
}
```

</details>

Trasy sesji zgłaszają wylogowanie, a `buildHandler` zamyka połączenia jednej sesji albo wszystkich sesji użytkownika. Mechanizm jest ten sam: opcjonalna funkcja `onSessionsRevoked`, wywoływana po unieważnieniu sesji. Drugi argument `null` oznacza „wszystkie sesje użytkownika”. Wywołują ją trzy trasy: wylogowanie, wylogowanie ze wszystkich urządzeń i usunięcie wybranej sesji z listy:

Plik `packages/taskboard_server/lib/src/routes/session_routes.dart`:

```diff
-/// Chronione: zarządzanie własnymi sesjami.
-void addSessionRoutes(Router api, SessionService sessions) {
+/// Chronione: zarządzanie własnymi sesjami. [onSessionsRevoked] dostaje
+/// użytkownika i sesję (`null` = wszystkie jego sesje), np. żeby zamknąć
+/// ich połączenia na żywo.
+void addSessionRoutes(
+  Router api,
+  SessionService sessions, {
+  void Function(int userId, int? sessionId)? onSessionsRevoked,
+}) {
   api
     ..methods('/auth/logout', {
       'POST': (Request request) {
         final user = request.requiredUser;
         sessions.revoke(user.userId, user.sessionId);
+        onSessionsRevoked?.call(user.userId, user.sessionId);
         return Response(204);
       },
     })
     ..methods('/auth/logout-all', {
       'POST': (Request request) {
-        sessions.revokeAll(request.requiredUser.userId);
+        final userId = request.requiredUser.userId;
+        sessions.revokeAll(userId);
+        onSessionsRevoked?.call(userId, null);
         return Response(204);
       },
     })
@@ … @@
     ..methods('/auth/sessions/<id|[0-9]{1,18}>', {
       'DELETE': (Request request, String id) {
-        if (!sessions.revoke(request.requiredUser.userId, int.parse(id))) {
+        final userId = request.requiredUser.userId;
+        if (!sessions.revoke(userId, int.parse(id))) {
           throw NotFound('Nie ma sesji $id');
         }
+        onSessionsRevoked?.call(userId, int.parse(id));
         return Response(204);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/session_routes.dart</code> (122 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/session_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/accounts.dart';
import '../auth/oidc.dart';
import '../auth/sessions.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

/// Publiczne: logowanie (hasłem albo ID tokenem dostawcy) i odświeżanie.
void addLoginRoutes(
  Router api,
  AccountService accounts,
  SessionService sessions, {
  OidcVerifier? oidc,
}) {
  if (oidc != null) {
    api.methods('/auth/oidc', {
      'POST': (Request request) async {
        final body = await readBody(request, OidcLoginRequest.fromJson);
        final identity = await oidc.verify(body.idToken);
        if (identity == null) {
          throw const Unauthorized('Nieprawidłowy token dostawcy tożsamości');
        }
        final user = accounts.loginWithIdentity(identity);
        if (user == null) {
          throw const Unauthorized('Dostawca nie potwierdził adresu e-mail');
        }
        return jsonResponse(sessions.start(user.id, body.device).toJson());
      },
    });
  }
  api
    ..methods('/auth/login', {
      'POST': (Request request) async {
        final login = await readBody(
          request,
          LoginRequest.fromJson,
          validate: (l) => [?validateEmail(l.credentials.email)],
        );
        final result = await accounts.authenticate(
          login.credentials,
          clientKey: request.clientAddress,
        );
        return switch (result) {
          LoginSucceeded(:final user) => jsonResponse(
            sessions.start(user.id, login.device).toJson(),
          ),
          // Ten sam komunikat dla złego adresu i złego hasła (moduł 4.2).
          LoginFailed() => throw const Unauthorized('Zły e-mail lub hasło'),
          LoginThrottled(:final retryAfter) => throw TooManyRequests(
            'Za dużo nieudanych prób logowania',
            retryAfter: retryAfter,
          ),
        };
      },
    })
    ..methods('/auth/refresh', {
      'POST': (Request request) async {
        final body = await readBody(request, RefreshRequest.fromJson);
        final tokens = sessions.refresh(body.refreshToken);
        if (tokens == null) {
          throw const Unauthorized('Sesja wygasła, zaloguj się ponownie');
        }
        return jsonResponse(tokens.toJson());
      },
    });
}

/// Chronione: zarządzanie własnymi sesjami. [onSessionsRevoked] dostaje
/// użytkownika i sesję (`null` = wszystkie jego sesje), np. żeby zamknąć
/// ich połączenia na żywo.
void addSessionRoutes(
  Router api,
  SessionService sessions, {
  void Function(int userId, int? sessionId)? onSessionsRevoked,
}) {
  api
    ..methods('/auth/logout', {
      'POST': (Request request) {
        final user = request.requiredUser;
        sessions.revoke(user.userId, user.sessionId);
        onSessionsRevoked?.call(user.userId, user.sessionId);
        return Response(204);
      },
    })
    ..methods('/auth/logout-all', {
      'POST': (Request request) {
        final userId = request.requiredUser.userId;
        sessions.revokeAll(userId);
        onSessionsRevoked?.call(userId, null);
        return Response(204);
      },
    })
    ..methods('/auth/sessions', {
      'GET': (Request request) {
        final user = request.requiredUser;
        return jsonResponse([
          for (final s in sessions.list(
            user.userId,
            currentSessionId: user.sessionId,
          ))
            s.toJson(),
        ]);
      },
    })
    ..methods('/auth/sessions/<id|[0-9]{1,18}>', {
      'DELETE': (Request request, String id) {
        final userId = request.requiredUser.userId;
        if (!sessions.revoke(userId, int.parse(id))) {
          throw NotFound('Nie ma sesji $id');
        }
        onSessionsRevoked?.call(userId, int.parse(id));
        return Response(204);
      },
    });
}
```

</details>

Obie funkcje zwrotne łączy `buildHandler`. Dostaje nowy wymagany parametr `live` i przekazuje jego metody trasom. Ten sam obiekt trafia do `liveHandler`, razem z listą originów z CORS:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/security_headers.dart';
+import 'live/hub.dart';
 import 'live/live_handler.dart';
@@ buildHandler(...) @@
   required SessionService sessions,
+  required LiveHub live,
   OidcVerifier? oidc,
@@ … @@
   addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
-  addTaskRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
+  addTaskRoutes(
+    protected,
+    repository,
+    onTaskDeleted: attachments.deleteAll,
+    onTaskChanged: (projectId, change, taskId, task) =>
+        live.publish(projectId, change, taskId, task: task),
+  );
   addAttachmentRoutes(protected, repository, attachments);
-  addSessionRoutes(protected, sessions);
+  addSessionRoutes(
+    protected,
+    sessions,
+    onSessionsRevoked: (userId, sessionId) => sessionId == null
+        ? live.closeUser(userId)
+        : live.closeSession(sessionId),
+  );
@@ … @@
     ..methods('/info', {'GET': _info})
-    ..methods('/live', {'GET': liveHandler()})
+    ..methods('/live', {'GET': liveHandler(live, allowedOrigins: corsOrigins)})
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (126 linii)</summary>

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

Centrum powstaje w `main` (i w `dev.dart`), bo w module 8.1 serwer będzie zamykał jego połączenia przy wyłączaniu. `LiveHub` potrzebuje repozytorium, więc `SqliteRepository` trafia do zmiennej, z której korzystają i centrum, i `buildHandler`:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
+  final repository = SqliteRepository(db);
   final oidc = oidcVerifierFor(config);
+  final live = LiveHub(repository, sessions, EventLog(db));
   final handler = buildHandler(
-    repository: SqliteRepository(db),
+    repository: repository,
     attachments: AttachmentStore(config.dataDir),
     accounts: accounts,
     sessions: sessions,
+    live: live,
     oidc: oidc,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (97 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/security_headers.dart';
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

  SecurityContext? tls;
  if (config.tls) {
    try {
      tls = SecurityContext()
        ..useCertificateChain(config.tlsCert!)
        ..usePrivateKey(config.tlsKey!);
    } on Exception catch (e) {
      stderr.writeln('Błędna konfiguracja TLS: $e');
      exitCode = 78;
      return;
    }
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

  final accounts = AccountService(
    db,
    hasher: PasswordHasher(),
    mailer: FileMailer('${config.dataDir}/outbox'),
    publicUrl: config.publicUrl,
  );
  final sessions = SessionService(
    db,
    JwtSigner(
      loadOrCreateSecret(config.tokenSecret, '${config.dataDir}/token.secret'),
    ),
  );
  final repository = SqliteRepository(db);
  final oidc = oidcVerifierFor(config);
  final live = LiveHub(repository, sessions, EventLog(db));
  final handler = buildHandler(
    repository: repository,
    attachments: AttachmentStore(config.dataDir),
    accounts: accounts,
    sessions: sessions,
    live: live,
    oidc: oidc,
    corsOrigins: config.corsOrigins,
    rateLimiter: config.rateLimitPerMinute == 0
        ? null
        : TokenBuckets(
            capacity: config.rateLimitPerMinute,
            refillPerSecond: config.rateLimitPerMinute / 60,
          ),
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
    tls: config.tls,
  );
  final server = await shelf_io.serve(
    handler,
    config.host,
    config.port,
    securityContext: tls,
    poweredByHeader: null, // nie ogłaszamy, na czym działa serwer
  );
  final scheme = tls == null ? 'http' : 'https';
  print('Serwer nasłuchuje na $scheme://${server.address.host}:${server.port}');

  if (config.httpRedirectPort case final port?) {
    await shelf_io.serve(redirectToHttps(server.port), config.host, port);
    print('Przekierowanie http://${server.address.host}:$port → HTTPS');
  }
}
```

</details>

W trybie deweloperskim repozytorium było w zmiennej już wcześniej, więc dochodzi samo centrum. Przy okazji `dev.dart` nadrabia zaległość: moduł 4.6 dodał listę CORS i limit żądań tylko w `bin/server.dart`, a serwer deweloperski ich nie przekazywał. Teraz lista CORS decyduje też o tym, kto może połączyć się z kanałem na żywo, więc oba serwery dostają te same ustawienia:

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
   final oidc = oidcVerifierFor(config);
+  final live = LiveHub(repository, sessions, EventLog(db));
   Handler build() => buildHandler(
     repository: repository,
     attachments: attachments,
     accounts: accounts,
     sessions: sessions,
+    live: live,
     oidc: oidc,
+    corsOrigins: config.corsOrigins,
+    rateLimiter: config.rateLimitPerMinute == 0
+        ? null
+        : TokenBuckets(
+            capacity: config.rateLimitPerMinute,
+            refillPerSecond: config.rateLimitPerMinute / 60,
+          ),
     publicDir: config.publicDir,
```

Centrum powstaje poza funkcją `build`, tak jak baza i magazyn plików, więc przeładowanie kodu nie gubi listy połączeń.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (63 linii)</summary>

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
  final accounts = AccountService(
    db,
    hasher: PasswordHasher(),
    mailer: FileMailer('${config.dataDir}/outbox'),
    publicUrl: config.publicUrl,
  );
  final sessions = SessionService(
    db,
    JwtSigner(
      loadOrCreateSecret(config.tokenSecret, '${config.dataDir}/token.secret'),
    ),
  );
  final oidc = oidcVerifierFor(config);
  final live = LiveHub(repository, sessions, EventLog(db));
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    accounts: accounts,
    sessions: sessions,
    live: live,
    oidc: oidc,
    corsOrigins: config.corsOrigins,
    rateLimiter: config.rateLimitPerMinute == 0
        ? null
        : TokenBuckets(
            capacity: config.rateLimitPerMinute,
            refillPerSecond: config.rateLimitPerMinute / 60,
          ),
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

`dev.dart` korzysta tylko z publicznego API pakietu, więc biblioteka eksportuje nowe klasy. `TokenBuckets` eksportuje już od modułu 4.6:

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/http/rate_limit.dart' show TokenBuckets;
+export 'src/live/event_log.dart';
+export 'src/live/hub.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (22 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/auth/accounts.dart' show AccountService;
export 'src/auth/mailer.dart';
export 'src/auth/jwt.dart';
export 'src/auth/oidc.dart' show OidcVerifier;
export 'src/auth/oidc_setup.dart';
export 'src/auth/passwords.dart' show PasswordHasher;
export 'src/auth/secret.dart';
export 'src/auth/sessions.dart' show SessionService, AuthUser;
export 'src/app.dart';
export 'src/config.dart';
export 'src/data/database.dart';
export 'src/data/migrations.dart' show migrate;
export 'src/data/repository.dart';
export 'src/data/sqlite_repository.dart';
export 'src/files/attachment_store.dart' show AttachmentStore;
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
export 'src/http/rate_limit.dart' show TokenBuckets;
export 'src/live/event_log.dart';
export 'src/live/hub.dart';
```

</details>

## 5. Testy

`buildHandler` wymaga teraz `live`, więc pomocnicza funkcja `testHandler` musi go dostarczyć. Przyjmuje opcjonalny `live`, a gdy test go nie poda, tworzy zwykłe centrum. Repozytorium i sesje trafiają do zmiennych, bo korzystają z nich i `buildHandler`, i domyślne centrum. Dzięki temu wszystkie dotychczasowe testy działają bez zmian:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   OidcVerifier? oidc,
+  LiveHub? live,
   Mailer? mailer,
@@ … @@
   final database = db ?? testDatabase();
+  final repo = repository ?? SqliteRepository(database);
+  final allSessions = sessions ?? testSessions(database);
   return buildHandler(
-    repository: repository ?? SqliteRepository(database),
+    repository: repo,
     attachments: AttachmentStore(
       Directory.systemTemp.createTempSync('taskboard_test').path,
     ),
     accounts: accounts ?? testAccounts(database, mailer: mailer),
-    sessions: sessions ?? testSessions(database),
+    sessions: allSessions,
+    live: live ?? LiveHub(repo, allSessions, EventLog(database)),
     oidc: oidc,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (110 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/helpers.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/auth/login_throttle.dart';
import 'package:taskboard_server/src/auth/passwords.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Świeża baza SQLite w pamięci, ze schematem.
Database testDatabase() {
  final db = openDatabase(':memory:');
  migrate(db);
  return db;
}

SqliteRepository testRepository([Database? db]) =>
    SqliteRepository(db ?? testDatabase());

/// Mailer do testów: zamiast wysyłać, zapamiętuje wiadomości.
class MemoryMailer implements Mailer {
  final sent = <Email>[];

  @override
  Future<void> send(Email email) async => sent.add(email);
}

/// Konta z tanimi parametrami Argon2 (testy nie czekają po 100 ms).
AccountService testAccounts(
  Database db, {
  Mailer? mailer,
  LoginThrottle? throttle,
  DateTime Function()? now,
}) => AccountService(
  db,
  hasher: PasswordHasher(Argon2Params.forTests),
  mailer: mailer ?? MemoryMailer(),
  throttle: throttle,
  now: now,
);

/// Sesje ze stałym, testowym sekretem.
SessionService testSessions(Database db, {DateTime Function()? now}) =>
    SessionService(db, JwtSigner(List.filled(32, 7)), now: now);

/// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
/// katalogu tymczasowym.
Handler testHandler({
  Database? db,
  TaskboardRepository? repository,
  AccountService? accounts,
  SessionService? sessions,
  OidcVerifier? oidc,
  LiveHub? live,
  Mailer? mailer,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
  Set<String> corsOrigins = const {},
  TokenBuckets? rateLimiter,
}) {
  final database = db ?? testDatabase();
  final repo = repository ?? SqliteRepository(database);
  final allSessions = sessions ?? testSessions(database);
  return buildHandler(
    repository: repo,
    attachments: AttachmentStore(
      Directory.systemTemp.createTempSync('taskboard_test').path,
    ),
    accounts: accounts ?? testAccounts(database, mailer: mailer),
    sessions: allSessions,
    live: live ?? LiveHub(repo, allSessions, EventLog(database)),
    oidc: oidc,
    publicDir: publicDir,
    maxBodyBytes: maxBodyBytes,
    tls: tls,
    corsOrigins: corsOrigins,
    rateLimiter: rateLimiter,
  );
}

/// Zakłada konto i zwraca token dostępu do niego.
Future<String> loginAs(
  Database db,
  SessionService sessions, {
  String email = 'test@example.com',
}) async {
  await testAccounts(db)
      .register(Credentials(email: email, password: 'hasło testowe 123'));
  final userId =
      db.select('SELECT id FROM users WHERE email = ?', [email]).single['id']
          as int;
  return sessions.start(userId, 'test').accessToken;
}

/// Handler, który do każdego żądania dokłada token zalogowanego
/// użytkownika: wygodny dla testów, które nie dotyczą uwierzytelniania.
Future<Handler> loggedInHandler({int maxBodyBytes = 10 * 1024 * 1024}) async {
  final db = testDatabase();
  final sessions = testSessions(db);
  final handler = testHandler(
    db: db,
    sessions: sessions,
    maxBodyBytes: maxBodyBytes,
  );
  final token = await loginAs(db, sessions);
  return (Request request) =>
      handler(request.change(headers: {'authorization': 'Bearer $token'}));
}
```

</details>

`LiveClient` w testach opakowuje połączenie w `StreamIterator` z typowanymi wiadomościami, a `next()` zwraca `null`, gdy serwer zamknął połączenie. Test limitu czasu używa centrum z `authTimeout` równym 300 ms, żeby nie czekać 5 sekund.

Nowy plik testów uruchamia prawdziwy serwer na wolnym porcie (`shelf_io.serve(..., 0)`), bo bez sieci nie da się nawiązać połączenia WebSocket. Zmiany zadań robi przez prawdziwe żądania REST (funkcja pomocnicza `rest`), więc sprawdza całą drogę z sekcji 4. W `setUp` Ala zakłada projekt, dodaje Olka jako edytora i tworzy zadanie „Mleko”, które jest zdarzeniem numer 1. Testy po kolei:

| Test | Sprawdza |
|------|----------|
| brak uwierzytelnienia w czasie: `4408` | licznik czasu w `accept` (sekcja 3) |
| zły token, subskrypcja przed uwierzytelnieniem: `4401` | gałęzie `Authenticate` i `... when user == null` |
| zmiana przez REST trafia do subskrybentów | `onTaskChanged` → `publish`, numery `seq`, puste `task` przy usunięciu |
| cudzy projekt: `not_found` | sprawdzenie roli przy `subscribe` |
| wylogowanie zamyka połączenie tej sesji | `onSessionsRevoked` → `closeSession` |
| usunięty z projektu przestaje dostawać zdarzenia | sprawdzenie roli w `publish` |
| połączenie z obcego originu jest odrzucane | `allowedOrigins` w `liveHandler` |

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
    final hub = LiveHub(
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
}
```

Test „usunięty z projektu przestaje dostawać zdarzenia” sprawdza brak wiadomości sprytnie: po zmianie zadania wysyła `ping`. Jeśli pierwszą odpowiedzią jest `pong`, zdarzenie nie przyszło. Czekanie „czy coś przyjdzie w ciągu sekundy” byłoby wolniejsze i mniej pewne.

```
00:05 +173: All tests passed!
```

## 6. Klient i sprawdzenie

CLI dostaje polecenie `watch <projekt>`. Przed połączeniem wykonuje zwykłe żądanie REST, które sprawdza dostęp i w razie potrzeby odświeża token (moduł 4.3), a potem przechodzi przez protokół: `welcome` → `authenticate` → `authenticated` → `subscribe` → zdarzenia.

Każda wiadomość serwera trafia do `switch`, który odpowiada na kolejny krok protokołu albo wypisuje zdarzenie. Pętla `await for` kończy się, gdy serwer zamknie połączenie. Wtedy CLI wypisuje kod i powód zamknięcia, np. `4401 Wylogowano`:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
-  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi''';
+  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi
+  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)''';
@@ … @@
       print('Dołączono ${attachment.name} (${attachment.size} B)');
+    case ['watch', final id]:
+      final projectId = int.parse(id);
+      // Zwykłe żądanie przed połączeniem: sprawdza dostęp i w razie
+      // potrzeby odświeża token (moduł 4.3).
+      await api.listMembers(projectId);
+      final tokens = await api.tokens.read();
+      final socket = connectLive(
+        Uri.parse(args.option('server')!),
+        caFile: args.option('ca'),
+      );
+      void send(ClientMessage m) => socket.sink.add(jsonEncode(m.toJson()));
+      await for (final data in socket.stream) {
+        switch (ServerMessage.fromJson(jsonDecode(data as String))) {
+          case Welcome():
+            send(Authenticate(tokens!.accessToken));
+          case Authenticated():
+            send(Subscribe(projectId));
+          case Subscribed(:final lastSeq):
+            print(
+              'Obserwuję projekt $projectId (ostatnie zdarzenie: $lastSeq)',
+            );
+          case TaskChanged(
+            :final seq,
+            :final change,
+            :final taskId,
+            :final task,
+          ):
+            print(
+              '#$seq ${change.name} zadanie $taskId'
+              '${task == null ? '' : ': ${task.title} [${task.done ? 'x' : ' '}]'}',
+            );
+          case LiveError(:final code, :final message):
+            print('Błąd: $code $message');
+          case Pong() || ResyncRequired() || UnknownServerMessage():
+            break;
+        }
+      }
+      print('Połączenie zamknięte: ${socket.closeCode} ${socket.closeReason}');
     case ['live-ping', ...final rest]:
```

Wiadomości, na które `watch` nie musi reagować, są wymienione jawnie w ostatniej gałęzi. `ServerMessage` to klasa zapieczętowana (moduł 5.2), więc bez tej gałęzi `switch` by się nie skompilował. `ResyncRequired` obsłużymy w module 5.4. Ten prosty klient nie łączy się ponownie po zerwaniu połączenia ani nie odświeża tokenu w trakcie obserwacji. Tym też zajmie się moduł 5.4.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (336 linii)</summary>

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
      // Zwykłe żądanie przed połączeniem: sprawdza dostęp i w razie
      // potrzeby odświeża token (moduł 4.3).
      await api.listMembers(projectId);
      final tokens = await api.tokens.read();
      final socket = connectLive(
        Uri.parse(args.option('server')!),
        caFile: args.option('ca'),
      );
      void send(ClientMessage m) => socket.sink.add(jsonEncode(m.toJson()));
      await for (final data in socket.stream) {
        switch (ServerMessage.fromJson(jsonDecode(data as String))) {
          case Welcome():
            send(Authenticate(tokens!.accessToken));
          case Authenticated():
            send(Subscribe(projectId));
          case Subscribed(:final lastSeq):
            print(
              'Obserwuję projekt $projectId (ostatnie zdarzenie: $lastSeq)',
            );
          case TaskChanged(
            :final seq,
            :final change,
            :final taskId,
            :final task,
          ):
            print(
              '#$seq ${change.name} zadanie $taskId'
              '${task == null ? '' : ': ${task.title} [${task.done ? 'x' : ' '}]'}',
            );
          case LiveError(:final code, :final message):
            print('Błąd: $code $message');
          case Pong() || ResyncRequired() || UnknownServerMessage():
            break;
        }
      }
      print('Połączenie zamknięte: ${socket.closeCode} ${socket.closeReason}');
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

</details>

Ala obserwuje projekt w jednym terminalu, a Olek (edytor) zmienia zadania w drugim:

```bash
# terminal Ali
dart run taskboard_client watch 1
# terminal Olka
dart run taskboard_client task-add 1 'Wynieść śmieci'
dart run taskboard_client task-done 1
dart run taskboard_client task-rm 2
# terminal Ali, drugie okno
dart run taskboard_client logout
```

W terminalu Ali:

```
Obserwuję projekt 1 (ostatnie zdarzenie: 1)
#2 created zadanie 2: Wynieść śmieci [ ]
#3 updated zadanie 1: Mleko [x]
#4 deleted zadanie 2
Połączenie zamknięte: 4401 Wylogowano
```

Zdarzenie 1 to utworzenie „Mleko” przed rozpoczęciem obserwacji. Wylogowanie Ali zamknęło jej połączenie na żywo w tej samej chwili.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Uwierzytelnianie | pierwsza wiadomość `authenticate` z tokenem dostępu, w ciągu 5 s | Przeglądarkowe API WebSocket nie ustawi nagłówka `Authorization`. |
| Token w adresie (`?token=`) | nie | Adresy trafiają do logów serwerów i proxy. |
| Brak uwierzytelnienia | zamknięcie `4408` po czasie, `4401` przy złym tokenie | Niezalogowane połączenia nie mogą wisieć w nieskończoność. |
| Subskrypcja | `subscribe` sprawdza rolę jak REST | Cudzy projekt: `not_found`, jak `404` w REST. |
| Rozsyłanie | `LiveHub.publish` wywoływane z tras REST po udanej zmianie | Uprawnienia odbiorcy sprawdzane przy **każdym** zdarzeniu. |
| Wylogowanie | trasy sesji zamykają połączenia sesji albo użytkownika | Bez tego wylogowany telefon dalej dostaje dane. |
| Origin | `allowedOrigins` z listy CORS | Klienci natywni nie wysyłają `Origin` i są wpuszczani. |
| Dziennik | tabela `task_events` z `seq INTEGER PRIMARY KEY AUTOINCREMENT` | Numery nigdy się nie powtarzają. |

## Podsumowanie

- WebSocket uwierzytelniamy pierwszą wiadomością z tokenem, z limitem czasu. Nie tokenem w adresie.
- `LiveHub` trzyma stan połączeń i obserwowanych projektów, a sprząta w `onDone`.
- Zmiany z REST-a trafiają do subskrybentów przez `publish`, z kontrolą sesji i roli przy każdym zdarzeniu.
- Wylogowanie zamyka połączenia. Origin z listy CORS chroni przed połączeniami z obcych stron.
- Zdarzenia mają trwały, rosnący numer w dzienniku `task_events`.

---

## Ćwiczenia

### Ćwiczenie 1: Kto co zobaczy? (Przewidź wynik)

Ala (właścicielka) i Olek (`viewer`) obserwują projekt 1. Ewa nie należy do projektu i próbuje go subskrybować. Kolejno:

1. Ala zmienia tytuł zadania 1.
2. Olek próbuje oznaczyć zadanie 1 jako zrobione.
3. Ala usuwa Olka z projektu i zmienia zadanie 1 ponownie.
4. Ala wylogowuje się ze wszystkich urządzeń.

Co dostanie każde połączenie?

<details><summary>Odpowiedź</summary>

- Ewa: `error` `not_found` przy subskrypcji, potem nic.
- 1: Ala i Olek dostają `taskChanged` (`updated`).
- 2: Olek dostaje z REST-a `403`. Zdarzenia nie ma, bo zmiana się nie udała.
- 3: Ala dostaje `taskChanged`. Olek nie: przy publikacji hub stwierdza brak roli i usuwa projekt z jego subskrypcji. Połączenie Olka trwa, bo może obserwować inne projekty.
- 4: połączenie Ali (i wszystkie jej inne urządzenia) zamyka się kodem `4401` „Wylogowano”.

</details>

### Ćwiczenie 2: Prostszy hub (Znajdź błąd)

```dart nocheck
final clients = <WebSocketChannel>[];

Handler live() => webSocketHandler((WebSocketChannel ws, _) {
  final token = ws.protocol; // ...albo z adresu: ?token=
  clients.add(ws);
});

Future<void> publish(TaskChanged event) async {
  for (final ws in clients) {
    ws.sink.add(jsonEncode(event.toJson()));
  }
}
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Brak sprawdzenia tokenu i uprawnień:** każde zdarzenie trafia do każdego połączenia, także do niezalogowanych i do członków innych projektów. To IDOR w czasie rzeczywistym.
2. **Brak sprzątania:** połączenia nigdy nie są usuwane z listy, więc mamy wyciek pamięci i wysyłanie do zamkniętych kanałów.
3. **Brak subskrypcji:** wszyscy dostają wszystko, a przy większej liczbie projektów to dużo zbędnego ruchu.
4. **Token w adresie albo w `Sec-WebSocket-Protocol`:** ryzyko wycieku przez logi (sekcja 1).
5. **Brak reakcji na wylogowanie i wygaśnięcie sesji:** dane płyną do urządzenia, które powinno stracić dostęp.

</details>

### Ćwiczenie 3: Usunięcie projektu (Zadanie)

Gdy właściciel usuwa projekt, obserwujący go klienci nic nie wiedzą: ich subskrypcja zostaje, a lista zadań na ekranie jest już nieaktualna. Zaprojektuj rozwiązanie. Jakie wiadomości, gdzie publikować i co z dziennikiem zdarzeń usuniętego projektu?

<details><summary>Propozycja rozwiązania</summary>

- Nowa wiadomość serwera `projectDeleted {projectId}`, zgodna wstecz (moduł 5.2). Stara aplikacja ją zignoruje i dowie się o usunięciu przy najbliższym żądaniu REST (`404`).
- `DELETE /projects/{id}`: po udanym usunięciu `live.projectDeleted(projectId)`. Hub wysyła wiadomość subskrybentom i usuwa projekt z ich subskrypcji. Uprawnień nie da się już sprawdzić, bo członkostwo zniknęło razem z projektem, więc lista odbiorców musi pochodzić z subskrypcji, a nie z bazy.
- Dziennik: zdarzenia usuniętego projektu są bezużyteczne. Można je usunąć w tej samej transakcji co projekt albo zostawić sprzątaniu z modułu 8.3. Wpis „projekt usunięty” w osobnej tabeli przyda się synchronizacji offline (moduł 6.2), żeby urządzenie, które było offline, usunęło projekt u siebie.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Protokół wiadomości w `shared`](02-protokol.md) · **Następny moduł:** [Ponowne łączenie i nadrabianie](04-nadrabianie.md) · [Spis treści](../README.md)
