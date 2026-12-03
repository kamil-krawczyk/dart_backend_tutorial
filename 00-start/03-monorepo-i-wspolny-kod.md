---
id: "0.3"
title: "Monorepo i wspólny kod"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Narzędzia i środowisko"
  - "Biblioteki, pakiety i widoczność (samouczek Darta, 9.1)"
---

# 0.3 Monorepo i wspólny kod

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Narzędzia i środowisko](02-narzedzia-i-srodowisko.md), z pierwszego samouczka: [Biblioteki, pakiety i widoczność](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md)
- **Cele nauki:**
  1. Rozumieć, co warto współdzielić między serwerem a aplikacją Flutter, a czego nie
  2. Założyć monorepo z pub workspaces: jeden katalog, kilka pakietów, wspólne rozwiązywanie zależności
  3. Pilnować, żeby pakiet wspólny kompilował się na każdej platformie, również w przeglądarce
  4. Zbudować szkielet tablicy zadań: pakiet wspólny, serwer z konfiguracją i hot reloadem, klient CLI i pierwsze testy

---

## 1. Co współdzielić, a czego nie

Aplikacja Flutter i serwer rozmawiają przez API: wysyłają sobie żądania i odpowiedzi w JSON-ie, a od modułu 5 także wiadomości przez WebSocket. Gdy obie strony są napisane w Darcie, opis tej rozmowy można napisać **raz** i użyć po obu stronach.

| Do pakietu wspólnego | Zostaje na serwerze | Zostaje w aplikacji |
|----------------------|---------------------|---------------------|
| modele danych przesyłanych przez API (`Task`, `Project`) i ich JSON (moduł 2.2) | baza danych, SQL, repozytoria | widżety, nawigacja, stan UI |
| reguły walidacji, np. „tytuł zadania ma 1–200 znaków” (moduł 2.3) | haszowanie haseł, tokeny, uprawnienia | przechowywanie tokenów na urządzeniu |
| typy wiadomości WebSocket (moduł 5.2) | konfiguracja serwera, sekrety | lokalna baza offline |
| kody błędów API, stałe protokołu (wersja API, ścieżki) | logika biznesowa, która **musi** działać po stronie serwera | |

Zysk jest bardzo konkretny. Gdy zmienisz nazwę pola w `Task`, kompilator wskaże każde miejsce do poprawienia, zarówno w serwerze, jak i w aplikacji. Bez wspólnego pakietu taki błąd wychodzi dopiero w działaniu, zwykle u użytkownika.

**Pułapka:** walidacja we wspólnym pakiecie nie zastępuje walidacji na serwerze. Aplikacja używa jej, żeby od razu pokazać błąd w formularzu. Serwer musi jednak sprawdzić dane ponownie, bo żądanie może przyjść z dowolnego źródła: z `curl`, ze starej wersji aplikacji, od atakującego. Moduł 2.3 wraca do tego tematu.

### Co zbudujemy

W tym module powstaje szkielet tablicy zadań, który będzie rósł przez cały samouczek:

1. **Workspace** (sekcje 2–3): katalog `taskboard/` z trzema pakietami i wspólną konfiguracją, rozwiązywany jednym `dart pub get`.
2. **Pakiet wspólny** `taskboard_shared` (sekcja 4): na razie tylko stałe protokołu i test, który pilnuje, żeby pakiet nie importował `dart:io`.
3. **Serwer** `taskboard_server` (sekcja 5): konfiguracja z walidacją, handler z jednym endpointem `/health`, punkt wejścia, tryb deweloperski z hot reloadem i pierwszy test.
4. **Klient CLI** `taskboard_client` (sekcja 6): polecenie `health`, które odpytuje serwer.
5. **Uruchomienie i testy** z katalogu głównego (sekcja 7).

---

## 2. Pub workspaces

Monorepo to jedno repozytorium z kilkoma pakietami. Pub obsługuje je natywnie przez **workspaces**. Główny katalog ma własny `pubspec.yaml` z listą pakietów członkowskich, a każdy członek deklaruje, że należy do workspace:

```
taskboard/
├── pubspec.yaml              ← workspace: lista członków
├── pubspec.lock              ← JEDEN plik blokady dla wszystkich
├── analysis_options.yaml     ← JEDNA konfiguracja analizatora
├── .dart_tool/               ← JEDNA mapa pakietów
└── packages/
    ├── taskboard_shared/     ← resolution: workspace
    ├── taskboard_server/     ← resolution: workspace
    └── taskboard_client/     ← resolution: workspace
```

Co to daje:

- **Jedno `dart pub get`** w katalogu głównym pobiera zależności wszystkich pakietów.
- **Spójne wersje.** Jeśli serwer i klient używają `package:http`, dostają tę samą wersję. Nie ma sytuacji, w której testy klienta przechodzą z inną wersją niż ta, z którą działa serwer.
- **Zależności między członkami rozwiązują się lokalnie.** Wpis `taskboard_shared: ^0.1.0` w serwerze wskazuje katalog `packages/taskboard_shared`, a nie pub.dev. Zmiana w pakiecie wspólnym jest od razu widoczna w serwerze i kliencie, bez publikowania.
- **Analizator widzi całość.** `dart analyze` w katalogu głównym sprawdza wszystkie pakiety naraz, a VS Code otwarty na katalogu głównym podpowiada kod między pakietami.

W module 4.4 dojdzie pakiet `taskboard_idp` (lokalny dostawca tożsamości), a w module 9.2 aplikacja `taskboard_app`. Flutter obsługuje workspaces tak samo, więc aplikacja będzie po prostu kolejnym członkiem.

---

## 3. Szkielet krok po kroku

Utwórz projekt obok projektu `proba` (albo w dowolnym innym miejscu):

```bash
mkdir -p taskboard/packages
cd taskboard/packages
dart create -t package --no-pub taskboard_shared
dart create -t server-shelf --no-pub taskboard_server
dart create -t cli --no-pub taskboard_client
cd ..
```

`--no-pub` pomija `dart pub get` w każdym pakiecie. Zrobimy to raz, dla całego workspace, gdy będzie gotowy.

**Pułapka:** `dart create` nie tworzy katalogów pośrednich. `dart create -t package packages/taskboard_shared` bez wcześniejszego `mkdir packages` kończy się błędem `PathNotFoundException: Creation failed` i długim stosem wywołań.

Szablony generują więcej, niż potrzebujemy. Usuń pliki, które w workspace są zbędne albo wrócą później:

```bash
rm packages/*/.gitignore packages/*/CHANGELOG.md packages/*/analysis_options.yaml
rm packages/taskboard_server/Dockerfile packages/taskboard_server/.dockerignore
rm -r packages/taskboard_shared/example
rm packages/taskboard_shared/lib/src/taskboard_shared_base.dart
rm packages/taskboard_shared/test/taskboard_shared_test.dart
rm packages/taskboard_server/test/server_test.dart
rm packages/taskboard_client/bin/taskboard_client.dart
```

Pliki `.gitignore` i `analysis_options.yaml` będą wspólne, w katalogu głównym. `Dockerfile` wróci w module 8.3, a przykładowy kod z szablonów zastąpimy własnym.

### Główny `pubspec.yaml` i konfiguracja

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

dev_dependencies:
  lints: ^6.0.0
```

```yaml
# Plik: analysis_options.yaml
include: package:lints/recommended.yaml
```

```
# Plik: .gitignore
.dart_tool/
.env
*.db
*.db-*
```

Główny pakiet nie zawiera kodu. Służy jako „korzeń” workspace i miejsce na narzędzia wspólne dla wszystkich, tu na zestaw reguł `lints`. Analizator szuka `analysis_options.yaml` w katalogu pliku i wyżej, więc jedna konfiguracja w katalogu głównym obejmuje wszystkie pakiety. Wpisy `*.db` w `.gitignore` przygotowują nas na moduł 3: plik bazy z danymi testowymi nie powinien trafić do repozytorium.

### `pubspec.yaml` członków

Zastąp wygenerowane pliki:

```yaml
# Plik: packages/taskboard_shared/pubspec.yaml
name: taskboard_shared
description: Kod wspólny dla serwera i klientów tablicy zadań.
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dev_dependencies:
  test: ^1.25.6
```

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
  shelf: ^1.4.3
  shelf_router: ^1.1.5
  taskboard_shared: ^0.1.0

dev_dependencies:
  hotreloader: ^4.4.0
  http: ^1.6.0
  test: ^1.25.6
```

```yaml
# Plik: packages/taskboard_client/pubspec.yaml
name: taskboard_client
description: Klient wiersza poleceń do ćwiczeń z serwerem tablicy zadań.
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  args: ^2.7.0
  http: ^1.6.0
  taskboard_shared: ^0.1.0

dev_dependencies:
  test: ^1.25.6
```

Dwie linie robią różnicę. `resolution: workspace` mówi pubowi: „nie rozwiązuj mnie osobno, jestem częścią workspace powyżej”. `publish_to: none` chroni przed przypadkowym `dart pub publish` wewnętrznego pakietu na pub.dev.

Teraz, w katalogu głównym:

```bash
dart pub get
```

```
Resolving dependencies...
Downloading packages...
...
Changed 55 dependencies!
```

Po tym poleceniu `pubspec.lock` i `.dart_tool/` są tylko w katalogu głównym. W pakietach członkowskich pojawia się mały katalog `.dart_tool/` ze wskaźnikiem do workspace, ale bez własnej mapy pakietów.

---

## 4. Pakiet wspólny

Na razie pakiet wspólny zawiera tylko stałe protokołu. Modele i walidacja dojdą w modułach 2.2 i 2.3.

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
```

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/api.dart
/// Wersja API, którą rozumieją serwer i klienci.
const apiVersion = 1;

/// Domyślny port serwera tablicy zadań.
const defaultPort = 8080;

/// Ścieżka endpointu sprawdzającego, czy serwer działa.
const healthPath = '/health';
```

Konwencja z [modułu 9.1 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/01-libraries-packages.md): implementacja leży w `lib/src/`, a plik `lib/taskboard_shared.dart` eksportuje publiczne API. Inne pakiety importują tylko `package:taskboard_shared/taskboard_shared.dart`.

**Konwencja nazewnictwa w projekcie:** identyfikatory w kodzie tablicy zadań są po angielsku (`Task`, `buildHandler`, `ServerConfig`), tak jak w zdecydowanej większości projektów, z którymi się zetkniesz, i w samym ekosystemie Darta. Komentarze, komunikaty dla użytkownika i krótkie przykłady w modułach są po polsku.

### Pułapka: `dart:io` we wspólnym pakiecie

Kuszące jest dopisanie do pakietu wspólnego czegoś „przydatnego wszystkim”, na przykład:

```dart nocheck
import 'dart:io';

String defaultServerUrl() =>
    Platform.environment['TASKBOARD_URL'] ?? 'http://localhost:8080';
```

Na serwerze i w CLI to działa. Problem pojawia się w aplikacji Flutter uruchomionej w przeglądarce. **Kompilacja przechodzi bez błędu**: zarówno `dart compile js`, jak i `dart compile wasm` przyjmują import `dart:io`. Wywołanie wybucha dopiero w działaniu:

```
Exception: Unsupported operation: Platform._environment
```

Na Androidzie i iOS `dart:io` działa, więc błąd wyjdzie dopiero wtedy, gdy ktoś zbuduje wersję webową, często długo po napisaniu tego kodu. Analizator ani kompilator nie pomogą. Pomoże test, który przegląda importy w `lib/` i odrzuca biblioteki dostępne tylko na części platform:

```dart nocheck
// Plik: packages/taskboard_shared/test/platform_test.dart
import 'dart:io';
import 'dart:isolate';

import 'package:test/test.dart';

/// Biblioteki, których nie ma na wszystkich platformach (VM, web, Flutter).
final _forbidden = RegExp(
  r'''^\s*(?:import|export)\s+['"](dart:io|dart:ffi|dart:isolate|dart:mirrors|dart:html|dart:js_interop|package:flutter/)''',
  multiLine: true,
);

void main() {
  test('lib/ nie importuje bibliotek zależnych od platformy', () async {
    // Katalog lib/ tego pakietu — niezależnie od bieżącego katalogu.
    final libUri = await Isolate.resolvePackageUri(
      Uri.parse('package:taskboard_shared/'),
    );
    final offenders = [
      for (final file in Directory.fromUri(libUri!).listSync(recursive: true))
        if (file is File &&
            file.path.endsWith('.dart') &&
            _forbidden.hasMatch(file.readAsStringSync()))
          file.uri.pathSegments.last,
    ];
    expect(offenders, isEmpty);
  });
}
```

Sam test może używać `dart:io`, bo testy działają na maszynie wirtualnej i nie są częścią pakietu dla innych. Katalog `lib/` jest wyszukiwany przez `Isolate.resolvePackageUri`, a nie ścieżką względną `'lib'`, więc test działa niezależnie od tego, z którego katalogu go uruchomisz. Jeśli w `lib/` pojawi się zakazany import, test pokaże winny plik:

```
  Expected: empty
    Actual: ['zle.dart']
```

Gdy kod wspólny naprawdę potrzebuje różnych implementacji na różnych platformach, Dart ma **importy warunkowe** (`import 'a.dart' if (dart.library.io) 'b.dart';`). W tym samouczku nie będą potrzebne. Prostszą zasadą jest wstrzykiwanie: pakiet wspólny przyjmuje adres serwera jako parametr, a każdy program sam decyduje, skąd go wziąć (ćwiczenie 2).

---

## 5. Serwer

Serwer dzielimy na trzy warstwy: konfigurację, budowę handlera i cienki `main`. Dzięki temu konfigurację i handler da się przetestować bez uruchamiania procesu.

### Konfiguracja z walidacją

W module 0.2 szablon czytał `PORT` przez `int.parse`, a adres miał wpisany na sztywno. Tablica zadań dostaje do tego osobną klasę `ServerConfig`. Jej fabryka `fromEnvironment` czyta `HOST` i `PORT`, podstawia wartości domyślne, gdy zmiennej brak, a przy błędnej wartości rzuca `FormatException` z opisem, co jest nie tak:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/config.dart
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

/// Konfiguracja serwera odczytana ze zmiennych środowiskowych.
class ServerConfig {
  final InternetAddress host;
  final int port;

  const ServerConfig({required this.host, required this.port});

  /// Czyta `HOST` i `PORT`. Przyjmuje mapę zamiast sięgać do
  /// `Platform.environment`, żeby dało się ją przetestować.
  factory ServerConfig.fromEnvironment(Map<String, String> env) {
    final host = switch (env['HOST']) {
      null || '' => InternetAddress.loopbackIPv4,
      final value =>
        InternetAddress.tryParse(value) ??
            (throw FormatException('HOST musi być adresem IP', value)),
    };
    final port = switch (env['PORT']) {
      null || '' => defaultPort,
      final value => switch (int.tryParse(value)) {
        final p? when p >= 0 && p <= 65535 => p,
        _ => throw FormatException('PORT musi być liczbą 0–65535', value),
      },
    };
    return ServerConfig(host: host, port: port);
  }
}
```

W porównaniu z szablonem z modułu 0.2:

- Domyślny adres to `127.0.0.1`, a nie `0.0.0.0`.
- Błędna wartość nie jest po cichu ignorowana. `HOST=localhost` (to nazwa, nie adres IP) czy `PORT=99999` kończy się `FormatException` z czytelnym komunikatem.
- `fromEnvironment` przyjmuje `Map<String, String>`, a nie czyta `Platform.environment` bezpośrednio. W testach podajemy zwykłą mapę.

Wyrażenia `switch` ze wzorcami, w tym `final p? when ...`, omawiał [moduł 7.1 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md).

### Handler

Plik `app.dart` składa serwer w jeden obiekt: router z jedną trasą `GET /health` i potok z middleware `logRequests()`, które znasz z szablonu. Endpoint `/health` odpowiada JSON-em ze statusem i wersją API ze wspólnego pakietu:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
Handler buildHandler() {
  final router = Router()..get(healthPath, _health);
  return const Pipeline().addMiddleware(logRequests()).addHandler(router.call);
}

Response _health(Request request) {
  return Response.ok(
    jsonEncode({'status': 'ok', 'apiVersion': apiVersion}),
    headers: {'content-type': 'application/json'},
  );
}
```

`buildHandler` to jedna funkcja, która zwraca cały serwer jako wartość typu `Handler`. Z niej skorzystają `main`, tryb deweloperski z hot reloadem i testy (ćwiczenie 3). Router nie jest zmienną globalną, więc nie ma problemu z modułu 0.2: każde wywołanie `buildHandler` buduje go od nowa.

Plik biblioteki pakietu eksportuje oba pliki z `lib/src/`, tak samo jak w pakiecie wspólnym:

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/app.dart';
export 'src/config.dart';
```

### Punkt wejścia

`main` tylko łączy gotowe części: czyta konfigurację, a jeśli jest błędna, wypisuje komunikat na `stderr` i kończy program z kodem błędu. Jeśli jest poprawna, uruchamia serwer z handlerem z `buildHandler()`:

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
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

  final server = await shelf_io.serve(buildHandler(), config.host, config.port);
  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
}
```

Kod wyjścia 78 (`EX_CONFIG` z konwencji `sysexits.h`, znanej z [projektu końcowego pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/12-project/01-capstone.md)) mówi skryptom i systemom nadzorującym, że problem leży w konfiguracji, a nie w kodzie.

### Tryb deweloperski z hot reloadem

Drugi punkt wejścia, tym razem w `tool/`, jak `proba/tool/dev.dart` z modułu 0.2. Różnica polega na tym, że po każdym przeładowaniu buduje handler od nowa (wyjaśnienie pod kodem):

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

Future<void> main() async {
  var handler = buildHandler();
  await HotReloader.create(
    onAfterReload: (ctx) {
      handler = buildHandler(); // routing zbudowany od nowa, z nowym kodem
      print('Hot reload: ${ctx.result.name}');
    },
  );

  final config = ServerConfig.fromEnvironment(Platform.environment);
  final server = await shelf_io.serve(
    (Request request) => handler(request),
    config.host,
    config.port,
  );
  print('Serwer (dev) na http://${server.address.host}:${server.port}');
}
```

To rozwiązanie problemu z modułu 0.2. Serwer dostaje nie sam handler, tylko funkcję `(request) => handler(request)`, która przy każdym żądaniu sięga do **zmiennej** `handler`. Po każdym przeładowaniu `onAfterReload` buduje handler od nowa, już z nowym kodem. Nowe trasy i middleware działają więc od razu po zapisie pliku. Obserwowane są także pakiety, od których serwer zależy, więc zmiana w `taskboard_shared` też wywoła przeładowanie.

`hotreloader` jest w `dev_dependencies`, a plik leży w `tool/`. Gdyby leżał w `bin/`, analizator zgłosiłby `depend_on_referenced_packages`, bo programy z `bin/` mogą korzystać tylko ze zwykłych zależności.

### Pierwszy test

Ponieważ `fromEnvironment` przyjmuje zwykłą mapę, konfigurację można przetestować bez ustawiania zmiennych środowiskowych. Trzy testy sprawdzają wartości domyślne, odczyt obu zmiennych i odrzucenie portu spoza zakresu:

```dart nocheck
// Plik: packages/taskboard_server/test/config_test.dart
import 'dart:io';

import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

void main() {
  test('domyślnie localhost:8080', () {
    final config = ServerConfig.fromEnvironment({});
    expect(config.host, InternetAddress.loopbackIPv4);
    expect(config.port, 8080);
  });

  test('HOST i PORT ze zmiennych środowiskowych', () {
    final config = ServerConfig.fromEnvironment({
      'HOST': '0.0.0.0',
      'PORT': '9000',
    });
    expect(config.host, InternetAddress.anyIPv4);
    expect(config.port, 9000);
  });

  test('błędny PORT to FormatException', () {
    expect(
      () => ServerConfig.fromEnvironment({'PORT': '99999'}),
      throwsFormatException,
    );
  });
}
```

---

## 6. Klient CLI

Klient będzie rósł razem z serwerem. Na razie ma jedno polecenie: `health`.

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:taskboard_shared/taskboard_shared.dart';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort');
  final args = parser.parse(arguments);

  if (args.rest case ['health']) {
    final base = Uri.parse(args.option('server')!);
    final response = await http.get(base.resolve(healthPath));
    final body = jsonDecode(response.body) as Map<String, dynamic>;
    print(
      '${response.statusCode} status=${body['status']} '
      'apiVersion=${body['apiVersion']} (klient: $apiVersion)',
    );
  } else {
    stderr.writeln('Użycie: taskboard_client [--server URL] health');
    exitCode = 64; // EX_USAGE
  }
}
```

Klient i serwer korzystają z tych samych stałych `healthPath`, `defaultPort` i `apiVersion`. Gdy ścieżka się zmieni, zmieni się po obu stronach naraz.

---

## 7. Uruchamianie i testy

Wszystkie polecenia wykonujesz w katalogu głównym `taskboard/`. Najpierw sprawdzenie, czy kod jest w porządku:

```bash
dart analyze
dart format .
```

```
Analyzing taskboard...
No issues found!
```

Serwer w terminalu 1, w zwykłym trybie albo z hot reloadem:

```bash
dart run taskboard_server:server
# albo:
dart run --enable-vm-service packages/taskboard_server/tool/dev.dart
```

```
Serwer nasłuchuje na http://127.0.0.1:8080
```

Zapis `taskboard_server:server` oznacza „pakiet `taskboard_server`, program `bin/server.dart`”. Gdy program ma taką samą nazwę jak pakiet, wystarczy sama nazwa pakietu, stąd krótkie `dart run taskboard_client` poniżej.

W terminalu 2:

```bash
curl -i localhost:8080/health
```

```
HTTP/1.1 200 OK
x-powered-by: Dart with package:shelf
date: Thu, 03 Dec 2026 05:52:19 GMT
content-length: 30
x-frame-options: SAMEORIGIN
content-type: application/json
x-xss-protection: 1; mode=block
x-content-type-options: nosniff

{"status":"ok","apiVersion":1}
```

```bash
dart run taskboard_client health
```

```
200 status=ok apiVersion=1 (klient: 1)
```

```bash
dart run taskboard_client
echo $?
```

```
Użycie: taskboard_client [--server URL] health
64
```

Konfiguracja z błędem:

```bash
PORT=abc dart run taskboard_server:server
echo $?
```

```
Błędna konfiguracja: PORT musi być liczbą 0–65535 (podano: abc)
78
```

Testy uruchamiasz, wskazując katalogi pakietów:

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:00 +4: All tests passed!
```

**Pułapka:** samo `dart test` w katalogu głównym kończy się komunikatem `No test files were passed and the default "test/" directory doesn't exist.`. Główny pakiet nie ma testów, a `dart test` nie przechodzi automatycznie po członkach workspace. Możesz też wejść do katalogu pakietu i tam uruchomić `dart test`.

### Repozytorium

Na koniec zapisz szkielet w gicie:

```bash
git init
git add .
git commit -m "Szkielet tablicy zadań: workspace, shared, server, client"
```

`pubspec.lock` trafia do repozytorium. Dla aplikacji i serwerów to standard, bo każdy członek zespołu i każde wdrożenie dostaje dokładnie te same wersje zależności.

---

## Ściągawka

| Element | W Dart | Na co uważać |
|---------|--------|--------------|
| Monorepo | **pub workspaces**: `workspace:` w głównym `pubspec.yaml` | Każdy członek musi mieć `resolution: workspace`. |
| Zależność od pakietu z workspace | zwykły wpis `taskboard_shared: ^0.1.0` | Rozwiązuje się do lokalnego katalogu, ale ograniczenie wersji musi pasować. |
| Rozwiązanie zależności | jeden `pubspec.lock` i jeden `.dart_tool/` w katalogu głównym | Wszystkie pakiety dostają **te same** wersje zależności. |
| Kod wspólny | pakiet `taskboard_shared` w czystym Darcie | `dart:io` czy Flutter w nim kompilują się dla webu, ale wybuchają w działaniu. |
| Pilnowanie czystości | test, który przegląda importy w `lib/` | Analizator ani kompilator nie zgłoszą problemu. |
| Uruchamianie z katalogu głównego | `dart run taskboard_server:server`, `dart run taskboard_client` | Nazwa pakietu, dwukropek, nazwa pliku z `bin/` bez `.dart`. |
| Testy z katalogu głównego | `dart test packages/taskboard_shared packages/taskboard_server` | Samo `dart test` w katalogu głównym szuka `test/` w workspace i go nie znajduje. |

---

## Podsumowanie

- Wspólny pakiet zawiera to, co opisuje **rozmowę** serwera z aplikacją: modele, walidację, wiadomości, stałe protokołu. Baza, sekrety i UI zostają po swoich stronach.
- Pub workspaces: główny `pubspec.yaml` z listą `workspace:`, członkowie z `resolution: workspace`. Jeden `pubspec.lock`, jedno `dart pub get`, spójne wersje zależności.
- Zależność od członka workspace to zwykły wpis z ograniczeniem wersji, który rozwiązuje się do lokalnego katalogu.
- `dart:io` w pakiecie wspólnym kompiluje się dla webu, ale wybucha w działaniu. Pilnuje tego test przeglądający importy.
- Serwer ma trzy warstwy: testowalną konfigurację, `buildHandler()` i cienki `main`. Tryb deweloperski przebudowuje handler po każdym hot reloadzie.
- Polecenia uruchamiasz z katalogu głównego: `dart run taskboard_server:server`, `dart run taskboard_client`, `dart test packages/...`.

---

## Ćwiczenia

### Ćwiczenie 1: Niezgodna wersja (Przewidź wynik)

Ktoś w `packages/taskboard_client/pubspec.yaml` zmienia zależność na `taskboard_shared: ^0.2.0`, bo „za chwilę będzie nowa wersja”, i uruchamia `dart pub get` w katalogu głównym. `packages/taskboard_shared/pubspec.yaml` nadal ma `version: 0.1.0`. Co się stanie?

<details><summary>Odpowiedź</summary>

```
Resolving dependencies...
Because taskboard_client depends on taskboard_shared ^0.2.0 and taskboard_workspace depends on taskboard_shared, version solving failed.
```

Pub nie pobiera członka workspace z pub.dev: `taskboard_shared` istnieje tylko jako lokalny pakiet w wersji 0.1.0, a ta nie spełnia `^0.2.0`. Komunikat wspomina `taskboard_workspace`, bo z punktu widzenia puba główny pakiet „zależy” od wszystkich członków workspace.

Wniosek: w monorepo wersje pakietów wewnętrznych mają znaczenie, gdy rośnie liczba członków. Prosta zasada na start: zmieniasz `version` w pakiecie wspólnym i w tym samym commicie aktualizujesz ograniczenia u wszystkich, którzy z niego korzystają.

</details>

### Ćwiczenie 2: Wygodna funkcja (Znajdź błąd)

Do pakietu wspólnego ktoś dodaje plik, żeby serwer, klient CLI i aplikacja Flutter nie powtarzały tego samego kodu:

```dart nocheck
// packages/taskboard_shared/lib/src/server_url.dart
import 'dart:io';

/// Adres serwera: ze zmiennej TASKBOARD_URL albo domyślny.
Uri serverUrl() => Uri.parse(
  Platform.environment['TASKBOARD_URL'] ?? 'http://localhost:8080',
);
```

Klient CLI działa poprawnie. Co jest nie tak i jak to przebudować?

<details><summary>Odpowiedź</summary>

Plik importuje `dart:io`, więc test z sekcji 4 nie przejdzie (`Actual: ['server_url.dart']`). Bez tego testu błąd wyszedłby dopiero w aplikacji Flutter uruchomionej w przeglądarce: `Unsupported operation: Platform._environment`. Jest też drugi problem, niezależny od platformy: aplikacja mobilna nie ma zmiennych środowiskowych w tym sensie co proces na serwerze, więc ta „wspólna” logika i tak nie ma dla niej sensu.

Przebudowa: pakiet wspólny dostarcza tylko czystą funkcję, która przyjmuje surowe wartości, a każdy program sam decyduje, skąd je wziąć.

```dart nocheck
// packages/taskboard_shared/lib/src/api.dart (dopisane)
/// Buduje adres serwera z opcjonalnej wartości podanej przez program.
Uri serverUrl([String? configured]) =>
    Uri.parse(configured ?? 'http://localhost:$defaultPort');
```

```dart nocheck
// w kliencie CLI
final url = serverUrl(Platform.environment['TASKBOARD_URL']);
// w aplikacji Flutter, np. z --dart-define
final url = serverUrl(const String.fromEnvironment('TASKBOARD_URL').nullIfEmpty);
```

Funkcja `nullIfEmpty` w ostatniej linii jest umowna (to krótkie rozszerzenie na `String`). Istotne jest to, że `dart:io` występuje tylko w programie, który działa na maszynie wirtualnej.

</details>

### Ćwiczenie 3: Test bez sieci (Zadanie)

Napisz test `packages/taskboard_server/test/health_test.dart`, który sprawdza endpoint `/health` **bez uruchamiania serwera**: bez portu, bez gniazda, bez `HttpClient`. Wskazówka: `buildHandler()` zwraca zwykłą funkcję, a obiekt `Request` można utworzyć samodzielnie.

<details><summary>Rozwiązanie</summary>

```dart nocheck
// Plik (rozwiązanie): packages/taskboard_server/test/health_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  test('GET /health zwraca status i wersję API', () async {
    final handler = buildHandler();
    final response = await handler(
      Request('GET', Uri.parse('http://localhost$healthPath')),
    );

    expect(response.statusCode, 200);
    expect(response.headers['content-type'], 'application/json');
    expect(jsonDecode(await response.readAsString()), {
      'status': 'ok',
      'apiVersion': apiVersion,
    });
  });
}
```

```bash
dart test packages/taskboard_server
```

```
00:00 +4: All tests passed!
```

Handler w shelf to funkcja `Request → FutureOr<Response>`, więc test po prostu ją wywołuje. Taki test trwa milisekundy i nie zależy od wolnych portów. W module 1.1 przyjrzysz się bliżej obiektom `Request` i `Response`, a w module 7.1 tak będzie wyglądać większość testów serwera. Uwaga: `Request` wymaga pełnego adresu z hostem (`http://localhost/health`). Sama ścieżka `/health` kończy się błędem `Invalid argument (requestedUri): must be an absolute URL.`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Narzędzia i środowisko](02-narzedzia-i-srodowisko.md) · **Następny moduł:** [Model shelf: Handler, Request, Response](../01-http/01-model-shelf.md) · [Spis treści](../README.md)
