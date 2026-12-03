---
id: "7.2"
title: "Testy integracyjne"
difficulty: "advanced"
section: "07-testing"
prerequisites:
  - "Testy handlerów i repozytoriów"
---

# 7.2 Testy integracyjne

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Testy handlerów i repozytoriów](01-testy-jednostkowe.md)
- **Cele nauki:**
  1. Pisać scenariusze, które przechodzą przez cały system: konta, REST, kanał na żywo, synchronizację i powiadomienia
  2. Sprawdzać **niezmienniki** (brak duplikatów, zgodność stanów) zamiast pojedynczych odpowiedzi
  3. Testować pod kontrolowanym chaosem i odtwarzać nieudany przebieg z tego samego ziarna
  4. Uruchamiać prawdziwy proces serwera z konfiguracją ze zmiennych środowiskowych
  5. Oddzielać szybkie testy od wolnych tagami i czekać na zdarzenia bez zgadywania czasu

---

## 1. Czego nie wyłapią testy jednostkowe

Każda część systemu ma swoje testy: idempotencja (moduł 6.3), synchronizacja (6.2), nadrabianie w kanale na żywo (5.4), powiadomienia (6.4). Każdy z nich sprawdza swoją część w sprzyjających warunkach. Nie wiemy jednak, czy części współpracują:

- czy zmiana wysłana przez kolejkę offline, której odpowiedź zginęła i która została ponowiona, trafi do kanału na żywo **raz**,
- czy obserwator, którego połączenie zerwał chaos, nadrobi zdarzenia z przerwy i skończy z tym samym stanem co serwer,
- czy powiadomień nie będzie dwa razy dla zadania, które dzięki idempotencji powstało tylko raz.

Do tego służą testy integracyjne: mniej liczne, wolniejsze, ale sprawdzające system w działaniu.

### Co zbudujemy

Dwa pliki testów w nowym katalogu `test/integration/`, oba bez zmian w kodzie serwera:

1. **Scenariusz** (sekcja 2): jeden długi test, w którym dwie osoby pracują razem przez zawodną sieć, a na końcu sprawdzamy, czy wszystkie części zgadzają się co do stanu.
2. **Test procesu** (sekcja 3): `bin/server.dart` uruchomiony jako osobny proces, z konfiguracją ze zmiennych środowiskowych.
3. **Tag `integration`** (sekcja 4): żeby wolne testy dało się pominąć przy codziennej pracy.

## 2. Scenariusz: dwie osoby przez zawodną sieć

Scenariusz składa się z elementów, które znasz z wcześniejszych modułów: `testHandler`, `MemoryMailer`, `LiveWatcher`, `ProjectReplica` z `synchronize`, kolejki powiadomień i middleware `chaos`. Na początku pliku jest nowa funkcja pomocnicza `eventually` (wyjaśnienie w podsekcji „Czekanie bez zgadywania”).

Test ma jedną funkcję `test`, podzieloną komentarzami `// --- … ---` na części. Przebieg:

1. **Serwer** z prawdziwymi składnikami (`testHandler` buduje ten sam `buildHandler` co produkcja) na porcie `0`. Między serwerem a klientami stoi `chaos`, ale włączany tylko na czas synchronizacji Olka. Rejestracja i logowanie (`POST` bez klucza idempotencji) nie są odporne na zgubione odpowiedzi, a nie one są tu przedmiotem testu.
2. **Konta** przez API: rejestracja, link z e-maila (`MemoryMailer`), potwierdzenie, logowanie hasłem.
3. **Ala obserwuje** projekt przez `LiveWatcher` z krótkimi przerwami między próbami połączenia. Chaos zrywa także jej połączenia, więc obserwator łączy się ponownie i nadrabia.
4. **Olek pracuje offline:** 15 nowych zadań, potem 5 odznaczeń i 5 usunięć. Każda runda to `synchronize` w pętli aż do skutku, bo zgubiona odpowiedź (`ClientException`) albo `503` przerywa synchronizację, a niewysłane zmiany czekają w kolejce.
5. **Niezmienniki:**
   - po pierwszej rundzie na serwerze jest dokładnie 15 zadań: zgubione odpowiedzi na `POST` nie dały duplikatów,
   - na końcu stan serwera jest równy kopii Olka,
   - stan odtworzony ze zdarzeń, które dotarły do Ali, jest równy stanowi serwera,
   - powiadomienia Ali: dokładnie 15 utworzeń i 5 usunięć.

```dart nocheck
// Plik: packages/taskboard_server/test/integration/scenario_test.dart
@Tags(['integration'])
library;

import 'dart:async';
import 'dart:io';
import 'dart:math';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/chaos.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import '../helpers.dart';

/// Czeka, aż [condition] będzie prawdziwe (sprawdza co 20 ms).
Future<void> eventually(bool Function() condition, {String? reason}) async {
  final deadline = DateTime.now().add(const Duration(seconds: 10));
  while (!condition()) {
    if (DateTime.now().isAfter(deadline)) fail('Nie doczekano się: $reason');
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
}

void main() {
  test('dwie osoby: na żywo i offline przez zawodną sieć', () async {
    // Ziarno w logu: nieudany przebieg da się powtórzyć z tym samym chaosem.
    final seed =
        int.tryParse(Platform.environment['CHAOS_SEED'] ?? '') ??
        Random().nextInt(1 << 32);
    printOnFailure('CHAOS_SEED=$seed');

    // --- serwer: prawdziwe składniki, baza w pamięci, chaos na żądanie ---
    final db = testDatabase();
    final mailer = MemoryMailer();
    final sessions = testSessions(db);
    final repository = testRepository(db);
    final events = EventLog(db);
    final dir = Directory.systemTemp.createTempSync('taskboard_scenario');
    addTearDown(() => dir.deleteSync(recursive: true));
    final outbox = NotificationOutbox(db);
    final dispatcher = NotificationDispatcher(outbox, {
      DeviceKind.file: FileNotifier('${dir.path}/notifications'),
    });
    final handler = testHandler(
      db: db,
      repository: repository,
      sessions: sessions,
      live: LiveHub(repository, sessions, events),
      mailer: mailer,
      notifications: outbox,
    );
    final unreliable = chaos(
      failRate: 0.1,
      dropRate: 0.2,
      random: Random(seed),
    )(handler);
    var networkIsBad = false;
    final server = await shelf_io.serve(
      (request) => (networkIsBad ? unreliable : handler)(request),
      'localhost',
      0,
    );
    addTearDown(() => server.close(force: true));
    final url = Uri.parse('http://localhost:${server.port}');

    // --- konta: rejestracja, link z e-maila, logowanie ---
    Future<TaskboardApi> signUp(String email) async {
      final api = TaskboardApi(
        url,
        retryDelay: const Duration(milliseconds: 5),
      );
      addTearDown(api.close);
      final credentials = Credentials(
        email: email,
        password: 'hasło testowe 123',
      );
      await api.register(credentials);
      final link = RegExp(r'token=(\S+)').firstMatch(mailer.sent.last.body)!;
      await api.verifyEmail(link[1]!);
      await api.login(LoginRequest(credentials));
      return api;
    }

    final ala = await signUp('ala@example.com');
    final olek = await signUp('olek@example.com');
    await ala.createProject(const NewProject(name: 'Dom'));
    await ala.setMember(
      1,
      const MemberRequest(email: 'olek@example.com', role: ProjectRole.editor),
    );
    await ala.registerDevice(const NewDevice(kind: DeviceKind.file));

    // --- Ala obserwuje projekt na żywo ---
    final watcher = LiveWatcher(
      ala,
      1,
      initialBackoff: const Duration(milliseconds: 10),
      maxBackoff: const Duration(milliseconds: 100),
    );
    addTearDown(watcher.stop);
    final seen = <TaskChanged>[];
    watcher.updates.listen((update) {
      if (update case LiveTaskChanged(:final event)) seen.add(event);
    });
    await eventually(() => watcher.lastSeq != null, reason: 'subskrypcja');

    // --- Olek pracuje offline i synchronizuje się przez zawodną sieć ---
    final replica = ProjectReplica(1);
    await synchronize(olek, replica);
    var failedSyncs = 0;
    Future<void> syncUntilDone() async {
      networkIsBad = true;
      while (true) {
        try {
          await synchronize(olek, replica);
          if (replica.pending.isEmpty) break;
        } on http.ClientException {
          failedSyncs++; // zgubiona odpowiedź: kolejka czeka na następną próbę
        } on ApiException catch (e) {
          if (e.status != 503) rethrow;
          failedSyncs++;
        }
      }
      networkIsBad = false;
    }

    for (var i = 1; i <= 15; i++) {
      replica.add(NewTask(title: 'Zadanie $i'));
    }
    await syncUntilDone();
    // Zgubione odpowiedzi na POST nie mogą dać duplikatów (moduł 6.3).
    expect((await olek.listTasks(1, limit: 100)).items, hasLength(15));
    final ids = replica.tasks.keys.toList()..sort();
    for (final id in ids.take(5)) {
      replica.update(id, const TaskPatch(done: true));
    }
    for (final id in ids.skip(10)) {
      replica.delete(id);
    }
    await syncUntilDone();
    await synchronize(olek, replica); // ostatnie pobranie, już bez chaosu
    printOnFailure('nieudanych synchronizacji: $failedSyncs');

    // --- 1. Serwer ma dokładnie stan z kopii Olka: bez duplikatów ---
    Map<int, (String, bool)> state(Iterable<Task> tasks) => {
      for (final t in tasks) t.id: (t.title, t.done),
    };
    final onServer = (await olek.listTasks(1, limit: 100)).items;
    expect(onServer, hasLength(10));
    expect(state(onServer), state(replica.tasks.values));

    // --- 2. Ala, przez kanał na żywo (z nadrabianiem), widzi to samo ---
    final lastSeq = events.lastSeq(1);
    await eventually(() => watcher.lastSeq == lastSeq, reason: 'zdarzenia');
    final aliceView = ProjectReplica(1);
    seen.forEach(aliceView.apply);
    expect(state(aliceView.tasks.values), state(onServer));

    // --- 3. Powiadomienia: każde utworzenie i usunięcie dokładnie raz ---
    await eventually(() => outbox.due().isEmpty, reason: 'powiadomienia');
    await dispatcher.stop();
    final lines = File('${dir.path}/notifications/user-1.jsonl')
        .readAsLinesSync();
    int count(String event) => lines.where((l) => l.contains(event)).length;
    expect(count('"task.created"'), 15); // idempotencja: bez duplikatów
    expect(count('"task.deleted"'), 5);
  }, timeout: const Timeout(Duration(minutes: 1)));
}
```

### Niezmienniki zamiast konkretnych wartości

Pod chaosem nie da się przewidzieć, ile będzie zdarzeń. Powtórzony `PATCH`, którego odpowiedź zginęła, daje drugie zdarzenie `updated` (z wyższą wersją), więc Ala widzi od 25 do 29 zdarzeń, zależnie od ziarna. Test, który sprawdzałby „zdarzenie nr 17 to updated zadania 4”, byłby bezużyteczny. Dlatego sprawdzamy **niezmienniki**: własności, które muszą zachodzić przy każdym przebiegu. To samo podejście stoi za testami opartymi na własnościach (*property-based testing*).

Dlaczego liczymy tylko `task.created` i `task.deleted`, a nie `task.updated`? Właśnie przez powtórzone `PATCH`. Aktualizacje nie są chronione kluczem idempotencji, a każda udana zmiana to osobne zdarzenie. Stan jest poprawny, bo `{"done": true}` dwa razy daje to samo, ale zdarzeń jest więcej. Test opisuje więc dokładnie to, co system gwarantuje.

### Powtarzalny chaos

`chaos` dostaje `Random(seed)`. Ten sam seed daje ten sam ciąg decyzji, a `printOnFailure` wypisuje go tylko wtedy, gdy test zawiedzie. Nieudany przebieg powtarzamy tak:

```bash
CHAOS_SEED=1234567 dart test test/integration/scenario_test.dart
```

Powtarzalność nie jest pełna: kolejność, w jakiej żądania Ali i Olka trafiają do serwera, zależy też od planisty systemu. W praktyce wystarcza, żeby błąd dało się odtworzyć w kilku próbach, zamiast czekać, aż wystąpi sam.

Scenariusz przeszedł dla ziaren od 1 do 20. Liczba nieudanych synchronizacji wahała się od 0 do 7 na przebieg, a liczba zdarzeń u Ali od 25 do 29.

Czy test coś sprawdza? Bez middleware idempotencji (`idempotencyDb: null` w `testHandler`), z ziarnem 2:

```
00:00 +0 -1: dwie osoby: na żywo i offline przez zawodną sieć [E]
  Expected: an object with length of <15>
    Actual: [
```

Na serwerze było 20 zadań zamiast 15. Pierwsza wersja testu tego nie wyłapała, bo nie sprawdzała liczby zadań po pierwszej rundzie. Liczba po wszystkich rundach się zgadzała, bo usunięcia w drugiej rundzie objęły też duplikaty. Pomógł dopiero licznik powiadomień, a potem dodane wprost sprawdzenie. Dobry przykład, dlaczego warto sprawdzać test kontrfaktycznie.

### Czekanie bez zgadywania

Zdarzenia na żywo i powiadomienia przychodzą asynchronicznie. Stałe `Future.delayed(Duration(seconds: 1))` jest za krótkie na wolnej maszynie (test zawodzi „losowo”) i za długie na szybkiej (test marnuje czas). `eventually` sprawdza warunek co 20 ms i kończy się błędem po 10 s. Kończy się zaraz po spełnieniu warunku, a limit chroni przed wiszeniem w nieskończoność.

## 3. Test procesu

Scenariusz używa `testHandler`, więc nie sprawdza tego, co dzieje się przed `buildHandler`: odczytu zmiennych środowiskowych, migracji przy starcie, kodów wyjścia, wypisywania adresu. Te rzeczy sprawdza test, który uruchamia `bin/server.dart` jako **osobny proces**, dokładnie tak, jak w produkcji.

W pliku są:

- **klasa `ServerProcess`**: uruchamia serwer, zbiera jego wyjście i czeka na linię z adresem, pod którym serwer nasłuchuje,
- **funkcja `environment`**: zmienne środowiskowe testu (port `0`, katalog tymczasowy na dane, stały sekret tokenów), z możliwością nadpisania pojedynczych,
- **dwa testy**: błędna konfiguracja kończy się kodem `78` i czytelnym komunikatem, a prawdziwy serwer przechodzi rejestrację z e-mailem zapisanym w pliku, logowanie i utworzenie projektu.

```dart nocheck
// Plik: packages/taskboard_server/test/integration/process_test.dart
@Tags(['integration'])
library;

import 'dart:convert';
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

/// Serwer uruchomiony tak jak w produkcji: osobny proces, konfiguracja
/// ze zmiennych środowiskowych, adres odczytany z jego wyjścia.
class ServerProcess {
  final Process process;
  final Uri url;
  final List<String> output;

  ServerProcess._(this.process, this.url, this.output);

  static Future<ServerProcess> start(Map<String, String> environment) async {
    final process = await Process.start(
      Platform.resolvedExecutable, // ten sam `dart`, który uruchomił testy
      ['run', 'bin/server.dart'],
      environment: environment,
    );
    addTearDown(process.kill); // także gdy test się wywróci
    final output = <String>[];
    final lines = process.stdout
        .transform(utf8.decoder)
        .transform(const LineSplitter())
        .map((line) => (output..add(line)).last)
        .asBroadcastStream();
    final ready = await lines
        .firstWhere((line) => line.startsWith('Serwer nasłuchuje'))
        .timeout(const Duration(seconds: 60));
    lines.listen(null); // reszta wyjścia też trafia do `output`
    final url = Uri.parse(RegExp(r'https?://\S+').firstMatch(ready)![0]!);
    return ServerProcess._(process, url, output);
  }
}

void main() {
  late Directory dataDir;

  setUp(() {
    dataDir = Directory.systemTemp.createTempSync('taskboard_process');
    addTearDown(() => dataDir.deleteSync(recursive: true));
  });

  Map<String, String> environment([Map<String, String> extra = const {}]) => {
    'PORT': '0', // system wybierze wolny port, serwer go wypisze
    'DATA_DIR': dataDir.path,
    'TOKEN_SECRET': 'sekret-testowy-' * 3,
    ...extra,
  };

  test('błędna konfiguracja: kod 78 i czytelny komunikat', () async {
    final result = await Process.run(Platform.resolvedExecutable, [
      'run',
      'bin/server.dart',
    ], environment: environment({'PORT': 'osiemdziesiąt'}));
    expect(result.exitCode, 78);
    expect(result.stderr, contains('PORT musi być liczbą'));
  });

  test('prawdziwy serwer: e-mail w pliku, logowanie, dane w bazie', () async {
    final server = await ServerProcess.start(environment());
    final api = TaskboardApi(server.url);
    addTearDown(api.close);

    expect((await api.health())['status'], 'ok');
    const credentials = Credentials(
      email: 'ala@example.com',
      password: 'hasło testowe 123',
    );
    await api.register(credentials);
    // FileMailer (moduł 4.2) zapisał wiadomość w DATA_DIR/outbox.
    final mail = Directory('${dataDir.path}/outbox').listSync().single as File;
    final token = RegExp(r'token=(\S+)').firstMatch(mail.readAsStringSync())!;
    await api.verifyEmail(token[1]!);
    await api.login(const LoginRequest(credentials));
    await api.createProject(const NewProject(name: 'Dom'));

    expect(File('${dataDir.path}/taskboard.db').existsSync(), isTrue);
    expect(File('${dataDir.path}/token.secret').existsSync(), isFalse);
    expect(server.output.first, startsWith('Migracje schematu: 1, 2, 3'));

    server.process.kill(); // SIGTERM; zamykanie „po ludzku” w module 8.1
    expect(await server.process.exitCode, isNot(0));
  }, timeout: const Timeout(Duration(minutes: 2)));
}
```

Szczegóły:

- **`Platform.resolvedExecutable`** to ścieżka do `dart`, który uruchomił testy. Nie zależymy od `PATH`.
- **`PORT=0`:** system przydziela wolny port, serwer wypisuje go w linii „Serwer nasłuchuje na…”, a test odczytuje z niej adres. Równoległe pliki testów nie wejdą sobie w drogę.
- **`addTearDown(process.kill)`:** bez tego nieudany test zostawiłby działający serwer, a kolejne uruchomienia gromadziłyby procesy.
- **Prawdziwe pliki:** `FileMailer` zapisuje e-mail w `DATA_DIR/outbox`, a test czyta z niego link. To kod, który w module 7.1 świadomie zostawiliśmy bez testu jednostkowego.
- **`TOKEN_SECRET` ze zmiennej:** plik `token.secret` nie powstaje (moduł 4.3).

Test kończy się „brutalnym” `kill`, czyli sygnałem `SIGTERM`. Serwer na razie go nie obsługuje i kończy się od razu, z kodem różnym od zera. W module 8.1 dodamy porządne zamykanie, a ten test zacznie sprawdzać kod `0`.

## 4. Szybkie i wolne testy

Oba pliki mają tag `integration` (`@Tags` na początku pliku), opisany w `dart_test.yaml`:

```yaml
# Plik: packages/taskboard_server/dart_test.yaml
tags:
  # Testy wymagające openssl (moduł 4.1); pominięcie: dart test -x tls
  tls:
  # Scenariusze całości i testy procesu (moduł 7.2); szybki przebieg:
  # dart test -x integration
  integration:
```

```bash
dart test -x integration   # przy każdej zmianie
dart test                  # przed commitem, w CI
dart test -t integration   # tylko scenariusze
```

```
00:06 +218: All tests passed!
```

> **W produkcji:** testy uruchamia system ciągłej integracji przy każdym wysłaniu zmian. Dla tego projektu wystarczy obraz z Dartem i kilka kroków: `dart pub get`, `dart format --output=none --set-exit-if-changed .`, `dart analyze --fatal-infos` i `dart test` w każdym pakiecie (z katalogu pakietu, moduł 3.1). Testy z tagiem `tls` wymagają `openssl` w obrazie. Ziarno chaosu z nieudanego przebiegu w CI kopiuje się do `CHAOS_SEED` na własnej maszynie.

> **We Flutterze:** odpowiednikiem scenariusza po stronie aplikacji są testy `integration_test`, które klikają po prawdziwych ekranach. Uruchomione na hoście (desktop, moduł 9.2) mogą łączyć się z serwerem z tego modułu: `ServerProcess` startuje backend, a aplikacja dostaje jego adres.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Scenariusz | jeden test: dwie osoby, REST, WebSocket, offline, powiadomienia | Długi test sprawdza współpracę, krótkie sprawdzają szczegóły. |
| Co sprawdzać | niezmienniki: stan serwera = kopia Olka = widok Ali | Konkretne numery zdarzeń zależą od chaosu, niezmienniki nie. |
| Chaos | `chaos(random: Random(seed))` włączany na czas synchronizacji | Ziarno w `printOnFailure`, powtórka przez `CHAOS_SEED`. |
| Czekanie | `eventually(() => warunek)` co 20 ms, z limitem | Nigdy stałe `Future.delayed(1 s)`. |
| Proces | `Process.start(Platform.resolvedExecutable, ['run', 'bin/server.dart'])` | Port `0` i adres odczytany z wyjścia serwera. |
| Sprzątanie | `addTearDown(process.kill)` | Inaczej po nieudanym teście zostaje działający serwer. |
| Tagi | `@Tags(['integration'])`, `dart test -x integration` | Szybkie testy przy każdej zmianie, wszystkie przed wysłaniem. |

---

## Podsumowanie

- Testy integracyjne sprawdzają współpracę części: REST, kanał na żywo, kolejkę offline, idempotencję i powiadomienia razem.
- Pod chaosem sprawdzamy niezmienniki (brak duplikatów, zgodność stanów), a nie konkretne liczby zdarzeń.
- Chaos z ziarnem jest powtarzalny: `printOnFailure` wypisuje ziarno, a `CHAOS_SEED` je odtwarza.
- Na zdarzenia asynchroniczne czekamy funkcją `eventually` z limitem, nie stałym opóźnieniem.
- Test procesu uruchamia `bin/server.dart` z konfiguracją ze zmiennych i sprawdza to, czego nie widzi `testHandler`.
- Tag `integration` pozwala uruchamiać szybkie testy osobno.

---

## Ćwiczenia

### Ćwiczenie 1: Który niezmiennik? (Przewidź wynik)

Co się stanie z każdym z niezmienników scenariusza, jeśli:

1. `LiveWatcher` nie wysyła `since` po ponownym połączeniu (błąd z ćwiczenia 2 w module 5.4),
2. `synchronize` najpierw pobiera zmiany, a potem wysyła kolejkę,
3. `PendingCreate` nie zapisuje klucza i przy każdym `synchronize` `createTask` dostaje nowy?

<details><summary>Odpowiedź</summary>

1. Zawiedzie „widok Ali = serwer”: zdarzenia z czasu, gdy połączenie Ali było zerwane, nie dotrą, a odtworzony stan będzie niepełny. Pozostałe niezmienniki przejdą, bo nie zależą od Ali.
2. Dopóki synchronizacja przechodzi w całości, wynik jest poprawny: pobranie nadpisze lokalne zmiany, ale wysłanie i tak je zapisze, a następne pobranie je przyniesie. Problem pojawia się przy przerwanej synchronizacji: kopia Olka pokazuje stan serwera zamiast jego niewysłanych zmian. Niezmienniki końcowe mogą przejść, bo pętla kończy się dopiero przy pustej kolejce. To przypadek, w którym scenariusz **nie** wykryje błędu, a test jednostkowy z modułu 6.2 tak.
3. Ponowienia w obrębie jednego `createTask` są nadal chronione (klucz na wywołanie), ale gdy wszystkie 3 próby stracą odpowiedź, następne `synchronize` utworzy duplikat. Przy naszym chaosie zdarza się to rzadko (wszystkie trzy próby muszą zawieść, a któraś z nich musi się wykonać), więc test zawiedzie tylko przy niektórych ziarnach. Pomoże większy `dropRate` w osobnym teście albo test jednostkowy na `FlakyClient`.

</details>

### Ćwiczenie 2: Test procesu (Znajdź błąd)

```dart nocheck
test('serwer startuje', () async {
  final process = await Process.start('dart', ['bin/server.dart'],
      environment: {'PORT': '8080'});
  await Future.delayed(const Duration(seconds: 3));
  final response = await http.get(Uri.parse('http://localhost:8080/health'));
  expect(response.statusCode, 200);
  process.kill();
});
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **`'dart'` z `PATH`:** na maszynie z kilkoma SDK uruchomi się może inny Dart niż ten od testów. `Platform.resolvedExecutable`.
2. **`['bin/server.dart']` bez `run`:** `dart bin/server.dart` nie przygotuje biblioteki natywnej z kroków budowania (*build hooks*) pakietu `sqlite3` (moduł 3.1). Serwer kończy się błędem `Couldn't resolve native function 'sqlite3_initialize'`.
3. **Stały port 8080:** zderzy się z serwerem deweloperskim albo innym testem. `PORT=0` i odczyt adresu z wyjścia.
4. **`Future.delayed(3 s)`:** zgadywanie czasu startu. Kompilacja przy pierwszym uruchomieniu trwa dłużej, w CI jeszcze dłużej. Trzeba czekać na linię „Serwer nasłuchuje”.
5. **`kill` na końcu testu, nie w `addTearDown`:** gdy `expect` zawiedzie, proces zostaje.
6. **Brak `DATA_DIR`:** serwer utworzy bazę `data/taskboard.db` w katalogu pakietu i będzie jej używał w kolejnych przebiegach. Test zależy wtedy od stanu po poprzednim.
7. **`environment` zastępuje cudze zmienne?** Nie: domyślnie `Process.start` dziedziczy środowisko i tylko dokłada podane. To akurat zaleta, ale warto wiedzieć, że `TOKEN_SECRET` z powłoki programisty wpłynie na test.

</details>

### Ćwiczenie 3: Scenariusz z odłączeniem (Zadanie)

Dopisz drugi scenariusz: w trakcie pracy Olka właścicielka usuwa go z projektu. Jakie niezmienniki powinny zachodzić? Napisz test i sprawdź, czy przechodzi.

<details><summary>Propozycja rozwiązania</summary>

- Przebieg: Olek dodaje offline 5 zadań, synchronizuje 2 rundy, Ala usuwa go z projektu (`removeMember`), Olek dodaje kolejne 3 i synchronizuje.
- Niezmienniki:
  - na serwerze są tylko zadania z rund sprzed usunięcia,
  - `synchronize` Olka nie przechodzi: `createTask` dostaje `404` (projekt „nie istnieje” dla nie-członka, moduł 4.5), więc kolejka nie zostaje opróżniona. Aplikacja musi to rozpoznać, zamiast ponawiać w nieskończoność. Wymaga to obsługi `404`/`403` dla `PendingCreate` w `_push`: odrzucenie zmiany z komunikatem, jak dla `PendingUpdate`.
  - jeśli Olek obserwował projekt przez `LiveWatcher`, po usunięciu nie dostaje już zdarzeń (moduł 5.3).
- Test **nie** przejdzie z obecnym kodem: `_push` nie łapie `ApiException` dla `PendingCreate`, więc `404` wychodzi z `synchronize` i blokuje kolejkę przy każdej próbie. To dobry przykład, jak scenariusz odkrywa brakujące zachowanie, a nie tylko błędy.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Testy handlerów i repozytoriów](01-testy-jednostkowe.md) · **Następny moduł:** [Logi, monitoring i zamykanie](../08-production/01-logi-zamykanie.md) · [Spis treści](../README.md)
