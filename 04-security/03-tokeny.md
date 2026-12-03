---
id: "4.3"
title: "Tokeny dla aplikacji"
difficulty: "advanced"
section: "04-security"
prerequisites:
  - "Hasła i konta"
---

# 4.3 Tokeny dla aplikacji

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Hasła i konta](02-hasla-konta.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego aplikacje mobilne używają tokenów zamiast ciasteczek sesyjnych
  2. Zbudować i zweryfikować JWT podpisany HMAC-SHA256 i znać jego pułapki (`alg: none`, brak szyfrowania)
  3. Połączyć krótkie tokeny dostępu z długimi, rotowanymi tokenami odświeżania i wykrywać ich kradzież
  4. Zabezpieczyć API domyślnie: każda trasa wymaga logowania, chyba że jest jawnie publiczna
  5. Napisać klienta, który sam odświeża tokeny i nie wylogowuje użytkownika przy równoczesnych żądaniach
  6. Zarządzać sesjami urządzeń: lista, wylogowanie jednego urządzenia albo wszystkich

---

## 1. Ciasteczka czy tokeny?

Po zalogowaniu serwer musi rozpoznawać kolejne żądania tego samego użytkownika. Przeglądarki robią to tradycyjnie **ciasteczkiem sesyjnym**: serwer ustawia `Set-Cookie: session=...`, a przeglądarka sama dołącza je do każdego żądania. Aplikacja mobilna nie ma przeglądarkowego magazynu ciasteczek, a automatyczne dołączanie ciasteczek to też źródło ataku CSRF (moduł 4.6). Dlatego aplikacje i API używają **tokenów** przesyłanych jawnie w nagłówku:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Aplikacja trzyma token w bezpiecznym magazynie urządzenia i sama decyduje, do których żądań go dołączyć.

Tablica zadań używa **dwóch** tokenów:

| | Token dostępu | Token odświeżania |
|-|---------------|-------------------|
| Postać | JWT (podpisany, z danymi) | losowy napis |
| Ważność | 15 minut | sesja: 30 dni od ostatniego użycia |
| Wysyłany | przy każdym żądaniu | tylko do `/api/auth/refresh` |
| Sprawdzanie | podpis i termin, plus sesja w bazie | skrót w bazie |
| Po wycieku | atakujący ma najwyżej 15 minut | rotacja wykrywa użycie przez dwie strony |

Token dostępu podróżuje często, więc jest krótki. Token odświeżania jest wysyłany rzadko, a każde jego użycie go wymienia.

### Co zbudujemy

Po module 4.2 serwer umie sprawdzić e-mail i hasło, ale nie ma jak zapamiętać, że użytkownik jest zalogowany. Dobudujemy to w kilku krokach:

1. **Token dostępu** (sekcja 2): własny, krótki podpisywacz JWT i trwały sekret do podpisów.
2. **Sesje urządzeń** (sekcja 3): dwie nowe tabele i `SessionService`, który wydaje pary tokenów, rotuje token odświeżania, wykrywa jego kradzież i pozwala się wylogować od razu.
3. **Domyślnie zamknięte API** (sekcja 4): middleware odczytujący token, podział tras na publiczne i chronione, błędy `401` i `429`, endpointy logowania i sesji, modele we wspólnym pakiecie, konfiguracja i OpenAPI.
4. **Testy** (sekcja 5): pomocnik, który loguje dotychczasowe testy, oraz testy tokenów i przepływu przez API.
5. **Klient** (sekcja 6): `TaskboardApi` dokłada token, sam odświeża tokeny po `401` (tylko jednym żądaniem naraz), a CLI trzyma tokeny w pliku.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. JWT od środka

JWT (*JSON Web Token*) to trzy części w Base64url rozdzielone kropkami:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9   ← nagłówek: {"alg":"HS256","typ":"JWT"}
.eyJzdWIiOiIxIiwic2lkIjoxLC...          ← dane (claims): {"sub":"1","sid":1,"iat":...,"exp":...}
.Xq3...                                  ← podpis HMAC-SHA256 z nagłówka i danych
```

Serwer podpisuje nagłówek i dane sekretnym kluczem. Każda zmiana w danych unieważnia podpis, więc klient nie może zmienić `sub` (identyfikatora użytkownika) na cudzy. Podpis to jednak **nie szyfrowanie**: dane odczyta każdy, kto ma token. Tak wygląda token z prawdziwej sesji po zdekodowaniu środkowej części:

```
{'sub': '1', 'sid': 1, 'iat': 1796319402, 'exp': 1796320302}
```

Dlatego w JWT nie umieszcza się niczego poufnego: adresu e-mail, uprawnień, których klient nie powinien znać, danych osobowych.

Implementacja podpisu i weryfikacji ma kilkadziesiąt linii. Pisząc ją samodzielnie, widzisz każdą decyzję. W projekcie z wieloma algorytmami czy kluczami sięgnij po sprawdzoną bibliotekę (np. `dart_jsonwebtoken`), ale z tymi samymi zasadami.

Klasa `JwtSigner` ma dwie metody publiczne:

- `sign` koduje stały nagłówek i dane w Base64url (bez dopełnienia `=`) i dokleja podpis HMAC-SHA256 z obu części,
- `verify` robi to samo w drugą stronę i zwraca dane albo `null`, gdy cokolwiek się nie zgadza. Nie rzuca wyjątków, bo dla wywołującego każdy zły token znaczy to samo.

Konstruktor odrzuca sekret krótszy niż 32 bajty.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/jwt.dart
import 'dart:convert';

import 'package:crypto/crypto.dart';

/// Minimalny JWT podpisywany HMAC-SHA256 (HS256): `nagłówek.dane.podpis`,
/// każda część w Base64url. Podpisuje i weryfikuje TYLKO HS256.
class JwtSigner {
  final Hmac _hmac;

  JwtSigner(List<int> secret) : _hmac = Hmac(sha256, secret) {
    if (secret.length < 32) {
      throw ArgumentError('Sekret JWT musi mieć co najmniej 32 bajty');
    }
  }

  static const _header = {'alg': 'HS256', 'typ': 'JWT'};

  String sign(Map<String, Object?> claims) {
    final signingInput = '${_encode(_header)}.${_encode(claims)}';
    final signature = _hmac.convert(utf8.encode(signingInput)).bytes;
    return '$signingInput.${_b64(signature)}';
  }

  /// Dane z tokenu albo `null`, gdy token jest uszkodzony, ma zły podpis,
  /// inny algorytm niż HS256 albo minął jego termin (`exp`, w sekundach).
  Map<String, Object?>? verify(String token, {required DateTime now}) {
    final parts = token.split('.');
    if (parts.length != 3) return null;
    try {
      // Algorytm z nagłówka NIE decyduje o sposobie weryfikacji: akceptujemy
      // tylko HS256. Token z "alg": "none" i pustym podpisem nie przejdzie.
      if (_decode(parts[0]) case {'alg': 'HS256'}) {
      } else {
        return null;
      }
      final expected = _hmac.convert(utf8.encode('${parts[0]}.${parts[1]}'));
      final actual = base64Url.decode(base64Url.normalize(parts[2]));
      if (!_constantTimeEquals(expected.bytes, actual)) return null;

      final claims = _decode(parts[1]);
      if (claims case {'exp': int exp}
          when exp > now.millisecondsSinceEpoch ~/ 1000) {
        return claims;
      }
      return null;
    } on FormatException {
      return null;
    }
  }

  static String _encode(Map<String, Object?> json) =>
      _b64(utf8.encode(jsonEncode(json)));

  static Map<String, Object?> _decode(String part) => switch (jsonDecode(
    utf8.decode(base64Url.decode(base64Url.normalize(part))),
  )) {
    final Map<String, Object?> map => map,
    _ => throw const FormatException('Oczekiwano obiektu JSON'),
  };

  static String _b64(List<int> bytes) =>
      base64Url.encode(bytes).replaceAll('=', '');

  static bool _constantTimeEquals(List<int> a, List<int> b) {
    if (a.length != b.length) return false;
    var diff = 0;
    for (var i = 0; i < a.length; i++) {
      diff |= a[i] ^ b[i];
    }
    return diff == 0;
  }
}
```

Trzy zasady weryfikacji:

1. **Algorytm wybiera serwer, nie token.** Nagłówek tokenu mówi `"alg": "HS256"`, ale to pisze klient. Znany atak polega na wysłaniu tokenu z `"alg": "none"` i pustym podpisem do biblioteki, która „posłusznie” pomija weryfikację. Ta implementacja akceptuje wyłącznie HS256. Test `"alg": "none" bez podpisu jest odrzucany` sprawdza to wprost.
2. **Podpis porównywany w stałym czasie** (moduł 4.2).
3. **Termin (`exp`) sprawdzany zawsze**, w sekundach od 1970 roku w UTC.

Sekret musi mieć co najmniej 32 bajty i nie może być losowany przy każdym starcie, bo restart serwera unieważniłby wszystkie tokeny. Bierzemy go ze zmiennej `TOKEN_SECRET` albo z pliku tworzonego przy pierwszym starcie:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/secret.dart
import 'dart:convert';
import 'dart:io';
import 'dart:math';

/// Sekret do podpisywania tokenów: ze zmiennej `TOKEN_SECRET` (co najmniej
/// 32 znaki) albo z pliku [path], tworzonego przy pierwszym starcie.
///
/// Zmiana sekretu unieważnia wszystkie tokeny dostępu, więc sekret losowany
/// przy każdym starcie wylogowywałby wszystkich po restarcie.
List<int> loadOrCreateSecret(String? fromEnvironment, String path) {
  if (fromEnvironment != null) {
    if (fromEnvironment.length < 32) {
      throw const FormatException(
        'TOKEN_SECRET musi mieć co najmniej 32 znaki',
      );
    }
    return utf8.encode(fromEnvironment);
  }
  final file = File(path);
  if (file.existsSync()) return base64.decode(file.readAsStringSync().trim());

  final random = Random.secure();
  final secret = List<int>.generate(32, (_) => random.nextInt(256));
  file.writeAsStringSync(base64.encode(secret));
  if (!Platform.isWindows) {
    // Tylko właściciel może czytać plik z sekretem.
    Process.runSync('chmod', ['600', path]);
  }
  return secret;
}
```

## 3. Sesje i rotacja tokenów odświeżania

Każde zalogowanie to **sesja**: jedno urządzenie z nazwą, datą utworzenia i ostatniego użycia. Czwarty krok migracji dodaje dwie tabele: `sessions` z terminem ważności i flagą `revoked` oraz `refresh_tokens` ze wszystkimi tokenami odświeżania wydanymi w ramach sesji.

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX account_tokens_by_user ON account_tokens (user_id);
   ''',
+
+  // 4: sesje urządzeń i rotowane tokeny odświeżania
+  '''
+  CREATE TABLE sessions (
+    id INTEGER PRIMARY KEY,
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    device TEXT NOT NULL,
+    created_at TEXT NOT NULL,
+    last_used_at TEXT NOT NULL,
+    expires_at TEXT NOT NULL,
+    revoked INTEGER NOT NULL DEFAULT 0 CHECK (revoked IN (0, 1))
+  ) STRICT;
+  CREATE INDEX sessions_by_user ON sessions (user_id);
+
+  CREATE TABLE refresh_tokens (
+    token_hash TEXT PRIMARY KEY,
+    session_id INTEGER NOT NULL REFERENCES sessions (id) ON DELETE CASCADE,
+    used INTEGER NOT NULL DEFAULT 0 CHECK (used IN (0, 1))
+  ) STRICT;
+  CREATE INDEX refresh_tokens_by_session ON refresh_tokens (session_id);
+  ''',
 ];
```

Dwie decyzje warto zauważyć. Token odświeżania leży w bazie tylko jako skrót (`token_hash`), tak jak tokeny z linków w module 4.2: wyciek bazy nie daje gotowych tokenów. Zużyty token nie znika, tylko dostaje `used = 1`. Dzięki temu serwer rozpozna jego ponowne użycie.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (135 linii)</summary>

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

Całą logikę sesji zbiera nowa klasa `SessionService`. Handlery HTTP i middleware tylko ją wywołują:

- `start` zakłada sesję po udanym logowaniu i wydaje pierwszą parę tokenów,
- `refresh` wymienia token odświeżania na nową parę, a przy ponownym użyciu zużytego tokenu kończy sesję (opis pod kodem),
- `authenticate` zamienia token dostępu na `AuthUser` (identyfikator użytkownika i sesji), sprawdzając podpis, termin i to, czy sesja jest nadal aktywna,
- `list`, `revoke` i `revokeAll` obsługują listę urządzeń i wylogowanie,
- prywatne `_issue` losuje token odświeżania (32 bajty), zapisuje jego skrót i podpisuje token dostępu z `sub` (użytkownik), `sid` (sesja), `iat` i `exp`.

Czas pochodzi z funkcji `now` przekazywanej w konstruktorze, jak w `AccountService` z modułu 4.2, więc testy mogą „przewinąć zegar” o 15 minut albo 30 dni.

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

### Rotacja i wykrywanie kradzieży

Każde odświeżenie oznacza stary token odświeżania jako zużyty i wydaje nowy. Gdy ktoś ukradnie token odświeżania (np. z kopii zapasowej telefonu), dojdzie do jednej z dwóch sytuacji:

- Złodziej użyje go pierwszy: dostanie nowe tokeny, ale gdy prawowita aplikacja spróbuje odświeżyć swoim (już zużytym) tokenem, serwer to zauważy.
- Aplikacja użyje go pierwsza: złodziej ma zużyty token, a jego próba zostanie zauważona.

W obu przypadkach serwer widzi **ponowne użycie** zużytego tokenu i nie wie, kto jest kim, więc unieważnia całą sesję. Użytkownik musi się zalogować ponownie, a złodziej traci dostęp. Tak działa test „ponowne użycie zużytego refresh tokenu kończy sesję”.

Cały cykl życia pary tokenów, w wariancie „aplikacja odświeżyła pierwsza”:

```mermaid
sequenceDiagram
    participant A as Aplikacja
    participant S as Serwer, SessionService
    participant Z as Złodziej z kopią R1
    A->>S: POST /auth/login
    Note over S: start, nowa sesja
    S-->>A: dostęp A1 na 15 minut, odświeżanie R1
    A->>S: GET /projects, Bearer A1
    S-->>A: 200
    Note over A: mija 15 minut, A1 wygasa
    A->>S: GET /projects, Bearer A1
    S-->>A: 401
    A->>S: POST /auth/refresh z R1
    Note over S: R1 dostaje used = 1,<br/>sesja przedłużona o 30 dni
    S-->>A: dostęp A2, odświeżanie R2
    Z->>S: POST /auth/refresh z R1
    Note over S: R1 już zużyty,<br/>sesja dostaje revoked = 1
    S-->>Z: 401
    A->>S: GET /projects, Bearer A2
    Note over S: authenticate widzi nieaktywną sesję
    S-->>A: 401
    A->>S: POST /auth/refresh z R2
    S-->>A: 401, trzeba się zalogować
```

Zwróć uwagę na ostatnie kroki: token `A2` ma poprawny podpis i jeszcze nie wygasł, a mimo to serwer go odrzuca. To zasługa sprawdzania sesji w bazie, opisanego niżej.

### Wylogowanie, które działa od razu

Czysto bezstanowy JWT, sprawdzany tylko podpisem, działałby do wygaśnięcia, także po wylogowaniu. `authenticate` sprawdza więc dodatkowo, czy sesja z `sid` jest aktywna. To jedno zapytanie po kluczu głównym, w SQLite mikrosekundy (moduł 3.5). W zamian wylogowanie i „wyloguj ze wszystkich urządzeń” działają natychmiast. Reset hasła (moduł 4.2) też unieważnia wszystkie sesje. W `AccountService` dochodzi jedno zapytanie w tej samej transakcji, która ustawia nowe hasło:

Plik `packages/taskboard_server/lib/src/auth/accounts.dart`:

```diff
         userId,
       ]);
-      // Reset unieważnia wszystkie pozostałe linki resetu tego konta.
+      // Reset unieważnia wszystkie pozostałe linki resetu tego konta
+      // i wylogowuje wszystkie urządzenia: jeśli ktoś znał stare hasło,
+      // jego sesje przestają działać.
       _db.execute(
         "DELETE FROM account_tokens WHERE user_id = ? AND purpose = 'reset_password'",
         [userId],
       );
+      _db.execute('UPDATE sessions SET revoked = 1 WHERE user_id = ?', [
+        userId,
+      ]);
       return true;
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/auth/accounts.dart</code> (243 linii)</summary>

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
  const LoginFailed();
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
      return const LoginFailed();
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

## 4. Domyślnie zamknięte API

Najbezpieczniejsza struktura routingu to taka, w której **zapomnienie** o ochronie nowej trasy kończy się `401`, a nie dziurą. Trasy chronione trafiają do osobnego routera, zamontowanego pod `/` za middleware `requireUser()`. Na routerze publicznym są tylko trasy wpisane jawnie: `info`, `openapi.json`, rejestracja, reset hasła, logowanie i odświeżanie. Nowy endpoint dopisany do routera chronionego jest chroniony automatycznie.

W `buildHandler` dotychczasowy jeden router `api` dzieli się na dwa. Trasy projektów, zadań i załączników przechodzą do routera `protected`, razem z nowymi trasami sesji. Router `api` zostaje z trasami publicznymi i na końcu montuje `protected` pod `/`. Funkcja dostaje też nowy, wymagany parametr `sessions`, a potok dostaje middleware `authentication`:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'auth/accounts.dart';
+import 'auth/sessions.dart';
 import 'data/repository.dart';
 import 'files/attachment_store.dart';
+import 'http/authentication.dart';
 import 'http/errors.dart';
@@ … @@
 import 'routes/project_routes.dart';
+import 'routes/session_routes.dart';
 import 'routes/task_routes.dart';
@@ buildHandler(...) @@
   required AccountService accounts,
+  required SessionService sessions,
   String? publicDir,
   int maxBodyBytes = 10 * 1024 * 1024,
   bool tls = false,
 }) {
-  final api = Router(notFoundHandler: _apiNotFound)
+  // Trasy chronione: wszystko, czego nie ma na liście publicznej.
+  final protected = Router(notFoundHandler: _apiNotFound);
+  addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
+  addTaskRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
+  addAttachmentRoutes(protected, repository, attachments);
+  addSessionRoutes(protected, sessions);
+
+  // Trasy publiczne, a pod nimi (mount '/') chronione za requireUser.
+  final api = Router()
     ..methods('/info', {'GET': _info})
     ..methods('/openapi.json', {
       'GET': (Request request) => jsonResponse(openApiSpec()),
     });
-  addProjectRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
-  addTaskRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
-  addAttachmentRoutes(api, repository, attachments);
   addAuthRoutes(api, accounts);
+  addLoginRoutes(api, accounts, sessions);
+  api.mount(
+    '/',
+    const Pipeline().addMiddleware(requireUser()).addHandler(protected.call),
+  );
@@ … @@
       .addMiddleware(conditionalGet())
+      .addMiddleware(authentication(sessions))
       .addHandler(root.call);
 }
```

`_apiNotFound` przeszedł z routera `api` do `protected`. Router publiczny nie ma już własnej odpowiedzi „nie znaleziono”, bo wszystko, czego nie zna, trafia do `mount('/')`. Tam najpierw działa `requireUser()`, a dopiero potem router chroniony może odpowiedzieć `404`.

`authentication` stoi na końcu potoku, za `errorHandling()`. Rzucony w nim wyjątek `Unauthorized` zamienia się więc w odpowiedź Problem Details jak każdy inny błąd API.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (94 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'auth/accounts.dart';
import 'auth/sessions.dart';
import 'data/repository.dart';
import 'files/attachment_store.dart';
import 'http/authentication.dart';
import 'http/errors.dart';
import 'http/etag.dart';
import 'http/json.dart';
import 'http/limits.dart';
import 'http/middleware.dart';
import 'http/routing.dart';
import 'http/security_headers.dart';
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
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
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
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
  addAuthRoutes(api, accounts);
  addLoginRoutes(api, accounts, sessions);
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
  return pipeline
      .addMiddleware(requestId())
      .addMiddleware(errorHandling())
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

Kolejność ma znaczenie: router publiczny sprawdza swoje trasy po kolei, a `mount('/')` łapie wszystko, czego nie znalazł. Nieznana ścieżka bez tokenu daje więc `401`, a nie `404`. Niezalogowany klient nie dowie się, które ścieżki istnieją.

Middleware `authentication` stoi w głównym pipeline i odczytuje token. **Zły** token kończy żądanie `401`. Nie traktujemy go jak żądania anonimowego, bo klient, który wysłał token, chce działać jako ktoś, a po cichu dostałby inne dane niż oczekiwał.

Nowy plik `authentication.dart` zawiera trzy elementy:

- rozszerzenie `AuthAccess` na `Request`: `user` (zalogowany albo `null`), `requiredUser` (zalogowany albo wyjątek `401`) i `clientAddress`, czyli adres IP, którego logowanie używa jako klucza limitu prób z modułu 4.2,
- middleware `authentication`, który zamienia nagłówek `Authorization` na `AuthUser` w `context` żądania,
- middleware `requireUser()`, który przepuszcza tylko zalogowanych. Handlery chronione i tak mogą wołać `request.requiredUser`, a w nich nigdy nie rzuci, bo `requireUser()` już to sprawdził.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/authentication.dart
import 'dart:io';

import 'package:shelf/shelf.dart';

import '../auth/sessions.dart';
import 'errors.dart';

const _userKey = 'taskboard.user';

extension AuthAccess on Request {
  /// Zalogowany użytkownik albo `null` dla żądania bez tokenu.
  AuthUser? get user => context[_userKey] as AuthUser?;

  /// Zalogowany użytkownik; bez niego `401`.
  AuthUser get requiredUser =>
      user ?? (throw const Unauthorized('Wymagane zalogowanie'));

  /// Adres IP klienta (bez reverse proxy; moduł 8.3).
  String get clientAddress =>
      (context['shelf.io.connection_info'] as HttpConnectionInfo?)
          ?.remoteAddress
          .address ??
      'nieznany';
}

/// Odczytuje `Authorization: Bearer <token>`. Poprawny token: użytkownik
/// trafia do `context`. Zły token: `401` (nie udajemy, że go nie było).
/// Brak nagłówka: żądanie idzie dalej jako anonimowe.
Middleware authentication(SessionService sessions) {
  return (Handler inner) {
    return (Request request) {
      final header = request.headers['authorization'];
      if (header == null) return inner(request);
      final token = RegExp(r'^Bearer (\S+)$').firstMatch(header)?[1];
      if (token == null) {
        throw const Unauthorized('Oczekiwano Authorization: Bearer <token>');
      }
      final user = sessions.authenticate(token);
      if (user == null) {
        throw const Unauthorized('Token jest nieprawidłowy albo wygasł');
      }
      return inner(request.change(context: {_userKey: user}));
    };
  };
}

/// Przepuszcza tylko zalogowanych.
Middleware requireUser() {
  return (Handler inner) {
    return (Request request) {
      request.requiredUser;
      return inner(request);
    };
  };
}
```

Dwa nowe błędy w zapieczętowanej hierarchii wymagają nagłówków: `401` musi mieć `www-authenticate: Bearer` (wymóg HTTP), a `429` mówi przez `retry-after`, ile czekać. Zmiana ma trzy części: nowe klasy błędów, ich przypadki w `problemFor` i przekazanie nagłówków do odpowiedzi:

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
   const BadRequest(super.detail);
 }
 
+/// Brak albo niepoprawny token: `401` z `www-authenticate: Bearer`.
+final class Unauthorized extends ApiError {
+  const Unauthorized(super.detail);
+}
+
+final class TooManyRequests extends ApiError {
+  final Duration retryAfter;
+
+  const TooManyRequests(super.detail, {required this.retryAfter});
+}
+
 final class NotFound extends ApiError {
@@ problemFor(...) @@
     BadRequest() => (400, 'about:blank', 'Bad Request'),
+    Unauthorized() => (401, 'about:blank', 'Unauthorized'),
     NotFound() => (404, 'about:blank', 'Not Found'),
@@ … @@
     ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
+    TooManyRequests() => (429, 'about:blank', 'Too Many Requests'),
   };
@@ … @@
-Response problemResponse(Problem problem) => Response(
+Response problemResponse(
+  Problem problem, {
+  Map<String, String> headers = const {},
+}) => Response(
   problem.status,
   body: jsonEncode(problem.toJson()),
-  headers: {'content-type': '$problemContentType; charset=utf-8'},
+  headers: {...headers, 'content-type': '$problemContentType; charset=utf-8'},
 );
 
+/// Nagłówki, których wymaga dany rodzaj błędu.
+Map<String, String> headersFor(ApiError error) => switch (error) {
+  Unauthorized() => const {'www-authenticate': 'Bearer'},
+  TooManyRequests(:final retryAfter) => {
+    // Zaokrąglamy w górę: 0,4 s to „spróbuj za 1 s”, nie „za 0 s”.
+    'retry-after': '${(retryAfter.inMilliseconds / 1000).ceil()}',
+  },
+  _ => const {},
+};
+
@@ errorHandling() @@
       } on ApiError catch (error) {
-        return problemResponse(problemFor(error, requestId: request.requestId));
+        return problemResponse(
+          problemFor(error, requestId: request.requestId),
+          headers: headersFor(error),
+        );
```

Nagłówki zależą od rodzaju błędu, więc tak jak status wybiera je `switch` po typie, tym razem w osobnej funkcji `headersFor`. W `problemResponse` nagłówki z parametru stoją w mapie przed `content-type`. Przy powtórzonym kluczu w literale mapy wygrywa późniejszy wpis, więc żaden błąd nie nadpisze typu treści.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (128 linii)</summary>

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

final class NotFound extends ApiError {
  const NotFound(super.detail);
}

final class Conflict extends ApiError {
  const Conflict(super.detail);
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
    NotFound() => (404, 'about:blank', 'Not Found'),
    Conflict() => (409, 'conflict', 'Konflikt wersji'),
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

### Endpointy logowania i sesji

| Metoda i ścieżka | Dostęp | Opis |
|------------------|--------|------|
| `POST /api/auth/login` | publiczny | `{"email", "password", "device"}` → para tokenów; `401`, `429` |
| `POST /api/auth/refresh` | publiczny | `{"refreshToken"}` → nowa para; `401` |
| `POST /api/auth/logout` | zalogowany | kończy bieżącą sesję |
| `POST /api/auth/logout-all` | zalogowany | kończy wszystkie sesje |
| `GET /api/auth/sessions` | zalogowany | lista urządzeń, bieżące z `"current": true` |
| `DELETE /api/auth/sessions/{id}` | zalogowany | kończy wskazaną sesję (tylko własną) |

Trasy są w nowym pliku `session_routes.dart`, podzielone na dwie funkcje według dostępu. `addLoginRoutes` rejestruje logowanie i odświeżanie na routerze publicznym, a `addSessionRoutes` resztę na routerze chronionym (zobacz `buildHandler` wyżej). Handlery są cienkie: odczytują treść żądania, wołają `AccountService` albo `SessionService` i zamieniają wynik na odpowiedź albo błąd. „Tylko własną” w `DELETE` zapewnia samo zapytanie w `revoke`, które ma warunek `user_id = ?`. Cudza sesja wygląda jak nieistniejąca, więc odpowiedź to `404`.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/session_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/accounts.dart';
import '../auth/sessions.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

/// Publiczne: logowanie i odświeżanie tokenów.
void addLoginRoutes(
  Router api,
  AccountService accounts,
  SessionService sessions,
) {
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

/// Chronione: zarządzanie własnymi sesjami.
void addSessionRoutes(Router api, SessionService sessions) {
  api
    ..methods('/auth/logout', {
      'POST': (Request request) {
        final user = request.requiredUser;
        sessions.revoke(user.userId, user.sessionId);
        return Response(204);
      },
    })
    ..methods('/auth/logout-all', {
      'POST': (Request request) {
        sessions.revokeAll(request.requiredUser.userId);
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
        if (!sessions.revoke(request.requiredUser.userId, int.parse(id))) {
          throw NotFound('Nie ma sesji $id');
        }
        return Response(204);
      },
    });
}
```

`switch` na wyniku logowania jest wyczerpujący: `LoginResult` z modułu 4.2 to klasa `sealed`, więc nowy rodzaj wyniku (np. „wymagany drugi składnik”) wskaże kompilator.

Modele w pakiecie wspólnym. Do `auth.dart` z modułu 4.2 dochodzą cztery klasy, wszystkie według wzoru znanego z modeli zadań: konstruktor, `fromJson` z dopasowaniem wzorca i `toJson`:

- `LoginRequest`: dane logowania z nazwą urządzenia (domyślnie „nieznane urządzenie”), która trafi na listę sesji,
- `TokenPair`: para tokenów i `expiresIn`, czyli ważność tokenu dostępu w sekundach,
- `RefreshRequest`: sam token odświeżania,
- `SessionInfo`: wiersz listy urządzeń z flagą `current`.

Plik `packages/taskboard_shared/lib/src/auth.dart` (fragmenty, pozostałe dwie klasy są w pełnym pliku):

```diff
+import 'models/json.dart';
 import 'validation.dart';
@@ … @@
+/// Logowanie z nazwą urządzenia (widoczną na liście sesji).
+final class LoginRequest {
+  final Credentials credentials;
+  final String device;
+
+  const LoginRequest(this.credentials, {this.device = 'nieznane urządzenie'});
+
+  factory LoginRequest.fromJson(Map<String, Object?> json) => LoginRequest(
+    Credentials.fromJson(json),
+    device: switch (json['device']) {
+      null => 'nieznane urządzenie',
+      String device => device.trim(),
+      final other => throw FormatException('device: napis', other),
+    },
+  );
+
+  Map<String, Object?> toJson() => {...credentials.toJson(), 'device': device};
+}
+
+/// Para tokenów po zalogowaniu albo odświeżeniu.
+final class TokenPair {
+  final String accessToken;
+  final String refreshToken;
+
+  /// Ważność tokenu dostępu w sekundach.
+  final int expiresIn;
@@ … @@
+  Map<String, Object?> toJson() => {
+    'tokenType': 'Bearer',
+    'accessToken': accessToken,
+    'refreshToken': refreshToken,
+    'expiresIn': expiresIn,
+  };
+}
```

`LoginRequest` w JSON-ie to płaski obiekt `{"email", "password", "device"}`, a nie zagnieżdżone `credentials`. Dlatego `fromJson` przekazuje całą mapę do `Credentials.fromJson`, a `toJson` rozkłada `credentials.toJson()` operatorem `...`. `TokenPair.toJson` dopisuje `tokenType: Bearer`, jak w odpowiedziach serwerów OAuth. `fromJson` tego pola nie wymaga. Import `models/json.dart` daje `dateFromJson` i `dateToJson` dla dat w `SessionInfo`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/auth.dart</code> (210 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/auth.dart
import 'models/json.dart';
import 'validation.dart';

const minPasswordLength = 10;
const maxPasswordLength = 128;

/// Adres e-mail w postaci, w której go porównujemy i zapisujemy.
String normalizeEmail(String email) => email.trim().toLowerCase();

final _email = RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$');

FieldError? validateEmail(String email) {
  final normalized = normalizeEmail(email);
  if (normalized.length > 254 || !_email.hasMatch(normalized)) {
    return const FieldError('email', 'niepoprawny adres e-mail');
  }
  return null;
}

/// Reguły hasła według aktualnych zaleceń (NIST SP 800-63B): liczy się
/// długość, a nie wymuszone „znaki specjalne”. Spacje są dozwolone.
FieldError? validatePassword(String password) {
  final length = password.runes.length;
  if (length < minPasswordLength) {
    return const FieldError(
      'password',
      'musi mieć co najmniej $minPasswordLength znaków',
    );
  }
  if (length > maxPasswordLength) {
    return const FieldError(
      'password',
      'może mieć najwyżej $maxPasswordLength znaków',
    );
  }
  return null;
}

/// Dane logowania i rejestracji.
final class Credentials {
  final String email;
  final String password;

  const Credentials({required this.email, required this.password});

  factory Credentials.fromJson(Map<String, Object?> json) => switch (json) {
    {'email': String email, 'password': String password} => Credentials(
      email: email,
      password: password,
    ),
    _ => throw FormatException('Oczekiwano {"email", "password"}', json),
  };

  Map<String, Object?> toJson() => {'email': email, 'password': password};

  List<FieldError> validate() => [
    ?validateEmail(email),
    ?validatePassword(password),
  ];
}

/// Prośba o reset hasła.
final class PasswordResetRequest {
  final String email;

  const PasswordResetRequest(this.email);

  factory PasswordResetRequest.fromJson(Map<String, Object?> json) =>
      switch (json) {
        {'email': String email} => PasswordResetRequest(email),
        _ => throw FormatException('Oczekiwano {"email"}', json),
      };

  Map<String, Object?> toJson() => {'email': email};
}

/// Jednorazowy token z e-maila, opcjonalnie z nowym hasłem.
final class TokenConfirmation {
  final String token;
  final String? password;

  const TokenConfirmation(this.token, {this.password});

  factory TokenConfirmation.fromJson(Map<String, Object?> json) =>
      switch (json) {
        {'token': String token} => TokenConfirmation(
          token,
          password: switch (json['password']) {
            null => null,
            String password => password,
            final other => throw FormatException('password: napis', other),
          },
        ),
        _ => throw FormatException('Oczekiwano {"token"}', json),
      };

  Map<String, Object?> toJson() => {'token': token, 'password': ?password};
}

/// Logowanie z nazwą urządzenia (widoczną na liście sesji).
final class LoginRequest {
  final Credentials credentials;
  final String device;

  const LoginRequest(this.credentials, {this.device = 'nieznane urządzenie'});

  factory LoginRequest.fromJson(Map<String, Object?> json) => LoginRequest(
    Credentials.fromJson(json),
    device: switch (json['device']) {
      null => 'nieznane urządzenie',
      String device => device.trim(),
      final other => throw FormatException('device: napis', other),
    },
  );

  Map<String, Object?> toJson() => {...credentials.toJson(), 'device': device};
}

/// Para tokenów po zalogowaniu albo odświeżeniu.
final class TokenPair {
  final String accessToken;
  final String refreshToken;

  /// Ważność tokenu dostępu w sekundach.
  final int expiresIn;

  const TokenPair({
    required this.accessToken,
    required this.refreshToken,
    required this.expiresIn,
  });

  factory TokenPair.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'accessToken': String accessToken,
      'refreshToken': String refreshToken,
      'expiresIn': int expiresIn,
    } =>
      TokenPair(
        accessToken: accessToken,
        refreshToken: refreshToken,
        expiresIn: expiresIn,
      ),
    _ => throw FormatException('Niepoprawna para tokenów', json),
  };

  Map<String, Object?> toJson() => {
    'tokenType': 'Bearer',
    'accessToken': accessToken,
    'refreshToken': refreshToken,
    'expiresIn': expiresIn,
  };
}

final class RefreshRequest {
  final String refreshToken;

  const RefreshRequest(this.refreshToken);

  factory RefreshRequest.fromJson(Map<String, Object?> json) => switch (json) {
    {'refreshToken': String token} => RefreshRequest(token),
    _ => throw FormatException('Oczekiwano {"refreshToken"}', json),
  };

  Map<String, Object?> toJson() => {'refreshToken': refreshToken};
}

/// Zalogowane urządzenie na liście sesji.
final class SessionInfo {
  final int id;
  final String device;
  final DateTime createdAt;
  final DateTime lastUsedAt;
  final bool current;

  const SessionInfo({
    required this.id,
    required this.device,
    required this.createdAt,
    required this.lastUsedAt,
    required this.current,
  });

  factory SessionInfo.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'id': int id,
      'device': String device,
      'createdAt': Object createdAt,
      'lastUsedAt': Object lastUsedAt,
      'current': bool current,
    } =>
      SessionInfo(
        id: id,
        device: device,
        createdAt: dateFromJson(createdAt),
        lastUsedAt: dateFromJson(lastUsedAt),
        current: current,
      ),
    _ => throw FormatException('Niepoprawna sesja', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'device': device,
    'createdAt': dateToJson(createdAt),
    'lastUsedAt': dateToJson(lastUsedAt),
    'current': current,
  };
}
```

</details>

### Konfiguracja i uruchomienie

Zostaje konfiguracja (`TOKEN_SECRET` sprawdzany przy starcie) i uruchomienie. `ServerConfig` dostaje opcjonalne pole `tokenSecret`. Za krótki sekret przerywa start serwera, tak jak inne błędne ustawienia. Brak zmiennej nie jest błędem: wtedy sekret trafi do pliku (`loadOrCreateSecret` z sekcji 2).

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final String publicUrl;
 
+  /// Sekret do podpisywania tokenów ze zmiennej `TOKEN_SECRET`; bez niej
+  /// serwer tworzy go w pliku `<DATA_DIR>/token.secret`.
+  final String? tokenSecret;
+
   bool get tls => tlsCert != null;
@@ … @@
     String? publicUrl,
+    this.tokenSecret,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ … @@
   /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
-  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT` i `PUBLIC_URL`.
+  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
+  /// i `TOKEN_SECRET`.
@@ fromEnvironment @@
+    final tokenSecret = text('TOKEN_SECRET');
+    if (tokenSecret != null && tokenSecret.length < 32) {
+      throw const FormatException(
+        'TOKEN_SECRET musi mieć co najmniej 32 znaki',
+        '(ukryto)',
+      );
+    }
     final redirect = number('HTTP_REDIRECT_PORT', 1, 65535);
@@ … @@
       publicUrl: text('PUBLIC_URL'),
+      tokenSecret: tokenSecret,
     );
```

Drugi argument `FormatException` to zwykle wartość, która była błędna, i trafia do komunikatu. Tu zamiast sekretu jest `(ukryto)`, żeby sekret nie wylądował w logu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (113 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/config.dart
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// i `TOKEN_SECRET`.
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
    );
  }
}
```

</details>

Przy starcie powstaje `SessionService` z podpisywaczem JWT i sekretem ze zmiennej albo z pliku w katalogu danych. Trafia do `buildHandler`, który od teraz go wymaga.

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart` (w obu tak samo):

```diff
     publicUrl: config.publicUrl,
   );
+  final sessions = SessionService(
+    db,
+    JwtSigner(
+      loadOrCreateSecret(config.tokenSecret, '${config.dataDir}/token.secret'),
+    ),
+  );
@@ … @@
     accounts: accounts,
+    sessions: sessions,
     publicDir: config.publicDir,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (84 linii)</summary>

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
  final handler = buildHandler(
    repository: SqliteRepository(db),
    attachments: AttachmentStore(config.dataDir),
    accounts: accounts,
    sessions: sessions,
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
    tls: config.tls,
  );
  final server = await shelf_io.serve(
    handler,
    config.host,
    config.port,
    securityContext: tls,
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (52 linii)</summary>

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
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    accounts: accounts,
    sessions: sessions,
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

Żeby `bin/server.dart` i `tool/dev.dart` widziały nowe klasy, biblioteka pakietu eksportuje nowe pliki. Z `sessions.dart` tylko `SessionService` i `AuthUser`:

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/auth/mailer.dart';
+export 'src/auth/jwt.dart';
 export 'src/auth/passwords.dart' show PasswordHasher;
+export 'src/auth/secret.dart';
+export 'src/auth/sessions.dart' show SessionService, AuthUser;
 export 'src/app.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (17 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/auth/accounts.dart' show AccountService;
export 'src/auth/mailer.dart';
export 'src/auth/jwt.dart';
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
```

</details>

### OpenAPI

Specyfikacja OpenAPI dostaje schemat uwierzytelniania `bearer` (domyślny dla wszystkich operacji), nowe ścieżki z `security: []` dla publicznych i nowe schematy. Do specyfikacji trafia też rejestracja z modułu 4.2, której dotąd w niej brakowało.

Plik `packages/taskboard_server/lib/src/openapi.dart`, najpierw wymaganie tokenu i nowe ścieżki:

```diff
   'info': {'title': 'Tablica zadań', 'version': '$apiVersion'},
+  // Domyślnie każda operacja wymaga tokenu; publiczne mają `security: []`.
+  'security': [
+    {'bearer': <String>[]},
+  ],
   'paths': {
+    '$apiPrefix/auth/register': {
+      'post': _op(
+        'Rejestracja (odpowiedź taka sama dla zajętego adresu)',
+        body: 'Credentials',
+        accepted: true,
+        errors: [422],
+        public: true,
+      ),
+    },
+    '$apiPrefix/auth/login': {
+      'post': _op(
+        'Logowanie: para tokenów',
+        body: 'LoginRequest',
+        ok: _ref('TokenPair'),
+        errors: [401, 422, 429],
+        public: true,
+      ),
+    },
+    '$apiPrefix/auth/refresh': {
+      'post': _op(
+        'Nowa para tokenów za token odświeżania',
+        body: 'RefreshRequest',
+        ok: _ref('TokenPair'),
+        errors: [401],
+        public: true,
+      ),
+    },
+    '$apiPrefix/auth/logout': {
+      'post': _op('Wylogowanie tego urządzenia', errors: [401]),
+    },
+    '$apiPrefix/auth/sessions': {
+      'get': _op(
+        'Zalogowane urządzenia',
+        ok: _arrayOf('SessionInfo'),
+        errors: [401],
+      ),
+    },
+    '$apiPrefix/auth/sessions/{id}': {
+      'parameters': [_idParam],
+      'delete': _op('Wylogowanie wskazanego urządzenia', errors: [401, 404]),
+    },
     '$apiPrefix/projects': {
```

Potem schemat uwierzytelniania i schematy nowych modeli:

```diff
   'components': {
+    'securitySchemes': {
+      'bearer': {'type': 'http', 'scheme': 'bearer', 'bearerFormat': 'JWT'},
+    },
     'schemas': {
+      'Credentials': _object({'email': _string, 'password': _string}),
+      'LoginRequest': _object(
+        {'email': _string, 'password': _string, 'device': _string},
+        required: ['email', 'password'],
+      ),
+      'RefreshRequest': _object({'refreshToken': _string}),
+      'TokenPair': _object({
+        'tokenType': _string,
+        'accessToken': _string,
+        'refreshToken': _string,
+        'expiresIn': _int,
+      }),
+      'SessionInfo': _object({
+        'id': _int,
+        'device': _string,
+        'createdAt': _dateTime,
+        'lastUsedAt': _dateTime,
+        'current': {'type': 'boolean'},
+      }),
       'Project': _object({'id': _int, 'name': _string, 'createdAt': _dateTime}),
```

Na koniec pomocnik `_op` dostaje dwa parametry: `public` (operacja z pustą listą `security`, czyli bez tokenu) i `accepted` (odpowiedź `202` zamiast domyślnego `204`, potrzebna rejestracji):

```diff
   String? created,
+  bool accepted = false,
   List<int> errors = const [],
+  bool public = false,
 }) {
@@ … @@
     'summary': summary,
+    if (public) 'security': <Object>[],
     if (params.isNotEmpty) 'parameters': params,
@@ … @@
         '201': {'description': 'Utworzono', ...json(_ref(created))},
-      if (ok == null && created == null) '204': {'description': 'Bez treści'},
+      if (accepted) '202': {'description': 'Przyjęto'},
+      if (ok == null && created == null && !accepted)
+        '204': {'description': 'Bez treści'},
       for (final status in errors)
```

W pełnym pliku jest też parametr `q` przy liście zadań, dodany w module 3.5.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/openapi.dart</code> (253 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/openapi.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Specyfikacja API w formacie OpenAPI 3.1, serwowana pod
/// `/api/openapi.json`. Testy pilnują, żeby zgadzała się z routerem
/// i z modelami.
Map<String, Object?> openApiSpec() => {
  'openapi': '3.1.0',
  'info': {'title': 'Tablica zadań', 'version': '$apiVersion'},
  // Domyślnie każda operacja wymaga tokenu; publiczne mają `security: []`.
  'security': [
    {'bearer': <String>[]},
  ],
  'paths': {
    '$apiPrefix/auth/register': {
      'post': _op(
        'Rejestracja (odpowiedź taka sama dla zajętego adresu)',
        body: 'Credentials',
        accepted: true,
        errors: [422],
        public: true,
      ),
    },
    '$apiPrefix/auth/login': {
      'post': _op(
        'Logowanie: para tokenów',
        body: 'LoginRequest',
        ok: _ref('TokenPair'),
        errors: [401, 422, 429],
        public: true,
      ),
    },
    '$apiPrefix/auth/refresh': {
      'post': _op(
        'Nowa para tokenów za token odświeżania',
        body: 'RefreshRequest',
        ok: _ref('TokenPair'),
        errors: [401],
        public: true,
      ),
    },
    '$apiPrefix/auth/logout': {
      'post': _op('Wylogowanie tego urządzenia', errors: [401]),
    },
    '$apiPrefix/auth/sessions': {
      'get': _op(
        'Zalogowane urządzenia',
        ok: _arrayOf('SessionInfo'),
        errors: [401],
      ),
    },
    '$apiPrefix/auth/sessions/{id}': {
      'parameters': [_idParam],
      'delete': _op('Wylogowanie wskazanego urządzenia', errors: [401, 404]),
    },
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
          _query('q', {'type': 'string', 'maxLength': 100}),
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
        errors: [404, 409, 422],
      ),
      'delete': _op('Usunięcie zadania', errors: [404]),
    },
  },
  'components': {
    'securitySchemes': {
      'bearer': {'type': 'http', 'scheme': 'bearer', 'bearerFormat': 'JWT'},
    },
    'schemas': {
      'Credentials': _object({'email': _string, 'password': _string}),
      'LoginRequest': _object(
        {'email': _string, 'password': _string, 'device': _string},
        required: ['email', 'password'],
      ),
      'RefreshRequest': _object({'refreshToken': _string}),
      'TokenPair': _object({
        'tokenType': _string,
        'accessToken': _string,
        'refreshToken': _string,
        'expiresIn': _int,
      }),
      'SessionInfo': _object({
        'id': _int,
        'device': _string,
        'createdAt': _dateTime,
        'lastUsedAt': _dateTime,
        'current': {'type': 'boolean'},
      }),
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
        'version': {
          ..._int,
          'description': 'wersja, którą klient widział; inna aktualna = 409',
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
  bool accepted = false,
  List<int> errors = const [],
  bool public = false,
}) {
  Map<String, Object?> json(Object? schema) => {
    'content': {
      'application/json': {'schema': schema},
    },
  };
  return {
    'summary': summary,
    if (public) 'security': <Object>[],
    if (params.isNotEmpty) 'parameters': params,
    if (body != null) 'requestBody': {'required': true, ...json(_ref(body))},
    'responses': {
      if (ok != null) '200': {'description': 'OK', ...json(ok)},
      if (created != null)
        '201': {'description': 'Utworzono', ...json(_ref(created))},
      if (accepted) '202': {'description': 'Przyjęto'},
      if (ok == null && created == null && !accepted)
        '204': {'description': 'Bez treści'},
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

## 5. Testy

Prawie wszystkie dotychczasowe testy API wywróciły się z `401`, i słusznie. Pomocnik testowy dostaje `loggedInHandler()`, który zakłada konto i dokłada token do każdego żądania. Zmiany w `helpers.dart` są cztery:

- `testSessions` tworzy `SessionService` ze stałym sekretem (32 bajty o wartości 7) i opcjonalnym zegarem,
- `testHandler` przyjmuje gotowe `accounts` i `sessions`, żeby test mógł sięgnąć do tych samych obiektów co handler,
- `loginAs` zakłada konto i od razu otwiera sesję przez `SessionService`, z pominięciem endpointu logowania,
- `loggedInHandler` opakowuje handler funkcją, która do każdego żądania dokłada nagłówek `authorization`.

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
 import 'package:taskboard_server/taskboard_server.dart';
+import 'package:taskboard_shared/taskboard_shared.dart';
@@ … @@
+/// Sesje ze stałym, testowym sekretem.
+SessionService testSessions(Database db, {DateTime Function()? now}) =>
+    SessionService(db, JwtSigner(List.filled(32, 7)), now: now);
+
 /// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
@@ testHandler(...) @@
   TaskboardRepository? repository,
+  AccountService? accounts,
+  SessionService? sessions,
   Mailer? mailer,
@@ … @@
-    accounts: testAccounts(database, mailer: mailer),
+    accounts: accounts ?? testAccounts(database, mailer: mailer),
+    sessions: sessions ?? testSessions(database),
     publicDir: publicDir,
@@ … @@
+/// Zakłada konto i zwraca token dostępu do niego.
+Future<String> loginAs(
+  Database db,
+  SessionService sessions, {
+  String email = 'test@example.com',
+}) async {
+  await testAccounts(db)
+      .register(Credentials(email: email, password: 'hasło testowe 123'));
+  final userId =
+      db.select('SELECT id FROM users WHERE email = ?', [email]).single['id']
+          as int;
+  return sessions.start(userId, 'test').accessToken;
+}
+
+/// Handler, który do każdego żądania dokłada token zalogowanego
+/// użytkownika: wygodny dla testów, które nie dotyczą uwierzytelniania.
+Future<Handler> loggedInHandler({int maxBodyBytes = 10 * 1024 * 1024}) async {
+  final db = testDatabase();
+  final sessions = testSessions(db);
+  final handler = testHandler(
+    db: db,
+    sessions: sessions,
+    maxBodyBytes: maxBodyBytes,
+  );
+  final token = await loginAs(db, sessions);
+  return (Request request) =>
+      handler(request.change(headers: {'authorization': 'Bearer $token'}));
+}
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (100 linii)</summary>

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
  Mailer? mailer,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
}) {
  final database = db ?? testDatabase();
  return buildHandler(
    repository: repository ?? SqliteRepository(database),
    attachments: AttachmentStore(
      Directory.systemTemp.createTempSync('taskboard_test').path,
    ),
    accounts: accounts ?? testAccounts(database, mailer: mailer),
    sessions: sessions ?? testSessions(database),
    publicDir: publicDir,
    maxBodyBytes: maxBodyBytes,
    tls: tls,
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

W `api_test.dart`, `client_test.dart`, `errors_test.dart`, `attachments_test.dart` i w grupie tras w `openapi_test.dart` `testHandler()` zamienia się na `await loggedInHandler()` (w `setUp`/`setUpAll` z `async`). W `routing_test.dart` dotyczy to tylko testu `404`: anonimowe żądanie do nieznanej ścieżki daje teraz `401`. `openapi_test.dart` sprawdza też pola nowych schematów (`TokenPair`, `SessionInfo`, `LoginRequest`).

Testy tokenów i sesji wołają `JwtSigner` i `SessionService` bezpośrednio, bez HTTP. Grupa `JWT` sprawdza podpis, zmienioną treść, `"alg": "none"`, termin i za krótki sekret. Grupa `sesje` steruje zegarem (`clock`) i sprawdza wygasanie tokenu po 15 minutach, rotację, wykrywanie ponownego użycia, natychmiastowe wylogowanie, listę urządzeń i wygasanie sesji po 30 dniach:

```dart nocheck
// Plik: packages/taskboard_server/test/tokens_test.dart
import 'dart:convert';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

String b64(Object json) =>
    base64Url.encode(utf8.encode(jsonEncode(json))).replaceAll('=', '');

void main() {
  group('JWT', () {
    final signer = JwtSigner(List.filled(32, 1));
    final now = DateTime.utc(2026, 12, 3, 12);
    final exp =
        now.add(const Duration(minutes: 15)).millisecondsSinceEpoch ~/ 1000;

    test('podpisany token przechodzi weryfikację', () {
      final token = signer.sign({'sub': '7', 'exp': exp});
      expect(token.split('.'), hasLength(3));
      expect(signer.verify(token, now: now), containsPair('sub', '7'));
    });

    test('zmieniona treść albo inny klucz: null', () {
      final token = signer.sign({'sub': '7', 'exp': exp});
      final parts = token.split('.');
      final forged = '${parts[0]}.${b64({'sub': '1', 'exp': exp})}.${parts[2]}';
      expect(signer.verify(forged, now: now), isNull);
      expect(JwtSigner(List.filled(32, 2)).verify(token, now: now), isNull);
    });

    test('"alg": "none" bez podpisu jest odrzucany', () {
      final none = '${b64({'alg': 'none'})}.${b64({'sub': '1', 'exp': exp})}.';
      expect(signer.verify(none, now: now), isNull);
    });

    test('po terminie: null', () {
      final token = signer.sign({'sub': '7', 'exp': exp});
      final later = now.add(const Duration(minutes: 16));
      expect(signer.verify(token, now: later), isNull);
    });

    test('za krótki sekret to błąd', () {
      expect(() => JwtSigner(List.filled(16, 1)), throwsArgumentError);
    });
  });

  group('sesje', () {
    late Database db;
    late SessionService sessions;
    var clock = DateTime.utc(2026, 12, 3, 12);
    late int userId;

    setUp(() async {
      clock = DateTime.utc(2026, 12, 3, 12);
      db = testDatabase();
      sessions = testSessions(db, now: () => clock);
      await testAccounts(db).register(
        const Credentials(email: 'ala@example.com', password: 'hasło ali 123'),
      );
      userId = db.select('SELECT id FROM users').single['id'] as int;
    });

    test('token dostępu wygasa po 15 minutach', () {
      final tokens = sessions.start(userId, 'telefon');
      expect(sessions.authenticate(tokens.accessToken)?.userId, userId);
      clock = clock.add(const Duration(minutes: 16));
      expect(sessions.authenticate(tokens.accessToken), isNull);
    });

    test('odświeżenie daje nowe tokeny, stary refresh jest zużyty', () {
      final first = sessions.start(userId, 'telefon');
      final second = sessions.refresh(first.refreshToken)!;
      expect(second.refreshToken, isNot(first.refreshToken));
      expect(sessions.authenticate(second.accessToken), isNotNull);
    });

    test('ponowne użycie zużytego refresh tokenu kończy sesję', () {
      final first = sessions.start(userId, 'telefon');
      final second = sessions.refresh(first.refreshToken)!;
      // Złodziej (albo błąd klienta) używa starego tokenu odświeżania.
      expect(sessions.refresh(first.refreshToken), isNull);
      // Cała sesja jest unieważniona, także dla prawowitego właściciela.
      expect(sessions.refresh(second.refreshToken), isNull);
      expect(sessions.authenticate(second.accessToken), isNull);
    });

    test('wylogowanie działa od razu, nie po wygaśnięciu tokenu', () {
      final phone = sessions.start(userId, 'telefon');
      final laptop = sessions.start(userId, 'laptop');
      final user = sessions.authenticate(phone.accessToken)!;
      expect(sessions.revoke(userId, user.sessionId), isTrue);
      expect(sessions.authenticate(phone.accessToken), isNull);
      expect(sessions.authenticate(laptop.accessToken), isNotNull);
    });

    test('lista sesji oznacza bieżącą', () {
      final phone = sessions.start(userId, 'telefon');
      sessions.start(userId, 'laptop');
      final current = sessions.authenticate(phone.accessToken)!.sessionId;
      final list = sessions.list(userId, currentSessionId: current);
      expect(
        {for (final s in list) s.device: s.current},
        {'telefon': true, 'laptop': false},
      );
    });

    test('sesja wygasa po 30 dniach bez odświeżania', () {
      final tokens = sessions.start(userId, 'telefon');
      clock = clock.add(const Duration(days: 31));
      expect(sessions.refresh(tokens.refreshToken), isNull);
    });
  });
}
```

Testy przepływu przez API wysyłają prawdziwe żądania do handlera i sprawdzają to, czego nie widać z poziomu `SessionService`: statusy i nagłówki (`www-authenticate`, `retry-after`), ten sam komunikat dla złego e-maila i złego hasła, odrzucenie złego tokenu oraz to, że reset hasła wylogowuje wszystkie urządzenia:

```dart nocheck
// Plik: packages/taskboard_server/test/login_api_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:test/test.dart';

import 'accounts_test.dart' show tokenFrom;
import 'helpers.dart';

void main() {
  late MemoryMailer mailer;
  late Handler handler;

  /// Wysyła żądanie; zwraca odpowiedź i zdekodowaną treść.
  Future<(Response, Object?)> call(
    String method,
    String path, {
    Map<String, Object?>? body,
    String? token,
  }) async {
    final response = await handler(
      Request(
        method,
        Uri.parse('http://localhost$path'),
        headers: {
          if (body != null) 'content-type': 'application/json',
          if (token != null) 'authorization': 'Bearer $token',
        },
        body: body == null ? null : jsonEncode(body),
      ),
    );
    final text = await response.readAsString();
    return (response, text.isEmpty ? null : jsonDecode(text));
  }

  const ala = {'email': 'ala@example.com', 'password': 'hasło ali 123'};
  const wrong = {'email': 'ala@example.com', 'password': 'złe hasło 123'};

  Future<Map> login({String device = 'telefon'}) async {
    final (response, body) = await call(
      'POST',
      '/api/auth/login',
      body: {...ala, 'device': device},
    );
    expect(response.statusCode, 200);
    return body! as Map;
  }

  setUp(() async {
    mailer = MemoryMailer();
    handler = testHandler(mailer: mailer);
    await call('POST', '/api/auth/register', body: ala);
  });

  test('bez tokenu: 401 z www-authenticate', () async {
    final (response, _) = await call('GET', '/api/projects');
    expect(response.statusCode, 401);
    expect(response.headers['www-authenticate'], 'Bearer');
  });

  test('logowanie i dostęp z tokenem', () async {
    final tokens = await login();
    expect(tokens, containsPair('tokenType', 'Bearer'));
    expect(tokens, containsPair('expiresIn', 900));
    final (response, _) = await call(
      'GET',
      '/api/projects',
      token: tokens['accessToken'] as String,
    );
    expect(response.statusCode, 200);
  });

  test('zły e-mail i złe hasło: ten sam błąd', () async {
    final (a, aBody) = await call('POST', '/api/auth/login', body: wrong);
    final (b, bBody) = await call(
      'POST',
      '/api/auth/login',
      body: {...wrong, 'email': 'nikt@example.com'},
    );
    expect(a.statusCode, 401);
    expect(b.statusCode, 401);
    expect((aBody! as Map)['detail'], (bBody! as Map)['detail']);
  });

  test('za dużo prób: 429 z retry-after', () async {
    for (var i = 0; i < 5; i++) {
      await call('POST', '/api/auth/login', body: wrong);
    }
    final (response, _) = await call('POST', '/api/auth/login', body: ala);
    expect(response.statusCode, 429);
    expect(response.headers['retry-after'], '1');
  });

  test('zły token to 401, a nie żądanie anonimowe', () async {
    final (response, body) = await call('GET', '/api/info', token: 'śmieci');
    expect(response.statusCode, 401);
    expect((body! as Map)['detail'], 'Token jest nieprawidłowy albo wygasł');
  });

  test('odświeżenie, lista sesji i wylogowanie', () async {
    final phone = await login();
    await login(device: 'laptop');
    final (refreshed, newTokens) = await call(
      'POST',
      '/api/auth/refresh',
      body: {'refreshToken': phone['refreshToken']},
    );
    expect(refreshed.statusCode, 200);
    final access = (newTokens! as Map)['accessToken'] as String;

    final (_, list) = await call('GET', '/api/auth/sessions', token: access);
    expect(
      [for (final s in list! as List) (s as Map)['device']],
      ['telefon', 'laptop'],
    );

    final (logout, _) = await call('POST', '/api/auth/logout', token: access);
    expect(logout.statusCode, 204);
    final (after, _) = await call('GET', '/api/projects', token: access);
    expect(after.statusCode, 401);
  });

  test('reset hasła wylogowuje wszystkie urządzenia', () async {
    final tokens = await login();
    await call(
      'POST',
      '/api/auth/password-reset',
      body: {'email': 'ala@example.com'},
    );
    await call(
      'POST',
      '/api/auth/password-reset/confirm',
      body: {'token': tokenFrom(mailer), 'password': 'zupełnie nowe hasło'},
    );
    final (response, _) = await call(
      'GET',
      '/api/projects',
      token: tokens['accessToken'] as String,
    );
    expect(response.statusCode, 401);
  });
}
```

```
00:05 +131: All tests passed!
```

## 6. Klient, który odświeża sam

Aplikacja nie powinna wylogowywać użytkownika co 15 minut. Klient, który dostanie `401`, odświeża tokeny i ponawia żądanie. Brzmi prosto, ale jest tu pułapka. Gdy token wygaśnie, a aplikacja wyśle jednocześnie trzy żądania (typowy ekran: lista projektów, zadania, licznik powiadomień), wszystkie trzy dostaną `401` i każde zechce odświeżyć tokeny **tym samym** tokenem odświeżania. Pierwsze odświeżenie go zużyje, drugie zostanie uznane za kradzież i serwer zakończy sesję.

Sprawdziłem to: wyłączyłem w kliencie mechanizm opisany niżej i uruchomiłem test z trzema równoczesnymi żądaniami:

```
2026-12-03T18:35:37.518390  0:00:00.002170 GET     [401] /api/projects
2026-12-03T18:35:37.519359  0:00:00.001348 GET     [401] /api/projects
2026-12-03T18:35:37.519626  0:00:00.001201 GET     [401] /api/auth/sessions
Ponowne użycie tokenu odświeżania, sesja 1
2026-12-03T18:35:37.522098  0:00:00.003234 POST    [401] /api/auth/refresh
2026-12-03T18:35:37.522297  0:00:00.003269 POST    [401] /api/auth/refresh
```

Użytkownik zostaje wylogowany przez własną aplikację. Rozwiązaniem jest **jedno odświeżanie naraz**: pierwsze żądanie, które potrzebuje odświeżenia, zapisuje swój `Future` w polu `_refreshing`, a kolejne czekają na ten sam `Future`. Do tego żądanie, które wróciło z `401` już **po** odświeżeniu (inny token w magazynie niż ten, z którym wyszło), nie odświeża ponownie, tylko ponawia się z nowym tokenem.

Dla dwóch równoczesnych żądań wygląda to tak:

```mermaid
sequenceDiagram
    participant Z1 as Żądanie 1
    participant Z2 as Żądanie 2
    participant K as Odświeżanie w TaskboardApi
    participant S as Serwer
    Z1->>S: GET /projects, wygasły token
    Z2->>S: GET /auth/sessions, wygasły token
    S-->>Z1: 401
    S-->>Z2: 401
    Z1->>K: _refreshTokens
    Note over K: _refreshing puste,<br/>start odświeżania
    K->>S: POST /auth/refresh
    Z2->>K: _refreshTokens
    Note over K: _refreshing zajęte,<br/>ten sam Future
    S-->>K: nowa para tokenów
    K-->>Z1: true
    K-->>Z2: true
    Z1->>S: GET /projects, nowy token
    Z2->>S: GET /auth/sessions, nowy token
```

Zmiana w `TaskboardApi` jest duża, ale składa się z czterech niezależnych kawałków. Omówimy je po kolei, a pełny plik jest pod ostatnim z nich.

### Magazyn tokenów

Klient musi gdzieś trzymać parę tokenów. `TokenStore` to interfejs: w pamięci domyślnie (`MemoryTokenStore`), w pliku w CLI, a we Flutterze w bezpiecznym magazynie systemu. Metody są asynchroniczne, bo zapis do pliku czy magazynu systemowego jest asynchroniczny. Klient dostaje magazyn w konstruktorze i ma nowe pole `_refreshing` na trwające odświeżanie.

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
+/// Gdzie klient trzyma tokeny: w pamięci, w pliku (CLI), w bezpiecznym
+/// magazynie systemu (aplikacja Flutter, moduł 9.2).
+abstract interface class TokenStore {
+  Future<TokenPair?> read();
+  Future<void> write(TokenPair? tokens);
+}
+
+class MemoryTokenStore implements TokenStore {
+  TokenPair? _tokens;
+
+  @override
+  Future<TokenPair?> read() async => _tokens;
+
+  @override
+  Future<void> write(TokenPair? tokens) async => _tokens = tokens;
+}
+
 /// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
 /// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
+///
+/// Dokłada token dostępu do żądań, a po `401` raz odświeża tokeny
+/// i ponawia żądanie.
 class TaskboardApi {
   final Uri baseUrl;
   final http.Client _http;
+  final TokenStore tokens;
 
-  TaskboardApi(this.baseUrl, {http.Client? client})
-    : _http = client ?? http.Client();
+  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
+  /// samym czasie dostały `401`.
+  Future<bool>? _refreshing;
 
+  TaskboardApi(this.baseUrl, {http.Client? client, TokenStore? tokens})
+    : _http = client ?? http.Client(),
+      tokens = tokens ?? MemoryTokenStore();
+
   void close() => _http.close();
```

### Metody logowania i sesji

Każdemu nowemu endpointowi odpowiada metoda. `login` zapisuje otrzymaną parę w magazynie, więc kolejne żądania od razu mają token. `logout` czyści tokeny w bloku `finally`: nawet gdy serwer jest nieosiągalny, urządzenie przestaje być zalogowane lokalnie.

```diff
+  Future<void> login(LoginRequest request) async => tokens.write(
+    TokenPair.fromJson(
+      await _send('POST', '$apiPrefix/auth/login', request.toJson())
+          as Map<String, Object?>,
+    ),
+  );
+
+  /// Wylogowuje bieżące urządzenie. Tokeny znikają lokalnie nawet wtedy,
+  /// gdy serwer jest nieosiągalny.
+  Future<void> logout() async {
+    try {
+      await _send('POST', '$apiPrefix/auth/logout');
+    } finally {
+      await tokens.write(null);
+    }
+  }
+
+  Future<void> logoutEverywhere() async {
+    await _send('POST', '$apiPrefix/auth/logout-all');
+    await tokens.write(null);
+  }
+
+  Future<List<SessionInfo>> listSessions() async => [
+    for (final s in await _send('GET', '$apiPrefix/auth/sessions') as List)
+      SessionInfo.fromJson(s as Map<String, Object?>),
+  ];
+
+  Future<void> revokeSession(int id) =>
+      _send('DELETE', '$apiPrefix/auth/sessions/$id');
+
   Future<List<Project>> listProjects() async => [
```

### Żądanie jako funkcja

Żądania budujemy funkcją (`build`), bo wysłanego `BaseRequest` nie da się wysłać drugi raz, a po odświeżeniu trzeba je ponowić. Dotyczy to obu miejsc, które tworzą żądania: `_send` (JSON) i `uploadAttachment` (multipart). `_sendRequest` przyjmuje teraz funkcję zamiast gotowego żądania.

```diff
@@ uploadAttachment(...) @@
   ) async {
-    final request =
+    http.BaseRequest build() =>
         http.MultipartRequest(
@@ … @@
     return Attachment.fromJson(
-      await _sendRequest(request) as Map<String, Object?>,
+      await _sendRequest(build) as Map<String, Object?>,
     );
@@ _send(...) @@
   Future<Object?> _send(String method, String path, [Object? body]) {
-    final request = http.Request(method, baseUrl.resolve(path));
-    if (body != null) {
-      request.headers['content-type'] = 'application/json; charset=utf-8';
-      request.body = jsonEncode(body);
+    http.BaseRequest build() {
+      final request = http.Request(method, baseUrl.resolve(path));
+      if (body != null) {
+        request.headers['content-type'] = 'application/json; charset=utf-8';
+        request.body = jsonEncode(body);
+      }
+      return request;
     }
-    return _sendRequest(request);
+
+    return _sendRequest(build);
   }
```

### Wysyłanie z odświeżaniem

Tu jest sedno. `_sendRequest` zapamiętuje, z którymi tokenami (`used`) wysłał żądanie. Wysyłkę z nagłówkami robi nowa metoda `_sendOnce`. Po `401` są dwie możliwości: tokeny w magazynie są już inne niż `used` (ktoś odświeżył w międzyczasie), więc wystarczy ponowić żądanie, albo trzeba odświeżyć samemu przez `_refreshTokens`. Żądanie ponawiamy najwyżej raz.

```diff
-  Future<Object?> _sendRequest(http.BaseRequest request) async {
-    request.headers['accept'] = 'application/json';
-    final response = await http.Response.fromStream(await _http.send(request));
+  /// [build] tworzy żądanie od nowa: wysłanego `BaseRequest` nie da się
+  /// wysłać drugi raz, a po odświeżeniu tokenów ponawiamy żądanie.
+  Future<Object?> _sendRequest(http.BaseRequest Function() build) async {
+    final used = await tokens.read();
+    final first = build();
+    // 401 z logowania czy odświeżania to ostateczna odpowiedź.
+    final retryable = !{
+      '$apiPrefix/auth/login',
+      '$apiPrefix/auth/refresh',
+    }.contains(first.url.path);
+    var response = await _sendOnce(first, used);
+    if (response.statusCode == 401 && used != null && retryable) {
+      final current = await tokens.read();
+      // Ktoś już odświeżył tokeny, gdy to żądanie było w drodze: wystarczy
+      // ponowić je z nowym tokenem. Inaczej odświeżamy sami (raz).
+      final refreshed =
+          current != null && current.accessToken != used.accessToken ||
+          await _refreshTokens();
+      if (refreshed) response = await _sendOnce(build(), await tokens.read());
+    }
     final text = utf8.decode(response.bodyBytes);
@@ … @@
+  Future<http.Response> _sendOnce(
+    http.BaseRequest request,
+    TokenPair? tokens,
+  ) async {
+    request.headers['accept'] = 'application/json';
+    if (tokens != null) {
+      request.headers['authorization'] = 'Bearer ${tokens.accessToken}';
+    }
+    return http.Response.fromStream(await _http.send(request));
+  }
+
+  /// Jedno odświeżanie naraz: równoczesne wywołania dostają ten sam
+  /// `Future`. Dwa odświeżenia tym samym tokenem serwer uznałby za
+  /// kradzież tokenu i zakończyłby sesję.
+  Future<bool> _refreshTokens() =>
+      _refreshing ??= _refresh().whenComplete(() => _refreshing = null);
+
+  Future<bool> _refresh() async {
+    final current = await tokens.read();
+    if (current == null) return false;
+    final request = http.Request(
+      'POST',
+      baseUrl.resolve('$apiPrefix/auth/refresh'),
+    );
+    request.headers['content-type'] = 'application/json; charset=utf-8';
+    request.body = jsonEncode(RefreshRequest(current.refreshToken).toJson());
+    final response = await _sendOnce(request, null);
+    if (response.statusCode != 200) {
+      await tokens.write(null); // sesja się skończyła: trzeba się zalogować
+      return false;
+    }
+    await tokens.write(
+      TokenPair.fromJson(jsonDecode(response.body) as Map<String, Object?>),
+    );
+    return true;
+  }
+
   Problem _problemFrom(http.Response response, String text) {
```

Kilka szczegółów:

- **`retryable`**: `401` z logowania (złe hasło) albo z odświeżania (koniec sesji) to odpowiedź ostateczna. Odświeżanie tokenów nic by tu nie zmieniło.
- **`refreshed`**: `&&` wiąże mocniej niż `||`, a `||` jest leniwe. Gdy tokeny już się zmieniły, `_refreshTokens()` w ogóle się nie wykona.
- **`_refreshTokens`**: `??=` przypisuje i zwraca nowy `Future` tylko wtedy, gdy pole jest puste. W przeciwnym razie zwraca trwający. `whenComplete` czyści pole po zakończeniu, więc następne wygaśnięcie tokenu, za 15 minut, uruchomi nowe odświeżanie.
- **`_refresh`** wysyła żądanie przez `_sendOnce`, a nie `_send`, żeby nie wpaść z powrotem w logikę ponawiania. Nieudane odświeżenie czyści magazyn: aplikacja wie wtedy, że trzeba pokazać ekran logowania.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (291 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
import '../auth.dart';
import '../models/attachment.dart';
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

  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
  /// samym czasie dostały `401`.
  Future<bool>? _refreshing;

  TaskboardApi(this.baseUrl, {http.Client? client, TokenStore? tokens})
    : _http = client ?? http.Client(),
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

  Future<Project> createProject(NewProject input) async => Project.fromJson(
    await _send('POST', '$apiPrefix/projects', input.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteProject(int id) =>
      _send('DELETE', '$apiPrefix/projects/$id');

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

  Future<Task> createTask(int projectId, NewTask input) async => Task.fromJson(
    await _send('POST', '$apiPrefix/projects/$projectId/tasks', input.toJson())
        as Map<String, Object?>,
  );

  Future<Task> updateTask(int id, TaskPatch patch) async => Task.fromJson(
    await _send('PATCH', '$apiPrefix/tasks/$id', patch.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');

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
  Future<Object?> _send(String method, String path, [Object? body]) {
    http.BaseRequest build() {
      final request = http.Request(method, baseUrl.resolve(path));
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
      '$apiPrefix/auth/refresh',
    }.contains(first.url.path);
    var response = await _sendOnce(first, used);
    if (response.statusCode == 401 && used != null && retryable) {
      final current = await tokens.read();
      // Ktoś już odświeżył tokeny, gdy to żądanie było w drodze: wystarczy
      // ponowić je z nowym tokenem. Inaczej odświeżamy sami (raz).
      final refreshed =
          current != null && current.accessToken != used.accessToken ||
          await _refreshTokens();
      if (refreshed) response = await _sendOnce(build(), await tokens.read());
    }
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
  }

  Future<http.Response> _sendOnce(
    http.BaseRequest request,
    TokenPair? tokens,
  ) async {
    request.headers['accept'] = 'application/json';
    if (tokens != null) {
      request.headers['authorization'] = 'Bearer ${tokens.accessToken}';
    }
    return http.Response.fromStream(await _http.send(request));
  }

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

Test klienta łączy prawdziwy `TaskboardApi` z handlerem serwera przez `MockClient` z `package:http/testing.dart` i zapisuje ścieżki wszystkich żądań w liście `paths`. Najważniejszy jest pierwszy test: po przesunięciu zegara o 16 minut trzy równoczesne żądania muszą się zakończyć sukcesem, a do `/api/auth/refresh` może trafić tylko jedno. Dwa pozostałe sprawdzają, że po zakończonej albo wygasłej sesji klient zgłasza błąd i czyści tokeny.

```dart nocheck
// Plik: packages/taskboard_server/test/client_auth_test.dart
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

void main() {
  late TaskboardApi api;
  late List<String> paths; // ścieżki żądań, które dotarły do serwera
  var clock = DateTime.utc(2026, 12, 3, 12);

  setUp(() async {
    clock = DateTime.utc(2026, 12, 3, 12);
    final db = testDatabase();
    final server = clientFor(
      testHandler(
        db: db,
        sessions: testSessions(db, now: () => clock),
      ),
    );
    paths = [];
    api = TaskboardApi(
      Uri.parse('http://localhost'),
      client: MockClient((request) async {
        paths.add(request.url.path);
        // Kopia: sfinalizowanego żądania nie da się wysłać drugi raz.
        final copy = http.Request(request.method, request.url)
          ..headers.addAll(request.headers)
          ..bodyBytes = request.bodyBytes;
        return http.Response.fromStream(await server.send(copy));
      }),
    );
    await api.register(
      const Credentials(email: 'ala@example.com', password: 'hasło ali 123'),
    );
    await api.login(
      const LoginRequest(
        Credentials(email: 'ala@example.com', password: 'hasło ali 123'),
        device: 'test',
      ),
    );
    paths.clear();
  });

  test('po wygaśnięciu tokenu: jedno odświeżenie dla wielu żądań', () async {
    clock = clock.add(const Duration(minutes: 16));
    final results = await Future.wait([
      api.listProjects(),
      api.listProjects(),
      api.listSessions(),
    ]);
    expect(results, hasLength(3));
    expect(paths.where((p) => p == '/api/auth/refresh'), hasLength(1));
  });

  test('zakończona sesja: 401 i wyczyszczone tokeny', () async {
    await api.logoutEverywhere();
    await expectLater(
      api.listProjects(),
      throwsA(isA<ApiException>().having((e) => e.status, 'status', 401)),
    );
    expect(await api.tokens.read(), isNull);
  });

  test('wygasła sesja: odświeżenie się nie udaje, tokeny znikają', () async {
    clock = clock.add(const Duration(days: 31));
    await expectLater(api.listProjects(), throwsA(isA<ApiException>()));
    expect(await api.tokens.read(), isNull);
  });
}
```

**We Flutterze:** tokeny trzymaj w `flutter_secure_storage` (Keychain na iOS, Keystore na Androidzie), a nie w `SharedPreferences`, które są zwykłym plikiem. `TokenStore` w aplikacji to kilka linii opakowujących ten pakiet. Gdy `tokens.read()` zwróci `null` po nieudanym odświeżeniu, aplikacja przechodzi na ekran logowania.

### CLI

Klient wiersza poleceń kończy pracę po każdym poleceniu, więc tokeny muszą przetrwać między uruchomieniami. `FileTokenStore` implementuje `TokenStore` na pliku JSON: domyślnie `~/.taskboard_session.json`, a przy ustawionej zmiennej `TASKBOARD_SESSION` pod wskazaną ścieżką. Zapis `null` usuwa plik. Po każdym zapisie plik dostaje uprawnienia `600`, tak jak plik z sekretem serwera. Plik leży w `lib/src`, a nie w pakiecie wspólnym, bo używa `dart:io`, którego nie ma w przeglądarce.

```dart nocheck
// Plik: packages/taskboard_client/lib/src/file_token_store.dart
import 'dart:convert';
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

/// Tokeny klienta CLI w pliku JSON, czytelnym tylko dla właściciela.
class FileTokenStore implements TokenStore {
  final File _file;

  FileTokenStore(String path) : _file = File(path);

  /// `TASKBOARD_SESSION` albo `~/.taskboard_session.json`.
  factory FileTokenStore.standard() {
    final env = Platform.environment;
    final home = env['HOME'] ?? env['USERPROFILE'] ?? '.';
    return FileTokenStore(
      env['TASKBOARD_SESSION'] ?? '$home/.taskboard_session.json',
    );
  }

  @override
  Future<TokenPair?> read() async {
    if (!await _file.exists()) return null;
    return TokenPair.fromJson(
      jsonDecode(await _file.readAsString()) as Map<String, Object?>,
    );
  }

  @override
  Future<void> write(TokenPair? tokens) async {
    if (tokens == null) {
      if (await _file.exists()) await _file.delete();
      return;
    }
    await _file.writeAsString(jsonEncode(tokens.toJson()));
    if (!Platform.isWindows) await Process.run('chmod', ['600', _file.path]);
  }
}
```

CLI dostaje pięć poleceń (`login`, `logout`, `logout-all`, `sessions`, `session-rm`) i opcję `--device`. Domyślna nazwa urządzenia zawiera nazwę komputera, żeby na liście sesji dało się odróżnić dwa laptopy. Hasło do logowania, jak przy rejestracji, pochodzi ze standardowego wejścia (`readPassword`):

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
 import 'package:http/io_client.dart';
+import 'package:taskboard_client/src/file_token_store.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
@@ … @@
   reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
+  login <e-mail> [--device=nazwa]
+                               zaloguj (hasło ze standardowego wejścia)
+  logout | logout-all          wyloguj to urządzenie | wszystkie
+  sessions                     zalogowane urządzenia
+  session-rm <sesja>           wyloguj wskazane urządzenie
   info                         wersja API i czas serwera
@@ … @@
-    ..addOption('version');
+    ..addOption('version')
+    ..addOption('device', defaultsTo: 'CLI (${Platform.localHostname})');
@@ … @@
     client: httpClient(args.option('ca')),
+    tokens: FileTokenStore.standard(),
   );
@@ run(...) @@
       print('Hasło zmienione');
+    case ['login', final email]:
+      final password = readPassword('Hasło: ');
+      await api.login(
+        LoginRequest(
+          Credentials(email: email, password: password),
+          device: args.option('device')!,
+        ),
+      );
+      print('Zalogowano jako ${normalizeEmail(email)}');
+    case ['logout']:
+      await api.logout();
+      print('Wylogowano');
+    case ['logout-all']:
+      await api.logoutEverywhere();
+      print('Wylogowano ze wszystkich urządzeń');
+    case ['sessions']:
+      for (final s in await api.listSessions()) {
+        final mark = s.current ? '*' : ' ';
+        print(
+          '$mark ${s.id}\t${s.device}\tostatnio: ${dateToJson(s.lastUsedAt)}',
+        );
+      }
+    case ['session-rm', final id]:
+      await api.revokeSession(int.parse(id));
+      print('Wylogowano sesję $id');
     case ['projects']:
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (232 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';
import 'package:taskboard_client/src/file_token_store.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt] <polecenie>

  health                       stan serwera
  register <e-mail>            załóż konto (hasło ze standardowego wejścia)
  verify-email <token>         potwierdź adres e-mail
  reset-request <e-mail>       poproś o link do resetu hasła
  reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
  login <e-mail> [--device=nazwa]
                               zaloguj (hasło ze standardowego wejścia)
  logout | logout-all          wyloguj to urządzenie | wszystkie
  sessions                     zalogowane urządzenia
  session-rm <sesja>           wyloguj wskazane urządzenie
  info                         wersja API i czas serwera
  projects                     lista projektów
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
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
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

## 7. Sprawdzenie

```bash
dart run taskboard_server:server
```

```
Migracje schematu: 1, 2, 3, 4
Serwer nasłuchuje na http://127.0.0.1:8080
```

W katalogu `data` pojawia się `token.secret`.

```bash
curl -i localhost:8080/api/projects
```

```
HTTP/1.1 401 Unauthorized
content-length: 137
content-type: application/problem+json; charset=utf-8
www-authenticate: Bearer
...

{"type":"about:blank","title":"Unauthorized","status":401,"detail":"Wymagane zalogowanie","requestId":"73505f109c2821b9a02e08b7021a0da7"}
```

```bash
echo 'długie hasło ali' | dart run taskboard_client register ala@example.com
echo 'długie hasło ali' | dart run taskboard_client login ala@example.com --device=laptop
dart run taskboard_client project-add 'Zakupy Ali'
dart run taskboard_client projects
```

```
Sprawdź skrzynkę e-mail, żeby dokończyć rejestrację.
Zalogowano jako ala@example.com
Utworzono projekt 1: Zakupy Ali
1	Zakupy Ali
```

Tokeny CLI leżą w `~/.taskboard_session.json` z uprawnieniami `rw-------`. Po drugim logowaniu (np. przez `curl` z `"device": "telefon"`):

```bash
dart run taskboard_client sessions
```

```
  2	telefon	ostatnio: 2026-12-03T17:36:42.674125Z
* 1	laptop	ostatnio: 2026-12-03T17:36:42.050937Z
```

Zmieniony token, wylogowanie i limit prób:

```bash
curl -H "authorization: Bearer ${TOKEN}x" localhost:8080/api/projects
dart run taskboard_client logout
dart run taskboard_client projects
```

```
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"Token jest nieprawidłowy albo wygasł","requestId":"1b425c8ff80e504045ece8d7a203f79c"}
Wylogowano
Błąd API: 401 Unauthorized
Wymagane zalogowanie
(id żądania: e431aa235a69d69499a42a9a4f773927)
```

Sześć prób ze złym hasłem i próba z dobrym:

```
401 401 401 401 401 429
HTTP/1.1 429 Status 429
retry-after: 1
{"type":"about:blank","title":"Too Many Requests","status":429,"detail":"Za dużo nieudanych prób logowania","requestId":"6be2ea7a63b1931061324242100c9d5b"}
```

### Czego jeszcze brakuje

Olek zakłada własne konto, loguje się i wyświetla projekty:

```bash
dart run taskboard_client projects   # jako olek@example.com
```

```
1	Zakupy Ali
```

Olek widzi projekt Ali, a mógłby go też zmienić albo usunąć. Serwer wie, **kim** jest użytkownik (uwierzytelnianie), ale jeszcze nie sprawdza, **do czego** ma dostęp (autoryzacja). To temat modułu 4.5.

---

## Ściągawka

| Element | Rozwiązanie | Na co uważać |
|---------|-------------|--------------|
| Token dostępu | JWT HS256, ważny 15 minut, w `Authorization: Bearer ...` | JWT jest **podpisany**, nie zaszyfrowany: każdy odczyta jego treść. |
| Weryfikacja JWT | tylko HS256, podpis w stałym czasie, `exp` | Algorytm z nagłówka tokenu nie może decydować o weryfikacji (`alg: none`). |
| Token odświeżania | 32 losowe bajty, w bazie skrót, jednorazowy | Każde odświeżenie daje **nowy** token odświeżania (rotacja). |
| Kradzież | ponowne użycie zużytego tokenu odświeżania kończy całą sesję | Klient nie może odświeżać dwa razy równolegle. |
| Wylogowanie | sesja w bazie z flagą `revoked`; sprawdzana przy każdym żądaniu | Czysto bezstanowy JWT działałby do wygaśnięcia mimo wylogowania. |
| Ochrona tras | publiczne wprost, reszta za `requireUser()` (domyślnie zamknięte) | Zapomniany `if (user == null)` w jednym handlerze to dziura. |
| Błędy | `401` + `www-authenticate: Bearer`, `429` + `retry-after` | Ten sam komunikat dla złego e-maila i złego hasła. |
| Sekret | `TOKEN_SECRET` albo plik `<DATA_DIR>/token.secret` | Losowy sekret przy każdym starcie wylogowuje wszystkich po restarcie. |
| Klient | automatyczne odświeżenie po `401`, jedno naraz | Dwa równoległe odświeżenia = wykryta „kradzież” = wylogowanie. |

---

## Podsumowanie

- Aplikacje i API używają tokenów w `Authorization: Bearer`, a nie ciasteczek.
- Krótki token dostępu (JWT, 15 minut) i długi, rotowany token odświeżania (losowy, w bazie jako skrót).
- JWT jest podpisany, nie zaszyfrowany. Weryfikacja akceptuje tylko oczekiwany algorytm, porównuje podpis w stałym czasie i sprawdza `exp`.
- Ponowne użycie zużytego tokenu odświeżania kończy całą sesję. Sprawdzanie sesji przy każdym żądaniu daje natychmiastowe wylogowanie.
- Trasy chronione domyślnie: publiczne wymienione wprost, reszta za `requireUser()`. Zły token to `401`, a nie żądanie anonimowe.
- Klient odświeża tokeny sam, ale tylko jednym żądaniem naraz. Inaczej sam wywoła wykrywanie kradzieży.

---

## Ćwiczenia

### Ćwiczenie 1: Co jest w tokenie? (Przewidź wynik)

Atakujący ma token dostępu Ali (przechwycony np. z logów źle skonfigurowanego proxy). Które z tych działań mu się uda?

1. Odczytanie identyfikatora użytkownika i sesji z tokenu.
2. Zmiana `"sub": "1"` na `"sub": "2"` i użycie tokenu jako Olek.
3. Wydłużenie `exp` o tydzień.
4. Wysłanie tokenu z nagłówkiem `{"alg": "none"}` i bez podpisu.
5. Korzystanie z API jako Ala przez 10 minut.
6. Korzystanie z API jako Ala po tym, jak Ala wylogowała się ze wszystkich urządzeń.

<details><summary>Odpowiedź</summary>

1. **Tak**: dane JWT są tylko zakodowane w Base64url.
2. **Nie**: zmiana danych unieważnia podpis, a bez sekretu nie da się podpisać na nowo.
3. **Nie**: z tego samego powodu.
4. **Nie**: weryfikacja akceptuje tylko HS256.
5. **Tak**, do wygaśnięcia tokenu (najwyżej 15 minut). To cena tokenów dostępu, którą ogranicza ich krótki czas życia.
6. **Nie**: `authenticate` sprawdza sesję w bazie, a ta jest unieważniona. Przy czysto bezstanowym JWT odpowiedź brzmiałaby „tak, do wygaśnięcia”.

</details>

### Ćwiczenie 2: Prosty interceptor (Znajdź błąd)

Klient w aplikacji odświeża tokeny tak:

```dart nocheck
Future<http.Response> send(http.Request Function() build) async {
  var response = await _withToken(build());
  if (response.statusCode == 401) {
    final tokens = await store.read();
    final refreshed = await _http.post(
      baseUrl.resolve('/api/auth/refresh'),
      body: jsonEncode({'refreshToken': tokens!.refreshToken}),
      headers: {'content-type': 'application/json'},
    );
    if (refreshed.statusCode == 200) {
      await store.write(TokenPair.fromJson(jsonDecode(refreshed.body)));
      response = await _withToken(build());
    }
  }
  return response;
}
```

W testach działa. Po wdrożeniu użytkownicy skarżą się, że aplikacja „sama się wylogowuje”, najczęściej przy otwieraniu ekranu głównego po dłuższej przerwie. Co się dzieje? Wskaż też drugi, mniejszy problem.

<details><summary>Odpowiedź</summary>

Ekran główny wysyła kilka żądań naraz. Po przerwie token dostępu wygasł, więc wszystkie dostają `401` i każde odświeża tokeny tym samym tokenem odświeżania. Serwer widzi ponowne użycie zużytego tokenu i kończy sesję (log w sekcji 6). Testy wysyłały żądania po kolei, więc problem się nie ujawniał. Rozwiązanie: wspólny `Future` odświeżania i sprawdzenie, czy tokeny nie zmieniły się w międzyczasie, jak w `TaskboardApi`.

Drugi problem: przy nieudanym odświeżeniu (`401` z `/auth/refresh`) klient zostawia stare tokeny w magazynie, więc każde kolejne żądanie znów spróbuje odświeżyć martwą sesję. Powinien je wyczyścić i przejść do logowania. Do tego `tokens!` wywróci się, gdy tokenów w ogóle nie było.

</details>

### Ćwiczenie 3: Sprzątanie sesji (Zadanie)

Tabele `sessions` i `refresh_tokens` rosną: każde logowanie to nowa sesja, a każde odświeżenie to nowy wiersz tokenu. Napisz zapytanie sprzątające, które usuwa sesje wygasłe i unieważnione (razem z ich tokenami). Czy można usuwać także zużyte tokeny odświeżania **aktywnych** sesji? Sprawdź zapytanie testem: sesja aktywna i odświeżana codziennie przez 40 dni, sesja porzucona po pierwszym dniu i sesja wylogowana.

<details><summary>Rozwiązanie</summary>

```dart nocheck
db.execute(
  'DELETE FROM sessions WHERE expires_at < ? OR revoked = 1',
  [dateToJson(now)],
);
```

Tokeny usuniętych sesji znikają kaskadowo (`ON DELETE CASCADE`). W moim teście z trzech sesji i 43 tokenów zostały 1 sesja i 41 tokenów: aktywna sesja z historią codziennych odświeżeń. Aktywna sesja nadal się odświeża, a porzucona już nie.

Zużytych tokenów aktywnej sesji **nie** należy usuwać pochopnie, bo to dzięki nim serwer rozpoznaje ponowne użycie. Usunięty zużyty token przy próbie użycia dałby tylko „nieznany token” (`401` bez końca sesji), więc złodziej straciłby dostęp, ale prawowity użytkownik nie dowiedziałby się o kradzieży. Kompromis to przechowywanie zużytych tokenów np. przez 30 dni (potrzebna kolumna z datą użycia). Zapytanie sprzątające uruchamiane raz dziennie to zadanie w tle (moduł 8.3).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Hasła i konta](02-hasla-konta.md) · **Następny moduł:** [Logowanie przez zewnętrznego dostawcę (OIDC)](04-oidc.md) · [Spis treści](../README.md)
