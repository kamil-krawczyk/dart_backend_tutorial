---
id: "0.1"
title: "Backend w Darcie w pigułce"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Event loop, Future i async/await (samouczek Darta, 8.1)"
  - "Isolate'y — prawdziwa równoległość (samouczek Darta, 8.4)"
  - "dart:io — pliki, procesy i sieć (samouczek Darta, 10.4)"
---

# 0.1 Backend w Darcie w pigułce

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** z pierwszego samouczka: [Event loop, Future i async/await](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/01-async-await.md), [Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md), [dart:io](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md)
- **Cele nauki:**
  1. Rozumieć, jak serwer w Darcie obsługuje wiele żądań jednocześnie na jednym wątku i co to oznacza dla każdej linijki kodu w handlerze
  2. Rozpoznawać operacje, które blokują cały serwer, i wiedzieć, co z nimi zrobić
  3. Znać ekosystem: `dart:io`, shelf, Dart Frog, Serverpod, Relic, Firebase, Supabase — i umieć wybrać między własnym backendem a gotową usługą
  4. Wiedzieć, co zbudujesz w tym samouczku i w jakiej kolejności

Zanim napiszesz pierwszy handler, warto wiedzieć, jak Dart w ogóle wykonuje kod serwera. Od tego zależy, czy serwer obsłuży stu użytkowników naraz, czy będzie ich obsługiwał po kolei. Ten moduł wyjaśnia ten model na jednym pomiarze, pokazuje operacje, które go psują, i przegląda narzędzia, z których można zbudować backend w Darcie.

Najważniejsze zdanie tego modułu: **serwer w Darcie to jedna pętla zdarzeń, a handler jest uczciwy tylko wtedy, gdy często oddaje sterowanie przez `await`**. Jeśli przychodzisz z Javy, Go czy PHP, gdzie każde żądanie dostaje własny wątek, gorutynę albo proces, to jedna blokująca linijka kosztowała cię dotąd jedno żądanie. W Darcie kosztuje cały serwer.

---

## Jak korzystać z tego samouczka

Ten samouczek zakłada, że znasz Darta, na przykład z [pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md). Nie tłumaczy `Future`, strumieni, klas `sealed` ani wzorców, tylko odsyła do odpowiednich modułów. Nie zakłada natomiast, że pisałeś już backend: REST, bazy danych, uwierzytelnianie i TLS są wyjaśnione od podstaw.

Wszystko przechodzisz **na jednym komputerze**. Nie potrzebujesz telefonu, emulatora ani kont w Google, Apple czy Firebase. Wymagane są Dart SDK (3.14 lub nowszy) i `curl`, a szczegóły konfiguracji opisuje [moduł 0.2](02-narzedzia-i-srodowisko.md).

Przez cały samouczek budujesz jeden projekt: **tablicę zadań** (`taskboard`). Użytkownicy zakładają projekty, a w nich zadania. Projekt rośnie moduł po module:

| Etap | Moduły | Co potrafi tablica zadań |
|------|--------|--------------------------|
| Szkielet | 0.3 | Monorepo: wspólny pakiet, serwer, klient CLI. Serwer odpowiada na `/health`. |
| API | 1–2 | REST: tworzenie, odczyt, edycja i usuwanie zadań; walidacja i czytelne błędy. |
| Trwałość | 3 | Dane w SQLite, migracje schematu, transakcje, ochrona przed nadpisaniem cudzej edycji. |
| Bezpieczeństwo | 4 | TLS, konta i hasła, tokeny, logowanie przez dostawcę OIDC, role w projekcie. |
| Na żywo | 5 | Zmiany pojawiają się u wszystkich klientów przez WebSocket, także po zerwaniu połączenia. |
| Klienci mobilni | 6 | Synchronizacja offline, bezpieczne ponawianie żądań, stare wersje aplikacji, powiadomienia. |
| Jakość i produkcja | 7–8 | Testy, logi, łagodne zamykanie, kopie zapasowe, binarka gotowa do wdrożenia. |
| Całość | 9 | Kompletny backend i podłączona do niego aplikacja Flutter (desktop albo web). |

Krótkie przykłady w modułach są samodzielne. Pliki projektu mają w pierwszej linii komentarz `// Plik: ścieżka`, a ćwiczenia często każą coś do projektu dopisać.

---

## 1. Jak serwer w Darcie obsługuje żądania

Oto kompletny serwer w shelf. Odpowiada `Witaj` na każde żądanie:

```dart nocheck
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;

Response handler(Request request) => Response.ok('Witaj\n');

Future<void> main() async {
  await shelf_io.serve(handler, InternetAddress.loopbackIPv4, 8080);
}
```

Nie ma tu puli wątków, kontenera, adnotacji ani konfiguracji. `shelf_io.serve` otwiera gniazdo (pod spodem to `HttpServer` z `dart:io`, znany z [modułu 10.4](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/04-dart-io.md)) i dla każdego żądania wywołuje funkcję `handler`. Wszystko dzieje się w **jednym isolacie**, czyli na jednym wątku z jedną pętlą zdarzeń.

Jak jeden wątek obsługuje wiele żądań jednocześnie? Tak samo jak każdy kod asynchroniczny w Darcie. Gdy handler dochodzi do `await` (na zapytanie do bazy, odczyt pliku, wywołanie innego serwisu), zawiesza się i oddaje sterowanie pętli zdarzeń. Ta w tym czasie zajmuje się innymi żądaniami. Gdy `Future` się zakończy, handler wznawia pracę od miejsca, w którym przerwał.

Tak wyglądają dwa żądania, które przyszły niemal równocześnie i oba czekają na bazę danych:

```mermaid
sequenceDiagram
    participant A as Handler żądania A
    participant P as Pętla zdarzeń
    participant B as Handler żądania B
    P->>A: przyszło żądanie A
    Note over A: kod do pierwszego await
    A-->>P: await, czekam na bazę
    P->>B: przyszło żądanie B
    Note over B: kod do pierwszego await
    B-->>P: await, czekam na bazę
    P->>A: wynik z bazy gotowy, wznów
    A-->>P: Response
    P->>B: wynik z bazy gotowy, wznów
    B-->>P: Response
```

W każdej chwili działa najwyżej jeden handler. Przełączenie następuje tylko na `await`.

Konsekwencja działa w obie strony:

- **Czekanie jest darmowe.** Tysiąc żądań czekających na bazę danych to tysiąc zawieszonych funkcji, a nie tysiąc wątków.
- **Kod między dwoma `await` wykonuje się bez przerwy.** Jeśli trwa sekundę, to przez sekundę serwer nie robi nic innego: nie przyjmuje połączeń, nie odpowiada na inne żądania, nie odpala timerów.

Najlepiej zobaczyć to na pomiarze. Program poniżej uruchamia serwer z dwoma endpointami, które „pracują” po sekundzie. `/czekaj` czeka asynchronicznie, a `/blokuj` używa `sleep`. Potem ten sam program wysyła do każdego endpointu trzy żądania jednocześnie.

Żeby go uruchomić, potrzebujesz projektu z pakietem shelf. Najszybciej: `dart create -t server-shelf proba`, zapisz kod jako `proba/bin/blokada.dart`, a w katalogu `proba` wykonaj `dart run bin/blokada.dart`. Projekt `proba` przyda się też jako brudnopis w następnym module.

```dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;

var start = DateTime.now();

String czas() {
  final ms = DateTime.now().difference(start).inMilliseconds;
  return '${(ms / 1000).toStringAsFixed(1)} s';
}

Future<Response> handler(Request request) async {
  switch (request.url.path) {
    case 'czekaj':
      // Oddaje sterowanie pętli zdarzeń.
      await Future<void>.delayed(const Duration(seconds: 1));
    case 'blokuj':
      // Zatrzymuje cały isolate.
      sleep(const Duration(seconds: 1));
  }
  return Response.ok('/${request.url.path} gotowe po ${czas()}\n');
}

Future<void> main() async {
  final serwer = await shelf_io.serve(handler, InternetAddress.loopbackIPv4, 0);
  final klient = HttpClient();

  Future<void> pobierz(String sciezka) async {
    final zadanie = await klient.get('localhost', serwer.port, sciezka);
    final odpowiedz = await zadanie.close();
    stdout.write(await odpowiedz.transform(systemEncoding.decoder).join());
  }

  for (final sciezka in ['/czekaj', '/blokuj']) {
    print('--- trzy żądania $sciezka jednocześnie');
    start = DateTime.now();
    await Future.wait([pobierz(sciezka), pobierz(sciezka), pobierz(sciezka)]);
  }

  klient.close();
  await serwer.close();
}
// Oczekiwane wyjście:
// --- trzy żądania /czekaj jednocześnie
// /czekaj gotowe po 1.0 s
// /czekaj gotowe po 1.0 s
// /czekaj gotowe po 1.0 s
// --- trzy żądania /blokuj jednocześnie
// /blokuj gotowe po 1.0 s
// /blokuj gotowe po 2.0 s
// /blokuj gotowe po 3.0 s
```

Trzy żądania do `/czekaj` kończą się razem po sekundzie, bo ich czekanie się nakłada. Trzy żądania do `/blokuj` kończą się po 1, 2 i 3 sekundach: `sleep` nie oddaje sterowania, więc drugie żądanie zaczyna się dopiero po zakończeniu pierwszego. Przy stu jednoczesnych użytkownikach ostatni czekałby sto sekund.

Dwa szczegóły z tego przykładu:

- **Port `0`** oznacza „daj mi dowolny wolny port”. Faktyczny numer odczytujesz z `serwer.port`. W testach to standard, bo nie koliduje z niczym, co już działa na komputerze.
- **`shelf_io.serve` obsługuje żądania współbieżnie.** W module 10.4 pierwszego samouczka pętla `await for` po żądaniach obsługiwała je po kolei. Shelf używa `listen`, więc każde żądanie startuje od razu.

### Ciężkie obliczenia: `Isolate.run`

`sleep` w prawdziwym kodzie zdarza się rzadko. Znacznie częściej serwer blokuje **praca procesora**: haszowanie hasła (celowo wolne, patrz moduł 4.2), generowanie PDF, zmiana rozmiaru zdjęcia, parsowanie wielomegabajtowego JSON-a. `await` tu nie pomoże, bo nie ma na co czekać: procesor po prostu liczy. Pomaga przeniesienie pracy do osobnego isolate'u przez `Isolate.run`. Pracuje on równolegle na innym rdzeniu, a główny isolate w tym czasie obsługuje inne żądania. Ćwiczenie 1 pokazuje to na pomiarze.

**Pułapka:** `Isolate.run` ma koszt: start isolate'u to około milisekundy, a argumenty i wynik są kopiowane między isolate'ami. Nie opłaca się dla pracy, która trwa mikrosekundy. Opłaca się, gdy praca trwa dziesiątki milisekund i dłużej.

### Wiele rdzeni

Jeden isolate to jeden rdzeń. Żeby serwer wykorzystał wszystkie rdzenie, uruchamia się kilka isolate'ów, z których każdy wywołuje `HttpServer.bind(..., shared: true)` na tym samym porcie, a system rozdziela połączenia między nie. To proste, ale isolate'y **nie dzielą pamięci**. Cache w pamięci, licznik prób logowania czy lista podłączonych klientów WebSocket istnieją osobno w każdym isolacie. Dlatego przez większość samouczka serwer działa na jednym isolacie, a moduł 8.2 pokazuje, co trzeba zmienić przy przejściu na wiele.

---

## 2. Co blokuje serwer

Lista operacji, które zatrzymują pętlę zdarzeń, i ich zamienników:

| Blokuje | Zamiast tego | Gdzie w samouczku |
|---------|--------------|-------------------|
| `sleep(...)` | `await Future.delayed(...)` | ten moduł |
| `File(...).readAsStringSync()` i inne `...Sync` | wersje asynchroniczne: `readAsString()`, `openRead()` | 2.5 |
| `Process.runSync(...)` | `await Process.run(...)` | — |
| Haszowanie hasła na głównym isolacie | `await Isolate.run(...)` | 4.2 |
| Wywołania `package:sqlite3` | krótkie zapytania + WAL, albo baza w osobnym isolacie | 3.1, 3.5 |
| Pętla po milionie rekordów | stronicowanie, przetwarzanie strumieniowe, isolate | 2.1, 3.5 |
| `jsonDecode` wielomegabajtowego tekstu | limit rozmiaru treści żądania, isolate dla dużych danych | 2.5 |

Pozycja z SQLite może zaskakiwać. Pakiet `sqlite3` wywołuje bibliotekę C bezpośrednio przez FFI, więc każde zapytanie wykonuje się synchronicznie. Dla małej bazy i prostych zapytań to mikrosekundy, czyli mniej niż koszt jakiegokolwiek `await`. Problem zaczyna się przy wolnych zapytaniach. Moduły 3.1 i 3.5 pokazują, jak to mierzyć i kiedy przenieść bazę do osobnego isolate'u.

---

## 3. Ekosystem

Backend w Darcie można zbudować na kilku poziomach abstrakcji:

| Narzędzie | Czym jest | Kiedy |
|-----------|-----------|-------|
| `dart:io` (`HttpServer`) | biblioteka standardowa: gniazda, HTTP, WebSocket, TLS | do nauki i bardzo małych serwisów; pod spodem wszystkiego poniżej |
| **shelf** | model „handler + middleware” od zespołu Darta, z ekosystemem (`shelf_router`, `shelf_static`, `shelf_web_socket`) | gdy chcesz rozumieć i kontrolować każdą warstwę — **tego używa ten samouczek** |
| Dart Frog | framework na shelf: routing oparty na plikach, wstrzykiwanie zależności, CLI z hot reloadem | szybki start małego i średniego API bez pisania „kleju” |
| Serverpod | kompletny stos: ORM dla PostgreSQL, generowany klient dla Fluttera, uwierzytelnianie, strumienie, cache | duża aplikacja Flutter, gdy akceptujesz konwencje frameworka |
| Relic | serwer HTTP od twórców Serverpoda, wzorowany na shelf, z mocniej typowanym API | jako alternatywa dla shelf w nowych projektach |
| Firebase, Supabase | gotowy backend jako usługa (baza, uwierzytelnianie, pliki, funkcje) | gdy nie chcesz utrzymywać serwera, a model danych mieści się w ich ograniczeniach |

Dlaczego shelf? Bo jest cienki. Handler to funkcja, middleware to funkcja, która opakowuje funkcję, a reszta to zwykły Dart. Każdy mechanizm z tego samouczka (routing, walidacja, sesje, TLS, WebSockety) zobaczysz w całości, bez warstwy „magii”. Po nim Dart Frog czy Serverpod przestają być czarną skrzynką: wiesz, co robią za ciebie i jak sprawdzić, czy robią to dobrze. Moduł 10.1 wraca do porównania.

### Własny backend czy gotowa usługa?

| Wybierz gotową usługę (Firebase, Supabase), gdy… | Wybierz własny backend, gdy… |
|---------------------------------------------------|-------------------------------|
| aplikacja to głównie CRUD na danych użytkownika | logika biznesowa jest złożona i musi działać po stronie serwera |
| zespół nie ma kompetencji ani czasu na utrzymanie serwera | potrzebujesz pełnej kontroli nad danymi, ich lokalizacją i kopiami |
| reguły dostępu da się wyrazić w regułach bezpieczeństwa usługi | reguły dostępu są złożone (role, współdzielenie, reguły zależne od stanu) |
| koszt przy twojej skali jest akceptowalny | ceny usługi przy twojej skali lub wzorcu ruchu są nieprzewidywalne |
| — | integrujesz się z systemami, których usługa nie obsługuje |

Ten wybór nie jest zero-jedynkowy. Częsta konfiguracja to własny backend z logowaniem przez zewnętrznego dostawcę tożsamości (moduł 4.4) albo gotowa usługa z kilkoma funkcjami serwerowymi. Nawet jeśli wybierzesz gotową usługę, ten samouczek pokazuje problemy, które ona rozwiązuje za ciebie, a to pomaga ocenić, czy robi to dobrze.

### Mocne i słabe strony Darta na serwerze

**Mocne:**

- **Jeden język z aplikacją Flutter.** Modele danych, walidacja i protokół wiadomości są pisane raz i używane po obu stronach (moduł 0.3). Zmiana pola w modelu to błąd kompilacji w aplikacji, a nie niespodzianka w produkcji.
- **Kompilacja AOT do jednej binarki.** Start w milisekundach, mała pamięć, prosty obraz kontenera bez środowiska uruchomieniowego.
- **Asynchroniczność od początku.** Cała biblioteka standardowa i ekosystem zakładają `Future` i `Stream`.
- **Sound null safety i klasy `sealed`** dobrze modelują żądania, odpowiedzi i błędy.

**Słabsze:**

- **Mniejszy ekosystem.** Mniej sterowników baz danych, bibliotek kryptograficznych i integracji z usługami chmurowymi niż w Javie, Go czy Node.js. Czasem trzeba wywołać API usługi bezpośrednio przez HTTP.
- **Mniej gotowych wzorców wdrożeniowych.** Dostawcy chmury rzadko mają „szablon dla Darta”. Zwykle wdrażasz kontener (moduł 8.3).
- **Dyscyplina jednego wątku.** Wszystko, co opisuje sekcja 2, jest twoją odpowiedzialnością. Kompilator nie ostrzeże cię przed `sleep` w handlerze.

---

## Mapa samouczka

| Sekcja | Temat | Najważniejsze pytania |
|--------|-------|----------------------|
| 0 | Start | Jak działa serwer w Darcie? Jak pracować na `localhost`? Jak dzielić kod z aplikacją? |
| 1 | HTTP od podstaw | Czym są handler i middleware? Jak działa routing? |
| 2 | REST i JSON API | Jak zaprojektować API? Jak walidować dane i zgłaszać błędy? |
| 3 | SQLite | Jak bezpiecznie rozmawiać z bazą? Migracje, transakcje, współbieżność. |
| 4 | Bezpieczeństwo | TLS, hasła, tokeny, OIDC, uprawnienia, typowe ataki. |
| 5 | Dane na żywo | WebSockety, rozgłaszanie zmian, ponowne łączenie. |
| 6 | Klienci aplikacyjni | Stare wersje aplikacji, offline, idempotencja, powiadomienia. |
| 7 | Testowanie | Testy handlerów, repozytoriów i całego serwera. |
| 8 | Produkcja | Logi, łagodne zamykanie, wiele rdzeni, wdrożenie, kopie zapasowe. |
| 9 | Projekt końcowy | Kompletny backend i aplikacja Flutter. |
| 10 | Co dalej | Serverpod, Dart Frog, PostgreSQL, zewnętrzni dostawcy tożsamości. |

Pełny spis modułów jest w [README](../README.md).

---

## Ściągawka

| Zadanie backendu | W Dart | Na co uważać |
|------------------|--------|--------------|
| Serwer HTTP | `package:shelf` + `shelf_io.serve` (na `dart:io`) | Handler to zwykła funkcja `Request → Response`; framework jest cienki. |
| Wiele żądań naraz | jedna pętla zdarzeń, żądania przeplatają się na każdym `await` | Kod między dwoma `await` wykonuje się bez przerwy — **nic innego wtedy nie działa**. |
| Czekanie (baza, sieć, plik) | `await` na `Future` | `sleep` i metody `...Sync` zatrzymują **wszystkie** żądania. |
| Ciężkie obliczenia (hasze haseł, PDF, obrazy) | `Isolate.run(...)` | Na głównym isolacie blokują serwer tak samo jak `sleep`. |
| SQLite | `package:sqlite3` | API jest **synchroniczne** — moduł 3.5 pokazuje, jak z tym żyć. |
| Wiele rdzeni | kilka isolate'ów z `HttpServer.bind(shared: true)` | Isolate'y nie dzielą pamięci: cache, sesje i połączenia WebSocket nie są wspólne. |
| Kod wspólny z aplikacją Flutter | pakiet w czystym Darcie w monorepo | Nie może importować `dart:io` ani Fluttera (moduł 0.3). |
| Wdrożenie | `dart compile exe` → jedna binarka | Szybki start i mała pamięć; kompilacja skrośna tylko do Linuksa. |

---

## Podsumowanie

- Serwer w Darcie to **jeden isolate z jedną pętlą zdarzeń**. Wiele żądań obsługuje się współbieżnie dzięki temu, że handlery oddają sterowanie na każdym `await`.
- Kod między dwoma `await` blokuje **cały serwer**. `sleep`, metody `...Sync` i długie obliczenia na głównym isolacie to najczęstsze przyczyny „serwera, który się nie skaluje”.
- Ciężką pracę procesora przenosi się do `Isolate.run`. Wiele rdzeni wykorzystuje się przez kilka isolate'ów z `shared: true`, pamiętając, że nie dzielą one pamięci.
- Shelf to cienka warstwa: handler i middleware to funkcje. Dart Frog, Serverpod i Relic budują na podobnych ideach, a Firebase i Supabase to alternatywa dla własnego serwera.
- Największa przewaga Darta na serwerze to wspólny kod z aplikacją Flutter. Największa słabość to mniejszy ekosystem.

---

## Ćwiczenia

### Ćwiczenie 1: Czy isolate pomoże? (Przewidź wynik)

Ten program jest podobny do przykładu z sekcji 1, ale zamiast czekać, handler przez sekundę **liczy**. `/tutaj` robi to na głównym isolacie, a `/isolate` w `Isolate.run`. Co wypisze? Załóż, że komputer ma co najmniej trzy rdzenie.

```dart
import 'dart:io';
import 'dart:isolate';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;

var start = DateTime.now();

String czas() {
  final ms = DateTime.now().difference(start).inMilliseconds;
  return '${(ms / 1000).toStringAsFixed(1)} s';
}

/// Sekunda „ciężkiej pracy” procesora, np. haszowania hasła.
int pracuj() {
  final stoper = Stopwatch()..start();
  var n = 0;
  while (stoper.elapsedMilliseconds < 1000) {
    n++;
  }
  return n;
}

Future<Response> handler(Request request) async {
  switch (request.url.path) {
    case 'tutaj':
      pracuj();
    case 'isolate':
      await Isolate.run(pracuj);
  }
  return Response.ok('/${request.url.path} gotowe po ${czas()}\n');
}

Future<void> main() async {
  final serwer = await shelf_io.serve(handler, InternetAddress.loopbackIPv4, 0);
  final klient = HttpClient();

  Future<void> pobierz(String sciezka) async {
    final zadanie = await klient.get('localhost', serwer.port, sciezka);
    final odpowiedz = await zadanie.close();
    stdout.write(await odpowiedz.transform(systemEncoding.decoder).join());
  }

  for (final sciezka in ['/tutaj', '/isolate']) {
    print('--- trzy żądania $sciezka jednocześnie');
    start = DateTime.now();
    await Future.wait([pobierz(sciezka), pobierz(sciezka), pobierz(sciezka)]);
  }

  klient.close();
  await serwer.close();
}
```

<details><summary>Odpowiedź</summary>

```
--- trzy żądania /tutaj jednocześnie
/tutaj gotowe po 1.0 s
/tutaj gotowe po 2.0 s
/tutaj gotowe po 3.0 s
--- trzy żądania /isolate jednocześnie
/isolate gotowe po 1.0 s
/isolate gotowe po 1.0 s
/isolate gotowe po 1.0 s
```

Pętla `while` na głównym isolacie zachowuje się dokładnie jak `sleep`: przez sekundę pętla zdarzeń nie dostaje sterowania, więc żądania czekają w kolejce. `Isolate.run` uruchamia każdą pracę w osobnym isolacie na osobnym rdzeniu, a główny isolate czeka na wynik przez `await`, więc w tym czasie przyjmuje kolejne żądania. Trzy obliczenia idą równolegle.

Na komputerze z jednym lub dwoma rdzeniami wynik `/isolate` będzie gorszy, bo isolate'y muszą dzielić procesory. `Isolate.run` daje równoległość tylko do liczby rdzeni. Ale nawet wtedy główny isolate pozostaje responsywny i np. `/health` odpowie od razu.

</details>

### Ćwiczenie 2: Co tu blokuje? (Znajdź błąd)

Handler generuje raport z pliku. Przy jednym użytkowniku działa szybko, ale gdy kilka osób pobiera raport jednocześnie, cały serwer przestaje odpowiadać, nawet na proste żądania. Wskaż wszystkie miejsca, które blokują pętlę zdarzeń, i zaproponuj zamienniki.

```dart nocheck
Future<Response> raport(Request request) async {
  final dane = File('dane/sprzedaz.csv').readAsStringSync();
  final wiersze = const LineSplitter().convert(dane);
  final suma = wiersze.skip(1).map((w) => num.parse(w.split(',')[2])).fold<num>(0, (a, b) => a + b);
  final pdf = generujPdf(wiersze, suma); // synchroniczna funkcja, ok. 300 ms CPU
  await File('raporty/ostatni.pdf').writeAsBytes(pdf);
  return Response.ok(pdf, headers: {'content-type': 'application/pdf'});
}
```

<details><summary>Odpowiedź</summary>

1. **`readAsStringSync()`** blokuje na czas odczytu z dysku. Zamiennik: `await File(...).readAsString()`, a przy dużym pliku przetwarzanie strumieniowe: `openRead()`, `utf8.decoder`, `LineSplitter` i `await for`, bez wczytywania całości do pamięci.
2. **Sumowanie wierszy** to praca procesora. Przy kilku tysiącach wierszy jest pomijalna, przy milionach już nie. Wtedy razem z generowaniem PDF-a powinno trafić do isolate'u.
3. **`generujPdf`**: 300 ms czystego CPU na głównym isolacie. Pięć jednoczesnych raportów to 1,5 s, w których serwer nie odpowiada nikomu. Zamiennik: `await Isolate.run(() => generujPdf(wiersze, suma))`.

`writeAsBytes` jest w porządku, bo to wersja asynchroniczna z `await`.

Ten wzorzec (czytaj asynchronicznie, licz w isolacie, zapisuj asynchronicznie) wróci w module 2.5 przy przetwarzaniu wysłanych plików.

</details>

### Ćwiczenie 3: Własny serwer czy usługa? (Zadanie)

Dla każdego z trzech projektów zdecyduj: Firebase lub Supabase, własny backend na shelf czy Serverpod. Uzasadnij jednym, dwoma zdaniami.

1. Aplikacja z przepisami kulinarnymi: użytkownik zapisuje swoje przepisy i zdjęcia, może je udostępnić znajomym. Jedna osoba w zespole, budżet bliski zera.
2. Aplikacja dla przychodni: rejestracja wizyt, grafik lekarzy, dane medyczne, które z powodów prawnych muszą być przechowywane na serwerach w określonym kraju, integracja z istniejącym systemem rozliczeń.
3. Aplikacja do wspólnej pracy nad listami zadań w firmach: role, współdzielenie projektów między zespołami, aktualizacje na żywo. Zespół zna dobrze Fluttera, planuje dziesiątki ekranów i chce szybko dowozić funkcje.

<details><summary>Przykładowe odpowiedzi</summary>

1. **Firebase lub Supabase.** Klasyczny CRUD na danych użytkownika z prostymi regułami dostępu (właściciel plus znajomi). Gotowe uwierzytelnianie i przechowywanie plików oszczędzają tygodnie pracy, a przy małej skali usługa jest tania lub darmowa.
2. **Własny backend.** Wymóg lokalizacji danych, integracja z istniejącym systemem i złożona logika (grafik, konflikty wizyt) przemawiają za pełną kontrolą. Czy shelf, czy Serverpod, zależy od zespołu. Ważniejsza jest decyzja o własnej infrastrukturze.
3. **Serverpod albo własny backend na shelf.** Złożone reguły dostępu i aktualizacje na żywo trudno upchnąć w regułach Firebase. Serverpod z generowanym klientem przyspiesza pracę zespołu Flutterowego przy dziesiątkach ekranów. Shelf daje więcej kontroli kosztem pisania warstwy, którą Serverpod generuje. To dokładnie ten typ aplikacji, który budujesz w tym samouczku, więc po jego ukończeniu będziesz umieć ocenić obie drogi.

</details>

<!-- nawigacja -->

---

**Następny moduł:** [Narzędzia i środowisko](02-narzedzia-i-srodowisko.md) · [Spis treści](../README.md)
