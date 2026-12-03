---
id: "4.2"
title: "Hasła i konta"
difficulty: "advanced"
section: "04-security"
prerequisites:
  - "TLS: szyfrowanie transportu"
  - "Repozytorium i transakcje"
---

# 4.2 Hasła i konta

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [TLS](01-tls.md), [Repozytorium i transakcje](../03-sqlite/03-repozytorium.md)
- **Cele nauki:**
  1. Przechowywać hasła tak, żeby wyciek bazy nie oznaczał wycieku haseł: Argon2id, sól, format PHC
  2. Zaprojektować rejestrację, weryfikację e-maila i reset hasła na jednorazowych, przeterminowanych tokenach
  3. Nie zdradzać, czy dany adres e-mail ma konto, ani treścią odpowiedzi, ani czasem
  4. Ograniczać próby zgadywania haseł, rosnącym opóźnieniem na konto i na klienta
  5. Wysyłać e-maile przez interfejs, z adapterem do pliku na czas pracy lokalnej

---

## 1. Jak (nie) przechowywać haseł

Prędzej czy później baza może wyciec: przez kopię zapasową na złym dysku, błąd w zapytaniu, przejęty serwer. Pytanie brzmi, co wtedy zyska atakujący. Ludzie używają tych samych haseł w wielu serwisach, więc wyciek haseł z tablicy zadań to też włamania do ich poczty i banku.

| Sposób | Co dostaje atakujący po wycieku |
|--------|---------------------------------|
| jawny tekst | wszystkie hasła, od razu |
| szyfrowanie | wszystkie hasła, gdy zdobędzie też klucz (zwykle leży na tym samym serwerze) |
| SHA-256 | większość haseł: karta graficzna liczy miliardy skrótów na sekundę, a wiele popularnych haseł jest już w gotowych tablicach |
| SHA-256 z solą | to samo, tylko każde konto osobno. Przy miliardach prób na sekundę słabe hasła i tak padają |
| **Argon2id z solą** | kilka prób na sekundę na rdzeń; każda wymaga 19 MiB pamięci, co utrudnia masowe łamanie na kartach graficznych |

**Haszowanie** to funkcja jednokierunkowa: ze skrótu nie da się odtworzyć hasła, można tylko zgadywać. Funkcje do haseł (Argon2id, scrypt, bcrypt, PBKDF2) są **celowo wolne** i, w przypadku Argon2id, pamięciożerne. Dla serwera, który sprawdza jedno hasło przy logowaniu, 100 ms nie ma znaczenia. Dla atakującego, który chce sprawdzić miliardy kandydatów, ma ogromne.

**Sól** to losowe bajty zapisane razem ze skrótem. Dwa identyczne hasła mają różne skróty, więc nie da się łamać wszystkich kont naraz ani użyć gotowych tablic.

### Co zbudujemy

Tablica zadań dostaje konta użytkowników: wszystko, co dzieje się przed pierwszym logowaniem. Samo logowanie, czyli wymiana hasła na token dostępu, to moduł 4.3. Po kolei:

1. **Hasła** (sekcja 1): `PasswordHasher` z Argon2id po stronie serwera i reguły hasła oraz adresu e-mail we wspólnym pakiecie, żeby aplikacja mogła sprawdzić formularz przed wysłaniem.
2. **Tabele** (sekcja 2): trzeci krok migracji dodaje `users` i `account_tokens` na jednorazowe tokeny z e-maili.
3. **Logika kont** (sekcja 3): `AccountService` z rejestracją, weryfikacją adresu, resetem hasła i sprawdzaniem hasła, a do tego `LoginThrottle`, który spowalnia zgadywanie haseł.
4. **E-maile** (sekcja 4): interfejs `Mailer` i `FileMailer`, który zamiast wysyłać, zapisuje wiadomości do plików.
5. **Endpointy** (sekcja 5): cztery trasy pod `/api/auth/`, podłączenie ich w `buildHandler`, nowa zmienna `PUBLIC_URL` i testy.
6. **Klient** (sekcja 6): nowe metody `TaskboardApi` i polecenia CLI, którymi przejdziemy całą ścieżkę od rejestracji do resetu hasła.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

### Argon2id w Darcie

`package:cryptography` ma Argon2id i PBKDF2 napisane w czystym Darcie. Zmierzyłem oba na swoim komputerze z parametrami zalecanymi przez OWASP:

| Algorytm | Parametry | Czas |
|----------|-----------|------|
| Argon2id | 19 MiB pamięci, 2 iteracje, 1 wątek | ok. 100 ms |
| PBKDF2-HMAC-SHA256 | 600 000 iteracji | ok. 1 900 ms |

Argon2id jest i bezpieczniejszy, i szybszy w tej implementacji. Wybór jest prosty:

```bash
cd packages/taskboard_server && dart pub add cryptography && cd ../..
```

Cała obsługa haseł mieści się w jednym pliku serwera. Reszta kodu zna tylko klasę `PasswordHasher` z trzema metodami:

- **`hash`** losuje 16 bajtów soli, liczy skrót i zwraca jeden napis z algorytmem, parametrami, solą i skrótem,
- **`verify`** odczytuje z takiego napisu parametry i sól, liczy skrót podanego hasła tymi samymi parametrami i porównuje wynik,
- **`needsRehash`** mówi, czy zapisany skrót powstał ze słabszymi parametrami niż obecne.

Parametry Argon2id trzyma `Argon2Params`. Funkcje prywatne na dole pliku robią właściwą pracę: `_derive` liczy skrót w osobnym isolacie, `_parse` rozbiera zapisany napis, a `_constantTimeEquals` porównuje bajty. Dlaczego tak, wyjaśniamy pod kodem.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/passwords.dart
import 'dart:convert';
import 'dart:isolate';
import 'dart:math';

import 'package:cryptography/cryptography.dart';

/// Parametry Argon2id. Domyślne to minimum zalecane przez OWASP:
/// 19 MiB pamięci, 2 iteracje, 1 wątek.
final class Argon2Params {
  final int memoryKib;
  final int iterations;
  final int parallelism;

  const Argon2Params({
    this.memoryKib = 19456,
    this.iterations = 2,
    this.parallelism = 1,
  });

  /// Tanie parametry TYLKO do testów.
  static const forTests = Argon2Params(memoryKib: 64, iterations: 1);
}

/// Haszuje hasła algorytmem Argon2id w formacie PHC:
/// `$argon2id$v=19$m=19456,t=2,p=1$<sól>$<skrót>`.
///
/// Parametry są zapisane razem ze skrótem, więc można je później
/// zaostrzyć bez psucia istniejących haseł ([needsRehash]).
class PasswordHasher {
  final Argon2Params params;
  final _random = Random.secure();

  PasswordHasher([this.params = const Argon2Params()]);

  Future<String> hash(String password) async {
    final salt = List<int>.generate(16, (_) => _random.nextInt(256));
    final hash = await _derive(password, salt, params);
    return '\$argon2id\$v=19\$m=${params.memoryKib},t=${params.iterations},'
        'p=${params.parallelism}\$${_b64(salt)}\$${_b64(hash)}';
  }

  /// Sprawdza hasło. Niepoprawny format to `false`, nie wyjątek.
  Future<bool> verify(String password, String encoded) async {
    final parsed = _parse(encoded);
    if (parsed == null) return false;
    final (params, salt, expected) = parsed;
    final actual = await _derive(password, salt, params);
    return _constantTimeEquals(actual, expected);
  }

  /// Czy skrót powstał ze słabszymi parametrami niż obecne.
  bool needsRehash(String encoded) => switch (_parse(encoded)) {
    (final p, _, _) =>
      p.memoryKib < params.memoryKib || p.iterations < params.iterations,
    null => true,
  };
}

/// Argon2id to około 100 ms pracy procesora: w osobnym isolacie, żeby nie
/// blokować serwera (moduł 0.1).
Future<List<int>> _derive(String password, List<int> salt, Argon2Params p) =>
    Isolate.run(() async {
      final algorithm = Argon2id(
        memory: p.memoryKib,
        iterations: p.iterations,
        parallelism: p.parallelism,
        hashLength: 32,
      );
      final key = await algorithm.deriveKey(
        secretKey: SecretKey(utf8.encode(password)),
        nonce: salt,
      );
      return key.extractBytes();
    });

(Argon2Params, List<int>, List<int>)? _parse(String encoded) {
  final match = RegExp(
    r'^\$argon2id\$v=19\$m=(\d+),t=(\d+),p=(\d+)\$([A-Za-z0-9+/]+)\$([A-Za-z0-9+/]+)$',
  ).firstMatch(encoded);
  if (match == null) return null;
  return (
    Argon2Params(
      memoryKib: int.parse(match[1]!),
      iterations: int.parse(match[2]!),
      parallelism: int.parse(match[3]!),
    ),
    base64.decode(base64.normalize(match[4]!)),
    base64.decode(base64.normalize(match[5]!)),
  );
}

String _b64(List<int> bytes) => base64.encode(bytes).replaceAll('=', '');

/// Porównanie w stałym czasie: czas nie zdradza, na którym bajcie
/// skróty się różnią.
bool _constantTimeEquals(List<int> a, List<int> b) {
  if (a.length != b.length) return false;
  var diff = 0;
  for (var i = 0; i < a.length; i++) {
    diff |= a[i] ^ b[i];
  }
  return diff == 0;
}
```

Najważniejsze decyzje:

- **Format PHC** (`$argon2id$v=19$m=19456,t=2,p=1$<sól>$<skrót>`) zapisuje algorytm i parametry razem ze skrótem. Gdy za kilka lat podniesiesz parametry, stare skróty nadal będą sprawdzalne, a `needsRehash` powie, które przeliczyć przy następnym logowaniu (sekcja 4). Ten sam format rozumieją biblioteki w innych językach.
- **`Isolate.run`**: 100 ms pracy procesora na głównym isolacie to 100 ms, w których serwer nie odpowiada nikomu (moduł 0.1). Dziesięć jednoczesnych logowań to sekunda przestoju.
- **Porównanie w stałym czasie**: `_constantTimeEquals` zawsze sprawdza wszystkie bajty. Zwykłe porównanie kończy się na pierwszej różnicy, więc czas odpowiedzi zdradza, ile początkowych bajtów się zgadza. Przy skrótach haseł to głównie dobra praktyka, ale przy tokenach i podpisach (moduł 4.3) bywa realną luką.
- **`Argon2Params.forTests`**: tanie parametry dla testów, żeby kilkadziesiąt testów logowania nie trwało kilku sekund. W produkcji ich nie używaj.

### Reguły hasła

Wytyczne NIST (SP 800-63B) odchodzą od wymuszania „wielkiej litery, cyfry i znaku specjalnego”. Takie reguły dają przewidywalne hasła typu `Haslo123!`. Liczy się **długość**: minimum 8, lepiej więcej, a górny limit powinien być wysoki (co najmniej 64 znaki), żeby pozwolić na menedżery haseł i hasła z kilku słów. Tablica zadań wymaga 10–128 znaków, liczonych w punktach kodowych (moduł 2.3), ze spacjami włącznie. Reguły trafiają do pakietu wspólnego, żeby formularz w aplikacji pokazał je od razu.

Nowy plik `auth.dart` w `taskboard_shared` zawiera:

- stałe `minPasswordLength` i `maxPasswordLength`,
- funkcje `normalizeEmail`, `validateEmail` i `validatePassword`, które zwracają `FieldError` (moduł 2.3) albo `null`,
- trzy klasy z treściami żądań, których użyją endpointy z sekcji 5: `Credentials` (e-mail i hasło), `PasswordResetRequest` (sam e-mail) i `TokenConfirmation` (token z e-maila, przy resecie także nowe hasło).

Klasy mają `fromJson` i `toJson` w tym samym stylu co modele z modułu 2.2, więc serwer i klient używają tego samego kodu.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/auth.dart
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
```

Adres e-mail porównujemy po `normalizeEmail`: bez spacji na brzegach i małymi literami. `Ala@Example.com` i `ala@example.com` to w praktyce ta sama skrzynka, a dwa konta na nią to źródło pomyłek i nadużyć. Walidacja adresu jest celowo prosta (coś@coś.coś). Jedyny pewny sposób sprawdzenia adresu to wysłanie na niego wiadomości, czyli weryfikacja e-maila.

Test, a także serwer i klient, importują reguły z biblioteki pakietu (`package:taskboard_shared/taskboard_shared.dart`), więc nowy plik trzeba z niej wyeksportować:

Plik `packages/taskboard_shared/lib/taskboard_shared.dart`:

```diff
 export 'src/api.dart';
+export 'src/auth.dart';
 export 'src/client/taskboard_api.dart';
```

Pełny plik biblioteki pokazuje moduł 5.2. Test sprawdza normalizację adresu, liczenie długości hasła w znakach (emoji `🔑` to jeden znak, choć dwie jednostki UTF-16) i to, że `Credentials.validate` zgłasza błędy obu pól naraz:

```dart nocheck
// Plik: packages/taskboard_shared/test/auth_test.dart
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  test('e-mail: normalizacja i podstawowy format', () {
    expect(normalizeEmail('  Ala@Example.COM '), 'ala@example.com');
    expect(validateEmail('ala@example.com'), isNull);
    for (final bad in ['ala', 'ala@', '@example.com', 'a b@example.com']) {
      expect(validateEmail(bad), isNotNull, reason: bad);
    }
  });

  test('hasło: liczy się długość w znakach, spacje są dozwolone', () {
    expect(validatePassword('krótkie'), isNotNull);
    expect(validatePassword('to jest hasło'), isNull);
    expect(validatePassword('🔑' * minPasswordLength), isNull);
    expect(validatePassword('x' * (maxPasswordLength + 1)), isNotNull);
  });

  test('Credentials: JSON i walidacja obu pól naraz', () {
    final c = Credentials.fromJson({'email': 'x', 'password': 'y'});
    expect([for (final e in c.validate()) e.field], ['email', 'password']);
    expect(() => Credentials.fromJson({'email': 'x'}), throwsFormatException);
  });
}
```

## 2. Konta i tokeny w bazie

Konta potrzebują dwóch tabel. `users` trzyma adres, skrót hasła w formacie PHC i znacznik, czy adres został potwierdzony. `account_tokens` trzyma jednorazowe tokeny z linków w e-mailach. Zgodnie z zasadą z modułu 3.2 nie zmieniamy istniejących kroków migracji, tylko dopisujemy trzeci:

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
     DELETE FROM tasks_fts WHERE rowid = old.id;
   END;
   ''',
+
+  // 3: konta użytkowników i jednorazowe tokeny z e-maili
+  '''
+  CREATE TABLE users (
+    id INTEGER PRIMARY KEY,
+    email TEXT NOT NULL UNIQUE,
+    password_hash TEXT NOT NULL,
+    email_verified INTEGER NOT NULL DEFAULT 0 CHECK (email_verified IN (0, 1)),
+    created_at TEXT NOT NULL
+  ) STRICT;
+
+  -- W bazie tylko SKRÓT tokenu: wyciek bazy nie pozwala go użyć.
+  CREATE TABLE account_tokens (
+    token_hash TEXT PRIMARY KEY,
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    purpose TEXT NOT NULL CHECK (purpose IN ('verify_email', 'reset_password')),
+    expires_at TEXT NOT NULL
+  ) STRICT;
+  CREATE INDEX account_tokens_by_user ON account_tokens (user_id);
+  ''',
 ];
```

`UNIQUE` na `email` działa poprawnie tylko dlatego, że adresy zapisujemy po `normalizeEmail`: inaczej `Ala@Example.com` i `ala@example.com` byłyby dla bazy różnymi wartościami. Kolumna `purpose` rozróżnia tokeny weryfikacji i resetu, żeby token z jednego e-maila nie zadziałał w drugim celu. Indeks po `user_id` przyda się przy usuwaniu wszystkich tokenów resetu danego konta (sekcja 3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (114 linii)</summary>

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

`account_tokens` przechowuje jednorazowe tokeny z linków w e-mailach (weryfikacja adresu, reset hasła). Zasady są te same co przy hasłach:

- **Token jest losowy** (32 bajty z `Random.secure()`), więc nie da się go odgadnąć ani wyliczyć z danych użytkownika.
- **W bazie tylko skrót.** Token działa jak tymczasowe hasło: kto go ma, ten zmienia hasło do konta. Wyciek bazy nie może dawać działających tokenów. Wystarczy szybki SHA-256, bo token ma 256 bitów losowości i nie da się go zgadywać jak hasła.
- **Termin ważności:** 24 godziny dla weryfikacji, godzina dla resetu.
- **Jednorazowość:** `DELETE ... RETURNING user_id` usuwa token i zwraca właściciela w jednej, atomowej instrukcji. Dwa równoczesne kliknięcia w link nie zużyją go dwa razy.

## 3. Rejestracja, weryfikacja, reset

Cała logika kont mieszka w jednej klasie, `AccountService`. Trasy HTTP z sekcji 5 tylko odczytują treść żądania, wywołują jej metodę i zamieniają wynik na odpowiedź. Plik `auth/accounts.dart` zawiera:

- **`User`**: konto widziane przez resztę serwera (id, adres, czy potwierdzony), bez skrótu hasła,
- **`LoginResult`**: zamkniętą hierarchię wyników logowania: `LoginSucceeded`, `LoginFailed` i `LoginThrottled` z czasem, po którym można spróbować ponownie,
- **`AccountService`** z zależnościami w konstruktorze: bazą, `PasswordHasher`, `Mailer` (sekcja 4), `LoginThrottle` (niżej), zegarem `now` i adresem `publicUrl`, z którego budujemy linki,
- jej metody publiczne: `register`, `verifyEmail`, `requestPasswordReset`, `resetPassword`, `authenticate` i `userById`,
- metody prywatne do tokenów: `_issueToken` i `_consumeToken`.

Konstruktor używa nowej możliwości języka: **prywatnych parametrów nazwanych**. Zapis `required this._hasher` w konstruktorze inicjalizuje prywatne pole, a wywołujący podaje argument jako `hasher:` bez podkreślenia.

### Tokeny z e-maili

Weryfikacja adresu i reset hasła działają tak samo: serwer wystawia token, wysyła go w linku i czeka, aż ktoś go odeśle. Przebieg weryfikacji adresu:

```mermaid
sequenceDiagram
    participant A as Aplikacja
    participant S as Serwer, AccountService
    participant B as Baza
    participant M as Skrzynka, Mailer
    A->>S: POST /api/auth/register, email i hasło
    S->>B: INSERT users, hasło jako skrót Argon2id
    S->>B: INSERT account_tokens, skrót tokenu, verify_email, ważny 24 h
    S->>M: e-mail z linkiem PUBLIC_URL/verify-email?token=...
    S-->>A: 202, sprawdź skrzynkę
    Note over A,M: użytkownik otwiera link, aplikacja wyciąga token
    A->>S: POST /api/auth/verify-email, token
    S->>B: DELETE token RETURNING user_id
    S->>B: UPDATE users SET email_verified = 1
    S-->>A: 204, a dla złego lub zużytego tokenu 400
```

Obie strony tego przebiegu to dwie krótkie metody prywatne. `_issueToken` losuje 32 bajty, zapisuje w bazie ich skrót SHA-256 z terminem i zwraca token w jawnej postaci, który trafi już tylko do e-maila. `_consumeToken` szuka tokenu po skrócie, celu i terminie, a znaleziony od razu usuwa:

```dart nocheck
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
```

Token jest kodowany przez `base64Url`, bo trafia do adresu w linku: ten wariant nie używa znaków `+` i `/`, a dopełnienie `=` usuwamy. Przeterminowany token nie pasuje do warunku `expires_at > ?`, więc dla wywołującego wygląda tak samo jak nieistniejący. Porównanie dat jako tekstu działa, bo `dateToJson` zapisuje je jako tekst ISO 8601 w UTC, który sortuje się tak jak czas (moduł 3.1).

### Rejestracja

`register` ma dwie ścieżki. Dla nowego adresu tworzy konto i wysyła link weryfikacyjny jak na diagramie. Dla zajętego adresu nie zgłasza błędu, tylko wysyła właścicielowi ostrzeżenie. Dlaczego, wyjaśnia pułapka pod kodem.

```dart nocheck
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
```

Haszowanie odbywa się przed transakcją, a nie w niej: `transaction` z modułu 3.3 przyjmuje tylko kod synchroniczny, bo `await` w środku otwartej transakcji wpuściłby do niej zapytania innych żądań.

### Reset hasła

Reset przebiega jak weryfikacja, tylko w dwóch żądaniach od początku. Token ma cel `reset_password` i jest ważny godzinę:

```mermaid
sequenceDiagram
    participant A as Aplikacja
    participant S as Serwer, AccountService
    participant M as Skrzynka, Mailer
    A->>S: POST /api/auth/password-reset, email
    alt konto istnieje
        S->>M: e-mail z linkiem PUBLIC_URL/reset-password?token=...
    end
    S-->>A: 202 w obu przypadkach
    A->>S: POST /api/auth/password-reset/confirm, token i nowe hasło
    Note over S: skrót nowego hasła, potem w jednej transakcji<br/>zużycie tokenu, zmiana hasła,<br/>usunięcie pozostałych tokenów resetu
    S-->>A: 204, a dla złego lub zużytego tokenu 400
```

`resetPassword` także liczy skrót nowego hasła przed transakcją, z tego samego powodu co `register`. Po udanej zmianie usuwa wszystkie pozostałe tokeny resetu tego konta: jeśli użytkownik poprosił o link kilka razy, starsze linki z jego skrzynki przestają działać.

Pełny plik, z metodą `authenticate` omówioną w dalszej części tej sekcji:

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/auth/accounts.dart</code> (238 linii)</summary>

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
      // Reset unieważnia wszystkie pozostałe linki resetu tego konta.
      _db.execute(
        "DELETE FROM account_tokens WHERE user_id = ? AND purpose = 'reset_password'",
        [userId],
      );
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

### Pułapka: enumeracja kont

Formularz rejestracji, który odpowiada „ten adres jest już zajęty”, pozwala każdemu sprawdzić, czy dany adres ma konto. Dla aplikacji do zadań to może wyglądać niewinnie, ale ta informacja służy do celowanego phishingu („Twoje konto w tablicy zadań zostało zablokowane, kliknij…”) i do ataków na konkretne konta. Dlatego:

- **Rejestracja** zawsze odpowiada `202 Accepted` z tym samym komunikatem. Gdy konto już istnieje, właściciel dostaje e-mail „ktoś próbował założyć konto na Twój adres”. Prawdziwy użytkownik, który zapomniał, że ma konto, i tak się o tym dowie, ale tylko on.
- **Reset hasła** zawsze odpowiada `202`, niezależnie od tego, czy konto istnieje.
- **Logowanie** zawsze odpowiada tym samym błędem dla złego adresu i złego hasła (moduł 4.3). Do tego dochodzi kanał czasowy: sprawdzenie hasła trwa 100 ms, a odpowiedź „nie ma takiego konta” byłaby natychmiastowa. Dlatego `authenticate` dla nieistniejącego adresu liczy skrót **atrapy**, żeby czas był taki sam.

Rejestracja ma jeszcze jeden szczegół z modułu 3.3: między sprawdzeniem adresu a zapisem jest `await` (haszowanie), więc sprawdzenie powtarzamy w transakcji. Inaczej dwie jednoczesne rejestracje tego samego adresu mogłyby obie przejść pierwsze sprawdzenie, a druga wywróciłaby się na `UNIQUE` z błędem `500`.

### Ograniczanie prób

Atakujący, który zna adres, może zgadywać hasła. Argon2id spowalnia każdą próbę na **jego** sprzęcie dopiero po wycieku bazy. Przez API próbuje tak szybko, jak serwer odpowiada. `LoginThrottle` dopuszcza 5 nieudanych prób, a potem każda kolejna wymaga odczekania coraz dłużej: 1 s, 2 s, 4 s… aż do 15 minut:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/login_throttle.dart
import 'dart:math';

/// Ogranicza liczbę nieudanych prób logowania na klucz (np. konto albo
/// adres IP). Po [freeAttempts] porażkach każda kolejna wymaga odczekania
/// coraz dłużej: 1 s, 2 s, 4 s, … do [maxDelay].
///
/// Stan jest w pamięci jednego isolate'u: restart go kasuje, a przy wielu
/// isolate'ach (moduł 8.2) każdy liczy osobno.
class LoginThrottle {
  final int freeAttempts;
  final Duration maxDelay;
  final DateTime Function() _now;
  final _failures = <String, ({int count, DateTime last})>{};

  LoginThrottle({
    this.freeAttempts = 5,
    this.maxDelay = const Duration(minutes: 15),
    DateTime Function()? now,
  }) : _now = now ?? DateTime.now;

  /// Ile jeszcze trzeba czekać, zanim [key] może spróbować (zero = może).
  Duration retryAfter(String key) {
    final failures = _failures[key];
    if (failures == null || failures.count < freeAttempts) {
      return Duration.zero;
    }
    final exponent = min(failures.count - freeAttempts, 20);
    final delay = Duration(seconds: 1 << exponent);
    final wait =
        (delay < maxDelay ? delay : maxDelay) -
        _now().difference(failures.last);
    return wait.isNegative ? Duration.zero : wait;
  }

  void recordFailure(String key) {
    final count = (_failures[key]?.count ?? 0) + 1;
    _failures[key] = (count: count, last: _now());
  }

  void recordSuccess(String key) => _failures.remove(key);
}
```

`AccountService.authenticate` łączy wszystkie elementy tej sekcji: limit prób, atrapę skrótu i podnoszenie parametrów (niżej):

```dart nocheck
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
```

Limit sprawdzamy, zanim policzymy jakikolwiek skrót, więc zablokowany klient nie zajmuje procesora na 100 ms. Czekać trzeba tyle, ile wynosi dłuższe z dwóch opóźnień. `authenticate` liczy porażki na dwa klucze naraz:

- **na konto** (`email:...`): chroni konkretne konto przed zgadywaniem z wielu adresów IP,
- **na klienta** (`client:...`, w module 4.3 adres IP): chroni przed próbowaniem jednego popularnego hasła na tysiącach kont.

Opóźnienie zamiast blokady konta ma ważną zaletę: atakujący nie może celowo **zablokować** komuś konta, wysyłając pięć złych haseł. Może je co najwyżej spowolnić.

Stan liczników jest w pamięci. Restart serwera go kasuje, a przy wielu isolate'ach (moduł 8.2) każdy liczy osobno. Dla jednego serwera to rozsądny kompromis. Trwałe liczniki w bazie albo w Redisie to temat na większą skalę. Ogólne limity żądań (moduł 4.6) dokładają drugą warstwę.

### Podnoszenie parametrów

Po udanym logowaniu `authenticate` sprawdza `needsRehash`. Jeśli skrót powstał ze słabszymi parametrami, przelicza go z obecnymi. To jedyny moment, w którym serwer zna hasło w jawnej postaci, więc tylko wtedy można to zrobić. Użytkownicy, którzy się logują, dostają mocniejsze skróty bez żadnej akcji z ich strony.

## 4. E-maile

Serwer wysyła e-maile przez interfejs. Na czas pracy lokalnej `FileMailer` zapisuje je do plików w `data/outbox/`.

`AccountService` zna tylko interfejs `Mailer` z jedną metodą `send` i prostą klasę `Email` (adresat, temat, treść). Dzięki temu w testach, lokalnie i w produkcji ten sam kod kont działa z inną implementacją wysyłki. `FileMailer` zapisuje każdą wiadomość jako osobny plik tekstowy z datą i licznikiem w nazwie, żeby kolejne wiadomości się nie nadpisywały:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/mailer.dart
import 'dart:io';

/// Wiadomość e-mail.
final class Email {
  final String to;
  final String subject;
  final String body;

  const Email({required this.to, required this.subject, required this.body});
}

/// Wysyłka e-maili. Serwer zna tylko ten interfejs; sposób wysyłki
/// (plik, SMTP, API dostawcy) to sprawa implementacji.
abstract interface class Mailer {
  Future<void> send(Email email);
}

/// Zapisuje wiadomości do plików w katalogu [dir] zamiast je wysyłać.
/// Do pracy lokalnej: „skrzynka” to katalog, który można przejrzeć.
class FileMailer implements Mailer {
  final String dir;
  var _counter = 0;

  FileMailer(this.dir);

  @override
  Future<void> send(Email email) async {
    await Directory(dir).create(recursive: true);
    final stamp = DateTime.now().toUtc().toIso8601String().replaceAll(':', '-');
    final file = File('$dir/$stamp-${_counter++}.txt');
    await file.writeAsString(
      'To: ${email.to}\nSubject: ${email.subject}\n\n${email.body}\n',
    );
  }
}
```

W testach `MemoryMailer` zapamiętuje wiadomości w liście (w `test/helpers.dart` poniżej), a testy wyciągają z treści token i „klikają” link.

**W produkcji** wiadomości wysyła się przez serwer SMTP dostawcy poczty albo jego API HTTP. Adapter SMTP z `package:mailer` to ćwiczenie 3. Dwie uwagi: wysyłka trwa (setki milisekund, czasem sekundy), więc w produkcji odpowiedź na rejestrację nie powinna na nią czekać. Moduł 6.4 przenosi wysyłkę do kolejki w tle. Drugą rzeczą są nagłówki SPF, DKIM i DMARC domeny nadawcy: bez nich wiadomości trafiają do spamu.

## 5. Endpointy

| Metoda i ścieżka | Treść | Odpowiedź |
|------------------|-------|-----------|
| `POST /api/auth/register` | `{"email", "password"}` | `202` zawsze (`422` przy złym formacie) |
| `POST /api/auth/verify-email` | `{"token"}` | `204` albo `400` |
| `POST /api/auth/password-reset` | `{"email"}` | `202` zawsze |
| `POST /api/auth/password-reset/confirm` | `{"token", "password"}` | `204` albo `400` |

Trasy są w nowym pliku `routes/auth_routes.dart`, zbudowanym tak jak trasy projektów i zadań: funkcja `addAuthRoutes` dopisuje je do routera API. Każda trasa czyta treść przez `readBody` (moduł 2.3) z klasą z `auth.dart`, wywołuje jedną metodę `AccountService` i zwraca odpowiedź z tabeli. Zły albo zużyty token to zawsze ten sam błąd `_invalidToken` (`400`), bez rozróżniania „nie istnieje” i „wygasł”. Przy potwierdzeniu resetu hasło w `TokenConfirmation` jest opcjonalne, więc walidacja sama zgłasza jego brak jako błąd pola (`422`).

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/auth_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/accounts.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

const _invalidToken = BadRequest('Link jest nieprawidłowy albo wygasł');

void addAuthRoutes(Router api, AccountService accounts) {
  api
    ..methods('/auth/register', {
      'POST': (Request request) async {
        final credentials = await readBody(
          request,
          Credentials.fromJson,
          validate: (c) => c.validate(),
        );
        await accounts.register(credentials);
        // Ta sama odpowiedź dla nowego i istniejącego adresu.
        return jsonResponse({
          'message': 'Sprawdź skrzynkę e-mail, żeby dokończyć rejestrację.',
        }, statusCode: 202);
      },
    })
    ..methods('/auth/verify-email', {
      'POST': (Request request) async {
        final body = await readBody(request, TokenConfirmation.fromJson);
        if (!accounts.verifyEmail(body.token)) throw _invalidToken;
        return Response(204);
      },
    })
    ..methods('/auth/password-reset', {
      'POST': (Request request) async {
        final body = await readBody(
          request,
          PasswordResetRequest.fromJson,
          validate: (r) => [?validateEmail(r.email)],
        );
        await accounts.requestPasswordReset(body.email);
        return jsonResponse({
          'message': 'Jeśli konto istnieje, wysłaliśmy link do resetu hasła.',
        }, statusCode: 202);
      },
    })
    ..methods('/auth/password-reset/confirm', {
      'POST': (Request request) async {
        final body = await readBody(
          request,
          TokenConfirmation.fromJson,
          validate: (c) => [
            if (c.password case final password?)
              ?validatePassword(password)
            else
              const FieldError('password', 'jest wymagane'),
          ],
        );
        if (!await accounts.resetPassword(body.token, body.password!)) {
          throw _invalidToken;
        }
        return Response(204);
      },
    });
}
```

### Konfiguracja: `PUBLIC_URL`

Linki w e-mailach prowadzą do `PUBLIC_URL`, czyli adresu, pod którym użytkownik otworzy aplikację. Aplikacja Flutter obsłuży je jako *deep linki* (moduł 9.2): wyciągnie token i wyśle go na `/api/auth/verify-email`.

Adres w linkach to nowe pole konfiguracji. Gdy zmienna nie jest ustawiona, adres powstaje z portu serwera, z `https` przy włączonym TLS (moduł 4.1). Wystarcza to do pracy lokalnej. W produkcji `PUBLIC_URL` trzeba podać, bo link do `localhost` w e-mailu nie zaprowadzi użytkownika do aplikacji.

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final int? httpRedirectPort;
 
+  /// Publiczny adres aplikacji do linków w e-mailach.
+  final String publicUrl;
+
   bool get tls => tlsCert != null;
@@ … @@
     this.httpRedirectPort,
-  }) : databasePath = databasePath ?? '$dataDir/taskboard.db';
+    String? publicUrl,
+  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
+       publicUrl =
+           publicUrl ??
+           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';
@@ fromEnvironment @@
       httpRedirectPort: redirect,
+      publicUrl: text('PUBLIC_URL'),
     );
```

Pole jest wymagane (`String`), ale parametr konstruktora opcjonalny (`String?`). Wartość domyślna zależy od innych pól, więc nie da się jej wpisać jako domyślnej wartości parametru. Wylicza ją lista inicjalizacyjna, tak samo jak `databasePath`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (99 linii)</summary>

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT` i `PUBLIC_URL`.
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
    );
  }
}
```

</details>

### Podłączenie w aplikacji

`buildHandler` dostaje gotowy `AccountService` jako wymagany parametr i rejestruje trasy kont obok pozostałych. Sam serwis tworzy się wyżej, przy starcie, bo potrzebuje bazy, mailera i konfiguracji:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
+import 'auth/accounts.dart';
 import 'data/repository.dart';
@@ … @@
 import 'routes/attachment_routes.dart';
+import 'routes/auth_routes.dart';
 import 'routes/project_routes.dart';
@@ buildHandler(...) @@
   required AttachmentStore attachments,
+  required AccountService accounts,
   String? publicDir,
@@ … @@
   addAttachmentRoutes(api, repository, attachments);
+  addAuthRoutes(api, accounts);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (79 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'auth/accounts.dart';
import 'data/repository.dart';
import 'files/attachment_store.dart';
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
import 'routes/task_routes.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({
  required TaskboardRepository repository,
  required AttachmentStore attachments,
  required AccountService accounts,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
}) {
  final api = Router(notFoundHandler: _apiNotFound)
    ..methods('/info', {'GET': _info})
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
  addProjectRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
  addTaskRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
  addAttachmentRoutes(api, repository, attachments);
  addAuthRoutes(api, accounts);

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

Biblioteka pakietu serwera eksportuje to, czego potrzebują `bin/server.dart` i `tool/dev.dart`. Klauzula `show` udostępnia tylko wybrane klasy, więc np. `Argon2Params` i `LoginThrottle` zostają wewnętrzne (testy importują je bezpośrednio z `src/`):

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 library;
 
+export 'src/auth/accounts.dart' show AccountService;
+export 'src/auth/mailer.dart';
+export 'src/auth/passwords.dart' show PasswordHasher;
 export 'src/app.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (14 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/auth/accounts.dart' show AccountService;
export 'src/auth/mailer.dart';
export 'src/auth/passwords.dart' show PasswordHasher;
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

Przy starcie serwer tworzy `AccountService` z produkcyjnymi parametrami Argon2id i `FileMailer` piszącym do `outbox` w katalogu danych, a potem przekazuje go do `buildHandler`:

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart` (w obu tak samo):

```diff
+  final accounts = AccountService(
+    db,
+    hasher: PasswordHasher(),
+    mailer: FileMailer('${config.dataDir}/outbox'),
+    publicUrl: config.publicUrl,
+  );
@@ … @@
+    accounts: accounts,
     publicDir: config.publicDir,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (77 linii)</summary>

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
  final handler = buildHandler(
    repository: SqliteRepository(db),
    attachments: AttachmentStore(config.dataDir),
    accounts: accounts,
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (45 linii)</summary>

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
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    accounts: accounts,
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

### Testy

Pomocnik testowy zmienia się prawie w całości, więc zamiast diffu krótki przewodnik po nim:

- **`testDatabase()`** zwraca świeżą bazę w pamięci ze schematem. Wcześniej tę pracę robiło `testRepository()`, które teraz tylko opakowuje podaną bazę (albo nową) w `SqliteRepository`. Rozdzielenie jest potrzebne, bo repozytorium i konta muszą działać na **tej samej** bazie.
- **`MemoryMailer`** zamiast wysyłać, dopisuje wiadomości do listy `sent`. Testy czytają z niej treść e-maila i wyciągają token.
- **`testAccounts()`** tworzy `AccountService` z tanimi parametrami `Argon2Params.forTests`, opcjonalnie z własnym mailerem, limitem prób i zegarem.
- **`testHandler()`** ma ciało blokowe zamiast `=>`: najpierw ustala jedną bazę, a potem przekazuje ją i do repozytorium, i do kont. Nowe parametry `db` i `mailer` pozwalają testowi zajrzeć do bazy i skrzynki.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (63 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/helpers.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/auth/login_throttle.dart';
import 'package:taskboard_server/src/auth/passwords.dart';
import 'package:taskboard_server/taskboard_server.dart';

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

/// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
/// katalogu tymczasowym.
Handler testHandler({
  Database? db,
  TaskboardRepository? repository,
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
    accounts: testAccounts(database, mailer: mailer),
    publicDir: publicDir,
    maxBodyBytes: maxBodyBytes,
    tls: tls,
  );
}
```

</details>

Testy `AccountService` wywołują jego metody bezpośrednio, bez HTTP. Funkcja `tokenFrom` wyciąga token z ostatniego e-maila w `MemoryMailer`, czyli „klika” link. Testy sprawdzają po kolei: normalizację adresu przy rejestracji, brak drugiego konta przy ponownej rejestracji, jednorazowość i termin tokenów, reset hasła, to, że w bazie są tylko skróty tokenów, limit prób logowania i podnoszenie parametrów Argon2id.

Test „przeterminowany token nie działa” przesuwa zegar o dwa dni. Bez wstrzykiwanego zegara (`now:`) trzeba by naprawdę czekać albo manipulować datami w bazie.

```dart nocheck
// Plik: packages/taskboard_server/test/accounts_test.dart
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/auth/accounts.dart';
import 'package:taskboard_server/src/auth/login_throttle.dart';
import 'package:taskboard_server/src/auth/passwords.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

const ala = Credentials(
  email: ' Ala@Example.com ',
  password: 'długie hasło ali',
);

/// Token z linku w ostatnim e-mailu.
String tokenFrom(MemoryMailer mailer) =>
    RegExp(r'token=([A-Za-z0-9_-]+)').firstMatch(mailer.sent.last.body)![1]!;

void main() {
  late Database db;
  late MemoryMailer mailer;
  late AccountService accounts;
  var clock = DateTime.utc(2026, 12, 3, 12);

  setUp(() {
    db = testDatabase();
    mailer = MemoryMailer();
    clock = DateTime.utc(2026, 12, 3, 12);
    accounts = testAccounts(db, mailer: mailer, now: () => clock);
  });

  Future<LoginResult> login(String password, {String client = 'ip-1'}) =>
      accounts.authenticate(
        Credentials(email: 'ala@example.com', password: password),
        clientKey: client,
      );

  test('rejestracja: normalizacja adresu, e-mail z linkiem', () async {
    await accounts.register(ala);
    expect(mailer.sent.single.to, 'ala@example.com');
    expect(mailer.sent.single.subject, 'Potwierdź adres e-mail');
    final hash = db
        .select('SELECT password_hash FROM users')
        .single['password_hash'];
    expect(hash, startsWith(r'$argon2id$'));
  });

  test('ponowna rejestracja nie zdradza, że konto istnieje', () async {
    await accounts.register(ala);
    await accounts.register(ala); // brak wyjątku, brak drugiego konta
    expect(db.select('SELECT count(*) AS n FROM users').single['n'], 1);
    expect(mailer.sent.last.subject, 'Próba rejestracji');
  });

  test('weryfikacja e-maila: token jednorazowy i z terminem', () async {
    await accounts.register(ala);
    final token = tokenFrom(mailer);
    expect(accounts.verifyEmail('zły-token'), isFalse);
    expect(accounts.verifyEmail(token), isTrue);
    expect(accounts.verifyEmail(token), isFalse); // drugi raz nie działa
    final result = await login('długie hasło ali');
    expect((result as LoginSucceeded).user.emailVerified, isTrue);
  });

  test('przeterminowany token nie działa', () async {
    await accounts.register(ala);
    clock = clock.add(const Duration(days: 2));
    expect(accounts.verifyEmail(tokenFrom(mailer)), isFalse);
  });

  test('reset hasła', () async {
    await accounts.register(ala);
    await accounts.requestPasswordReset('ALA@example.com');
    final token = tokenFrom(mailer);
    expect(await accounts.resetPassword(token, 'nowe długie hasło'), isTrue);
    expect(await accounts.resetPassword(token, 'jeszcze inne hasło'), isFalse);
    expect(await login('długie hasło ali'), isA<LoginFailed>());
    expect(await login('nowe długie hasło'), isA<LoginSucceeded>());
  });

  test('reset dla nieistniejącego konta: nic się nie dzieje', () async {
    await accounts.requestPasswordReset('nikt@example.com');
    expect(mailer.sent, isEmpty);
  });

  test('w bazie tylko skróty tokenów', () async {
    await accounts.register(ala);
    final stored = db
        .select('SELECT token_hash FROM account_tokens')
        .single['token_hash'];
    expect(stored, isNot(tokenFrom(mailer)));
  });

  test('limit prób logowania', () async {
    await accounts.register(ala);
    for (var i = 0; i < 5; i++) {
      expect(await login('złe hasło'), isA<LoginFailed>());
    }
    // Szósta próba: nawet poprawne hasło musi poczekać.
    final throttled = await login('długie hasło ali');
    expect(throttled, isA<LoginThrottled>());
    // Inny klient też, bo limit dotyczy także konta.
    expect(
      await login('długie hasło ali', client: 'ip-2'),
      isA<LoginThrottled>(),
    );
  });

  test('LoginThrottle: opóźnienie rośnie wykładniczo', () {
    var now = DateTime.utc(2026);
    final throttle = LoginThrottle(freeAttempts: 2, now: () => now);
    for (var i = 0; i < 2; i++) {
      throttle.recordFailure('k');
    }
    expect(throttle.retryAfter('k'), const Duration(seconds: 1));
    throttle.recordFailure('k');
    expect(throttle.retryAfter('k'), const Duration(seconds: 2));
    now = now.add(const Duration(seconds: 2));
    expect(throttle.retryAfter('k'), Duration.zero);
    throttle.recordSuccess('k');
    expect(throttle.retryAfter('k'), Duration.zero);
  });

  test('słabsze parametry są podnoszone przy logowaniu', () async {
    await accounts.register(ala);
    final stronger = AccountService(
      db,
      hasher: PasswordHasher(const Argon2Params(memoryKib: 128, iterations: 1)),
      mailer: mailer,
    );
    await stronger.authenticate(
      const Credentials(email: 'ala@example.com', password: 'długie hasło ali'),
      clientKey: 'x',
    );
    final hash = db
        .select('SELECT password_hash FROM users')
        .single['password_hash'];
    expect(hash, contains(r'm=128,'));
  });
}
```

Drugi plik testuje te same scenariusze przez HTTP, na handlerze z `testHandler`. Sprawdza to, czego testy serwisu nie widzą: kody odpowiedzi z tabeli, identyczną odpowiedź dla nowego i zajętego adresu oraz `422` z listą błędnych pól. Funkcję `tokenFrom` pożycza z `accounts_test.dart`:

```dart nocheck
// Plik: packages/taskboard_server/test/auth_api_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:test/test.dart';

import 'accounts_test.dart' show tokenFrom;
import 'helpers.dart';

void main() {
  late MemoryMailer mailer;
  late Handler handler;

  setUp(() {
    mailer = MemoryMailer();
    handler = testHandler(mailer: mailer);
  });

  Future<(int, String)> post(String path, Map<String, Object?> body) async {
    final response = await handler(
      Request(
        'POST',
        Uri.parse('http://localhost/api/auth/$path'),
        headers: {'content-type': 'application/json'},
        body: jsonEncode(body),
      ),
    );
    return (response.statusCode, await response.readAsString());
  }

  const credentials = {'email': 'ola@example.com', 'password': 'hasło Oli 123'};

  test('rejestracja: ta sama odpowiedź dla nowego i zajętego adresu', () async {
    final first = await post('register', credentials);
    final second = await post('register', credentials);
    expect(first.$1, 202);
    expect(second, first);
    expect(mailer.sent.map((e) => e.subject), [
      'Potwierdź adres e-mail',
      'Próba rejestracji',
    ]);
  });

  test('za krótkie hasło i zły e-mail to 422 z polami', () async {
    final (status, body) = await post('register', {
      'email': 'to-nie-email',
      'password': 'krótkie',
    });
    expect(status, 422);
    final fields = [
      for (final e in (jsonDecode(body) as Map)['errors'] as List)
        (e as Map)['field'],
    ];
    expect(fields, ['email', 'password']);
  });

  test('weryfikacja e-maila: 204, a ponownie 400', () async {
    await post('register', credentials);
    final token = tokenFrom(mailer);
    expect((await post('verify-email', {'token': token})).$1, 204);
    expect((await post('verify-email', {'token': token})).$1, 400);
  });

  test('reset hasła: 202 zawsze, potwierdzenie z nowym hasłem', () async {
    await post('register', credentials);
    expect(
      (await post('password-reset', {'email': 'nikt@example.com'})).$1,
      202,
    );
    expect(
      (await post('password-reset', {'email': 'ola@example.com'})).$1,
      202,
    );
    final token = tokenFrom(mailer);
    expect(
      (await post('password-reset/confirm', {'token': token})).$1,
      422, // brak hasła
    );
    expect(
      (await post('password-reset/confirm', {
        'token': token,
        'password': 'nowe hasło Oli',
      })).$1,
      204,
    );
  });
}
```

Wszystkie testy serwera, a potem pakietu wspólnego:

```
00:05 +104: All tests passed!
```

```
00:00 +19: All tests passed!
```

## 6. Klient i sprawdzenie

Po stronie klienta dochodzą cztery metody `TaskboardApi`, po jednej na endpoint. Treść żądania budują klasy z `auth.dart`, więc klient i serwer nie mogą się różnić nazwą pola:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
 import '../api.dart';
+import '../auth.dart';
 import '../models/attachment.dart';
@@ class TaskboardApi @@
       await _send('GET', infoPath) as Map<String, Object?>;
 
+  /// Rejestracja; zwraca komunikat dla użytkownika.
+  Future<String> register(Credentials credentials) async =>
+      ((await _send('POST', '$apiPrefix/auth/register', credentials.toJson())
+              as Map)['message']
+          as String);
+
+  Future<void> verifyEmail(String token) => _send(
+    'POST',
+    '$apiPrefix/auth/verify-email',
+    TokenConfirmation(token).toJson(),
+  );
+
+  Future<void> requestPasswordReset(String email) => _send(
+    'POST',
+    '$apiPrefix/auth/password-reset',
+    PasswordResetRequest(email).toJson(),
+  );
+
+  Future<void> resetPassword(String token, String password) => _send(
+    'POST',
+    '$apiPrefix/auth/password-reset/confirm',
+    TokenConfirmation(token, password: password).toJson(),
+  );
+
   Future<List<Project>> listProjects() async => [
```

Tylko `register` zwraca wartość: komunikat z serwera („Sprawdź skrzynkę…”), który CLI wypisze. Pozostałe metody kończą się bez wyniku albo rzucają `ApiException` dla `400` i `422`, jak każde inne wywołanie `_send`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (177 linii)</summary>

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

/// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
/// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
class TaskboardApi {
  final Uri baseUrl;
  final http.Client _http;

  TaskboardApi(this.baseUrl, {http.Client? client})
    : _http = client ?? http.Client();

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
    final request =
        http.MultipartRequest(
            'POST',
            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
          )
          ..files.add(
            http.MultipartFile.fromBytes('file', bytes, filename: filename),
          );
    return Attachment.fromJson(
      await _sendRequest(request) as Map<String, Object?>,
    );
  }

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) {
    final request = http.Request(method, baseUrl.resolve(path));
    if (body != null) {
      request.headers['content-type'] = 'application/json; charset=utf-8';
      request.body = jsonEncode(body);
    }
    return _sendRequest(request);
  }

  Future<Object?> _sendRequest(http.BaseRequest request) async {
    request.headers['accept'] = 'application/json';
    final response = await http.Response.fromStream(await _http.send(request));
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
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

Klient CLI dostaje cztery polecenia, które wywołują te metody, i funkcję `readPassword`:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
   health                       stan serwera
+  register <e-mail>            załóż konto (hasło ze standardowego wejścia)
+  verify-email <token>         potwierdź adres e-mail
+  reset-request <e-mail>       poproś o link do resetu hasła
+  reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
   info                         wersja API i czas serwera
@@ run(...) @@
         'różnica zegarów=${skew.inMilliseconds} ms',
       );
+    case ['register', final email]:
+      final password = readPassword('Hasło: ');
+      print(await api.register(Credentials(email: email, password: password)));
+    case ['verify-email', final token]:
+      await api.verifyEmail(token);
+      print('Adres e-mail potwierdzony');
+    case ['reset-request', final email]:
+      await api.requestPasswordReset(email);
+      print('Jeśli konto istnieje, link do resetu jest w drodze');
+    case ['reset-password', final token]:
+      await api.resetPassword(token, readPassword('Nowe hasło: '));
+      print('Hasło zmienione');
     case ['projects']:
@@ httpClient(...) @@
   return IOClient(HttpClient(context: context));
 }
+
+/// Czyta hasło ze standardowego wejścia. W terminalu bez echa, żeby nie
+/// było widać go na ekranie ani w historii powłoki.
+String readPassword(String prompt) {
+  final terminal = stdin.hasTerminal;
+  if (terminal) {
+    stdout.write(prompt);
+    stdin.echoMode = false;
+  }
+  try {
+    return stdin.readLineSync() ?? '';
+  } finally {
+    if (terminal) {
+      stdin.echoMode = true;
+      stdout.writeln();
+    }
+  }
+}
```

Gdy wejście nie jest terminalem (np. hasło przychodzi przez `echo` i potok), `readPassword` nie wypisuje zachęty i nie rusza trybu echa, tylko czyta linię. Blok `finally` przywraca echo także wtedy, gdy czytanie rzuci wyjątek.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (199 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt] <polecenie>

  health                       stan serwera
  register <e-mail>            załóż konto (hasło ze standardowego wejścia)
  verify-email <token>         potwierdź adres e-mail
  reset-request <e-mail>       poproś o link do resetu hasła
  reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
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
    ..addOption('version');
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

CLI czyta hasło ze standardowego wejścia. W terminalu wyłącza echo, więc hasła nie widać na ekranie ani w historii powłoki. Hasło podane jako argument polecenia byłoby widoczne w historii i na liście procesów (`ps`). W przykładach poniżej hasło idzie przez `echo` dla czytelności.

```bash
echo 'długie hasło ali' | dart run taskboard_client register ala@example.com
cat data/outbox/*
```

```
Sprawdź skrzynkę e-mail, żeby dokończyć rejestrację.
To: ala@example.com
Subject: Potwierdź adres e-mail

Kliknij: http://localhost:8080/verify-email?token=cr-dolPer2FbCsWTnsvwKZ4pVwJpYJEKV0QDrRT7gJ0
Link jest ważny 24 godziny.
```

```bash
dart run taskboard_client verify-email cr-dolPer2FbCsWTnsvwKZ4pVwJpYJEKV0QDrRT7gJ0
dart run taskboard_client verify-email cr-dolPer2FbCsWTnsvwKZ4pVwJpYJEKV0QDrRT7gJ0
```

```
Adres e-mail potwierdzony
Błąd API: 400 Bad Request
Link jest nieprawidłowy albo wygasł
(id żądania: db2b475a057e3afab9f80eb71b634a67)
```

Ponowna rejestracja tego samego adresu (inną wielkością liter) daje ten sam komunikat, a w skrzynce pojawia się:

```
Subject: Próba rejestracji

Ktoś próbował założyć konto na ten adres, ale konto już istnieje. Jeśli to Ty, zaloguj się albo zresetuj hasło.
```

Za krótkie hasło i reset:

```bash
echo 'krótkie' | dart run taskboard_client register ola@example.com
dart run taskboard_client reset-request ala@example.com
echo 'zupełnie nowe hasło' | dart run taskboard_client reset-password <token z e-maila>
```

```
Błąd API: 422 Niepoprawne dane
  - password: musi mieć co najmniej 10 znaków
(id żądania: e688a893d4637fce4ed1cd29ca899545)
Jeśli konto istnieje, link do resetu jest w drodze
Hasło zmienione
```

W bazie:

```bash
sqlite3 -box data/taskboard.db "SELECT id, email, email_verified, substr(password_hash, 1, 30) AS hash FROM users"
```

```
╭────┬─────────────────┬────────────────┬────────────────────────────────╮
│ id │      email      │ email_verified │              hash              │
╞════╪═════════════════╪════════════════╪════════════════════════════════╡
│  1 │ ala@example.com │              1 │ $argon2id$v=19$m=19456,t=2,p=1 │
╰────┴─────────────────┴────────────────┴────────────────────────────────╯
```

Logowanie, czyli wymiana hasła na token dostępu, to temat modułu 4.3.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Przechowywanie hasła | Argon2id (`package:cryptography`), losowa sól, format PHC | SHA-256 „z solą” to za mało: liczy się w nanosekundach. |
| Koszt haszowania | ok. 100 ms CPU | Na głównym isolacie blokuje serwer: `Isolate.run`. |
| Porównanie skrótów | w stałym czasie | `==` na listach kończy się na pierwszej różnicy, czyli zdradza czas. |
| Reguły hasła | długość 10–128 znaków, bez wymuszania „znaków specjalnych” | Wymuszone reguły dają hasła `Haslo123!`. |
| Tokeny z e-maili | 32 losowe bajty; w bazie tylko SHA-256; termin; jednorazowe | Token w bazie jawnym tekstem = wyciek bazy daje przejęcie kont. |
| Enumeracja kont | ta sama odpowiedź i ten sam czas dla istniejącego i nowego adresu | „Ten e-mail jest już zajęty” zdradza, kto ma konto. |
| Zgadywanie haseł | wykładnicze opóźnienie po 5 porażkach, na konto **i** na klienta | Limit tylko na IP nie chroni przed rozproszonym atakiem. |
| E-maile | interfejs `Mailer`; lokalnie `FileMailer` do katalogu `outbox` | *W produkcji:* SMTP albo API dostawcy. |

---

## Podsumowanie

- Hasła tylko jako skróty Argon2id z losową solą, w formacie PHC z parametrami. Haszowanie w `Isolate.run`, porównanie w stałym czasie.
- Reguły hasła to długość (10–128 znaków), a nie wymuszone znaki specjalne. Adresy e-mail normalizujemy.
- Tokeny z e-maili: losowe, w bazie tylko skrót, z terminem, jednorazowe przez `DELETE ... RETURNING`.
- Rejestracja, reset i logowanie nie zdradzają istnienia konta ani treścią, ani czasem odpowiedzi.
- Limit prób z rosnącym opóźnieniem na konto i na klienta, bez możliwości zablokowania cudzego konta.
- E-maile przez interfejs `Mailer`: lokalnie do plików, w testach do pamięci, w produkcji przez SMTP albo API.

---

## Ćwiczenia

### Ćwiczenie 1: Co zdradza API? (Przewidź wynik)

Atakujący chce sprawdzić, czy `prezes@firma.pl` ma konto. Które z poniższych zachowań by mu to zdradziło?

1. `POST /api/auth/register` odpowiada `409 Conflict` dla zajętego adresu.
2. `POST /api/auth/password-reset` odpowiada `202` zawsze, ale dla istniejącego konta po 300 ms (wysyłka e-maila), a dla nieistniejącego po 5 ms.
3. Logowanie odpowiada „złe hasło” albo „nie ma takiego konta”.
4. Logowanie odpowiada zawsze „zły e-mail lub hasło”, ale dla nieistniejącego konta po 2 ms, a dla istniejącego po 100 ms.
5. Formularz zmiany adresu e-mail w profilu odpowiada „ten adres jest już zajęty”.

<details><summary>Odpowiedź</summary>

Wszystkie pięć. 1 i 3 zdradzają wprost. 2 i 4 przez **czas**: różnica setek milisekund jest łatwa do zmierzenia nawet przez internet, przy wielu próbach. W tablicy zadań 2 nie występuje, bo `FileMailer` jest szybki, ale z prawdziwym SMTP by wystąpiło. Dlatego w produkcji wysyłka idzie do kolejki w tle (moduł 6.4) i odpowiedź nie czeka na nią w żadnym przypadku. 4 rozwiązuje atrapa skrótu. 5 to często zapominany przypadek, bo dotyczy zalogowanego użytkownika, ale atakujący też może mieć konto. Rozwiązanie jak przy rejestracji: „wysłaliśmy link potwierdzający na nowy adres”, a właściciel zajętego adresu dostaje ostrzeżenie.

</details>

### Ćwiczenie 2: Szybki system kont (Znajdź błąd)

```dart nocheck
Future<void> register(String email, String password) async {
  final hash = sha256.convert(utf8.encode(password)).toString();
  db.execute('INSERT INTO users (email, password_hash) VALUES (?, ?)', [email, hash]);
  final token = DateTime.now().millisecondsSinceEpoch.toString();
  db.execute('INSERT INTO tokens (token, email) VALUES (?, ?)', [token, email]);
  await mailer.send(Email(to: email, subject: 'Potwierdź', body: 'token=$token'));
}

bool checkPassword(String email, String password) {
  final row = db.select('SELECT password_hash FROM users WHERE email = ?', [email]);
  if (row.isEmpty) throw StateError('Nie ma użytkownika $email');
  return row.single['password_hash'] == sha256.convert(utf8.encode(password)).toString();
}
```

Wskaż co najmniej sześć problemów.

<details><summary>Odpowiedź</summary>

1. **SHA-256 bez soli**: szybki skrót, ten sam dla takich samych haseł, łamany kartą graficzną w godzinach.
2. **Token z czasu w milisekundach**: przewidywalny. Atakujący, który zna przybliżony czas rejestracji, sprawdzi kilka tysięcy kandydatów.
3. **Token jawnym tekstem w bazie**, bez terminu i bez jednorazowości.
4. **Brak normalizacji e-maila**: `Ala@x.pl` i `ala@x.pl` to dwa konta.
5. **Brak obsługi zajętego adresu**: `UNIQUE` (jeśli w ogóle jest) da wyjątek i `500`, a brak `UNIQUE` da duplikaty.
6. **`StateError` dla nieistniejącego użytkownika**: inny błąd (pewnie `500`) i inny czas niż dla złego hasła, czyli enumeracja kont.
7. **Porównanie `==` napisów**: nie w stałym czasie.
8. **Brak limitu prób** i brak walidacji długości hasła.

</details>

### Ćwiczenie 3: Prawdziwe e-maile (Zadanie)

Napisz `SmtpMailer implements Mailer` z użyciem `package:mailer`: host, port, login, hasło i adres nadawcy w konstruktorze, timeout wysyłki 10 sekund. Skąd serwer powinien wziąć hasło do SMTP? Co się stanie z rejestracją, gdy serwer SMTP nie odpowiada?

<details><summary>Rozwiązanie</summary>

```dart nocheck
import 'package:mailer/mailer.dart' as smtp;
import 'package:mailer/smtp_server.dart';

class SmtpMailer implements Mailer {
  final SmtpServer _server;
  final String _from;

  SmtpMailer({
    required String host,
    required String username,
    required String password,
    required this._from,
    int port = 587,
  }) : _server = SmtpServer(
         host,
         port: port,
         username: username,
         password: password,
       );

  @override
  Future<void> send(Email email) async {
    final message = smtp.Message()
      ..from = smtp.Address(_from, 'Tablica zadań')
      ..recipients.add(email.to)
      ..subject = email.subject
      ..text = email.body;
    await smtp.send(message, _server, timeout: const Duration(seconds: 10));
  }
}
```

Hasło do SMTP to sekret: zmienna środowiskowa albo plik z sekretem poza repozytorium (moduł 4.6), nigdy kod. Gdy SMTP nie odpowiada, `smtp.send` po 10 sekundach rzuca wyjątek. `register` już zapisał konto, więc użytkownik dostaje `500`, a konto istnieje bez wysłanego e-maila. Ponowna rejestracja da „konto już istnieje” (e-mailem, który znów nie dojdzie). Dlatego wysyłka e-maili w produkcji należy do kolejki w tle z ponawianiem (moduł 6.4), a przycisk „wyślij link ponownie” to standardowy element aplikacji.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [TLS: szyfrowanie transportu](01-tls.md) · **Następny moduł:** [Tokeny dla aplikacji](03-tokeny.md) · [Spis treści](../README.md)
