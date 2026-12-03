---
id: "8.1"
title: "Logi, monitoring i zamykanie"
difficulty: "intermediate"
section: "08-production"
prerequisites:
  - "Testy integracyjne"
---

# 8.1 Logi, monitoring i zamykanie

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Testy integracyjne](../07-testing/02-testy-integracyjne.md)
- **Cele nauki:**
  1. Pisać logi strukturalne: stały komunikat i pola, w JSON dla maszyn i w tekście dla ludzi
  2. Odróżniać logi techniczne od logu audytowego i zapisywać zdarzenia ważne dla bezpieczeństwa
  3. Rozdzielić sprawdzenie „proces żyje” (`/health`) od „mogę przyjmować ruch” (`/ready`)
  4. Zamykać serwer porządnie: dokończyć żądania, zamknąć kanały na żywo, zatrzymać zadania w tle, zamknąć bazę
  5. Unikać logowania sekretów

---

## 1. Logi dla ludzi i dla maszyn

Dotąd serwer pisał logi przez `logRequests` z shelf:

```
2026-12-03T22:27:20.915976  0:00:00.062926 POST    [401] /api/auth/login
```

Czytelne dla człowieka, ale kłopotliwe, gdy logów jest milion dziennie, a pytanie brzmi: „ile żądań logowania skończyło się `401` w ostatniej godzinie i z jakich adresów?”. Brakuje w nich też numeru żądania (`x-request-id`, moduł 1.2), który klient widzi w treści błędu. Bez niego nie da się znaleźć w logu żądania, o które pyta użytkownik.

**Logi strukturalne** zapisują zdarzenie jako stały komunikat i nazwane pola. W produkcji jako JSON, po jednej linii na zdarzenie:

```json
{"time":"2026-12-03T22:28:33.511413Z","level":"info","msg":"request","method":"POST","path":"/api/projects/1/tasks","status":201,"ms":9.794,"requestId":"24a957a96cdf0c633bb7a5e596eedd58","ip":"127.0.0.1"}
```

Systemy zbierania logów (Loki, Elasticsearch, CloudWatch, a lokalnie choćby `jq`) filtrują po polach: `status >= 500`, `requestId = "…"`, `msg = "login.failed"`. Na serwerze deweloperskim ten sam logger pisze tekst:

```
2026-12-03T22:27:20.915976Z INFO    request method=POST path=/api/auth/login status=401 ms=62.926 requestId=3d06d1cd3448dd7ef80f9e6b79d8867d ip=127.0.0.1
```

Logi idą na standardowe wyjście, a nie do pliku. Ich zbieranie, rotacja i przechowywanie to zadanie środowiska (systemd, Docker, platforma chmurowa, moduł 8.3), a nie aplikacji.

Logi to pierwsza z kilku rzeczy, których serwer potrzebuje w produkcji. Pozostałe wynikają z tego, że tam serwerem zarządza środowisko: regularnie sprawdza, czy proces żyje, decyduje, czy kierować do niego ruch, i zatrzymuje go przy każdym wdrożeniu nowej wersji. Serwer musi umieć na te pytania odpowiedzieć, a zatrzymany nie może gubić żądań, które właśnie obsługuje.

### Co zbudujemy

1. **Logi strukturalne** (sekcja 1): klasa `Logger` z formatem tekstowym i JSON, linia logu dla każdego żądania z `requestId` (zamiast `logRequests` z shelf) i nieobsłużone wyjątki w tym samym formacie.
2. **Log audytowy** (sekcja 2): tabela `audit_log`, zapis zdarzeń ważnych dla bezpieczeństwa jedną linią w trasach i `GET /api/audit` z aktywnością na koncie.
3. **`/ready` obok `/health`** (sekcja 3): osobna odpowiedź na pytanie „czy mogę teraz przyjmować ruch”.
4. **Porządne zamykanie** (sekcja 4): `bin/server.dart` czeka na `SIGTERM` albo Ctrl+C i zamyka serwer w ustalonej kolejności.
5. **Testy i sprawdzenie na żywo** (sekcje 5–6): testy loggera, audytu i `/ready`, test procesu wysyłający `SIGTERM` i polecenie `activity` w CLI.

Nowe są cztery pliki w katalogu `lib/src/observability/` i jeden plik testów. Pozostałe pliki zmieniają się zwykle o kilka linii: import, nowy parametr, jedno wywołanie `request.audit(...)`.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

### Logger

Klasa `Logger` jest celowo mała:

- **cztery poziomy** (`debug`, `info`, `warning`, `error`) i próg `minimum`: wpisy poniżej progu są pomijane,
- **dwa formaty** w jednej metodzie `log`: JSON (`json: true`) albo tekst z polami `klucz=wartość`; pola o wartości `null` są w obu pomijane,
- **wstrzykiwane `write` i `now`**: domyślnie `stdout.writeln` i bieżący czas UTC, w testach lista linii i stały czas,
- **`Logger.silent()`**, który niczego nie wypisuje (dla testów).

W JSON wartości, których `jsonEncode` nie umie zapisać (wyjątek, ślad stosu), zamienia na tekst funkcja `toEncodable`. Liczby i listy zostają liczbami i listami, więc da się po nich filtrować.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/observability/logger.dart
import 'dart:convert';
import 'dart:io';

enum Level { debug, info, warning, error }

/// Logi serwera na standardowe wyjście: jedna linia na zdarzenie.
///
/// Format `json` jest dla maszyn (zbieranie logów, wyszukiwanie po polach),
/// `text` dla ludzi przy pracy lokalnej. Treść to krótki, stały komunikat
/// i pola: `log.info('request', {'status': 200})`, a nie
/// `log.info('żądanie zakończone statusem 200')`. Po stałym komunikacie
/// łatwo filtrować, a po polach liczyć.
class Logger {
  final Level minimum;
  final bool json;
  final void Function(String line) _write;
  final DateTime Function() _now;

  Logger({
    this.minimum = Level.info,
    this.json = false,
    void Function(String line)? write,
    DateTime Function()? now,
  }) : _write = write ?? stdout.writeln,
       _now = now ?? (() => DateTime.now().toUtc());

  /// Logger, który niczego nie wypisuje (testy).
  factory Logger.silent() => Logger(write: (_) {});

  void debug(String message, [Map<String, Object?> fields = const {}]) =>
      log(Level.debug, message, fields);
  void info(String message, [Map<String, Object?> fields = const {}]) =>
      log(Level.info, message, fields);
  void warning(String message, [Map<String, Object?> fields = const {}]) =>
      log(Level.warning, message, fields);
  void error(String message, [Map<String, Object?> fields = const {}]) =>
      log(Level.error, message, fields);

  void log(Level level, String message, Map<String, Object?> fields) {
    if (level.index < minimum.index) return;
    final time = _now().toIso8601String();
    if (json) {
      _write(
        jsonEncode(
          {
            'time': time,
            'level': level.name,
            'msg': message,
            for (final MapEntry(:key, :value) in fields.entries) key: ?value,
          },
          // Czego JSON nie zna (wyjątek, ślad stosu, data), staje się tekstem.
          toEncodable: (value) => '$value',
        ),
      );
    } else {
      final extra = [
        for (final MapEntry(:key, :value) in fields.entries)
          if (value != null) '$key=$value',
      ];
      _write(
        [
          time,
          level.name.toUpperCase().padRight(7),
          message,
          ...extra,
        ].join(' '),
      );
    }
  }
}
```

> **Pułapka:** `log.info('Użytkownik $email zalogował się z $ip')` wygląda wygodnie, ale każde zdarzenie ma wtedy inny komunikat. Nie da się ich policzyć ani wyszukać po adresie bez wyrażeń regularnych. Stały komunikat (`'login.succeeded'`) i pola (`{'ip': ip}`) dają to za darmo.

### Log żądań

Middleware `requestLog` zastępuje `logRequests` z shelf. Uruchamia stoper, przekazuje żądanie dalej i po odpowiedzi zapisuje jedną linię `request` z metodą, ścieżką, statusem, czasem w milisekundach, numerem żądania i adresem klienta:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/observability/request_log.dart
import 'package:shelf/shelf.dart';

import '../http/authentication.dart';
import '../http/middleware.dart';
import 'logger.dart';

/// Jedna linia logu na żądanie: metoda, ścieżka, status, czas, numer
/// żądania i adres klienta. Zastępuje `logRequests` z shelf, który pisze
/// tekst bez numeru żądania i pomija połączenia przejęte (WebSocket).
///
/// Nigdy nie logujemy nagłówków ani treści: są w nich tokeny i hasła.
Middleware requestLog(Logger log) {
  return (Handler inner) {
    return (Request request) async {
      final stopwatch = Stopwatch()..start();
      void write(int status) => log.info('request', {
        'method': request.method,
        'path': request.requestedUri.path,
        'status': status,
        'ms': stopwatch.elapsedMicroseconds / 1000,
        'requestId': request.requestId,
        'ip': request.clientAddress,
      });
      try {
        final response = await inner(request);
        write(response.statusCode);
        return response;
      } on HijackException {
        write(101); // połączenie przejęte, np. WebSocket
        rethrow;
      }
    };
  };
}
```

`requestLog` stoi zaraz za `requestId` (żeby znać numer żądania) i przed obsługą błędów (żeby widzieć status `500`). Połączenia przejęte przez WebSocket zapisuje ze statusem `101`. `logRequests` z shelf je pomijał, bo przejęcie sygnalizowane jest wyjątkiem (moduł 5.1).

> **Pułapka:** nigdy nie loguj nagłówków ani treści żądań. `Authorization` zawiera token, który pozwala działać jako użytkownik, a treść logowania zawiera hasło. Logi trafiają do innych systemów, mają inne uprawnienia dostępu i żyją dłużej niż sesje. Test procesu w module 7.2 sprawdza teraz, że w logu nie ma ani hasła, ani słowa `Bearer`.

Obsługa błędów pisze nieobsłużone wyjątki tym samym loggerem, z numerem żądania i śladem stosu. Dotąd był to tekst sklejony w jedno zdanie na stderr, teraz to wpis `unhandled` z polami:

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
 import 'package:taskboard_shared/taskboard_shared.dart';
 
+import '../observability/logger.dart';
 import 'middleware.dart';
@@ errorHandling(...) @@
 /// [ApiError] to błąd klienta; każdy inny wyjątek to `500`, a szczegóły
-/// trafiają tylko do logu serwera.
-Middleware errorHandling() {
+/// trafiają tylko do logu serwera ([log], domyślnie na stderr).
+Middleware errorHandling({Logger? log}) {
+  final logger = log ?? Logger(write: stderr.writeln);
   return (Handler inner) {
@@ … @@
       } catch (error, stack) {
-        stderr.writeln(
-          '[${request.requestId}] ${request.method} '
-          '${request.requestedUri.path}: $error\n$stack',
-        );
+        logger.error('unhandled', {
+          'requestId': request.requestId,
+          'method': request.method,
+          'path': request.requestedUri.path,
+          'error': error,
+          'stack': stack,
+        });
         return problemResponse(
```

Parametr `log` jest opcjonalny. Bez niego `errorHandling` tworzy logger tekstowy piszący na stderr, tak jak dotąd. Klient nadal dostaje tylko ogólny `500` z numerem żądania, a szczegóły zostają w logu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (156 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/errors.dart
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../observability/logger.dart';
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

/// Wersja aplikacji klienta jest starsza niż minimalna (moduł 6.1).
final class UpgradeRequired extends ApiError {
  const UpgradeRequired(super.detail);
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
    UpgradeRequired() => (
      426,
      upgradeRequiredType,
      'Wymagana aktualizacja aplikacji',
    ),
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
/// trafiają tylko do logu serwera ([log], domyślnie na stderr).
Middleware errorHandling({Logger? log}) {
  final logger = log ?? Logger(write: stderr.writeln);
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
        logger.error('unhandled', {
          'requestId': request.requestId,
          'method': request.method,
          'path': request.requestedUri.path,
          'error': error,
          'stack': stack,
        });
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

## 2. Log audytowy

Logi techniczne odpowiadają na pytanie „co robił serwer” i żyją kilka tygodni. **Log audytowy** odpowiada na pytanie „kto, co, kiedy i skąd” w sprawach ważnych dla bezpieczeństwa i jest częścią danych aplikacji:

- kto i kiedy dał Olkowi dostęp do projektu?
- z jakich adresów logowano się na moje konto?
- czy ktoś próbował zgadnąć hasło Ali?

Trafia do bazy (migracja 11), bez kluczy obcych: wpis o usunięciu projektu musi przetrwać usunięcie projektu.

### Tabela `audit_log`

Każdy wpis to odpowiedź na „kto, co, kiedy i skąd”: `user_id`, `action` (stała nazwa zdarzenia, np. `login.failed`), `at`, `ip`. Do tego `target`, czyli czego zdarzenie dotyczy (`project:1`, `session:7`), `details` z dodatkowymi polami zapisanymi jako JSON i `request_id`, który łączy wpis z linią w logu technicznym.

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
     WHERE sent_at IS NULL AND failed_at IS NULL;
   ''',
+
+  // 11: log audytowy: kto, co, kiedy i skąd (bez kluczy obcych: wpis
+  // musi przetrwać usunięcie użytkownika czy projektu)
+  '''
+  CREATE TABLE audit_log (
+    id INTEGER PRIMARY KEY,
+    at TEXT NOT NULL,
+    user_id INTEGER,
+    action TEXT NOT NULL,
+    target TEXT,
+    details TEXT,
+    ip TEXT,
+    request_id TEXT
+  ) STRICT;
+  CREATE INDEX audit_log_by_user ON audit_log (user_id, id);
+  ''',
 ];
```

`user_id` może być `null`: nieudana próba logowania na nieistniejący adres też jest zdarzeniem wartym zapisu, choć nie należy do żadnego konta. Indeks `(user_id, id)` obsługuje jedyne zapytanie, które zadaje aplikacja: najnowsze wpisy jednego użytkownika.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (237 linii)</summary>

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

  // 8: do którego numeru usunięto dziennik zmian (jeden wiersz)
  '''
  CREATE TABLE event_log_state (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    pruned_through INTEGER NOT NULL
  ) STRICT;
  INSERT INTO event_log_state VALUES (1, 0);
  ''',

  // 9: odpowiedzi zapamiętane dla kluczy idempotencji
  '''
  CREATE TABLE idempotency_keys (
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    key TEXT NOT NULL,
    request_hash TEXT NOT NULL,
    status INTEGER,
    headers TEXT,
    body BLOB,
    created_at TEXT NOT NULL,
    PRIMARY KEY (user_id, key)
  ) STRICT;
  CREATE INDEX idempotency_keys_by_age ON idempotency_keys (created_at);
  ''',

  // 10: urządzenia do powiadomień i kolejka powiadomień (outbox)
  '''
  CREATE TABLE devices (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    kind TEXT NOT NULL CHECK (kind IN ('webhook', 'file')),
    address TEXT NOT NULL,
    secret TEXT NOT NULL,
    created_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX devices_by_user ON devices (user_id);

  CREATE TABLE notification_outbox (
    id INTEGER PRIMARY KEY,
    device_id INTEGER NOT NULL REFERENCES devices (id) ON DELETE CASCADE,
    payload TEXT NOT NULL,
    created_at TEXT NOT NULL,
    attempts INTEGER NOT NULL DEFAULT 0,
    next_attempt_at TEXT NOT NULL,
    last_error TEXT,
    sent_at TEXT,
    failed_at TEXT
  ) STRICT;
  CREATE INDEX notification_outbox_due ON notification_outbox (next_attempt_at)
    WHERE sent_at IS NULL AND failed_at IS NULL;
  ''',

  // 11: log audytowy: kto, co, kiedy i skąd (bez kluczy obcych: wpis
  // musi przetrwać usunięcie użytkownika czy projektu)
  '''
  CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY,
    at TEXT NOT NULL,
    user_id INTEGER,
    action TEXT NOT NULL,
    target TEXT,
    details TEXT,
    ip TEXT,
    request_id TEXT
  ) STRICT;
  CREATE INDEX audit_log_by_user ON audit_log (user_id, id);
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

### `AuditLog` i zapis z tras

Plik `audit.dart` zawiera wszystko, co dotyczy audytu po stronie serwera:

- **`AuditLog`**: `record` dopisuje wpis do tabeli, `forUser` zwraca najnowsze wpisy użytkownika (bez `details` i `request_id`, które są szczegółami technicznymi),
- **middleware `auditing`**: wkłada `AuditLog` do kontekstu żądania,
- **rozszerzenie `AuditAccess` na `Request`**: metody `audit` i `auditAs`, którymi trasy zapisują zdarzenia; adres klienta i numer żądania dopisują same,
- **`addAuditRoutes`**: trasa `GET /audit` z aktywnością zalogowanego użytkownika.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/observability/audit.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../http/authentication.dart';
import '../http/json.dart';
import '../http/middleware.dart';
import '../http/routing.dart';

/// Log audytowy: zdarzenia ważne dla bezpieczeństwa (logowania, zmiany
/// uprawnień, usunięcia), trwale w bazie. W odróżnieniu od logów
/// technicznych jest częścią danych aplikacji: odpowiada na pytanie
/// „kto i kiedy dał Olkowi dostęp do projektu?” także po roku.
class AuditLog {
  final Database _db;
  final DateTime Function() _now;

  AuditLog(this._db, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  void record(
    String action, {
    int? userId,
    String? target,
    Map<String, Object?> details = const {},
    String? ip,
    String? requestId,
  }) => _db.execute(
    'INSERT INTO audit_log (at, user_id, action, target, details, ip, '
    'request_id) VALUES (?, ?, ?, ?, ?, ?, ?)',
    [
      dateToJson(_now()),
      userId,
      action,
      target,
      details.isEmpty ? null : jsonEncode(details),
      ip,
      requestId,
    ],
  );

  /// Najnowsze wpisy użytkownika (bez szczegółów technicznych).
  List<Map<String, Object?>> forUser(int userId, {int limit = 50}) => [
    for (final row in _db.select(
      'SELECT at, action, target, ip FROM audit_log WHERE user_id = ? '
      'ORDER BY id DESC LIMIT ?',
      [userId, limit],
    ))
      {
        'at': row['at'],
        'action': row['action'],
        'target': ?row['target'],
        'ip': ?row['ip'],
      },
  ];
}

const _auditKey = 'taskboard.audit';

/// Udostępnia [log] trasom przez `request.audit(...)`.
Middleware auditing(AuditLog log) =>
    (Handler inner) =>
        (Request request) => inner(request.change(context: {_auditKey: log}));

extension AuditAccess on Request {
  /// Zapisuje zdarzenie zalogowanego użytkownika, z adresem klienta
  /// i numerem żądania. Bez middleware [auditing] nic nie robi.
  void audit(
    String action, {
    String? target,
    Map<String, Object?> details = const {},
  }) => auditAs(user?.userId, action, target: target, details: details);

  /// Jak [audit], ale dla wskazanego konta. Przy logowaniu zalogowany
  /// użytkownik (jeśli klient wysłał stary token) nie ma znaczenia:
  /// liczy się konto, na które próbowano się zalogować.
  void auditAs(
    int? userId,
    String action, {
    String? target,
    Map<String, Object?> details = const {},
  }) => (context[_auditKey] as AuditLog?)?.record(
    action,
    userId: userId,
    target: target,
    details: details,
    ip: clientAddress,
    // `this.`: samo `requestId` to middleware o tej nazwie (moduł 1.2).
    requestId: this.requestId,
  );
}

/// `GET /audit`: ostatnia aktywność zalogowanego użytkownika („z jakich
/// adresów logowano się na moje konto?”).
void addAuditRoutes(Router api, AuditLog log) {
  api.methods('/audit', {
    'GET': (Request request) =>
        jsonResponse(log.forUser(request.requiredUser.userId)),
  });
}
```

Middleware `auditing` wkłada `AuditLog` do kontekstu żądania, a trasy zapisują zdarzenia jedną linią, bez zmiany sygnatur funkcji:

```dart nocheck
request.audit('member.set', target: 'project:$projectId', details: {...});
```

`audit` przypisuje zdarzenie zalogowanemu użytkownikowi. `auditAs` przyjmuje konto jawnie i służy do logowania. Pierwsza wersja tego modułu używała przy logowaniu zwykłego `audit` i przy sprawdzaniu na żywo wyszedł błąd: CLI wysyła przy logowaniu stary token, jeśli jakiś ma, więc nieudana próba logowania na **dowolne** konto trafiała do aktywności użytkownika, który akurat siedział przy tym kliencie. Nieudana próba należy do konta, **na które** próbowano się zalogować, więc `LoginFailed` niesie teraz jego identyfikator. Klient nadal dostaje ten sam komunikat dla złego hasła i nieistniejącego adresu (moduł 4.2).

### Logowanie: konto, na które próbowano

`LoginFailed` dostaje opcjonalne pole `accountId`. `authenticate` wypełnia je identyfikatorem znalezionego konta, a przy nieistniejącym adresie zostawia `null`:

Plik `packages/taskboard_server/lib/src/auth/accounts.dart`:

```diff
 final class LoginFailed extends LoginResult {
-  const LoginFailed();
+  /// Konto, na które próbowano się zalogować (`null`: nie ma takiego).
+  /// Tylko do logu audytowego: klient dostaje ten sam komunikat zawsze.
+  final int? accountId;
+  const LoginFailed([this.accountId]);
 }
@@ authenticate(...) @@
     if (row == null || !ok) {
       keys.forEach(_throttle.recordFailure);
-      return const LoginFailed();
+      return LoginFailed(row?['id'] as int?);
     }
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/auth/accounts.dart</code> (285 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/accounts.dart
import 'dart:convert';
import 'dart:math';

import 'package:crypto/crypto.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/transactions.dart';
import 'login_throttle.dart';
import 'mailer.dart';
import 'oidc.dart';
import 'passwords.dart';

/// Zalogowany (albo właśnie zarejestrowany) użytkownik.
final class User {
  final int id;
  final String email;
  final bool emailVerified;

  const User({
    required this.id,
    required this.email,
    required this.emailVerified,
  });
}

/// Wynik próby logowania.
sealed class LoginResult {
  const LoginResult();
}

final class LoginSucceeded extends LoginResult {
  final User user;
  const LoginSucceeded(this.user);
}

final class LoginFailed extends LoginResult {
  /// Konto, na które próbowano się zalogować (`null`: nie ma takiego).
  /// Tylko do logu audytowego: klient dostaje ten sam komunikat zawsze.
  final int? accountId;
  const LoginFailed([this.accountId]);
}

final class LoginThrottled extends LoginResult {
  final Duration retryAfter;
  const LoginThrottled(this.retryAfter);
}

/// Rejestracja, weryfikacja e-maila, reset hasła i sprawdzanie haseł.
class AccountService {
  final Database _db;
  final PasswordHasher _hasher;
  final Mailer _mailer;
  final LoginThrottle _throttle;
  final DateTime Function() _now;

  /// Adres aplikacji, z którego budujemy linki w e-mailach.
  final String publicUrl;

  final _random = Random.secure();
  String? _dummyHash;

  AccountService(
    this._db, {
    required this._hasher,
    required this._mailer,
    LoginThrottle? throttle,
    this.publicUrl = 'http://localhost:$defaultPort',
    DateTime Function()? now,
  }) : _throttle = throttle ?? LoginThrottle(),
       _now = now ?? (() => DateTime.now().toUtc());

  /// Rejestruje konto. Gdy adres jest już zajęty, NIE zgłasza błędu
  /// (to zdradziłoby, kto ma konto), tylko wysyła właścicielowi e-mail.
  Future<void> register(Credentials credentials) async {
    final email = normalizeEmail(credentials.email);
    final existing = _userByEmail(email);
    if (existing != null) {
      await _mailer.send(
        Email(
          to: email,
          subject: 'Próba rejestracji',
          body:
              'Ktoś próbował założyć konto na ten adres, ale konto już '
              'istnieje. Jeśli to Ty, zaloguj się albo zresetuj hasło.',
        ),
      );
      return;
    }
    final hash = await _hasher.hash(credentials.password);
    final userId = _db.transaction(() {
      // Ponowne sprawdzenie w transakcji: między odczytem a zapisem było
      // await (haszowanie), więc ktoś mógł w tym czasie zarejestrować adres.
      if (_userByEmail(email) != null) return null;
      _db.execute(
        'INSERT INTO users (email, password_hash, created_at) VALUES (?, ?, ?)',
        [email, hash, dateToJson(_now())],
      );
      return _db.lastInsertRowId;
    });
    if (userId == null) return;
    final token = _issueToken(userId, 'verify_email', const Duration(days: 1));
    await _mailer.send(
      Email(
        to: email,
        subject: 'Potwierdź adres e-mail',
        body:
            'Kliknij: $publicUrl/verify-email?token=$token\n'
            'Link jest ważny 24 godziny.',
      ),
    );
  }

  /// Potwierdza adres e-mail. Zwraca `false` dla złego albo zużytego tokenu.
  bool verifyEmail(String token) => _db.transaction(() {
    final userId = _consumeToken(token, 'verify_email');
    if (userId == null) return false;
    _db.execute('UPDATE users SET email_verified = 1 WHERE id = ?', [userId]);
    return true;
  });

  /// Wysyła link do resetu hasła, jeśli konto istnieje. Odpowiedź dla
  /// klienta jest zawsze taka sama.
  Future<void> requestPasswordReset(String email) async {
    final user = _userByEmail(normalizeEmail(email));
    if (user == null) return;
    final token = _issueToken(
      user.id,
      'reset_password',
      const Duration(hours: 1),
    );
    await _mailer.send(
      Email(
        to: user.email,
        subject: 'Reset hasła',
        body:
            'Nowe hasło ustawisz tu: $publicUrl/reset-password?token=$token\n'
            'Link jest ważny godzinę. Jeśli to nie Ty, zignoruj tę wiadomość.',
      ),
    );
  }

  /// Ustawia nowe hasło. Zwraca `false` dla złego albo zużytego tokenu.
  Future<bool> resetPassword(String token, String newPassword) async {
    final hash = await _hasher.hash(newPassword);
    return _db.transaction(() {
      final userId = _consumeToken(token, 'reset_password');
      if (userId == null) return false;
      _db.execute('UPDATE users SET password_hash = ? WHERE id = ?', [
        hash,
        userId,
      ]);
      // Reset unieważnia wszystkie pozostałe linki resetu tego konta
      // i wylogowuje wszystkie urządzenia: jeśli ktoś znał stare hasło,
      // jego sesje przestają działać.
      _db.execute(
        "DELETE FROM account_tokens WHERE user_id = ? AND purpose = 'reset_password'",
        [userId],
      );
      _db.execute('UPDATE sessions SET revoked = 1 WHERE user_id = ?', [
        userId,
      ]);
      return true;
    });
  }

  /// Sprawdza e-mail i hasło, z limitem prób na konto i na [clientKey]
  /// (np. adres IP).
  Future<LoginResult> authenticate(
    Credentials credentials, {
    required String clientKey,
  }) async {
    final email = normalizeEmail(credentials.email);
    final keys = ['email:$email', 'client:$clientKey'];
    final wait = keys.map(_throttle.retryAfter).reduce((a, b) => a > b ? a : b);
    if (wait > Duration.zero) return LoginThrottled(wait);

    final row = _db.select(
      'SELECT id, email, email_verified, password_hash FROM users WHERE email = ?',
      [email],
    ).firstOrNull;
    // Bez konta i tak liczymy skrót (atrapy): czas odpowiedzi nie zdradza,
    // czy adres jest zarejestrowany.
    final hash = row?['password_hash'] as String? ?? await _dummy();
    final ok = await _hasher.verify(credentials.password, hash);
    if (row == null || !ok) {
      keys.forEach(_throttle.recordFailure);
      return LoginFailed(row?['id'] as int?);
    }
    keys.forEach(_throttle.recordSuccess);
    if (_hasher.needsRehash(hash)) {
      final newHash = await _hasher.hash(credentials.password);
      _db.execute('UPDATE users SET password_hash = ? WHERE id = ?', [
        newHash,
        row['id'],
      ]);
    }
    return LoginSucceeded(_user(row));
  }

  /// Konto dla tożsamości od zewnętrznego dostawcy: istniejące powiązanie,
  /// konto z tym samym (potwierdzonym!) adresem albo nowe konto.
  /// `null`, gdy dostawca nie potwierdził adresu e-mail.
  User? loginWithIdentity(OidcIdentity identity) => _db.transaction(() {
    final linked = _db.select(
      'SELECT u.* FROM user_identities i JOIN users u ON u.id = i.user_id '
      'WHERE i.issuer = ? AND i.subject = ?',
      [identity.issuer, identity.subject],
    ).firstOrNull;
    if (linked != null) return _user(linked);

    // Łączenie po adresie e-mail tylko wtedy, gdy dostawca go potwierdził.
    // Inaczej ktoś mógłby założyć u dostawcy konto z cudzym adresem
    // i przejąć konto w tablicy zadań.
    if (!identity.emailVerified) return null;
    final email = normalizeEmail(identity.email);
    final existing = _userByEmail(email);
    final int userId;
    if (existing != null) {
      userId = existing.id;
      _db.execute('UPDATE users SET email_verified = 1 WHERE id = ?', [userId]);
    } else {
      // Konto bez hasła: skrót '!' nie pasuje do żadnego hasła. Hasło
      // można później ustawić przez reset hasła.
      _db.execute(
        "INSERT INTO users (email, password_hash, email_verified, created_at) "
        "VALUES (?, '!', 1, ?)",
        [email, dateToJson(_now())],
      );
      userId = _db.lastInsertRowId;
    }
    _db.execute(
      'INSERT INTO user_identities (issuer, subject, user_id) VALUES (?, ?, ?)',
      [identity.issuer, identity.subject, userId],
    );
    return userById(userId);
  });

  User? userById(int id) => _db
      .select('SELECT * FROM users WHERE id = ?', [id])
      .map(_user)
      .firstOrNull;

  User? _userByEmail(String email) => _db
      .select('SELECT * FROM users WHERE email = ?', [email])
      .map(_user)
      .firstOrNull;

  /// Losowy token dla e-maila; w bazie zapisujemy tylko jego skrót.
  String _issueToken(int userId, String purpose, Duration validFor) {
    final token = base64Url
        .encode(List<int>.generate(32, (_) => _random.nextInt(256)))
        .replaceAll('=', '');
    _db.execute(
      'INSERT INTO account_tokens (token_hash, user_id, purpose, expires_at) '
      'VALUES (?, ?, ?, ?)',
      [_sha256(token), userId, purpose, dateToJson(_now().add(validFor))],
    );
    return token;
  }

  /// Zużywa token: zwraca id użytkownika i usuwa token, albo `null`.
  int? _consumeToken(String token, String purpose) {
    final row = _db.select(
      'DELETE FROM account_tokens '
      'WHERE token_hash = ? AND purpose = ? AND expires_at > ? '
      'RETURNING user_id',
      [_sha256(token), purpose, dateToJson(_now())],
    ).firstOrNull;
    return row?['user_id'] as int?;
  }

  Future<String> _dummy() async =>
      _dummyHash ??= await _hasher.hash('atrapa-${_random.nextInt(1 << 32)}');

  static String _sha256(String token) =>
      sha256.convert(utf8.encode(token)).toString();

  static User _user(Row row) => User(
    id: row['id'] as int,
    email: row['email'] as String,
    emailVerified: row['email_verified'] == 1,
  );
}
```

</details>

Trasy logowania zapisują zdarzenia przez `auditAs`, z kontem z wyniku logowania. Dotąd `switch` na wyniku był wyrażeniem, które od razu zwracało odpowiedź albo rzucało błąd. Teraz każdy przypadek robi dwie rzeczy (zapis w audycie, potem odpowiedź), więc wyrażenie zamieniono na instrukcję `switch` z blokami `case`:

Plik `packages/taskboard_server/lib/src/routes/session_routes.dart`:

```diff
 import '../http/routing.dart';
+import '../observability/audit.dart';
 
@@ addLoginRoutes(...) @@
           throw const Unauthorized('Dostawca nie potwierdził adresu e-mail');
         }
+        request.auditAs(
+          user.id,
+          'login.oidc',
+          details: {'device': body.device},
+        );
         return jsonResponse(sessions.start(user.id, body.device).toJson());
@@ … @@
-        return switch (result) {
-          LoginSucceeded(:final user) => jsonResponse(
-            sessions.start(user.id, login.device).toJson(),
-          ),
-          // Ten sam komunikat dla złego adresu i złego hasła (moduł 4.2).
-          LoginFailed() => throw const Unauthorized('Zły e-mail lub hasło'),
-          LoginThrottled(:final retryAfter) => throw TooManyRequests(
-            'Za dużo nieudanych prób logowania',
-            retryAfter: retryAfter,
-          ),
-        };
+        // Nieudane próby zapisujemy z adresem e-mail, na który próbowano
+        // się zalogować: seria prób na jedno konto to sygnał ataku.
+        final email = normalizeEmail(login.credentials.email);
+        switch (result) {
+          case LoginSucceeded(:final user):
+            request.auditAs(
+              user.id,
+              'login.succeeded',
+              details: {'device': login.device},
+            );
+            return jsonResponse(sessions.start(user.id, login.device).toJson());
+          case LoginFailed(:final accountId):
+            // Właściciel konta zobaczy próbę w swojej aktywności.
+            request.auditAs(
+              accountId,
+              'login.failed',
+              details: {'email': email},
+            );
+            // Ten sam komunikat dla złego adresu i złego hasła (moduł 4.2).
+            throw const Unauthorized('Zły e-mail lub hasło');
+          case LoginThrottled(:final retryAfter):
+            request.auditAs(null, 'login.throttled', details: {'email': email});
+            throw TooManyRequests(
+              'Za dużo nieudanych prób logowania',
+              retryAfter: retryAfter,
+            );
+        }
       },
@@ addSessionRoutes(...) @@
         onSessionsRevoked?.call(user.userId, user.sessionId);
+        request.audit('logout', target: 'session:${user.sessionId}');
         return Response(204);
@@ … @@
         onSessionsRevoked?.call(userId, null);
+        request.audit('logout.all');
         return Response(204);
@@ … @@
         onSessionsRevoked?.call(userId, int.parse(id));
+        request.audit('session.revoked', target: 'session:$id');
         return Response(204);
```

Adres e-mail w `details` jest znormalizowany tą samą funkcją `normalizeEmail` co przy logowaniu (moduł 4.2), więc próby na `Ala@example.com` i `ala@example.com` dają w logu ten sam adres. Wylogowanie i usuwanie sesji używają zwykłego `audit`: tu konto wynika z tokenu i właśnie o nie chodzi.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/session_routes.dart</code> (147 linii)</summary>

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
import '../observability/audit.dart';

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
        request.auditAs(
          user.id,
          'login.oidc',
          details: {'device': body.device},
        );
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
        // Nieudane próby zapisujemy z adresem e-mail, na który próbowano
        // się zalogować: seria prób na jedno konto to sygnał ataku.
        final email = normalizeEmail(login.credentials.email);
        switch (result) {
          case LoginSucceeded(:final user):
            request.auditAs(
              user.id,
              'login.succeeded',
              details: {'device': login.device},
            );
            return jsonResponse(sessions.start(user.id, login.device).toJson());
          case LoginFailed(:final accountId):
            // Właściciel konta zobaczy próbę w swojej aktywności.
            request.auditAs(
              accountId,
              'login.failed',
              details: {'email': email},
            );
            // Ten sam komunikat dla złego adresu i złego hasła (moduł 4.2).
            throw const Unauthorized('Zły e-mail lub hasło');
          case LoginThrottled(:final retryAfter):
            request.auditAs(null, 'login.throttled', details: {'email': email});
            throw TooManyRequests(
              'Za dużo nieudanych prób logowania',
              retryAfter: retryAfter,
            );
        }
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
        request.audit('logout', target: 'session:${user.sessionId}');
        return Response(204);
      },
    })
    ..methods('/auth/logout-all', {
      'POST': (Request request) {
        final userId = request.requiredUser.userId;
        sessions.revokeAll(userId);
        onSessionsRevoked?.call(userId, null);
        request.audit('logout.all');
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
        request.audit('session.revoked', target: 'session:$id');
        return Response(204);
      },
    });
}
```

</details>

W trasach projektów audyt obejmuje to, co zmienia uprawnienia albo usuwa dane: usunięcie projektu, dodanie lub zmianę roli członka i usunięcie członka.

Plik `packages/taskboard_server/lib/src/routes/project_routes.dart`:

```diff
 import '../http/routing.dart';
+import '../observability/audit.dart';
 
@@ addProjectRoutes(...) @@
           await onTaskDeleted?.call(taskId);
         }
+        request.audit('project.deleted', target: 'project:$projectId');
         return Response(204);
@@ … @@
           ]);
         }
+        request.audit(
+          'member.set',
+          target: 'project:$projectId',
+          details: {'member': member.userId, 'role': member.role.name},
+        );
         return jsonResponse(member.toJson());
@@ … @@
           );
         }
+        request.audit(
+          'member.removed',
+          target: 'project:$projectId',
+          details: {'member': int.parse(userId)},
+        );
         return Response(204);
```

Każdy wpis powstaje dopiero po udanej operacji, tuż przed odpowiedzią. Żądanie odrzucone przez walidację albo brak uprawnień kończy się wyjątkiem wcześniej i nie zostawia wpisu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/project_routes.dart</code> (149 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/project_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';
import '../observability/audit.dart';

/// [onTaskDeleted] dostaje identyfikator każdego zadania usuniętego
/// razem z projektem.
void addProjectRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
}) {
  api
    ..methods('/projects', {
      'GET': (Request request) async {
        final projects = await repo.listProjects(request.requiredUser.userId);
        return jsonResponse([for (final p in projects) p.toJson()]);
      },
      'POST': (Request request) async {
        final input = await readBody(
          request,
          NewProject.fromJson,
          validate: validateNewProject,
        );
        final project = await repo.createProject(
          input,
          ownerId: request.requiredUser.userId,
        );
        return jsonResponse(
          project.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/projects/${project.id}'},
        );
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final project = await repo.getProject(
          int.parse(id),
          userId: request.requiredUser.userId,
        );
        if (project == null) throw NotFound('Nie ma projektu $id');
        return jsonResponse(project.toJson());
      },
      'DELETE': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.owner,
        );
        final taskIds = await repo.deleteProject(projectId);
        if (taskIds == null) throw NotFound('Nie ma projektu $id');
        for (final taskId in taskIds) {
          await onTaskDeleted?.call(taskId);
        }
        request.audit('project.deleted', target: 'project:$projectId');
        return Response(204);
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>/members', {
      'GET': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.viewer,
        );
        final members = await repo.listMembers(projectId);
        return jsonResponse([for (final m in members) m.toJson()]);
      },
      // Dodanie członka albo zmiana jego roli: tylko właściciel.
      'POST': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.owner,
        );
        final body = await readBody(
          request,
          MemberRequest.fromJson,
          validate: (m) => [?validateEmail(m.email)],
        );
        final Member? member;
        try {
          member = await repo.setMember(projectId, body.email, body.role);
        } on LastOwner {
          throw const Conflict(
            'Projekt musi mieć co najmniej jednego właściciela',
            title: 'Konflikt',
          );
        }
        if (member == null) {
          throw ValidationFailed(const [
            FieldError('email', 'nie ma konta z tym adresem'),
          ]);
        }
        request.audit(
          'member.set',
          target: 'project:$projectId',
          details: {'member': member.userId, 'role': member.role.name},
        );
        return jsonResponse(member.toJson());
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>/members/<userId|[0-9]{1,18}>', {
      // Właściciel usuwa dowolnego członka; każdy może odejść sam.
      'DELETE': (Request request, String id, String userId) async {
        final projectId = int.parse(id);
        final user = request.requiredUser;
        final leaving = int.parse(userId) == user.userId;
        await requireProjectRole(
          repo,
          projectId,
          user,
          leaving ? ProjectRole.viewer : ProjectRole.owner,
        );
        try {
          if (!await repo.removeMember(projectId, int.parse(userId))) {
            throw NotFound('Użytkownik $userId nie należy do projektu');
          }
        } on LastOwner {
          throw const Conflict(
            'Projekt musi mieć co najmniej jednego właściciela',
            title: 'Konflikt',
          );
        }
        request.audit(
          'member.removed',
          target: 'project:$projectId',
          details: {'member': int.parse(userId)},
        );
        return Response(204);
      },
    });
}
```

</details>

Do audytu trafia też rejestracja i usunięcie urządzenia do powiadomień, rejestracja razem z rodzajem i adresem. Obcy webhook dopisany do konta to coś, co właściciel powinien móc zauważyć w swojej aktywności:

Plik `packages/taskboard_server/lib/src/routes/device_routes.dart`:

```diff
 import '../notify/devices.dart';
+import '../observability/audit.dart';
 
@@ addDeviceRoutes(...) @@
           input,
         );
+        request.audit(
+          'device.registered',
+          target: 'device:${registration.device.id}',
+          details: {'kind': input.kind.name, 'address': input.address},
+        );
         return jsonResponse(registration.toJson(), statusCode: 201);
@@ … @@
           throw NotFound('Nie ma urządzenia $id');
         }
+        request.audit('device.removed', target: 'device:$id');
         return Response(204);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/device_routes.dart</code> (61 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/device_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';
import '../notify/devices.dart';
import '../observability/audit.dart';

/// `/devices`: rejestracja urządzeń do powiadomień zalogowanego
/// użytkownika. W aplikacji Flutter w tym miejscu trafia token FCM.
void addDeviceRoutes(
  Router api,
  DeviceStore devices, {
  bool allowLocalhostWebhooks = false,
}) {
  api
    ..methods('/devices', {
      'GET': (Request request) => jsonResponse([
        for (final d in devices.list(request.requiredUser.userId)) d.toJson(),
      ]),
      'POST': (Request request) async {
        final input = await readBody(
          request,
          NewDevice.fromJson,
          validate: (NewDevice d) => [
            if (d.kind == DeviceKind.webhook)
              if (webhookUrlProblem(
                    d.address,
                    allowLocalhost: allowLocalhostWebhooks,
                  )
                  case final problem?)
                FieldError('address', problem),
          ],
        );
        final registration = devices.register(
          request.requiredUser.userId,
          input,
        );
        request.audit(
          'device.registered',
          target: 'device:${registration.device.id}',
          details: {'kind': input.kind.name, 'address': input.address},
        );
        return jsonResponse(registration.toJson(), statusCode: 201);
      },
    })
    ..methods('/devices/<id|[0-9]{1,18}>', {
      'DELETE': (Request request, String id) {
        if (!devices.remove(request.requiredUser.userId, int.parse(id))) {
          throw NotFound('Nie ma urządzenia $id');
        }
        request.audit('device.removed', target: 'device:$id');
        return Response(204);
      },
    });
}
```

</details>

Użytkownik widzi własne wpisy przez `GET /api/audit`, a w CLI przez `activity`. To odpowiednik ekranu „ostatnia aktywność na koncie” w aplikacjach bankowych i pocztowych.

## 3. `/health` i `/ready`

Środowisko, w którym działa serwer (systemd, Docker, Kubernetes, równoważnik obciążenia), pyta go regularnie o stan. Pytania są dwa i wymagają różnych reakcji:

| Endpoint | Pytanie | Gdy nie `200` |
|----------|---------|---------------|
| `/health` (*liveness*) | Czy proces żyje i odpowiada? | Zrestartuj proces. |
| `/ready` (*readiness*) | Czy mogę teraz przyjmować ruch? | Nie kieruj do mnie żądań, ale nie zabijaj. |

`/ready` odpowiada `503`, gdy baza nie odpowiada albo serwer się zamyka. Przy okazji podaje liczbę powiadomień czekających w kolejce (moduł 6.4): to prosty wskaźnik, czy wysyłka nie utknęła.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/observability/health.dart
import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';

import '../http/json.dart';

/// Gotowość serwera do przyjmowania ruchu (`/ready`).
///
/// `/health` (*liveness*) odpowiada „proces żyje”: gdy milczy, trzeba go
/// zrestartować. `/ready` (*readiness*) odpowiada „mogę obsługiwać
/// żądania”: baza odpowiada, a serwer się nie zamyka. Przy `503`
/// równoważnik obciążenia przestaje kierować ruch do tej instancji, ale
/// jej nie zabija.
class Readiness {
  final Database _db;
  var shuttingDown = false;

  Readiness(this._db);

  Response handler(Request request) {
    if (shuttingDown) {
      return jsonResponse({'status': 'shutting_down'}, statusCode: 503);
    }
    try {
      _db.select('SELECT 1');
      final pending = _db
          .select(
            'SELECT count(*) AS n FROM notification_outbox '
            'WHERE sent_at IS NULL AND failed_at IS NULL',
          )
          .single['n'];
      return jsonResponse({'status': 'ready', 'pendingNotifications': pending});
    } on SqliteException catch (e) {
      return jsonResponse({
        'status': 'database_error',
        'error': e.message,
      }, statusCode: 503);
    }
  }
}
```

> **Pułapka:** `/health` nie powinien sprawdzać bazy. Gdy baza na chwilę przestanie odpowiadać, wszystkie instancje zostałyby zrestartowane jednocześnie, a to nie naprawi bazy, za to dołoży restart wszystkich serwerów. Zależności sprawdza `/ready`.

Klasa `Readiness` ma publiczne pole `shuttingDown`. Ustawi je kod zamykania z sekcji 4 i od tej chwili `/ready` odpowiada `503`, choć baza nadal działa.

### Podłączenie w `buildHandler`

Wszystko spina `buildHandler`. Dostaje trzy nowe, opcjonalne parametry (`logger`, `audit`, `readiness`). Bez nich zachowuje się jak przed tym modułem:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'notify/outbox.dart';
+import 'observability/audit.dart';
+import 'observability/health.dart';
+import 'observability/logger.dart';
+import 'observability/request_log.dart';
 import 'openapi.dart';
@@ buildHandler(...) @@
   bool allowLocalhostWebhooks = false,
+  Logger? logger,
+  AuditLog? audit,
+  Readiness? readiness,
 }) {
@@ … @@
+  if (audit != null) addAuditRoutes(protected, audit);
   addAuthRoutes(api, accounts);
@@ … @@
+  if (readiness != null) root.get('/ready', readiness.handler);
   root
     ..get(healthPath, _health)
     ..mount('$apiPrefix/', api.call);
 
-  var pipeline = const Pipeline().addMiddleware(logRequests());
+  var pipeline = const Pipeline();
   if (tls) pipeline = pipeline.addMiddleware(hsts());
+  pipeline = pipeline.addMiddleware(requestId());
+  // Bez loggera: zwykły logRequests z shelf, jak przed modułem 8.1.
+  pipeline = pipeline.addMiddleware(
+    logger == null ? logRequests() : requestLog(logger),
+  );
   pipeline = pipeline
-      .addMiddleware(requestId())
       // Na zewnątrz obsługi błędów: nagłówki trafiają też do odpowiedzi
@@ … @@
-      .addMiddleware(errorHandling());
+      .addMiddleware(errorHandling(log: logger));
@@ … @@
-  return pipeline
+  pipeline = pipeline
       .addMiddleware(limitBody(maxBodyBytes))
       .addMiddleware(serverTiming())
       .addMiddleware(conditionalGet())
-      .addMiddleware(authentication(sessions))
-      .addHandler(root.call);
+      .addMiddleware(authentication(sessions));
+  if (audit != null) pipeline = pipeline.addMiddleware(auditing(audit));
+  return pipeline.addHandler(root.call);
 }
```

Co tu jest nieoczywiste:

- **Kolejność na początku potoku się zmieniła.** Log żądań był pierwszy, a `requestId` dopiero za nim. Teraz `requestId` stoi przed logiem, bo log potrzebuje numeru żądania.
- **`auditing` stoi za `authentication`,** czyli najgłębiej. `request.audit` przypisuje zdarzenie zalogowanemu użytkownikowi, a tego ustala dopiero uwierzytelnianie.
- **`/api/audit` jest trasą chronioną** (router `protected`), bo pokazuje aktywność zalogowanego użytkownika. `/ready` stoi obok `/health`, poza `/api`, bo pyta o nią środowisko, a nie aplikacja.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (185 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'auth/accounts.dart';
import 'auth/oidc.dart';
import 'auth/sessions.dart';
import 'data/repository.dart';
import 'files/attachment_store.dart';
import 'http/app_version.dart';
import 'http/authentication.dart';
import 'http/cors.dart';
import 'http/errors.dart';
import 'http/etag.dart';
import 'http/idempotency.dart';
import 'http/json.dart';
import 'http/limits.dart';
import 'http/middleware.dart';
import 'http/rate_limit.dart';
import 'http/routing.dart';
import 'http/security_headers.dart';
import 'live/hub.dart';
import 'live/live_handler.dart';
import 'live/sse_routes.dart';
import 'notify/devices.dart';
import 'notify/outbox.dart';
import 'observability/audit.dart';
import 'observability/health.dart';
import 'observability/logger.dart';
import 'observability/request_log.dart';
import 'openapi.dart';
import 'routes/attachment_routes.dart';
import 'routes/device_routes.dart';
import 'routes/auth_routes.dart';
import 'routes/project_routes.dart';
import 'routes/session_routes.dart';
import 'routes/sync_routes.dart';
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
  AppVersion? minAppVersion,
  Database? idempotencyDb,
  DeviceStore? devices,
  NotificationOutbox? notifications,
  bool allowLocalhostWebhooks = false,
  Logger? logger,
  AuditLog? audit,
  Readiness? readiness,
}) {
  // Trasy chronione: wszystko, czego nie ma na liście publicznej.
  final protected = Router(notFoundHandler: _apiNotFound);
  addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
  addTaskRoutes(
    protected,
    repository,
    onTaskDeleted: attachments.deleteAll,
    onTaskChanged: (projectId, change, taskId, task, actorId) async {
      await live.publish(projectId, change, taskId, task: task);
      if (notifications != null) {
        // Powiadamiamy pozostałych członków projektu, nie autora zmiany.
        final members = await repository.listMembers(projectId);
        notifications.enqueue(
          [
            for (final m in members)
              if (m.userId != actorId) m.userId,
          ],
          {
            'event': 'task.${change.name}',
            'projectId': projectId,
            'taskId': taskId,
            'title': ?task?.title,
            'actorId': actorId,
          },
        );
      }
    },
  );
  if (devices != null) {
    addDeviceRoutes(
      protected,
      devices,
      allowLocalhostWebhooks: allowLocalhostWebhooks,
    );
  }
  addAttachmentRoutes(protected, repository, attachments);
  addSseRoutes(protected, repository, live);
  addSyncRoutes(protected, repository, live.events);
  addSessionRoutes(
    protected,
    sessions,
    onSessionsRevoked: (userId, sessionId) => sessionId == null
        ? live.closeUser(userId)
        : live.closeSession(sessionId),
  );

  // Trasy publiczne, a pod nimi (mount '/') chronione za requireUser.
  final api = Router()
    ..methods('/info', {
      'GET': (Request request) => jsonResponse({
        'apiVersion': apiVersion,
        'serverTime': DateTime.now().toUtc().toIso8601String(),
        'minAppVersion': ?minAppVersion?.toString(),
      }),
    })
    ..methods('/live', {'GET': liveHandler(live, allowedOrigins: corsOrigins)})
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
  if (audit != null) addAuditRoutes(protected, audit);
  addAuthRoutes(api, accounts);
  addLoginRoutes(api, accounts, sessions, oidc: oidc);
  var protectedPipeline = const Pipeline().addMiddleware(requireUser());
  if (idempotencyDb != null) {
    protectedPipeline = protectedPipeline.addMiddleware(
      idempotency(idempotencyDb),
    );
  }
  api.mount('/', protectedPipeline.addHandler(protected.call));

  final root = publicDir == null
      ? Router()
      : Router(
          notFoundHandler: createStaticHandler(
            publicDir,
            defaultDocument: 'index.html',
          ),
        );
  if (readiness != null) root.get('/ready', readiness.handler);
  root
    ..get(healthPath, _health)
    ..mount('$apiPrefix/', api.call);

  var pipeline = const Pipeline();
  if (tls) pipeline = pipeline.addMiddleware(hsts());
  pipeline = pipeline.addMiddleware(requestId());
  // Bez loggera: zwykły logRequests z shelf, jak przed modułem 8.1.
  pipeline = pipeline.addMiddleware(
    logger == null ? logRequests() : requestLog(logger),
  );
  pipeline = pipeline
      // Na zewnątrz obsługi błędów: nagłówki trafiają też do odpowiedzi
      // 4xx/5xx. Bez CORS na błędach aplikacja webowa nie odczyta ich treści.
      .addMiddleware(securityHeaders())
      .addMiddleware(cors(corsOrigins))
      .addMiddleware(errorHandling(log: logger));
  if (minAppVersion != null) {
    pipeline = pipeline.addMiddleware(requireAppVersion(minAppVersion));
  }
  if (rateLimiter != null) {
    pipeline = pipeline.addMiddleware(
      rateLimit(rateLimiter, (request) => request.clientAddress),
    );
  }
  pipeline = pipeline
      .addMiddleware(limitBody(maxBodyBytes))
      .addMiddleware(serverTiming())
      .addMiddleware(conditionalGet())
      .addMiddleware(authentication(sessions));
  if (audit != null) pipeline = pipeline.addMiddleware(auditing(audit));
  return pipeline.addHandler(root.call);
}

Response _health(Request request) {
  return jsonResponse({'status': 'ok', 'apiVersion': apiVersion});
}

Response _apiNotFound(Request request) =>
    throw NotFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

</details>

## 4. Porządne zamykanie

Serwer zatrzymywany przy wdrożeniu nowej wersji dostaje sygnał `SIGTERM` (systemd, Docker, Kubernetes) albo `SIGINT` (Ctrl+C). Domyślnie Dart kończy wtedy proces natychmiast:

- żądania w trakcie obsługi urywają się w połowie, a klient dostaje zerwane połączenie (moduł 6.3),
- kanały na żywo urywają się bez kodu zamknięcia,
- powiadomienie w trakcie wysyłki zostaje bez zapisanego wyniku (przy następnym starcie zostanie wysłane ponownie: „co najmniej raz”),
- baza nie zostaje zamknięta. SQLite w trybie WAL to przeżyje, ale przy następnym otwarciu musi odtworzyć dziennik.

Porządne zamykanie (*graceful shutdown*) wykonuje te kroki w ustalonej kolejności. Najpierw przestaje przyjmować nową pracę, potem pozwala dokończyć tę, która trwa, a na końcu zamyka zasoby, z których ta praca korzystała:

```mermaid
flowchart TB
    S["SIGTERM albo SIGINT"] --> R["1. readiness.shuttingDown = true<br/>/ready odpowiada 503"]
    R --> C["2. server.close() bez force:<br/>koniec nowych połączeń"]
    C --> L["3. live.closeAll z kodem 4503:<br/>WebSockety i strumienie SSE"]
    L --> D["4. await dispatcher.stop():<br/>koniec bieżącej wysyłki powiadomień"]
    D --> W{"5. trwające żądania<br/>skończone w 10 s?"}
    W -->|"tak"| DB["6. db.close()"]
    W -->|"nie"| F["server.close force: true"]
    F --> DB
    DB --> E["log stopped, exit 0"]
```

Zanim przejdziemy do samego `bin/server.dart`, dwie mniejsze zmiany: konfiguracja loggera i eksporty pakietu.

### Konfiguracja: `LOG_FORMAT` i `LOG_LEVEL`

Format i próg logów pochodzą ze zmiennych środowiskowych, tak jak reszta ustawień. Domyślnie jest tekst i poziom `info`. Nieznana wartość, np. `LOG_FORMAT=yaml` albo `LOG_LEVEL=verbose`, to `FormatException`, a `bin/server.dart` kończy się wtedy komunikatem „Błędna konfiguracja”, jak przy każdym innym złym ustawieniu:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
 import 'package:taskboard_shared/taskboard_shared.dart';
 
+import 'observability/logger.dart';
+
 /// Konfiguracja serwera odczytana ze zmiennych środowiskowych.
@@ class ServerConfig @@
   final bool allowLocalhostWebhooks;
 
+  /// Logi w JSON (dla maszyn) zamiast tekstu (dla ludzi) i najniższy
+  /// wypisywany poziom (moduł 8.1).
+  final bool logJson;
+  final Level logLevel;
+
   bool get tls => tlsCert != null;
@@ … @@
     this.allowLocalhostWebhooks = false,
+    this.logJson = false,
+    this.logLevel = Level.info,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ fromEnvironment @@
-  /// `MIN_APP_VERSION` i `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`).
+  /// `MIN_APP_VERSION`, `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`),
+  /// `LOG_FORMAT` (`text`/`json`) i `LOG_LEVEL` (`debug`…`error`).
@@ … @@
       },
+      logJson: switch (text('LOG_FORMAT')) {
+        null || 'text' => false,
+        'json' => true,
+        final value => throw FormatException(
+          'LOG_FORMAT: text albo json',
+          value,
+        ),
+      },
+      logLevel: switch (text('LOG_LEVEL')) {
+        null => Level.info,
+        final value =>
+          Level.values.asNameMap()[value] ??
+              (throw FormatException(
+                'LOG_LEVEL: ${Level.values.map((l) => l.name).join(', ')}',
+                value,
+              )),
+      },
     );
```

`LOG_LEVEL` korzysta z tego samego wzorca co tolerancyjny odczyt enuma w module 6.1: `asNameMap()` zwraca `null` dla nieznanej nazwy, zamiast rzucać `ArgumentError` jak `byName`. Tu jednak nieznana wartość to błąd konfiguracji, więc `??` zamienia `null` na wyjątek z listą dozwolonych poziomów (`throw` jest w Darcie wyrażeniem, więc może stać po prawej stronie `??`).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (192 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/config.dart
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

import 'observability/logger.dart';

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

  /// Certyfikat (łańcuch PEM) i klucz prywatny serwera. Gdy oba są
  /// ustawione, serwer działa po HTTPS.
  final String? tlsCert;
  final String? tlsKey;

  /// Port, na którym serwer po HTTP przekierowuje na HTTPS (opcjonalny).
  final int? httpRedirectPort;

  /// Publiczny adres aplikacji do linków w e-mailach.
  final String publicUrl;

  /// Sekret do podpisywania tokenów ze zmiennej `TOKEN_SECRET`; bez niej
  /// serwer tworzy go w pliku `<DATA_DIR>/token.secret`.
  final String? tokenSecret;

  /// Dostawca tożsamości OIDC (opcjonalny): wystawca, identyfikator naszej
  /// aplikacji u dostawcy i ewentualny certyfikat CA dostawcy (moduł 4.1).
  final Uri? oidcIssuer;
  final String oidcClientId;
  final String? oidcCa;

  /// Originy aplikacji webowych, które mogą wołać API z przeglądarki.
  final Set<String> corsOrigins;

  /// Limit żądań na minutę z jednego adresu IP (0 = bez limitu).
  final int rateLimitPerMinute;

  /// Najstarsza obsługiwana wersja aplikacji (`null`: każda).
  final AppVersion? minAppVersion;

  /// Czy webhooki mogą wskazywać `localhost` (tylko do ćwiczeń).
  final bool allowLocalhostWebhooks;

  /// Logi w JSON (dla maszyn) zamiast tekstu (dla ludzi) i najniższy
  /// wypisywany poziom (moduł 8.1).
  final bool logJson;
  final Level logLevel;

  bool get tls => tlsCert != null;

  const ServerConfig({
    required this.host,
    required this.port,
    this.publicDir,
    this.dataDir = 'data',
    this.maxBodyBytes = 10 * 1024 * 1024,
    String? databasePath,
    this.tlsCert,
    this.tlsKey,
    this.httpRedirectPort,
    String? publicUrl,
    this.tokenSecret,
    this.oidcIssuer,
    this.oidcClientId = 'taskboard',
    this.oidcCa,
    this.corsOrigins = const {},
    this.rateLimitPerMinute = 300,
    this.minAppVersion,
    this.allowLocalhostWebhooks = false,
    this.logJson = false,
    this.logLevel = Level.info,
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CA`,
  /// `CORS_ORIGINS` (lista po przecinkach), `RATE_LIMIT` (na minutę)
  /// `MIN_APP_VERSION`, `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`),
  /// `LOG_FORMAT` (`text`/`json`) i `LOG_LEVEL` (`debug`…`error`).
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

    final (tlsCert, tlsKey) = (text('TLS_CERT'), text('TLS_KEY'));
    if ((tlsCert == null) != (tlsKey == null)) {
      throw FormatException(
        'TLS_CERT i TLS_KEY trzeba podać razem',
        tlsCert ?? tlsKey,
      );
    }
    final tokenSecret = text('TOKEN_SECRET');
    if (tokenSecret != null && tokenSecret.length < 32) {
      throw const FormatException(
        'TOKEN_SECRET musi mieć co najmniej 32 znaki',
        '(ukryto)',
      );
    }
    final redirect = number('HTTP_REDIRECT_PORT', 1, 65535);
    if (redirect != null && tlsCert == null) {
      throw FormatException('HTTP_REDIRECT_PORT wymaga TLS', '$redirect');
    }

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
      tlsCert: tlsCert,
      tlsKey: tlsKey,
      httpRedirectPort: redirect,
      publicUrl: text('PUBLIC_URL'),
      tokenSecret: tokenSecret,
      oidcIssuer: switch (text('OIDC_ISSUER')) {
        null => null,
        final value =>
          Uri.tryParse(value) ??
              (throw FormatException('OIDC_ISSUER musi być adresem', value)),
      },
      oidcClientId: text('OIDC_CLIENT_ID') ?? 'taskboard',
      oidcCa: text('OIDC_CA'),
      corsOrigins: {
        for (final origin in (text('CORS_ORIGINS') ?? '').split(','))
          if (origin.trim().isNotEmpty) origin.trim(),
      },
      rateLimitPerMinute: number('RATE_LIMIT', 0, 1000000) ?? 300,
      minAppVersion: switch (text('MIN_APP_VERSION')) {
        null => null,
        final value => AppVersion.parse(value), // FormatException jak wyżej
      },
      allowLocalhostWebhooks: switch (text('WEBHOOKS_ALLOW_LOCALHOST')) {
        null || 'false' => false,
        'true' => true,
        final value => throw FormatException(
          'WEBHOOKS_ALLOW_LOCALHOST: true albo false',
          value,
        ),
      },
      logJson: switch (text('LOG_FORMAT')) {
        null || 'text' => false,
        'json' => true,
        final value => throw FormatException(
          'LOG_FORMAT: text albo json',
          value,
        ),
      },
      logLevel: switch (text('LOG_LEVEL')) {
        null => Level.info,
        final value =>
          Level.values.asNameMap()[value] ??
              (throw FormatException(
                'LOG_LEVEL: ${Level.values.map((l) => l.name).join(', ')}',
                value,
              )),
      },
    );
  }
}
```

</details>

Biblioteka pakietu eksportuje nowe klasy, których potrzebują `bin/server.dart`, `tool/dev.dart` i testy. Z `audit.dart` tylko `AuditLog`: middleware i rozszerzenie `Request` są sprawą wnętrza serwera.

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/notify/outbox.dart';
+export 'src/observability/audit.dart' show AuditLog;
+export 'src/observability/health.dart';
+export 'src/observability/logger.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (28 linii)</summary>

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
export 'src/notify/devices.dart' show DeviceStore;
export 'src/notify/notifier.dart';
export 'src/notify/outbox.dart';
export 'src/observability/audit.dart' show AuditLog;
export 'src/observability/health.dart';
export 'src/observability/logger.dart';
```

</details>

### `bin/server.dart`: logger i uchwyty do zamykania

Zmiany w `bin/server.dart` są w dwóch częściach. Pierwsza przygotowuje start: komunikaty, które dotąd szły przez `print`, idą teraz przez logger, a obiekty potrzebne później przy zamykaniu dostają nazwy:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
+import 'dart:async';
 import 'dart:io';
 
@@ … @@
 import 'package:taskboard_server/src/http/security_headers.dart';
+import 'package:taskboard_server/src/live/live_handler.dart' show CloseCodes;
 import 'package:taskboard_server/taskboard_server.dart';
@@ main() @@
+  final log = Logger(json: config.logJson, minimum: config.logLevel);
   Directory(config.dataDir).createSync(recursive: true);
   final db = openDatabase(config.databasePath);
   try {
     final applied = migrate(db);
-    if (applied.isNotEmpty) print('Migracje schematu: ${applied.join(', ')}');
+    if (applied.isNotEmpty) log.info('migrations', {'applied': applied});
   } on StateError catch (e) {
-    stderr.writeln('Błąd bazy danych: ${e.message}');
+    log.error('database', {'error': e.message});
     db.close();
@@ … @@
   final notifications = NotificationOutbox(db);
-  NotificationDispatcher(notifications, {
+  final dispatcher = NotificationDispatcher(notifications, {
     DeviceKind.webhook: WebhookNotifier(http.Client()),
     DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
-  }).start();
+  })..start();
@@ … @@
+  final readiness = Readiness(db);
   final handler = buildHandler(
@@ … @@
     tls: config.tls,
+    logger: log,
+    audit: AuditLog(db),
+    readiness: readiness,
   );
@@ … @@
   final scheme = tls == null ? 'http' : 'https';
-  print('Serwer nasłuchuje na $scheme://${server.address.host}:${server.port}');
+  log.info('listening', {
+    'url': '$scheme://${server.address.host}:${server.port}',
+  });
 
+  HttpServer? redirect;
   if (config.httpRedirectPort case final port?) {
-    await shelf_io.serve(redirectToHttps(server.port), config.host, port);
-    print('Przekierowanie http://${server.address.host}:$port → HTTPS');
+    redirect = await shelf_io.serve(
+      redirectToHttps(server.port),
+      config.host,
+      port,
+    );
+    log.info('redirecting', {'from': 'http://${server.address.host}:$port'});
   }
```

Kaskada `..start()` zamiast `.start()` sprawia, że do zmiennej `dispatcher` trafia sam dyspozytor, a nie wynik `start()`. Podobnie serwer przekierowań (moduł 4.1) jest teraz zapamiętany w zmiennej `redirect`. Oba trzeba będzie zatrzymać. Błędy konfiguracji na samym początku `main` nadal idą na stderr zwykłym tekstem: logger powstaje dopiero z konfiguracji, więc wcześniej go nie ma.

Druga część jest nowa i stoi na końcu `main`. Serwer już nasłuchuje, więc `main` czeka teraz na sygnał, a po nim wykonuje kroki z diagramu:

```diff
+  // --- Zamykanie (moduł 8.1): SIGTERM (systemd, Docker, kill) i Ctrl+C ---
+  final signal = await Future.any([
+    ProcessSignal.sigint.watch().first,
+    // Windows nie obsługuje SIGTERM: watch() rzuca tam wyjątek.
+    if (!Platform.isWindows) ProcessSignal.sigterm.watch().first,
+  ]);
+  log.info('shutdown', {'signal': signal.name});
+  // 1. /ready odpowiada 503: równoważnik obciążenia przestaje nas wybierać.
+  readiness.shuttingDown = true;
+  // 2. Koniec przyjmowania połączeń; trwające żądania mogą się dokończyć.
+  final closing = server.close();
+  await redirect?.close(force: true);
+  // 3. Kanały na żywo i strumienie SSE same się nie skończą: zamykamy je
+  //    kodem 4503, a klienci połączą się z inną (albo nową) instancją.
+  live.closeAll(CloseCodes.serverShutdown, 'Restart serwera');
+  // 4. Bieżące przejście wysyłki powiadomień kończy się, reszta czeka
+  //    w kolejce w bazie na następne uruchomienie.
+  await dispatcher.stop();
+  // Bez `onTimeout`: `close()` zwraca w praktyce Future<ServerSocket>,
+  // a funkcja zwracająca Future<dynamic> nie przeszłaby kontroli typów
+  // w czasie wykonania. try/catch nie ma tego problemu.
+  try {
+    await closing.timeout(const Duration(seconds: 10));
+  } on TimeoutException {
+    log.warning('shutdown.forced', {'after': '10 s'});
+    await server.close(force: true);
+  }
+  // 5. Baza na końcu: wszystkie zapisy są już zakończone.
+  db.close();
+  log.info('stopped');
+  // Nasłuchiwanie sygnałów trzyma proces przy życiu; wychodzimy jawnie.
+  exit(0);
 }
```

Zwróć uwagę, że na `server.close()` nie czekamy od razu. Wynik trafia do zmiennej `closing`, a w tym czasie zamykamy kanały na żywo i wysyłkę powiadomień. Dopiero potem czekamy na `closing`, najwyżej 10 sekund. Gdyby `await` stał zaraz przy `close()`, `main` czekałby na koniec otwartych strumieni SSE, a te kończy dopiero `closeAll`, do którego by nie doszedł. Import `dart:async` jest potrzebny dla `TimeoutException`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (162 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:async';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/security_headers.dart';
import 'package:taskboard_server/src/live/live_handler.dart' show CloseCodes;
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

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

  final log = Logger(json: config.logJson, minimum: config.logLevel);
  Directory(config.dataDir).createSync(recursive: true);
  final db = openDatabase(config.databasePath);
  try {
    final applied = migrate(db);
    if (applied.isNotEmpty) log.info('migrations', {'applied': applied});
  } on StateError catch (e) {
    log.error('database', {'error': e.message});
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
  // Powiadomienia: kolejka w bazie i wysyłka w tle (moduł 6.4).
  final notifications = NotificationOutbox(db);
  final dispatcher = NotificationDispatcher(notifications, {
    DeviceKind.webhook: WebhookNotifier(http.Client()),
    DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
  })..start();
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
  final readiness = Readiness(db);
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
    minAppVersion: config.minAppVersion,
    idempotencyDb: db,
    devices: DeviceStore(db),
    notifications: notifications,
    allowLocalhostWebhooks: config.allowLocalhostWebhooks,
    tls: config.tls,
    logger: log,
    audit: AuditLog(db),
    readiness: readiness,
  );
  final server = await shelf_io.serve(
    handler,
    config.host,
    config.port,
    securityContext: tls,
    poweredByHeader: null, // nie ogłaszamy, na czym działa serwer
  );
  final scheme = tls == null ? 'http' : 'https';
  log.info('listening', {
    'url': '$scheme://${server.address.host}:${server.port}',
  });

  HttpServer? redirect;
  if (config.httpRedirectPort case final port?) {
    redirect = await shelf_io.serve(
      redirectToHttps(server.port),
      config.host,
      port,
    );
    log.info('redirecting', {'from': 'http://${server.address.host}:$port'});
  }

  // --- Zamykanie (moduł 8.1): SIGTERM (systemd, Docker, kill) i Ctrl+C ---
  final signal = await Future.any([
    ProcessSignal.sigint.watch().first,
    // Windows nie obsługuje SIGTERM: watch() rzuca tam wyjątek.
    if (!Platform.isWindows) ProcessSignal.sigterm.watch().first,
  ]);
  log.info('shutdown', {'signal': signal.name});
  // 1. /ready odpowiada 503: równoważnik obciążenia przestaje nas wybierać.
  readiness.shuttingDown = true;
  // 2. Koniec przyjmowania połączeń; trwające żądania mogą się dokończyć.
  final closing = server.close();
  await redirect?.close(force: true);
  // 3. Kanały na żywo i strumienie SSE same się nie skończą: zamykamy je
  //    kodem 4503, a klienci połączą się z inną (albo nową) instancją.
  live.closeAll(CloseCodes.serverShutdown, 'Restart serwera');
  // 4. Bieżące przejście wysyłki powiadomień kończy się, reszta czeka
  //    w kolejce w bazie na następne uruchomienie.
  await dispatcher.stop();
  // Bez `onTimeout`: `close()` zwraca w praktyce Future<ServerSocket>,
  // a funkcja zwracająca Future<dynamic> nie przeszłaby kontroli typów
  // w czasie wykonania. try/catch nie ma tego problemu.
  try {
    await closing.timeout(const Duration(seconds: 10));
  } on TimeoutException {
    log.warning('shutdown.forced', {'after': '10 s'});
    await server.close(force: true);
  }
  // 5. Baza na końcu: wszystkie zapisy są już zakończone.
  db.close();
  log.info('stopped');
  // Nasłuchiwanie sygnałów trzyma proces przy życiu; wychodzimy jawnie.
  exit(0);
}
```

</details>

Kroki po kolei, z uzasadnieniem:

1. **`/ready` → `503`:** równoważnik obciążenia przestaje wysyłać do nas nowe żądania.
2. **`server.close()`** bez `force`: koniec przyjmowania połączeń, trwające żądania mogą się dokończyć.
3. **`live.closeAll(4503)`:** połączenia WebSocket i strumienie SSE nie kończą się same. Bez tego kroku `server.close()` czekałby na strumienie SSE w nieskończoność. Klienci (`LiveWatcher`, moduł 5.4) traktują `4503` jak każde rozłączenie i łączą się ponownie, już z nową instancją.
4. **`dispatcher.stop()`:** czeka na koniec trwającego przejścia wysyłki powiadomień. Reszta zostaje w kolejce w bazie.
5. **Limit 10 s:** jeśli coś nie chce się skończyć, `close(force: true)`.
6. **`db.close()`** na końcu, gdy nikt już nie pisze.

> **Pułapka:** `server.close()` ma w sygnaturze typ `Future<dynamic>`, ale w czasie działania zwraca `Future<ServerSocket>`. Pierwsza wersja tego kodu używała `closing.timeout(..., onTimeout: () { ...; return server.close(force: true); })` i analizator nie zgłosił problemu. Przy pierwszym `SIGTERM` serwer zakończył się jednak wyjątkiem `type '() => Future<dynamic>' is not a subtype of type '(() => FutureOr<ServerSocket>)?' of 'onTimeout'` i kodem 255. Typy generyczne w Darcie są kowariantne, więc taki błąd wychodzi dopiero w czasie wykonania. `try`/`on TimeoutException` nie ma tego problemu. Wyłapał to test procesu.

`Future.any` z `.first` na obu sygnałach: drugi Ctrl+C w trakcie zamykania trafia już do domyślnej obsługi i kończy proces natychmiast. To wygodne, gdy zamykanie z jakiegoś powodu utknie.

Serwer deweloperski dostaje logger, audyt i `/ready`. Porządnego zamykania nie potrzebuje, bo przy pracy lokalnej Ctrl+C ma działać od razu.

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
     minAppVersion: config.minAppVersion,
   );
+  final log = Logger(json: config.logJson, minimum: config.logLevel);
+  final audit = AuditLog(db);
+  final readiness = Readiness(db);
   Handler build() => buildHandler(
@@ … @@
     allowLocalhostWebhooks: config.allowLocalhostWebhooks,
+    logger: log,
+    audit: audit,
+    readiness: readiness,
   );
```

Obiekty powstają raz, poza `build()`. Funkcja `build` tworzy handler od nowa po każdym przeładowaniu kodu (`onAfterReload`), a logger, audyt i `Readiness` mogą zostać te same.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (92 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/chaos.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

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
  // Powiadomienia: kolejka w bazie i wysyłka w tle (moduł 6.4).
  final notifications = NotificationOutbox(db);
  NotificationDispatcher(notifications, {
    DeviceKind.webhook: WebhookNotifier(http.Client()),
    DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
  }).start();
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
  final log = Logger(json: config.logJson, minimum: config.logLevel);
  final audit = AuditLog(db);
  final readiness = Readiness(db);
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
    minAppVersion: config.minAppVersion,
    idempotencyDb: db,
    devices: DeviceStore(db),
    notifications: notifications,
    allowLocalhostWebhooks: config.allowLocalhostWebhooks,
    logger: log,
    audit: audit,
    readiness: readiness,
  );

  var handler = build();
  await HotReloader.create(
    onAfterReload: (ctx) {
      handler = build(); // routing zbudowany od nowa, z nowym kodem
      print('Hot reload: ${ctx.result.name}');
    },
  );

  // Zawodna sieć do ćwiczeń (moduł 6.3), np. CHAOS=drop=0.3,delay=200.
  final unreliable = chaosFromEnvironment(Platform.environment['CHAOS']);
  if (unreliable != null) print('CHAOS: ${Platform.environment['CHAOS']}');

  final server = await shelf_io.serve(
    (Request request) => (unreliable?.call(handler) ?? handler)(request),
    config.host,
    config.port,
  );
  print('Serwer (dev) na http://${server.address.host}:${server.port}');
}
```

</details>

## 5. Testy

`testHandler` używa domyślnie cichego loggera, więc wyjście testów nie zawiera już linii każdego żądania:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   bool allowLocalhostWebhooks = false,
+  Logger? logger,
+  Readiness? readiness,
 }) {
@@ … @@
     allowLocalhostWebhooks: allowLocalhostWebhooks,
+    // Testy nie zaśmiecają wyjścia logiem każdego żądania.
+    logger: logger ?? Logger.silent(),
+    audit: AuditLog(database),
+    readiness: readiness,
   );
```

Test, który chce sprawdzić log, podaje własny `logger` zapisujący linie do listy. Audyt jest włączony zawsze, na tej samej bazie testowej, więc każdy test może zajrzeć do tabeli `audit_log`.

Nowy plik testów ma dwie grupy:

- **`Logger`**: format tekstowy i JSON (ze stałym czasem, żeby dało się porównać całą linię), pomijanie poziomów poniżej progu, zapis wyjątku i listy w JSON,
- **`z serwerem`**: handler z `testHandler` i loggerem JSON piszącym do listy. Sprawdza, że linia żądania nie zawiera tokenu, że udane i nieudane logowania trafiają do audytu z kontem, adresem e-mail i numerem żądania, że nieudana próba na nieistniejący adres wysłana ze starym tokenem Olka zapisuje się bez konta, a nie jako aktywność Olka, że `GET /audit` pokazuje tylko własne wpisy i że `/ready` po ustawieniu `shuttingDown` odpowiada `503`, a `/health` nadal `200`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (124 linii)</summary>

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
  AppVersion? minAppVersion,
  NotificationOutbox? notifications,
  bool allowLocalhostWebhooks = false,
  Logger? logger,
  Readiness? readiness,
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
    minAppVersion: minAppVersion,
    idempotencyDb: database,
    devices: DeviceStore(database),
    notifications: notifications,
    allowLocalhostWebhooks: allowLocalhostWebhooks,
    // Testy nie zaśmiecają wyjścia logiem każdego żądania.
    logger: logger ?? Logger.silent(),
    audit: AuditLog(database),
    readiness: readiness,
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

<details><summary>Pełny plik: <code>packages/taskboard_server/test/observability_test.dart</code> (186 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/observability_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  group('Logger', () {
    final time = DateTime.utc(2026, 12, 3, 12);
    late List<String> lines;
    Logger logger({bool json = false, Level minimum = Level.info}) =>
        Logger(json: json, minimum: minimum, write: lines.add, now: () => time);
    setUp(() => lines = []);

    test('tekst dla ludzi, JSON dla maszyn', () {
      logger().info('request', {'status': 200, 'path': '/health'});
      logger(json: true).info('request', {'status': 200, 'skip': null});
      expect(
        lines[0],
        '2026-12-03T12:00:00.000Z INFO    request status=200 path=/health',
      );
      expect(jsonDecode(lines[1]), {
        'time': '2026-12-03T12:00:00.000Z',
        'level': 'info',
        'msg': 'request',
        'status': 200, // liczba, nie tekst: da się po niej filtrować
      });
    });

    test('poziomy poniżej minimum są pomijane', () {
      logger(minimum: Level.warning)
        ..info('cisza')
        ..warning('głośno');
      expect(lines, hasLength(1));
    });

    test('wyjątek i lista w JSON', () {
      logger(json: true).error('unhandled', {
        'error': StateError('ups'),
        'applied': [1, 2],
      });
      final entry = jsonDecode(lines.single) as Map;
      expect(entry['error'], 'Bad state: ups');
      expect(entry['applied'], [1, 2]);
    });
  });

  group('z serwerem', () {
    late Database db;
    late Handler handler;
    late List<String> log;

    Future<Response> send(
      String method,
      String path, {
      String? token,
      Object? body,
    }) async => handler(
      Request(
        method,
        Uri.parse('http://localhost$path'),
        headers: {
          'authorization': ?(token == null ? null : 'Bearer $token'),
          'content-type': 'application/json',
        },
        body: body == null ? null : jsonEncode(body),
      ),
    );

    setUp(() {
      db = testDatabase();
      log = [];
      handler = testHandler(
        db: db,
        logger: Logger(json: true, write: log.add),
        readiness: Readiness(db),
      );
    });

    List<String> actions() => [
      for (final row in db.select('SELECT action FROM audit_log ORDER BY id'))
        row['action'] as String,
    ];

    test('log żądań: jedna linia JSON, bez tokenu', () async {
      final token = await loginAs(db, testSessions(db));
      await send('GET', '/api/projects', token: token);
      final entry = jsonDecode(log.single) as Map;
      expect(entry, containsPair('path', '/api/projects'));
      expect(entry, containsPair('status', 200));
      expect(entry['requestId'], hasLength(32));
      expect(log.single, isNot(contains(token)));
    });

    test('audyt logowań: udane i nieudane, z adresem e-mail i IP', () async {
      await testAccounts(db).register(
        const Credentials(
          email: 'ala@example.com',
          password: 'hasło testowe 123',
        ),
      );
      db.execute('UPDATE users SET email_verified = 1');
      Future<int> login(String password) async => (await send(
        'POST',
        '/api/auth/login',
        body: {'email': 'ala@example.com', 'password': password},
      )).statusCode;

      expect(await login('złe hasło 123'), 401);
      expect(await login('hasło testowe 123'), 200);
      final rows = db.select('SELECT * FROM audit_log ORDER BY id');
      expect(
        [for (final r in rows) r['action']],
        ['login.failed', 'login.succeeded'],
      );
      expect(rows[0]['user_id'], 1); // konto, na które próbowano

      expect(jsonDecode(rows[0]['details'] as String), {
        'email': 'ala@example.com',
      });
      expect(rows[1]['user_id'], 1);
      expect(rows[1]['request_id'], hasLength(32));
    });

    test('nieudane logowanie ze starym tokenem innego konta', () async {
      final olek = await loginAs(
        db,
        testSessions(db),
        email: 'olek@example.com',
      );
      final response = await send(
        'POST',
        '/api/auth/login',
        token: olek, // klient wysłał przy logowaniu stary token Olka
        body: {'email': 'nikt@example.com', 'password': 'hasło testowe 123'},
      );
      expect(response.statusCode, 401);
      final row = db.select('SELECT user_id, action FROM audit_log').single;
      expect((row['action'], row['user_id']), ('login.failed', null));
    });

    test('zmiany członków; GET /audit pokazuje tylko własne wpisy', () async {
      final ala = await loginAs(db, testSessions(db), email: 'ala@example.com');
      final olek = await loginAs(
        db,
        testSessions(db),
        email: 'olek@example.com',
      );
      await send('POST', '/api/projects', token: ala, body: {'name': 'Dom'});
      await send(
        'POST',
        '/api/projects/1/members',
        token: ala,
        body: {'email': 'olek@example.com', 'role': 'viewer'},
      );
      await send(
        'DELETE',
        '/api/projects/1/members/2',
        token: olek,
      ); // odchodzi
      expect(actions(), ['member.set', 'member.removed']);

      final own = await send('GET', '/api/audit', token: olek);
      final entries = jsonDecode(await own.readAsString()) as List;
      expect(entries.single, containsPair('action', 'member.removed'));
    });

    test('/ready: 200, a w trakcie zamykania 503', () async {
      final readiness = Readiness(db);
      handler = testHandler(db: db, readiness: readiness);
      expect((await send('GET', '/ready')).statusCode, 200);
      readiness.shuttingDown = true;
      final response = await send('GET', '/ready');
      expect(response.statusCode, 503);
      expect(jsonDecode(await response.readAsString()), {
        'status': 'shutting_down',
      });
      expect((await send('GET', '/health')).statusCode, 200); // proces żyje
    });
  });
}
```

</details>

Test procesu z modułu 7.2 czyta teraz log w JSON i sprawdza zamykanie: `SIGTERM` przy otwartym połączeniu WebSocket kończy się kodem `0`, połączenie dostaje `4503`, a ostatni wpis logu to `stopped`.

Najpierw klasa `ServerProcess`. Uruchamia serwer z `LOG_FORMAT=json` i każdą linię wyjścia czyta jako JSON. Adres serwera bierze z pola `url` wpisu `listening`, a nie wyrażeniem regularnym z tekstu. Nowa metoda `entries` wybiera wpisy o danym komunikacie:

Plik `packages/taskboard_server/test/integration/process_test.dart`:

```diff
 import 'package:test/test.dart';
+import 'package:web_socket_channel/io.dart';
 
 /// Serwer uruchomiony tak jak w produkcji: osobny proces, konfiguracja
-/// ze zmiennych środowiskowych, adres odczytany z jego wyjścia.
+/// ze zmiennych środowiskowych, logi w JSON, adres odczytany z logu.
 class ServerProcess {
   final Process process;
   final Uri url;
-  final List<String> output;
 
-  ServerProcess._(this.process, this.url, this.output);
+  /// Wszystkie linie logu, odczytane jako JSON (moduł 8.1).
+  final List<Map<String, Object?>> log;
 
+  ServerProcess._(this.process, this.url, this.log);
+
   static Future<ServerProcess> start(Map<String, String> environment) async {
@@ … @@
-      environment: environment,
+      environment: {...environment, 'LOG_FORMAT': 'json'},
     );
     addTearDown(process.kill); // także gdy test się wywróci
-    final output = <String>[];
+    final log = <Map<String, Object?>>[];
     final lines = process.stdout
         .transform(utf8.decoder)
         .transform(const LineSplitter())
-        .map((line) => (output..add(line)).last)
+        .map(
+          (line) => (log..add(jsonDecode(line) as Map<String, Object?>)).last,
+        )
         .asBroadcastStream();
     final ready = await lines
-        .firstWhere((line) => line.startsWith('Serwer nasłuchuje'))
+        .firstWhere((entry) => entry['msg'] == 'listening')
         .timeout(const Duration(seconds: 60));
-    lines.listen(null); // reszta wyjścia też trafia do `output`
-    final url = Uri.parse(RegExp(r'https?://\S+').firstMatch(ready)![0]!);
-    return ServerProcess._(process, url, output);
+    lines.listen(null); // reszta wyjścia też trafia do `log`
+    return ServerProcess._(process, Uri.parse(ready['url'] as String), log);
   }
+
+  List<Map<String, Object?>> entries(String msg) => [
+    for (final entry in log)
+      if (entry['msg'] == msg) entry,
+  ];
 }
```

Test prawdziwego serwera kończył się dotąd zabiciem procesu i sprawdzeniem, że kod wyjścia **nie** jest zerem (porządne zamykanie obiecywał właśnie ten moduł). Teraz w tym miejscu sprawdza log żądań, a zamykanie ma osobny test:

```diff
-    expect(server.output.first, startsWith('Migracje schematu: 1, 2, 3'));
+    expect(server.entries('migrations').single['applied'], hasLength(11));
 
-    server.process.kill(); // SIGTERM; zamykanie „po ludzku” w module 8.1
-    expect(await server.process.exitCode, isNot(0));
+    // Log żądań: numer żądania i status, ale żadnych tokenów ani haseł.
+    final requests = server.entries('request');
+    expect(requests.first['requestId'], hasLength(32));
+    expect(requests.map((r) => r['status']), containsAll([200, 201, 204]));
+    expect(server.log.toString(), isNot(contains('hasło testowe')));
+    expect(server.log.toString(), isNot(contains('Bearer')));
   }, timeout: const Timeout(Duration(minutes: 2)));
+
+  test(
+    'SIGTERM: porządne zamknięcie, WebSocket dostaje 4503',
+    () async {
+      final server = await ServerProcess.start(environment());
+      final ready = await HttpClient().getUrl(server.url.resolve('/ready'));
+      expect((await ready.close()).statusCode, 200);
+
+      final socket = IOWebSocketChannel.connect(
+        server.url.replace(scheme: 'ws').resolve('/api/live'),
+      );
+      final closed = socket.stream.drain<void>();
+      await socket.ready;
+
+      server.process.kill(ProcessSignal.sigterm);
+      await closed;
+      expect(socket.closeCode, 4503);
+      expect(await server.process.exitCode, 0);
+      expect(server.entries('shutdown').single['signal'], 'SIGTERM');
+      expect(server.log.last['msg'], 'stopped');
+    },
+    testOn: '!windows',
+    timeout: const Timeout(Duration(minutes: 2)),
+  );
```

Kolejność w teście zamykania ma znaczenie. `drain` zaczyna słuchać strumienia, zanim wyślemy sygnał, więc `closed` kończy się dokładnie wtedy, gdy serwer zamknie połączenie, i dopiero wtedy `closeCode` ma wartość. `testOn: '!windows'` pomija test tam, gdzie nie ma `SIGTERM`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/integration/process_test.dart</code> (128 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/integration/process_test.dart
@Tags(['integration'])
library;

import 'dart:convert';
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/io.dart';

/// Serwer uruchomiony tak jak w produkcji: osobny proces, konfiguracja
/// ze zmiennych środowiskowych, logi w JSON, adres odczytany z logu.
class ServerProcess {
  final Process process;
  final Uri url;

  /// Wszystkie linie logu, odczytane jako JSON (moduł 8.1).
  final List<Map<String, Object?>> log;

  ServerProcess._(this.process, this.url, this.log);

  static Future<ServerProcess> start(Map<String, String> environment) async {
    final process = await Process.start(
      Platform.resolvedExecutable, // ten sam `dart`, który uruchomił testy
      ['run', 'bin/server.dart'],
      environment: {...environment, 'LOG_FORMAT': 'json'},
    );
    addTearDown(process.kill); // także gdy test się wywróci
    final log = <Map<String, Object?>>[];
    final lines = process.stdout
        .transform(utf8.decoder)
        .transform(const LineSplitter())
        .map(
          (line) => (log..add(jsonDecode(line) as Map<String, Object?>)).last,
        )
        .asBroadcastStream();
    final ready = await lines
        .firstWhere((entry) => entry['msg'] == 'listening')
        .timeout(const Duration(seconds: 60));
    lines.listen(null); // reszta wyjścia też trafia do `log`
    return ServerProcess._(process, Uri.parse(ready['url'] as String), log);
  }

  List<Map<String, Object?>> entries(String msg) => [
    for (final entry in log)
      if (entry['msg'] == msg) entry,
  ];
}

void main() {
  late Directory dataDir;

  setUp(() {
    dataDir = Directory.systemTemp.createTempSync('taskboard_process');
    addTearDown(() => dataDir.deleteSync(recursive: true));
  });

  Map<String, String> environment([Map<String, String> extra = const {}]) => {
    'PORT': '0', // system wybierze wolny port, serwer go wypisze
    'DATA_DIR': dataDir.path,
    'TOKEN_SECRET': 'sekret-testowy-' * 3,
    ...extra,
  };

  test('błędna konfiguracja: kod 78 i czytelny komunikat', () async {
    final result = await Process.run(Platform.resolvedExecutable, [
      'run',
      'bin/server.dart',
    ], environment: environment({'PORT': 'osiemdziesiąt'}));
    expect(result.exitCode, 78);
    expect(result.stderr, contains('PORT musi być liczbą'));
  });

  test('prawdziwy serwer: e-mail w pliku, logowanie, dane w bazie', () async {
    final server = await ServerProcess.start(environment());
    final api = TaskboardApi(server.url);
    addTearDown(api.close);

    expect((await api.health())['status'], 'ok');
    const credentials = Credentials(
      email: 'ala@example.com',
      password: 'hasło testowe 123',
    );
    await api.register(credentials);
    // FileMailer (moduł 4.2) zapisał wiadomość w DATA_DIR/outbox.
    final mail = Directory('${dataDir.path}/outbox').listSync().single as File;
    final token = RegExp(r'token=(\S+)').firstMatch(mail.readAsStringSync())!;
    await api.verifyEmail(token[1]!);
    await api.login(const LoginRequest(credentials));
    await api.createProject(const NewProject(name: 'Dom'));

    expect(File('${dataDir.path}/taskboard.db').existsSync(), isTrue);
    expect(File('${dataDir.path}/token.secret').existsSync(), isFalse);
    expect(server.entries('migrations').single['applied'], hasLength(11));

    // Log żądań: numer żądania i status, ale żadnych tokenów ani haseł.
    final requests = server.entries('request');
    expect(requests.first['requestId'], hasLength(32));
    expect(requests.map((r) => r['status']), containsAll([200, 201, 204]));
    expect(server.log.toString(), isNot(contains('hasło testowe')));
    expect(server.log.toString(), isNot(contains('Bearer')));
  }, timeout: const Timeout(Duration(minutes: 2)));

  test(
    'SIGTERM: porządne zamknięcie, WebSocket dostaje 4503',
    () async {
      final server = await ServerProcess.start(environment());
      final ready = await HttpClient().getUrl(server.url.resolve('/ready'));
      expect((await ready.close()).statusCode, 200);

      final socket = IOWebSocketChannel.connect(
        server.url.replace(scheme: 'ws').resolve('/api/live'),
      );
      final closed = socket.stream.drain<void>();
      await socket.ready;

      server.process.kill(ProcessSignal.sigterm);
      await closed;
      expect(socket.closeCode, 4503);
      expect(await server.process.exitCode, 0);
      expect(server.entries('shutdown').single['signal'], 'SIGTERM');
      expect(server.log.last['msg'], 'stopped');
    },
    testOn: '!windows',
    timeout: const Timeout(Duration(minutes: 2)),
  );
}
```

</details>

```
00:08 +227: All tests passed!
```

## 6. Sprawdzenie: restart przy podłączonym kliencie

CLI dostaje polecenie `activity`. W klienta API dochodzi metoda, która pobiera `GET /api/audit` i zwraca wpisy jako zwykłe mapy:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
   Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');
+
+  /// Ostatnia aktywność na koncie z logu audytowego (moduł 8.1).
+  Future<List<Map<String, Object?>>> activity() async => [
+    for (final entry in await _send('GET', '$apiPrefix/audit') as List)
+      entry as Map<String, Object?>,
+  ];
 
   /// Urządzenia do powiadomień (moduł 6.4).
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (449 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:http/http.dart' as http;

import '../api.dart';
import '../app_version.dart';
import '../auth.dart';
import '../models/attachment.dart';
import '../models/device.dart';
import '../models/page.dart';
import '../models/project.dart';
import '../models/sync.dart';
import 'idempotency_key.dart';
import '../models/task.dart';
import '../problem.dart';

/// Błąd zwrócony przez API: status `4xx` albo `5xx` z opisem [problem].
final class ApiException implements Exception {
  final Problem problem;

  const ApiException(this.problem);

  int get status => problem.status;

  /// Serwer nie obsługuje już tej wersji aplikacji (moduł 6.1).
  bool get upgradeRequired => problem.type == upgradeRequiredType;

  @override
  String toString() => problem.toString();
}

/// Gdzie klient trzyma tokeny: w pamięci, w pliku (CLI), w bezpiecznym
/// magazynie systemu (aplikacja Flutter, moduł 9.2).
abstract interface class TokenStore {
  Future<TokenPair?> read();
  Future<void> write(TokenPair? tokens);
}

class MemoryTokenStore implements TokenStore {
  TokenPair? _tokens;

  @override
  Future<TokenPair?> read() async => _tokens;

  @override
  Future<void> write(TokenPair? tokens) async => _tokens = tokens;
}

/// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
/// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
///
/// Dokłada token dostępu do żądań, a po `401` raz odświeża tokeny
/// i ponawia żądanie.
class TaskboardApi {
  final Uri baseUrl;
  final http.Client _http;
  final TokenStore tokens;

  /// Wersja aplikacji wysyłana w każdym żądaniu (moduł 6.1).
  final String? appVersion;

  /// Ponawianie po błędzie sieci, przekroczeniu czasu albo `503`
  /// (moduł 6.3): najwyżej [maxAttempts] prób, pierwsza przerwa
  /// [retryDelay], każda następna dwa razy dłuższa.
  final int maxAttempts;
  final Duration retryDelay;
  final Duration timeout;

  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
  /// samym czasie dostały `401`.
  Future<bool>? _refreshing;

  TaskboardApi(
    this.baseUrl, {
    http.Client? client,
    TokenStore? tokens,
    this.appVersion,
    this.maxAttempts = 3,
    this.retryDelay = const Duration(milliseconds: 200),
    this.timeout = const Duration(seconds: 15),
  }) : _http = client ?? http.Client(),
       tokens = tokens ?? MemoryTokenStore();

  void close() => _http.close();

  Future<Map<String, Object?>> health() async =>
      await _send('GET', healthPath) as Map<String, Object?>;

  Future<Map<String, Object?>> info() async =>
      await _send('GET', infoPath) as Map<String, Object?>;

  /// Rejestracja; zwraca komunikat dla użytkownika.
  Future<String> register(Credentials credentials) async =>
      ((await _send('POST', '$apiPrefix/auth/register', credentials.toJson())
              as Map)['message']
          as String);

  Future<void> verifyEmail(String token) => _send(
    'POST',
    '$apiPrefix/auth/verify-email',
    TokenConfirmation(token).toJson(),
  );

  Future<void> requestPasswordReset(String email) => _send(
    'POST',
    '$apiPrefix/auth/password-reset',
    PasswordResetRequest(email).toJson(),
  );

  Future<void> resetPassword(String token, String password) => _send(
    'POST',
    '$apiPrefix/auth/password-reset/confirm',
    TokenConfirmation(token, password: password).toJson(),
  );

  Future<void> login(LoginRequest request) async => tokens.write(
    TokenPair.fromJson(
      await _send('POST', '$apiPrefix/auth/login', request.toJson())
          as Map<String, Object?>,
    ),
  );

  /// Logowanie ID tokenem od zewnętrznego dostawcy tożsamości.
  Future<void> loginWithIdToken(OidcLoginRequest request) async => tokens.write(
    TokenPair.fromJson(
      await _send('POST', '$apiPrefix/auth/oidc', request.toJson())
          as Map<String, Object?>,
    ),
  );

  /// Wylogowuje bieżące urządzenie. Tokeny znikają lokalnie nawet wtedy,
  /// gdy serwer jest nieosiągalny.
  Future<void> logout() async {
    try {
      await _send('POST', '$apiPrefix/auth/logout');
    } finally {
      await tokens.write(null);
    }
  }

  Future<void> logoutEverywhere() async {
    await _send('POST', '$apiPrefix/auth/logout-all');
    await tokens.write(null);
  }

  Future<List<SessionInfo>> listSessions() async => [
    for (final s in await _send('GET', '$apiPrefix/auth/sessions') as List)
      SessionInfo.fromJson(s as Map<String, Object?>),
  ];

  Future<void> revokeSession(int id) =>
      _send('DELETE', '$apiPrefix/auth/sessions/$id');

  Future<List<Project>> listProjects() async => [
    for (final p in await _send('GET', '$apiPrefix/projects') as List)
      Project.fromJson(p as Map<String, Object?>),
  ];

  /// [idempotencyKey]: patrz [createTask].
  Future<Project> createProject(
    NewProject input, {
    String? idempotencyKey,
  }) async => Project.fromJson(
    await _sendWith(
      'POST',
      '$apiPrefix/projects',
      body: input.toJson(),
      idempotencyKey: idempotencyKey ?? newIdempotencyKey(),
    ) as Map<String, Object?>,
  );

  Future<void> deleteProject(int id) =>
      _send('DELETE', '$apiPrefix/projects/$id');

  Future<List<Member>> listMembers(int projectId) async => [
    for (final m
        in await _send('GET', '$apiPrefix/projects/$projectId/members') as List)
      Member.fromJson(m as Map<String, Object?>),
  ];

  /// Dodaje członka albo zmienia jego rolę (wymaga roli właściciela).
  Future<Member> setMember(int projectId, MemberRequest request) async =>
      Member.fromJson(
        await _send(
          'POST',
          '$apiPrefix/projects/$projectId/members',
          request.toJson(),
        ) as Map<String, Object?>,
      );

  Future<void> removeMember(int projectId, int userId) =>
      _send('DELETE', '$apiPrefix/projects/$projectId/members/$userId');

  Future<Page<Task>> listTasks(
    int projectId, {
    bool? done,
    String? search,
    String? cursor,
    int? limit,
  }) async {
    final query = {
      if (done != null) 'done': '$done',
      'q': ?search,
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

  /// Klucz idempotencji pozwala bezpiecznie ponowić żądanie, którego
  /// odpowiedź zginęła. Bez podanego klucza każde wywołanie dostaje nowy:
  /// chroni to ponowienia w obrębie wywołania. Kto ponawia operację
  /// później (kolejka offline), podaje zapamiętany klucz.
  Future<Task> createTask(
    int projectId,
    NewTask input, {
    String? idempotencyKey,
  }) async => Task.fromJson(
    await _sendWith(
      'POST',
      '$apiPrefix/projects/$projectId/tasks',
      body: input.toJson(),
      idempotencyKey: idempotencyKey ?? newIdempotencyKey(),
    ) as Map<String, Object?>,
  );

  Future<Task> updateTask(int id, TaskPatch patch) async => Task.fromJson(
    await _send('PATCH', '$apiPrefix/tasks/$id', patch.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');

  /// Ostatnia aktywność na koncie z logu audytowego (moduł 8.1).
  Future<List<Map<String, Object?>>> activity() async => [
    for (final entry in await _send('GET', '$apiPrefix/audit') as List)
      entry as Map<String, Object?>,
  ];

  /// Urządzenia do powiadomień (moduł 6.4).
  Future<List<Device>> listDevices() async => [
    for (final d in await _send('GET', '$apiPrefix/devices') as List)
      Device.fromJson(d as Map<String, Object?>),
  ];

  Future<DeviceRegistration> registerDevice(NewDevice device) async =>
      DeviceRegistration.fromJson(
        await _send('POST', '$apiPrefix/devices', device.toJson())
            as Map<String, Object?>,
      );

  Future<void> removeDevice(int id) =>
      _send('DELETE', '$apiPrefix/devices/$id');

  /// Zmiany w projekcie od numeru [since]; bez niego pełny stan (moduł 6.2).
  Future<ProjectChanges> getChanges(int projectId, {int? since}) async =>
      ProjectChanges.fromJson(
        await _send(
          'GET',
          Uri(
            path: '$apiPrefix/projects/$projectId/changes',
            queryParameters: {'since': ?since?.toString()},
          ).toString(),
        ) as Map<String, Object?>,
      );

  Future<List<Attachment>> listAttachments(int taskId) async => [
    for (final a
        in await _send('GET', '$apiPrefix/tasks/$taskId/attachments') as List)
      Attachment.fromJson(a as Map<String, Object?>),
  ];

  /// Wysyła plik jako `multipart/form-data` w polu `file`.
  Future<Attachment> uploadAttachment(
    int taskId,
    String filename,
    List<int> bytes,
  ) async {
    http.BaseRequest build() =>
        http.MultipartRequest(
            'POST',
            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
          )
          ..files.add(
            http.MultipartFile.fromBytes('file', bytes, filename: filename),
          );
    return Attachment.fromJson(
      await _sendRequest(build) as Map<String, Object?>,
    );
  }

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) =>
      _sendWith(method, path, body: body);

  Future<Object?> _sendWith(
    String method,
    String path, {
    Object? body,
    String? idempotencyKey,
  }) {
    http.BaseRequest build() {
      final request = http.Request(method, baseUrl.resolve(path));
      if (idempotencyKey != null) {
        request.headers[idempotencyKeyHeader] = idempotencyKey;
      }
      if (body != null) {
        request.headers['content-type'] = 'application/json; charset=utf-8';
        request.body = jsonEncode(body);
      }
      return request;
    }

    return _sendRequest(build);
  }

  /// [build] tworzy żądanie od nowa: wysłanego `BaseRequest` nie da się
  /// wysłać drugi raz, a po odświeżeniu tokenów ponawiamy żądanie.
  Future<Object?> _sendRequest(http.BaseRequest Function() build) async {
    final used = await tokens.read();
    final first = build();
    // 401 z logowania czy odświeżania to ostateczna odpowiedź.
    final retryable = !{
      '$apiPrefix/auth/login',
      '$apiPrefix/auth/oidc',
      '$apiPrefix/auth/refresh',
    }.contains(first.url.path);
    var response = await _sendWithRetries(build, used);
    if (response.statusCode == 401 && used != null && retryable) {
      final current = await tokens.read();
      // Ktoś już odświeżył tokeny, gdy to żądanie było w drodze: wystarczy
      // je ponowić. Inaczej odświeżamy sami (jedno odświeżanie naraz).
      if (current == null || current.accessToken == used.accessToken) {
        await _refreshTokens();
      }
      // Po udanym odświeżeniu ponawiamy z nowym tokenem. Po nieudanym
      // tokenów już nie ma: ponawiamy bez nich, bo żądanie mogło być
      // publiczne (np. rejestracja), a odrzucił je tylko nieważny token.
      response = await _sendWithRetries(build, await tokens.read());
    }
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
  }

  static const _idempotentMethods = {'GET', 'HEAD', 'PUT', 'DELETE'};
  final _jitter = Random();

  /// Ponawia żądanie, ale tylko gdy powtórzenie jest bezpieczne: metody
  /// idempotentne i `POST` z kluczem idempotencji. Zwykły `POST` po
  /// utracie odpowiedzi mógł się już wykonać; drugi utworzyłby duplikat.
  Future<http.Response> _sendWithRetries(
    http.BaseRequest Function() build,
    TokenPair? tokens,
  ) async {
    for (var attempt = 1; ; attempt++) {
      final request = build();
      final last =
          attempt >= maxAttempts ||
          !(_idempotentMethods.contains(request.method) ||
              request.headers.containsKey(idempotencyKeyHeader));
      try {
        final response = await _sendOnce(request, tokens).timeout(timeout);
        if (response.statusCode != 503 || last) return response;
      } on http.ClientException {
        if (last) rethrow;
      } on TimeoutException {
        // Przekroczenie czasu nie przerywa żądania: serwer mógł je wykonać.
        if (last) rethrow;
      }
      final delay = retryDelay * pow(2, attempt - 1);
      await Future<void>.delayed(delay * (0.5 + _jitter.nextDouble() * 0.5));
    }
  }

  Future<http.Response> _sendOnce(
    http.BaseRequest request,
    TokenPair? tokens,
  ) async {
    request.headers['accept'] = 'application/json';
    if (appVersion case final version?) {
      request.headers[appVersionHeader] = version;
    }
    if (tokens != null) {
      request.headers['authorization'] = 'Bearer ${tokens.accessToken}';
    }
    return http.Response.fromStream(await _http.send(request));
  }

  /// Odświeża tokeny (np. gdy kanał na żywo odrzucił token). `false`:
  /// sesja się skończyła, trzeba zalogować się ponownie.
  Future<bool> refreshSession() => _refreshTokens();

  /// Jedno odświeżanie naraz: równoczesne wywołania dostają ten sam
  /// `Future`. Dwa odświeżenia tym samym tokenem serwer uznałby za
  /// kradzież tokenu i zakończyłby sesję.
  Future<bool> _refreshTokens() =>
      _refreshing ??= _refresh().whenComplete(() => _refreshing = null);

  Future<bool> _refresh() async {
    final current = await tokens.read();
    if (current == null) return false;
    final request = http.Request(
      'POST',
      baseUrl.resolve('$apiPrefix/auth/refresh'),
    );
    request.headers['content-type'] = 'application/json; charset=utf-8';
    request.body = jsonEncode(RefreshRequest(current.refreshToken).toJson());
    final response = await _sendOnce(request, null);
    if (response.statusCode != 200) {
      await tokens.write(null); // sesja się skończyła: trzeba się zalogować
      return false;
    }
    await tokens.write(
      TokenPair.fromJson(jsonDecode(response.body) as Map<String, Object?>),
    );
    return true;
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

</details>

W CLI nowe polecenie trafia do pomocy i do `switch` z poleceniami. Wypisuje jedną linię na wpis: czas, zdarzenie, cel (jeśli jest) i adres:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
   sessions                     zalogowane urządzenia
+  activity                     ostatnia aktywność na koncie (log audytowy)
   session-rm <sesja>           wyloguj wskazane urządzenie
@@ … @@
         file.save(replica); // także po błędzie: wysłane zmiany są już z kolejki
       }
+    case ['activity']:
+      for (final entry in await api.activity()) {
+        print(
+          '${entry['at']}  ${entry['action']}'
+          '${entry['target'] == null ? '' : '  ${entry['target']}'}'
+          '  z ${entry['ip'] ?? '?'}',
+        );
+      }
     case ['devices']:
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (507 linii)</summary>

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
import 'package:taskboard_client/src/replica_file.dart';
import 'package:taskboard_client/src/sse.dart';
import 'package:taskboard_client/src/webhook_listener.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Wersja tego klienta, wysyłana w nagłówku `x-app-version` (moduł 6.1).
const clientVersion = '1.2.0';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt]
                         [--app-version 1.0.0] <polecenie>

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
  activity                     ostatnia aktywność na koncie (log audytowy)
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
  events <projekt> [--since=N] to samo przez Server-Sent Events

Praca offline (lokalna kopia projektu, bez połączenia z serwerem):
  local <projekt>              zadania z kopii i liczba zmian w kolejce
  local-add <projekt> <tytuł>  nowe zadanie
  local-done <projekt> <zad.>  oznacz jako zrobione
  local-title <projekt> <zad.> <tytuł>
                               zmień tytuł
  local-rm <projekt> <zad.>    usuń zadanie
  sync <projekt>               wyślij kolejkę i pobierz zmiany innych
  Nowe zadania mają ujemne id; podawaj je po --, np. local-done 1 -- -1

Powiadomienia (moduł 6.4):
  devices                      zarejestrowane urządzenia
  device-add-file              powiadomienia do pliku na serwerze
  device-add-webhook <port>    webhook na http://localhost:<port>/hook
  device-rm <urządzenie>       wyrejestruj urządzenie
  webhook-listen <port> [--fail=N]
                               odbieraj webhooki (N pierwszych: błąd 500)''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    // Do ćwiczeń: udajemy starszą (albo nowszą) wersję klienta.
    ..addOption('app-version', defaultsTo: clientVersion)
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
    ..addOption('since')
    ..addOption('fail', defaultsTo: '0')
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
    appVersion: args.option('app-version'),
  );
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln(
      e.upgradeRequired
          ? 'Ta wersja klienta (${api.appVersion}) jest za stara dla serwera. '
                'Zaktualizuj klienta.\n${e.problem.detail}'
          : 'Błąd API: $e',
    );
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
      if (info['minAppVersion'] case final String minimum) {
        print('minimalna wersja klienta: $minimum (ta: ${api.appVersion})');
      }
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
          case LiveUpgradeRequired():
            print('Serwer wymaga nowszej wersji klienta: zaktualizuj go');
            await sigint.cancel();
            return 1;
        }
      }
      await sigint.cancel();
    case [
      'local' || 'local-add' || 'local-done' || 'local-title' || 'local-rm',
      final id,
      ...final rest,
    ]:
      final projectId = int.parse(id);
      final file = ReplicaFile(projectId);
      final replica = file.load(projectId);
      try {
        switch ([args.rest.first, ...rest]) {
          case ['local']:
            final tasks = replica.tasks.values.toList()
              ..sort((a, b) => a.id.compareTo(b.id));
            tasks.forEach(printTask);
            print(
              'W kolejce: ${replica.pending.length}, '
              'ostatnia zmiana z serwera: ${replica.lastSeq ?? '-'}',
            );
          case ['local-add', final title]:
            printTask(replica.add(NewTask(title: title)));
          case ['local-done', final task]:
            replica.update(int.parse(task), const TaskPatch(done: true));
          case ['local-title', final task, final title]:
            replica.update(int.parse(task), TaskPatch(title: title));
          case ['local-rm', final task]:
            replica.delete(int.parse(task));
          default:
            stderr.writeln(_usage);
            return 64;
        }
      } on ArgumentError catch (e) {
        stderr.writeln('Nie ma zadania ${e.invalidValue} w lokalnej kopii');
        return 1;
      }
      file.save(replica);
    case ['sync', final id]:
      final projectId = int.parse(id);
      final file = ReplicaFile(projectId);
      final replica = file.load(projectId);
      try {
        final report = await synchronize(api, replica);
        print(
          'Wysłano: ${report.pushed}, '
          '${report.snapshot ? 'pobrano pełny stan' : 'pobrano zmian: ${report.pulled}'}, '
          'ostatnia zmiana: ${replica.lastSeq}',
        );
        report.conflicts.forEach(print);
      } finally {
        file.save(replica); // także po błędzie: wysłane zmiany są już z kolejki
      }
    case ['activity']:
      for (final entry in await api.activity()) {
        print(
          '${entry['at']}  ${entry['action']}'
          '${entry['target'] == null ? '' : '  ${entry['target']}'}'
          '  z ${entry['ip'] ?? '?'}',
        );
      }
    case ['devices']:
      for (final d in await api.listDevices()) {
        print('${d.id}\t${d.kind.name}\t${d.address}');
      }
    case ['device-add-file']:
      final registered = await api.registerDevice(
        const NewDevice(kind: DeviceKind.file),
      );
      print('Zarejestrowano urządzenie ${registered.device.id} (plik)');
    case ['device-add-webhook', final port]:
      final registered = await api.registerDevice(
        NewDevice(
          kind: DeviceKind.webhook,
          address: 'http://localhost:$port/hook',
        ),
      );
      // Sekret serwer pokazuje tylko raz: zapisujemy go dla odbiornika.
      webhookSecretFile(int.parse(port)).writeAsStringSync(registered.secret);
      print(
        'Zarejestrowano urządzenie ${registered.device.id}: '
        '${registered.device.address}',
      );
    case ['device-rm', final id]:
      await api.removeDevice(int.parse(id));
      print('Usunięto urządzenie $id');
    case ['webhook-listen', final port]:
      final secretFile = webhookSecretFile(int.parse(port));
      if (!secretFile.existsSync()) {
        stderr.writeln('Brak sekretu: najpierw device-add-webhook $port');
        return 1;
      }
      await listenForWebhooks(
        int.parse(port),
        secretFile.readAsStringSync(),
        failFirst: int.parse(args.option('fail')!),
      );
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

Serwer z logiem JSON, Ala obserwuje projekt, Olek dodaje zadanie, a potem serwer dostaje `SIGTERM` i zostaje uruchomiony ponownie:

```bash
LOG_FORMAT=json dart run bin/server.dart
curl -s http://localhost:8080/ready
# {"status":"ready","pendingNotifications":0}
dart run taskboard_client watch 1           # terminal Ali
dart run taskboard_client task-add 1 Mleko  # terminal Olka
kill -TERM <pid serwera>
LOG_FORMAT=json dart run bin/server.dart    # nowa „wersja”
dart run taskboard_client task-add 1 Chleb  # terminal Olka
```

Log serwera przy zamykaniu:

```json
{"time":"2026-12-03T22:28:33.845401Z","level":"info","msg":"shutdown","signal":"SIGTERM"}
{"time":"2026-12-03T22:28:33.852776Z","level":"info","msg":"stopped"}
```

Terminal Ali:

```
Obserwuję projekt 1 (ostatnie zdarzenie: 0)
#1 created zadanie 1: Mleko [ ]
Rozłączono; ponowna próba za 352 ms
Rozłączono; ponowna próba za 533 ms
Rozłączono; ponowna próba za 1889 ms
Rozłączono; ponowna próba za 2748 ms
Obserwuję projekt 1 (ostatnie zdarzenie: 1)
#2 created zadanie 2: Chleb [ ]
```

Restart serwera to dla Ali kilka sekund przerwy, bez utraty zdarzeń. Jej aktywność na koncie, z nieudaną próbą logowania złym hasłem:

```
$ dart run taskboard_client activity
2026-12-03T22:28:28.133829Z  member.set  project:1  z 127.0.0.1
2026-12-03T22:28:27.846292Z  login.failed  z 127.0.0.1
2026-12-03T22:28:27.087262Z  login.succeeded  z 127.0.0.1
```

> **W produkcji:** przy wdrożeniu bez przerwy (*rolling deployment*) między krokiem 1 a 2 robi się zwykle kilkusekundową pauzę. Równoważnik obciążenia sprawdza `/ready` co kilka sekund, więc potrzebuje chwili, żeby zauważyć `503` i przestać kierować ruch. Dopiero potem serwer przestaje przyjmować połączenia. Oprócz logów przydają się **metryki** (liczba żądań, czasy odpowiedzi, długość kolejki powiadomień) wystawiane np. w formacie Prometheusa na osobnym porcie, i **śledzenie** (*tracing*, OpenTelemetry), które łączy logi jednego żądania przez wiele usług. Dla jednego serwera z SQLite logi strukturalne z `requestId` w większości wypadków wystarczą.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Format logu | `LOG_FORMAT=json` w produkcji, `text` lokalnie | Jedna linia = jedno zdarzenie, na stdout. |
| Treść | stały komunikat + pola: `request status=200 ms=3.2` | Nie składaj zmiennych w zdanie. |
| Log żądań | własny `requestLog` z `requestId`, także dla WebSocketów (`101`) | Nigdy nagłówki ani treść: tam są tokeny i hasła. |
| Błędy `500` | `log.error('unhandled', {requestId, error, stack})` | Klient dostaje tylko `requestId`. |
| Audyt | tabela `audit_log`: logowania, członkowie, urządzenia, sesje | Wpis musi przetrwać usunięcie użytkownika (bez kluczy obcych). |
| Nieudane logowanie | zapisane przy koncie, na które próbowano | Nie przy koncie z tokenu wysłanego „przy okazji”. |
| `/health` | żyje: `200` | Gdy milczy, proces trzeba zrestartować. |
| `/ready` | baza odpowiada i serwer się nie zamyka; inaczej `503` | `503` = „nie kieruj do mnie ruchu”, nie „zabij mnie”. |
| Zamykanie | `SIGTERM`/`SIGINT` → 503 na `/ready`, `server.close()`, `closeAll(4503)`, `dispatcher.stop()`, `db.close()`, kod `0` | Bez zamknięcia kanałów na żywo `server.close()` czeka w nieskończoność. |

---

## Podsumowanie

- Logi strukturalne: stały komunikat i pola, JSON w produkcji, tekst lokalnie, zawsze na stdout.
- Każde żądanie, także WebSocket, ma linię z `requestId`, a w logach nigdy nie ma tokenów ani haseł.
- Log audytowy to trwała część danych: logowania, uprawnienia, urządzenia, sesje. Nieudane logowanie należy do konta, na które próbowano się dostać.
- `/health` mówi „żyję”, `/ready` mówi „przyjmuję ruch”. Tylko `/ready` sprawdza zależności.
- Porządne zamykanie: `503` na `/ready`, koniec nowych połączeń, zamknięcie kanałów na żywo, zatrzymanie zadań w tle, limit czasu, zamknięcie bazy, kod `0`.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność zamykania (Przewidź wynik)

Co się stanie przy `SIGTERM`, jeśli w `bin/server.dart`:

1. `db.close()` przenieść na początek, przed `server.close()`,
2. usunąć `live.closeAll(...)`, a klient ma otwarty strumień SSE (moduł 5.5),
3. usunąć `exit(0)` z końca `main`?

<details><summary>Odpowiedź</summary>

1. Żądania, które jeszcze trwają, i bieżąca wysyłka powiadomień próbują pisać do zamkniętej bazy. Kończą się wyjątkiem (`500` dla klientów), a wynik wysyłki powiadomienia nie zostaje zapisany.
2. `server.close()` czeka na zakończenie odpowiedzi, a strumień SSE nie kończy się nigdy. Po 10 s zadziała limit i `close(force: true)`, więc zamknięcie trwa 10 s zamiast milisekund, a klient SSE dostaje zerwane połączenie zamiast porządnego końca. Połączeń WebSocket to nie dotyczy, bo są przejęte i serwer HTTP na nie nie czeka, ale też nie dostaną kodu `4503`.
3. Proces nie kończy się po „stopped”: nasłuchiwanie drugiego sygnału (`watch()` na tym, który nie przyszedł) trzyma pętlę zdarzeń przy życiu. Zarządca procesów po swoim limicie czasu wyśle `SIGKILL`.

</details>

### Ćwiczenie 2: Logowanie „na wszelki wypadek” (Znajdź błąd)

```dart nocheck
Middleware debugLog() => (inner) => (request) async {
  final body = await request.readAsString();
  print('${DateTime.now()} ${request.method} ${request.url} '
      '${request.headers} $body');
  final response = await inner(request.change(body: body));
  print('-> ${response.statusCode}');
  return response;
};
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Nagłówki w logu:** `Authorization: Bearer …` daje każdemu z dostępem do logów możliwość działania jako użytkownik.
2. **Treść w logu:** hasła przy logowaniu i rejestracji, dane osobowe, a przy załącznikach megabajty binarnych danych.
3. **Odczyt całej treści przed obsługą:** omija limit rozmiaru z `limitBody` (jeśli middleware stoi przed nim) i psuje strumieniowanie (`multipart`, moduł 2.5). `readAsString` zakłada też UTF-8, a załączniki nim nie są.
4. **Dwie linie na żądanie bez wspólnego identyfikatora:** przy równoległych żądaniach nie wiadomo, która odpowiedź należy do którego żądania.
5. **`DateTime.now()` w lokalnej strefie i tekst zamiast pól:** nie da się porównywać ani filtrować.
6. **`request.url` z parametrami:** zapytania mogą zawierać dane wrażliwe (np. token w `?token=` z linku w e-mailu).
7. **Wyjątek z `inner` nie jest logowany** (brak `try`), a przejęte połączenia nie mają linii wyniku.

</details>

### Ćwiczenie 3: Wykrywanie zgadywania haseł (Zadanie)

Dodaj do `/ready` (albo osobnego endpointu `/metrics`) liczbę nieudanych logowań z ostatnich 5 minut, z logu audytowego, i ostrzeżenie w logu (`log.warning('login.burst', …)`), gdy z jednego adresu IP przyjdzie ich więcej niż 20 w ciągu minuty. Gdzie umieścić sprawdzenie, żeby nie spowalniało logowania?

<details><summary>Propozycja rozwiązania</summary>

- Licznik: `SELECT count(*) FROM audit_log WHERE action = 'login.failed' AND at > ?` z czasem sprzed 5 minut. Dla wydajności przyda się indeks `(action, at)`.
- Ostrzeżenie: zamiast pytać bazę przy każdym logowaniu, liczyć w pamięci, np. w `LoginThrottle` z modułu 4.2, który i tak zlicza nieudane próby na adres. Gdy licznik dla adresu przekroczy próg, zapisać `log.warning('login.burst', {'ip': …, 'count': …})`, najwyżej raz na minutę na adres, żeby atak nie zalał też logów.
- Alternatywa: zadanie w tle (moduł 8.3) co minutę grupuje `login.failed` po `ip` i loguje przekroczenia. Logowanie nie jest wtedy spowalniane wcale, za cenę minutowego opóźnienia ostrzeżenia.
- Właściwa reakcja na atak (blokada, CAPTCHA) to już zadanie `LoginThrottle`. Log ma pozwolić go zauważyć i zbadać.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Testy integracyjne](../07-testing/02-testy-integracyjne.md) · **Następny moduł:** [Wiele rdzeni](02-wiele-rdzeni.md) · [Spis treści](../README.md)
