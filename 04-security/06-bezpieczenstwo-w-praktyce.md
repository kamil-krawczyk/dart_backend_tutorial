---
id: "4.6"
title: "Bezpieczeństwo w praktyce"
difficulty: "intermediate"
section: "04-security"
prerequisites:
  - "Autoryzacja"
---

# 4.6 Bezpieczeństwo w praktyce

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Autoryzacja](05-autoryzacja.md)
- **Cele nauki:**
  1. Ograniczać tempo żądań algorytmem wiadra żetonów (*token bucket*)
  2. Dobierać nagłówki bezpieczeństwa dla API zwracającego JSON
  3. Skonfigurować CORS dla aplikacji Flutter Web i rozumieć, przed czym CORS chroni, a przed czym nie
  4. Wiedzieć, kiedy grożą CSRF i XSS i dlaczego API z tokenami w nagłówku jest na CSRF odporne
  5. Trzymać sekrety poza kodem i kontrolować zależności
  6. Przejść listę kontrolną bezpieczeństwa przed wdrożeniem

---

## 1. Warstwy obrony

Poprzednie moduły zbudowały główne mechanizmy: TLS (4.1), hasła i limity logowania (4.2), tokeny (4.3), weryfikację tożsamości z zewnątrz (4.4) i uprawnienia (4.5). Ten moduł dokłada warstwy, które same niczego nie zabezpieczają, ale ograniczają skutki błędów i nadużyć. Zasada **obrony w głąb** (*defense in depth*) zakłada, że każda warstwa kiedyś zawiedzie, więc żadna nie może być jedyną.

Pipeline po tym module, od zewnątrz:

```
logRequests → hsts (przy TLS) → requestId → securityHeaders → cors
  → errorHandling → rateLimit → limitBody → serverTiming → conditionalGet
  → authentication → router (publiczne | requireUser → chronione)
```

### Co zbudujemy

Nowe w tym pipeline są trzy middleware: `securityHeaders`, `cors` i `rateLimit`. Pozostałe sekcje to wiedza i zasady, bez nowego kodu w projekcie:

1. **Limit żądań** (sekcja 2): `TokenBuckets` i middleware `rateLimit`, sterowane zmienną `RATE_LIMIT`.
2. **Nagłówki bezpieczeństwa** (sekcja 3): middleware `securityHeaders` i wyłączenie nagłówka `x-powered-by` w `main`.
3. **CORS** (sekcja 4): middleware `cors` z listą originów ze zmiennej `CORS_ORIGINS` i jego miejsce w pipeline, które łatwo pomylić.
4. **CSRF, XSS, sekrety i zależności** (sekcje 5–7): przed czym te mechanizmy chronią i co z tego wynika dla tablicy zadań.
5. **Testy i lista kontrolna** (sekcje 8–9).

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Limit żądań

Limit prób logowania (moduł 4.2) chroni hasła. Ogólny limit żądań chroni **serwer**: przed skryptem, który w pętli pobiera wszystkie zadania, przed klientem z błędem nieskończonego ponawiania, przed prostym atakiem przez zalewanie żądaniami.

Algorytm **wiadra żetonów**: każdy klient ma wiadro o pojemności `N` żetonów. Każde żądanie zabiera jeden, a żetony wracają w stałym tempie. Krótka seria (np. aplikacja ładująca ekran kilkoma żądaniami) mieści się w pojemności, a dłuższe zalewanie zostaje spowolnione do średniego tempa.

Nowy plik `http/rate_limit.dart` ma dwie części:

- **`TokenBuckets`**: wiadra wszystkich klientów w jednej mapie, klucz to np. adres IP. Metoda `take` zabiera żeton i zwraca `Duration.zero` albo czas, po którym pojawi się następny żeton.
- **`rateLimit`**: middleware, który dla każdego żądania woła `take`, a gdy trzeba czekać, rzuca `TooManyRequests` (moduł 4.3) z tym czasem. `errorHandling` zamienia go na `429` z nagłówkiem `retry-after`.

Żetony nie są dosypywane przez żaden zegar w tle. `take` zapamiętuje przy wiadrze chwilę ostatniego użycia i przy następnym wywołaniu dolicza żetony za czas, który od niej minął, najwyżej do pełnej pojemności. Zegar `now` jest wstrzykiwany, tak jak w `LoginThrottle` (moduł 4.2), żeby test nie musiał czekać.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/rate_limit.dart
import 'dart:math';

import 'package:shelf/shelf.dart';

import 'errors.dart';

/// Wiadro żetonów: mieści [capacity] żetonów, każde żądanie zabiera jeden,
/// a żetony wracają w tempie [refillPerSecond]. Pozwala na krótkie serie
/// (do pojemności wiadra), ale ogranicza średnie tempo.
class TokenBuckets {
  final int capacity;
  final double refillPerSecond;
  final DateTime Function() _now;
  final _buckets = <String, ({double tokens, DateTime at})>{};

  TokenBuckets({
    required this.capacity,
    required this.refillPerSecond,
    DateTime Function()? now,
  }) : _now = now ?? DateTime.now;

  /// Zabiera żeton dla [key]. Zwraca `Duration.zero`, gdy się udało,
  /// albo czas do pojawienia się następnego żetonu.
  Duration take(String key) {
    final now = _now();
    final bucket = _buckets[key];
    final elapsed = bucket == null
        ? 0.0
        : now.difference(bucket.at).inMicroseconds / 1e6;
    final tokens = min(
      capacity.toDouble(),
      (bucket?.tokens ?? capacity.toDouble()) + elapsed * refillPerSecond,
    );
    if (tokens < 1) {
      _buckets[key] = (tokens: tokens, at: now);
      final wait = (1 - tokens) / refillPerSecond;
      return Duration(microseconds: (wait * 1e6).ceil());
    }
    _buckets[key] = (tokens: tokens - 1, at: now);
    if (_buckets.length > 10000) _sweep(now);
    return Duration.zero;
  }

  /// Usuwa wiadra, które zdążyły się już napełnić: ich stan niczego nie
  /// zmienia, a mapa nie może rosnąć bez końca.
  void _sweep(DateTime now) => _buckets.removeWhere(
    (_, b) =>
        b.tokens +
            now.difference(b.at).inMicroseconds / 1e6 * refillPerSecond >=
        capacity,
  );
}

/// Ogranicza tempo żądań na klucz (domyślnie: adres IP klienta).
Middleware rateLimit(TokenBuckets buckets, String Function(Request) keyOf) {
  return (Handler inner) {
    return (Request request) {
      final wait = buckets.take(keyOf(request));
      if (wait > Duration.zero) {
        throw TooManyRequests(
          'Za dużo żądań, spróbuj później',
          retryAfter: wait,
        );
      }
      return inner(request);
    };
  };
}
```

- **Klucz** to adres IP klienta (`request.clientAddress` z modułu 4.3). Za reverse proxy wszyscy mają adres proxy, a prawdziwy adres jest w nagłówku `X-Forwarded-For`, któremu można ufać **tylko** wtedy, gdy ustawiło go twoje proxy (moduł 8.3, ćwiczenie 2).
- **Sprzątanie:** mapa wiader rośnie z liczbą adresów, a pełne wiadra można usunąć bez straty informacji.
- **W pamięci jednego isolate'u,** jak limit logowania. Przy wielu instancjach serwera limity liczy się we wspólnym magazynie (np. Redis) albo na reverse proxy.

`RATE_LIMIT` ustala liczbę żądań na minutę z jednego adresu (domyślnie 300, `0` wyłącza limit), a wiadro ma pojemność równą tej liczbie. Konfiguracja dostaje dwa nowe pola, `rateLimitPerMinute` i `corsOrigins` (to drugie do sekcji 4):

Plik `packages/taskboard_server/lib/src/config.dart` (pełny plik w sekcji 8):

```diff
+  /// Originy aplikacji webowych, które mogą wołać API z przeglądarki.
+  final Set<String> corsOrigins;
+
+  /// Limit żądań na minutę z jednego adresu IP (0 = bez limitu).
+  final int rateLimitPerMinute;
+
   bool get tls => tlsCert != null;
@@ … @@
     this.oidcCa,
+    this.corsOrigins = const {},
+    this.rateLimitPerMinute = 300,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ fromEnvironment @@
       oidcCa: text('OIDC_CA'),
+      corsOrigins: {
+        for (final origin in (text('CORS_ORIGINS') ?? '').split(','))
+          if (origin.trim().isNotEmpty) origin.trim(),
+      },
+      rateLimitPerMinute: number('RATE_LIMIT', 0, 1000000) ?? 300,
     );
```

`CORS_ORIGINS` to lista po przecinkach. Literał zbioru z pętlą `for` i warunkiem `if` pomija puste elementy, więc brak zmiennej daje pusty zbiór, a spacje wokół przecinków nie przeszkadzają.

W `buildHandler` limit dochodzi do pipeline tylko wtedy, gdy przekazano `rateLimiter` (diff w sekcji 4). `main` tworzy go z konfiguracji: pojemność równa limitowi na minutę, tempo dosypywania to ten sam limit podzielony przez 60 sekund. Przy `RATE_LIMIT=0` przekazuje `null`, czyli bez limitu:

Plik `packages/taskboard_server/bin/server.dart` (pełny plik w sekcji 3):

```diff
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

`bin/server.dart` korzysta z publicznej biblioteki pakietu, więc `TokenBuckets` trzeba z niej wyeksportować. `show` udostępnia tylko klasę, a middleware `rateLimit` zostaje wewnętrzny, bo potrzebuje go jedynie `buildHandler`:

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
+export 'src/http/rate_limit.dart' show TokenBuckets;
```

Pełny plik biblioteki pokazuje moduł 5.3.

## 3. Nagłówki bezpieczeństwa

API zwraca JSON, a nie strony HTML. Mimo to odpowiedź API może zostać otwarta w przeglądarce, np. przez link wklejony do czatu. Nagłówki mówią przeglądarce, żeby traktowała ją możliwie nieufnie.

Dokłada je nowy middleware `securityHeaders` w pliku, w którym od modułu 4.1 jest już `hsts`. Trzy nagłówki trafiają do każdej odpowiedzi. Czwarty, `content-security-policy`, tylko do odpowiedzi JSON, rozpoznanych po typie treści (`application/json` albo typ kończący się na `+json`, jak `application/problem+json` błędów):

Plik `packages/taskboard_server/lib/src/http/security_headers.dart`:

```diff
     return Response(308, headers: {'location': '$target'});
   };
 }
+
+/// Nagłówki bezpieczeństwa.
+///
+/// * `content-security-policy` (tylko dla JSON-a): odpowiedź API otwarta
+///   w przeglądarce nie może ładować ani wykonywać niczego i nie może być
+///   osadzona w ramce. Pliki statyczne (aplikacja Flutter Web, moduł 9.2)
+///   potrzebują innej polityki, więc tej nie dostają.
+/// * `referrer-policy`: adresy z API (z identyfikatorami) nie wyciekają
+///   w nagłówku `Referer`.
+/// * `x-xss-protection: 0`: wyłącza przestarzały filtr XSS przeglądarek,
+///   który sam bywał źródłem luk (`HttpServer` domyślnie go włącza).
+Middleware securityHeaders() {
+  const always = {
+    'referrer-policy': 'no-referrer',
+    'x-content-type-options': 'nosniff',
+    'x-xss-protection': '0',
+  };
+  const apiPolicy = {
+    'content-security-policy': "default-src 'none'; frame-ancestors 'none'",
+  };
+  return (Handler inner) {
+    return (Request request) async {
+      final response = await inner(request);
+      final type = response.mimeType ?? '';
+      final isJson = type == 'application/json' || type.endsWith('+json');
+      return response.change(headers: {...always, if (isJson) ...apiPolicy});
+    };
+  };
+}
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/security_headers.dart</code> (55 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/security_headers.dart
import 'package:shelf/shelf.dart';

/// HTTP Strict Transport Security: przeglądarka, która raz zobaczy ten
/// nagłówek po HTTPS, przez [maxAge] łączy się z tym hostem wyłącznie
/// po HTTPS, nawet gdy użytkownik wpisze `http://`.
Middleware hsts({Duration maxAge = const Duration(days: 365)}) {
  final value = 'max-age=${maxAge.inSeconds}';
  return (Handler inner) {
    return (Request request) async {
      final response = await inner(request);
      return response.change(headers: {'strict-transport-security': value});
    };
  };
}

/// Handler serwera HTTP, który wszystkie żądania przekierowuje na HTTPS.
Handler redirectToHttps(int httpsPort) {
  return (Request request) {
    final target = request.requestedUri.replace(
      scheme: 'https',
      port: httpsPort,
    );
    return Response(308, headers: {'location': '$target'});
  };
}

/// Nagłówki bezpieczeństwa.
///
/// * `content-security-policy` (tylko dla JSON-a): odpowiedź API otwarta
///   w przeglądarce nie może ładować ani wykonywać niczego i nie może być
///   osadzona w ramce. Pliki statyczne (aplikacja Flutter Web, moduł 9.2)
///   potrzebują innej polityki, więc tej nie dostają.
/// * `referrer-policy`: adresy z API (z identyfikatorami) nie wyciekają
///   w nagłówku `Referer`.
/// * `x-xss-protection: 0`: wyłącza przestarzały filtr XSS przeglądarek,
///   który sam bywał źródłem luk (`HttpServer` domyślnie go włącza).
Middleware securityHeaders() {
  const always = {
    'referrer-policy': 'no-referrer',
    'x-content-type-options': 'nosniff',
    'x-xss-protection': '0',
  };
  const apiPolicy = {
    'content-security-policy': "default-src 'none'; frame-ancestors 'none'",
  };
  return (Handler inner) {
    return (Request request) async {
      final response = await inner(request);
      final type = response.mimeType ?? '';
      final isJson = type == 'application/json' || type.endsWith('+json');
      return response.change(headers: {...always, if (isJson) ...apiPolicy});
    };
  };
}
```

</details>

| Nagłówek | Znaczenie |
|----------|-----------|
| `content-security-policy: default-src 'none'; frame-ancestors 'none'` | odpowiedź nie może wczytać skryptów, stylów ani obrazów i nie może być osadzona w ramce (*clickjacking*) |
| `x-content-type-options: nosniff` | przeglądarka nie „zgaduje” typu treści, więc JSON z HTML-em w środku nie zostanie potraktowany jak strona |
| `referrer-policy: no-referrer` | adres z API (z identyfikatorami) nie trafi w nagłówku `Referer` do innych serwisów |
| `x-xss-protection: 0` | wyłącza przestarzały filtr XSS przeglądarek. `HttpServer` z `dart:io` domyślnie wysyła `1; mode=block`, ale ten filtr sam bywał źródłem luk, a nowoczesne przeglądarki go usunęły |
| `strict-transport-security` | wymusza HTTPS (moduł 4.1) |

Dodatkowo `main` wyłącza nagłówek `x-powered-by: Dart with package:shelf`. Informacja o technologii serwera pomaga atakującemu dobrać znane luki, a nikomu innemu się nie przydaje:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
     securityContext: tls,
+    poweredByHeader: null, // nie ogłaszamy, na czym działa serwer
   );
```

W tym samym pliku `main` przekazuje do `buildHandler` także `corsOrigins` i `rateLimiter`, co pokazał diff w sekcji 2.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (94 linii)</summary>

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

Ścisła CSP trafia tylko do odpowiedzi JSON. W pierwszej wersji middleware dokładał ją do **wszystkich** odpowiedzi, także do plików statycznych, a wtedy aplikacja Flutter Web serwowana z `PUBLIC_DIR` (moduł 9.2) nie mogłaby wczytać własnych skryptów i WebAssembly. Test „pliki statyczne nie dostają polityki API” pilnuje tego rozróżnienia. Polityką dla aplikacji webowej zajmuje się moduł 9.2.

## 4. CORS

Przeglądarka stosuje **politykę tego samego pochodzenia** (*same-origin policy*): skrypt ze strony `https://zla-strona.example` może wysłać żądanie do twojego API, ale **nie może odczytać odpowiedzi**. To chroni użytkownika: zła strona nie przeczyta jego zadań z API, nawet gdyby przeglądarka miała do niego dostęp. **CORS** (*Cross-Origin Resource Sharing*) to sposób, w jaki serwer mówi: „temu originowi pozwalam”.

Kiedy to potrzebne? Gdy aplikacja Flutter Web działa pod innym originem niż API, np. podczas pracy `http://localhost:5000` (serwer deweloperski Fluttera) i `http://localhost:8080` (API). Origin to schemat + host + port, więc to dwa różne originy.

### Preflight

Dla żądań z nagłówkiem `Authorization` czy `content-type: application/json` przeglądarka najpierw wysyła **zapytanie wstępne**: `OPTIONS` z nagłówkami `Origin` i `Access-Control-Request-Method`. Dopiero gdy serwer zgodzi się odpowiednimi nagłówkami, wysyła właściwe żądanie. Zapytanie wstępne **nie** zawiera tokenu, więc musi zostać obsłużone przed uwierzytelnianiem.

```mermaid
sequenceDiagram
    participant P as Przeglądarka, app z localhost:5000
    participant S as API, middleware cors
    P->>S: OPTIONS /api/projects, Origin i Access-Control-Request-Method
    alt origin na liście CORS_ORIGINS
        S-->>P: 204, access-control-allow-origin, -methods, -headers
        P->>S: GET /api/projects z Authorization
        S-->>P: 200, access-control-allow-origin i expose-headers
    else origin spoza listy
        S-->>P: 403 bez nagłówków zgody
        Note over P: właściwe żądanie nie zostaje wysłane
    end
```

Middleware `cors` w nowym pliku `http/cors.dart` ma więc dwie ścieżki:

- **preflight** (`OPTIONS` z nagłówkiem `access-control-request-method`) dostaje odpowiedź od razu, bez wchodzenia w dalszą część pipeline: `204` z listą dozwolonych metod i nagłówków albo `403`,
- **każde inne żądanie** przechodzi dalej normalnie, a do odpowiedzi dochodzą `vary: origin` i, dla dozwolonego originu, `access-control-allow-origin` oraz `access-control-expose-headers`.

Zgodę dostaje tylko origin z listy przekazanej z `CORS_ORIGINS` (sekcja 2). Przy pustej liście żaden origin jej nie dostaje.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/cors.dart
import 'package:shelf/shelf.dart';

const _allowedHeaders =
    'authorization, content-type, if-none-match, idempotency-key, '
    'x-app-version, x-request-id';
const _exposedHeaders = 'etag, location, retry-after, x-request-id';

/// CORS dla aplikacji webowych (Flutter Web) z innego originu niż API.
///
/// Tylko originy z [allowedOrigins] dostają nagłówki `access-control-*`.
/// Nie zezwalamy na ciasteczka (`allow-credentials`): API używa tokenów
/// w nagłówku `Authorization`, więc przeglądarka nie dołączy ich sama.
Middleware cors(Set<String> allowedOrigins) {
  return (Handler inner) {
    return (Request request) async {
      final origin = request.headers['origin'];
      final allowed = origin != null && allowedOrigins.contains(origin);

      // Zapytanie wstępne (preflight): przeglądarka pyta, czy może wysłać
      // właściwe żądanie. Nie niesie tokenu, więc odpowiadamy od razu,
      // zanim zadziała uwierzytelnianie.
      if (request.method == 'OPTIONS' &&
          request.headers.containsKey('access-control-request-method')) {
        return Response(
          allowed ? 204 : 403,
          headers: {
            'vary': 'origin',
            if (allowed) ...{
              'access-control-allow-origin': origin,
              'access-control-allow-methods':
                  'GET, HEAD, POST, PUT, PATCH, DELETE',
              'access-control-allow-headers': _allowedHeaders,
              'access-control-max-age': '600',
            },
          },
        );
      }

      final response = await inner(request);
      return response.change(
        headers: {
          // Odpowiedź zależy od originu: pamięci podręczne muszą to wiedzieć.
          'vary': 'origin',
          if (allowed) ...{
            'access-control-allow-origin': origin,
            'access-control-expose-headers': _exposedHeaders,
          },
        },
      );
    };
  };
}
```

- **Lista dozwolonych originów** (`CORS_ORIGINS=http://localhost:5000,https://app.taskboard.example`). Odbijanie dowolnego originu (`access-control-allow-origin: <origin z żądania>`) wyłącza ochronę.
- **Bez `access-control-allow-credentials`.** API nie używa ciasteczek, więc przeglądarka niczego nie dołącza sama. Token dodaje kod aplikacji.
- **`vary: origin`**: odpowiedź różni się w zależności od originu, więc pamięć podręczna nie może podać odpowiedzi przeznaczonej dla jednego originu innemu.
- **`expose-headers`**: domyślnie skrypt widzi tylko kilka „bezpiecznych” nagłówków. `etag` (moduł 2.1), `location`, `retry-after` i `x-request-id` trzeba odsłonić jawnie.
- **`allow-headers`**: nagłówki, które skrypt może wysłać. `if-none-match` służy do warunkowego `GET` z modułu 2.1. `idempotency-key` i `x-app-version` wykorzystamy dopiero w modułach 6.3 i 6.1. Wpisujemy je od razu, żeby nie wracać do tej listy, a serwer, który ich jeszcze nie czyta, po prostu je pomija.

**Pułapka: kolejność middleware.** CORS stoi **na zewnątrz** `errorHandling`:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/authentication.dart';
+import 'http/cors.dart';
 import 'http/errors.dart';
@@ … @@
 import 'http/middleware.dart';
+import 'http/rate_limit.dart';
 import 'http/routing.dart';
@@ buildHandler(...) @@
   bool tls = false,
+  Set<String> corsOrigins = const {},
+  TokenBuckets? rateLimiter,
 }) {
@@ … @@
   if (tls) pipeline = pipeline.addMiddleware(hsts());
-  return pipeline
+  pipeline = pipeline
       .addMiddleware(requestId())
-      .addMiddleware(errorHandling())
+      // Na zewnątrz obsługi błędów: nagłówki trafiają też do odpowiedzi
+      // 4xx/5xx. Bez CORS na błędach aplikacja webowa nie odczyta ich treści.
+      .addMiddleware(securityHeaders())
+      .addMiddleware(cors(corsOrigins))
+      .addMiddleware(errorHandling());
+  if (rateLimiter != null) {
+    pipeline = pipeline.addMiddleware(
+      rateLimit(rateLimiter, (request) => request.clientAddress),
+    );
+  }
+  return pipeline
       .addMiddleware(limitBody(maxBodyBytes))
```

Pipeline jest teraz składany w trzech krokach, bo dwa middleware dochodzą warunkowo: `hsts` przy TLS i `rateLimit`, gdy podano `rateLimiter`. `rateLimit` stoi **wewnątrz** `errorHandling`, bo rzuca wyjątek `TooManyRequests`, który musi zostać zamieniony na odpowiedź `429`. Ta odpowiedź wraca potem przez `cors` i `securityHeaders` i dostaje ich nagłówki jak każda inna:

```mermaid
flowchart TB
    R["żądanie"] --> SH["securityHeaders"]
    SH --> C["cors"]
    C -->|"preflight: odpowiedź od razu"| SH
    C --> E["errorHandling"]
    E --> RL["rateLimit"]
    RL --> A["limitBody … authentication, trasy"]
    RL -. "wyjątek TooManyRequests" .-> E
    A -. "wyjątek, np. 401 lub 422" .-> E
    E -->|"odpowiedź z błędem wraca na zewnątrz,<br/>cors i securityHeaders dokładają nagłówki"| C
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (110 linii)</summary>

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

Sprawdziłem, co się dzieje przy odwrotnej kolejności: wyjątek z warstw wewnętrznych przelatuje przez CORS (który dokłada nagłówki tylko do zwykłych odpowiedzi), a zamienia się w odpowiedź dopiero w `errorHandling`. Odpowiedź `401` nie ma wtedy `access-control-allow-origin`:

```
00:00 +4 -1: CORS nagłówki CORS także na odpowiedziach błędów [E]
  Expected: 'http://localhost:5000'
    Actual: <null>
```

Przeglądarka ukrywa przed aplikacją odpowiedź bez zgody CORS, więc aplikacja webowa zamiast „401: zaloguj się ponownie” albo „422: tytuł nie może być pusty” dostaje ogólny błąd sieci. To jeden z najczęstszych problemów z CORS i trudno go zdiagnozować, bo w zakładce sieci przeglądarki odpowiedź jest widoczna, a kod aplikacji jej nie dostaje.

**We Flutterze:** aplikacje na Androida, iOS i desktop nie podlegają CORS, bo to mechanizm przeglądarek. Dotyczy wyłącznie Flutter Web. Najprostszy sposób, żeby CORS w ogóle nie był potrzebny, to serwowanie aplikacji webowej z tego samego originu co API (`PUBLIC_DIR`, moduł 9.2).

## 5. CSRF i XSS

**CSRF** (*Cross-Site Request Forgery*): zła strona wysyła formularz do twojego serwera, a przeglądarka **sama** dołącza ciasteczka sesyjne użytkownika. Serwer widzi zalogowane żądanie, którego użytkownik nie chciał. Tablica zadań jest na to odporna z konstrukcji: token jest w nagłówku `Authorization`, a ten dodaje kod aplikacji, nie przeglądarka. Zła strona nie zna tokenu. Gdybyś przeszedł na ciasteczka (np. w panelu administracyjnym), potrzebne są atrybuty `SameSite=Lax` lub `Strict`, `Secure`, `HttpOnly` i tokeny CSRF w formularzach.

**XSS** (*Cross-Site Scripting*): dane od użytkownika (tytuł zadania `<img src=x onerror=...>`) trafiają do strony jako HTML i wykonują skrypt w przeglądarce innego użytkownika. API jest tylko źródłem danych. Za bezpieczne wyświetlenie odpowiada klient:

- **Flutter** wyświetla tekst jako tekst (`Text(task.title)`), więc HTML z tytułu się nie wykona.
- **Panel webowy** w JavaScripcie: `textContent`, a nie `innerHTML`, albo framework, który domyślnie escapuje.
- **Serwer** dokłada swoje: JSON z `nosniff` i ścisłą CSP, załączniki z typem rozpoznanym po treści i `content-disposition: attachment` dla nie-obrazów (moduł 2.5).

Nie „czyść” danych wejściowych z HTML-a na serwerze. Tytuł zadania „`if (a < b)`” to poprawny tekst, a escapowanie zależy od miejsca wyświetlenia: inaczej dla HTML-a, inaczej dla SQL-a (parametry, moduł 3.1), inaczej dla adresu URL.

## 6. Sekrety

| Sekret | Gdzie w tablicy zadań |
|--------|-----------------------|
| klucz podpisujący tokeny | `TOKEN_SECRET` albo `data/token.secret` z prawami `600` (moduł 4.3) |
| klucz prywatny TLS | plik poza repozytorium (`certs/` w `.gitignore`, moduł 4.1) |
| hasło SMTP, klucze usług | zmienne środowiskowe (moduł 4.2, ćwiczenie 3) |

Zasady:

- **Nigdy w repozytorium.** Sekret raz zacommitowany zostaje w historii gita na zawsze, nawet po usunięciu pliku. Jedyna naprawa to **wymiana** sekretu. Narzędzia takie jak `gitleaks` skanują repozytorium w poszukiwaniu kluczy.
- **Nigdy w logach.** Logi trafiają do systemów, do których dostęp ma więcej osób niż do serwera. Konfiguracja tablicy zadań przy błędnym `TOKEN_SECRET` pokazuje `(ukryto)` zamiast wartości. Logowanie treści żądań (ćwiczenie 2 z modułu 1.1) to prosta droga do haseł w logach.
- **Najmniej uprawnień:** plik z sekretem czytelny tylko dla użytkownika serwera, a w produkcji menedżer sekretów (Vault, menedżery sekretów chmur) zamiast plików.

## 7. Zależności

Każda zależność to kod uruchamiany z uprawnieniami twojego serwera. Tablica zadań ma ich kilkanaście bezpośrednich i kilkadziesiąt pośrednich.

- **`pubspec.lock` w repozytorium** (moduł 0.3): wszyscy i każde wdrożenie mają dokładnie te same wersje. Aktualizacja jest świadomą zmianą z przeglądem.
- **`dart pub outdated`** pokazuje, co można zaktualizować:

```bash
dart pub outdated
```

```
Showing outdated packages.
[*] indicates versions that are not the latest available.

Found no outdated packages
```

- **Ostrzeżenia bezpieczeństwa:** pub.dev prowadzi bazę ostrzeżeń (*security advisories*) dla pakietów, a `dart pub get` wypisuje ostrzeżenie, gdy któraś z rozwiązanych wersji jest nimi objęta. Narzędzie `osv-scanner` sprawdza `pubspec.lock` w bazie OSV i nadaje się do CI.
- **Mniej znaczy bezpieczniej.** Przed dodaniem pakietu sprawdź na pub.dev wynik, datę ostatniej wersji, liczbę zależności i wydawcę (*verified publisher*). Funkcja na dwadzieścia linii jest często lepsza niż zależność.

## 8. Testy i sprawdzenie

Nowy plik testów sprawdza wszystkie trzy middleware z tego modułu:

- grupa **limit żądań**: samo `TokenBuckets` ze wstrzykniętym zegarem (seria do pojemności, potem czekanie) i `429` z nagłówkiem `retry-after` przez HTTP,
- grupa **CORS**: preflight z dozwolonego originu bez tokenu, brak zgody dla obcego originu i nagłówki CORS na odpowiedzi z błędem, czyli test, który wyłapuje złą kolejność middleware,
- **nagłówki bezpieczeństwa** na zwykłych odpowiedziach i na błędach oraz brak polityki CSP dla plików statycznych.

Funkcja `send` na górze pliku skraca budowanie żądania z metodą, ścieżką i nagłówkami.

```dart nocheck
// Plik: packages/taskboard_server/test/hardening_test.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

import 'helpers.dart';

const app = 'http://localhost:5000'; // aplikacja Flutter Web

Future<Response> send(
  Handler handler,
  String method,
  String path, [
  Map<String, String> headers = const {},
]) async => handler(
  Request(method, Uri.parse('http://localhost$path'), headers: headers),
);

void main() {
  group('limit żądań', () {
    test('wiadro: seria do pojemności, potem czekanie', () {
      var now = DateTime.utc(2026);
      final buckets = TokenBuckets(
        capacity: 3,
        refillPerSecond: 1,
        now: () => now,
      );
      expect(
        [for (var i = 0; i < 3; i++) buckets.take('ip')],
        [Duration.zero, Duration.zero, Duration.zero],
      );
      expect(buckets.take('ip'), const Duration(seconds: 1));
      expect(buckets.take('inny-ip'), Duration.zero); // osobne wiadro
      now = now.add(const Duration(seconds: 1));
      expect(buckets.take('ip'), Duration.zero);
    });

    test('ponad limit: 429 z retry-after', () async {
      final handler = testHandler(
        rateLimiter: TokenBuckets(capacity: 2, refillPerSecond: 0.5),
      );
      expect((await send(handler, 'GET', '/api/info')).statusCode, 200);
      expect((await send(handler, 'GET', '/api/info')).statusCode, 200);
      final limited = await send(handler, 'GET', '/api/info');
      expect(limited.statusCode, 429);
      expect(limited.headers['retry-after'], '2');
    });
  });

  group('CORS', () {
    final handler = testHandler(corsOrigins: {app});

    test('preflight z dozwolonego originu: 204, bez tokenu', () async {
      final response = await send(handler, 'OPTIONS', '/api/projects', {
        'origin': app,
        'access-control-request-method': 'POST',
        'access-control-request-headers': 'authorization, content-type',
      });
      expect(response.statusCode, 204);
      expect(response.headers['access-control-allow-origin'], app);
      expect(
        response.headers['access-control-allow-headers'],
        contains('authorization'),
      );
    });

    test('obcy origin nie dostaje zgody', () async {
      final response = await send(handler, 'OPTIONS', '/api/projects', {
        'origin': 'https://zla-strona.example',
        'access-control-request-method': 'POST',
      });
      expect(response.statusCode, 403);
      expect(response.headers['access-control-allow-origin'], isNull);
    });

    test('nagłówki CORS także na odpowiedziach błędów', () async {
      final response = await send(handler, 'GET', '/api/projects', {
        'origin': app,
      });
      expect(response.statusCode, 401);
      expect(response.headers['access-control-allow-origin'], app);
      expect(response.headers['vary'], 'origin');
    });
  });

  test('nagłówki bezpieczeństwa na odpowiedziach i błędach', () async {
    final handler = testHandler();
    for (final path in ['/api/info', '/api/projects']) {
      final response = await send(handler, 'GET', path);
      expect(
        response.headers['content-security-policy'],
        "default-src 'none'; frame-ancestors 'none'",
      );
      expect(response.headers['x-xss-protection'], '0');
    }
  });

  test('pliki statyczne nie dostają polityki API', () async {
    final dir = Directory.systemTemp.createTempSync('taskboard_public');
    addTearDown(() => dir.deleteSync(recursive: true));
    File('${dir.path}/index.html').writeAsStringSync('<h1>Tablica</h1>');
    final response = await send(testHandler(publicDir: dir.path), 'GET', '/');
    expect(response.statusCode, 200);
    expect(response.headers['content-security-policy'], isNull);
    expect(response.headers['x-content-type-options'], 'nosniff');
  });
}
```

Pomocnik testowy przekazuje `corsOrigins` i `rateLimiter` do `buildHandler`. Domyślnie limit jest wyłączony, żeby testy z wieloma żądaniami nie trafiały na `429`:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   bool tls = false,
+  Set<String> corsOrigins = const {},
+  TokenBuckets? rateLimiter,
 }) {
@@ … @@
     tls: tls,
+    corsOrigins: corsOrigins,
+    rateLimiter: rateLimiter,
   );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (106 linii)</summary>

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
  Set<String> corsOrigins = const {},
  TokenBuckets? rateLimiter,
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

Pełny plik konfiguracji z polami `corsOrigins` i `rateLimitPerMinute` (diff w sekcji 2):

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (144 linii)</summary>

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

  /// Originy aplikacji webowych, które mogą wołać API z przeglądarki.
  final Set<String> corsOrigins;

  /// Limit żądań na minutę z jednego adresu IP (0 = bez limitu).
  final int rateLimitPerMinute;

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CA`,
  /// `CORS_ORIGINS` (lista po przecinkach) i `RATE_LIMIT` (na minutę).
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
    );
  }
}
```

</details>

```
00:05 +162: All tests passed!
```

Na żywo:

```bash
CORS_ORIGINS=http://localhost:5000 RATE_LIMIT=5 dart run taskboard_server:server
curl -i localhost:8080/api/info
```

```
HTTP/1.1 200 OK
date: Thu, 03 Dec 2026 17:53:33 GMT
vary: origin
content-length: 59
referrer-policy: no-referrer
server-timing: app;dur=1.6
etag: W/"577913cabdbea334"
x-frame-options: SAMEORIGIN
content-type: application/json; charset=utf-8
x-xss-protection: 0
x-content-type-options: nosniff
content-security-policy: default-src 'none'; frame-ancestors 'none'
x-request-id: 4e0bf071a58c710aa3e13a8bca333b57

{"apiVersion":1,"serverTime":"2026-12-03T17:53:33.496602Z"}
```

Nie ma już `x-powered-by`. Preflight z dozwolonego originu:

```bash
curl -i -X OPTIONS -H 'origin: http://localhost:5000' \
  -H 'access-control-request-method: POST' \
  -H 'access-control-request-headers: authorization, content-type' \
  localhost:8080/api/projects
```

```
HTTP/1.1 204 No Content
access-control-allow-origin: http://localhost:5000
vary: origin
access-control-max-age: 600
access-control-allow-headers: authorization, content-type, if-none-match, idempotency-key, x-app-version, x-request-id
access-control-allow-methods: GET, HEAD, POST, PUT, PATCH, DELETE
...
```

Po wyczerpaniu limitu (5 na minutę, czyli jeden żeton co 12 sekund):

```
200 200 200 200 429 429 429
HTTP/1.1 429 Status 429
retry-after: 12
{"type":"about:blank","title":"Too Many Requests","status":429,"detail":"Za dużo żądań, spróbuj później","requestId":"2798be49564b2c49b842e949c42fcf5c"}
```

## 9. Lista kontrolna przed wdrożeniem

| Obszar | Sprawdź |
|--------|---------|
| Transport | HTTPS z pełnym łańcuchem certyfikatów, HSTS, przekierowanie z HTTP (4.1, 8.3) |
| Hasła | Argon2id, limit prób, brak enumeracji kont (4.2) |
| Tokeny | sekret poza repozytorium, krótkie tokeny dostępu, rotacja tokenów odświeżania (4.3) |
| Uprawnienia | każdy endpoint sprawdza rolę; testy „obcy widzi 404” obejmują nowe endpointy (4.5) |
| Wejście | walidacja, limity rozmiaru treści, parametry w SQL-u (2.3, 2.5, 3.1) |
| Pliki | typ po zawartości, bezpieczne nazwy (2.5) |
| Nagłówki | CSP, `nosniff`, brak `x-powered-by`, CORS z listą originów (4.6) |
| Sekrety i logi | nic w repozytorium, nic wrażliwego w logach (4.6, 8.1) |
| Zależności | aktualne, bez ostrzeżeń bezpieczeństwa (4.6) |
| Kopie | kopie zapasowe bazy i ich odtwarzanie przetestowane (8.3) |

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Limit żądań | wiadro żetonów na adres IP: seria do pojemności, potem średnie tempo | Za reverse proxy wszyscy mają adres proxy (moduł 8.3). |
| Nagłówki | CSP `default-src 'none'` (dla JSON-a), `referrer-policy`, `nosniff`, `x-xss-protection: 0` | `HttpServer` domyślnie włącza przestarzałe `x-xss-protection: 1`. |
| Nagłówek `x-powered-by` | `shelf_io.serve(..., poweredByHeader: null)` | Nie ogłaszaj, na czym działa serwer. |
| CORS | lista dozwolonych originów, preflight bez uwierzytelniania | CORS chroni użytkowników przeglądarek, nie API: `curl` go ignoruje. |
| Kolejność | CORS i nagłówki **na zewnątrz** obsługi błędów | Inaczej błędy (`401`, `422`) nie mają nagłówków i przeglądarka je ukrywa. |
| CSRF | tokeny w `Authorization` zamiast ciasteczek | Przy ciasteczkach: `SameSite`, tokeny CSRF. |
| XSS | JSON z `nosniff` i CSP; tekst wyświetlany jako tekst | `innerHTML` z danymi użytkownika w panelu webowym. |
| Sekrety | zmienne środowiskowe, pliki z prawami `600` | Nigdy w repozytorium, nigdy w logach. |
| Zależności | `pubspec.lock` w repozytorium, `dart pub outdated`, ostrzeżenia `dart pub get` | Każda zależność to kod, któremu ufasz. |

---

## Podsumowanie

- Obrona w głąb: każda warstwa może zawieść, więc żadna nie jest jedyna.
- Limit żądań wiadrem żetonów pozwala na serie, ale ogranicza średnie tempo. Za proxy kluczem musi być prawdziwy adres klienta.
- API wysyła ścisłą CSP, `nosniff`, `referrer-policy` i wyłącza przestarzałe `x-xss-protection`. Nie wysyła `x-powered-by`.
- CORS z listą dozwolonych originów, preflight obsłużony przed uwierzytelnianiem, nagłówki także na odpowiedziach błędów, czyli CORS na zewnątrz obsługi błędów.
- Tokeny w nagłówku czynią API odpornym na CSRF. XSS to sprawa sposobu wyświetlania danych po stronie klienta.
- Sekrety w zmiennych i plikach z ograniczonymi prawami, nigdy w repozytorium ani w logach. Zależności przeglądane i aktualizowane świadomie.

---

## Ćwiczenia

### Ćwiczenie 1: Kogo zatrzyma CORS? (Przewidź wynik)

API ma `CORS_ORIGINS=https://app.taskboard.example`. Które z tych żądań zostaną zablokowane i przez kogo?

1. Skrypt na `https://zla-strona.example` wysyła `fetch('https://api.taskboard.example/api/projects', {headers: {Authorization: 'Bearer ' + token}})`, gdzie `token` ukradł wcześniej.
2. Atakujący wysyła to samo żądanie przez `curl` z tym samym tokenem.
3. Aplikacja Flutter na Androidzie wysyła żądanie z poprawnym tokenem.
4. Aplikacja Flutter Web z `https://app.taskboard.example` wysyła żądanie z wygasłym tokenem.

<details><summary>Odpowiedź</summary>

1. Przeglądarka wyśle preflight, serwer odpowie `403` bez zgody, a przeglądarka **nie wyśle** właściwego żądania. Ale atakujący, który ma token, nie potrzebuje przeglądarki (punkt 2).
2. **Nic go nie zatrzyma.** CORS egzekwuje przeglądarka, a `curl` CORS nie zna. Serwer odpowie `200`. CORS nie chroni API przed klientem z tokenem. Chroni **użytkownika przeglądarki** przed stronami, które chciałyby działać w jego imieniu.
3. Brak blokady: aplikacje natywne nie podlegają CORS.
4. Serwer odpowie `401` z nagłówkami CORS (bo CORS stoi na zewnątrz obsługi błędów), aplikacja odczyta błąd i odświeży token (moduł 4.3).

</details>

### Ćwiczenie 2: Limit za proxy (Znajdź błąd)

Serwer działa za reverse proxy, więc każde żądanie przychodzi z adresu `127.0.0.1`. Ktoś poprawia klucz limitu:

```dart nocheck
rateLimit(
  buckets,
  (request) => request.headers['x-forwarded-for'] ?? request.clientAddress,
)
```

Co jest nie tak?

<details><summary>Odpowiedź</summary>

Nagłówek `X-Forwarded-For` może wysłać każdy klient. Atakujący dołącza do każdego żądania inny, losowy adres (`X-Forwarded-For: 1.2.3.<n>`) i każde żądanie trafia do nowego, pełnego wiadra. Limit przestaje działać. Do tego nagłówek może zawierać listę adresów (`klient, proxy1, proxy2`), więc cała lista staje się kluczem.

Poprawnie: ufać `X-Forwarded-For` **tylko** wtedy, gdy żądanie przyszło od znanego proxy (`clientAddress` jest adresem proxy), i brać z listy adres dopisany przez **twoje** proxy (ostatni, a nie pierwszy). Wszystko, co klient wpisał przed nim, może być fałszywe. Moduł 8.3 konfiguruje to razem z reverse proxy.

</details>

### Ćwiczenie 3: Limity na miarę (Zadanie)

Jeden limit 300 żądań na minutę dla wszystkiego to kompromis: za ostry dla aplikacji przewijającej długą listę, za łagodny dla uploadu zdjęć. Zaproponuj zróżnicowane limity: na co, z jakim kluczem i jakie wartości? Jak zrealizować je przy obecnej budowie (`TokenBuckets` + middleware)?

<details><summary>Propozycja rozwiązania</summary>

| Co | Klucz | Limit |
|----|-------|-------|
| całe API | adres IP | 300/min, pojemność 100 (ochrona przed zalewaniem) |
| odczyty zalogowanego | użytkownik | 600/min (przewijanie, synchronizacja) |
| upload załączników | użytkownik | 30/godz., pojemność 10 |
| rejestracja, reset hasła | adres IP | 5/godz. (e-maile wysyłane na dowolne adresy) |
| logowanie | konto + IP | limit prób z modułu 4.2 |

Realizacja: kilka instancji `TokenBuckets` i middleware `rateLimit` zakładany tylko na wybrane trasy. Na przykład router uploadu w osobnym `Pipeline` albo prosty test w handlerze: `final wait = uploads.take('user:${request.requiredUser.userId}'); if (wait > Duration.zero) throw TooManyRequests(...)`. Klucz „na użytkownika” wymaga, żeby limit działał **po** uwierzytelnianiu, czyli wewnątrz pipeline'u, bliżej routera niż limit na IP.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Autoryzacja](05-autoryzacja.md) · **Następny moduł:** [Podstawy WebSocket](../05-live/01-websocket.md) · [Spis treści](../README.md)
