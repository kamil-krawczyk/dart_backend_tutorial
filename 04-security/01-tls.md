---
id: "4.1"
title: "TLS: szyfrowanie transportu"
difficulty: "advanced"
section: "04-security"
prerequisites:
  - "Współbieżność i wydajność"
  - "dart:io — pliki, procesy i sieć (samouczek Darta, 10.4)"
---

# 4.1 TLS: szyfrowanie transportu

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Współbieżność i wydajność](../03-sqlite/05-wydajnosc.md), z pierwszego samouczka: [dart:io](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md); `openssl` (moduł 0.2)
- **Cele nauki:**
  1. Rozumieć, co TLS chroni (poufność, integralność, tożsamość serwera), a czego nie
  2. Rozumieć łańcuch zaufania: certyfikat, urząd certyfikacji (CA), nazwy w SAN
  3. Utworzyć lokalne CA i certyfikat serwera dla `localhost` i uruchomić serwer po HTTPS
  4. Skonfigurować klienta w Darcie, który ufa lokalnemu CA, i nie wyłączać weryfikacji certyfikatów
  5. Diagnozować problemy TLS przez `curl` i `openssl s_client`, wymusić HTTPS (HSTS, przekierowanie) i znać mTLS

---

## 1. Co daje TLS?

Bez TLS wszystko, co aplikacja wysyła, idzie przez sieć jawnym tekstem: hasło przy logowaniu, token w każdym żądaniu, treść zadań. Każdy w tej samej sieci Wi-Fi, każdy operator po drodze, każdy przejęty router może to przeczytać i **zmienić**. TLS (*Transport Layer Security*, następca SSL) daje trzy rzeczy:

| Ochrona | Co znaczy | Bez niej |
|---------|-----------|----------|
| **Poufność** | treść jest zaszyfrowana | podsłuch haseł i tokenów |
| **Integralność** | zmiana treści po drodze jest wykrywana | wstrzyknięcie złośliwych danych do odpowiedzi |
| **Tożsamość serwera** | klient wie, że rozmawia z właściwym serwerem | podstawiony serwer (*man-in-the-middle*) przechwytuje wszystko |

Czego TLS **nie** chroni:

- **Danych na serwerze.** Po odszyfrowaniu dane w bazie, logach i kopiach zapasowych są jawne. Hasła trzeba haszować (moduł 4.2), a logi czyścić z sekretów (moduł 8.1).
- **Metadanych.** Obserwator widzi adres IP i nazwę serwera (w SNI, patrz niżej), czas i rozmiar ruchu.
- **Przed samym klientem.** Zmodyfikowana aplikacja czy `curl` wyśle, co zechce. TLS gwarantuje kanał, a nie uczciwość drugiej strony, dlatego serwer zawsze waliduje dane (moduł 2.3).

### Handshake i łańcuch zaufania

Połączenie TLS 1.3 zaczyna się od uzgodnienia (*handshake*):

1. Klient wysyła `ClientHello`: obsługiwane szyfry, swój fragment klucza i **SNI** (*Server Name Indication*), czyli nazwę serwera, z którym chce rozmawiać. Na jednym adresie IP może działać wiele serwisów.
2. Serwer odpowiada `ServerHello` ze swoim fragmentem klucza. Od tej chwili wszystko jest szyfrowane. Następnie przesyła swój **certyfikat** i dowód, że ma pasujący klucz prywatny.
3. Klient weryfikuje certyfikat. Jeśli wszystko się zgadza, obie strony mają wspólny klucz sesji.

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: ClientHello, szyfry, fragment klucza, SNI localhost
    S-->>K: ServerHello, fragment klucza
    Note over K,S: od tej chwili wszystko jest szyfrowane
    S-->>K: certyfikat i dowód posiadania klucza prywatnego
    Note over K: weryfikacja certyfikatu:<br/>CA, nazwa w SAN, daty
    K->>S: żądanie HTTP, np. GET /health
    S-->>K: odpowiedź HTTP
```

Certyfikat to podpisane oświadczenie: „klucz publiczny X należy do serwera o nazwach Y, ważny od… do…”. Podpisuje je **urząd certyfikacji** (CA). Klient sprawdza:

- czy podpis pochodzi od CA, któremu ufa (system ma listę zaufanych CA, np. Let's Encrypt),
- czy nazwa, z którą się łączy, jest w polu **`subjectAltName`** (SAN) certyfikatu,
- czy certyfikat jest ważny (daty) i przeznaczony dla serwera (`extendedKeyUsage = serverAuth`).

W produkcji certyfikat wystawia publiczne CA, np. darmowe Let's Encrypt (moduł 8.3). Na `localhost` żadne publiczne CA certyfikatu nie wystawi, więc tworzymy **własne CA**, któremu ufają tylko nasze narzędzia.

### Co zbudujemy

Serwer tablicy zadań nauczy się działać po HTTPS, a klient CLI łączyć się z nim bez wyłączania weryfikacji:

1. **Certyfikaty** (sekcja 2): skrypt `tool/certs.sh` tworzy lokalne CA i podpisany nim certyfikat serwera dla `localhost`.
2. **Serwer po HTTPS** (sekcja 3): nowe zmienne `TLS_CERT`, `TLS_KEY` i `HTTP_REDIRECT_PORT`, `SecurityContext` w `bin/server.dart`, nagłówek HSTS i przekierowanie `308` z HTTP. Potem diagnoza przez `curl` i `openssl s_client`.
3. **Klient w Darcie** (sekcja 4): opcja `--ca`, która dodaje nasze CA do zaufanych, oraz przykład, dlaczego `badCertificateCallback` to nie rozwiązanie.
4. **Testy** (sekcja 5): prawdziwy serwer HTTPS w teście, z certyfikatami generowanymi przy każdym przebiegu.
5. **mTLS** (sekcja 6): osobny przykład, w którym certyfikat przedstawia także klient. Tablica zadań go nie używa.

Bez zmiennych `TLS_CERT` i `TLS_KEY` serwer działa po HTTP dokładnie jak dotąd, więc wcześniejsze ćwiczenia i testy nie wymagają certyfikatów.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Lokalne CA i certyfikat serwera

Skrypt w projekcie tworzy CA i certyfikat serwera. Robi to w trzech krokach, oznaczonych w komentarzach: klucz i certyfikat CA, klucz serwera z wnioskiem o certyfikat (CSR), a na koniec certyfikat serwera podpisany kluczem CA. Na końcu usuwa pliki pośrednie i odbiera innym użytkownikom prawo odczytu kluczy. Powstaje taki łańcuch zaufania:

```mermaid
flowchart LR
    CA["ca.key + ca.crt<br/>CN=Taskboard Dev CA"] -->|"podpisuje"| S["server.crt<br/>CN=localhost<br/>SAN: localhost, 127.0.0.1"]
    K["klient z zaufanym ca.crt"] -.->|"sprawdza podpis i SAN"| S
```

Skrypt:

```
#!/usr/bin/env bash
# Plik: packages/taskboard_server/tool/certs.sh
# Lokalne CA i certyfikat serwera dla localhost — TYLKO do pracy lokalnej.
set -euo pipefail
dir="${1:-certs}"
mkdir -p "$dir"
cd "$dir"

# 1. Własny urząd certyfikacji (CA): klucz i certyfikat ważny 10 lat.
openssl req -x509 -new -nodes -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -keyout ca.key -out ca.crt -days 3650 -subj "/CN=Taskboard Dev CA"

# 2. Klucz serwera i wniosek o certyfikat (CSR).
openssl req -new -nodes -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -keyout server.key -out server.csr -subj "/CN=localhost"

# 3. Certyfikat serwera podpisany przez CA. Nazwy, pod którymi serwer
#    jest dostępny, MUSZĄ być w subjectAltName — samo CN nie wystarcza.
cat > server.ext <<'EXT'
subjectAltName = DNS:localhost, IP:127.0.0.1
basicConstraints = CA:FALSE
keyUsage = digitalSignature
extendedKeyUsage = serverAuth
EXT
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 365 -extfile server.ext

rm server.csr server.ext
chmod 600 ca.key server.key
echo "Gotowe: $dir/ca.crt (zaufaj mu w klientach), $dir/server.crt, $dir/server.key"
```

```bash
bash packages/taskboard_server/tool/certs.sh certs
```

```
Gotowe: certs/ca.crt (zaufaj mu w klientach), certs/server.crt, certs/server.key
```

```bash
openssl x509 -in certs/server.crt -noout -subject -issuer -ext subjectAltName -dates
```

```
subject=CN=localhost
issuer=CN=Taskboard Dev CA
X509v3 Subject Alternative Name: 
    DNS:localhost, IP Address:127.0.0.1
notBefore=Dec  3 17:17:48 2026 GMT
notAfter=Dec  3 17:17:48 2027 GMT
```

Pliki:

| Plik | Co to | Komu |
|------|-------|------|
| `ca.crt` | certyfikat CA (publiczny) | wszystkim klientom, którzy mają ufać serwerowi |
| `ca.key` | klucz CA | **nikomu**: kto go ma, wystawi certyfikat dla dowolnej nazwy, któremu twoje narzędzia zaufają |
| `server.crt` | certyfikat serwera | serwerowi (wysyła go klientom) |
| `server.key` | klucz prywatny serwera | tylko serwerowi |

Katalog `certs/` trafia do `.gitignore`:

```
# Plik: .gitignore
.dart_tool/
.env
certs/
data/
*.db
*.db-*
```

Narzędzie `mkcert` robi to samo jednym poleceniem i od razu dodaje CA do zaufanych w systemie i przeglądarkach. Jest wygodne, ale wymaga instalacji. Skrypt pokazuje, co dzieje się pod spodem.

**Pułapka:** certyfikat z samym `CN=localhost`, bez `subjectAltName`. Kiedyś klienci sprawdzali nazwę w CN, dziś przeglądarki, `curl` i Dart patrzą wyłącznie na SAN. Taki certyfikat zostanie odrzucony, co pokazuje przykład w sekcji 4.

## 3. Serwer po HTTPS

Do uruchomienia serwera po HTTPS potrzebne są trzy zmiany: konfiguracja musi przyjąć ścieżki do certyfikatu i klucza, `main` musi z nich zbudować `SecurityContext`, a potok middleware dostaje nagłówek HSTS. Dochodzi też drugi, mały serwer po HTTP, który tylko przekierowuje na HTTPS.

### Konfiguracja

Konfiguracja dostaje ścieżki do certyfikatu i klucza (`TLS_CERT`, `TLS_KEY`, obie albo żadna) oraz opcjonalny port przekierowania z HTTP:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
+  /// Certyfikat (łańcuch PEM) i klucz prywatny serwera. Gdy oba są
+  /// ustawione, serwer działa po HTTPS.
+  final String? tlsCert;
+  final String? tlsKey;
+
+  /// Port, na którym serwer po HTTP przekierowuje na HTTPS (opcjonalny).
+  final int? httpRedirectPort;
+
+  bool get tls => tlsCert != null;
+
   const ServerConfig({
@@ … @@
     String? databasePath,
+    this.tlsCert,
+    this.tlsKey,
+    this.httpRedirectPort,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db';
@@ fromEnvironment @@
+    final (tlsCert, tlsKey) = (text('TLS_CERT'), text('TLS_KEY'));
+    if ((tlsCert == null) != (tlsKey == null)) {
+      throw FormatException(
+        'TLS_CERT i TLS_KEY trzeba podać razem',
+        tlsCert ?? tlsKey,
+      );
+    }
+    final redirect = number('HTTP_REDIRECT_PORT', 1, 65535);
+    if (redirect != null && tlsCert == null) {
+      throw FormatException('HTTP_REDIRECT_PORT wymaga TLS', '$redirect');
+    }
+
     return ServerConfig(
@@ … @@
       databasePath: text('DATABASE'),
+      tlsCert: tlsCert,
+      tlsKey: tlsKey,
+      httpRedirectPort: redirect,
     );
```

Dwa warunki w `fromEnvironment` łapią niespójne ustawienia, zanim serwer wystartuje. Porównanie `(tlsCert == null) != (tlsKey == null)` jest prawdziwe dokładnie wtedy, gdy podano tylko jedną z dwóch zmiennych. Przekierowanie na HTTPS bez HTTPS nie ma sensu, więc `HTTP_REDIRECT_PORT` bez certyfikatu też jest błędem. Oba przypadki rzucają `FormatException`, które `bin/server.dart` już zamienia na komunikat „Błędna konfiguracja” i kod 78. Getter `tls` sprawdza tylko certyfikat, bo po tych warunkach klucz jest ustawiony zawsze razem z nim.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (91 linii)</summary>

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY` i `HTTP_REDIRECT_PORT`.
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
    );
  }
}
```

</details>

### `SecurityContext` w `main`

`main` buduje `SecurityContext` i przekazuje go do `shelf_io.serve`:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
 import 'package:shelf/shelf_io.dart' as shelf_io;
+import 'package:taskboard_server/src/http/security_headers.dart';
 import 'package:taskboard_server/taskboard_server.dart';
@@ main() @@
+  SecurityContext? tls;
+  if (config.tls) {
+    try {
+      tls = SecurityContext()
+        ..useCertificateChain(config.tlsCert!)
+        ..usePrivateKey(config.tlsKey!);
+    } on Exception catch (e) {
+      stderr.writeln('Błędna konfiguracja TLS: $e');
+      exitCode = 78;
+      return;
+    }
+  }
+
   Directory(config.dataDir).createSync(recursive: true);
@@ … @@
     maxBodyBytes: config.maxBodyBytes,
+    tls: config.tls,
   );
-  final server = await shelf_io.serve(handler, config.host, config.port);
-  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
+  final server = await shelf_io.serve(
+    handler,
+    config.host,
+    config.port,
+    securityContext: tls,
+  );
+  final scheme = tls == null ? 'http' : 'https';
+  print('Serwer nasłuchuje na $scheme://${server.address.host}:${server.port}');
+
+  if (config.httpRedirectPort case final port?) {
+    await shelf_io.serve(redirectToHttps(server.port), config.host, port);
+    print('Przekierowanie http://${server.address.host}:$port → HTTPS');
+  }
```

W kontekście `useCertificateChain` wczytuje certyfikat (z pośrednimi, patrz pułapka niżej), a `usePrivateKey` pasujący do niego klucz. Kontekst powstaje przed otwarciem bazy, więc błąd w plikach TLS zatrzymuje start, zanim cokolwiek zostanie zmienione. Gdy `tls` jest `null`, `shelf_io.serve` nasłuchuje po zwykłym HTTP jak dotąd. Drugi serwer, na porcie `HTTP_REDIRECT_PORT`, nie ma żadnej logiki aplikacji, tylko handler `redirectToHttps` opisany niżej.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (70 linii)</summary>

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

  final handler = buildHandler(
    repository: SqliteRepository(db),
    attachments: AttachmentStore(config.dataDir),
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

Błędny plik certyfikatu czy klucza kończy start z kodem 78, zanim serwer zacznie przyjmować połączenia.

### HSTS i przekierowanie

Użytkownik, który wpisze w przeglądarce `taskboard.example` bez `https://`, łączy się najpierw po HTTP. Dwa mechanizmy kierują go na HTTPS:

- **Przekierowanie `308`** z portu HTTP na HTTPS (`HTTP_REDIRECT_PORT`). Kod `308`, a nie `301`, zachowuje metodę i treść żądania (moduł 1.3, ćwiczenie 3).
- **HSTS** (`strict-transport-security: max-age=...`): przeglądarka, która raz dostała ten nagłówek po HTTPS, przez podany czas **sama** zamienia `http://` na `https://`, zanim cokolwiek wyśle. Pierwsze żądanie po HTTP jest wciąż narażone, ale kolejne już nie.

Oba mechanizmy mieszczą się w nowym, krótkim pliku:

- **`hsts`** to middleware, który do każdej odpowiedzi dopisuje nagłówek `strict-transport-security`. Domyślnie na rok, czyli `max-age=31536000` sekund.
- **`redirectToHttps`** to kompletny handler, a nie middleware: odpowiada `308` na każde żądanie, z tym samym adresem, ale schematem `https` i portem serwera HTTPS. Ścieżka i zapytanie zostają bez zmian.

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
```

`buildHandler` dodaje HSTS tylko przy TLS. Wysłany po zwykłym HTTP nagłówek i tak zostałby zignorowany:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/routing.dart';
+import 'http/security_headers.dart';
 import 'openapi.dart';
@@ buildHandler(...) @@
   int maxBodyBytes = 10 * 1024 * 1024,
+  bool tls = false,
 }) {
@@ … @@
-  return const Pipeline()
-      .addMiddleware(logRequests())
+  var pipeline = const Pipeline().addMiddleware(logRequests());
+  if (tls) pipeline = pipeline.addMiddleware(hsts());
+  return pipeline
       .addMiddleware(requestId())
       .addMiddleware(errorHandling())
```

Łańcuch wywołań `Pipeline` trzeba było rozciąć na zmienną, bo middleware dochodzi warunkowo. `hsts` stoi tuż za `logRequests`, czyli na zewnątrz obsługi błędów: nagłówek dostaje każda odpowiedź, także `404` czy `500` utworzone przez `errorHandling`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (75 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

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
import 'routes/project_routes.dart';
import 'routes/task_routes.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({
  required TaskboardRepository repository,
  required AttachmentStore attachments,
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

Aplikacji mobilnych HSTS nie dotyczy, bo HTTP to dla nich decyzja programisty, a nie użytkownika. Android i iOS domyślnie i tak blokują nieszyfrowane połączenia (moduł 0.2).

### Sprawdzenie

```bash
PORT=8443 HTTP_REDIRECT_PORT=8080 TLS_CERT=certs/server.crt TLS_KEY=certs/server.key \
  dart run taskboard_server:server
```

```
Migracje schematu: 1, 2
Serwer nasłuchuje na https://127.0.0.1:8443
Przekierowanie http://127.0.0.1:8080 → HTTPS
```

```bash
curl -i --cacert certs/ca.crt https://localhost:8443/health
```

```
HTTP/1.1 200 OK
strict-transport-security: max-age=31536000
...

{"status":"ok","apiVersion":1}
```

Bez `--cacert` `curl` ufa tylko systemowym CA:

```bash
curl https://localhost:8443/health
```

```
curl: (60) SSL certificate problem: unable to get local issuer certificate
```

Nazwa spoza SAN (`--resolve` każe `curl` łączyć się z `127.0.0.1`, ale przedstawiać się jako `example.test`):

```bash
curl --cacert certs/ca.crt --resolve example.test:8443:127.0.0.1 https://example.test:8443/health
```

```
curl: (60) SSL: no alternative certificate subject name matches target host name 'example.test'
```

Przekierowanie i zwykłe HTTP na porcie HTTPS:

```bash
curl -i 'http://localhost:8080/api/info?x=1'
curl http://localhost:8443/health
```

```
HTTP/1.1 308 Status 308
location: https://localhost:8443/api/info?x=1
...
curl: (52) Empty reply from server
```

### `openssl s_client`

Najlepsze narzędzie do diagnozy TLS: pokazuje, co serwer naprawdę wysyła.

```bash
echo | openssl s_client -connect localhost:8443 -CAfile certs/ca.crt -servername localhost
```

Z długiego wyniku najważniejsze linie:

```
subject=CN=localhost
issuer=CN=Taskboard Dev CA
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
Verify return code: 0 (ok)
```

| Komunikat | Typowa przyczyna |
|-----------|------------------|
| `unable to get local issuer certificate` | klient nie ufa CA albo serwer nie wysłał certyfikatów pośrednich |
| `certificate has expired` | wygasły certyfikat (Let's Encrypt wystawia na 90 dni, moduł 8.3) |
| `no alternative certificate subject name matches` | nazwa spoza SAN |
| `Empty reply from server` / `wrong version number` | HTTP do portu HTTPS albo odwrotnie |

**Pułapka: niepełny łańcuch.** Publiczne CA podpisują certyfikaty certyfikatem **pośrednim**. `useCertificateChain` musi dostać plik z certyfikatem serwera **i** pośrednimi (u Let's Encrypt to `fullchain.pem`, a nie `cert.pem`). Przeglądarki często „naprawiają” brak pośredniego z pamięci podręcznej, więc w przeglądarce działa, a w aplikacji mobilnej czy `curl` nie.

## 4. Klient w Darcie

Klient CLI dostaje opcję `--ca`. Z nią używa `HttpClient` z kontekstem, który ufa systemowym CA **i** naszemu:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
 import 'package:http/http.dart' as http;
+import 'package:http/io_client.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
 
 const _usage = '''
-Użycie: taskboard_client [--server URL] <polecenie>
+Użycie: taskboard_client [--server URL] [--ca plik.crt] <polecenie>
@@ main(...) @@
     ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
+    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
     ..addOption('done', allowed: ['true', 'false'])
@@ … @@
-  final api = TaskboardApi(Uri.parse(args.option('server')!));
+  final api = TaskboardApi(
+    Uri.parse(args.option('server')!),
+    client: httpClient(args.option('ca')),
+  );
@@ … @@
     exitCode = 64; // EX_USAGE
+  } on HandshakeException catch (e) {
+    stderr.writeln('Błąd TLS: ${(e.osError?.message ?? e.message).trim()}');
+    exitCode = 69; // EX_UNAVAILABLE
   } on http.ClientException catch (e) {
@@ printTask(...) @@
+
+/// Klient HTTP; z [caFile] ufa dodatkowo certyfikatom podpisanym przez to CA.
+http.Client httpClient(String? caFile) {
+  if (caFile == null) return http.Client();
+  final context = SecurityContext(withTrustedRoots: true)
+    ..setTrustedCertificates(caFile);
+  return IOClient(HttpClient(context: context));
+}
```

Bez `--ca` nic się nie zmienia: `httpClient` zwraca zwykły `http.Client()`. Z opcją `withTrustedRoots: true` zachowuje systemowe CA, a `setTrustedCertificates` dokłada do nich nasze. Dzięki temu ten sam klient połączy się i z serwerem lokalnym, i z serwerem z certyfikatem od publicznego CA. Odrzucony certyfikat kończy się `HandshakeException`, które `main` zamienia na krótki komunikat „Błąd TLS” zamiast śladu stosu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (165 linii)</summary>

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
```

</details>

`IOClient` z `package:http/io_client.dart` opakowuje `HttpClient` z `dart:io` w interfejs `package:http`, więc `TaskboardApi` z pakietu wspólnego działa z nim bez zmian. Import `dart:io` jest tu w porządku, bo to program CLI, a nie pakiet wspólny.

```bash
dart run taskboard_client --server https://localhost:8443 --ca certs/ca.crt health
dart run taskboard_client --server https://localhost:8443 health
dart run taskboard_client --server https://127.0.0.1:8443 --ca certs/ca.crt health
```

```
status=ok apiVersion=1
Błąd TLS: CERTIFICATE_VERIFY_FAILED: application verification failure(handshake.cc:319)
status=ok apiVersion=1
```

Trzecie wywołanie działa, bo `127.0.0.1` jest w SAN jako adres IP.

### Pułapka: `badCertificateCallback`

Gdy klient odrzuca certyfikat, w internecie łatwo znaleźć „rozwiązanie”: `badCertificateCallback = (cert, host, port) => true`. Ta funkcja jest wywoływana, gdy weryfikacja się nie powiodła, a `true` znaczy „mimo to akceptuj”. To wyłącza **całą** ochronę tożsamości, a nie tylko problem z lokalnym CA.

Przykład w projekcie `proba` uruchamia trzy serwery HTTPS: prawdziwy, podstawiony (certyfikat dla `localhost` od obcego CA, jak u kogoś, kto przejął sieć) i z certyfikatem bez SAN. Pliki w `proba/certs/` tworzą `tool/certs.sh` oraz analogiczne polecenia `openssl` dla obcego CA i certyfikatu bez rozszerzenia SAN:

```dart
import 'dart:io';

/// Serwer HTTPS z podanym certyfikatem; odpowiada „tajne dane”.
Future<HttpServer> serwer(String cert, String key) async {
  final context = SecurityContext()
    ..useCertificateChain('certs/$cert')
    ..usePrivateKey('certs/$key');
  final server = await HttpServer.bindSecure('localhost', 0, context);
  server.listen(
    (request) => request.response
      ..write('tajne dane')
      ..close(),
  );
  return server;
}

Future<void> pobierz(String opis, HttpClient klient, int port) async {
  try {
    final request = await klient.getUrl(Uri.parse('https://localhost:$port/'));
    final response = await request.close();
    final body = await response.transform(systemEncoding.decoder).join();
    print('$opis: OK, „$body”');
  } on HandshakeException catch (e) {
    print('$opis: odrzucono (${e.osError?.message.trim()})');
  }
}

Future<void> main() async {
  final prawdziwy = await serwer('server.crt', 'server.key');
  final podstawiony = await serwer('obcy.crt', 'obcy.key'); // inne CA
  final bezSan = await serwer('bez-san.crt', 'bez-san.key'); // tylko CN

  final zaufaneCa = SecurityContext(withTrustedRoots: true)
    ..setTrustedCertificates('certs/ca.crt');
  final poprawny = HttpClient(context: zaufaneCa);
  final naiwny = HttpClient(context: zaufaneCa)
    ..badCertificateCallback = (cert, host, port) => true; // ❌

  await pobierz('poprawny → prawdziwy', poprawny, prawdziwy.port);
  await pobierz('poprawny → podstawiony', poprawny, podstawiony.port);
  await pobierz('poprawny → bez SAN', poprawny, bezSan.port);
  await pobierz('naiwny → podstawiony', naiwny, podstawiony.port);

  poprawny.close();
  naiwny.close();
  for (final s in [prawdziwy, podstawiony, bezSan]) {
    await s.close(force: true);
  }
}
// Oczekiwane wyjście:
// poprawny → prawdziwy: OK, „tajne dane”
// poprawny → podstawiony: odrzucono (CERTIFICATE_VERIFY_FAILED: application verification failure(handshake.cc:319))
// poprawny → bez SAN: odrzucono (CERTIFICATE_VERIFY_FAILED: application verification failure(handshake.cc:319))
// naiwny → podstawiony: OK, „tajne dane”
```

Poprawny klient odrzuca podstawiony serwer i certyfikat bez SAN. Klient z `badCertificateCallback` oddaje „tajne dane” podstawionemu serwerowi, a z hasłem czy tokenem zrobiłby to samo. Taki kod „tylko na chwilę, do testów” ma zwyczaj trafiać do produkcji. Właściwe rozwiązanie to zawsze zaufanie do konkretnego CA (`setTrustedCertificates`), a nie wyłączenie sprawdzania.

**We Flutterze:** na urządzeniu z Androidem czy iOS lokalnego CA można zaufać w aplikacji tak samo (`SecurityContext` z `setTrustedCertificates` z pliku w zasobach aplikacji), tylko w buildzie deweloperskim. **Certificate pinning**, czyli przyjmowanie tylko konkretnego certyfikatu albo klucza serwera, chroni nawet przed przejętym publicznym CA, ale ma cenę: gdy certyfikat serwera się zmieni (Let's Encrypt co 90 dni!), stare wersje aplikacji przestają działać. Jeśli już przypinasz, to klucz publiczny (a nie certyfikat), z zapasowym kluczem i planem rotacji.

## 5. Testy

Test uruchamia prawdziwy serwer HTTPS z certyfikatami wygenerowanymi przez `tool/certs.sh` w katalogu tymczasowym. W pliku są:

- `setUpAll`, który raz na cały plik tworzy certyfikaty i startuje serwer z `testHandler(tls: true)` na losowym porcie (`0`),
- test klienta, który ufa naszemu CA: dostaje `200` i nagłówek HSTS,
- test klienta bez naszego CA: połączenie kończy się `HandshakeException`,
- test `redirectToHttps`, wywołanego bezpośrednio jak zwykła funkcja, bez uruchamiania drugiego serwera.

```dart nocheck
// Plik: packages/taskboard_server/test/tls_test.dart
@Tags(['tls'])
library;

import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/security_headers.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  late Directory certs;
  late HttpServer server;

  setUpAll(() async {
    // Wymaga openssl (moduł 4.1); certyfikaty powstają przy każdym przebiegu.
    certs = Directory.systemTemp.createTempSync('taskboard_certs');
    final result = await Process.run('bash', ['tool/certs.sh', certs.path]);
    expect(result.exitCode, 0, reason: '${result.stderr}');

    final context = SecurityContext()
      ..useCertificateChain('${certs.path}/server.crt')
      ..usePrivateKey('${certs.path}/server.key');
    server = await shelf_io.serve(
      testHandler(tls: true),
      'localhost',
      0,
      securityContext: context,
    );
  });

  tearDownAll(() async {
    await server.close(force: true);
    certs.deleteSync(recursive: true);
  });

  Future<HttpClientResponse> get(HttpClient client) async {
    final request = await client.getUrl(
      Uri.parse('https://localhost:${server.port}/health'),
    );
    return request.close();
  }

  test('klient ufający naszemu CA: 200 i HSTS', () async {
    final context = SecurityContext(withTrustedRoots: true)
      ..setTrustedCertificates('${certs.path}/ca.crt');
    final client = HttpClient(context: context);
    addTearDown(client.close);

    final response = await get(client);
    expect(response.statusCode, 200);
    expect(
      response.headers.value('strict-transport-security'),
      'max-age=31536000',
    );
    await response.drain<void>();
  });

  test('klient bez naszego CA odrzuca certyfikat', () async {
    final client = HttpClient();
    addTearDown(client.close);
    await expectLater(get(client), throwsA(isA<HandshakeException>()));
  });

  test('przekierowanie na HTTPS zachowuje ścieżkę i zapytanie', () async {
    final response = await redirectToHttps(8443)(
      Request('GET', Uri.parse('http://localhost:8080/api/info?x=1')),
    );
    expect(response.statusCode, 308);
    expect(response.headers['location'], 'https://localhost:8443/api/info?x=1');
  });
}
```

`@Tags(['tls'])` oznacza testy wymagające `openssl`. Na komputerze bez niego można je pominąć przez `dart test -x tls`. Tag deklaruje plik konfiguracji testów:

```yaml
# Plik: packages/taskboard_server/dart_test.yaml
tags:
  # Testy wymagające openssl (moduł 4.1); pominięcie: dart test -x tls
  tls:
```

Pomocnik testowy dostał parametr `tls`, który przekazuje dalej do `buildHandler`:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   int maxBodyBytes = 10 * 1024 * 1024,
+  bool tls = false,
 }) => buildHandler(
@@ … @@
   maxBodyBytes: maxBodyBytes,
+  tls: tls,
 );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (29 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/helpers.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';

/// Repozytorium na świeżej bazie SQLite w pamięci, ze schematem.
SqliteRepository testRepository() {
  final db = openDatabase(':memory:');
  migrate(db);
  return SqliteRepository(db);
}

/// Handler aplikacji do testów: baza w pamięci i załączniki w świeżym
/// katalogu tymczasowym.
Handler testHandler({
  TaskboardRepository? repository,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
}) => buildHandler(
  repository: repository ?? testRepository(),
  attachments: AttachmentStore(
    Directory.systemTemp.createTempSync('taskboard_test').path,
  ),
  publicDir: publicDir,
  maxBodyBytes: maxBodyBytes,
  tls: tls,
);
```

</details>

```
00:05 +90: All tests passed!
```

## 6. mTLS: certyfikat także po stronie klienta

Zwykle tylko serwer udowadnia tożsamość, a klient loguje się hasłem czy tokenem (moduły 4.2–4.4). W **mTLS** (*mutual TLS*) klient też przedstawia certyfikat podpisany przez CA, któremu ufa serwer. To mocny sposób uwierzytelniania **maszyn**: skryptu raportów, innego serwisu, urządzenia IoT. Klucz nigdy nie jest wysyłany, a certyfikat można odwołać.

`shelf_io.serve` nie udostępnia opcji `requestClientCertificate`, więc przykład korzysta bezpośrednio z `dart:io`. Certyfikat klienta (`klient.crt`, `CN=raporty-nocne`) podpisało nasze CA z rozszerzeniem `extendedKeyUsage = clientAuth`, a `obcy-klient.crt` obce CA:

```dart
import 'dart:io';

Future<void> main() async {
  // Serwer: własny certyfikat + CA, któremu ufa przy certyfikatach KLIENTÓW.
  final context = SecurityContext()
    ..useCertificateChain('certs/server.crt')
    ..usePrivateKey('certs/server.key')
    ..setTrustedCertificates('certs/ca.crt');
  final server = await HttpServer.bindSecure(
    'localhost',
    0,
    context,
    requestClientCertificate: true,
  );
  server.listen((request) {
    final cert = request.certificate;
    request.response
      ..statusCode = cert == null ? 401 : 200
      ..write(cert == null ? 'brak certyfikatu' : 'witaj, ${cert.subject}')
      ..close();
  });

  Future<void> zadanie(String opis, {String? cert, String? key}) async {
    final ctx = SecurityContext()..setTrustedCertificates('certs/ca.crt');
    if (cert != null) {
      ctx
        ..useCertificateChain('certs/$cert')
        ..usePrivateKey('certs/$key');
    }
    final client = HttpClient(context: ctx);
    try {
      final request = await client.getUrl(
        Uri.parse('https://localhost:${server.port}/'),
      );
      final response = await request.close();
      final body = await response.transform(systemEncoding.decoder).join();
      print('$opis: ${response.statusCode} $body');
    } on Exception catch (e) {
      print('$opis: ${e.runtimeType}');
    } finally {
      client.close();
    }
  }

  await zadanie(
    'z certyfikatem od naszego CA',
    cert: 'klient.crt',
    key: 'klient.key',
  );
  await zadanie('bez certyfikatu');
  await zadanie(
    'z certyfikatem od obcego CA',
    cert: 'obcy-klient.crt',
    key: 'obcy-klient.key',
  );
  await server.close(force: true);
}
// Oczekiwane wyjście:
// z certyfikatem od naszego CA: 200 witaj, /CN=raporty-nocne
// bez certyfikatu: 401 brak certyfikatu
// z certyfikatem od obcego CA: HttpException
```

Klient bez certyfikatu łączy się, ale `request.certificate` jest `null`, więc serwer sam decyduje, co z tym zrobić (tu `401`). Certyfikatu od obcego CA serwer nie przyjmuje już na etapie handshake'u, a klient dostaje zerwane połączenie. W praktyce mTLS najczęściej konfiguruje się na reverse proxy (moduł 8.3), które przekazuje serwerowi tożsamość klienta w nagłówku. W tablicy zadań dla integracji maszynowych użyjemy prostszych kluczy API (moduł 4.5).

---

## Ściągawka

| Zagadnienie | W Darcie / narzędziach | Na co uważać |
|-------------|------------------------|--------------|
| Serwer HTTPS | `SecurityContext()..useCertificateChain(...)..usePrivateKey(...)` + `shelf_io.serve(..., securityContext:)` | Klucz prywatny nie może trafić do repozytorium. |
| Certyfikat | podpisany przez CA, z nazwami w `subjectAltName` | Samo `CN=localhost` bez SAN jest odrzucane. |
| Klient ufający CA | `SecurityContext(withTrustedRoots: true)..setTrustedCertificates('ca.crt')` | Bez tego: `CERTIFICATE_VERIFY_FAILED`. |
| „Szybka naprawa” | `badCertificateCallback = (...) => true` | Wyłącza całą ochronę: podstawiony serwer dostaje dane. |
| `curl` | `--cacert certs/ca.crt` | Nie używaj `-k` poza jednorazową diagnozą. |
| Diagnoza | `openssl s_client -connect host:port -CAfile ca.crt` | Pokazuje certyfikat, łańcuch, protokół i wynik weryfikacji. |
| Wymuszenie HTTPS | nagłówek `strict-transport-security`, przekierowanie `308` | HSTS działa tylko w przeglądarkach i tylko po HTTPS. |
| mTLS | `HttpServer.bindSecure(..., requestClientCertificate: true)` | Klient też przedstawia certyfikat. Do komunikacji serwer–serwer. |
| Ćwiczenia | HTTP; HTTPS przez `TLS_CERT` i `TLS_KEY` | Projekt końcowy (moduł 9.1) działa po HTTPS. |

---

## Podsumowanie

- TLS daje poufność, integralność i tożsamość serwera. Nie chroni danych na serwerze, metadanych ani przed nieuczciwym klientem.
- Klient ufa certyfikatowi podpisanemu przez znane CA i zawierającemu nazwę w SAN. Na `localhost` tworzymy własne CA. Jego klucz to sekret.
- Serwer: `SecurityContext` z łańcuchem certyfikatów i kluczem przekazany do `shelf_io.serve`. HSTS i przekierowanie `308` kierują przeglądarki na HTTPS.
- Klient: `setTrustedCertificates` z naszym CA. `badCertificateCallback` zwracające `true` wyłącza całą ochronę.
- Diagnoza: `curl --cacert`, `openssl s_client`. W produkcji zawsze pełny łańcuch (`fullchain.pem`).
- mTLS uwierzytelnia klientów certyfikatami, dobrze sprawdza się między maszynami.

---

## Ćwiczenia

### Ćwiczenie 1: Co zobaczy klient? (Przewidź wynik)

Serwer działa z `certs/server.crt` (SAN: `localhost`, `127.0.0.1`). Co zwróci każde polecenie?

1. `curl --cacert certs/ca.crt https://localhost:8443/health`
2. `curl --cacert certs/server.crt https://localhost:8443/health`
3. `curl --cacert certs/ca.crt https://[::1]:8443/health`
4. `curl -k https://localhost:8443/health`
5. `curl --cacert certs/ca.crt http://localhost:8443/health`

<details><summary>Odpowiedź</summary>

1. `{"status":"ok","apiVersion":1}`: zaufane CA, nazwa w SAN.
2. To zależy od biblioteki TLS, i to jest właściwa odpowiedź. `curl` na macOS (`SecureTransport`) zwraca odpowiedź serwera, Dart (`--ca certs/server.crt` w kliencie CLI) też. Obie biblioteki akceptują zaufany certyfikat serwera jako kotwicę, mimo że nie jest certyfikatem CA. `openssl s_client -CAfile certs/server.crt` ten sam certyfikat odrzuca (`Verify return code: 21 (unable to verify the first certificate)`). Zaufanie bezpośrednio certyfikatowi serwera działa jak *pinning* (sekcja 4): przestanie działać przy pierwszej wymianie certyfikatu. Ufaj CA, a nie certyfikatowi serwera.
3. `curl: (7) Failed to connect to ::1 port 8443`: serwer nasłuchuje na `127.0.0.1`, a `::1` to adres IPv6. Gdyby nasłuchiwał na obu, wynik i tak byłby błędem `(60)`, bo `::1` nie ma w SAN.
4. Odpowiedź serwera: `-k` (`--insecure`) wyłącza weryfikację, czyli ten sam błąd co `badCertificateCallback`. Przydatne tylko do jednorazowej diagnozy.
5. `Empty reply from server` (`52`): zwykłe HTTP na porcie, który czeka na handshake TLS.

</details>

### Ćwiczenie 2: Działa u mnie (Znajdź błąd)

Serwer produkcyjny dostał certyfikat od Let's Encrypt. Administrator ustawił `TLS_CERT=/etc/letsencrypt/live/taskboard.example/cert.pem`. W przeglądarce strona działa, ale aplikacja Flutter na części telefonów i `curl` zgłaszają `unable to get local issuer certificate`. Co jest nie tak?

<details><summary>Odpowiedź</summary>

`cert.pem` zawiera tylko certyfikat serwera, bez certyfikatu pośredniego, którym podpisuje Let's Encrypt. Klient zna certyfikat główny (*root*), ale nie potrafi zbudować łańcucha od niego do certyfikatu serwera. Przeglądarki często mają pośredni w pamięci podręcznej albo go dociągają, więc „u mnie działa”. Aplikacje i `curl` tego nie robią. Poprawnie: `TLS_CERT=.../fullchain.pem` (certyfikat serwera + pośrednie). `openssl s_client` pokazałby w sekcji `Certificate chain` tylko jeden certyfikat zamiast dwóch.

</details>

### Ćwiczenie 3: Certyfikat dla telefonu w sieci domowej (Zadanie)

Chcesz testować aplikację na telefonie w tej samej sieci Wi-Fi, a komputer ma adres `192.168.1.20`. Co trzeba zmienić w skrypcie `certs.sh`, w konfiguracji serwera i po stronie telefonu? Nie wykonuj tego, jeśli nie masz telefonu, tylko opisz kroki.

<details><summary>Rozwiązanie</summary>

1. **SAN:** dopisać adres IP: `subjectAltName = DNS:localhost, IP:127.0.0.1, IP:192.168.1.20` i wygenerować certyfikat serwera ponownie. CA może zostać to samo.
2. **Adres nasłuchu:** `HOST=0.0.0.0` (moduł 0.2), bo `127.0.0.1` nie jest osiągalny z sieci. To otwiera serwer dla całej sieci, więc tylko w zaufanej sieci domowej.
3. **Telefon:** musi ufać CA. Albo instalujesz `ca.crt` jako zaufany certyfikat użytkownika w ustawieniach systemu (Android od wersji 7 domyślnie **nie** ufa certyfikatom użytkownika w aplikacjach, potrzebna jest konfiguracja `network_security_config`), albo aplikacja w buildzie deweloperskim ufa CA sama, przez `SecurityContext.setTrustedCertificatesBytes` z plikiem w zasobach.

Prościej bywa wystawić serwer deweloperski przez tunel z publicznym certyfikatem, ale to wymaga zewnętrznej usługi. Dlatego samouczek zostaje na hoście.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Przegląd: Drift](../03-sqlite/06-drift.md) · **Następny moduł:** [Hasła i konta](02-hasla-konta.md) · [Spis treści](../README.md)
