---
id: "8.3"
title: "Wdrożenie"
difficulty: "advanced"
section: "08-production"
prerequisites:
  - "Logi, monitoring i zamykanie"
  - "TLS"
---

# 8.3 Wdrożenie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Logi, monitoring i zamykanie](01-logi-zamykanie.md), [TLS](../04-security/01-tls.md)
- **Cele nauki:**
  1. Zbudować samodzielny pakiet serwera przez `dart build cli` i wiedzieć, dlaczego nie `dart compile exe`
  2. Wybrać miejsce terminacji TLS i wymieniać certyfikat bez restartu
  3. Poprawnie odczytać adres klienta za odwrotnym proxy, nie dając się oszukać nagłówkiem `X-Forwarded-For`
  4. Robić spójne kopie zapasowe SQLite przy działającym serwerze i odtwarzać je
  5. Uruchamiać w tle zadania porządkowe: przycinanie dziennika, wygasłe klucze, stare powiadomienia

---

## 1. Pakiet do wdrożenia

Do tej pory serwer działał tak, jak uruchamia go programista: `dart run` w katalogu z kodem, na własnym komputerze. Na maszynie produkcyjnej dochodzą sprawy, których na laptopie nie widać. Program musi startować bez SDK. Ruch przychodzi przez HTTPS, zwykle przez pośrednika (odwrotne proxy), który zasłania prawdziwy adres klienta. Baza musi przetrwać awarię dysku i nieudaną migrację, a tabele pomocnicze nie mogą rosnąć bez końca.

Ten moduł przechodzi przez te sprawy po kolei. Zaczynamy od tego, co właściwie kopiujemy na serwer.

Na serwer produkcyjny nie kopiuje się katalogu z kodem i nie uruchamia `dart run`, bo wymagałoby to Dart SDK, pobierania pakietów przy każdym starcie i kompilacji JIT. Dart kompiluje program z góry (AOT) do natywnego pliku wykonywalnego. Klasyczne `dart compile exe` tu jednak odmawia:

```
$ dart compile exe bin/server.dart -o server
'dart compile' does not support build hooks, use 'dart build' instead.
Packages with build hooks: sqlite3.
```

Pakiet `sqlite3` dostarcza bibliotekę natywną SQLite przez kroki budowania (*build hooks*, moduł 3.1), a te obsługuje tylko `dart build`:

```
$ dart build cli --target bin/server.dart -o build/server
Generated: .../build/bundle/bin/server
$ find build/bundle -type f
build/bundle/bin/server
build/bundle/lib/libsqlite3.dylib
```

Wynikiem jest katalog `bundle` z plikiem wykonywalnym i bibliotekami, które wolno przenieść w całości. Plik wykonywalny szuka bibliotek w `../lib` względem siebie. Na Linuksie zamiast `.dylib` będzie `.so`, a skompilowany program trafia do biblioteki obok (sekcja 6). Budować trzeba na tym samym systemie i architekturze, na której serwer będzie działał (albo w kontenerze z tym systemem).

Przeniesiony pakiet działa bez SDK i bez kodu źródłowego:

```
$ cp -R build/bundle deploy/taskboard
$ cd deploy
$ DATA_DIR=$PWD/data PORT=8096 TOKEN_SECRET=... LOG_FORMAT=json ./taskboard/bin/server
{"time":"2026-12-03T22:34:59.509446Z","level":"info","msg":"migrations","applied":[1,2,3,4,5,6,7,8,9,10,11]}
{"time":"2026-12-03T22:34:59.510394Z","level":"info","msg":"listening","url":"http://127.0.0.1:8096"}
```

Start trwa ułamek sekundy, bez kompilacji. Katalog `build/` nie trafia do repozytorium:

```
# Plik: .gitignore
.dart_tool/
.env
certs/
data/
*.db
*.db-*
coverage/
build/
```

### Co zbudujemy

Pakiet to dopiero początek. Reszta modułu buduje wokół niego środowisko produkcyjne:

1. **TLS** (sekcja 2): wybór między proxy a TLS w Darcie. W tym drugim przypadku serwer wczytuje odnowiony certyfikat po sygnale `SIGHUP`, bez restartu.
2. **Adres klienta** (sekcja 3): nowe middleware `forwardedFor` odczytuje `X-Forwarded-For`, ale tylko od proxy z listy `TRUSTED_PROXIES`.
3. **Kopie zapasowe** (sekcja 4): nowa klasa `Maintenance` robi spójne kopie bazy, a serwer wywołuje ją co dobę i przed migracjami. Do tego narzędzie `tool/backup.dart` i procedura odtworzenia.
4. **Porządki** (sekcja 5): ta sama klasa co godzinę usuwa z bazy dane, które przestały być potrzebne.
5. **Usługa** (sekcja 6): systemd albo obraz kontenera, który uruchamia pakiet i zatrzymuje go sygnałem `SIGTERM`.

Docelowo całość wygląda tak:

```mermaid
flowchart LR
    K["klient:<br/>aplikacja, przeglądarka"] -->|"HTTPS"| P["odwrotne proxy, np. Caddy:<br/>TLS i certyfikaty"]
    P -->|"HTTP na 127.0.0.1:8080,<br/>nagłówek X-Forwarded-For"| S["serwer Dart<br/>z pakietu bundle"]
    S --> D["SQLite w DATA_DIR"]
    S -->|"VACUUM INTO co dobę<br/>i przed migracjami"| B["kopie w BACKUP_DIR"]
    U["systemd albo kontener"] -. "start, restart, SIGTERM" .-> S
```

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. TLS w produkcji

W module 4.1 serwer sam obsługiwał TLS (`TLS_CERT`, `TLS_KEY`). W produkcji są dwie drogi:

| | TLS w Darcie | Odwrotne proxy (Caddy, nginx) |
|---|--------------|-------------------------------|
| Certyfikat | `certbot` odnawia pliki, serwer musi je wczytać ponownie | Caddy sam pobiera i odnawia certyfikaty Let's Encrypt (ACME) |
| HTTP/2, HTTP/3 | nie (`dart:io` obsługuje HTTP/1.1) | tak |
| Kompresja, pliki statyczne, limity | w aplikacji | w proxy |
| Kilka instancji za jednym adresem | nie | tak (równoważenie obciążenia) |
| Prostota | jeden proces | dwa procesy, ale gotowe narzędzia |

Zwykle wybiera się proxy. Dart słucha wtedy po HTTP na `127.0.0.1`, a proxy przyjmuje HTTPS z internetu. Przykładowy `Caddyfile`:

```
taskboard.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

To cała konfiguracja: Caddy pobiera certyfikat dla `taskboard.example.com`, odnawia go, przekierowuje HTTP na HTTPS i obsługuje WebSockety. Dodaje też nagłówek `X-Forwarded-For` z adresem klienta (sekcja 3). Nagłówki bezpieczeństwa i HSTS (moduł 4.6) dalej ustawia nasz serwer: przy TLS w proxy trzeba mu tylko powiedzieć, że ruch jest szyfrowany, np. ustawiając HSTS niezależnie od `tls` w `buildHandler`.

### Nowy certyfikat bez restartu

Jeśli TLS obsługuje Dart, odnowiony certyfikat trzeba wczytać. `SecurityContext` jest przypisany do gniazda przy jego otwarciu, więc restart byłby najprostszy, ale zrywa połączenia na żywo. Lepiej otworzyć **drugie** gniazdo z nowym certyfikatem na tym samym porcie (`shared: true`) i porządnie zamknąć stare. Trwające połączenia kończą się na starym certyfikacie, a nowe dostają nowy. Wyzwalaczem jest sygnał `SIGHUP`, tradycyjnie oznaczający „wczytaj konfigurację ponownie”. `certbot` uruchomi go sam po odnowieniu:

```bash
certbot renew --deploy-hook 'systemctl kill --signal=HUP taskboard'
```

W `bin/server.dart` potrzebne są trzy zmiany. Tworzenie `SecurityContext` przenosimy do lokalnej funkcji `loadTls`, bo certyfikat wczytujemy teraz dwa razy: przy starcie i po sygnale. Gniazdo otwieramy z `shared: true`, żeby drugie mogło słuchać na tym samym porcie, a `server` staje się zmienną (`var`), bo po wymianie wskazuje na nowy serwer. Na koniec dochodzi obsługa samego sygnału:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
+  SecurityContext loadTls() => SecurityContext()
+    ..useCertificateChain(config.tlsCert!)
+    ..usePrivateKey(config.tlsKey!);
   SecurityContext? tls;
   if (config.tls) {
     try {
-      tls = SecurityContext()
-        ..useCertificateChain(config.tlsCert!)
-        ..usePrivateKey(config.tlsKey!);
+      tls = loadTls();
     } on Exception catch (e) {
@@ … @@
-  final server = await shelf_io.serve(
+  var server = await shelf_io.serve(
     handler,
@@ … @@
     poweredByHeader: null, // nie ogłaszamy, na czym działa serwer
+    shared: true, // pozwala podmienić serwer przy wymianie certyfikatu
   );
@@ … @@
+  // --- Nowy certyfikat bez restartu (moduł 8.3): `kill -HUP <pid>` ---
+  // Certyfikat TLS jest wczytywany przy otwieraniu gniazda, więc nowy
+  // wymaga nowego gniazda. Otwieramy drugie na tym samym porcie
+  // (`shared: true`), a stare zamykamy: trwające połączenia kończą się na
+  // starym certyfikacie, nowe dostają nowy, nikt nie widzi przerwy.
+  if (config.tls && !Platform.isWindows) {
+    ProcessSignal.sighup.watch().listen((_) async {
+      try {
+        final replacement = await shelf_io.serve(
+          handler,
+          config.host,
+          server.port,
+          securityContext: loadTls(),
+          poweredByHeader: null,
+          shared: true,
+        );
+        final old = server;
+        server = replacement;
+        await old.close();
+        log.info('tls.reloaded');
+      } on Exception catch (e) {
+        // Zły plik certyfikatu: zostajemy przy starym, zamiast przestać działać.
+        log.error('tls.reload_failed', {'error': e});
+      }
+    });
+  }
```

Kolejność w obsłudze sygnału ma znaczenie. Jeśli `loadTls()` rzuci wyjątek (np. uszkodzony plik), nowe gniazdo w ogóle nie powstaje, a stare działa dalej. Stary serwer zamykamy dopiero wtedy, gdy nowy już słucha. `old.close()` bez `force` pozwala trwającym żądaniom się dokończyć, tak jak przy zamykaniu z modułu 8.1. A ponieważ `server` wskazuje już na nowy serwer, blok zamykania na końcu `main` zamknie właściwe gniazdo.

Pełny plik poniżej zawiera już też zmiany z dalszych sekcji: przekazanie `trustedProxies` (sekcja 3), kopie zapasowe (sekcja 4) i zadania w tle (sekcja 5). Omawiamy je na miejscu.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (219 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:async';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/data/migrations.dart' show migrations;
import 'package:taskboard_server/src/http/security_headers.dart';
import 'package:taskboard_server/src/live/live_handler.dart' show CloseCodes;
import 'package:taskboard_server/src/maintenance/maintenance.dart';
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

  SecurityContext loadTls() => SecurityContext()
    ..useCertificateChain(config.tlsCert!)
    ..usePrivateKey(config.tlsKey!);
  SecurityContext? tls;
  if (config.tls) {
    try {
      tls = loadTls();
    } on Exception catch (e) {
      stderr.writeln('Błędna konfiguracja TLS: $e');
      exitCode = 78;
      return;
    }
  }

  final log = Logger(json: config.logJson, minimum: config.logLevel);
  Directory(config.dataDir).createSync(recursive: true);
  final db = openDatabase(config.databasePath);
  final events = EventLog(db);
  final maintenance = Maintenance(db, events);
  void backup(String reason) {
    if (config.backupDir case final dir?) {
      final path = maintenance.backup(dir, keep: config.backupKeep);
      log.info('backup', {'path': path, 'reason': reason});
    }
  }

  // Kopia PRZED migracjami: jeśli nowa wersja zepsuje schemat, jest do
  // czego wrócić (razem z poprzednią wersją programu).
  if (db.userVersion > 0 && db.userVersion < migrations.length) {
    backup('przed migracjami');
  }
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
    events,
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
    trustedProxies: config.trustedProxies,
  );
  var server = await shelf_io.serve(
    handler,
    config.host,
    config.port,
    securityContext: tls,
    poweredByHeader: null, // nie ogłaszamy, na czym działa serwer
    shared: true, // pozwala podmienić serwer przy wymianie certyfikatu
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

  // --- Nowy certyfikat bez restartu (moduł 8.3): `kill -HUP <pid>` ---
  // Certyfikat TLS jest wczytywany przy otwieraniu gniazda, więc nowy
  // wymaga nowego gniazda. Otwieramy drugie na tym samym porcie
  // (`shared: true`), a stare zamykamy: trwające połączenia kończą się na
  // starym certyfikacie, nowe dostają nowy, nikt nie widzi przerwy.
  if (config.tls && !Platform.isWindows) {
    ProcessSignal.sighup.watch().listen((_) async {
      try {
        final replacement = await shelf_io.serve(
          handler,
          config.host,
          server.port,
          securityContext: loadTls(),
          poweredByHeader: null,
          shared: true,
        );
        final old = server;
        server = replacement;
        await old.close();
        log.info('tls.reloaded');
      } on Exception catch (e) {
        // Zły plik certyfikatu: zostajemy przy starym, zamiast przestać działać.
        log.error('tls.reload_failed', {'error': e});
      }
    });
  }

  // --- Zadania w tle (moduł 8.3): porządki co godzinę, kopia co dobę ---
  final timers = [
    Timer.periodic(const Duration(hours: 1), (_) {
      log.info('maintenance', maintenance.runOnce());
    }),
    Timer.periodic(const Duration(days: 1), (_) => backup('codzienna')),
  ];

  // --- Zamykanie (moduł 8.1): SIGTERM (systemd, Docker, kill) i Ctrl+C ---
  final signal = await Future.any([
    ProcessSignal.sigint.watch().first,
    // Windows nie obsługuje SIGTERM: watch() rzuca tam wyjątek.
    if (!Platform.isWindows) ProcessSignal.sigterm.watch().first,
  ]);
  log.info('shutdown', {'signal': signal.name});
  // 1. /ready odpowiada 503: równoważnik obciążenia przestaje nas wybierać.
  readiness.shuttingDown = true;
  for (final timer in timers) {
    timer.cancel();
  }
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

Sprawdzenie na certyfikatach z `tool/certs.sh` (moduł 4.1). Nowy certyfikat jest podpisany tym samym CA, jak po odnowieniu:

```
--- certyfikat przed: serial=78F6A4F8F192D40ACDAD52986F146021B01EC81C
--- po kill -HUP: serial=78F6A4F8F192D40ACDAD52986F146021B01EC81D
{"status":"ok","apiVersion":1}
--- po kill -HUP z uszkodzonym plikiem: serial=78F6A4F8F192D40ACDAD52986F146021B01EC81D
```

```json
{"time":"2026-12-03T22:38:03.143602Z","level":"info","msg":"tls.reloaded"}
{"time":"2026-12-03T22:38:04.190776Z","level":"error","msg":"tls.reload_failed","error":"TlsException: Failure in useCertificateChainBytes (OS Error: \n\tBAD_PKCS12_DATA(pkcs8_x509.cc:561), errno = 318767204)"}
```

Uszkodzony plik nie wyłączył serwera: błąd trafił do logu, a serwer dalej podaje poprzedni certyfikat.

## 3. Adres klienta za proxy

Za proxy każde połączenie przychodzi z adresu proxy (`127.0.0.1`). Limity żądań (moduł 4.6), blokada logowania (moduł 4.2), log żądań i log audytowy widziałyby jednego „klienta” dla całego internetu. Prawdziwy adres przekazuje proxy w nagłówku:

```
X-Forwarded-For: 203.0.113.7
```

Nagłówek to jednak zwykły tekst od klienta. Bez proxy każdy może wysłać `X-Forwarded-For: 1.2.3.4` i za każdym razem być kimś innym: obejść limit logowań, podszyć się w logu audytowym pod cudzy adres. Dlatego:

- wierzymy nagłówkowi **tylko** wtedy, gdy połączenie przyszło od proxy z listy `TRUSTED_PROXIES`,
- czytamy łańcuch **od prawej**. Każde proxy dopisuje adres, od którego przyszło połączenie, na końcu. Klient może wpisać cokolwiek na początku (`X-Forwarded-For: 10.0.0.1`), a nasze proxy dopisze jego prawdziwy adres za tym: `10.0.0.1, 203.0.113.7`. Pierwszy od prawej adres, który nie jest naszym proxy, to klient.

Na przykładzie z pułapką, w której klient próbuje podać fałszywy adres:

```mermaid
flowchart LR
    C["klient 203.0.113.7<br/>wysyła X-Forwarded-For: 10.0.0.1"] --> P["nasze proxy 127.0.0.1<br/>dopisuje adres połączenia"]
    P -->|"X-Forwarded-For: 10.0.0.1, 203.0.113.7"| F{"forwardedFor:<br/>połączenie od zaufanego proxy?"}
    F -->|"nie"| A["adres połączenia"]
    F -->|"tak: od prawej,<br/>pierwszy spoza listy"| B["203.0.113.7"]
```

Robi to nowe middleware `forwardedFor` w pliku `forwarded.dart`. W pliku są trzy elementy:

- **`forwardedFor(trustedProxies)`**: middleware, które odczytuje łańcuch i zapisuje znaleziony adres klienta w `context` żądania. Gdy nagłówka nie ma albo połączenie nie przyszło od zaufanego proxy, przepuszcza żądanie bez zmian.
- **`_peer`**: adres samego połączenia TCP, który `shelf_io` udostępnia w `context` pod kluczem `shelf.io.connection_info`.
- **rozszerzenie `ClientAddress`** z getterem `clientAddress`: adres z `context`, jeśli middleware go ustawiło, a w przeciwnym razie adres połączenia.

Getter nazywa się tak samo jak dotychczasowy z modułu 4.3. Limit żądań, log żądań i log audytowy korzystają z `request.clientAddress`, więc nie wymagają zmian: od razu dostają prawdziwy adres.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/forwarded.dart
import 'dart:io';

import 'package:shelf/shelf.dart';

const _clientKey = 'taskboard.client_address';

/// Adres klienta za odwrotnym proxy (moduł 8.3).
///
/// Za proxy (Caddy, nginx, równoważnik w chmurze) połączenie przychodzi
/// od proxy, a prawdziwy adres klienta jest w nagłówku
/// `X-Forwarded-For: klient, proxy1, proxy2`. Nagłówek może jednak wysłać
/// każdy, więc wierzymy mu tylko wtedy, gdy połączenie przyszło od
/// zaufanego proxy z [trustedProxies]. Idziemy od prawej i bierzemy
/// pierwszy adres, który nie jest naszym proxy: to adres dopisany przez
/// nasze proxy, a wszystko na lewo od niego mógł wpisać klient.
Middleware forwardedFor(Set<String> trustedProxies) {
  return (Handler inner) {
    return (Request request) {
      final peer = _peer(request);
      final header = request.headers['x-forwarded-for'];
      if (header == null || peer == null || !trustedProxies.contains(peer)) {
        return inner(request);
      }
      final chain = [
        for (final part in header.split(','))
          if (part.trim().isNotEmpty) part.trim(),
      ];
      final client = chain.reversed.firstWhere(
        (address) => !trustedProxies.contains(address),
        orElse: () => peer,
      );
      return inner(request.change(context: {_clientKey: client}));
    };
  };
}

String? _peer(Request request) =>
    (request.context['shelf.io.connection_info'] as HttpConnectionInfo?)
        ?.remoteAddress
        .address;

extension ClientAddress on Request {
  /// Adres IP klienta: z [forwardedFor], gdy żądanie przyszło przez
  /// zaufane proxy, a w przeciwnym razie adres połączenia.
  String get clientAddress =>
      context[_clientKey] as String? ?? _peer(this) ?? 'nieznany';
}
```

`clientAddress` przeniósł się do nowego pliku, a `authentication.dart` go eksportuje, więc dotychczasowe importy działają bez zmian:

Plik `packages/taskboard_server/lib/src/http/authentication.dart`:

```diff
-import 'dart:io';
-
 import 'package:shelf/shelf.dart';
@@ … @@
 import 'errors.dart';
 
+// clientAddress mieszka teraz w forwarded.dart (moduł 8.3); eksport
+// sprawia, że dotychczasowe importy działają bez zmian.
+export 'forwarded.dart' show ClientAddress;
+
 const _userKey = 'taskboard.user';
@@ extension AuthAccess @@
       user ?? (throw const Unauthorized('Wymagane zalogowanie'));
-
-  /// Adres IP klienta (bez reverse proxy; moduł 8.3).
-  String get clientAddress =>
-      (context['shelf.io.connection_info'] as HttpConnectionInfo?)
-          ?.remoteAddress
-          .address ??
-      'nieznany';
 }
```

Getter był dotąd częścią rozszerzenia `AuthAccess`, teraz ma własne rozszerzenie `ClientAddress`. Import `dart:io` był potrzebny tylko dla `HttpConnectionInfo`, więc znika razem z getterem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/authentication.dart</code> (51 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/authentication.dart
import 'package:shelf/shelf.dart';

import '../auth/sessions.dart';
import 'errors.dart';

// clientAddress mieszka teraz w forwarded.dart (moduł 8.3); eksport
// sprawia, że dotychczasowe importy działają bez zmian.
export 'forwarded.dart' show ClientAddress;

const _userKey = 'taskboard.user';

extension AuthAccess on Request {
  /// Zalogowany użytkownik albo `null` dla żądania bez tokenu.
  AuthUser? get user => context[_userKey] as AuthUser?;

  /// Zalogowany użytkownik; bez niego `401`.
  AuthUser get requiredUser =>
      user ?? (throw const Unauthorized('Wymagane zalogowanie'));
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

</details>

Middleware trafia do potoku w `buildHandler`, tylko gdy lista zaufanych proxy nie jest pusta:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/etag.dart';
+import 'http/forwarded.dart';
 import 'http/idempotency.dart';
@@ buildHandler(...) @@
   Readiness? readiness,
+  Set<String> trustedProxies = const {},
 }) {
@@ … @@
   var pipeline = const Pipeline();
+  // Najpierw adres klienta: korzystają z niego log, limity i audyt.
+  if (trustedProxies.isNotEmpty) {
+    pipeline = pipeline.addMiddleware(forwardedFor(trustedProxies));
+  }
   if (tls) pipeline = pipeline.addMiddleware(hsts());
```

`forwardedFor` stoi na samym początku potoku, czyli najbardziej na zewnątrz. Każde middleware dodane później (log żądań, limit żądań, audyt) dostaje już żądanie z adresem klienta w `context`. Gdyby stało dalej, log i limit widziałyby jeszcze adres proxy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (191 linii)</summary>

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
import 'http/forwarded.dart';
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
  Set<String> trustedProxies = const {},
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
  // Najpierw adres klienta: korzystają z niego log, limity i audyt.
  if (trustedProxies.isNotEmpty) {
    pipeline = pipeline.addMiddleware(forwardedFor(trustedProxies));
  }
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

Listę zaufanych proxy podaje się w zmiennej `TRUSTED_PROXIES`. Przy okazji konfiguracja dostaje dwa ustawienia kopii zapasowych, których użyjemy w sekcji 4: katalog `BACKUP_DIR` i liczbę trzymanych kopii `BACKUP_KEEP`.

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final Level logLevel;
 
+  /// Adresy odwrotnych proxy, którym wierzymy w `X-Forwarded-For`.
+  final Set<String> trustedProxies;
+
+  /// Katalog kopii zapasowych bazy (`null`: bez kopii) i ile ich trzymać.
+  final String? backupDir;
+  final int backupKeep;
+
   bool get tls => tlsCert != null;
@@ … @@
     this.logLevel = Level.info,
+    this.trustedProxies = const {},
+    this.backupDir,
+    this.backupKeep = 7,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ … @@
   /// `MIN_APP_VERSION`, `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`),
-  /// `LOG_FORMAT` (`text`/`json`) i `LOG_LEVEL` (`debug`…`error`).
+  /// `LOG_FORMAT` (`text`/`json`), `LOG_LEVEL` (`debug`…`error`),
+  /// `TRUSTED_PROXIES` (adresy IP po przecinkach), `BACKUP_DIR`
+  /// i `BACKUP_KEEP`.
@@ fromEnvironment @@
       },
+      trustedProxies: {
+        for (final address in (text('TRUSTED_PROXIES') ?? '').split(','))
+          if (address.trim() case final a when a.isNotEmpty)
+            InternetAddress.tryParse(a)?.address ??
+                (throw FormatException('TRUSTED_PROXIES: adresy IP', a)),
+      },
+      backupDir: text('BACKUP_DIR'),
+      backupKeep: number('BACKUP_KEEP', 1, 1000) ?? 7,
     );
```

Każdy wpis listy musi być adresem IP, bo `forwardedFor` porównuje go z adresem połączenia. Nazwa hosta w rodzaju `proxy.local` nie przejdzie przez `InternetAddress.tryParse` i przerwie start serwera komunikatem „Błędna konfiguracja”, tak jak inne błędne ustawienia.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (212 linii)</summary>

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

  /// Adresy odwrotnych proxy, którym wierzymy w `X-Forwarded-For`.
  final Set<String> trustedProxies;

  /// Katalog kopii zapasowych bazy (`null`: bez kopii) i ile ich trzymać.
  final String? backupDir;
  final int backupKeep;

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
    this.trustedProxies = const {},
    this.backupDir,
    this.backupKeep = 7,
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CA`,
  /// `CORS_ORIGINS` (lista po przecinkach), `RATE_LIMIT` (na minutę)
  /// `MIN_APP_VERSION`, `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`),
  /// `LOG_FORMAT` (`text`/`json`), `LOG_LEVEL` (`debug`…`error`),
  /// `TRUSTED_PROXIES` (adresy IP po przecinkach), `BACKUP_DIR`
  /// i `BACKUP_KEEP`.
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
      trustedProxies: {
        for (final address in (text('TRUSTED_PROXIES') ?? '').split(','))
          if (address.trim() case final a when a.isNotEmpty)
            InternetAddress.tryParse(a)?.address ??
                (throw FormatException('TRUSTED_PROXIES: adresy IP', a)),
      },
      backupDir: text('BACKUP_DIR'),
      backupKeep: number('BACKUP_KEEP', 1, 1000) ?? 7,
    );
  }
}
```

</details>

Pozostaje przekazać listę z konfiguracji do `buildHandler`. Serwer deweloperski przekazuje ją tak samo jak `bin/server.dart` (pełny plik w sekcji 2):

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart` (w obu tak samo):

```diff
     readiness: readiness,
+    trustedProxies: config.trustedProxies,
   );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (93 linii)</summary>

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
    trustedProxies: config.trustedProxies,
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

Testy `forwardedFor` uruchamiają prawdziwy serwer na wolnym porcie (port `0`), a nie wywołują handlera bezpośrednio. Adres połączenia ustawia dopiero `shelf_io` przy prawdziwym połączeniu: w żądaniu zbudowanym w teście ręcznie nie byłoby go wcale. Pomocnicza funkcja `clientAddress` stawia serwer, który odsyła `request.clientAddress`, i wysyła do niego żądanie z podanym nagłówkiem. Cztery testy odpowiadają regułom z początku sekcji: brak zaufanych proxy, zwykły przypadek, adres dopisany przez klienta i łańcuch kilku naszych proxy.

```dart nocheck
// Plik: packages/taskboard_server/test/forwarded_test.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/forwarded.dart';
import 'package:test/test.dart';

void main() {
  /// Serwer, który odsyła adres klienta, za [forwardedFor] z [trusted].
  Future<String> clientAddress(Set<String> trusted, {String? header}) async {
    final server = await shelf_io.serve(
      forwardedFor(trusted)(
        (Request request) => Response.ok(request.clientAddress),
      ),
      // Jawnie IPv4: `localhost` bywa rozwiązywany na ::1, a test sprawdza
      // dokładny adres połączenia.
      InternetAddress.loopbackIPv4,
      0,
    );
    addTearDown(() => server.close(force: true));
    final request = await HttpClient().get('127.0.0.1', server.port, '/');
    if (header != null) {
      request.headers.set('x-forwarded-for', header);
    }
    final response = await request.close();
    return response.transform(const SystemEncoding().decoder).join();
  }

  test('bez zaufanych proxy nagłówek jest ignorowany', () async {
    expect(await clientAddress({}, header: '203.0.113.7'), '127.0.0.1');
  });

  test('od zaufanego proxy: adres klienta z nagłówka', () async {
    expect(
      await clientAddress({'127.0.0.1'}, header: '203.0.113.7'),
      '203.0.113.7',
    );
  });

  test(
    'adres wpisany przez klienta na początku łańcucha nie przejdzie',
    () async {
      // Klient wysłał „X-Forwarded-For: 10.0.0.1”, a nasze proxy dopisało
      // jego prawdziwy adres na końcu.
      expect(
        await clientAddress({'127.0.0.1'}, header: '10.0.0.1, 203.0.113.7'),
        '203.0.113.7',
      );
    },
  );

  test('kilka naszych proxy po kolei', () async {
    expect(
      await clientAddress({
        '127.0.0.1',
        '10.0.0.2',
      }, header: '203.0.113.7, 10.0.0.2'),
      '203.0.113.7',
    );
  });
}
```

Z `TRUSTED_PROXIES=127.0.0.1` log żądania wysłanego z `X-Forwarded-For: 203.0.113.7`:

```json
{"time":"2026-12-03T22:38:32.074820Z","level":"info","msg":"request","method":"GET","path":"/health","status":200,"ms":0.06,"requestId":"125a78b9601686ca68d8787ef7652c14","ip":"203.0.113.7"}
```

> **Pułapka:** pierwsza wersja tego modułu dodała `trustedProxies` do `buildHandler` i konfiguracji, ale nie przekazała `config.trustedProxies` w `bin/server.dart`. Testy jednostkowe przeszły, bo sprawdzają middleware osobno. Błąd wyszedł dopiero przy uruchomieniu pakietu: w logu dalej był `127.0.0.1`. Nowy parametr opcjonalny z wartością domyślną to łatwe miejsce na taki błąd, a test procesu (moduł 7.2) albo ręczne sprawdzenie na zbudowanym pakiecie go wyłapuje.

## 4. Kopie zapasowe

Baza SQLite to jeden plik, więc kusi `cp taskboard.db kopia.db`. Przy działającym serwerze to błąd. Kopia może złapać plik w połowie zapisu, a w trybie WAL (moduł 3.1) ostatnie zmiany są w osobnym pliku `taskboard.db-wal`, którego `cp` jednego pliku nie obejmie. SQLite ma do tego polecenie **`VACUUM INTO 'plik'`**: zapisuje spójną migawkę bazy (jedna transakcja odczytu), przy okazji zwartą, i działa przy pracujących innych połączeniach.

Kopie są robione:

- **co dobę**, z zachowaniem `BACKUP_KEEP` (domyślnie 7) najnowszych,
- **przed migracjami** przy starcie nowej wersji. Jeśli migracja zepsuje dane, jest do czego wrócić (razem z poprzednią wersją programu, bo nowsza baza nie uruchomi się na starszym serwerze, moduł 3.2),
- **na żądanie**, z `tool/backup.dart`, np. z crona albo przed ręczną operacją na bazie. Narzędzie od razu sprawdza kopię (`PRAGMA integrity_check`).

Kopie i porządki z sekcji 5 mieszkają w jednej nowej klasie, `Maintenance`. Obie rzeczy to praca „obok” obsługi żądań, wykonywana na tej samej bazie. Klasa ma dwie metody publiczne:

- **`backup(directory, keep:)`**: kopia przez `VACUUM INTO` do pliku z datą i godziną w nazwie, a potem usunięcie kopii ponad `keep` najnowszych. Nazwy zaczynają się od daty w formacie ISO, więc sortowanie alfabetyczne jest zarazem sortowaniem po czasie.
- **`runOnce()`**: jedno przejście porządków, omówione w sekcji 5.

Bieżący czas pochodzi z funkcji `now` podawanej w konstruktorze (domyślnie `DateTime.now().toUtc()`), żeby test mógł przesuwać czas bez czekania.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/maintenance/maintenance.dart
import 'dart:io';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../live/event_log.dart';

/// Zadania porządkowe: usuwanie danych, które przestały być potrzebne,
/// i kopie zapasowe bazy. Uruchamiane w tle co godzinę (moduł 8.3).
class Maintenance {
  final Database _db;
  final EventLog _events;
  final DateTime Function() _now;

  /// Jak długo trzymamy dziennik zmian. Klient offline dłużej niż tyle
  /// dostanie przy synchronizacji pełny stan projektu (moduł 6.2).
  final Duration keepEvents;
  final Duration keepSentNotifications;
  final Duration keepDeadNotifications;

  Maintenance(
    this._db,
    this._events, {
    DateTime Function()? now,
    this.keepEvents = const Duration(days: 30),
    this.keepSentNotifications = const Duration(days: 7),
    this.keepDeadNotifications = const Duration(days: 30),
  }) : _now = now ?? (() => DateTime.now().toUtc());

  /// Jedno przejście; zwraca liczbę usuniętych wierszy w każdej tabeli.
  Map<String, int> runOnce() {
    final now = _now();
    String before(Duration age) => dateToJson(now.subtract(age));
    int delete(String sql, List<Object?> args) {
      _db.execute(sql, args);
      return _db.updatedRows;
    }

    // Dziennik: przez znacznik (moduł 6.2), żeby klienci z `since`
    // sprzed usuniętej części dostali pełny stan zamiast dziury.
    final oldSeq =
        _db.select(
              'SELECT max(seq) AS seq FROM task_events WHERE created_at < ?',
              [before(keepEvents)],
            ).single['seq']
            as int?;
    var events = 0;
    if (oldSeq != null) {
      final before = _db.select('SELECT count(*) FROM task_events').single;
      _events.pruneThrough(oldSeq);
      final after = _db.select('SELECT count(*) FROM task_events').single;
      events = (before.columnAt(0) as int) - (after.columnAt(0) as int);
    }

    return {
      'task_events': events,
      'idempotency_keys': delete(
        'DELETE FROM idempotency_keys WHERE created_at < ?',
        [before(const Duration(hours: 24))],
      ),
      'notification_outbox': delete(
        'DELETE FROM notification_outbox WHERE sent_at < ? OR failed_at < ?',
        [before(keepSentNotifications), before(keepDeadNotifications)],
      ),
      'account_tokens': delete(
        'DELETE FROM account_tokens WHERE expires_at < ?',
        [dateToJson(now)],
      ),
    };
  }

  /// Kopia bazy w [directory] i usunięcie kopii ponad [keep] najnowszych.
  ///
  /// `VACUUM INTO` zapisuje spójną migawkę bazy, także w trakcie pracy
  /// serwera i w trybie WAL. Zwykłe skopiowanie pliku mogłoby złapać
  /// bazę w połowie zapisu albo pominąć zmiany z pliku `-wal`.
  String backup(String directory, {int keep = 7}) {
    Directory(directory).createSync(recursive: true);
    final stamp = dateToJson(_now()).replaceAll(':', '').split('.').first;
    final path = '$directory/taskboard-${stamp}Z.db';
    _db.execute('VACUUM INTO ?', [path]);

    final backups =
        Directory(directory)
            .listSync()
            .whereType<File>()
            .where((f) => RegExp(r'taskboard-\S+Z\.db$').hasMatch(f.path))
            .toList()
          ..sort((a, b) => b.path.compareTo(a.path)); // najnowsze najpierw
    for (final old in backups.skip(keep)) {
      old.deleteSync();
    }
    return path;
  }
}
```

Narzędzie `tool/backup.dart` korzysta z tej samej klasy. Czyta konfigurację tak jak serwer (`DATA_DIR`, `BACKUP_DIR`, `BACKUP_KEEP`), robi kopię, a potem otwiera ją tylko do odczytu i sprawdza: `integrity_check` musi zwrócić `ok`, a liczba zadań pokazuje, że w kopii są dane. Kod wyjścia `1` przy nieudanym sprawdzeniu pozwala zauważyć problem w cronie albo skrypcie.

```dart nocheck
// Plik: packages/taskboard_server/tool/backup.dart
import 'dart:io';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/maintenance/maintenance.dart';
import 'package:taskboard_server/taskboard_server.dart';

/// Kopia zapasowa na żądanie, także przy działającym serwerze (np. z crona):
///
///     DATA_DIR=/var/lib/taskboard BACKUP_DIR=/var/backups/taskboard \
///       dart run tool/backup.dart
///
/// Na koniec sprawdza kopię: otwiera ją i wykonuje `PRAGMA integrity_check`.
void main() {
  final config = ServerConfig.fromEnvironment(Platform.environment);
  final directory = config.backupDir;
  if (directory == null) {
    stderr.writeln('Ustaw BACKUP_DIR');
    exitCode = 78;
    return;
  }
  final db = openDatabase(config.databasePath);
  final path = Maintenance(
    db,
    EventLog(db),
  ).backup(directory, keep: config.backupKeep);
  db.close();

  // Tylko do odczytu: openDatabase przełączyłby kopię w tryb WAL.
  final copy = sqlite3.open(path, mode: OpenMode.readOnly);
  final check = copy.select('PRAGMA integrity_check').single.columnAt(0);
  final tasks = copy.select('SELECT count(*) FROM tasks').single.columnAt(0);
  copy.close();
  print('$path: integrity_check=$check, zadań: $tasks');
  if (check != 'ok') exitCode = 1;
}
```

W serwerze kopie obsługuje lokalna funkcja `backup` w `main`. Bez `BACKUP_DIR` nic nie robi, a z nim robi kopię i zapisuje w logu, gdzie ją położyła i dlaczego. Pierwsze wywołanie stoi tuż przed `migrate`:

Plik `packages/taskboard_server/bin/server.dart` (pełny plik w sekcji 2):

```diff
+import 'package:taskboard_server/src/data/migrations.dart' show migrations;
 import 'package:taskboard_server/src/http/security_headers.dart';
 import 'package:taskboard_server/src/live/live_handler.dart' show CloseCodes;
+import 'package:taskboard_server/src/maintenance/maintenance.dart';
@@ … @@
   final db = openDatabase(config.databasePath);
+  final events = EventLog(db);
+  final maintenance = Maintenance(db, events);
+  void backup(String reason) {
+    if (config.backupDir case final dir?) {
+      final path = maintenance.backup(dir, keep: config.backupKeep);
+      log.info('backup', {'path': path, 'reason': reason});
+    }
+  }
+
+  // Kopia PRZED migracjami: jeśli nowa wersja zepsuje schemat, jest do
+  // czego wrócić (razem z poprzednią wersją programu).
+  if (db.userVersion > 0 && db.userVersion < migrations.length) {
+    backup('przed migracjami');
+  }
   try {
     final applied = migrate(db);
@@ … @@
     sessions,
-    EventLog(db),
+    events,
     minAppVersion: config.minAppVersion,
```

Warunek przed migracjami korzysta z numeru wersji schematu z modułu 3.2. `userVersion` równe `0` to nowa, pusta baza, więc nie ma czego kopiować. `userVersion` mniejsze od liczby migracji oznacza, że `migrate` za chwilę coś zmieni. Gdy schemat jest aktualny, zwykły restart nie produkuje zbędnych kopii. Obiekt `EventLog` powstaje teraz wcześniej, bo potrzebuje go także `Maintenance`, i ten sam trafia do `LiveHub`.

Start nowej wersji na bazie ze starszym schematem (10 migracji) i kopia z działającego serwera:

```json
{"time":"2026-12-03T22:38:02.979070Z","level":"info","msg":"backup","path":"backups/taskboard-2026-12-03T223802Z.db","reason":"przed migracjami"}
{"time":"2026-12-03T22:38:02.979397Z","level":"info","msg":"migrations","applied":[11]}
{"time":"2026-12-03T22:38:02.979727Z","level":"info","msg":"listening","url":"https://127.0.0.1:8443"}
```

```
$ BACKUP_DIR=backups dart run tool/backup.dart
backups/taskboard-2026-12-03T223807Z.db: integrity_check=ok, zadań: 0
```

### Odtworzenie

Kopia, z której nikt nigdy nie odtwarzał, to tylko nadzieja. Procedura:

```bash
systemctl stop taskboard                        # albo SIGTERM
cd /var/lib/taskboard
mv taskboard.db taskboard.db.uszkodzona         # nie kasuj od razu
rm -f taskboard.db-wal taskboard.db-shm         # pliki WAL starej bazy
cp /var/backups/taskboard/taskboard-2026-12-03T223829Z.db taskboard.db
systemctl start taskboard
```

Pliki `-wal` i `-shm` należą do starej bazy, a SQLite przy otwarciu próbuje odtworzyć zmiany z pliku `-wal` leżącego obok. Obok kopii nie mają czego szukać. Odtworzenie kopii sprzed migracji (schemat w wersji 10) na nowej wersji serwera:

```
$ sqlite3 kopia.db "PRAGMA user_version; SELECT email FROM users;"
10
ala@example.com
$ ./opt/taskboard/bin/server
{"time":"2026-12-03T22:38:42.125210Z","level":"info","msg":"migrations","applied":[11]}
{"time":"2026-12-03T22:38:42.125618Z","level":"info","msg":"listening","url":"http://127.0.0.1:8097"}
```

Serwer sam doprowadził schemat do aktualnej wersji, a dane są na miejscu.

> **W produkcji:** kopie w tym samym katalogu co baza chronią przed błędem programu, ale nie przed awarią dysku. Kopia musi trafić **gdzie indziej**: na inny dysk, inny serwer, do magazynu obiektów w chmurze, najlepiej zaszyfrowana. Do ciągłej replikacji SQLite służy np. Litestream: przesyła zmiany z pliku WAL na bieżąco, więc w razie awarii traci się sekundy, a nie dobę.

## 5. Porządki w tle

Kilka tabel rośnie bez końca, jeśli nikt ich nie sprząta:

| Tabela | Co usuwamy | Dlaczego tyle |
|--------|-----------|---------------|
| `task_events` | starsze niż 30 dni, **przez `pruneThrough`** | Klient offline dłużej niż miesiąc dostanie pełny stan (moduł 6.2). |
| `idempotency_keys` | starsze niż 24 h | Tyle klucz chroni ponowienia (moduł 6.3). |
| `notification_outbox` | wysłane po 7 dniach, martwe po 30 | Martwe przydają się do analizy awarii kanału. |
| `account_tokens` | wygasłe | Linki z e-maili i tak już nie działają. |

Dziennik zmian usuwamy wyłącznie przez `EventLog.pruneThrough`, który w tej samej transakcji przesuwa znacznik `pruned_through` (moduł 6.2). Zwykłe `DELETE FROM task_events` zostawiłoby klientów z dziurą, o której nie wiedzą.

Tak też działa `runOnce` z klasy `Maintenance` (sekcja 4). Dla dziennika szuka największego `seq` wśród zdarzeń starszych niż `keepEvents` i przekazuje go do `pruneThrough`. Ta metoda nie zwraca liczby usuniętych wierszy, więc `runOnce` liczy ją z różnicy `count(*)` przed i po. Pozostałe tabele czyści zwykłym `DELETE`, a liczbę usuniętych wierszy podaje `updatedRows`. Wynikiem jest mapa „tabela → liczba usuniętych wierszy”, którą serwer od razu zapisuje w logu.

Porządki uruchamia timer w `bin/server.dart`, obok codziennej kopii. Przy zamykaniu oba timery są anulowane zaraz po przełączeniu `/ready` na `503`, żeby po zamknięciu bazy żadne zadanie już nie wystartowało:

Plik `packages/taskboard_server/bin/server.dart` (pełny plik w sekcji 2):

```diff
+  // --- Zadania w tle (moduł 8.3): porządki co godzinę, kopia co dobę ---
+  final timers = [
+    Timer.periodic(const Duration(hours: 1), (_) {
+      log.info('maintenance', maintenance.runOnce());
+    }),
+    Timer.periodic(const Duration(days: 1), (_) => backup('codzienna')),
+  ];
+
   // --- Zamykanie (moduł 8.1): SIGTERM (systemd, Docker, kill) i Ctrl+C ---
@@ … @@
   readiness.shuttingDown = true;
+  for (final timer in timers) {
+    timer.cancel();
+  }
   // 2. Koniec przyjmowania połączeń; trwające żądania mogą się dokończyć.
```

Test sprawdza obie metody na bazie w pliku tymczasowym, z czasem przestawianym ręcznie. Pierwszy test dopisuje zdarzenie, przesuwa czas o 40 dni i sprawdza, że stare zdarzenie zniknęło **razem z przesunięciem znacznika** `prunedThrough`. Drugi robi cztery kopie w kolejnych dniach z `keep: 2` i sprawdza, że zostały dwie najnowsze, a ostatnia otwiera się jako poprawna baza z danymi.

```dart nocheck
// Plik: packages/taskboard_server/test/maintenance_test.dart
import 'dart:io';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/maintenance/maintenance.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  late Database db;
  late EventLog events;
  var now = DateTime.utc(2026, 12, 3, 12);

  setUp(() {
    now = DateTime.utc(2026, 12, 3, 12);
    db = testDatabaseFile();
    events = EventLog(db, now: () => now);
  });

  Maintenance maintenance() => Maintenance(db, events, now: () => now);

  test('stary dziennik: usunięty przez znacznik, nowy zostaje', () {
    events.append(1, TaskChange.created, 1); // seq 1, 3 grudnia
    now = now.add(const Duration(days: 40));
    events.append(1, TaskChange.updated, 1); // seq 2, 12 stycznia

    final removed = maintenance().runOnce();
    expect(removed['task_events'], 1);
    expect(events.prunedThrough, 1); // klient z since=0 dostanie pełny stan
    expect(events.since(1, 0).single.seq, 2);
  });

  test('kopia: spójna, z rotacją, czytelna jako baza', () {
    final dir = Directory.systemTemp.createTempSync('taskboard_backup');
    addTearDown(() => dir.deleteSync(recursive: true));
    db.execute(
      "INSERT INTO users (email, password_hash, created_at) VALUES ('a@b.c', '!', 'x')",
    );

    final paths = <String>[];
    for (var i = 0; i < 4; i++) {
      paths.add(maintenance().backup(dir.path, keep: 2));
      now = now.add(const Duration(days: 1));
    }
    expect(paths.first, endsWith('taskboard-2026-12-03T120000Z.db'));
    final kept = dir.listSync().map((f) => f.uri.pathSegments.last).toList()
      ..sort();
    expect(kept, [
      'taskboard-2026-12-05T120000Z.db',
      'taskboard-2026-12-06T120000Z.db',
    ]);

    final copy = sqlite3.open(paths.last, mode: OpenMode.readOnly);
    addTearDown(copy.close);
    expect(copy.select('PRAGMA integrity_check').single.columnAt(0), 'ok');
    expect(copy.select('SELECT email FROM users').single['email'], 'a@b.c');
  });
}

/// Baza w pliku tymczasowym: `VACUUM INTO` działa też z bazą w pamięci,
/// ale test ma odpowiadać temu, co robi serwer.
Database testDatabaseFile() {
  final dir = Directory.systemTemp.createTempSync('taskboard_db');
  addTearDown(() => dir.deleteSync(recursive: true));
  final db = openDatabase('${dir.path}/taskboard.db');
  addTearDown(db.close);
  migrate(db);
  return db;
}
```

`Maintenance.runOnce()` działa co godzinę, a kopia co dobę. Oba timery są anulowane przy zamykaniu (sekcja 4 modułu 8.1) i uruchomione w `bin/server.dart` (sekcja 2).

```
00:08 +233: All tests passed!
```

## 6. Uruchamianie jako usługa

Proces serwera ma działać po restarcie maszyny, wstawać po awarii i dostawać `SIGTERM` przy zatrzymaniu. Na Linuksie robi to systemd, a w kontenerach środowisko uruchomieniowe.

Plik usługi systemd poniżej to punkt wyjścia do dostosowania: nie był uruchamiany w ramach tego samouczka, bo zakłada on pracę na jednej maszynie bez Linuksa.

Usługa systemd (`/etc/systemd/system/taskboard.service`):

```ini
[Unit]
Description=Tablica zadań (Dart)
After=network.target

[Service]
User=taskboard
ExecStart=/opt/taskboard/bin/server
Environment=HOST=127.0.0.1 PORT=8080 LOG_FORMAT=json
Environment=DATA_DIR=/var/lib/taskboard BACKUP_DIR=/var/backups/taskboard
Environment=TRUSTED_PROXIES=127.0.0.1 PUBLIC_URL=https://taskboard.example.com
# Sekret poza plikiem usługi, czytelny tylko dla roota i usługi:
EnvironmentFile=/etc/taskboard/secrets.env
Restart=on-failure
# SIGTERM, potem 15 s na porządne zamknięcie (nasz limit to 10 s).
TimeoutStopSec=15
# Zamknięcie w piaskownicy: tylko katalogi danych są do zapisu.
ProtectSystem=strict
ReadWritePaths=/var/lib/taskboard /var/backups/taskboard
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

Logi na stdout trafiają do dziennika systemd: `journalctl -u taskboard -o cat | jq 'select(.status >= 500)'`.

### Kontener

Obraz kontenera budowany w dwóch etapach: kompilacja w obrazie z Dart SDK, uruchamianie w pustym obrazie (`scratch`) z samym programem. Plik działa z Dockerem i z Podmanem; poniższe wyniki pochodzą z Podmana, uruchomionego na macOS w maszynie wirtualnej z Linuksem (`podman machine`).

```
# Plik: Dockerfile
FROM dart:stable AS build
WORKDIR /src
COPY . .
# Obraz dart nie ma Fluttera, a workspace od modułu 9.2 zawiera aplikację
# Flutter: na czas budowania serwera usuwamy ją z listy członków.
RUN sed -i '/packages\/taskboard_app/d' pubspec.yaml && dart pub get
RUN cd packages/taskboard_server && \
    dart build cli --target bin/server.dart -o /out

FROM scratch
# /runtime/ z obrazu dart zawiera minimalne biblioteki systemowe (libc,
# certyfikaty CA) potrzebne programowi skompilowanemu AOT.
COPY --from=build /runtime/ /
COPY --from=build /out/bundle /app
ENV HOST=0.0.0.0 PORT=8080 LOG_FORMAT=json DATA_DIR=/data
VOLUME /data
EXPOSE 8080
ENTRYPOINT ["/app/bin/server"]
```

```
# Plik: .dockerignore
# Tylko kod źródłowy: bez wyników budowania, danych, certyfikatów
# i aplikacji Flutter (moduł 9.2), której obraz i tak nie zbuduje.
# Uwaga: `**/data` wyciąłby też katalog źródeł lib/src/data/.
**/.dart_tool
**/build
**/coverage
packages/taskboard_server/data
packages/taskboard_server/certs
packages/taskboard_app
```

Pierwsze budowanie ujawniło dwa błędy, których nie widać bez uruchomienia:

```
Because taskboard_app depends on flutter_test from sdk which doesn't exist (the Flutter SDK is not available), version solving failed.
Error: building at STEP "RUN dart pub get": while running runtime: exit status 69
```

Workspace (od modułu 9.2) zawiera aplikację Flutter, a obraz `dart` nie ma Fluttera. Rozwiązanie widać w pliku: aplikacja nie trafia do kontekstu budowania (`.dockerignore`), a `sed` usuwa ją z listy członków workspace przed `dart pub get`. Przed modułem 9.2 obie linie niczego nie zmieniają.

```
lib/src/routes/task_routes.dart:7:8: Error: Error when reading 'lib/src/data/repository.dart': No such file or directory
```

Wzorzec `**/data` w pierwszej wersji `.dockerignore` miał pominąć katalog danych serwera, ale pominął także **katalog źródeł** `lib/src/data/`. Wzorce w `.dockerignore` warto pisać jak najwęższe, z pełną ścieżką.

```
$ podman build -t taskboard .
[1/2] STEP 5/5: RUN cd packages/taskboard_server &&     dart build cli --target bin/server.dart -o /out
Generated: /out/bundle/lib/libdartaotserver.so
...
[2/2] COMMIT taskboard
$ podman images taskboard --format '{{.Repository}}:{{.Tag}} {{.Size}}'
localhost/taskboard:latest 15.8 MB
```

Na Linuksie pakiet z `dart build cli` wygląda nieco inaczej niż na macOS (sekcja 1): `bin/server` to mały program uruchamiający, a skompilowany kod jest w bibliotece `lib/libdartaotserver.so`, obok `lib/libsqlite3.so`. Cały obraz ma 15,8 MB i nie zawiera nawet powłoki: `podman run --entrypoint /bin/ls taskboard` kończy się błędem `executable file /bin/ls not found`. Mniej programów w obrazie to mniej rzeczy, które napastnik mógłby wykorzystać.

Uruchomienie z wolumenem na dane, sprawdzenie i zatrzymanie (`podman stop` wysyła `SIGTERM`):

```
$ podman run -d --name taskboard -p 8099:8080 -v taskboard-data:/data \
    -e TOKEN_SECRET=... taskboard
$ curl -s localhost:8099/health
{"status":"ok","apiVersion":1}
$ curl -s localhost:8099/ready
{"status":"ready","pendingNotifications":0}
$ curl -s -o /dev/null -w '%{http_code}\n' localhost:8099/api/projects
401
$ podman stop taskboard
$ podman inspect taskboard --format 'exit={{.State.ExitCode}}'
exit=0
$ podman logs taskboard | grep -E '"(listening|shutdown|stopped)"'
{"time":"2026-12-03T23:00:50.073979Z","level":"info","msg":"listening","url":"http://0.0.0.0:8080"}
{"time":"2026-12-03T23:00:50.169292Z","level":"info","msg":"shutdown","signal":"SIGTERM"}
{"time":"2026-12-03T23:00:50.170487Z","level":"info","msg":"stopped"}
```

- `HOST=0.0.0.0`: w kontenerze `127.0.0.1` jest widoczne tylko z wnętrza kontenera.
- `DATA_DIR` na wolumenie: baza (`taskboard.db`) przetrwa usunięcie i podmianę kontenera na nową wersję.
- Zamknięcie z modułu 8.1 działa w kontenerze bez zmian: kod `0` i komplet wpisów w logu.
- Za proxy w kontenerze adresem połączenia jest brama sieci kontenerów, a nie klient. Adres proxy trzeba wtedy podać w `TRUSTED_PROXIES` (sekcja 3).
- Do zdrowia kontenera i równoważnika służą `/health` i `/ready` z modułu 8.1.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Budowanie | `dart build cli --target bin/server.dart` → `bundle/bin` + `bundle/lib` | `dart compile exe` nie obsługuje kroków budowania (`sqlite3`). |
| Konfiguracja | zmienne środowiskowe (moduł 0.2) | Sekrety nie trafiają do pakietu ani repozytorium. |
| TLS | odwrotne proxy (Caddy, nginx) albo Dart z `TLS_CERT`/`TLS_KEY` | Certyfikat wygasa: odnowienie musi dotrzeć do serwera. |
| Nowy certyfikat | `kill -HUP <pid>`: nowe gniazdo na tym samym porcie, stare zamykane | Uszkodzony plik: zostaje stary certyfikat, a nie awaria. |
| Adres klienta | `TRUSTED_PROXIES` + `X-Forwarded-For` od prawej | Bez listy zaufanych każdy może podać dowolny adres. |
| Kopie | `VACUUM INTO` co dobę i przed migracjami; `BACKUP_KEEP` najnowszych | Zwykłe `cp` może złapać bazę w połowie zapisu. |
| Odtworzenie | zatrzymaj, podmień plik, usuń `-wal`/`-shm`, uruchom | Kopia, której nie próbowano odtworzyć, nie jest kopią. |
| Porządki | `Maintenance.runOnce()` co godzinę | Dziennik przez znacznik `pruned_through`, nie zwykłym `DELETE`. |

## Podsumowanie

- `dart build cli` tworzy przenośny pakiet (`bin` + `lib`) z biblioteką SQLite; `dart compile exe` nie obsługuje kroków budowania.
- TLS najwygodniej terminować w proxy (Caddy: automatyczne certyfikaty, HTTP/2). Gdy obsługuje go Dart, `SIGHUP` wczytuje nowy certyfikat bez przerwy w działaniu.
- `X-Forwarded-For` czytamy od prawej i tylko od zaufanych proxy, inaczej limity i audyt opierają się na danych od klienta.
- Kopie robi `VACUUM INTO`: co dobę, przed migracjami i na żądanie. Odtworzenie trzeba przećwiczyć.
- Porządki w tle utrzymują tabele w ryzach; dziennik zmian tylko przez znacznik `pruned_through`.

---

## Ćwiczenia

### Ćwiczenie 1: Kto jest klientem? (Przewidź wynik)

`TRUSTED_PROXIES=10.0.0.2,10.0.0.3`. Jaki `clientAddress` zobaczy serwer w każdym przypadku?

1. Połączenie od `10.0.0.2`, `X-Forwarded-For: 198.51.100.4`
2. Połączenie od `203.0.113.9`, `X-Forwarded-For: 10.0.0.2`
3. Połączenie od `10.0.0.3`, `X-Forwarded-For: 1.1.1.1, 198.51.100.4, 10.0.0.2`
4. Połączenie od `10.0.0.2`, bez nagłówka
5. Połączenie od `10.0.0.2`, `X-Forwarded-For: 10.0.0.3, 10.0.0.2`

<details><summary>Odpowiedź</summary>

1. `198.51.100.4`: zaufane proxy, a pierwszy od prawej adres spoza listy to klient.
2. `203.0.113.9`: połączenie nie przyszło od zaufanego proxy, więc nagłówek jest ignorowany. To klient próbujący udawać nasze proxy.
3. `198.51.100.4`: od prawej `10.0.0.2` (nasze proxy, pomijamy), potem `198.51.100.4`. `1.1.1.1` mógł wpisać klient.
4. `10.0.0.2`: bez nagłówka adresem jest samo połączenie, np. sprawdzenie zdrowia wysyłane przez proxy.
5. `10.0.0.2`: cały łańcuch to nasze proxy, więc `orElse` zwraca adres połączenia. Żądanie wyszło z naszej infrastruktury.

</details>

### Ćwiczenie 2: Skrypt kopii (Znajdź błąd)

```bash
#!/bin/bash
# cron: 0 3 * * *
cp /var/lib/taskboard/taskboard.db /var/lib/taskboard/backup-$(date +%A).db
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **`cp` działającej bazy:** może złapać plik w trakcie zapisu, a zmiany z `taskboard.db-wal` w ogóle do kopii nie trafią. `VACUUM INTO` (albo `tool/backup.dart`).
2. **Ten sam dysk i katalog co baza:** awaria dysku albo `rm -rf` na katalogu danych zabiera bazę i kopie naraz.
3. **Brak sprawdzenia:** nikt nie wie, czy kopia się otwiera (`PRAGMA integrity_check`), a błąd `cp` (brak miejsca) przejdzie po cichu.
4. **Nazwa z dniem tygodnia (`%A`) zależy od języka systemu** i daje 7 nadpisywanych kopii. To niby rotacja, ale nie da się wrócić dalej niż o tydzień, a jedna nieudana kopia nadpisuje dobrą.
5. **Brak kopii przed wdrożeniem nowej wersji:** migracja o 14:00 i zepsute dane cofają nas do 3:00 w nocy.
6. **Uprawnienia:** kopia dziedziczy domyślne prawa (`umask`), a baza zawiera skróty haseł i dane użytkowników.

</details>

### Ćwiczenie 3: Wdrożenie bez przerwy (Zadanie)

Zaplanuj wdrożenie nowej wersji serwera na jednej maszynie z Caddy przed nim, tak żeby żadne żądanie nie dostało błędu, a klienci na żywo tylko połączyli się ponownie. Wskazówka: Caddy potrafi kierować ruch do kilku adresów (`reverse_proxy 127.0.0.1:8080 127.0.0.1:8081`) i sprawdzać ich zdrowie (`health_uri /ready`).

<details><summary>Propozycja rozwiązania</summary>

1. Działa wersja A na porcie 8080. Caddy ma oba porty, 8080 i 8081, z `health_uri /ready`, więc kieruje ruch tylko do instancji odpowiadających `200`.
2. Zbuduj wersję B (`dart build cli`) i uruchom ją na porcie 8081 **na tej samej bazie**. Zrobi kopię i migracje przy starcie. Migracje muszą być zgodne wstecz z wersją A, która jeszcze działa: dodawanie kolumn i tabel tak, usuwanie i zmiana znaczenia nie (dwa wdrożenia: najpierw dodaj, potem usuń, jak przy API w module 6.1).
3. Gdy `/ready` wersji B odpowiada `200`, Caddy kieruje ruch do obu.
4. Wyślij `SIGTERM` do A. A odpowiada `503` na `/ready`, Caddy przestaje do niej kierować ruch, trwające żądania się kończą, a kanały na żywo dostają `4503`. Klienci łączą się ponownie, już z B, i nadrabiają zdarzenia (moduł 5.4).
5. Kolejne wdrożenie: B na 8081, nowa wersja C na 8080. I tak na zmianę.

Ograniczenie: przez chwilę działają dwie instancje na jednej bazie SQLite, więc obowiązuje wszystko z modułu 8.2. Kanał na żywo każdej instancji widzi tylko swoje zmiany, a dwa dyspozytory powiadomień mogą wysłać to samo powiadomienie. Przy krótkim nakładaniu się wersji jest to zwykle akceptowalne: klienci i tak się przełączają, a powiadomienia są „co najmniej raz”.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Wiele rdzeni](02-wiele-rdzeni.md) · **Następny moduł:** [Backend tablicy zadań](../09-capstone/01-backend.md) · [Spis treści](../README.md)
