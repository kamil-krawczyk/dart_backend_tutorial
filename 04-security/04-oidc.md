---
id: "4.4"
title: "Logowanie przez zewnętrznego dostawcę (OIDC)"
difficulty: "advanced"
section: "04-security"
prerequisites:
  - "Tokeny dla aplikacji"
  - "TLS: szyfrowanie transportu"
---

# 4.4 Logowanie przez zewnętrznego dostawcę (OIDC)

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Tokeny dla aplikacji](03-tokeny.md), [TLS](01-tls.md)
- **Cele nauki:**
  1. Rozumieć przepływ „Zaloguj przez Google/Apple” w aplikacji mobilnej i rolę ID tokenu
  2. Weryfikować ID token na serwerze: dokument discovery, klucze JWKS z pamięcią podręczną i rotacją, podpis RS256, `iss`, `aud`, `exp`, `iat`
  3. Bronić się przed typowymi atakami: token dla innej aplikacji, podmiana algorytmu, zalew nieznanymi kluczami
  4. Bezpiecznie łączyć konta zewnętrzne z istniejącymi kontami po adresie e-mail
  5. Przećwiczyć całość na hoście z lokalnym dostawcą tożsamości, bez kont w Google czy Apple

---

## 1. Jak działa „Zaloguj przez…”

**OpenID Connect** (OIDC) to warstwa tożsamości nad OAuth 2.0. Wiele aplikacji pozwala zalogować się kontem Google czy Apple, a w aplikacji mobilnej przepływ wygląda tak:

1. Aplikacja otwiera stronę logowania dostawcy (systemowe okno przeglądarki albo natywny dialog Sign in with Apple), dołączając swój identyfikator (`client_id`) i jednorazowy sekret PKCE.
2. Użytkownik loguje się **u dostawcy**. Nasza aplikacja nie widzi jego hasła.
3. Dostawca przekierowuje z powrotem do aplikacji z jednorazowym kodem, a aplikacja wymienia go (z sekretem PKCE) na tokeny, w tym **ID token**.
4. Aplikacja wysyła ID token do **naszego** serwera: `POST /api/auth/oidc`.
5. Serwer weryfikuje ID token, znajduje albo zakłada konto i wydaje **własne** tokeny (moduł 4.3).

Na diagramie:

```mermaid
sequenceDiagram
    participant A as Aplikacja
    participant D as Dostawca, np. Google
    participant S as Nasz serwer
    A->>D: strona logowania, client_id i wyzwanie PKCE
    Note over D: użytkownik loguje się u dostawcy
    D-->>A: przekierowanie z jednorazowym kodem
    A->>D: kod i sekret PKCE
    D-->>A: ID token podpisany kluczem dostawcy
    A->>S: POST /api/auth/oidc z ID tokenem
    S->>D: discovery i klucze JWKS, raz, potem z pamięci
    D-->>S: klucze publiczne
    Note over S: podpis, iss, aud, exp, iat<br/>konto znalezione albo nowe
    S-->>A: własna para tokenów jak przy logowaniu hasłem
```

Dostawca i nasz serwer nie rozmawiają ze sobą o konkretnym użytkowniku. Serwer pobiera od dostawcy tylko publiczne klucze, a o użytkowniku dowiaduje się wyłącznie z ID tokenu.

ID token to JWT podpisany kluczem prywatnym dostawcy. Mówi: „ja, dostawca X, zaświadczam, że użytkownik `sub` z adresem `email` zalogował się do aplikacji `aud`, o czasie `iat`, ważne do `exp`”. Serwer sprawdza podpis kluczem **publicznym** dostawcy, który ten publikuje pod adresem z dokumentu discovery.

Kroki 1–3 w aplikacji Flutter załatwiają pakiety takie jak `google_sign_in`, `sign_in_with_apple` czy ogólny `flutter_appauth`. Serwer zajmuje się tylko krokami 4–5 i to one są tematem modułu.

**Pułapka:** aplikacja nie może wysłać serwerowi „zalogowałem się przez Google jako ola@example.com” w zwykłym JSON-ie. Serwer musi dostać **podpisany** ID token i sam go zweryfikować. Wszystko inne da się podrobić `curl`em.

### Co zbudujemy

1. **Lokalny dostawca tożsamości** (sekcja 2): nowy pakiet `taskboard_idp`, który publikuje discovery i klucze JWKS i wydaje ID tokeny podpisane RS256. Dzięki niemu całość działa bez konta w Google.
2. **Weryfikacja na serwerze** (sekcja 3): `OidcVerifier` sprawdza podpis i dane tokenu, a klucze trzyma w pamięci. `AccountService` łączy tożsamość od dostawcy z kontem w nowej tabeli `user_identities`. Endpoint `POST /api/auth/oidc` działa tylko wtedy, gdy OIDC jest skonfigurowane.
3. **Testy** (sekcja 4): ataki z listy kontrolnej i łączenie kont, z dostawcą uruchomionym w tym samym procesie.
4. **Klient** (sekcja 5): metoda `loginWithIdToken` i polecenie CLI `login-oidc`, a potem sprawdzenie wszystkiego na trzech terminalach.

Pliki znane z modułu 4.3 zmieniają się niewiele. Najwięcej, około 40 linii, dochodzi w `accounts.dart`.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Lokalny dostawca tożsamości

Do ćwiczeń nie potrzebujemy Google. Pakiet `taskboard_idp` to minimalny dostawca, który publikuje to samo co prawdziwi: dokument discovery i klucze JWKS. Zamiast strony logowania ma skrót `POST /dev/login`, który od razu zwraca ID token dla podanego adresu. Kod serwera, który weryfikuje token, jest dokładnie taki, jaki weryfikowałby token od Google.

Pakiet dochodzi do workspace (nowa linia `packages/taskboard_idp` w głównym `pubspec.yaml`):

```yaml
# Plik: pubspec.yaml
name: taskboard_workspace
publish_to: none

environment:
  sdk: ^3.14.0

workspace:
  - packages/taskboard_shared
  - packages/taskboard_server
  - packages/taskboard_client
  - packages/taskboard_idp

dev_dependencies:
  lints: ^6.0.0
```

Własny `pubspec.yaml` pakietu jest krótki: `pointycastle` do RSA, `crypto` do skrótu SHA-256, `shelf` i `shelf_router` do serwowania trzech adresów.

```yaml
# Plik: packages/taskboard_idp/pubspec.yaml
name: taskboard_idp
description: Minimalny lokalny dostawca tożsamości OIDC do ćwiczeń (NIE do produkcji).
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  crypto: ^3.0.8
  pointycastle: ^4.0.0
  shelf: ^1.4.3
  shelf_router: ^1.1.5

dev_dependencies:
  test: ^1.25.6
```

Podpis RS256 robi `package:pointycastle` w czystym Darcie. Zmierzyłem: wygenerowanie pary kluczy 2048-bitowych to około 160 ms, podpis około 5 ms, weryfikacja poniżej milisekundy. Sprawdziłem też zgodność z resztą świata: podpis wykonany przez `openssl dgst -sha256 -sign` przechodzi weryfikację w `pointycastle`, więc to standardowe RS256 (RSASSA-PKCS1-v1_5 z SHA-256), takie jak u Google.

Plik `rsa.dart` zbiera całą kryptografię dostawcy w kilku funkcjach:

- `generateRsaKeyPair` tworzy parę kluczy RSA 2048 bitów,
- `rs256Sign` i `rs256Verify` podpisują i weryfikują RS256,
- `publicKeyToJwk` i `publicKeyFromJwk` zamieniają klucz publiczny na JWK i z powrotem (format JWK opisujemy pod kodem).

```dart nocheck
// Plik: packages/taskboard_idp/lib/src/rsa.dart
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

import 'package:pointycastle/export.dart';

/// Identyfikator DigestInfo dla SHA-256 w podpisie RSASSA-PKCS1-v1_5 (RS256).
const _sha256Id = '0609608648016503040201';

/// Nowa para kluczy RSA 2048 bitów.
AsymmetricKeyPair<RSAPublicKey, RSAPrivateKey> generateRsaKeyPair() {
  final seed = Random.secure();
  final random = FortunaRandom()
    ..seed(
      KeyParameter(
        Uint8List.fromList(List.generate(32, (_) => seed.nextInt(256))),
      ),
    );
  final generator = RSAKeyGenerator()
    ..init(
      ParametersWithRandom(
        RSAKeyGeneratorParameters(BigInt.from(65537), 2048, 64),
        random,
      ),
    );
  return generator.generateKeyPair();
}

List<int> rs256Sign(RSAPrivateKey key, List<int> data) {
  final signer = RSASigner(SHA256Digest(), _sha256Id)
    ..init(true, PrivateKeyParameter<RSAPrivateKey>(key));
  return signer.generateSignature(Uint8List.fromList(data)).bytes;
}

bool rs256Verify(RSAPublicKey key, List<int> data, List<int> signature) {
  final verifier = RSASigner(SHA256Digest(), _sha256Id)
    ..init(false, PublicKeyParameter<RSAPublicKey>(key));
  try {
    return verifier.verifySignature(
      Uint8List.fromList(data),
      RSASignature(Uint8List.fromList(signature)),
    );
  } on ArgumentError {
    return false; // podpis o złej długości
  }
}

/// Klucz publiczny jako JWK (RFC 7517): `n` i `e` w Base64url.
Map<String, Object?> publicKeyToJwk(RSAPublicKey key, String kid) => {
  'kty': 'RSA',
  'use': 'sig',
  'alg': 'RS256',
  'kid': kid,
  'n': _b64(_bytes(key.modulus!)),
  'e': _b64(_bytes(key.publicExponent!)),
};

RSAPublicKey? publicKeyFromJwk(Map<String, Object?> jwk) {
  if (jwk case {'kty': 'RSA', 'n': String n, 'e': String e}) {
    return RSAPublicKey(_int(n), _int(e));
  }
  return null;
}

String _b64(List<int> bytes) => base64Url.encode(bytes).replaceAll('=', '');

List<int> _bytes(BigInt value) {
  final hex = value.toRadixString(16);
  final padded = hex.length.isOdd ? '0$hex' : hex;
  return [
    for (var i = 0; i < padded.length; i += 2)
      int.parse(padded.substring(i, i + 2), radix: 16),
  ];
}

BigInt _int(String b64) {
  final bytes = base64Url.decode(base64Url.normalize(b64));
  return bytes.fold(BigInt.zero, (acc, byte) => (acc << 8) | BigInt.from(byte));
}
```

**JWK** (*JSON Web Key*) zapisuje klucz publiczny RSA jako dwie liczby w Base64url: moduł `n` i wykładnik `e`.

Klasa `DevIdentityProvider` to sam dostawca:

- trzyma klucze w mapie `kid` → para kluczy, a `rotateKey()` dodaje nowy klucz i od tej chwili nim podpisuje,
- `discovery()` i `jwks()` zwracają dwa dokumenty, które czyta serwer,
- `issueIdToken` buduje i podpisuje ID token z danymi `iss`, `sub`, `aud`, `email`, `email_verified`, `iat` i `exp`,
- `handler` wystawia to wszystko pod trzema adresami: `/.well-known/openid-configuration`, `/jwks.json` i `POST /dev/login`.

```dart nocheck
// Plik: packages/taskboard_idp/lib/src/provider.dart
import 'dart:convert';

import 'package:crypto/crypto.dart';
import 'package:pointycastle/export.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

import 'rsa.dart';

/// Minimalny dostawca tożsamości w stylu OpenID Connect — do ćwiczeń.
///
/// Udostępnia to, czego potrzebuje serwer weryfikujący ID tokeny: dokument
/// discovery i klucze publiczne (JWKS). Zamiast prawdziwego logowania
/// (formularz, Authorization Code + PKCE) ma skrót `POST /dev/login`, który
/// od razu zwraca podpisany ID token dla podanego adresu.
class DevIdentityProvider {
  final Uri issuer;
  final DateTime Function() _now;
  final _keys = <String, AsymmetricKeyPair<RSAPublicKey, RSAPrivateKey>>{};
  late String _currentKid;
  var _generation = 0;

  DevIdentityProvider(this.issuer, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc()) {
    rotateKey();
  }

  /// Nowy klucz podpisujący. Stary zostaje w JWKS, żeby tokeny wydane
  /// wcześniej dało się jeszcze zweryfikować (tak robią prawdziwi dostawcy).
  void rotateKey() {
    _currentKid = 'klucz-${++_generation}';
    _keys[_currentKid] = generateRsaKeyPair();
  }

  Map<String, Object?> discovery() => {
    'issuer': '$issuer',
    'jwks_uri': '${issuer.resolve('/jwks.json')}',
    'id_token_signing_alg_values_supported': ['RS256'],
  };

  Map<String, Object?> jwks() => {
    'keys': [
      for (final MapEntry(key: kid, value: pair) in _keys.entries)
        publicKeyToJwk(pair.publicKey, kid),
    ],
  };

  /// Podpisany ID token (JWT RS256) dla [email] i aplikacji [audience].
  String issueIdToken({
    required String email,
    required String audience,
    bool emailVerified = true,
    Duration ttl = const Duration(minutes: 5),
  }) {
    final now = _now();
    final header = {'alg': 'RS256', 'typ': 'JWT', 'kid': _currentKid};
    final claims = {
      'iss': '$issuer',
      // Stały identyfikator użytkownika u dostawcy — NIE adres e-mail,
      // który użytkownik może zmienić.
      'sub': sha256.convert(utf8.encode(email)).toString().substring(0, 20),
      'aud': audience,
      'email': email,
      'email_verified': emailVerified,
      'iat': now.millisecondsSinceEpoch ~/ 1000,
      'exp': now.add(ttl).millisecondsSinceEpoch ~/ 1000,
    };
    final input = '${_encode(header)}.${_encode(claims)}';
    final signature = rs256Sign(
      _keys[_currentKid]!.privateKey,
      utf8.encode(input),
    );
    return '$input.${_b64(signature)}';
  }

  Handler get handler {
    final json = {'content-type': 'application/json'};
    return (Router()
          ..get(
            '/.well-known/openid-configuration',
            (Request r) => Response.ok(jsonEncode(discovery()), headers: json),
          )
          ..get(
            '/jwks.json',
            (Request r) => Response.ok(jsonEncode(jwks()), headers: json),
          )
          ..post('/dev/login', (Request request) async {
            final body = jsonDecode(await request.readAsString());
            if (body case {'email': String email, 'audience': String aud}) {
              final token = issueIdToken(
                email: email,
                audience: aud,
                emailVerified: body['email_verified'] != false,
              );
              return Response.ok(
                jsonEncode({'id_token': token}),
                headers: json,
              );
            }
            return Response.badRequest(body: 'Oczekiwano email i audience');
          }))
        .call;
  }

  static String _encode(Object json) => _b64(utf8.encode(jsonEncode(json)));

  static String _b64(List<int> bytes) =>
      base64Url.encode(bytes).replaceAll('=', '');
}
```

Kilka szczegółów, które naśladują prawdziwych dostawców:

- **`kid`** (*key id*) w nagłówku tokenu wskazuje, którym kluczem go podpisano.
- **Rotacja kluczy:** `rotateKey()` dodaje nowy klucz, ale stary zostaje w JWKS, żeby tokeny wydane przed rotacją dało się jeszcze zweryfikować. Google wymienia klucze regularnie.
- **`sub`** to stały identyfikator użytkownika u dostawcy, a **nie** adres e-mail. Użytkownik może zmienić adres w swoim koncie Google, a `sub` się nie zmieni.
  Nasz lokalny dostawca to tu uproszczenie: nie prowadzi kont, więc `sub` wylicza ze skrótu SHA-256 adresu. Ten sam adres daje zawsze ten sam `sub`, a sam adres w `sub` nie widnieje. Zmiana adresu zmieniłaby jednak `sub`, czego prawdziwy dostawca nie robi: nadaje `sub` raz, przy zakładaniu konta. Komentarz w kodzie opisuje zasadę, której serwer musi się trzymać, a nie to, jak lokalny dostawca ją naśladuje.

Biblioteka pakietu eksportuje tylko dostawcę. Program `bin/idp.dart` uruchamia go jako serwer HTTPS na porcie 9443:

```dart nocheck
// Plik: packages/taskboard_idp/lib/taskboard_idp.dart
/// Lokalny dostawca tożsamości do ćwiczeń z OIDC (moduł 4.4).
library;

export 'src/provider.dart';
```

```dart nocheck
// Plik: packages/taskboard_idp/bin/idp.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_idp/taskboard_idp.dart';

/// Uruchomienie: TLS_CERT=certs/server.crt TLS_KEY=certs/server.key
///   dart run taskboard_idp:idp
Future<void> main() async {
  final env = Platform.environment;
  final port = int.parse(env['PORT'] ?? '9443');
  final issuer = Uri.parse(env['ISSUER'] ?? 'https://localhost:$port');
  final context = SecurityContext()
    ..useCertificateChain(env['TLS_CERT'] ?? 'certs/server.crt')
    ..usePrivateKey(env['TLS_KEY'] ?? 'certs/server.key');

  final provider = DevIdentityProvider(issuer);
  final server = await shelf_io.serve(
    const Pipeline().addMiddleware(logRequests()).addHandler(provider.handler),
    InternetAddress.loopbackIPv4,
    port,
    securityContext: context,
  );
  print('Dostawca tożsamości: $issuer (port ${server.port})');
}
```

Dostawca działa po HTTPS z certyfikatem z modułu 4.1, bo klucze, którym serwer ufa, muszą przychodzić bezpiecznym kanałem. Gdyby atakujący mógł podmienić odpowiedź `jwks.json`, podpisałby dowolny token własnym kluczem.

Dwa testy pakietu sprawdzają, że ID token da się zweryfikować kluczem opublikowanym w JWKS pod tym samym `kid` i że po rotacji w JWKS są oba klucze:

```dart nocheck
// Plik: packages/taskboard_idp/test/idp_test.dart
import 'dart:convert';

import 'package:taskboard_idp/src/rsa.dart';
import 'package:taskboard_idp/taskboard_idp.dart';
import 'package:test/test.dart';

void main() {
  test('ID token podpisany kluczem opublikowanym w JWKS', () {
    final idp = DevIdentityProvider(Uri.parse('https://idp.test'));
    final token = idp.issueIdToken(email: 'a@example.com', audience: 'app');
    final [header, claims, signature] = token.split('.');
    final kid = (jsonDecode(
      utf8.decode(base64Url.decode(base64Url.normalize(header))),
    ) as Map)['kid'];
    final jwk = ((idp.jwks()['keys'] as List).single as Map<String, Object?>);
    expect(jwk['kid'], kid);
    expect(
      rs256Verify(
        publicKeyFromJwk(jwk)!,
        utf8.encode('$header.$claims'),
        base64Url.decode(base64Url.normalize(signature)),
      ),
      isTrue,
    );
  });

  test('rotacja zostawia stary klucz w JWKS', () {
    final idp = DevIdentityProvider(Uri.parse('https://idp.test'))..rotateKey();
    expect(
      [for (final k in idp.jwks()['keys'] as List) (k as Map)['kid']],
      ['klucz-1', 'klucz-2'],
    );
  });
}
```

## 3. Weryfikacja ID tokenu na serwerze

Serwer potrzebuje dwóch nowych zależności: `pointycastle` do weryfikacji podpisu RSA i `http` do pobierania kluczy od dostawcy. `taskboard_idp` trafia tylko do zależności deweloperskich, bo korzystają z niego wyłącznie testy:

```bash
cd packages/taskboard_server && dart pub add pointycastle http && dart pub add dev:taskboard_idp && cd ../..
```

(W `pubspec.yaml` serwera zamień wpis `taskboard_idp` na `taskboard_idp: ^0.1.0`, tak jak przy `taskboard_shared` w module 0.3.)

Weryfikację robi nowa klasa `OidcVerifier` w pliku `oidc.dart`. Jeden obiekt obsługuje jednego dostawcę (`issuer`) i jedną naszą aplikację (`audience`). Wynikiem udanej weryfikacji jest `OidcIdentity`: wystawca, `sub`, adres e-mail i informacja, czy dostawca ten adres potwierdził. Weryfikacja ma trzy etapy, omówione niżej na fragmentach: nagłówek i podpis, dane tokenu oraz klucze dostawcy.

Najpierw nagłówek. Tak jak w module 4.3, algorytm wybiera serwer, nie token. Akceptujemy tylko RS256 i tylko token, który wskazuje klucz przez `kid`:

```dart nocheck
      if (header case {'alg': 'RS256', 'kid': String kid}) {
        final key = await _key(kid);
        if (key == null) return null;
        final signed = utf8.encode('${parts[0]}.${parts[1]}');
        final signature = base64Url.decode(base64Url.normalize(parts[2]));
        if (!_verifyRs256(key, signed, signature)) return null;
        return _identity(_decode(parts[1]));
      }
```

Dopiero po sprawdzeniu podpisu odczytujemy dane. Jeden wzorzec z warunkiem `when` sprawdza, że są wszystkie potrzebne pola i że mają właściwe wartości:

```dart nocheck
        when iss == '$issuer' &&
            (aud == audience || (aud is List && aud.contains(audience))) &&
            time(exp).isAfter(now.subtract(clockSkew)) &&
            time(iat).isBefore(now.add(clockSkew))) {
```

`aud` może być napisem albo listą napisów (token wydany kilku odbiorcom), więc obsługujemy obie postacie. Zegary dostawcy i serwera nigdy nie są idealnie zgodne, dlatego `exp` i `iat` porównujemy z tolerancją `clockSkew` (domyślnie minuta). Brak `email_verified` znaczy „niepotwierdzony”: `claims['email_verified'] == true`.

Klucze dostawcy trzymamy w pamięci. Nieznany `kid` powoduje ponowne pobranie, ale nie częściej niż raz na `refetchInterval` (szczegóły pod listą kontrolną):

```dart nocheck
  Future<RSAPublicKey?> _key(String kid) async {
    if (_keys[kid] case final key?) return key;
    final fetchedAt = _fetchedAt;
    if (fetchedAt != null && _now().difference(fetchedAt) < refetchInterval) {
      return null; // nieznany klucz, a dopiero co pobieraliśmy JWKS
    }
    await _fetchKeys();
    return _keys[kid];
  }
```

`_fetchKeys` czyta dokument discovery, sprawdza, czy `issuer` w nim zgadza się z oczekiwanym, i dopiero wtedy pobiera JWKS spod `jwks_uri`. Oba żądania mają limit czasu 5 sekund. Gdy dostawca nie odpowiada, logowanie kończy się błędem, zamiast wisieć.

Warto wiedzieć, jakim błędem. `verify` łapie tylko `FormatException`, czyli zepsuty token albo dziwną odpowiedź dostawcy. `TimeoutException` i błąd sieci (`http.ClientException`) przechodzą dalej, a ogólny `catch` w `errorHandling` z modułu 2.3 zamienia je na `500`. To świadomy wybór. Niedostępny dostawca to awaria po naszej stronie, a nie zły token. Gdyby `verify` zwracał wtedy `null`, użytkownik dostałby mylące `401` („nieprawidłowy token”), a w logach nie byłoby śladu awarii. Dokładniejszy byłby kod `503 Service Unavailable`, ale do tego potrzebna jest osobna klasa błędu, a w tym kursie nie jest nam potrzebna. Przez minutę po nieudanym pobraniu (`refetchInterval`) weryfikator nie odpytuje dostawcy ponownie, więc tokeny z nieznanym `kid` dostają wtedy `401`.

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/auth/oidc.dart</code> (163 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/oidc.dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:http/http.dart' as http;
import 'package:pointycastle/export.dart';

/// Tożsamość potwierdzona przez zewnętrznego dostawcę.
final class OidcIdentity {
  final String issuer;
  final String subject;
  final String email;
  final bool emailVerified;

  const OidcIdentity({
    required this.issuer,
    required this.subject,
    required this.email,
    required this.emailVerified,
  });
}

/// Weryfikuje ID tokeny (JWT RS256) jednego dostawcy OpenID Connect.
///
/// Klucze publiczne pobiera z JWKS wskazanego w dokumencie discovery
/// i trzyma w pamięci. Nieznany `kid` (dostawca wymienił klucz) powoduje
/// ponowne pobranie, ale nie częściej niż raz na [refetchInterval].
class OidcVerifier {
  final Uri issuer;
  final String audience;
  final http.Client _http;
  final DateTime Function() _now;
  final Duration clockSkew;
  final Duration refetchInterval;

  Map<String, RSAPublicKey> _keys = {};
  DateTime? _fetchedAt;

  OidcVerifier({
    required this.issuer,
    required this.audience,
    required http.Client client,
    DateTime Function()? now,
    this.clockSkew = const Duration(minutes: 1),
    this.refetchInterval = const Duration(minutes: 1),
  }) : _http = client,
       _now = now ?? (() => DateTime.now().toUtc());

  /// Tożsamość z poprawnego tokenu albo `null`.
  Future<OidcIdentity?> verify(String idToken) async {
    final parts = idToken.split('.');
    if (parts.length != 3) return null;
    try {
      final header = _decode(parts[0]);
      // Tylko RS256 i tylko klucze z JWKS. Token z "alg": "HS256" i kluczem
      // publicznym użytym jako sekret HMAC (atak „pomylenia algorytmów”)
      // nie ma tu jak przejść.
      if (header case {'alg': 'RS256', 'kid': String kid}) {
        final key = await _key(kid);
        if (key == null) return null;
        final signed = utf8.encode('${parts[0]}.${parts[1]}');
        final signature = base64Url.decode(base64Url.normalize(parts[2]));
        if (!_verifyRs256(key, signed, signature)) return null;
        return _identity(_decode(parts[1]));
      }
      return null;
    } on FormatException {
      return null;
    }
  }

  OidcIdentity? _identity(Map<String, Object?> claims) {
    final now = _now();
    DateTime time(int seconds) =>
        DateTime.fromMillisecondsSinceEpoch(seconds * 1000, isUtc: true);
    if (claims
        case {
          'iss': final String iss,
          'sub': final String sub,
          'aud': final Object aud,
          'exp': final int exp,
          'iat': final int iat,
          'email': final String email,
        }
        when iss == '$issuer' &&
            (aud == audience || (aud is List && aud.contains(audience))) &&
            time(exp).isAfter(now.subtract(clockSkew)) &&
            time(iat).isBefore(now.add(clockSkew))) {
      return OidcIdentity(
        issuer: iss,
        subject: sub,
        email: email,
        emailVerified: claims['email_verified'] == true,
      );
    }
    return null;
  }

  Future<RSAPublicKey?> _key(String kid) async {
    if (_keys[kid] case final key?) return key;
    final fetchedAt = _fetchedAt;
    if (fetchedAt != null && _now().difference(fetchedAt) < refetchInterval) {
      return null; // nieznany klucz, a dopiero co pobieraliśmy JWKS
    }
    await _fetchKeys();
    return _keys[kid];
  }

  Future<void> _fetchKeys() async {
    _fetchedAt = _now();
    final discovery = await _getJson(
      issuer.resolve('/.well-known/openid-configuration'),
    );
    if (discovery
        case {'issuer': final String iss, 'jwks_uri': final String uri}
        when iss == '$issuer') {
      final jwks = await _getJson(Uri.parse(uri));
      _keys = {
        if (jwks case {'keys': final List<Object?> keys})
          for (final jwk in keys)
            if (jwk case {
              'kty': 'RSA',
              'kid': final String kid,
              'n': final String n,
              'e': final String e,
            })
              kid: RSAPublicKey(_int(n), _int(e)),
      };
    }
  }

  Future<Map<String, Object?>> _getJson(Uri uri) async {
    final response = await _http.get(uri).timeout(const Duration(seconds: 5));
    if (response.statusCode != 200) {
      throw FormatException('${response.statusCode} z $uri');
    }
    return jsonDecode(response.body) as Map<String, Object?>;
  }

  static bool _verifyRs256(RSAPublicKey key, List<int> data, List<int> sig) {
    final verifier = RSASigner(SHA256Digest(), '0609608648016503040201')
      ..init(false, PublicKeyParameter<RSAPublicKey>(key));
    try {
      return verifier.verifySignature(
        Uint8List.fromList(data),
        RSASignature(Uint8List.fromList(sig)),
      );
    } on ArgumentError {
      return false;
    }
  }

  static Map<String, Object?> _decode(String part) => switch (jsonDecode(
    utf8.decode(base64Url.decode(base64Url.normalize(part))),
  )) {
    final Map<String, Object?> map => map,
    _ => throw const FormatException('Oczekiwano obiektu JSON'),
  };

  static BigInt _int(String b64) => base64Url
      .decode(base64Url.normalize(b64))
      .fold(BigInt.zero, (acc, byte) => (acc << 8) | BigInt.from(byte));
}
```

</details>

Lista kontrolna weryfikacji:

| Sprawdzenie | Co bez niego |
|-------------|--------------|
| `alg` = `RS256` | **Pomylenie algorytmów:** atakujący ustawia `"alg": "HS256"` i podpisuje token HMAC-iem, używając jako sekretu… publicznego klucza dostawcy, który każdy może pobrać. Biblioteka, która ślepo słucha `alg`, uzna podpis za poprawny. |
| podpis kluczem z JWKS po `kid` | dowolny token przechodzi |
| `iss` = skonfigurowany dostawca | token od innego dostawcy (albo własnego, postawionego przez atakującego) |
| `aud` = nasz `client_id` | **„Zastępca”:** ID token wydany dla innej aplikacji (np. gry, w której użytkownik też logował się przez Google) działa u nas. Twórca złośliwej aplikacji zbiera tokeny swoich użytkowników i loguje się nimi do twojego serwisu. |
| `exp` (z tolerancją 1 min) | przechwycony token działa w nieskończoność |
| `iat` niezbyt w przyszłości | token z zegarem dostawcy „z przyszłości” (sygnał manipulacji) |

**Klucze i ich rotacja.** Pobieranie JWKS przy każdym logowaniu byłoby wolne i obciążałoby dostawcę, więc klucze trzymamy w pamięci. Gdy przyjdzie token z nieznanym `kid` (dostawca wymienił klucz), pobieramy JWKS ponownie, ale **nie częściej niż raz na minutę**. Bez tego limitu każdy mógłby zasypywać nas tokenami z losowymi `kid`, a my za każdym razem odpytywalibyśmy dostawcę: nasz serwer stałby się narzędziem ataku na niego, a dostawca mógłby zablokować nasz adres.

### Łączenie kont

Zweryfikowany token mówi, kim użytkownik jest **u dostawcy**. Trzeba jeszcze ustalić, które to konto **u nas**. Piąty krok migracji dodaje tabelę powiązań:

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX refresh_tokens_by_session ON refresh_tokens (session_id);
   ''',
+
+  // 5: konta zewnętrznych dostawców tożsamości (OIDC)
+  '''
+  CREATE TABLE user_identities (
+    issuer TEXT NOT NULL,
+    subject TEXT NOT NULL,
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    PRIMARY KEY (issuer, subject)
+  ) STRICT;
+  CREATE INDEX user_identities_by_user ON user_identities (user_id);
+  ''',
 ];
```

Klucz główny to para (`issuer`, `subject`), bo `sub` jest unikalny tylko u jednego dostawcy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (146 linii)</summary>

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

`user_identities` wiąże parę (`iss`, `sub`) z kontem. Ten sam użytkownik może mieć hasło i kilka powiązanych dostawców. `AccountService.loginWithIdentity` rozważa trzy przypadki:

1. **Para (`iss`, `sub`) jest już powiązana:** to ten użytkownik, niezależnie od adresu w tokenie.
2. **Adres e-mail pasuje do istniejącego konta:** powiązanie, ale **tylko** gdy dostawca potwierdził adres (`email_verified: true`). Bez tego warunku atakujący zakłada u jakiegoś dostawcy konto z adresem ofiary (bez potwierdzenia) i loguje się na jej konto w tablicy zadań.
3. **Nowy użytkownik:** konto z potwierdzonym adresem i bez hasła. Skrót `'!'` nie ma formatu PHC, więc `verify` zawsze zwraca `false`. Hasło można ustawić resetem, bo użytkownik ma dostęp do skrzynki.

Metoda działa w jednej transakcji: nowe konto i jego powiązanie powstają razem albo wcale. Wynik `null` oznacza niepotwierdzony adres, a endpoint zamieni go na `401`. Przy powiązaniu z istniejącym kontem metoda ustawia też `email_verified = 1`, bo dostawca właśnie ten adres potwierdził.

Plik `packages/taskboard_server/lib/src/auth/accounts.dart`:

```diff
 import 'mailer.dart';
+import 'oidc.dart';
 import 'passwords.dart';
@@ … @@
     return LoginSucceeded(_user(row));
   }
 
+  /// Konto dla tożsamości od zewnętrznego dostawcy: istniejące powiązanie,
+  /// konto z tym samym (potwierdzonym!) adresem albo nowe konto.
+  /// `null`, gdy dostawca nie potwierdził adresu e-mail.
+  User? loginWithIdentity(OidcIdentity identity) => _db.transaction(() {
+    final linked = _db.select(
+      'SELECT u.* FROM user_identities i JOIN users u ON u.id = i.user_id '
+      'WHERE i.issuer = ? AND i.subject = ?',
+      [identity.issuer, identity.subject],
+    ).firstOrNull;
+    if (linked != null) return _user(linked);
+
+    // Łączenie po adresie e-mail tylko wtedy, gdy dostawca go potwierdził.
+    // Inaczej ktoś mógłby założyć u dostawcy konto z cudzym adresem
+    // i przejąć konto w tablicy zadań.
+    if (!identity.emailVerified) return null;
+    final email = normalizeEmail(identity.email);
+    final existing = _userByEmail(email);
+    final int userId;
+    if (existing != null) {
+      userId = existing.id;
+      _db.execute('UPDATE users SET email_verified = 1 WHERE id = ?', [userId]);
+    } else {
+      // Konto bez hasła: skrót '!' nie pasuje do żadnego hasła. Hasło
+      // można później ustawić przez reset hasła.
+      _db.execute(
+        "INSERT INTO users (email, password_hash, email_verified, created_at) "
+        "VALUES (?, '!', 1, ?)",
+        [email, dateToJson(_now())],
+      );
+      userId = _db.lastInsertRowId;
+    }
+    _db.execute(
+      'INSERT INTO user_identities (issuer, subject, user_id) VALUES (?, ?, ?)',
+      [identity.issuer, identity.subject, userId],
+    );
+    return userById(userId);
+  });
+
   User? userById(int id) => _db
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/auth/accounts.dart</code> (282 linii)</summary>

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

### Endpoint i konfiguracja

Logowanie przez dostawcę jest opcjonalne. Włączają je zmienne środowiskowe:

| Zmienna | Znaczenie |
|---------|-----------|
| `OIDC_ISSUER` | adres dostawcy (np. `https://localhost:9443`); bez niej logowanie OIDC jest wyłączone |
| `OIDC_CLIENT_ID` | identyfikator naszej aplikacji u dostawcy, czyli oczekiwane `aud` (domyślnie `taskboard`) |
| `OIDC_CA` | certyfikat CA dostawcy, gdy nie jest publiczny (lokalnie: `certs/ca.crt`) |

`ServerConfig` dostaje trzy odpowiadające im pola. Adres dostawcy jest typu `Uri`, więc wartość, której nie da się odczytać jako adres, przerywa start serwera:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final String? tokenSecret;
 
+  /// Dostawca tożsamości OIDC (opcjonalny): wystawca, identyfikator naszej
+  /// aplikacji u dostawcy i ewentualny certyfikat CA dostawcy (moduł 4.1).
+  final Uri? oidcIssuer;
+  final String oidcClientId;
+  final String? oidcCa;
+
   bool get tls => tlsCert != null;
@@ … @@
     this.tokenSecret,
+    this.oidcIssuer,
+    this.oidcClientId = 'taskboard',
+    this.oidcCa,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ … @@
   /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
-  /// i `TOKEN_SECRET`.
+  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID` i `OIDC_CA`.
@@ fromEnvironment @@
       tokenSecret: tokenSecret,
+      oidcIssuer: switch (text('OIDC_ISSUER')) {
+        null => null,
+        final value =>
+          Uri.tryParse(value) ??
+              (throw FormatException('OIDC_ISSUER musi być adresem', value)),
+      },
+      oidcClientId: text('OIDC_CLIENT_ID') ?? 'taskboard',
+      oidcCa: text('OIDC_CA'),
     );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (130 linii)</summary>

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

  /// Dostawca tożsamości OIDC (opcjonalny): wystawca, identyfikator naszej
  /// aplikacji u dostawcy i ewentualny certyfikat CA dostawcy (moduł 4.1).
  final Uri? oidcIssuer;
  final String oidcClientId;
  final String? oidcCa;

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID` i `OIDC_CA`.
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
    );
  }
}
```

</details>

Z konfiguracji weryfikator buduje nowa funkcja `oidcVerifierFor`. Bez `OIDC_ISSUER` zwraca `null`, czyli OIDC jest wyłączone. Z `OIDC_CA` klient HTTP ufa dodatkowo lokalnemu CA, obok publicznych urzędów certyfikacji. Dzięki osobnemu plikowi `oidc.dart` nie zależy od `dart:io` ani od konfiguracji serwera:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/oidc_setup.dart
import 'dart:io';

import 'package:http/io_client.dart';

import '../config.dart';
import 'oidc.dart';

/// Weryfikator OIDC z konfiguracji albo `null`, gdy OIDC jest wyłączone.
OidcVerifier? oidcVerifierFor(ServerConfig config) {
  final issuer = config.oidcIssuer;
  if (issuer == null) return null;
  final context = SecurityContext(withTrustedRoots: true);
  if (config.oidcCa case final ca?) {
    context.setTrustedCertificates(ca); // lokalne CA dostawcy (moduł 4.1)
  }
  return OidcVerifier(
    issuer: issuer,
    audience: config.oidcClientId,
    client: IOClient(HttpClient(context: context)),
  );
}
```

Sam endpoint dochodzi do `addLoginRoutes`, obok logowania hasłem. Funkcja dostaje opcjonalny parametr nazwany `oidc`, a trasa `/auth/oidc` powstaje tylko wtedy, gdy weryfikator istnieje. Handler ma trzy kroki: weryfikacja tokenu, znalezienie albo założenie konta, nowa sesja. Oba błędy to `401`, ale z różnymi komunikatami: zły token to co innego niż niepotwierdzony adres.

Plik `packages/taskboard_server/lib/src/routes/session_routes.dart`:

```diff
 import '../auth/accounts.dart';
+import '../auth/oidc.dart';
 import '../auth/sessions.dart';
@@ … @@
-/// Publiczne: logowanie i odświeżanie tokenów.
+/// Publiczne: logowanie (hasłem albo ID tokenem dostawcy) i odświeżanie.
 void addLoginRoutes(
   Router api,
   AccountService accounts,
-  SessionService sessions,
-) {
+  SessionService sessions, {
+  OidcVerifier? oidc,
+}) {
+  if (oidc != null) {
+    api.methods('/auth/oidc', {
+      'POST': (Request request) async {
+        final body = await readBody(request, OidcLoginRequest.fromJson);
+        final identity = await oidc.verify(body.idToken);
+        if (identity == null) {
+          throw const Unauthorized('Nieprawidłowy token dostawcy tożsamości');
+        }
+        final user = accounts.loginWithIdentity(identity);
+        if (user == null) {
+          throw const Unauthorized('Dostawca nie potwierdził adresu e-mail');
+        }
+        return jsonResponse(sessions.start(user.id, body.device).toJson());
+      },
+    });
+  }
   api
     ..methods('/auth/login', {
```

Od `sessions.start` dalej wszystko jest jak przy logowaniu hasłem: ta sama para tokenów, ta sama rotacja i to samo wylogowanie z modułu 4.3.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/session_routes.dart</code> (111 linii)</summary>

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

</details>

`POST /api/auth/oidc` istnieje tylko wtedy, gdy OIDC jest skonfigurowane. Dlatego nie ma go w specyfikacji OpenAPI (test zgodności z modułu 2.4 sprawdza trasy na serwerze bez OIDC).

Weryfikator przechodzi przez `buildHandler` do `addLoginRoutes` jako parametr opcjonalny, więc dotychczasowe wywołania, w tym testy, działają bez zmian:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'auth/accounts.dart';
+import 'auth/oidc.dart';
 import 'auth/sessions.dart';
@@ buildHandler(...) @@
   required SessionService sessions,
+  OidcVerifier? oidc,
   String? publicDir,
@@ … @@
   addAuthRoutes(api, accounts);
-  addLoginRoutes(api, accounts, sessions);
+  addLoginRoutes(api, accounts, sessions, oidc: oidc);
   api.mount(
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (96 linii)</summary>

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
  OidcVerifier? oidc,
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

Biblioteka pakietu eksportuje `OidcVerifier` (potrzebny testom) i `oidcVerifierFor` (potrzebna przy starcie):

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/auth/jwt.dart';
+export 'src/auth/oidc.dart' show OidcVerifier;
+export 'src/auth/oidc_setup.dart';
 export 'src/auth/passwords.dart' show PasswordHasher;
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (19 linii)</summary>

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
```

</details>

Przy starcie serwer tworzy weryfikator z konfiguracji i przekazuje go dalej:

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart` (w obu tak samo):

```diff
       loadOrCreateSecret(config.tokenSecret, '${config.dataDir}/token.secret'),
     ),
   );
+  final oidc = oidcVerifierFor(config);
@@ … @@
     sessions: sessions,
+    oidc: oidc,
     publicDir: config.publicDir,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (86 linii)</summary>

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
  final oidc = oidcVerifierFor(config);
  final handler = buildHandler(
    repository: SqliteRepository(db),
    attachments: AttachmentStore(config.dataDir),
    accounts: accounts,
    sessions: sessions,
    oidc: oidc,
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (54 linii)</summary>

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
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    accounts: accounts,
    sessions: sessions,
    oidc: oidc,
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

`pubspec.yaml` serwera po poleceniu `dart pub add` z początku sekcji i ręcznej zmianie wpisu `taskboard_idp`:

```yaml
# Plik: packages/taskboard_server/pubspec.yaml
name: taskboard_server
description: Serwer HTTP tablicy zadań.
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  crypto: ^3.0.8
  cryptography: ^2.9.0
  http: ^1.6.0
  image: ^4.13.1
  mime: ^2.1.0
  pointycastle: ^4.0.0
  shelf: ^1.4.3
  shelf_multipart: ^2.0.2
  shelf_router: ^1.1.5
  shelf_static: ^1.2.0
  sqlite3: ^3.9.2
  taskboard_shared: ^0.1.0

dev_dependencies:
  hotreloader: ^4.4.0
  taskboard_idp: ^0.1.0
  test: ^1.25.6
```

Model żądania w pakiecie wspólnym (na końcu `auth.dart`). Ma tylko ID token i nazwę urządzenia, tak jak `LoginRequest` ma dane logowania i nazwę urządzenia:

Plik `packages/taskboard_shared/lib/src/auth.dart`:

```diff
     'current': current,
   };
 }
+
+/// Logowanie ID tokenem od zewnętrznego dostawcy tożsamości.
+final class OidcLoginRequest {
+  final String idToken;
+  final String device;
+
+  const OidcLoginRequest(this.idToken, {this.device = 'nieznane urządzenie'});
+
+  factory OidcLoginRequest.fromJson(Map<String, Object?> json) =>
+      switch (json) {
+        {'idToken': String idToken} => OidcLoginRequest(
+          idToken,
+          device: json['device'] as String? ?? 'nieznane urządzenie',
+        ),
+        _ => throw FormatException('Oczekiwano {"idToken"}', json),
+      };
+
+  Map<String, Object?> toJson() => {'idToken': idToken, 'device': device};
+}
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/auth.dart</code> (229 linii)</summary>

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

/// Logowanie ID tokenem od zewnętrznego dostawcy tożsamości.
final class OidcLoginRequest {
  final String idToken;
  final String device;

  const OidcLoginRequest(this.idToken, {this.device = 'nieznane urządzenie'});

  factory OidcLoginRequest.fromJson(Map<String, Object?> json) =>
      switch (json) {
        {'idToken': String idToken} => OidcLoginRequest(
          idToken,
          device: json['device'] as String? ?? 'nieznane urządzenie',
        ),
        _ => throw FormatException('Oczekiwano {"idToken"}', json),
      };

  Map<String, Object?> toJson() => {'idToken': idToken, 'device': device};
}
```

</details>

## 4. Testy

Dostawca działa w tym samym procesie co test: `clientFor(idp.handler)` (moduł 2.3) zamienia jego handler w klienta HTTP. Licznik żądań do `jwks.json` sprawdza pamięć podręczną i limit ponownego pobierania.

Pomocnik `testHandler` dostaje opcjonalny weryfikator i przekazuje go do `buildHandler`:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   SessionService? sessions,
+  OidcVerifier? oidc,
   Mailer? mailer,
@@ … @@
     sessions: sessions ?? testSessions(database),
+    oidc: oidc,
     publicDir: publicDir,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (102 linii)</summary>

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
    oidc: oidc,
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

Testy OIDC mają dwie grupy. `weryfikacja ID tokenu` woła `OidcVerifier` bezpośrednio i przechodzi przez listę kontrolną z sekcji 3: zły `aud`, obcy wystawca z własnym kluczem, wygasły token, zmienione dane, podmiana algorytmu na HS256, rotacja kluczy i zalew nieznanymi `kid`. `POST /api/auth/oidc` sprawdza przez HTTP trzy przypadki łączenia kont, w tym próbę przejęcia konta niepotwierdzonym adresem:

```dart nocheck
// Plik: packages/taskboard_server/test/oidc_test.dart
import 'dart:convert';

import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:shelf/shelf.dart';
import 'package:taskboard_idp/taskboard_idp.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

final issuer = Uri.parse('https://idp.test');

String b64(Object json) =>
    base64Url.encode(utf8.encode(jsonEncode(json))).replaceAll('=', '');

void main() {
  late DevIdentityProvider idp;
  late OidcVerifier verifier;
  late int jwksFetches;
  var clock = DateTime.utc(2026, 12, 3, 12);

  setUp(() {
    clock = DateTime.utc(2026, 12, 3, 12);
    idp = DevIdentityProvider(issuer, now: () => clock);
    jwksFetches = 0;
    final provider = clientFor(idp.handler);
    verifier = OidcVerifier(
      issuer: issuer,
      audience: 'taskboard',
      now: () => clock,
      client: MockClient((request) async {
        if (request.url.path == '/jwks.json') jwksFetches++;
        return http.Response.fromStream(
          await provider.send(http.Request(request.method, request.url)),
        );
      }),
    );
  });

  String token({String aud = 'taskboard', bool verified = true}) =>
      idp.issueIdToken(
        email: 'Ola@Example.com',
        audience: aud,
        emailVerified: verified,
      );

  group('weryfikacja ID tokenu', () {
    test('poprawny token: tożsamość z dostawcy', () async {
      final identity = await verifier.verify(token());
      expect(identity?.issuer, '$issuer');
      expect(identity?.email, 'Ola@Example.com');
      expect(identity?.emailVerified, isTrue);
      expect(identity?.subject, hasLength(20));
    });

    test('token dla innej aplikacji (aud)', () async {
      expect(await verifier.verify(token(aud: 'inna-aplikacja')), isNull);
    });

    test('token innego wystawcy z innym kluczem', () async {
      final other = DevIdentityProvider(Uri.parse('https://zly.test'));
      final foreign = other.issueIdToken(
        email: 'ola@example.com',
        audience: 'taskboard',
      );
      expect(await verifier.verify(foreign), isNull);
    });

    test('wygasły token', () async {
      final t = token();
      clock = clock.add(const Duration(minutes: 10));
      expect(await verifier.verify(t), isNull);
    });

    test('zmienione dane unieważniają podpis', () async {
      final parts = token().split('.');
      final claims = jsonDecode(
        utf8.decode(base64Url.decode(base64Url.normalize(parts[1]))),
      ) as Map<String, Object?>;
      claims['email'] = 'szef@example.com';
      final forged = '${parts[0]}.${b64(claims)}.${parts[2]}';
      expect(await verifier.verify(forged), isNull);
    });

    test('podmiana algorytmu na HS256 jest odrzucana', () async {
      final parts = token().split('.');
      final header = b64({'alg': 'HS256', 'kid': 'klucz-1'});
      expect(await verifier.verify('$header.${parts[1]}.${parts[2]}'), isNull);
    });

    test('rotacja kluczy: nowy kid powoduje ponowne pobranie JWKS', () async {
      expect(await verifier.verify(token()), isNotNull);
      clock = clock.add(const Duration(minutes: 2));
      idp.rotateKey();
      expect(await verifier.verify(token()), isNotNull);
      expect(jwksFetches, 2);
    });

    test('nieznane kid nie zasypuje dostawcy żądaniami', () async {
      await verifier.verify(token());
      final parts = token().split('.');
      for (var i = 0; i < 5; i++) {
        final header = b64({'alg': 'RS256', 'kid': 'nieznany-$i'});
        expect(
          await verifier.verify('$header.${parts[1]}.${parts[2]}'),
          isNull,
        );
      }
      expect(jwksFetches, 1);
    });
  });

  group('POST /api/auth/oidc', () {
    late Handler handler;

    setUp(() => handler = testHandler(oidc: verifier));

    Future<(int, Map<String, Object?>?)> post(
      String path,
      Map<String, Object?> body,
    ) async {
      final response = await handler(
        Request(
          'POST',
          Uri.parse('http://localhost/api/auth/$path'),
          headers: {'content-type': 'application/json'},
          body: jsonEncode(body),
        ),
      );
      final text = await response.readAsString();
      return (
        response.statusCode,
        text.isEmpty ? null : jsonDecode(text) as Map<String, Object?>,
      );
    }

    test('nowe konto, a potem ten sam użytkownik', () async {
      final (status, tokens) = await post('oidc', {'idToken': token()});
      expect(status, 200);
      expect(tokens, contains('accessToken'));
      expect((await post('oidc', {'idToken': token()})).$1, 200);
    });

    test('konto bez hasła: logowanie hasłem się nie udaje', () async {
      await post('oidc', {'idToken': token()});
      final (status, _) = await post('login', {
        'email': 'ola@example.com',
        'password': '!',
      });
      expect(status, 401);
    });

    test('potwierdzony adres łączy się z istniejącym kontem', () async {
      await post('register', {
        'email': 'ola@example.com',
        'password': 'hasło oli 123',
      });
      expect((await post('oidc', {'idToken': token()})).$1, 200);
      // Hasło nadal działa: to jedno konto z dwiema metodami logowania.
      final (status, _) = await post('login', {
        'email': 'ola@example.com',
        'password': 'hasło oli 123',
      });
      expect(status, 200);
    });

    test('niepotwierdzony adres nie przejmuje istniejącego konta', () async {
      await post('register', {
        'email': 'ola@example.com',
        'password': 'hasło oli 123',
      });
      final (status, body) = await post('oidc', {
        'idToken': token(verified: false),
      });
      expect(status, 401);
      expect(body!['detail'], 'Dostawca nie potwierdził adresu e-mail');
    });
  });
}
```

Wynik testów serwera:

```
00:05 +143: All tests passed!
```

I testów pakietu `taskboard_idp`:

```
00:00 +2: All tests passed!
```

## 5. Klient i sprawdzenie na żywo

W kliencie dochodzi jedna metoda, `loginWithIdToken`, zbudowana jak `login`: wysyła żądanie i zapisuje otrzymaną parę tokenów. Ścieżka `/auth/oidc` trafia też na listę tras, po których `401` nie uruchamia odświeżania tokenów (moduł 4.3, sekcja 6). Zły ID token to odpowiedź ostateczna:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
   );
 
+  /// Logowanie ID tokenem od zewnętrznego dostawcy tożsamości.
+  Future<void> loginWithIdToken(OidcLoginRequest request) async => tokens.write(
+    TokenPair.fromJson(
+      await _send('POST', '$apiPrefix/auth/oidc', request.toJson())
+          as Map<String, Object?>,
+    ),
+  );
+
   /// Wylogowuje bieżące urządzenie. Tokeny znikają lokalnie nawet wtedy,
@@ _sendRequest(...) @@
     final retryable = !{
       '$apiPrefix/auth/login',
+      '$apiPrefix/auth/oidc',
       '$apiPrefix/auth/refresh',
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (300 linii)</summary>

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
      '$apiPrefix/auth/oidc',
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

CLI dostaje polecenie `login-oidc` i opcję `--idp` z adresem dostawcy. Prawdziwa aplikacja przeszłaby przez stronę logowania dostawcy (kroki 1–3 z sekcji 1). CLI zamiast tego prosi lokalnego dostawcę o token przez skrót `/dev/login`, a dalej postępuje jak aplikacja: wysyła ID token do serwera. Z dostawcą łączy się osobnym klientem z `httpClient`, z tą samą opcją `--ca` co do serwera, bo oba używają certyfikatów z modułu 4.1:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
+import 'dart:convert';
 import 'dart:io';
@@ … @@
                                zaloguj (hasło ze standardowego wejścia)
+  login-oidc <e-mail> [--idp=URL]
+                               zaloguj przez lokalnego dostawcę tożsamości
   logout | logout-all          wyloguj to urządzenie | wszystkie
@@ … @@
     ..addOption('version')
+    ..addOption('idp', defaultsTo: 'https://localhost:9443')
     ..addOption('device', defaultsTo: 'CLI (${Platform.localHostname})');
@@ run(...) @@
       print('Zalogowano jako ${normalizeEmail(email)}');
+    case ['login-oidc', final email]:
+      // Prawdziwa aplikacja otworzyłaby stronę logowania dostawcy
+      // (Authorization Code + PKCE). Lokalny dostawca ma skrót /dev/login.
+      final idp = httpClient(args.option('ca'));
+      final response = await idp.post(
+        Uri.parse(args.option('idp')!).resolve('/dev/login'),
+        body: jsonEncode({'email': email, 'audience': 'taskboard'}),
+      );
+      idp.close();
+      final idToken = (jsonDecode(response.body) as Map)['id_token'] as String;
+      await api.loginWithIdToken(
+        OidcLoginRequest(idToken, device: args.option('device')!),
+      );
+      print('Zalogowano przez dostawcę tożsamości jako $email');
     case ['logout']:
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (250 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:convert';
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
  login-oidc <e-mail> [--idp=URL]
                               zaloguj przez lokalnego dostawcę tożsamości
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

W trzech terminalach, z certyfikatami z modułu 4.1 w `certs/`:

```bash
dart run taskboard_idp:idp
```

```
Dostawca tożsamości: https://localhost:9443 (port 9443)
```

```bash
OIDC_ISSUER=https://localhost:9443 OIDC_CA=certs/ca.crt dart run taskboard_server:server
```

```
Migracje schematu: 1, 2, 3, 4, 5
Serwer nasłuchuje na http://127.0.0.1:8080
```

Co publikuje dostawca:

```bash
curl --cacert certs/ca.crt https://localhost:9443/.well-known/openid-configuration
```

```
{"issuer":"https://localhost:9443","jwks_uri":"https://localhost:9443/jwks.json","id_token_signing_alg_values_supported":["RS256"]}
```

Klucz w `jwks.json` (skrócony):

```
{'kty': 'RSA', 'use': 'sig', 'alg': 'RS256', 'kid': 'klucz-1', 'n': 'nACJDvfjA6OFfyRYtFRb…', 'e': 'AQAB'}
```

Logowanie:

```bash
dart run taskboard_client --ca certs/ca.crt login-oidc ola@example.com --device=laptop
dart run taskboard_client sessions
```

```
Zalogowano przez dostawcę tożsamości jako ola@example.com
* 1	laptop	ostatnio: 2026-12-03T17:43:26.701130Z
```

W logu dostawcy widać, że serwer przy pierwszym logowaniu pobrał discovery i klucze:

```
POST    [200] /dev/login
GET     [200] /.well-known/openid-configuration
GET     [200] /jwks.json
```

W bazie:

```
╭────┬─────────────────┬────────────────┬───────────────┬────────────────────────┬──────────────────────╮
│ id │      email      │ email_verified │ password_hash │         issuer         │       subject        │
╞════╪═════════════════╪════════════════╪═══════════════╪════════════════════════╪══════════════════════╡
│  1 │ ola@example.com │              1 │ !             │ https://localhost:9443 │ 4dc2395295507982ee5c │
╰────┴─────────────────┴────────────────┴───────────────┴────────────────────────┴──────────────────────╯
```

I token wydany dla innej aplikacji (`"audience": "inna-aplikacja"`), wysłany `curl`em na nasz serwer:

```
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"Nieprawidłowy token dostawcy tożsamości","requestId":"de0a7d960bec2c2e9a2ba4fbc4211c14"}
```

## 6. W produkcji: Google i Apple

Kod weryfikacji się nie zmienia. Zmienia się konfiguracja i kilka zasad:

| | Google | Apple (Sign in with Apple) |
|-|--------|----------------------------|
| `OIDC_ISSUER` | `https://accounts.google.com` | `https://appleid.apple.com` |
| `aud` | identyfikator klienta OAuth z konsoli Google Cloud; **osobny** dla Androida, iOS i webu | identyfikator aplikacji (bundle ID) albo Services ID dla webu |
| e-mail | zwykle potwierdzony (`email_verified`) | może być adresem przekaźnikowym `@privaterelay.appleid.com`; adres i imię dostajesz **tylko przy pierwszym** logowaniu |
| klucze | rotowane, JWKS z `Cache-Control` | rotowane |

Konsekwencje:

- **Kilka wartości `aud`:** aplikacja na Androidzie, iOS i w webie ma u Google różne identyfikatory klienta. Weryfikator musi akceptować listę, czyli prosta zmiana `audience` na zbiór.
- **Apple wymaga Sign in with Apple** od aplikacji na iOS, które oferują inne logowanie społecznościowe (zasady App Store, sekcja 4.8). Aktualne brzmienie zasad sprawdź przed publikacją: zmieniają się.
- **Adres od Apple pojawia się raz:** jeśli serwer nie zapisze go przy pierwszym logowaniu, nie dostanie go ponownie. Dlatego identyfikujemy użytkownika po `sub`, a nie po e-mailu.
- **Wylogowanie u dostawcy nie wylogowuje u nas.** Nasze sesje (moduł 4.3) żyją własnym życiem.

Alternatywą dla samodzielnej integracji są zewnętrzni dostawcy tożsamości (Keycloak, Auth0, Firebase Auth), którzy agregują Google, Apple i logowanie hasłem i wydają **jeden** rodzaj ID tokenu. Serwer weryfikuje wtedy tylko ich tokeny, tym samym `OidcVerifier` (moduł 10.1).

---

## Ściągawka

| Element | Rozwiązanie | Na co uważać |
|---------|-------------|--------------|
| Przepływ w aplikacji | Authorization Code + PKCE u dostawcy → aplikacja ma **ID token** → `POST /api/auth/oidc` | Serwer ufa wyłącznie podpisanemu ID tokenowi, a nie danym od aplikacji. |
| Klucze dostawcy | `/.well-known/openid-configuration` → `jwks_uri` → klucze publiczne RSA | Pamięć podręczna; ponowne pobranie przy nieznanym `kid`, ale z limitem. |
| Podpis | RS256 (RSA + SHA-256), `package:pointycastle` | Tylko RS256: token z `"alg": "HS256"` to atak. |
| Sprawdzenia | `iss` = nasz dostawca, `aud` = nasza aplikacja, `exp`, `iat` (z tolerancją zegara) | Bez `aud` przyjmiesz token wydany innej aplikacji. |
| Identyfikator | `iss` + `sub` | **Nie** e-mail: użytkownik może go zmienić u dostawcy. |
| Łączenie kont | po e-mailu tylko przy `email_verified: true` | Niepotwierdzony e-mail to przejęcie cudzego konta. |
| Konto bez hasła | skrót `'!'`, którego nie pasuje żadne hasło | Hasło można ustawić resetem. |
| Ćwiczenia | pakiet `taskboard_idp`: discovery, JWKS, `/dev/login` | *W produkcji:* Google i Apple różnią się konfiguracją, nie kodem. |

---

## Podsumowanie

- Aplikacja loguje użytkownika u dostawcy i wysyła serwerowi podpisany ID token. Serwer weryfikuje go sam i wydaje własne tokeny.
- Klucze dostawcy pochodzą z JWKS wskazanego w discovery, pobieranego po HTTPS, trzymanego w pamięci i odświeżanego przy nieznanym `kid` z limitem częstotliwości.
- Weryfikacja: tylko RS256, podpis, `iss`, `aud`, `exp`, `iat`. `aud` chroni przed tokenami wydanymi innym aplikacjom.
- Użytkownik u dostawcy to para (`iss`, `sub`), a nie e-mail. Łączenie z istniejącym kontem po e-mailu tylko przy `email_verified`.
- Lokalny dostawca (`taskboard_idp`) pozwala przećwiczyć całość na hoście. Google i Apple różnią się konfiguracją, nie kodem.

---

## Ćwiczenia

### Ćwiczenie 1: Czyje to konto? (Przewidź wynik)

W bazie jest konto `ola@example.com` z hasłem (bez żadnych powiązań). Kolejno przychodzą ID tokeny od tego samego dostawcy. Chodzi o prawdziwego dostawcę, takiego jak Google: lokalny z sekcji 2 wylicza `sub` z adresu, więc tokenów 2 i 3 nie wyda.

1. `sub: A`, `email: ola@example.com`, `email_verified: true`
2. `sub: A`, `email: ola.nowak@example.com`, `email_verified: true` (Ola zmieniła adres u dostawcy)
3. `sub: B`, `email: ola@example.com`, `email_verified: false`
4. `sub: C`, `email: piotr@example.com`, `email_verified: true`

Co się stanie przy każdym logowaniu?

<details><summary>Odpowiedź</summary>

1. Powiązanie z istniejącym kontem Oli (adres potwierdzony). Od teraz para (dostawca, `A`) wskazuje to konto.
2. Logowanie na konto Oli przez istniejące powiązanie `A`. Adres w tokenie nie ma znaczenia. Gdyby serwer szukał po e-mailu, Ola dostałaby nowe, puste konto.
3. `401` „Dostawca nie potwierdził adresu e-mail”. Ktoś (może atakujący) ma u dostawcy konto z adresem Oli, ale bez potwierdzenia. Nie może przejąć jej konta.
4. Nowe konto `piotr@example.com` bez hasła, powiązane z `C`.

</details>

### Ćwiczenie 2: Elastyczny weryfikator (Znajdź błąd)

```dart nocheck
Future<Map<String, Object?>?> verifyIdToken(String token) async {
  final header = decodePart(token.split('.')[0]);
  final jwks = await http.get(Uri.parse(header['jku'] as String));
  final key = findKey(jwks.body, header['kid']);
  if (!verifySignature(token, key, algorithm: header['alg'] as String)) {
    return null;
  }
  final claims = decodePart(token.split('.')[1]);
  if (claims['iss'] != 'https://accounts.google.com') return null;
  return claims;
}
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Klucze z adresu podanego w tokenie (`jku`):** atakujący wskazuje własny JWKS, podpisuje token własnym kluczem i przechodzi weryfikację. Adres kluczy musi pochodzić z konfiguracji (discovery skonfigurowanego dostawcy).
2. **Algorytm z nagłówka:** podatne na `none` i na pomylenie algorytmów (HS256 z kluczem publicznym jako sekretem).
3. **Brak sprawdzenia `aud`:** przyjmie token wydany dowolnej aplikacji korzystającej z logowania Google.
4. **Brak `exp`:** przechwycony token działa zawsze.
5. **JWKS pobierany przy każdym logowaniu**, bez pamięci podręcznej i bez timeoutu. Wolne, a przy awarii dostawcy logowanie wisi.
6. `token.split('.')[1]` bez sprawdzenia liczby części rzuci `RangeError` (`500`) dla śmieci zamiast zwrócić `null`.

</details>

### Ćwiczenie 3: Trzy aplikacje, jeden serwer (Zadanie)

Aplikacja ma wersje na Androida, iOS i web, a każda ma u Google własny identyfikator klienta. Zmień `OidcVerifier` tak, żeby akceptował zbiór `audiences`, a konfigurację tak, żeby `OIDC_CLIENT_ID` mogło zawierać kilka identyfikatorów rozdzielonych przecinkami. Jaki test dopisać?

<details><summary>Rozwiązanie</summary>

```dart nocheck
final Set<String> audiences;

// w _identity:
} when iss == '$issuer' &&
    switch (aud) {
      String single => audiences.contains(single),
      List<Object?> many => many.any(audiences.contains),
      _ => false,
    } && ...
```

```dart nocheck
// w konfiguracji:
oidcClientIds: {
  for (final id in (text('OIDC_CLIENT_ID') ?? 'taskboard').split(','))
    if (id.trim().isNotEmpty) id.trim(),
},
```

Test: dostawca wydaje tokeny dla `android-app` i `ios-app`, weryfikator z `audiences: {'android-app', 'ios-app'}` przyjmuje oba, a token dla `inna-aplikacja` nadal odrzuca. Warto też sprawdzić `aud` jako listę z jednym pasującym elementem: specyfikacja OIDC pozwala na tablicę. Przy tablicy z wieloma odbiorcami specyfikacja wymaga jeszcze sprawdzenia pola `azp`, ale Google wydaje tokeny z pojedynczym `aud`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Tokeny dla aplikacji](03-tokeny.md) · **Następny moduł:** [Autoryzacja](05-autoryzacja.md) · [Spis treści](../README.md)
