---
id: "7.1"
title: "Testy handlerów i repozytoriów"
difficulty: "intermediate"
section: "07-testing"
prerequisites:
  - "Powiadomienia poza aplikacją"
---

# 7.1 Testy handlerów i repozytoriów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Powiadomienia poza aplikacją](../06-apps/04-powiadomienia.md)
- **Cele nauki:**
  1. Uporządkować testy projektu według poziomów: funkcje, handlery bez sieci, kontrakty, serwer na porcie
  2. Dobierać dublery (atrapy, zaślepki) i wiedzieć, dlaczego w tym projekcie wystarczają ręcznie pisane klasy
  3. Testować kod zależny od czasu bez czekania: wstrzykiwany zegar i `fake_async`
  4. Mierzyć pokrycie kodu testami i używać go do szukania luk, a nie jako celu samego w sobie
  5. Sprawdzać, że testy nie zależą od kolejności wykonania

---

## 1. Co już mamy

Od modułu 0.3 każdy moduł dokładał testy, a serwer ma ich ponad 200. Zanim dopiszemy kolejne, warto je uporządkować, bo testy różnią się kosztem i tym, co sprawdzają:

| Poziom | Przykłady w projekcie | Czas | Co wyłapuje |
|--------|-----------------------|------|-------------|
| Funkcje i modele (bez I/O) | `app_version_test`, `webhook_signature_test`, `validation_test`, `messages_test` | mikrosekundy | błędy logiki, przypadki brzegowe |
| Handler bez sieci | `api_test`, `errors_test`, `authorization_test`, `app_version_test`, `client_test` | milisekundy | routing, middleware, statusy, JSON, uprawnienia |
| Kontrakt i baza | `repository_contract_test`, `migrations_test`, `transactions_test`, `sync_test` | milisekundy | SQL, migracje, transakcje |
| Serwer na porcie `0` | `hub_test`, `sse_test`, `tls_test`, `idempotency_test` (chaos) | dziesiątki ms | WebSocket, strumienie, TLS, zerwane połączenia |
| Proces i scenariusze | moduł 7.2 | sekundy | konfiguracja, start, współpraca wszystkiego |

To tzw. piramida testów: dużo tanich testów na dole, mniej drogich na górze. Shelf bardzo w tym pomaga, bo handler to zwykła funkcja `Request → Response`. Większość zachowania API (routing, middleware, błędy, uprawnienia) sprawdzamy bez otwierania portu, a do sieci schodzimy tylko tam, gdzie bez niej się nie da: WebSocket, przejęcie połączenia, TLS.

### Handler bez sieci

Wzorzec z sekcji 1, użyty od tamtej pory dziesiątki razy:

```dart nocheck
final handler = testHandler(db: db);
final response = await handler(
  Request('GET', Uri.parse('http://localhost/api/projects'),
      headers: {'authorization': 'Bearer $token'}),
);
expect(response.statusCode, 200);
```

`testHandler` (w `helpers.dart`) buduje **ten sam** `buildHandler` co serwer: z prawdziwym routingiem, middleware i bazą SQLite w pamięci. Różnią się tylko zależności, które w testach nie mają sensu: poczta trafia do `MemoryMailer`, a hasła haszuje `PasswordHasher(Argon2Params.forTests)` z niskimi parametrami, żeby test nie czekał 100 ms na każde logowanie. `clientFor` z `client_test.dart` idzie krok dalej: podłącza klienta `TaskboardApi` z pakietu `shared` bezpośrednio do handlera przez `MockClient`. Testujemy wtedy klienta i serwer razem, wciąż bez sieci.

### Kontrakt repozytorium

`repository_contract_test.dart` (moduł 3.3) uruchamia ten sam zestaw scenariuszy dla każdej implementacji `TaskboardRepository`, zapisanej w mapie `implementations`. Dziś jest w niej tylko SQLite. Gdy dojdzie np. PostgreSQL (moduł 10.1), wystarczy dopisać jedną pozycję, a wszystkie scenariusze sprawdzą, czy nowa implementacja zachowuje się tak samo. To ważniejsze niż mogłoby się wydawać: najtrudniejsze błędy przy zmianie bazy to subtelne różnice (kolejność wyników, porównania tekstu, obsługa `NULL`), a nie składnia.

### Co zbudujemy

Ten moduł nie zmienia kodu w katalogach `lib/`: dochodzą tylko testy, jedno narzędzie i zależności deweloperskie. Moduł porządkuje to, co już jest, i zapełnia luki, które wskażą pomiary:

1. **Dublery** (sekcja 2): przegląd zastępników zależności, których projekt już używa, i powód, dla którego obywa się bez biblioteki mocków.
2. **Czas** (sekcja 3): test ponownego łączenia `LiveWatcher` z `fake_async` i gniazdem w pamięci. Minuty prób łączenia trwają w nim milisekundy.
3. **Pokrycie** (sekcja 4): krótkie narzędzie `tool/coverage_summary.dart`, pomiar i trzy nowe testy w miejscach, które pomiar wskazał jako ważne i niepokryte.
4. **Kolejność** (sekcja 5): uruchomienie testów w losowej kolejności.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Dublery

Dubler (*test double*) zastępuje w teście prawdziwą zależność. Rodzaje, w kolejności od najprostszych:

| Rodzaj | Co robi | W projekcie |
|--------|---------|-------------|
| Zaślepka (*stub*) | zwraca z góry ustalone odpowiedzi | `MockClient((_) async => http.Response('', 401))`, `ScriptedRandom` |
| Atrapa (*fake*) | działa naprawdę, ale prościej | SQLite w pamięci, `MemoryMailer`, `MemoryTokenStore`, `FakeSocket` |
| Szpieg (*spy*) | zapamiętuje wywołania do sprawdzenia | `FakeNotifier.sent`, `MemoryMailer.sent`, `FakeSocket.sent` |
| Atrapa z usterką | działa, dopóki test nie każe jej zawieść | `FlakyClient.offline`, `FakeNotifier.failing`, middleware `chaos` |
| Mock z oczekiwaniami | z góry wie, jakie wywołania mają nastąpić | brak |

W projekcie nie ma biblioteki do mocków (`mockito`, `mocktail`), i to celowo. Interfejsy są małe (`Mailer`, `Notifier`, `TokenStore`, `http.Client`), więc ręczna klasa ma kilka linii i jest czytelna. Testy sprawdzają **stan** („czy powiadomienie dotarło do Ali”), a nie **przebieg** („czy `send` wywołano dokładnie raz z takim argumentem”). Testy przebiegu psują się przy każdej zmianie implementacji, nawet gdy zachowanie zostaje to samo. Biblioteki mocków przydają się przy dużych interfejsach z cudzych pakietów, których nie chce się implementować w całości.

Najlepszy dubler to często **prawdziwa implementacja w lżejszej konfiguracji**: SQLite `:memory:` zamiast pliku, serwer na porcie `0` zamiast ustalonego, `PasswordHasher` z niskimi parametrami. Testujemy wtedy prawdziwy kod, a nie nasze wyobrażenie o nim.

## 3. Czas

Kod zależny od czasu (wygasanie tokenów, ponawianie, limity, opóźnienia) testujemy na dwa sposoby.

**Wstrzykiwany zegar.** Klasa przyjmuje funkcję `now` zamiast wołać `DateTime.now()`. Tak działają `SqliteRepository`, `EventLog`, `NotificationOutbox` i `idempotency`. Test przesuwa czas zmienną:

```dart nocheck
var now = DateTime.utc(2026, 12, 3, 12);
final outbox = NotificationOutbox(db, now: () => now);
// ...
now = now.add(const Duration(seconds: 2)); // „minęły 2 sekundy”
```

**`fake_async`.** Gdy kod używa `Timer`, `Future.delayed` czy `Stream.periodic`, wstrzyknięcie zegara nie wystarczy. Pakiet `fake_async` uruchamia kod w strefie (*zone*) z wirtualnym czasem: `time.elapse(Duration(minutes: 3))` od razu wykonuje wszystkie timery z tych trzech minut, w kolejności. Do tego `clock.now()` z pakietu `clock` zwraca wewnątrz czas wirtualny.

Oba pakiety dostają `fake_async` w `dev_dependencies`. Pakiet `shared` dodatkowo `stream_channel`, z którego korzysta gniazdo w pamięci w teście poniżej, a serwer `coverage`, potrzebny w sekcji 4:

```yaml
# Plik: packages/taskboard_shared/pubspec.yaml
name: taskboard_shared
description: Kod wspólny dla serwera i klientów tablicy zadań.
version: 0.1.0
publish_to: none
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  crypto: ^3.0.8
  http: ^1.6.0
  web_socket_channel: ^3.0.3

dev_dependencies:
  fake_async: ^1.3.3
  stream_channel: ^2.1.4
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
  shelf_web_socket: ^3.0.0
  sqlite3: ^3.9.2
  taskboard_shared: ^0.1.0
  web_socket_channel: ^3.0.3

dev_dependencies:
  coverage: ^1.16.2
  fake_async: ^1.3.3
  hotreloader: ^4.4.0
  taskboard_idp: ^0.1.0
  test: ^1.25.6
```

Pierwszy przykład to `LiveWatcher` z modułu 5.4. Prawdziwy test ponownego łączenia czekałby kilka minut na rosnące przerwy. Z `fake_async` i gniazdem w pamięci (`FakeSocket`) trwa milisekundy.

Plik testu składa się z trzech części:

- **`FakeSocket`**: implementacja `WebSocketChannel` w pamięci. Metody `serverSends` i `serverCloses` grają rolę serwera, a lista `sent` zapamiętuje, co wysłał klient,
- **funkcja `watcher()`**: tworzy `LiveWatcher` z klientem API, którego HTTP zastępuje `MockClient`, i z parametrem `connect`, który zamiast łączyć się z siecią zwraca nowy `FakeSocket`. Domyślnie „serwer leży”: każde gniazdo od razu się zamyka,
- **pięć testów**: rosnące przerwy między próbami, zerowanie licznika po udanym połączeniu oraz zachowanie przy kodach zamknięcia `4426` (za stara aplikacja) i `4401` (nieważna sesja, a osobno brak sieci przy odświeżaniu tokenu: obserwacja ma trwać dalej).

Sedno wygląda tak. Test słucha zdarzeń `LiveDisconnected`, przewija trzy minuty wirtualnego czasu i sprawdza, że każda przerwa mieści się w połowie lub całości wartości bazowej, która podwaja się od 500 ms do limitu 30 s:

```dart nocheck
test('przerwy rosną dwukrotnie, z rozrzutem, do 30 s', () {
  fakeAsync((time) {
    final delays = <Duration>[];
    watcher().updates.listen((update) {
      if (update case LiveDisconnected(:final retryIn)) delays.add(retryIn);
    });
    time.elapse(const Duration(minutes: 3)); // wirtualne 3 minuty
    expect(delays.length, greaterThan(8));
    // ...
  });
});
```

`time.elapse` wykonuje po kolei wszystkie timery obserwatora z tych trzech minut, łącznie z kolejnymi „połączeniami” do `FakeSocket`. Test kończy się, zanim upłynie choćby sekunda prawdziwego czasu.

<details><summary>Pełny plik: <code>packages/taskboard_shared/test/live_watcher_test.dart</code> (178 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/test/live_watcher_test.dart
import 'dart:async';
import 'dart:convert';

import 'package:fake_async/fake_async.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:stream_channel/stream_channel.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Gniazdo WebSocket w pamięci: test decyduje, co „przysyła serwer”
/// i kiedy połączenie się zamyka.
class FakeSocket with StreamChannelMixin<dynamic> implements WebSocketChannel {
  final _incoming = StreamController<dynamic>();
  final sent = <ClientMessage>[];
  late final _FakeSink _sink = _FakeSink(this);

  @override
  int? closeCode;
  @override
  String? closeReason;

  void serverSends(ServerMessage message) =>
      _incoming.add(jsonEncode(message.toJson()));

  void serverCloses([int? code]) {
    closeCode = code;
    unawaited(_incoming.close());
  }

  @override
  Stream<dynamic> get stream => _incoming.stream;
  @override
  WebSocketSink get sink => _sink;
  @override
  Future<void> get ready => Future.value();
  @override
  String? get protocol => null;
}

class _FakeSink implements WebSocketSink {
  final FakeSocket socket;
  _FakeSink(this.socket);

  @override
  void add(Object? data) => socket.sent.add(
    ClientMessage.fromJson(jsonDecode(data as String) as Map<String, Object?>),
  );
  @override
  Future<void> close([int? code, String? reason]) async =>
      socket.serverCloses(code);
  @override
  void addError(Object error, [StackTrace? stack]) {}
  @override
  Future<void> addStream(Stream<dynamic> stream) => stream.forEach(add);
  @override
  Future<void> get done => Future.value();
}

void main() {
  late List<FakeSocket> sockets;
  late void Function(FakeSocket) onConnect;

  LiveWatcher watcher({http.Client? client}) {
    final api = TaskboardApi(
      Uri.parse('http://localhost'),
      client: client ?? MockClient((_) async => http.Response('', 401)),
    );
    unawaited(
      api.tokens.write(
        const TokenPair(accessToken: 'a', refreshToken: 'r', expiresIn: 900),
      ),
    );
    return LiveWatcher(
      api,
      1,
      connect: (uri) {
        final socket = FakeSocket();
        sockets.add(socket);
        scheduleMicrotask(() => onConnect(socket));
        return socket;
      },
    );
  }

  setUp(() {
    sockets = [];
    onConnect = (socket) => socket.serverCloses(); // serwer leży
  });

  test('przerwy rosną dwukrotnie, z rozrzutem, do 30 s', () {
    fakeAsync((time) {
      final delays = <Duration>[];
      watcher().updates.listen((update) {
        if (update case LiveDisconnected(:final retryIn)) delays.add(retryIn);
      });
      time.elapse(const Duration(minutes: 3)); // wirtualne 3 minuty
      expect(delays.length, greaterThan(8));
      for (final (i, delay) in delays.indexed) {
        final base = Duration(milliseconds: 500) * (1 << i);
        final cap = base > const Duration(seconds: 30)
            ? const Duration(seconds: 30)
            : base;
        expect(
          delay.inMicroseconds,
          inInclusiveRange(cap.inMicroseconds ~/ 2, cap.inMicroseconds),
          reason: 'próba $i',
        );
      }
      // Po każdej nieudanej próbie przerwa; ostatnia jeszcze trwa.
      expect(sockets.length, delays.length);
    });
  });

  test('udane połączenie zeruje licznik prób', () {
    fakeAsync((time) {
      final delays = <Duration>[];
      watcher().updates.listen((update) {
        if (update case LiveDisconnected(:final retryIn)) delays.add(retryIn);
      });
      time.elapse(const Duration(seconds: 20)); // kilka nieudanych prób
      onConnect = (socket) {
        socket
          ..serverSends(const Welcome(liveProtocolVersion))
          ..serverSends(const Authenticated(1))
          ..serverSends(const Subscribed(1, lastSeq: 0))
          ..serverCloses(1000);
      };
      final before = delays.length;
      time.elapse(const Duration(seconds: 40));
      // Po udanej subskrypcji pierwsza przerwa znów ma 250–500 ms.
      expect(
        delays[before],
        lessThanOrEqualTo(const Duration(milliseconds: 500)),
      );
    });
  });

  test('4426: koniec obserwacji z prośbą o aktualizację', () {
    fakeAsync((time) {
      onConnect = (socket) {
        socket.serverSends(const Welcome(liveProtocolVersion));
        socket.serverCloses(4426);
      };
      final updates = <LiveUpdate>[];
      watcher().updates.listen(updates.add);
      time.elapse(const Duration(minutes: 1));
      expect(updates, [isA<LiveUpgradeRequired>()]);
      expect(sockets, hasLength(1)); // bez ponownych prób
    });
  });

  test('4401 i nieudane odświeżenie: koniec sesji', () {
    fakeAsync((time) {
      onConnect = (socket) => socket.serverCloses(4401);
      final updates = <LiveUpdate>[];
      watcher().updates.listen(updates.add);
      time.elapse(const Duration(minutes: 1));
      expect(updates, [isA<LiveSessionEnded>()]);
    });
  });

  test('4401 i brak sieci przy odświeżaniu: obserwacja trwa dalej', () {
    fakeAsync((time) {
      onConnect = (socket) => socket.serverCloses(4401);
      final updates = <LiveUpdate>[];
      watcher(
        client: MockClient((_) => throw http.ClientException('brak sieci')),
      ).updates.listen(updates.add);
      time.elapse(const Duration(seconds: 5));
      expect(updates, isNotEmpty);
      expect(updates, everyElement(isA<LiveDisconnected>()));
      expect(sockets.length, greaterThan(1));
    });
  });
}
```

</details>

`FakeSocket` implementuje `WebSocketChannel` w pamięci: test decyduje, co „przysyła serwer” i kiedy zamyka połączenie. Do `LiveWatcher` trafia przez parametr `connect`, dodany w module 5.4 właśnie z myślą o tym. Test „udane połączenie zeruje licznik prób” sprawdza zachowanie, którego nie sprawdzał żaden wcześniejszy test. Po usunięciu linii `attempt = 0` z obserwatora:

```
00:00 +1 -1: udane połączenie zeruje licznik prób [E]
```

> **Pułapka:** `fake_async` przyspiesza tylko timery i mikrozadania. Prawdziwe wejście/wyjście (gniazda, pliki, procesy) nadal trwa w czasie rzeczywistym, a jego wyniki nie przyjdą, dopóki test „przewija” wirtualny czas. Dlatego testy z `fake_async` używają dublerów w pamięci (`FakeSocket`, `MockClient`), a nie prawdziwego serwera.

```
00:00 +35: All tests passed!
```

## 4. Pokrycie kodu

Pokrycie (*coverage*) mówi, które linie kodu wykonały się podczas testów. Pakiet `coverage` uruchamia testy z włączonym zbieraniem danych i zapisuje wynik w formacie LCOV:

```bash
cd packages/taskboard_server
dart run coverage:test_with_coverage   # → coverage/lcov.info
```

Do przeglądania LCOV są narzędzia graficzne (`genhtml`, rozszerzenia edytorów), ale wystarczy kilkadziesiąt linii Dartu, które wypiszą pliki od najsłabiej pokrytych:

```dart nocheck
// Plik: packages/taskboard_server/tool/coverage_summary.dart
import 'dart:io';

/// Podsumowanie `coverage/lcov.info`: pokrycie linii w każdym pliku
/// `lib/`, od najsłabiej pokrytych. Z nazwą pliku jako argumentem
/// wypisuje numery niepokrytych linii tego pliku.
///
///   dart run coverage:test_with_coverage
///   dart run tool/coverage_summary.dart [lib/src/http/chaos.dart]
void main(List<String> args) {
  final lcov = File('coverage/lcov.info');
  if (!lcov.existsSync()) {
    stderr.writeln(
      'Brak coverage/lcov.info: dart run coverage:test_with_coverage',
    );
    exitCode = 1;
    return;
  }
  final root = '${Directory.current.path}/';
  final files = <String, Map<int, int>>{}; // plik → linia → liczba wykonań
  Map<int, int>? current;
  for (final line in lcov.readAsLinesSync()) {
    if (line.startsWith('SF:')) {
      current = files[line.substring(3).replaceFirst(root, '')] = {};
    } else if (line.startsWith('DA:')) {
      final [number, hits] = line
          .substring(3)
          .split(',')
          .map(int.parse)
          .toList();
      current![number] = hits;
    }
  }

  if (args case [final path]) {
    final lines = files[path];
    if (lines == null) {
      stderr.writeln('Brak danych dla $path');
      exitCode = 1;
      return;
    }
    final missed = [
      for (final MapEntry(:key, :value) in lines.entries)
        if (value == 0) key,
    ];
    print('Niepokryte linie $path: ${missed.join(', ')}');
    return;
  }

  final rows = [
    for (final MapEntry(key: path, value: lines) in files.entries)
      (path, lines.values.where((hits) => hits > 0).length, lines.length),
  ]..sort((a, b) => (a.$2 / a.$3).compareTo(b.$2 / b.$3));
  var covered = 0, total = 0;
  for (final (path, hit, all) in rows) {
    covered += hit;
    total += all;
    print(
      '${(100 * hit / all).toStringAsFixed(1).padLeft(6)}%  ${'$hit/$all'.padLeft(9)}  $path',
    );
  }
  print(
    '${(100 * covered / total).toStringAsFixed(1).padLeft(6)}%  ${'$covered/$total'.padLeft(9)}  razem',
  );
}
```

Katalog z wynikami nie trafia do repozytorium:

```
# Plik: .gitignore
.dart_tool/
.env
certs/
data/
*.db
*.db-*
coverage/
```

Pierwszy pomiar (fragment):

```
$ dart run tool/coverage_summary.dart
   0.0%        0/8  lib/src/auth/oidc_setup.dart
   0.0%       0/10  lib/src/auth/secret.dart
  12.5%        1/8  lib/src/auth/mailer.dart
  38.1%       8/21  lib/src/http/chaos.dart
  74.4%      32/43  lib/src/config.dart
  76.2%      16/21  lib/src/notify/notifier.dart
  ...
  94.1%  1572/1671  razem
$ dart run tool/coverage_summary.dart lib/src/http/chaos.dart
Niepokryte linie lib/src/http/chaos.dart: 20, 24, 27, 42, 43, 44, 45, 46, 47, 49, 50, 51, 52
```

Jak czytać taką listę? Nie chodzi o to, żeby wszędzie było 100%, tylko żeby **świadomie** zdecydować, czego nie testujemy:

- **`secret.dart`, 0%:** sekret podpisujący tokeny. Gdyby po restarcie serwera był losowany od nowa, wszyscy zostaliby wylogowani; gdyby plik był czytelny dla innych użytkowników systemu, każdy z nich mógłby podrabiać tokeny. Ważny kod bez testu: **piszemy test**.
- **`chaos.dart`, 38%:** odczyt zmiennej `CHAOS`, `503` i opóźnienie bez testu. To narzędzie deweloperskie, ale błąd w nim zmyliłby przy ćwiczeniach: **piszemy test**, przy okazji pokazując `fake_async` na `Future.delayed`.
- **`config.dart`:** nowe zmienne z modułów 6.1 i 6.4 bez testów błędnych wartości: **dopisujemy przypadki**.
- **`oidc_setup.dart`, `mailer.dart` (`FileMailer`):** cienkie połączenie konfiguracji z klasami, które mają własne testy, sprawdzane ręcznie w modułach 4.2 i 4.4. Test wymagałby uruchomienia dostawcy tożsamości albo czytania plików poczty: **świadomie pomijamy**. W module 7.2 wykona je test uruchamiający serwer jako osobny proces, choć pokrycie z procesu potomnego nie trafia do tego raportu.

### Trzy nowe testy

Test sekretu sprawdza trzy obietnice `loadOrCreateSecret`: sekret ze zmiennej środowiskowej ma pierwszeństwo, a za krótki jest błędem; bez zmiennej sekret powstaje raz w pliku i ten sam wraca przy „restarcie”; plik może czytać tylko właściciel (`rw-------`). Ostatni test pomija Windows, który nie ma uprawnień w tym stylu:

```dart nocheck
// Plik: packages/taskboard_server/test/secret_test.dart
import 'dart:convert';
import 'dart:io';

import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

void main() {
  late String path;

  setUp(() {
    final dir = Directory.systemTemp.createTempSync('taskboard_secret');
    addTearDown(() => dir.deleteSync(recursive: true));
    path = '${dir.path}/token.secret';
  });

  test('ze zmiennej środowiskowej; za krótki: błąd', () {
    final secret = 'x' * 32;
    expect(loadOrCreateSecret(secret, path), utf8.encode(secret));
    expect(() => loadOrCreateSecret('krótki', path), throwsFormatException);
    expect(File(path).existsSync(), isFalse); // plik niepotrzebny
  });

  test('bez zmiennej: plik tworzony raz i czytany przy kolejnym starcie', () {
    final first = loadOrCreateSecret(null, path);
    expect(first, hasLength(32));
    expect(loadOrCreateSecret(null, path), first); // „restart serwera”
  });

  test('plik z sekretem czyta tylko właściciel', () {
    loadOrCreateSecret(null, path);
    expect(File(path).statSync().modeString(), 'rw-------');
  }, testOn: '!windows');
}
```

Test middleware `chaos` z modułu 6.3 sprawdza odczyt zmiennej `CHAOS`, odpowiedź `503` z `retry-after` (bez wykonania handlera) i opóźnienie. Opóźnienie mierzymy w czasie wirtualnym: `ScriptedRandom` z testów idempotencji zwraca z góry ustaloną „losową” wartość 0,5, więc wiemy, że odpowiedź przyjdzie po 10 z 20 sekund. Klasa `_NoRandom` na końcu pliku wywraca test przy każdym użyciu, czyli sprawdza, że bez ustawień middleware niczego nie losuje:

```dart nocheck
// Plik: packages/taskboard_server/test/chaos_test.dart
import 'dart:math';

import 'package:fake_async/fake_async.dart';
import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/http/chaos.dart';
import 'package:test/test.dart';

import 'idempotency_test.dart' show ScriptedRandom;

void main() {
  Response ok(Request request) => Response.ok('ok');
  final request = Request('GET', Uri.parse('http://localhost/'));

  test(
    'CHAOS: pusta zmienna wyłącza, „fail” zwraca 503 przed wykonaniem',
    () async {
      expect(chaosFromEnvironment(null), isNull);
      expect(chaosFromEnvironment(''), isNull);
      var executed = false;
      final handler = chaosFromEnvironment('fail=1')!((request) {
        executed = true;
        return ok(request);
      });
      final response = await handler(request);
      expect(
        (response.statusCode, response.headers['retry-after']),
        (503, '1'),
      );
      expect(executed, isFalse);
    },
  );

  test('opóźnienie w wirtualnym czasie: 10 s bez czekania', () {
    fakeAsync((time) {
      Response? response;
      final handler = chaos(
        maxDelay: const Duration(seconds: 20),
        random: ScriptedRandom([0.5]), // połowa maksimum
      )(ok);
      Future.value(handler(request)).then((r) => response = r);

      time.elapse(const Duration(seconds: 9));
      expect(response, isNull);
      time.elapse(const Duration(seconds: 1));
      expect(response?.statusCode, 200);
    });
  });

  test('bez ustawień chaos niczego nie losuje', () async {
    final handler = chaos(random: _NoRandom())(ok);
    expect((await handler(request)).statusCode, 200);
  });
}

/// Losowanie, które wywraca test, jeśli ktoś z niego skorzysta.
class _NoRandom implements Random {
  @override
  dynamic noSuchMethod(Invocation invocation) =>
      fail('Nie powinno być losowania');
}
```

Test konfiguracji (moduł 3.3) dostaje przypadek dla zmiennych dodanych w modułach 6.1 i 6.4: poprawne wartości i po jednej błędnej dla każdej zmiennej. Parametr `reason` w `expect` podpisuje, która z map zawiodła:

Plik `packages/taskboard_server/test/config_test.dart`:

```diff
 import 'package:taskboard_server/taskboard_server.dart';
+import 'package:taskboard_shared/taskboard_shared.dart';
 import 'package:test/test.dart';
@@ main() @@
       ':memory:',
     );
   });
+
+  test('MIN_APP_VERSION i WEBHOOKS_ALLOW_LOCALHOST', () {
+    final config = ServerConfig.fromEnvironment({
+      'MIN_APP_VERSION': '1.2.0',
+      'WEBHOOKS_ALLOW_LOCALHOST': 'true',
+    });
+    expect(config.minAppVersion, const AppVersion(1, 2, 0));
+    expect(config.allowLocalhostWebhooks, isTrue);
+    expect(ServerConfig.fromEnvironment({}).allowLocalhostWebhooks, isFalse);
+    for (final bad in [
+      {'MIN_APP_VERSION': 'najnowsza'},
+      {'WEBHOOKS_ALLOW_LOCALHOST': 'tak'},
+    ]) {
+      expect(
+        () => ServerConfig.fromEnvironment(bad),
+        throwsFormatException,
+        reason: '$bad',
+      );
+    }
+  });
 }
```

Import `taskboard_shared` jest potrzebny dla `AppVersion`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/config_test.dart</code> (62 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/config_test.dart
import 'dart:io';

import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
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

  test('baza domyślnie w DATA_DIR', () {
    expect(ServerConfig.fromEnvironment({}).databasePath, 'data/taskboard.db');
    expect(
      ServerConfig.fromEnvironment({'DATA_DIR': '/srv/tb'}).databasePath,
      '/srv/tb/taskboard.db',
    );
    expect(
      ServerConfig.fromEnvironment({'DATABASE': ':memory:'}).databasePath,
      ':memory:',
    );
  });

  test('MIN_APP_VERSION i WEBHOOKS_ALLOW_LOCALHOST', () {
    final config = ServerConfig.fromEnvironment({
      'MIN_APP_VERSION': '1.2.0',
      'WEBHOOKS_ALLOW_LOCALHOST': 'true',
    });
    expect(config.minAppVersion, const AppVersion(1, 2, 0));
    expect(config.allowLocalhostWebhooks, isTrue);
    expect(ServerConfig.fromEnvironment({}).allowLocalhostWebhooks, isFalse);
    for (final bad in [
      {'MIN_APP_VERSION': 'najnowsza'},
      {'WEBHOOKS_ALLOW_LOCALHOST': 'tak'},
    ]) {
      expect(
        () => ServerConfig.fromEnvironment(bad),
        throwsFormatException,
        reason: '$bad',
      );
    }
  });
}
```

</details>

Drugi pomiar:

```
$ dart run tool/coverage_summary.dart
   0.0%        0/8  lib/src/auth/oidc_setup.dart
  12.5%        1/8  lib/src/auth/mailer.dart
  76.2%      16/21  lib/src/notify/notifier.dart
  80.8%      21/26  lib/src/http/rate_limit.dart
  83.7%      36/43  lib/src/config.dart
  ...
  95.7%  1599/1671  razem
```

> **Pułapka:** pokrycie mówi, że linia się **wykonała**, a nie że jej wynik został **sprawdzony**. Test, który wywołuje handler i nie ma żadnego `expect`, daje wysokie pokrycie i zero pewności. Dlatego w tym samouczku przy ważnych testach sprawdzamy kontrfaktycznie, czy test zawodzi po wprowadzeniu błędu. Ta technika, zautomatyzowana, nazywa się testowaniem mutacyjnym.

## 5. Testy niezależne od kolejności

`dart test` uruchamia testy z jednego pliku po kolei, w kolejności zapisu. Test, który po cichu korzysta ze stanu zostawionego przez poprzedni (wspólna zmienna, plik, rekord w bazie), działa, dopóki ktoś nie uruchomi go osobno (`-N`) albo nie zmieni kolejności. Pakiet `test` potrafi ją losować:

```
$ dart test --test-randomize-ordering-seed=random
Shuffling test order with --test-randomize-ordering-seed=2323450473
00:00 +35: All tests passed!
```

Gdy coś zawiedzie, ziarno z pierwszej linii pozwala odtworzyć tę samą kolejność. Testy serwera przechodzą z ziarnami 1, 2 i 3. Pomaga w tym konsekwentne `setUp`: każdy test dostaje świeżą bazę w pamięci, nowe katalogi tymczasowe (sprzątane przez `addTearDown`) i serwer na porcie `0`.

Inne przydatne opcje:

| Polecenie | Co robi |
|-----------|---------|
| `dart test test/sync_test.dart` | jeden plik |
| `dart test -N 'konflikt'` | testy, których nazwa zawiera tekst |
| `dart test -x tls` | bez testów z tagiem `tls` (`dart_test.yaml`) |
| `dart test -r expanded` | nazwa każdego testu w osobnej linii |
| `dart test -j 1` | pliki po kolei, zamiast równolegle |

> **Pułapka:** pliki testów działają **równolegle**, każdy w osobnym izolacie. Wspólne mogą być tylko zasoby spoza procesu: stały port, wspólny plik, zmienne środowiskowe ustawiane przez test w procesach potomnych. Stąd port `0` i katalogi z `createTempSync` wszędzie tam, gdzie test sięga poza pamięć.

```
00:06 +215: All tests passed!
```

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Logika bez I/O | zwykłe testy funkcji (`AppVersion`, podpisy, walidacja) | Najtańsze i najszybsze: pisz ich najwięcej. |
| Handler | `Request` → `Response` bez sieci; `clientFor` dla klienta z `shared` | Middleware działa tak samo jak na serwerze. |
| Baza | SQLite `:memory:` z migracjami na każdy test | Każdy test dostaje świeżą bazę. |
| Kontrakt repozytorium | jeden zestaw scenariuszy dla każdej implementacji | Nowa implementacja = jedna linia w mapie. |
| Dublery | ręczne klasy: `MemoryMailer`, `FakeNotifier`, `FlakyClient`, `FakeSocket` | Atrapa z zachowaniem jest czytelniejsza niż „mock” z oczekiwaniami. |
| Czas | parametr `now` albo `fake_async` | `sleep` w teście to test wolny i niestabilny. |
| Pokrycie | `dart run coverage:test_with_coverage` + podsumowanie | 100% pokrycia nie oznacza braku błędów. |
| Kolejność | `--test-randomize-ordering-seed=random` | Testy zależne od kolejności psują się „losowo”. |

---

## Podsumowanie

- Testy układają się w piramidę: dużo testów funkcji i handlerów bez sieci, mniej testów z portem, najmniej scenariuszy całości.
- Handler shelf to funkcja, więc większość API sprawdzamy bez sieci, na tym samym `buildHandler` co serwer.
- Ręczne dublery z małymi interfejsami są czytelniejsze niż biblioteki mocków; testujemy stan, nie przebieg.
- Czas kontrolujemy wstrzykiwanym zegarem albo `fake_async`, nigdy przez `sleep`.
- Pokrycie wskazuje luki, a decyzja, czy je zapełnić, należy do nas. Wysokie pokrycie bez sprawdzeń niczego nie gwarantuje.
- Losowa kolejność testów wykrywa ukryte zależności między nimi.

---

## Ćwiczenia

### Ćwiczenie 1: Wirtualny czas (Przewidź wynik)

```dart nocheck
fakeAsync((time) {
  final log = <String>[];
  Timer(const Duration(seconds: 5), () => log.add('timer 5 s'));
  Future.delayed(const Duration(seconds: 2), () => log.add('delayed 2 s'));
  scheduleMicrotask(() => log.add('mikrozadanie'));
  log.add('start');
  time.elapse(const Duration(seconds: 3));
  log.add('po 3 s');
  time.elapse(const Duration(seconds: 3));
  print(log);
});
```

Co wypisze program?

<details><summary>Odpowiedź</summary>

```
[start, mikrozadanie, delayed 2 s, po 3 s, timer 5 s]
```

`start` dodaje się synchronicznie. `elapse` najpierw wykonuje oczekujące mikrozadania, potem po kolei timery, których czas minął w ciągu 3 s (tylko `delayed 2 s`). `po 3 s` to znowu kod synchroniczny, a drugie `elapse` wykonuje timer 5 s. Całość trwa milisekundy.

</details>

### Ćwiczenie 2: Test, który czasem nie przechodzi (Znajdź błąd)

```dart nocheck
final db = testDatabase();
var server;

void main() {
  setUpAll(() async {
    server = await shelf_io.serve(testHandler(db: db), 'localhost', 8099);
  });

  test('dodanie zadania', () async {
    await post('http://localhost:8099/api/projects/1/tasks', {'title': 'Mleko'});
    await Future.delayed(const Duration(milliseconds: 100)); // aż powiadomienie wyjdzie
    expect(fileNotifierLines(), hasLength(1));
  });

  test('lista zadań', () async {
    final tasks = await get('http://localhost:8099/api/projects/1/tasks');
    expect(tasks, hasLength(1));
  });
}
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Stały port 8099:** zderzy się z innym plikiem testów albo z działającym serwerem. Port `0` i `server.port`.
2. **Wspólna baza dla wszystkich testów** (`db` na poziomie pliku, `setUpAll`): test „lista zadań” zakłada, że „dodanie zadania” wykonało się wcześniej. Przy losowej kolejności albo uruchomieniu samego `-N 'lista'` się wysypie.
3. **`Future.delayed` zamiast synchronizacji:** na wolnej maszynie 100 ms nie wystarczy, na szybkiej to zmarnowany czas. Lepiej `await dispatcher.stop()` (czeka na trwającą wysyłkę) albo `runOnce()` wywołane wprost.
4. **Brak zamknięcia serwera** (`tearDownAll(() => server.close())`): serwer działa do końca procesu i trzyma port.
5. **Brak logowania i projektu:** testy zakładają, że projekt 1 istnieje i że żądania bez tokenu przejdą. Przejdą tylko przez przypadek, przy złej konfiguracji.
6. **`var server;`** bez typu: `dynamic` wyłącza sprawdzanie typów.

</details>

### Ćwiczenie 3: Katalog dublerów (Zadanie)

`sync_test.dart`, `app_version_test.dart` i `notifications_test.dart` importują `clientFor` z `client_test.dart`, a `chaos_test.dart` importuje `ScriptedRandom` z `idempotency_test.dart`. Importowanie jednego pliku testów w drugim działa, ale wiąże pliki ze sobą i ukrywa dublery w przypadkowych miejscach. Przenieś `clientFor`, `ScriptedRandom`, `FlakyClient` i `FakeNotifier` do nowego pliku `test/doubles.dart` i dodaj do niego test `NotificationDispatcher.start()` z `fake_async`: powiadomienie, którego pierwsza próba się nie udała, ma zostać wysłane przez takt dyspozytora po 2 sekundach wirtualnego czasu. Na co trzeba uważać, łącząc `fake_async` z `NotificationOutbox`?

<details><summary>Propozycja rozwiązania</summary>

- `test/doubles.dart` bez `main()` (to biblioteka pomocnicza, jak `helpers.dart`). W pozostałych plikach podmieniasz importy; `dart analyze` wskaże wszystkie miejsca.
- Test: `fakeAsync((time) { ... dispatcher.start(); ... time.elapse(const Duration(seconds: 3)); ... })`.
- Pułapka: `NotificationOutbox` domyślnie bierze czas z `DateTime.now()`, a ten **nie** jest wirtualny. Termin następnej próby liczy się wtedy w czasie rzeczywistym i po wirtualnych 2 sekundach nie nadejdzie. Trzeba przekazać `now: clock.now` (pakiet `clock`, z którego korzysta `fake_async`) albo zegar wyliczany z `time.elapsed`. W tym jednym miejscu oba sposoby kontroli czasu muszą się spotkać.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Powiadomienia poza aplikacją](../06-apps/04-powiadomienia.md) · **Następny moduł:** [Testy integracyjne](02-testy-integracyjne.md) · [Spis treści](../README.md)
