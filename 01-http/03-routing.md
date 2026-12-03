---
id: "1.3"
title: "Routing"
difficulty: "beginner"
section: "01-http"
prerequisites:
  - "Pipeline i middleware"
---

# 1.3 Routing

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Pipeline i middleware](02-pipeline-middleware.md)
- **Cele nauki:**
  1. Kierować żądania do handlerów według metody i ścieżki za pomocą `shelf_router`
  2. Odczytywać parametry ścieżki, ograniczać je wyrażeniami regularnymi i poprawnie je dekodować
  3. Dzielić API na części przez `mount` i rozumieć, jak zagnieżdżone routery obsługują „nie znaleziono”
  4. Odpowiadać `405 Method Not Allowed` zamiast mylącego `404`
  5. Serwować pliki statyczne obok API, bez ryzyka, że ścieżka API trafi do plików

Tablica zadań ma na razie jeden endpoint, `/health`. Docelowo będzie ich kilkadziesiąt: lista zadań, jedno zadanie, tworzenie, edycja, usuwanie, projekty, członkowie, logowanie. Każde żądanie trzeba skierować do właściwej funkcji na podstawie **metody** (`GET`, `POST`, `DELETE`…) i **ścieżki** (`/api/tasks/42`). Ręczne porównywanie `request.url.path` w łańcuchu `if`-ów szybko staje się nieczytelne, a parametry w ścieżce, jak `42`, trzeba by wycinać samemu.

Tę pracę wykonuje **router**. W tym module poznasz `Router` z pakietu `shelf_router`: jak dopasowuje trasy, jak przekazuje parametry, jak dzielić API na części i gdzie zachowuje się inaczej, niż można by się spodziewać.

---

## 1. Router: metoda + ścieżka → handler

`Router` z pakietu `shelf_router` sam jest handlerem (przez metodę `call`). Przyjmuje żądanie i przekazuje je do funkcji zarejestrowanej dla danej metody i ścieżki:

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

Future<void> main() async {
  final router = Router()
    ..get('/tasks', (Request request) => Response.ok('lista'))
    ..post('/tasks', (Request request) => Response.ok('utworzono'))
    ..get('/tasks/<id>', (Request request, String id) {
      return Response.ok('zadanie $id');
    });

  for (final (method, path) in [
    ('GET', '/tasks'),
    ('POST', '/tasks'),
    ('GET', '/tasks/42'),
    ('HEAD', '/tasks'),
    ('GET', '/tasks/'),
    ('DELETE', '/tasks'),
  ]) {
    final response = await router.call(
      Request(method, Uri.parse('http://localhost$path')),
    );
    final body = await response.readAsString();
    print('$method $path -> ${response.statusCode} $body'.trimRight());
  }
}
// Oczekiwane wyjście:
// GET /tasks -> 200 lista
// POST /tasks -> 200 utworzono
// GET /tasks/42 -> 200 zadanie 42
// HEAD /tasks -> 200
// GET /tasks/ -> 404 Route not found
// DELETE /tasks -> 404 Route not found
```

Kilka obserwacji:

- **Parametry ścieżki** zapisuje się w nawiasach ostrych. Handler dostaje je jako kolejne argumenty po `Request`, w kolejności z wzorca. Ten sam słownik jest też dostępny przez `request.params['id']` (rozszerzenie z `shelf_router`), co przydaje się w middleware.
- **`HEAD`** działa bez rejestracji. Router dodaje go do każdej trasy `get` i usuwa z odpowiedzi treść, zostawiając status i nagłówki. Klienci używają `HEAD`, żeby np. sprawdzić, czy zasób istnieje albo się zmienił, bez pobierania go.
- **Ukośnik na końcu** zmienia ścieżkę: `/tasks/` to inna trasa niż `/tasks`. W API to zwykle nie problem, bo klient buduje adresy z kodu. Ćwiczenie 3 pokazuje, jak obsłużyć oba warianty.
- **Zła metoda** daje `404 Route not found`, czyli informację, że zasób nie istnieje. To nieprawda: zasób istnieje, tylko nie obsługuje tej metody. Sekcja 4 to naprawia.

### Kolejność tras i ograniczenia parametrów

Router sprawdza trasy **w kolejności rejestracji** i wybiera pierwszą pasującą:

```dart nocheck
final router = Router()
  ..get('/tasks/<id>', (Request request, String id) => ...)   // pasuje do /tasks/new!
  ..get('/tasks/new', (Request request) => ...);              // nigdy nie zostanie wybrana
```

`<id>` bez ograniczeń pasuje do **dowolnego** segmentu, także do `new`. Są dwa rozwiązania. Pierwsze: rejestrować trasy konkretne przed ogólnymi. Drugie, lepsze: ograniczyć parametr wyrażeniem regularnym, wtedy kolejność przestaje mieć znaczenie:

```dart nocheck
..get('/tasks/<id|[0-9]{1,18}>', (Request request, String id) => ...)
```

Teraz `/tasks/new` nie pasuje do tej trasy, a `/tasks/abc` daje `404` zamiast trafić do handlera, który i tak musiałby odrzucić niepoprawny identyfikator. Wzorzec po `|` musi dopasować **cały** segment.

Skąd `{1,18}` zamiast prostszego `[0-9]+`? Handler zamienia identyfikator na liczbę przez `int.parse`, a `int` w Darcie ma 64 bity. Mieści każdą liczbę 18-cyfrową, ale nie każdą 19-cyfrową. Przy `[0-9]+` żądanie `/tasks/99999999999999999999` przeszłoby przez router, a `int.parse` rzuciłby `FormatException`, czyli serwer odpowiedziałby `500`. Limit długości we wzorcu sprawia, że taki adres po prostu nie pasuje do trasy i klient dostaje `404`, tak samo jak dla `/tasks/abc`.

Parametr domyślnie obejmuje jeden segment ścieżki (do następnego `/`). Żeby objąć resztę ścieżki, np. dla plików w podkatalogach, użyj `<path|.*>`: `/files/<path|.*>` dopasuje `/files/a/b/c.txt` z `path` równym `a/b/c.txt`.

### Co zbudujemy

Sekcje 1–5 omawiają router na przykładach w projekcie `proba`. W sekcji 6 tablica zadań dostaje docelową strukturę routingu:

1. **Rozszerzenie `methods`** (sekcja 4, plik `lib/src/http/routing.dart`): rejestruje handlery dla kilku metod naraz i na pozostałe odpowiada `405`.
2. **Podział na router główny i router API** zamontowany pod `/api/`, z własną odpowiedzią „nie znaleziono” w JSON-ie.
3. **Nowy endpoint `/api/info`** z wersją API i czasem serwera, a w pakiecie wspólnym stałe ze ścieżkami.
4. **Pliki statyczne** z katalogu podanego w zmiennej `PUBLIC_DIR`, sprawdzanego przy starcie serwera.
5. **Testy** routingu i polecenie `info` w kliencie CLI.

---

## 2. Pułapka: parametry nie są dekodowane

Adresy URL mogą zawierać tylko ograniczony zestaw znaków, więc spacje, polskie litery czy `/` w wartości są kodowane jako `%XX`. Klient, który chce pobrać zadania z etykietą `ser żółty`, wyśle `GET /tags/ser%20%C5%BC%C3%B3%C5%82ty`. Router dopasuje trasę `/tags/<name>`, ale handler dostanie wartość **w postaci zakodowanej**: `ser%20%C5%BC%C3%B3%C5%82ty`.

Trzeba ją zdekodować samodzielnie, przez `Uri.decodeComponent`. A co z adresami zakodowanymi niepoprawnie? Sprawdziłem, co dociera do handlera przez `shelf_io`:

| Klient wysyła | Handler dostaje | Po `Uri.decodeComponent` |
|---------------|-----------------|--------------------------|
| `/tags/ser%20%C5%BC%C3%B3%C5%82ty` | `ser%20%C5%BC%C3%B3%C5%82ty` | `ser żółty` |
| `/tags/100%` | `100%25` | `100%` |
| `/tags/%zz` | `%25zz` | `%zz` |
| `/tags/%C5` (niepełny znak UTF-8) | nic: `shelf_io` odpowiada `400 Bad Request` | — |

Parser adresów w Darcie traktuje „osierocony” `%` jak zwykły znak i koduje go jako `%25`, a adres z niepoprawnym UTF-8 `shelf_io` odrzuca, zanim w ogóle wywoła handler. W praktyce `Uri.decodeComponent` w handlerze dostaje więc zawsze poprawne dane. Ćwiczenie 2 pokazuje całość.

Dla parametrów ograniczonych do bezpiecznych znaków, jak `<id|[0-9]{1,18}>`, problem nie występuje: cyfry nie są kodowane.

---

## 3. `mount`: podział API na części

Duże API dzieli się na mniejsze routery, każdy odpowiedzialny za jeden obszar, i montuje je pod prefiksami:

```dart nocheck
final tasks = Router()
  ..get('/', listTasks)
  ..get('/<id|[0-9]{1,18}>', getTask);

final api = Router()..mount('/tasks', tasks.call);

final root = Router()
  ..get('/health', health)
  ..mount('/api/', api.call);
```

`mount` wycina prefiks z `request.url` i przesuwa go do `handlerPath` (moduł 1.1, `change(path:)`). Router zadań nie wie, że działa pod `/api/tasks`: widzi ścieżki względne. Pełna ścieżka zostaje w `request.requestedUri`.

### „Nie znaleziono” w zagnieżdżonych routerach

Co się dzieje, gdy podrouter nie znajdzie trasy? Router bez własnego `notFoundHandler` zwraca specjalną wartość `Router.routeNotFound`, a router nadrzędny traktuje ją jako sygnał „szukaj dalej”. Sprawdza kolejne trasy, a na końcu wywołuje **swój** `notFoundHandler`.

To wygodne, ale ma groźną konsekwencję, gdy router nadrzędny ma pliki statyczne jako `notFoundHandler` (sekcja 5). Żądanie `GET /api/x`, którego API nie zna, wpadnie wtedy do plików. Jeśli w katalogu publicznym przypadkiem jest plik `api/x`, serwer go zwróci, a klient API dostanie HTML tam, gdzie oczekiwał JSON-a. Dlatego **podrouter API powinien mieć własny `notFoundHandler`**: odpowiedź z niego jest ostateczna i nie przechodzi wyżej. Test w sekcji 6 sprawdza dokładnie ten scenariusz.

---

## 4. `405 Method Not Allowed`

`DELETE /api/info` na zasobie, który obsługuje tylko `GET`, powinien dać `405 Method Not Allowed` z nagłówkiem `allow`, który wymienia dozwolone metody. Klient od razu wie, że ścieżka jest dobra, a metoda zła. `shelf_router` tego nie robi, ale łatwo to dodać trasą `all` zarejestrowaną **po** trasach dla konkretnych metod. Dzięki zasadzie „wygrywa pierwsza pasująca” złapie ona tylko metody, których nikt wcześniej nie obsłużył.

Żeby nie powtarzać tego przy każdym zasobie, dodajemy do `Router` rozszerzenie z jedną metodą `methods`. Przyjmuje ścieżkę i mapę „metoda → handler” i robi trzy rzeczy: rejestruje każdy handler przez `add`, wylicza listę dozwolonych metod do nagłówka `allow` i na końcu rejestruje trasę `all`, która na każdą inną metodę odpowiada `405`:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/routing.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

extension MethodRouting on Router {
  /// Rejestruje handlery dla [route] według metody HTTP. Na pozostałe metody
  /// odpowiada `405 Method Not Allowed` z listą dozwolonych w nagłówku `allow`.
  void methods(String route, Map<String, Function> handlers) {
    handlers.forEach((method, handler) => add(method, route, handler));
    final allowed = {
      ...handlers.keys,
      if (handlers.containsKey('GET')) 'HEAD',
    }.join(', ');
    all(route, (Request request) => Response(405, headers: {'allow': allowed}));
  }
}
```

Użycie: `api.methods('/tasks', {'GET': listTasks, 'POST': createTask})`. `HEAD` trafia do listy dozwolonych automatycznie, bo router obsługuje go dla każdego `GET`.

Typ `Function` dla handlerów nie jest przypadkiem. Handlery tras z parametrami mają różne sygnatury (`(Request)`, `(Request, String)`, `(Request, String, String)`), a `shelf_router` wywołuje je dynamicznie. Handler `405` ma typ `Handler` i router wywołuje go z samym żądaniem, także na trasach z parametrami. Dlatego jeden handler pasuje wszędzie.

---

## 5. Pliki statyczne

Pakiet `shelf_static` serwuje pliki z katalogu: dobiera `content-type` po rozszerzeniu, obsługuje `last-modified` i `if-modified-since` i odrzuca próby wyjścia poza katalog (`/../sekret.txt`). W tablicy zadań przyda się do serwowania aplikacji Flutter Web z tego samego serwera co API (moduł 9.2). Przeglądarka uznaje wtedy API za „ten sam origin”, co oszczędza konfiguracji CORS.

```dart nocheck
createStaticHandler('public', defaultDocument: 'index.html')
```

`defaultDocument` sprawia, że `GET /` zwraca `public/index.html`.

**Pułapka:** ścieżka `'public'` jest względna wobec **katalogu bieżącego** procesu, a nie wobec pakietu. Serwer uruchomiony z katalogu `taskboard/` szuka `taskboard/public`, a uruchomiony z `packages/taskboard_server/` szuka `packages/taskboard_server/public`. Po kompilacji do binarki i wdrożeniu katalog bieżący może być jeszcze inny. Dlatego katalog przekazujemy w konfiguracji (`PUBLIC_DIR`), a nie wpisujemy w kod. Gdy ścieżka nie istnieje, `createStaticHandler` rzuca `ArgumentError` przy budowie handlera, więc serwer sprawdza ją przy starcie i kończy się czytelnym komunikatem.

---

## 6. Tablica zadań: struktura routingu

Struktura routingu po tym module:

```
/health          → stan serwera (dla monitoringu, poza API)
/api/info        → wersja API i czas serwera (GET, HEAD; inne metody: 405)
/api/<cokolwiek> → 404 w JSON
/<cokolwiek>     → pliki z PUBLIC_DIR (gdy ustawiony), inaczej 404
```

`/api/info` zwraca czas serwera w UTC. Na razie klient wypisuje różnicę zegarów, a w module 6.2 przyda się ona do synchronizacji offline, gdzie zegar telefonu nie musi zgadzać się z zegarem serwera.

Ścieżki API znają zarówno serwer, jak i klient, więc ich stałe trafiają do pakietu wspólnego. `infoPath` składa się z prefiksu, dzięki czemu zmiana prefiksu w jednym miejscu przenosi wszystkie ścieżki API.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

Plik `packages/taskboard_shared/lib/src/api.dart`:

```diff
 /// Ścieżka endpointu sprawdzającego, czy serwer działa.
 const healthPath = '/health';
+
+/// Prefiks wszystkich endpointów API.
+const apiPrefix = '/api';
+
+/// Informacje o API i czas serwera.
+const infoPath = '$apiPrefix/info';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/api.dart</code> (15 linii)</summary>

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
```

</details>

Zależność od `shelf_static` w serwerze:

```bash
cd packages/taskboard_server && dart pub add shelf_static && cd ../..
```

Po tym poleceniu w `packages/taskboard_server/pubspec.yaml` pojawi się `shelf_static: ^1.2.0`, a zależność zostanie pobrana dla całego workspace.

Konfiguracja dostaje opcjonalny katalog plików: nowe pole `publicDir` i odczyt zmiennej `PUBLIC_DIR`. Brak zmiennej i pusta wartość dają `null`, czyli „bez plików statycznych”. Istnienia katalogu konfiguracja nie sprawdza: `fromEnvironment` tylko odczytuje wartości i nie dotyka systemu plików, dzięki czemu testy z modułu 0.3 dalej działają na zwykłej mapie. Sprawdzenie robi `main`, kilka kroków dalej.

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final InternetAddress host;
   final int port;
 
-  const ServerConfig({required this.host, required this.port});
+  /// Katalog z plikami statycznymi serwowanymi pod `/` albo `null`.
+  final String? publicDir;
 
-  /// Czyta `HOST` i `PORT`. Przyjmuje mapę zamiast sięgać do
+  const ServerConfig({required this.host, required this.port, this.publicDir});
+
+  /// Czyta `HOST`, `PORT` i `PUBLIC_DIR`. Przyjmuje mapę zamiast sięgać do
   /// `Platform.environment`, żeby dało się ją przetestować.
@@ fromEnvironment @@
         _ => throw FormatException('PORT musi być liczbą 0–65535', value),
       },
     };
-    return ServerConfig(host: host, port: port);
+    final publicDir = switch (env['PUBLIC_DIR']) {
+      null || '' => null,
+      final value => value,
+    };
+    return ServerConfig(host: host, port: port, publicDir: publicDir);
   }
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (38 linii)</summary>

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

  const ServerConfig({required this.host, required this.port, this.publicDir});

  /// Czyta `HOST`, `PORT` i `PUBLIC_DIR`. Przyjmuje mapę zamiast sięgać do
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
    final publicDir = switch (env['PUBLIC_DIR']) {
      null || '' => null,
      final value => value,
    };
    return ServerConfig(host: host, port: port, publicDir: publicDir);
  }
}
```

</details>

### Routing w `buildHandler`

`app.dart` zmienia się prawie w całości, więc zamiast diffu pokazujemy cały plik. Najpierw przewodnik po nim:

- **Router API** (`api`) ma własny `notFoundHandler: _apiNotFound` (powód w sekcji 3) i jedną trasę: `/info` zarejestrowaną przez `methods`, więc z automatycznym `405`.
- **Router główny** (`root`) powstaje w dwóch wariantach. Gdy `publicDir` jest podany, jego `notFoundHandler` to `createStaticHandler` z sekcji 5. Bez niego to zwykły `Router()` z domyślnym `404 Route not found`.
- Do routera głównego trafiają `/health` i router API zamontowany pod `'$apiPrefix/'`, czyli `/api/`.
- **Potok middleware** się nie zmienia, tylko na jego końcu jest teraz `root` zamiast dawnego `router`.
- Dochodzą dwa handlery: `_info` z wersją API i czasem serwera w UTC oraz `_apiNotFound`, który odpowiada `404` w JSON-ie.

Tak żądanie wędruje przez oba routery:

```mermaid
flowchart TB
    R["żądanie po przejściu przez middleware"] --> ROOT{"router główny"}
    ROOT -->|"GET /health"| H["_health"]
    ROOT -->|"ścieżka pod /api/"| API{"router API"}
    API -->|"GET albo HEAD /info"| I["_info"]
    API -->|"inna metoda na /info"| M["405 z nagłówkiem allow"]
    API -->|"każda inna ścieżka"| N["_apiNotFound: 404 w JSON"]
    ROOT -->|"cokolwiek innego"| S{"publicDir podany?"}
    S -->|"tak"| F["createStaticHandler:<br/>plik albo 404"]
    S -->|"nie"| NF["404 Route not found"]
```

Odpowiedź z `_apiNotFound` jest ostateczna, więc nieznana ścieżka API nigdy nie dociera do gałęzi z plikami statycznymi.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'http/json.dart';
import 'http/middleware.dart';
import 'http/routing.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({String? publicDir}) {
  final api = Router(notFoundHandler: _apiNotFound)
    ..methods('/info', {'GET': _info});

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

  return const Pipeline()
      .addMiddleware(logRequests())
      .addMiddleware(requestId())
      .addMiddleware(serverTiming())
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

Response _apiNotFound(Request request) {
  return jsonResponse({
    'error': 'Nie ma takiego zasobu API: ${request.requestedUri.path}',
  }, statusCode: 404);
}
```

Zwróć uwagę na `request.requestedUri.path` w `_apiNotFound`. Wewnątrz zamontowanego routera `request.url` to tylko część po `/api/`, więc komunikat pokazywałby `/zadania` zamiast `/api/zadania`. Komunikat dla klienta powinien zawierać ścieżkę, którą klient faktycznie wysłał.

Odpowiedź 404 w API ma na razie prosty format `{"error": "..."}`. W module 2.3 zastąpimy go standardowym formatem błędów.

### Start serwera

`main` przekazuje katalog i sprawdza go przy starcie. Wzorzec `case final dir? when ...` dopasowuje się tylko wtedy, gdy `publicDir` nie jest `null`, a katalog nie istnieje. Błąd kończy się tak samo jak błędna konfiguracja z modułu 0.3: komunikatem na `stderr` i kodem 78.

Plik `packages/taskboard_server/bin/server.dart`:

```diff
     exitCode = 78; // EX_CONFIG
     return;
   }
+  if (config.publicDir case final dir? when !Directory(dir).existsSync()) {
+    stderr.writeln(
+      'Błędna konfiguracja: PUBLIC_DIR nie istnieje (podano: $dir)',
+    );
+    exitCode = 78;
+    return;
+  }
 
-  final server = await shelf_io.serve(buildHandler(), config.host, config.port);
+  final handler = buildHandler(publicDir: config.publicDir);
+  final server = await shelf_io.serve(handler, config.host, config.port);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (27 linii)</summary>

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
  if (config.publicDir case final dir? when !Directory(dir).existsSync()) {
    stderr.writeln(
      'Błędna konfiguracja: PUBLIC_DIR nie istnieje (podano: $dir)',
    );
    exitCode = 78;
    return;
  }

  final handler = buildHandler(publicDir: config.publicDir);
  final server = await shelf_io.serve(handler, config.host, config.port);
  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
}
```

</details>

`existsSync` w `main` jest w porządku. Serwer jeszcze nie przyjmuje żądań, więc blokowanie pętli zdarzeń nikomu nie szkodzi.

Tryb deweloperski czyta konfigurację przed budową handlera. Do tej pory odczyt stał dopiero przed `shelf_io.serve`, bo handler konfiguracji nie potrzebował. Teraz `buildHandler` potrzebuje `publicDir`, więc odczyt przenosimy na początek `main`. Żeby nie powtarzać argumentów w dwóch miejscach (pierwsze zbudowanie i przebudowa po hot reloadzie), budowę handlera opakowuje lokalna funkcja `build`:

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
 Future<void> main() async {
-  var handler = buildHandler();
+  final config = ServerConfig.fromEnvironment(Platform.environment);
+  Handler build() => buildHandler(publicDir: config.publicDir);
+
+  var handler = build();
   await HotReloader.create(
     onAfterReload: (ctx) {
-      handler = buildHandler(); // routing zbudowany od nowa, z nowym kodem
+      handler = build(); // routing zbudowany od nowa, z nowym kodem
       print('Hot reload: ${ctx.result.name}');
     },
   );
 
-  final config = ServerConfig.fromEnvironment(Platform.environment);
   final server = await shelf_io.serve(
```

Konfiguracja jest czytana raz, przy starcie, więc zmiana `PUBLIC_DIR` wymaga restartu, nie wystarczy hot reload.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (27 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

Future<void> main() async {
  final config = ServerConfig.fromEnvironment(Platform.environment);
  Handler build() => buildHandler(publicDir: config.publicDir);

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

Testy routingu wywołują `buildHandler()` bez sieci, przez pomocniczą funkcję `send`. Pierwsze cztery sprawdzają `/api/info` (`GET`, `HEAD`, zła metoda) i nieznaną ścieżkę API. Grupa „pliki statyczne” tworzy tymczasowy katalog z `index.html` i sprawdza oba warianty routera głównego oraz scenariusz z sekcji 3: plik, który pasowałby do ścieżki API.

```dart nocheck
// Plik: packages/taskboard_server/test/routing_test.dart
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

Future<Response> send(Handler handler, String method, String path) =>
    Future.value(handler(Request(method, Uri.parse('http://localhost$path'))));

void main() {
  final handler = buildHandler();

  test('GET /api/info zwraca wersję API i czas serwera', () async {
    final response = await send(handler, 'GET', '/api/info');
    expect(response.statusCode, 200);
    final body = jsonDecode(await response.readAsString());
    expect(body, containsPair('apiVersion', 1));
    expect(DateTime.parse(body['serverTime'] as String).isUtc, isTrue);
  });

  test('HEAD /api/info: status jak GET, bez treści', () async {
    final response = await send(handler, 'HEAD', '/api/info');
    expect(response.statusCode, 200);
    expect(await response.readAsString(), isEmpty);
  });

  test('zła metoda to 405 z nagłówkiem allow', () async {
    final response = await send(handler, 'DELETE', '/api/info');
    expect(response.statusCode, 405);
    expect(response.headers['allow'], 'GET, HEAD');
  });

  test('nieznana ścieżka API to 404 w JSON', () async {
    final response = await send(handler, 'GET', '/api/nie-ma');
    expect(response.statusCode, 404);
    expect(response.mimeType, 'application/json');
  });

  group('pliki statyczne', () {
    late Directory dir;

    setUp(() {
      dir = Directory.systemTemp.createTempSync('taskboard_public');
      File('${dir.path}/index.html').writeAsStringSync('<h1>Tablica</h1>');
    });
    tearDown(() => dir.deleteSync(recursive: true));

    test('serwowane pod / z publicDir', () async {
      final response = await send(
        buildHandler(publicDir: dir.path),
        'GET',
        '/',
      );
      expect(response.statusCode, 200);
      expect(await response.readAsString(), '<h1>Tablica</h1>');
    });

    test('bez publicDir / to 404', () async {
      final response = await send(handler, 'GET', '/');
      expect(response.statusCode, 404);
    });

    test('nieznana ścieżka API nie trafia do plików', () async {
      // Plik, który pasowałby do ścieżki API, gdyby ta wpadła do plików.
      Directory('${dir.path}/api').createSync();
      File('${dir.path}/api/x').writeAsStringSync('plik, nie API');
      final response = await send(
        buildHandler(publicDir: dir.path),
        'GET',
        '/api/x',
      );
      expect(response.mimeType, 'application/json');
    });
  });
}
```

`send` opakowuje wynik handlera w `Future.value`, bo handler zwraca `FutureOr<Response>`. Dzięki temu w testach zawsze można napisać `await`. Testy plików statycznych tworzą tymczasowy katalog w `setUp` i usuwają go w `tearDown`, więc nie zależą od plików w repozytorium ani od katalogu bieżącego.

Ostatni test pilnuje sekcji 3. Jeśli ktoś usunie `notFoundHandler: _apiNotFound` z routera API, test się wywróci, bo `/api/x` zwróci plik zamiast JSON-a.

Testy wypisują linie logu z `logRequests`, bo `buildHandler` zawiera ten middleware. To nie błąd. W module 8.1 logowanie stanie się konfigurowalne.

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:00 +17: All tests passed!
```

### Klient: polecenie `info`

Klient dostaje drugie polecenie, `info`, które pobiera `/api/info` i wylicza różnicę między zegarem serwera a własnym. Przy dwóch poleceniach pojedyncze `if (args.rest case ['health'])` przestaje wystarczać, więc `main` zmienia się w większości i pokazujemy go w całości. Zmiany:

- `if-case` zastępuje `switch (args.rest)` z przypadkiem dla każdego polecenia i `default` z komunikatem o użyciu,
- `base` (adres serwera) jest wyliczany przed `switch`, bo potrzebują go oba polecenia,
- komunikat o użyciu jest stałą `_usage` i wymienia oba polecenia: `health|info`,
- `info` korzysta ze stałej `infoPath` z pakietu wspólnego.

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = 'Użycie: taskboard_client [--server URL] health|info';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort');
  final args = parser.parse(arguments);
  final base = Uri.parse(args.option('server')!);

  switch (args.rest) {
    case ['health']:
      final response = await http.get(base.resolve(healthPath));
      final body = jsonDecode(response.body) as Map<String, dynamic>;
      print(
        '${response.statusCode} status=${body['status']} '
        'apiVersion=${body['apiVersion']} (klient: $apiVersion)',
      );
    case ['info']:
      final response = await http.get(base.resolve(infoPath));
      final body = jsonDecode(response.body) as Map<String, dynamic>;
      final serverTime = DateTime.parse(body['serverTime'] as String);
      final skew = DateTime.now().difference(serverTime);
      print(
        '${response.statusCode} apiVersion=${body['apiVersion']} '
        'serverTime=${body['serverTime']} '
        'różnica zegarów=${skew.inMilliseconds} ms',
      );
    default:
      stderr.writeln(_usage);
      exitCode = 64; // EX_USAGE
  }
}
```

Różnica zegarów obejmuje też czas przesłania odpowiedzi, więc to przybliżenie. Na jednym komputerze wynosi kilka milisekund.

### Sprawdzenie

```bash
mkdir -p public && echo '<h1>Tablica zadań</h1>' > public/index.html
PUBLIC_DIR=public dart run taskboard_server:server
```

W drugim terminalu (pomijam stałe nagłówki z poprzednich modułów):

```bash
curl -i localhost:8080/api/info
```

```
HTTP/1.1 200 OK
content-length: 59
content-type: application/json; charset=utf-8
...

{"apiVersion":1,"serverTime":"2026-12-03T16:23:20.307566Z"}
```

```bash
curl -i -X POST localhost:8080/api/info
```

```
HTTP/1.1 405 Method Not Allowed
content-length: 0
content-type: text/plain; charset=utf-8
allow: GET, HEAD
...
```

```bash
curl -i localhost:8080/api/zadania
```

```
HTTP/1.1 404 Not Found
content-length: 51
content-type: application/json; charset=utf-8
...

{"error":"Nie ma takiego zasobu API: /api/zadania"}
```

```bash
curl localhost:8080/
dart run taskboard_client info
```

```
<h1>Tablica zadań</h1>
200 apiVersion=1 serverTime=2026-12-03T16:23:20.601008Z różnica zegarów=10 ms
```

I konfiguracja z nieistniejącym katalogiem:

```bash
PUBLIC_DIR=nie_ma dart run taskboard_server:server; echo $?
```

```
Błędna konfiguracja: PUBLIC_DIR nie istnieje (podano: nie_ma)
78
```

---

## Ściągawka

| Zadanie | W `shelf_router` | Na co uważać |
|---------|------------------|--------------|
| Trasa | `router.get('/tasks', handler)` (także `post`, `put`, `patch`, `delete`, `all`) | Wygrywa **pierwsza** pasująca trasa w kolejności rejestracji. |
| Parametr ścieżki | `'/tasks/<id>'` → `(Request request, String id)` | Wartość **nie jest** dekodowana: `%20` zostaje `%20`. |
| Ograniczenie parametru | `'/tasks/<id\|[0-9]{1,18}>'` | Bez ograniczenia `<id>` pasuje do każdego segmentu, np. `new`. `{1,18}` chroni `int.parse` przed liczbą spoza zakresu `int`. |
| Reszta ścieżki | `'/files/<path\|.*>'` | Bez `.*` parametr obejmuje tylko jeden segment. |
| `HEAD` | rejestrowane automatycznie dla każdego `get` | Odpowiedź bez treści, ten sam status i nagłówki. |
| Ukośnik na końcu | `/tasks` i `/tasks/` to **różne** trasy | `/tasks/` daje `404`. |
| Zła metoda | domyślnie `404 Route not found` | Poprawnie: `405` z nagłówkiem `allow`. |
| Podrouter | `router.mount('/api/', api.call)` | Bez własnego `notFoundHandler` „nie znaleziono” przechodzi do routera nadrzędnego. |
| Pliki statyczne | `createStaticHandler(katalog, defaultDocument: 'index.html')` | Ścieżka katalogu jest względna wobec katalogu **bieżącego**, nie projektu. |

---

## Podsumowanie

- `Router` dopasowuje metodę i ścieżkę. Wygrywa pierwsza pasująca trasa, a `HEAD` działa automatycznie dla każdego `GET`.
- Parametry ograniczaj wyrażeniami (`<id|[0-9]{1,18}>`). Wtedy kolejność rejestracji przestaje mieć znaczenie, a śmieci dostają `404`.
- Parametry ścieżki **nie są dekodowane**. Wartości tekstowe dekoduj przez `Uri.decodeComponent`. Adresy z niepoprawnym UTF-8 `shelf_io` odrzuca sam, z `400`.
- `mount` przesuwa prefiks do `handlerPath`. Podrouter bez własnego `notFoundHandler` przekazuje „nie znaleziono” wyżej, więc API powinno mieć własny.
- `405` z nagłówkiem `allow` daje trasa `all` zarejestrowana po trasach dla metod. Rozszerzenie `methods` robi to za ciebie.
- Katalog plików statycznych przekazuj w konfiguracji, bo ścieżka względna liczy się od katalogu bieżącego.

---

## Ćwiczenia

### Ćwiczenie 1: Która trasa? (Przewidź wynik)

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

Future<void> main() async {
  final router = Router()
    ..get('/zadania/<id>', (Request r, String id) => Response.ok('zadanie $id'))
    ..get('/zadania/nowe', (Request r) => Response.ok('formularz'))
    ..get(
      '/pliki/<sciezka|.*>',
      (Request r, String s) => Response.ok('plik $s'),
    )
    ..get(
      '/etykiety/<nazwa>',
      (Request r, String n) => Response.ok('etykieta $n'),
    );

  for (final path in [
    '/zadania/7',
    '/zadania/nowe',
    '/Zadania/7',
    '/zadania/7/komentarze',
    '/pliki/2026/raport.pdf',
    '/etykiety/pilne%21',
  ]) {
    final response = await router.call(
      Request('GET', Uri.parse('http://localhost$path')),
    );
    print('$path -> ${await response.readAsString()}');
  }
}
```

<details><summary>Odpowiedź</summary>

```
/zadania/7 -> zadanie 7
/zadania/nowe -> zadanie nowe
/Zadania/7 -> Route not found
/zadania/7/komentarze -> Route not found
/pliki/2026/raport.pdf -> plik 2026/raport.pdf
/etykiety/pilne%21 -> etykieta pilne%21
```

1. `/zadania/7` pasuje do pierwszej trasy.
2. `/zadania/nowe` **też** pasuje do pierwszej trasy, bo `<id>` bez ograniczeń przyjmuje dowolny segment. Trasa `formularz` nigdy nie zostanie wybrana. Naprawa: `<id|[0-9]{1,18}>` albo zamiana kolejności.
3. Ścieżki rozróżniają wielkość liter: `/Zadania` to inna ścieżka.
4. `<id>` obejmuje jeden segment, więc `/zadania/7/komentarze` nie pasuje do żadnej trasy.
5. `<sciezka|.*>` obejmuje resztę ścieżki razem z ukośnikami.
6. `%21` (wykrzyknik) nie jest dekodowany: handler dostaje surową wartość.

</details>

### Ćwiczenie 2: Powitanie po imieniu (Znajdź błąd)

```dart nocheck
final router = Router()
  ..get('/witaj/<imie>', (Request request, String imie) {
    return Response.ok(
      'Witaj, $imie!',
      headers: {'content-type': 'text/plain; charset=utf-8'},
    );
  });
```

`curl localhost:8080/witaj/Zofia%20%C5%81uczak` zwraca `Witaj, Zofia%20%C5%81uczak!`. Popraw handler tak, żeby zwracał `Witaj, Zofia Łuczak!`. Co dostanie klient, który wyśle `/witaj/100%`?

<details><summary>Rozwiązanie</summary>

```dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

const _tekst = {'content-type': 'text/plain; charset=utf-8'};

Response witaj(Request request, String imie) {
  return Response.ok('Witaj, ${Uri.decodeComponent(imie)}!\n', headers: _tekst);
}

Future<void> main() async {
  final router = Router()..get('/witaj/<imie>', witaj);

  for (final path in ['/witaj/Zofia%20%C5%81uczak', '/witaj/100%']) {
    final response = await router.call(
      Request('GET', Uri.parse('http://localhost$path')),
    );
    print('${response.statusCode} ${(await response.readAsString()).trim()}');
  }
}
// Oczekiwane wyjście:
// 200 Witaj, Zofia Łuczak!
// 200 Witaj, 100%!
```

`Uri.decodeComponent` zamienia `%20` na spację i `%C5%81` (dwa bajty UTF-8) na `Ł`. `100%` nie jest poprawnym kodowaniem, ale parser adresów zamienia osierocony `%` na `%25`, więc handler dostaje `100%25`, a po zdekodowaniu `100%`. Zgodnie z tabelą z sekcji 2 adres z niepoprawnym UTF-8 (np. `%C5`) w ogóle nie dotarłby do handlera.

Handler jest tu nazwaną funkcją, a nie lambdą, i sam w sobie jest testowalny: `witaj(request, 'Zofia%20%C5%81uczak')` można wywołać bez routera. Zwróć też uwagę na jawny `content-type` z modułu 1.1: bez niego `Łuczak` wysłałby odpowiedź jako `application/octet-stream`.

</details>

### Ćwiczenie 3: Ukośnik na końcu (Zadanie)

Napisz middleware `stripTrailingSlash()`. Żądanie, którego ścieżka kończy się `/` (z wyjątkiem samego `/`), ma dostać odpowiedź `308 Permanent Redirect` z nagłówkiem `location` wskazującym tę samą ścieżkę bez końcowego ukośnika, z zachowanym zapytaniem (`?…`). Pozostałe żądania przechodzą bez zmian.

Dlaczego `308`, a nie `301`? Sprawdź middleware bez sieci dla `GET /api/info/`, `POST /api/tasks/?draft=1`, `GET /api/info` i `GET /`.

<details><summary>Rozwiązanie</summary>

```dart
import 'package:shelf/shelf.dart';

Middleware stripTrailingSlash() {
  return (Handler inner) {
    return (Request request) {
      final path = request.requestedUri.path;
      if (path.length > 1 && path.endsWith('/')) {
        final query = request.requestedUri.query;
        final location = path.substring(0, path.length - 1);
        return Response(
          308,
          headers: {'location': query.isEmpty ? location : '$location?$query'},
        );
      }
      return inner(request);
    };
  };
}

Future<void> main() async {
  final handler = const Pipeline()
      .addMiddleware(stripTrailingSlash())
      .addHandler((request) => Response.ok('ok'));

  for (final (method, path) in [
    ('GET', '/api/info/'),
    ('POST', '/api/tasks/?draft=1'),
    ('GET', '/api/info'),
    ('GET', '/'),
  ]) {
    final response = await handler(
      Request(method, Uri.parse('http://localhost$path')),
    );
    final location = response.headers['location'] ?? '-';
    print('$method $path -> ${response.statusCode} location=$location');
  }
}
// Oczekiwane wyjście:
// GET /api/info/ -> 308 location=/api/info
// POST /api/tasks/?draft=1 -> 308 location=/api/tasks?draft=1
// GET /api/info -> 200 location=-
// GET / -> 200 location=-
```

`308` gwarantuje, że klient powtórzy żądanie **z tą samą metodą i treścią**. Przy `301` i `302` przeglądarki i wiele bibliotek zamieniają `POST` na `GET` i gubią treść, więc przekierowany `POST /api/tasks/` po cichu stałby się `GET /api/tasks`. `location` jest ścieżką względną: klient zastosuje ją do adresu, pod który wysłał żądanie.

Middleware korzysta z `requestedUri`, a nie z `url`, bo przekierowanie musi wskazywać pełną ścieżkę widzianą przez klienta, niezależnie od tego, gdzie middleware jest zamontowany. W tablicy zadań go nie używamy: klienci API budują adresy z kodu (stałe w `taskboard_shared`), więc ukośnik na końcu to błąd w kliencie, który lepiej wykryć przez `404` niż ukryć przekierowaniem.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Pipeline i middleware](02-pipeline-middleware.md) · **Następny moduł:** [Projektowanie REST API](../02-rest/01-projektowanie-rest.md) · [Spis treści](../README.md)
