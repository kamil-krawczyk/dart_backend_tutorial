---
id: "6.3"
title: "Idempotencja i ponawianie"
difficulty: "advanced"
section: "06-apps"
prerequisites:
  - "Offline i synchronizacja"
---

# 6.3 Idempotencja i ponawianie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Offline i synchronizacja](02-synchronizacja.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego po błędzie sieci klient nie wie, czy operacja się wykonała
  2. Wiedzieć, które żądania wolno ponowić bez ryzyka, a które nie
  3. Zbudować middleware `Idempotency-Key`, który zapamiętuje odpowiedzi i odtwarza je przy powtórzeniu
  4. Ponawiać żądania w kliencie z limitem czasu i rosnącymi przerwami
  5. Sprawdzać zachowanie aplikacji pod „chaosem”: zgubionymi odpowiedziami i błędami `503`

---

## 1. Dwa generały i jedno zadanie

Aplikacja wysyła `POST /projects/1/tasks` z „Mleko”. Połączenie się zrywa. Co się stało?

1. Żądanie nie dotarło do serwera: zadania nie ma.
2. Żądanie dotarło, serwer zapisał zadanie, ale odpowiedź zginęła po drodze: **zadanie jest**.

Z punktu widzenia klienta oba przypadki wyglądają identycznie: `ClientException` albo przekroczony limit czasu. Ponowienie żądania w przypadku 2 utworzy drugie „Mleko”. Brak ponowienia w przypadku 1 zgubi zadanie. Klient nie ma jak tego rozróżnić. To praktyczna wersja klasycznego problemu dwóch generałów: przez zawodny kanał nie da się uzyskać pewności, że druga strona wie to, co my.

W module 6.2 widzieliśmy ten problem w kolejce offline: zmiana zostaje w kolejce, dopóki nie dostaniemy odpowiedzi. Przy zgubionej odpowiedzi kolejne `sync` utworzy zadanie drugi raz.

Wyjście jest jedno: sprawić, żeby **powtórzenie było nieszkodliwe**. Operacje, dla których wykonanie dwa razy daje ten sam wynik co raz, nazywamy idempotentnymi.

| Metoda | Idempotentna? | Uwagi |
|--------|---------------|-------|
| `GET`, `HEAD` | tak | Nic nie zmieniają. |
| `PUT` | tak | „Ustaw na X” dwa razy to wciąż X. |
| `DELETE` | tak (stan) | Drugie wywołanie dostanie `404`, ale zasób i tak nie istnieje. |
| `PATCH` | zależy | `{"done": true}` jest idempotentny, „dodaj 1 do licznika” nie. Z `version` (moduł 3.4) drugie wywołanie dostanie `409`. |
| `POST` | **nie** | Każde wywołanie tworzy nowy zasób. |

### Co zbudujemy

1. **Klucz idempotencji** (sekcja 2): klient dokłada do `POST` losowy klucz operacji, a wspólny kod umie go wygenerować.
2. **Middleware po stronie serwera** (sekcja 3): zapamiętuje odpowiedzi pod kluczem w bazie i odtwarza je przy powtórzeniu.
3. **Ponawianie w kliencie** (sekcja 4): `TaskboardApi` ponawia żądania po błędzie sieci, ale tylko wtedy, gdy to bezpieczne. Kolejka offline z modułu 6.2 zapisuje klucz razem ze zmianą.
4. **Chaos** (sekcja 5): middleware, który na `localhost` gubi odpowiedzi i zwraca `503`, żeby dało się to wszystko zobaczyć w działaniu.
5. **Testy i sprawdzenie** (sekcje 6–7).

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. `Idempotency-Key`

Pomysł (spopularyzowany przez API płatności, a dziś opisany w szkicu standardu IETF): klient dokłada do `POST` nagłówek z losowym kluczem, unikalnym dla **operacji**. Serwer zapamiętuje odpowiedź pod tym kluczem. Powtórzenie z tym samym kluczem dostaje zapamiętaną odpowiedź, a operacja nie wykonuje się drugi raz.

```
POST /api/projects/1/tasks
idempotency-key: 3f9c1b0e8a2d4f6b9c0e1a2b3c4d5e6f
{"title": "Mleko"}
```

Klucz musi być generowany **raz na operację** i używany we wszystkich jej ponowieniach. Nowy klucz przy każdej próbie niczego nie chroni.

Tak wygląda przypadek 2 z sekcji 1, tym razem z kluczem:

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    participant B as tabela idempotency_keys
    K->>S: POST /projects/1/tasks, klucz K1
    S->>B: rezerwacja K1, jeszcze bez odpowiedzi
    Note over S: zadanie 1 zapisane w bazie
    S->>B: zapis odpowiedzi 201 pod K1
    S--xK: odpowiedź ginie po drodze
    Note over K: błąd sieci, przerwa
    K->>S: ten sam POST, ten sam klucz K1
    S->>B: odczyt K1, jest zapisana odpowiedź
    S-->>K: 201 z zadaniem 1 i idempotent-replayed true
```

Drugie żądanie w ogóle nie dociera do tras: middleware odpowiada za nie z bazy. Klient dostaje to samo zadanie nr 1, które powstało za pierwszym razem.

Klucz generujemy we wspólnym kodzie. `Random.secure` działa w VM, we Flutterze i w przeglądarce, a 128 bitów losowości wyklucza przypadkowe zderzenia:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/idempotency_key.dart
import 'dart:math';

final _random = Random.secure();

/// Nowy klucz idempotencji: 128 losowych bitów jako 32 znaki szesnastkowe.
/// Losowość z `Random.secure` działa w VM, we Flutterze i w przeglądarce.
String newIdempotencyKey() => [
  for (var i = 0; i < 16; i++)
    _random.nextInt(256).toRadixString(16).padLeft(2, '0'),
].join();
```

Nazwa nagłówka trafia do stałych API, obok ścieżek. Korzystają z niej middleware na serwerze, klient i testy. Plik `packages/taskboard_shared/lib/src/api.dart`:

```diff
 const infoPath = '$apiPrefix/info';
+
+/// Nagłówek z kluczem idempotencji żądania `POST` (moduł 6.3).
+const idempotencyKeyHeader = 'idempotency-key';
```

Nowy plik z generatorem klucza trzeba wyeksportować. Plik `packages/taskboard_shared/lib/taskboard_shared.dart`:

```diff
 export 'src/auth.dart';
+export 'src/client/idempotency_key.dart';
 export 'src/client/live_watcher.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/api.dart</code> (18 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/api.dart
/// Wersja API, którą rozumieją serwer i klienci.
const apiVersion = 1;

/// Domyślny port serwera tablicy zadań.
const defaultPort = 8080;

/// Ścieżka endpointu sprawdzającego, czy serwer działa.
const healthPath = '/health';

/// Prefiks wszystkich endpointów API.
const apiPrefix = '/api';

/// Informacje o API i czas serwera.
const infoPath = '$apiPrefix/info';

/// Nagłówek z kluczem idempotencji żądania `POST` (moduł 6.3).
const idempotencyKeyHeader = 'idempotency-key';
```

</details>

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (23 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
export 'src/app_version.dart';
export 'src/auth.dart';
export 'src/client/idempotency_key.dart';
export 'src/client/live_watcher.dart';
export 'src/client/project_replica.dart';
export 'src/client/taskboard_api.dart';
export 'src/live/messages.dart';
export 'src/models/attachment.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/sync.dart';
export 'src/models/task.dart';
export 'src/problem.dart';
export 'src/validation.dart';
```

</details>

## 3. Serwer: middleware idempotencji

Zapamiętane odpowiedzi trafiają do tabeli (migracja 9). Kluczem głównym jest para (użytkownik, klucz): klucz jednego użytkownika nie może odtworzyć odpowiedzi innego, bo byłby to wyciek danych.

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   INSERT INTO event_log_state VALUES (1, 0);
   ''',
+
+  // 9: odpowiedzi zapamiętane dla kluczy idempotencji
+  '''
+  CREATE TABLE idempotency_keys (
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    key TEXT NOT NULL,
+    request_hash TEXT NOT NULL,
+    status INTEGER,
+    headers TEXT,
+    body BLOB,
+    created_at TEXT NOT NULL,
+    PRIMARY KEY (user_id, key)
+  ) STRICT;
+  CREATE INDEX idempotency_keys_by_age ON idempotency_keys (created_at);
+  ''',
 ];
```

Kolumny `status`, `headers` i `body` mogą być puste. Wiersz bez statusu oznacza „żądanie z tym kluczem właśnie się wykonuje”: tak wygląda rezerwacja, zanim pojawi się odpowiedź. `request_hash` to skrót żądania, który pozwoli odróżnić powtórzenie od innego żądania z tym samym kluczem. Indeks po `created_at` przyspiesza usuwanie starych kluczy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (194 linii)</summary>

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

Middleware `idempotency` dotyczy tylko żądań `POST` z nagłówkiem `idempotency-key`; pozostałe przepuszcza bez zmian. Dla `POST` z kluczem robi po kolei:

1. sprawdza format klucza (1–255 znaków bez spacji, inaczej `400`),
2. czyta treść żądania i liczy skrót SHA-256 z metody, ścieżki i treści,
3. usuwa klucze starsze niż `ttl` (domyślnie 24 h) i szuka zapisanego klucza tego użytkownika,
4. gdy klucz już jest: odtwarza odpowiedź, odrzuca żądanie albo uznaje klucz za porzucony (szczegóły w tabeli pod kodem),
5. rezerwuje klucz, wykonuje żądanie i zapisuje odpowiedź: status, wybrane nagłówki (`content-type`, `location`, `etag`) i treść.

Treść żądania można przeczytać tylko raz, a potrzebna jest i do skrótu, i trasie. Dlatego middleware czyta ją do listy bajtów i przekazuje dalej żądanie z tą samą treścią (`request.change(body: body)`). Z odpowiedzią jest tak samo: po zapisaniu do bazy wraca do klienta jako `response.change(body: responseBody)`.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/idempotency.dart
import 'dart:convert';

import 'package:crypto/crypto.dart';
import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'authentication.dart';
import 'errors.dart';

/// Nagłówki odpowiedzi, które odtwarzamy razem z treścią.
const _replayedHeaders = ['content-type', 'location', 'etag'];

/// `Idempotency-Key` dla żądań `POST` zalogowanego użytkownika.
///
/// Pierwsze żądanie z danym kluczem wykonuje się normalnie, a jego
/// odpowiedź trafia do bazy. Powtórzenie (np. po utracie odpowiedzi
/// w sieci) dostaje zapamiętaną odpowiedź, a operacja nie wykonuje się
/// drugi raz. Klucze żyją [ttl]; klucz jest prywatny dla użytkownika.
Middleware idempotency(
  Database db, {
  Duration ttl = const Duration(hours: 24),
  Duration abandonedAfter = const Duration(minutes: 1),
  DateTime Function()? clock,
}) {
  final now = clock ?? () => DateTime.now().toUtc();
  return (Handler inner) {
    return (Request request) async {
      final key = request.headers[idempotencyKeyHeader];
      if (key == null || request.method != 'POST') return inner(request);
      if (key.isEmpty || key.length > 255 || key.contains(RegExp(r'\s'))) {
        throw const BadRequest('Idempotency-Key: 1–255 znaków bez spacji');
      }
      final userId = request.requiredUser.userId;
      final body = await request.read().expand((chunk) => chunk).toList();
      // Ten sam klucz z INNYM żądaniem to błąd klienta, a nie powtórzenie.
      final hash = sha256.convert([
        ...utf8.encode('${request.method} ${request.requestedUri.path}\n'),
        ...body,
      ]).toString();

      final started = now();
      db.execute('DELETE FROM idempotency_keys WHERE created_at < ?', [
        started.subtract(ttl).toIso8601String(),
      ]);
      final stored = db.select(
        'SELECT * FROM idempotency_keys WHERE user_id = ? AND key = ?',
        [userId, key],
      ).firstOrNull;

      if (stored != null) {
        if (stored['request_hash'] != hash) {
          throw ValidationFailed(const [
            FieldError(
              'Idempotency-Key',
              'Klucz użyty już z innym żądaniem; użyj nowego klucza',
            ),
          ]);
        }
        if (stored['status'] case final int status) {
          final headers = jsonDecode(stored['headers'] as String) as Map;
          return Response(
            status,
            body: stored['body'] as List<int>,
            headers: {
              ...headers.cast<String, String>(),
              'idempotent-replayed': 'true',
            },
          );
        }
        // Pierwsze żądanie jeszcze trwa. Po [abandonedAfter] uznajemy,
        // że serwer padł w trakcie (wiersz został bez odpowiedzi).
        final age = started.difference(
          DateTime.parse(stored['created_at'] as String),
        );
        if (age < abandonedAfter) {
          throw const Conflict(
            'Żądanie z tym kluczem jest w trakcie; spróbuj za chwilę',
            title: 'Żądanie w trakcie',
          );
        }
        db.execute(
          'DELETE FROM idempotency_keys WHERE user_id = ? AND key = ?',
          [userId, key],
        );
      }

      // Rezerwacja klucza przed wykonaniem: równoległe powtórzenie
      // zobaczy wiersz „w trakcie” zamiast wykonać operację drugi raz.
      // Między SELECT a INSERT nie ma `await`, więc nikt się nie wciśnie.
      db.execute(
        'INSERT INTO idempotency_keys (user_id, key, request_hash, created_at) '
        'VALUES (?, ?, ?, ?)',
        [userId, key, hash, started.toIso8601String()],
      );
      void release() => db.execute(
        'DELETE FROM idempotency_keys WHERE user_id = ? AND key = ?',
        [userId, key],
      );

      final Response response;
      try {
        response = await inner(request.change(body: body));
      } catch (_) {
        release(); // błąd: klient może spróbować ponownie tym samym kluczem
        rethrow;
      }
      if (response.statusCode >= 500) {
        release();
        return response;
      }
      final responseBody = await response
          .read()
          .expand((chunk) => chunk)
          .toList();
      db.execute(
        'UPDATE idempotency_keys SET status = ?, headers = ?, body = ? '
        'WHERE user_id = ? AND key = ?',
        [
          response.statusCode,
          jsonEncode({
            for (final name in _replayedHeaders) name: ?response.headers[name],
          }),
          responseBody,
          userId,
          key,
        ],
      );
      return response.change(body: responseBody);
    };
  };
}
```

Przebieg dla żądania `POST` z kluczem:

| Stan klucza w bazie | Odpowiedź |
|---------------------|-----------|
| brak | Rezerwacja (wiersz bez statusu), wykonanie, zapis odpowiedzi. |
| jest, inny skrót żądania | `422`: ten sam klucz z innym żądaniem to błąd klienta. |
| jest, z odpowiedzią | Zapamiętana odpowiedź i nagłówek `idempotent-replayed: true`. |
| jest, bez odpowiedzi, młodszy niż minuta | `409`: pierwsze żądanie jeszcze trwa. |
| jest, bez odpowiedzi, starszy | Porzucony (serwer padł w trakcie): usunięcie i wykonanie od nowa. |

Kilka szczegółów:

- **Skrót żądania** (metoda, ścieżka, treść) wykrywa błąd klienta, który użył starego klucza do nowej operacji. Bez tego klient dostałby po cichu odpowiedź z zupełnie innej operacji.
- **Rezerwacja przed wykonaniem.** Klient z agresywnym ponawianiem może wysłać powtórzenie, zanim pierwsze żądanie się skończy. Wiersz „w trakcie” sprawia, że drugie dostanie `409`, a nie wykona operacji równolegle. Między `SELECT` a `INSERT` nie ma `await`, więc w jednowątkowym serwerze z synchronicznym SQLite nikt się nie wciśnie (moduł 3.3).
- **Wyjątki i odpowiedzi `5xx` zwalniają klucz.** W naszej aplikacji błędy `4xx` (walidacja, brak uprawnień) to wyjątki `ApiError` zamieniane na odpowiedź dopiero w zewnętrznym `errorHandling`, więc też zwalniają klucz. Operacja niczego nie zmieniła, więc poprawione żądanie może użyć tego samego klucza (test „błąd walidacji nie zajmuje klucza”). Tak samo postępuje wiele publicznych API: wynik zapamiętuje się dopiero wtedy, gdy operacja naprawdę się wykonała.
- **Stare klucze** usuwa przy okazji każde żądanie z kluczem. To jedno zapytanie po indeksie `created_at`. W module 8.3 przeniesiemy to do zadania w tle.

Middleware stoi za `requireUser`, więc dotyczy tylko zalogowanych. Do tej pory chronione trasy były montowane w jednym wyrażeniu. Teraz potok budujemy krokami, bo idempotencja jest opcjonalna: włącza się, gdy `buildHandler` dostanie bazę w parametrze `idempotencyDb`:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'package:shelf_static/shelf_static.dart';
+import 'package:sqlite3/sqlite3.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
@@ … @@
 import 'http/etag.dart';
+import 'http/idempotency.dart';
 import 'http/json.dart';
@@ buildHandler(...) @@
   AppVersion? minAppVersion,
+  Database? idempotencyDb,
 }) {
@@ … @@
   addLoginRoutes(api, accounts, sessions, oidc: oidc);
-  api.mount(
-    '/',
-    const Pipeline().addMiddleware(requireUser()).addHandler(protected.call),
-  );
+  var protectedPipeline = const Pipeline().addMiddleware(requireUser());
+  if (idempotencyDb != null) {
+    protectedPipeline = protectedPipeline.addMiddleware(
+      idempotency(idempotencyDb),
+    );
+  }
+  api.mount('/', protectedPipeline.addHandler(protected.call));
```

Kolejność ma znaczenie: `requireUser` jest dodany pierwszy, więc działa przed idempotencją. Middleware zna już użytkownika (`request.requiredUser`), a żądanie bez tokenu odpada, zanim cokolwiek trafi do tabeli kluczy. Idempotencja obejmuje też tylko trasy chronione, więc logowanie czy rejestracja jej nie podlegają.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (140 linii)</summary>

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
import 'openapi.dart';
import 'routes/attachment_routes.dart';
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
  if (minAppVersion != null) {
    pipeline = pipeline.addMiddleware(requireAppVersion(minAppVersion));
  }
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

Response _apiNotFound(Request request) =>
    throw NotFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

</details>

W `bin/server.dart` serwer przekazuje swoją bazę. Plik `packages/taskboard_server/bin/server.dart`:

```diff
     minAppVersion: config.minAppVersion,
+    idempotencyDb: db,
     tls: config.tls,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (104 linii)</summary>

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
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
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

> **Pułapka:** zapamiętanie odpowiedzi i wykonanie operacji to dwa osobne zapisy w bazie. Jeśli serwer padnie między nimi, zadanie istnieje, a klucz zostaje „w trakcie”. Po minucie uznamy go za porzucony i wykonamy operację drugi raz: duplikat. Pełną gwarancję daje dopiero zapis odpowiedzi **w tej samej transakcji** co operacja. Wymaga to przekazania transakcji do repozytorium, co przy naszym podziale warstw jest niewygodne. Dla listy zadań to okno jest akceptowalne; dla płatności nie.

## 4. Klient: ponawianie

`TaskboardApi` ponawia żądania po błędzie sieci, przekroczeniu limitu czasu i `503`, ale **tylko gdy to bezpieczne**: dla metod idempotentnych i dla `POST` z kluczem. `createTask` i `createProject` dostają klucz automatycznie, nowy przy każdym wywołaniu. To chroni ponowienia w obrębie jednego wywołania.

Zmiany w `TaskboardApi` idą w czterech krokach. Najpierw ustawienia ponawiania, z wartościami domyślnymi w konstruktorze. Testy mogą je skrócić, żeby nie czekać (test z chaosem w sekcji 6 używa przerwy 10 ms):

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
+import 'dart:async';
 import 'dart:convert';
+import 'dart:math';
@@ … @@
 import '../models/sync.dart';
+import 'idempotency_key.dart';
 import '../models/task.dart';
@@ class TaskboardApi @@
   final String? appVersion;
 
+  /// Ponawianie po błędzie sieci, przekroczeniu czasu albo `503`
+  /// (moduł 6.3): najwyżej [maxAttempts] prób, pierwsza przerwa
+  /// [retryDelay], każda następna dwa razy dłuższa.
+  final int maxAttempts;
+  final Duration retryDelay;
+  final Duration timeout;
+
@@ … @@
     this.appVersion,
+    this.maxAttempts = 3,
+    this.retryDelay = const Duration(milliseconds: 200),
+    this.timeout = const Duration(seconds: 15),
   }) : _http = client ?? http.Client(),
```

Drugi krok: metody tworzące dostają opcjonalny klucz. Jeśli wywołujący go nie poda, metoda losuje nowy. `createProject` zmienia się tak samo jak `createTask`:

```diff
@@ createTask(...) @@
-  Future<Task> createTask(int projectId, NewTask input) async => Task.fromJson(
-    await _send('POST', '$apiPrefix/projects/$projectId/tasks', input.toJson())
-        as Map<String, Object?>,
+  /// Klucz idempotencji pozwala bezpiecznie ponowić żądanie, którego
+  /// odpowiedź zginęła. Bez podanego klucza każde wywołanie dostaje nowy:
+  /// chroni to ponowienia w obrębie wywołania. Kto ponawia operację
+  /// później (kolejka offline), podaje zapamiętany klucz.
+  Future<Task> createTask(
+    int projectId,
+    NewTask input, {
+    String? idempotencyKey,
+  }) async => Task.fromJson(
+    await _sendWith(
+      'POST',
+      '$apiPrefix/projects/$projectId/tasks',
+      body: input.toJson(),
+      idempotencyKey: idempotencyKey ?? newIdempotencyKey(),
+    ) as Map<String, Object?>,
   );
```

Trzeci krok: klucz musi trafić do nagłówka. `_send` ma parametry pozycyjne i korzysta z niego ponad dwadzieścia miejsc w klasie, więc zostaje jako skrót, a nowa `_sendWith` przyjmuje dodatkowo klucz. Funkcja `build`, która składa żądanie (moduł 4.3), dokłada nagłówek. Ponieważ każde ponowienie woła `build` od nowa, każda próba ma ten sam klucz:

```diff
@@ _send(...) @@
-  Future<Object?> _send(String method, String path, [Object? body]) {
+  Future<Object?> _send(String method, String path, [Object? body]) =>
+      _sendWith(method, path, body: body);
+
+  Future<Object?> _sendWith(
+    String method,
+    String path, {
+    Object? body,
+    String? idempotencyKey,
+  }) {
     http.BaseRequest build() {
       final request = http.Request(method, baseUrl.resolve(path));
+      if (idempotencyKey != null) {
+        request.headers[idempotencyKeyHeader] = idempotencyKey;
+      }
       if (body != null) {
```

Czwarty krok to samo ponawianie. W `_sendRequest` oba wysłania (pierwsze i to po odświeżeniu tokenu) idą teraz przez nową metodę `_sendWithRetries`:

```diff
@@ _sendRequest(...) @@
-    var response = await _sendOnce(first, used);
+    var response = await _sendWithRetries(build, used);
@@ … @@
-      response = await _sendOnce(build(), await tokens.read());
+      response = await _sendWithRetries(build, await tokens.read());
@@ … @@
+  static const _idempotentMethods = {'GET', 'HEAD', 'PUT', 'DELETE'};
+  final _jitter = Random();
+
+  /// Ponawia żądanie, ale tylko gdy powtórzenie jest bezpieczne: metody
+  /// idempotentne i `POST` z kluczem idempotencji. Zwykły `POST` po
+  /// utracie odpowiedzi mógł się już wykonać; drugi utworzyłby duplikat.
+  Future<http.Response> _sendWithRetries(
+    http.BaseRequest Function() build,
+    TokenPair? tokens,
+  ) async {
+    for (var attempt = 1; ; attempt++) {
+      final request = build();
+      final last =
+          attempt >= maxAttempts ||
+          !(_idempotentMethods.contains(request.method) ||
+              request.headers.containsKey(idempotencyKeyHeader));
+      try {
+        final response = await _sendOnce(request, tokens).timeout(timeout);
+        if (response.statusCode != 503 || last) return response;
+      } on http.ClientException {
+        if (last) rethrow;
+      } on TimeoutException {
+        // Przekroczenie czasu nie przerywa żądania: serwer mógł je wykonać.
+        if (last) rethrow;
+      }
+      final delay = retryDelay * pow(2, attempt - 1);
+      await Future<void>.delayed(delay * (0.5 + _jitter.nextDouble() * 0.5));
+    }
+  }
+
```

Cała decyzja „czy wolno ponowić” mieści się w zmiennej `last`. Próba jest ostatnia, gdy wyczerpał się limit prób albo gdy żądanie nie jest bezpieczne do powtórzenia. Dla zwykłego `POST` bez klucza już pierwsza próba jest ostatnia, więc błąd od razu wychodzi do wywołującego. Ponawiamy tylko trzy przypadki: błąd sieci (`ClientException`), przekroczenie czasu (`TimeoutException` z `.timeout`) i status `503`. Każdy inny status, także `4xx`, wraca od razu, bo ponowienie niczego by nie zmieniło.

Przerwa rośnie dwukrotnie z każdą próbą (`retryDelay` razy 2 do potęgi `attempt - 1`) i jest losowo skracana do 50–100% tej wartości. Rozrzut sprawia, że wielu klientów, którzy stracili połączenie w tej samej chwili, nie wraca do serwera równocześnie. Ta sama technika pojawiła się przy ponownym łączeniu kanału na żywo (moduł 5.4).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (427 linii)</summary>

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

> **Pułapka:** `.timeout(...)` przestaje **czekać** na odpowiedź, ale nie przerywa żądania. Serwer może je dalej wykonywać i zakończyć sukcesem. Dlatego przekroczenie czasu jest tym samym przypadkiem co zgubiona odpowiedź. Bez klucza idempotencji ponowienie po przekroczeniu czasu jest tak samo niebezpieczne jak po zerwanym połączeniu.

Ponowienia wewnątrz jednego wywołania to za mało dla kolejki offline. Aplikacja mogła zostać zamknięta między próbami, a `sync` po ponownym uruchomieniu wywoła `createTask` jeszcze raz. Dlatego klucz jest częścią `PendingCreate` i zapisuje się na dysk razem z kopią:

Plik `packages/taskboard_shared/lib/src/client/project_replica.dart`:

```diff
 import '../models/task.dart';
+import 'idempotency_key.dart';
 import 'taskboard_api.dart';
@@ PendingChange.fromJson(...) @@
     {'op': 'create', 'localId': int id, 'task': Map<String, Object?> task} =>
-      PendingCreate(id, NewTask.fromJson(task)),
+      PendingCreate(
+        id,
+        NewTask.fromJson(task),
+        // Zapis sprzed modułu 6.3 nie ma klucza: dostaje nowy.
+        key: json['key'] as String? ?? newIdempotencyKey(),
+      ),
@@ class PendingCreate @@
+/// [key] to klucz idempotencji (moduł 6.3), zapisany razem ze zmianą:
+/// każda próba wysłania, także po restarcie aplikacji, użyje tego samego.
 final class PendingCreate extends PendingChange {
   final int localId;
   final NewTask task;
-  const PendingCreate(this.localId, this.task);
+  final String key;
+  PendingCreate(this.localId, this.task, {String? key})
+    : key = key ?? newIdempotencyKey();
@@ … @@
     'task': task.toJson(),
+    'key': key,
   };
@@ _push(...) @@
-    case PendingCreate(:final localId, :final task):
-      final created = await api.createTask(replica.projectId, task);
+    case PendingCreate(:final localId, :final task, :final key):
+      final created = await api.createTask(
+        replica.projectId,
+        task,
+        idempotencyKey: key,
+      );
```

Klucz powstaje w chwili utworzenia zmiany, czyli wtedy, gdy użytkownik dodał zadanie offline, a nie przy wysyłaniu. Konstruktor przestał być `const`, bo losuje klucz, gdy nikt go nie podał. Odczyt z JSON-a obsługuje też kopie zapisane przed tym modułem: zmiana bez pola `key` dostaje nowy klucz. Dla takiej zmiany ochrona zaczyna działać dopiero od tej chwili, ale stary plik nadal da się wczytać.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/project_replica.dart</code> (373 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/project_replica.dart
import '../live/messages.dart';
import '../models/task.dart';
import 'idempotency_key.dart';
import 'taskboard_api.dart';

/// Zmiana zrobiona lokalnie (offline), czekająca na wysłanie.
sealed class PendingChange {
  const PendingChange();

  Map<String, Object?> toJson();

  factory PendingChange.fromJson(Map<String, Object?> json) => switch (json) {
    {'op': 'create', 'localId': int id, 'task': Map<String, Object?> task} =>
      PendingCreate(
        id,
        NewTask.fromJson(task),
        // Zapis sprzed modułu 6.3 nie ma klucza: dostaje nowy.
        key: json['key'] as String? ?? newIdempotencyKey(),
      ),
    {
      'op': 'update',
      'taskId': int id,
      'patch': Map<String, Object?> patch,
      'base': Map<String, Object?> base,
    } =>
      PendingUpdate(id, TaskPatch.fromJson(patch), Task.fromJson(base)),
    {'op': 'delete', 'taskId': int id} => PendingDelete(id),
    _ => throw FormatException('Niepoprawna zmiana w kolejce', json),
  };
}

/// Nowe zadanie. Do czasu wysłania ma ujemny, lokalny identyfikator.
/// [key] to klucz idempotencji (moduł 6.3), zapisany razem ze zmianą:
/// każda próba wysłania, także po restarcie aplikacji, użyje tego samego.
final class PendingCreate extends PendingChange {
  final int localId;
  final NewTask task;
  final String key;
  PendingCreate(this.localId, this.task, {String? key})
    : key = key ?? newIdempotencyKey();

  @override
  Map<String, Object?> toJson() => {
    'op': 'create',
    'localId': localId,
    'task': task.toJson(),
    'key': key,
  };
}

/// Zmiana zadania. [base] to zadanie w wersji z serwera sprzed lokalnych
/// zmian: z niego wiadomo, które pola zmienił w międzyczasie ktoś inny.
final class PendingUpdate extends PendingChange {
  final int taskId;
  final TaskPatch patch;
  final Task base;
  const PendingUpdate(this.taskId, this.patch, this.base);

  @override
  Map<String, Object?> toJson() => {
    'op': 'update',
    'taskId': taskId,
    'patch': patch.toJson(),
    'base': base.toJson(),
  };
}

final class PendingDelete extends PendingChange {
  final int taskId;
  const PendingDelete(this.taskId);

  @override
  Map<String, Object?> toJson() => {'op': 'delete', 'taskId': taskId};
}

/// Lokalna kopia projektu: zadania, numer ostatniej znanej zmiany
/// i kolejka zmian zrobionych bez połączenia. Aplikacja pokazuje
/// [tasks] od razu, także offline; [synchronize] uzgadnia je z serwerem.
class ProjectReplica {
  final int projectId;

  /// Numer ostatniej zmiany z serwera; `null`: jeszcze nie pobrano stanu.
  int? lastSeq;
  final Map<int, Task> tasks;
  final List<PendingChange> pending;
  int _nextLocalId;

  ProjectReplica(this.projectId) : tasks = {}, pending = [], _nextLocalId = -1;

  // --- zmiany lokalne: od razu w [tasks] i w kolejce ---

  Task add(NewTask input) {
    final task = Task(
      id: _nextLocalId--,
      projectId: projectId,
      title: input.title,
      done: false,
      due: input.due,
      version: 0,
      updatedAt: DateTime.now().toUtc(),
    );
    tasks[task.id] = task;
    pending.add(PendingCreate(task.id, input));
    return task;
  }

  void update(int id, TaskPatch patch) {
    final current = tasks[id] ?? (throw ArgumentError.value(id, 'id'));
    tasks[id] = _patched(current, patch);
    // Kilka zmian tego samego zadania przed synchronizacją to jedna
    // zmiana z pierwotną bazą: konflikt liczymy względem stanu serwera.
    final i = pending.indexWhere((p) => p is PendingUpdate && p.taskId == id);
    if (i == -1) {
      pending.add(PendingUpdate(id, patch, current));
    } else {
      final earlier = pending[i] as PendingUpdate;
      pending[i] = PendingUpdate(
        id,
        TaskPatch(
          title: patch.title ?? earlier.patch.title,
          done: patch.done ?? earlier.patch.done,
          due: patch.due ?? earlier.patch.due,
        ),
        earlier.base,
      );
    }
  }

  void delete(int id) {
    if (tasks.remove(id) == null) throw ArgumentError.value(id, 'id');
    pending.removeWhere((p) => p is PendingUpdate && p.taskId == id);
    if (id < 0) {
      // Zadanie nie dotarło na serwer: wystarczy zapomnieć o nim lokalnie.
      pending.removeWhere((p) => p is PendingCreate && p.localId == id);
    } else {
      pending.add(PendingDelete(id));
    }
  }

  /// Zmiana z serwera. Zastosowana drugi raz daje ten sam wynik
  /// (idempotentna), więc powtórzone zdarzenie niczego nie psuje.
  void apply(TaskChanged change) {
    switch (change) {
      case TaskChanged(change: TaskChange.deleted, :final taskId):
        tasks.remove(taskId);
      case TaskChanged(:final task?):
        tasks[task.id] = task;
      case TaskChanged():
        break; // created/updated bez zadania: niepoprawne, pomijamy
    }
  }

  static Task _patched(Task task, TaskPatch patch) => Task(
    id: task.id,
    projectId: task.projectId,
    title: patch.title ?? task.title,
    done: patch.done ?? task.done,
    due: switch (patch.due) {
      null => task.due,
      (:final value) => value,
    },
    version: task.version,
    updatedAt: task.updatedAt,
  );

  // --- zapis na dysk (CLI) albo w lokalnej bazie (aplikacja) ---

  Map<String, Object?> toJson() => {
    'projectId': projectId,
    'lastSeq': lastSeq,
    'nextLocalId': _nextLocalId,
    'tasks': [for (final t in tasks.values) t.toJson()],
    'pending': [for (final p in pending) p.toJson()],
  };

  factory ProjectReplica.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'projectId': int projectId,
      'lastSeq': final int? lastSeq,
      'nextLocalId': int nextLocalId,
      'tasks': List<Object?> tasks,
      'pending': List<Object?> pending,
    } =>
      ProjectReplica(projectId)
        ..lastSeq = lastSeq
        .._nextLocalId = nextLocalId
        ..tasks.addAll({
          for (final t in tasks)
            if (Task.fromJson(t as Map<String, Object?>) case final task)
              task.id: task,
        })
        ..pending.addAll([
          for (final p in pending)
            PendingChange.fromJson(p as Map<String, Object?>),
        ]),
    _ => throw FormatException('Niepoprawny zapis repliki', json),
  };
}

/// Co zrobiła synchronizacja.
final class SyncReport {
  var pushed = 0;
  var pulled = 0;
  var snapshot = false;

  /// Opisy sytuacji, o których warto powiedzieć użytkownikowi.
  final conflicts = <String>[];
}

/// Uzgadnia replikę z serwerem: najpierw wysyła kolejkę zmian, potem
/// pobiera zmiany innych. Błąd sieci przerywa synchronizację, ale nic
/// nie ginie: niewysłane zmiany zostają w kolejce na następny raz.
Future<SyncReport> synchronize(TaskboardApi api, ProjectReplica replica) async {
  final report = SyncReport();
  while (replica.pending.isNotEmpty) {
    if (!await _push(api, replica, replica.pending.first, report)) {
      report.conflicts.add('Synchronizacja przerwana: spróbuj ponownie');
      return report;
    }
    replica.pending.removeAt(0);
    report.pushed++;
  }
  await _pull(api, replica, report);
  return report;
}

/// Wysyła jedną zmianę. `false`: zostaje w kolejce na następny raz.
Future<bool> _push(
  TaskboardApi api,
  ProjectReplica replica,
  PendingChange change,
  SyncReport report,
) async {
  final tasks = replica.tasks;
  switch (change) {
    case PendingCreate(:final localId, :final task, :final key):
      final created = await api.createTask(
        replica.projectId,
        task,
        idempotencyKey: key,
      );
      // Lokalny identyfikator zamieniamy na nadany przez serwer: w kopii
      // i w czekających zmianach tego zadania.
      final local = tasks.remove(localId);
      tasks[created.id] = local == null
          ? created
          : Task(
              id: created.id,
              projectId: created.projectId,
              title: local.title,
              done: local.done,
              due: local.due,
              version: created.version,
              updatedAt: created.updatedAt,
            );
      for (var i = 0; i < replica.pending.length; i++) {
        if (replica.pending[i]
            case PendingUpdate(taskId: final id, :final patch)
            when id == localId) {
          replica.pending[i] = PendingUpdate(created.id, patch, created);
        }
      }
      return true;

    case PendingDelete(:final taskId):
      try {
        await api.deleteTask(taskId);
      } on ApiException catch (e) {
        switch (e.status) {
          case 404:
            break; // ktoś usunął je przed nami: cel osiągnięty
          case 403:
            tasks[taskId] = await api.getTask(taskId); // przywracamy
            report.conflicts.add(
              'Zadanie $taskId: brak uprawnień do usunięcia',
            );
          default:
            rethrow;
        }
      }
      return true;

    case PendingUpdate(:final taskId, :final patch, :final base):
      var version = base.version;
      for (var attempt = 0; attempt < 3; attempt++) {
        try {
          tasks[taskId] = await api.updateTask(
            taskId,
            TaskPatch(
              title: patch.title,
              done: patch.done,
              due: patch.due,
              version: version,
            ),
          );
          return true;
        } on ApiException catch (e) {
          switch (e.status) {
            case 409:
              // Ktoś zmienił zadanie po nas. Pola, które zmieniliśmy, wygrywają;
              // resztę bierzemy z serwera. Konflikt zgłaszamy tylko, gdy
              // ktoś zmienił TO SAMO pole na inną wartość.
              final server = await api.getTask(taskId);
              final clashes = _clashes(patch, base, server);
              if (clashes.isNotEmpty) {
                report.conflicts.add(
                  'Zadanie $taskId: ${clashes.join(', ')} zmienione też przez '
                  'kogoś innego; zostaje twoja wersja',
                );
              }
              version = server.version;
            case 404:
              tasks.remove(taskId);
              report.conflicts.add(
                'Zadanie $taskId usunięto na serwerze; twoja zmiana przepadła',
              );
              return true;
            case 403 || 422:
              tasks[taskId] = await api.getTask(taskId); // wersja serwera
              report.conflicts.add(
                'Zadanie $taskId: serwer odrzucił zmianę (${e.problem.title})',
              );
              return true;
            default:
              rethrow;
          }
        }
      }
      return false; // trzy konflikty z rzędu: spróbujemy przy następnej
  }
}

List<String> _clashes(TaskPatch ours, Task base, Task server) => [
  if (ours.title case final title?
      when server.title != base.title && server.title != title)
    'title',
  if (ours.done case final done?
      when server.done != base.done && server.done != done)
    'done',
  if (ours.due case (:final value)
      when server.due != base.due && server.due != value)
    'due',
];

Future<void> _pull(
  TaskboardApi api,
  ProjectReplica replica,
  SyncReport report,
) async {
  while (true) {
    final response = await api.getChanges(
      replica.projectId,
      since: replica.lastSeq,
    );
    if (response.snapshot case final tasks?) {
      replica.tasks
        ..clear()
        ..addAll({for (final t in tasks) t.id: t});
      report.snapshot = true;
    } else if (response.changes.any((c) => c is! TaskChanged)) {
      // Zmiana, której ta wersja nie rozumie (nowszy serwer, moduł 6.1):
      // pominięcie jej rozjechałoby kopię, więc pobieramy pełny stan.
      replica.lastSeq = null;
      continue;
    } else {
      response.changes.cast<TaskChanged>().forEach(replica.apply);
      report.pulled += response.changes.length;
    }
    replica.lastSeq = response.lastSeq;
    if (!response.hasMore) return;
  }
}
```

</details>

## 5. Chaos

Jak przetestować zachowanie przy zgubionych odpowiedziach, skoro sieć na `localhost` się nie psuje? Psujemy ją sami. Middleware `chaos` w trybie deweloperskim:

- zwraca losowo `503` **przed** wykonaniem żądania (`fail`),
- wykonuje żądanie, a potem zamyka połączenie bez odpowiedzi (`drop`), dokładnie jak w przypadku 2 z sekcji 1,
- opóźnia odpowiedzi (`delay`).

Zamknięcie połączenia bez odpowiedzi wymaga przejęcia gniazda przez `request.hijack`, tak jak WebSocket (moduł 5.1).

Plik ma dwie funkcje. `chaos` to sam middleware: prawdopodobieństwa podaje się jako liczby od 0 do 1, a generator losowy można podstawić, co wykorzystają testy. `chaosFromEnvironment` odczytuje ustawienia ze zmiennej środowiskowej w postaci `fail=0.2,drop=0.2,delay=300` i zwraca `null`, gdy zmiennej nie ma.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/chaos.dart
import 'dart:math';

import 'package:shelf/shelf.dart';

/// TYLKO do ćwiczeń i testów: udaje zawodną sieć.
///
/// - [failRate]: część żądań dostaje `503` **przed** wykonaniem,
/// - [dropRate]: część żądań wykonuje się, ale odpowiedź „ginie”:
///   połączenie jest zamykane bez odpowiedzi, jak przy zerwanej sieci,
/// - [maxDelay]: losowe opóźnienie każdej odpowiedzi.
///
/// Działa tylko z `shelf_io` (przejęcie połączenia przez `hijack`).
Middleware chaos({
  double failRate = 0,
  double dropRate = 0,
  Duration maxDelay = Duration.zero,
  Random? random,
}) {
  final rng = random ?? Random();
  return (Handler inner) {
    return (Request request) async {
      if (maxDelay > Duration.zero) {
        await Future<void>.delayed(maxDelay * rng.nextDouble());
      }
      if (failRate > 0 && rng.nextDouble() < failRate) {
        return Response(503, body: 'chaos: 503', headers: {'retry-after': '1'});
      }
      final response = await inner(request);
      if (dropRate > 0 && rng.nextDouble() < dropRate) {
        // Operacja się wykonała (np. zadanie jest już w bazie), ale klient
        // nie dostanie odpowiedzi: zamykamy gniazdo bez słowa.
        request.hijack((channel) => channel.sink.close());
      }
      return response;
    };
  };
}

/// `CHAOS=fail=0.2,drop=0.2,delay=300` → middleware [chaos];
/// `null`, gdy zmienna jest pusta.
Middleware? chaosFromEnvironment(String? spec) {
  if (spec == null || spec.isEmpty) return null;
  final settings = {
    for (final part in spec.split(','))
      if (part.split('=') case [final name, final value])
        name.trim(): double.parse(value),
  };
  return chaos(
    failRate: settings['fail'] ?? 0,
    dropRate: settings['drop'] ?? 0,
    maxDelay: Duration(milliseconds: (settings['delay'] ?? 0).round()),
  );
}
```

Chaos owija cały handler w serwerze deweloperskim, a nigdy w `bin/server.dart`. W `tool/dev.dart` dochodzą dwie rzeczy: baza dla idempotencji (jak w `bin/server.dart` w sekcji 3) i opcjonalny chaos ze zmiennej `CHAOS`:

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
 import 'package:shelf/shelf_io.dart' as shelf_io;
+import 'package:taskboard_server/src/http/chaos.dart';
 import 'package:taskboard_server/taskboard_server.dart';
@@ … @@
     minAppVersion: config.minAppVersion,
+    idempotencyDb: db,
   );
@@ … @@
 
+  // Zawodna sieć do ćwiczeń (moduł 6.3), np. CHAOS=drop=0.3,delay=200.
+  final unreliable = chaosFromEnvironment(Platform.environment['CHAOS']);
+  if (unreliable != null) print('CHAOS: ${Platform.environment['CHAOS']}');
+
   final server = await shelf_io.serve(
-    (Request request) => handler(request),
+    (Request request) => (unreliable?.call(handler) ?? handler)(request),
     config.host,
```

Chaos owija handler z zewnątrz, więc działa jak prawdziwa sieć: idempotencja i reszta potoku nic o nim nie wiedzą. Owinięcie dzieje się przy każdym żądaniu, bo `handler` po przeładowaniu kodu jest budowany od nowa (moduł 1.3), a chaos ma działać także na nowej wersji. `chaos.dart` importujemy bezpośrednio z `src/`, bo nie jest częścią publicznego API pakietu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (75 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/chaos.dart';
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
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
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

## 6. Testy

`testHandler` włącza idempotencję na bazie testowej, więc działa ona we wszystkich dotychczasowych testach. Plik `packages/taskboard_server/test/helpers.dart`:

```diff
     minAppVersion: minAppVersion,
+    idempotencyDb: database,
   );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (113 linii)</summary>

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

Nowy plik testów sprawdza po kolei decyzje z sekcji 3 i 4. Pierwsze testy wywołują handler bezpośrednio, bez sieci. Dwa ostatnie, w grupie „zawodna sieć (chaos)”, uruchamiają prawdziwy serwer, bo zerwanie połączenia wymaga gniazda:

| Test | Sprawdza |
|------|----------|
| powtórzenie z tym samym kluczem: ta sama odpowiedź, jedno zadanie | odtworzenie odpowiedzi z nagłówkiem `idempotent-replayed` |
| ten sam klucz z innym żądaniem: `422` | porównanie skrótu żądania |
| błąd walidacji nie zajmuje klucza | zwolnienie klucza po wyjątku |
| klucze są osobne dla każdego użytkownika | klucz główny (użytkownik, klucz) |
| żądanie w trakcie: `409`; porzucone (po minucie): wykonuje się | rezerwację i porzucone klucze; rezerwacja jest wpisana do bazy ręcznie |
| zgubiona odpowiedź + ponowienie z kluczem: jedno zadanie | ponawianie w `TaskboardApi` razem z middleware |
| bez klucza ponowienie tworzy duplikat | to samo bez klucza, dla porównania |

`ScriptedRandom` ustala z góry wyniki „losowania”, więc test z chaosem jest powtarzalny: pierwsza odpowiedź ginie, następne dochodzą.

```dart nocheck
// Plik: packages/taskboard_server/test/idempotency_test.dart
import 'dart:convert';
import 'dart:io';
import 'dart:math';

import 'package:crypto/crypto.dart';
import 'package:http/http.dart' as http;
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/http/chaos.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

/// „Losowość” z góry ustalona: kolejne wyniki `nextDouble`.
class ScriptedRandom implements Random {
  final List<double> values;
  ScriptedRandom(this.values);

  @override
  double nextDouble() => values.isEmpty ? 1 : values.removeAt(0);

  @override
  bool nextBool() => throw UnimplementedError();

  @override
  int nextInt(int max) => throw UnimplementedError();
}

void main() {
  late Database db;
  late SessionService sessions;
  late Handler handler;
  late String ala;

  setUp(() async {
    db = testDatabase();
    sessions = testSessions(db);
    handler = testHandler(db: db, sessions: sessions);
    ala = await loginAs(db, sessions, email: 'ala@example.com');
    await handler(_post(ala, '/api/projects', {'name': 'Dom'}));
  });

  int taskCount() =>
      db.select('SELECT count(*) AS n FROM tasks').single['n'] as int;

  test(
    'powtórzenie z tym samym kluczem: ta sama odpowiedź, jedno zadanie',
    () async {
      Request request() =>
          _post(ala, '/api/projects/1/tasks', {'title': 'Mleko'}, key: 'k-1');
      final first = await handler(request());
      final again = await handler(request());

      expect((first.statusCode, again.statusCode), (201, 201));
      expect(await again.readAsString(), await first.readAsString());
      expect(again.headers['location'], first.headers['location']);
      expect(again.headers['idempotent-replayed'], 'true');
      expect(taskCount(), 1);
    },
  );

  test('ten sam klucz z innym żądaniem: 422', () async {
    await handler(
      _post(ala, '/api/projects/1/tasks', {'title': 'Mleko'}, key: 'k-1'),
    );
    final other = await handler(
      _post(ala, '/api/projects/1/tasks', {'title': 'Chleb'}, key: 'k-1'),
    );
    expect(other.statusCode, 422);
    expect(taskCount(), 1);
  });

  test('błąd walidacji nie zajmuje klucza', () async {
    final invalid = await handler(
      _post(ala, '/api/projects/1/tasks', {'title': ''}, key: 'k-1'),
    );
    expect(invalid.statusCode, 422);
    final fixed = await handler(
      _post(ala, '/api/projects/1/tasks', {'title': 'Mleko'}, key: 'k-1'),
    );
    expect(fixed.statusCode, 201); // poprawione dane, ten sam klucz
  });

  test('klucze są osobne dla każdego użytkownika', () async {
    final olek = await loginAs(db, sessions, email: 'olek@example.com');
    await handler(
      _post(ala, '/api/projects/1/tasks', {'title': 'Mleko'}, key: 'k-1'),
    );
    final response = await handler(
      _post(olek, '/api/projects', {'name': 'Praca'}, key: 'k-1'),
    );
    expect(response.statusCode, 201); // nie odpowiedź Ali sprzed chwili
    expect(response.headers['idempotent-replayed'], isNull);
  });

  test(
    'żądanie w trakcie: 409; porzucone (po minucie): wykonuje się',
    () async {
      void reserve(DateTime at) => db.execute(
        'INSERT OR REPLACE INTO idempotency_keys '
        '(user_id, key, request_hash, created_at) VALUES (1, ?, ?, ?)',
        [
          'k-1',
          _hash('/api/projects/1/tasks', {'title': 'Mleko'}),
          at.toIso8601String(),
        ],
      );
      Request request() =>
          _post(ala, '/api/projects/1/tasks', {'title': 'Mleko'}, key: 'k-1');

      reserve(DateTime.now().toUtc());
      expect((await handler(request())).statusCode, 409);

      reserve(DateTime.now().toUtc().subtract(const Duration(minutes: 2)));
      expect((await handler(request())).statusCode, 201);
      expect(taskCount(), 1);
    },
  );

  group('zawodna sieć (chaos)', () {
    late HttpServer server;

    Future<void> serve(List<double> script) async {
      server = await shelf_io.serve(
        chaos(dropRate: 0.5, random: ScriptedRandom(script))(handler),
        'localhost',
        0,
      );
      addTearDown(() => server.close(force: true));
    }

    test('zgubiona odpowiedź + ponowienie z kluczem: jedno zadanie', () async {
      await serve([0.0]); // pierwsza odpowiedź ginie, następne dochodzą
      final api = TaskboardApi(
        Uri.parse('http://localhost:${server.port}'),
        retryDelay: const Duration(milliseconds: 10),
      );
      await api.tokens.write(
        TokenPair(accessToken: ala, refreshToken: '-', expiresIn: 900),
      );
      final task = await api.createTask(1, const NewTask(title: 'Mleko'));
      expect(task.id, 1);
      expect(taskCount(), 1);
      api.close();
    });

    test('bez klucza ponowienie tworzy duplikat', () async {
      await serve([0.0]);
      final url = Uri.parse(
        'http://localhost:${server.port}/api/projects/1/tasks',
      );
      final headers = {
        'authorization': 'Bearer $ala',
        'content-type': 'application/json',
      };
      final body = jsonEncode({'title': 'Mleko'});
      await expectLater(
        http.post(url, headers: headers, body: body),
        throwsA(isA<http.ClientException>()),
      );
      final retry = await http.post(url, headers: headers, body: body);
      expect(retry.statusCode, 201);
      expect(taskCount(), 2); // „Mleko” dwa razy
    });
  });
}

Request _post(String token, String path, Object body, {String? key}) => Request(
  'POST',
  Uri.parse('http://localhost$path'),
  headers: {
    'authorization': 'Bearer $token',
    'content-type': 'application/json',
    idempotencyKeyHeader: ?key,
  },
  body: jsonEncode(body),
);

/// Skrót, jaki middleware liczy dla żądania (do ręcznej rezerwacji klucza).
String _hash(String path, Object body) =>
    sha256.convert(utf8.encode('POST $path\n${jsonEncode(body)}')).toString();
```

Dwa ostatnie testy pokazują różnicę. Z kluczem klient ponawia żądanie i dostaje odpowiedź z pierwszego wykonania (zadanie nr 1). Bez klucza ponowienie tworzy drugie „Mleko”.

Czy testy coś sprawdzają? Bez middleware (`idempotencyDb: null` w `testHandler`):

```
00:00 +0 -1: powtórzenie z tym samym kluczem: ta sama odpowiedź, jedno zadanie [E]
  Expected: '{"id":1,"projectId":1,"title":"Mleko",...}'
    Actual: '{"id":2,"projectId":1,"title":"Mleko",...}'
00:00 +0 -2: ten sam klucz z innym żądaniem: 422 [E]
00:00 +2 -3: żądanie w trakcie: 409; porzucone (po minucie): wykonuje się [E]
00:00 +2 -4: zawodna sieć (chaos) zgubiona odpowiedź + ponowienie z kluczem: jedno zadanie [E]
```

```
00:06 +201: All tests passed!
```

## 7. Sprawdzenie pod chaosem

Serwer deweloperski, w którym połowa odpowiedzi ginie:

```bash
CHAOS=drop=0.5 dart run --enable-vm-service tool/dev.dart
```

Sześć razy `task-add`:

```
$ for i in 1 2 3 4 5 6; do dart run taskboard_client task-add 1 "Chaos $i"; done
4	[ ] Chaos 1  v1
5	[ ] Chaos 2  v1
Nie można połączyć się z serwerem: Connection closed before full header was received
7	[ ] Chaos 4  v1
8	[ ] Chaos 5  v1
9	[ ] Chaos 6  v1
$ dart run taskboard_client tasks 1 | grep -c Chaos
6
```

W logu serwera jest 13 żądań `POST /api/projects/1/tasks`, wszystkie ze statusem `201`, a zadań przybyło dokładnie 6. Każde ponowienie z tym samym kluczem dostało zapamiętaną odpowiedź.

Najciekawszy jest „Chaos 3”: wszystkie trzy próby straciły odpowiedź i klient zgłosił błąd. Mimo to zadanie nr 6 **istnieje**, bo pierwsza próba je utworzyła. To ta sama niejednoznaczność co w sekcji 1, tylko po wyczerpaniu prób. W kolejce offline nie jest groźna: zmiana zostaje w kolejce z tym samym kluczem i przy następnym `sync` dostanie zapamiętaną odpowiedź. Zwykłe wywołanie z nowym kluczem utworzyłoby jednak duplikat. Dlatego operacje, na których zależy użytkownikowi, warto prowadzić przez kolejkę z zapisanym kluczem.

> **We Flutterze:** formularz „Dodaj zadanie” generuje klucz przy otwarciu formularza i trzyma go do udanego zapisu. Ponowne kliknięcie „Zapisz” po błędzie użyje tego samego klucza. Pomaga to też przy podwójnym kliknięciu przycisku: drugie żądanie dostanie `409` albo zapamiętaną odpowiedź, zamiast tworzyć duplikat.

> **W produkcji:** ponawianie ma sens tylko dla błędów przejściowych (sieć, `503`, `429` z `Retry-After`), nigdy dla `4xx`. Przerwy muszą rosnąć i mieć rozrzut, z tego samego powodu co ponowne łączenie WebSocketu (moduł 5.4). Tysiące klientów ponawiających bez przerw potrafią same podtrzymywać awarię serwera, który próbuje wstać.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Zgubiona odpowiedź | klient nie wie, czy `POST` się wykonał | Ponowienie zwykłego `POST` może utworzyć duplikat. |
| Bezpieczne ponawianie | `GET`, `PUT`, `DELETE` z natury, `POST` z kluczem | Ponowiony `DELETE` może dostać `404`: to też sukces. |
| `Idempotency-Key` | losowy klucz na **operację**, nie na żądanie | Ponowienie używa tego samego klucza. |
| Pamięć serwera | tabela `idempotency_keys`: skrót żądania, status, odpowiedź | Klucz prywatny dla użytkownika, ważny 24 h. |
| Ten sam klucz, inne żądanie | `422` | To błąd klienta, nie powtórzenie. |
| Żądanie w trakcie | `409`; po minucie uznane za porzucone | Inaczej klucz po awarii serwera byłby zablokowany na dobę. |
| Klient | 3 próby, przerwy 200 ms · 2ⁿ z rozrzutem, limit czasu 15 s | Limit czasu nie przerywa pracy serwera. |
| Kolejka offline | klucz zapisany razem z `PendingCreate` | Ponowienie po restarcie aplikacji też jest bezpieczne. |
| Chaos | `CHAOS=drop=0.5` w serwerze deweloperskim | Tylko do ćwiczeń i testów. |

## Podsumowanie

- Po błędzie sieci klient nie wie, czy operacja się wykonała. Bezpieczne wyjście to idempotentne operacje.
- `GET`, `PUT` i `DELETE` są idempotentne z natury; `POST` staje się idempotentny dzięki nagłówkowi `Idempotency-Key`.
- Serwer zapamiętuje odpowiedź pod kluczem użytkownika, odtwarza ją przy powtórzeniu, odrzuca ten sam klucz z innym żądaniem (`422`) i równoległe powtórzenie (`409`).
- Klient ponawia tylko bezpieczne żądania, z limitem czasu i rosnącymi przerwami. Klucz jest generowany raz na operację, a w kolejce offline zapisywany na dysk.
- Middleware `chaos` pozwala sprawdzić to wszystko na `localhost`: zgubione odpowiedzi, `503` i opóźnienia.

---

## Ćwiczenia

### Ćwiczenie 1: Co się stanie? (Przewidź wynik)

Serwer z middleware idempotencji. Ala wysyła kolejno (`K1`, `K2` to klucze):

1. `POST /projects/1/tasks` `{"title": "Mleko"}` z `K1` (zadanie 1 powstaje)
2. to samo żądanie z `K1`
3. `POST /projects/1/tasks` `{"title": "Chleb"}` z `K1`
4. `POST /projects/1/tasks` `{"title": "Mleko"}` z `K2`
5. `POST /projects/1/tasks` `{"title": ""}` z `K3` (pusty tytuł)
6. `POST /projects/1/tasks` `{"title": "Ser"}` z `K3`
7. Olek wysyła `POST /projects` `{"name": "Praca"}` z `K1`

Ile zadań będzie w projekcie i co dostanie każde żądanie?

<details><summary>Odpowiedź</summary>

1. `201`, zadanie 1.
2. `201` z tą samą treścią i `idempotent-replayed: true`. Nowego zadania nie ma.
3. `422`: klucz `K1` był użyty z innym żądaniem.
4. `201`, zadanie 2. Nowy klucz to nowa operacja, choć treść jest taka sama jak w 1.
5. `422` (walidacja). Błąd walidacji to wyjątek, więc klucz `K3` zostaje zwolniony i nic pod nim nie zapamiętano.
6. `201`, zadanie 3. Poprawione dane mogą użyć tego samego klucza, bo poprzednia próba niczego nie zmieniła.
7. `201`: klucze są osobne dla każdego użytkownika.

Zadań w projekcie: 3.

</details>

### Ćwiczenie 2: Ponawianie wszystkiego (Znajdź błąd)

```dart nocheck
Future<http.Response> sendWithRetry(http.Client client, http.Request request) async {
  for (var attempt = 0; ; attempt++) {
    try {
      final response = await http.Response.fromStream(await client.send(request));
      if (response.statusCode >= 400 && attempt < 5) continue;
      return response;
    } catch (_) {
      if (attempt >= 5) rethrow;
    }
  }
}
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Ponawia każdą metodę,** także `POST` bez klucza, co oznacza duplikaty przy zgubionych odpowiedziach.
2. **Ponawia `4xx`:** `400`, `401`, `403`, `404`, `409`, `422` się nie zmienią. Tylko `503` (i `429`) ma sens.
3. **Brak przerw:** pięć prób w kilka milisekund nic nie da przy chwilowej awarii, a przy wielu klientach dobija serwer.
4. **Ten sam obiekt `Request` wysyłany kilka razy:** `http.Request` po wysłaniu jest „zamrożony” i drugie `send` rzuci `StateError`. Trzeba budować żądanie od nowa (jak `build` w `TaskboardApi`).
5. **`catch (_)` łapie wszystko,** także błędy programisty (np. `StateError` z punktu 4), i je ponawia.
6. **Brak limitu czasu:** zawieszone połączenie blokuje wywołanie na zawsze.

</details>

### Ćwiczenie 3: Klucz w transakcji (Zadanie)

Usuń okno z pułapki w sekcji 3 dla tworzenia zadań: zapis zadania, zdarzenia w dzienniku i odpowiedzi pod kluczem ma się odbywać w jednej transakcji. Zaproponuj zmianę interfejsu repozytorium i trasy, która to umożliwi, bez wprowadzania SQL do trasy.

<details><summary>Propozycja rozwiązania</summary>

- Repozytorium dostaje metodę `createTask(projectId, input, {IdempotencyRecord? record})`. `IdempotencyRecord` niesie użytkownika, klucz i skrót żądania. W `SqliteRepository` wszystko dzieje się w jednym `db.transaction`: `INSERT` zadania, `INSERT` zdarzenia (albo wywołanie `EventLog.append` w tej samej transakcji) i zapis klucza z gotową odpowiedzią, którą da się zbudować z utworzonego zadania (`201`, JSON, `location`).
- Middleware rozpoznaje klucz i rezerwuje go jak dotąd, ale dla tras, które zapisują odpowiedź same, przekazuje `IdempotencyRecord` w `request.context` i niczego nie zapisuje po wykonaniu.
- Po awarii między rezerwacją a transakcją nic nie zostało zapisane, więc ponowienie po minucie bezpiecznie wykona operację. Po awarii po transakcji klucz ma już odpowiedź.
- Koszt: idempotencja przestaje być w całości „przezroczystym” middleware, a trasa i repozytorium muszą o niej wiedzieć. Dlatego robi się tak tylko dla operacji, przy których duplikat jest naprawdę groźny.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Offline i synchronizacja](02-synchronizacja.md) · **Następny moduł:** [Powiadomienia poza aplikacją](04-powiadomienia.md) · [Spis treści](../README.md)
