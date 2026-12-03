---
id: "0.2"
title: "Narzędzia i środowisko"
difficulty: "beginner"
section: "00-start"
prerequisites:
  - "Backend w Darcie w pigułce"
  - "Narzędzia i struktura projektu (samouczek Darta, 0.2)"
---

# 0.2 Narzędzia i środowisko

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Backend w Darcie w pigułce](01-backend-w-pigulce.md), z pierwszego samouczka: [Narzędzia i struktura projektu](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/00-start/02-narzedzia-i-projekt.md)
- **Cele nauki:**
  1. Przygotować komputer do całego samouczka i utworzyć projekt-brudnopis z szablonu `server-shelf`
  2. Odpytywać serwer przez `curl` i czytać surową odpowiedź HTTP: status, nagłówki, treść
  3. Konfigurować serwer zmiennymi środowiskowymi i świadomie wybierać adres nasłuchu
  4. Pracować z hot reloadem serwera i wiedzieć, czego hot reload nie przeładuje
  5. Zaglądać do bazy SQLite z wiersza poleceń

Backend to program, którego nie widać. Nie ma okna, w którym coś się zmieni po kliknięciu. Żeby z nim pracować, potrzebujesz kilku narzędzi: czegoś, co wyśle żądanie i pokaże surową odpowiedź, sposobu na konfigurowanie serwera bez zmiany kodu, szybkiego przeładowania po zmianie i podglądu bazy danych. Ten moduł przygotowuje to wszystko na małym projekcie-brudnopisie, zanim zaczniesz budować tablicę zadań.

Po kolei: sprawdzisz wymagania (sekcja 1), utworzysz brudnopis z szablonu (sekcja 2), porozmawiasz z nim przez `curl` (sekcja 3), skonfigurujesz go zmiennymi środowiskowymi i świadomie wybierzesz adres nasłuchu (sekcje 4–5), włączysz hot reload (sekcja 6) i zajrzysz do bazy SQLite z wiersza poleceń (sekcja 7).

---

## 1. Wymagania

Cały samouczek przechodzisz na jednym komputerze, na macOS, Linuksie albo Windowsie.

| Narzędzie | Status | Sprawdzenie |
|-----------|--------|-------------|
| Dart SDK 3.14+ | wymagane | `dart --version` |
| `curl` | wymagane | `curl --version` |
| `sqlite3` (CLI) | zalecane | `sqlite3 --version` |
| `openssl` | potrzebne od modułu 4.1 | `openssl version` |
| Flutter SDK | opcjonalny, tylko moduł 9.2 | `flutter --version` |
| Docker albo Podman | opcjonalny, tylko część modułu 8.3 | `docker --version` albo `podman --version` |

Na macOS `curl` i `sqlite3` są w systemie. Na Linuksie zainstalujesz je menedżerem pakietów (np. `sudo apt install curl sqlite3 openssl`). Windows 10 i 11 mają `curl.exe` w systemie, a `sqlite3` pobierzesz ze strony [sqlite.org](https://sqlite.org/download.html) albo zainstalujesz przez `winget install SQLite.SQLite`.

**Pułapka (Windows):** w Windows PowerShell 5.1 polecenie `curl` to alias do `Invoke-WebRequest`, który ma zupełnie inne opcje. Wpisuj `curl.exe` albo używaj PowerShell 7, gdzie aliasu już nie ma.

Przykłady w samouczku używają składni powłoki z macOS i Linuksa (bash, zsh). Na Windowsie najwygodniej jest pracować w Git Bash albo WSL. W PowerShell zmienną środowiskową ustawisz przez `$env:PORT = "9000"` przed uruchomieniem programu.

---

## 2. Projekt-brudnopis

Krótkie przykłady z modułów uruchamiasz w osobnym projekcie, żeby nie zaśmiecać tablicy zadań. Jeśli w module 0.1 nie utworzyłeś jeszcze projektu `proba`, zrób to teraz:

```bash
dart create -t server-shelf proba
```

```
Creating proba using template server-shelf...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  Dockerfile
  .dockerignore
  test/server_test.dart
  bin/server.dart

Running pub get...
  Resolving dependencies...
  Downloading packages...
  Changed 53 dependencies!

Created project proba in proba! In order to get started, run the following commands:

  cd proba
  dart run bin/server.dart
```

W porównaniu z szablonem `console` dochodzą tu dwie zależności (`shelf` i `shelf_router`), w `dev_dependencies` pakiet `http` do testów, a także `Dockerfile`, do którego wrócimy w module 8.3. Cały serwer siedzi w `bin/server.dart`:

```dart nocheck
// Plik: proba/bin/server.dart (wygenerowany przez szablon)
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart';
import 'package:shelf_router/shelf_router.dart';

// Configure routes.
final _router = Router()
  ..get('/', _rootHandler)
  ..get('/echo/<message>', _echoHandler);

Response _rootHandler(Request req) {
  return Response.ok('Hello, World!\n');
}

Response _echoHandler(Request request) {
  final message = request.params['message'];
  return Response.ok('$message\n');
}

void main(List<String> args) async {
  // Use any available host or container IP (usually `0.0.0.0`).
  final ip = InternetAddress.anyIPv4;

  // Configure a pipeline that logs requests.
  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(_router.call);

  // For running in containers, we respect the PORT environment variable.
  final port = int.parse(Platform.environment['PORT'] ?? '8080');
  final server = await serve(handler, ip, port);
  print('Server listening on port ${server.port}');
}
```

Na razie wystarczy ogólny obraz: `Router` kieruje żądania do funkcji według metody i ścieżki, `Pipeline` dokłada middleware (tu: logowanie), a `serve` uruchamia serwer. Każdy z tych elementów omawiają szczegółowo moduły 1.1–1.3.

Uruchom serwer i zostaw ten terminal otwarty:

```bash
cd proba
dart run bin/server.dart
```

```
Server listening on port 8080
```

Serwer zatrzymujesz przez `Ctrl+C`.

---

## 3. `curl`: rozmowa z serwerem

W **drugim** terminalu:

```bash
curl -i localhost:8080/echo/witaj
```

```
HTTP/1.1 200 OK
x-powered-by: Dart with package:shelf
date: Thu, 03 Dec 2026 05:59:52 GMT
content-length: 6
x-frame-options: SAMEORIGIN
content-type: text/plain; charset=utf-8
x-xss-protection: 1; mode=block
x-content-type-options: nosniff

witaj
```

To surowa odpowiedź HTTP, czyli dokładnie to, co dostanie aplikacja Flutter. Ma trzy części:

1. **Linia statusu:** `HTTP/1.1 200 OK`, czyli wersja protokołu, kod i opis. Kody statusu omawia moduł 2.1.
2. **Nagłówki** w formie `nazwa: wartość`. `content-type` mówi klientowi, jak interpretować treść, a `content-length` ile ma bajtów. Nagłówek `date` będzie u ciebie inny. `x-powered-by` dodaje shelf, a `x-frame-options`, `x-content-type-options` i `x-xss-protection` dodaje domyślnie `HttpServer` z `dart:io`. Moduł 4.6 wyjaśnia, co robią i które z nich warto zmienić.
3. **Pusta linia**, a po niej **treść** (body).

Bez flagi `-i` `curl` pokazuje tylko treść. Przez cały samouczek przykłady będą miały postać „komenda + dokładna odpowiedź”, zwykle z `-i`, bo status i nagłówki są w API tak samo ważne jak treść.

Flagi, których będziesz używać najczęściej:

| Flaga | Znaczenie | Przykład |
|-------|-----------|----------|
| `-i` | pokaż status i nagłówki odpowiedzi | `curl -i localhost:8080/` |
| `-sS` | bez paska postępu, ale z komunikatami błędów | przy przekazywaniu wyniku dalej, np. do pliku |
| `-X METODA` | metoda HTTP inna niż `GET` | `curl -X DELETE localhost:8080/api/tasks/1` |
| `-H 'nazwa: wartość'` | nagłówek żądania | `-H 'Authorization: Bearer ...'` |
| `--json '{...}'` | wyślij JSON (ustawia `content-type` i `accept`, metoda `POST`) | od modułu 2 |
| `-d 'dane'` | wyślij treść (domyślnie metoda `POST`) | formularze, surowe dane |
| `-F pole=@plik` | wyślij formularz multipart z plikiem | moduł 2.5 |
| `-o /dev/null -w '%{http_code}\n'` | wypisz tylko kod statusu | szybkie sprawdzenie |
| `-v` | pokaż całą rozmowę: żądanie, nagłówki w obie strony, TLS | diagnozowanie problemów |
| `--cacert plik` | zaufaj certyfikatowi tego CA | od modułu 4.1 |

Przykład: sam kod statusu dla nieistniejącej ścieżki.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' localhost:8080/brak
```

```
404
```

Gdy serwer nie działa, `curl` mówi to wprost:

```bash
curl -sS localhost:9999/
```

```
curl: (7) Failed to connect to localhost port 9999 after 0 ms: Couldn't connect to server
```

### Logi żądań

Przy każdym żądaniu w terminalu serwera pojawia się linia z middleware `logRequests()`:

```
2026-12-03T06:59:52.416190  0:00:00.000309 GET     [200] /echo/witaj
```

Kolejno: czas przyjęcia żądania, czas obsługi, metoda, status i ścieżka. W trakcie pracy to najszybsza odpowiedź na pytanie „czy żądanie w ogóle dotarło do serwera?”. Moduł 8.1 zastępuje te logi logami strukturalnymi.

---

## 4. Konfiguracja przez zmienne środowiskowe

Szablon czyta port ze zmiennej środowiskowej `PORT`:

```bash
PORT=9000 dart run bin/server.dart
```

```
Server listening on port 9000
```

To typowy sposób konfigurowania serwerów: ten sam program działa u ciebie, w testach i w produkcji, a różni się tylko środowiskiem. Port, adres, ścieżka do bazy danych, poziom logowania czy klucze do usług zewnętrznych przekazuje się w zmiennych środowiskowych, a nie w kodzie. Kontenery i platformy chmurowe zakładają ten model, stąd w szablonie odczyt `PORT`.

Gdy zmiennych jest dużo, zapisuje się je w pliku `.env`:

```bash
# .env (tylko lokalnie, NIGDY w repozytorium)
PORT=9000
```

i wczytuje do powłoki przed uruchomieniem:

```bash
set -a; source .env; set +a
dart run bin/server.dart
```

`set -a` sprawia, że każda zmienna ustawiona przez `source` zostaje wyeksportowana do procesów potomnych, np. do serwera.

**Pułapka:** plik `.env` z hasłami czy kluczami API wpisany do repozytorium to jeden z najczęstszych wycieków sekretów. Dopisz `.env` do `.gitignore`, zanim utworzysz ten plik. Moduł 4.6 wraca do sekretów.

**Pułapka:** szablon parsuje port przez `int.parse`. Przy `PORT=abc` serwer kończy się nieobsłużonym wyjątkiem `FormatException` ze stosem wywołań. Działa to, ale komunikat jest nieczytelny dla kogoś, kto konfiguruje serwer. W module 0.3 tablica zadań dostanie konfigurację z walidacją i czytelnym błędem.

---

## 5. Adres nasłuchu i zajęte porty

Szablon nasłuchuje na `InternetAddress.anyIPv4`, czyli `0.0.0.0`: **na wszystkich interfejsach sieciowych**. Serwer odpowiada więc nie tylko tobie, ale każdemu, kto zna adres twojego komputera w sieci (w kawiarni, na konferencji, w biurze). Komentarz w szablonie wyjaśnia, skąd ten wybór: w kontenerze serwer musi nasłuchiwać na zewnętrznym interfejsie, inaczej nie da się do niego dotrzeć spoza kontenera.

W trakcie pracy bezpieczniej nasłuchiwać tylko na `InternetAddress.loopbackIPv4` (`127.0.0.1`), czyli tylko dla tego komputera. Adres warto czytać ze zmiennej `HOST` (ćwiczenie 3), żeby kontener czy serwer produkcyjny mógł ustawić `HOST=0.0.0.0`.

| Adres | Kto może się połączyć | Kiedy |
|-------|----------------------|-------|
| `127.0.0.1` (`loopbackIPv4`) | tylko ten komputer | praca lokalna, testy |
| `0.0.0.0` (`anyIPv4`) | każdy, kto dotrze do komputera przez sieć | kontener, serwer produkcyjny |

### Port zajęty

Uruchomienie drugiego serwera na zajętym porcie kończy się wyjątkiem:

```
Unhandled exception:
SocketException: Failed to create server socket (OS Error: Address already in use, errno = 48), address = 127.0.0.1, port = 8080
```

(`errno` zależy od systemu: na macOS to 48, na Linuksie 98.) Zwykle oznacza to, że w innym terminalu albo w tle działa poprzednia wersja serwera. Kto zajmuje port:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN          # macOS, Linux
```

```
COMMAND   PID  USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
dartvm  27980 kamil    9u  IPv4 0xa631429652bf5d18      0t0  TCP 127.0.0.1:8080 (LISTEN)
```

i zakończenie go poleceniem `kill 27980`. Na Windowsie: `netstat -ano | findstr :8080` i `taskkill /PID numer /F`.

**Pułapka: dwa serwery na jednym porcie.** Gorzej, gdy błędu **nie ma**. Na macOS serwer nasłuchujący na `0.0.0.0:8080` uruchomi się bez problemu, nawet gdy inny proces już nasłuchuje na `127.0.0.1:8080`, bo to formalnie różne adresy. `curl localhost:8080` trafi wtedy do **starego** procesu, który ma bardziej dopasowany adres. Objaw: zmieniasz kod, restartujesz serwer, dostajesz „Server listening on port 8080”, a odpowiedzi się nie zmieniają albo dostajesz `Route not found` dla nowej trasy. Gdy zmiany „nie działają”, a logi żądań w terminalu serwera milczą, sprawdź `lsof`.

---

## 6. Hot reload serwera

Restart serwera po każdej zmianie trwa kilka sekund i gubi stan w pamięci. Maszyna wirtualna Darta potrafi podmienić kod w działającym programie, tak jak hot reload we Flutterze. Na serwerze wymaga to dwóch rzeczy: uruchomienia z włączonym **VM service** (interfejsem do sterowania maszyną wirtualną) i kogoś, kto po zapisaniu pliku poprosi o przeładowanie. Tę drugą rolę pełni pakiet `hotreloader`.

```bash
dart pub add dev:hotreloader
```

Kod uruchamiający hot reload nie powinien trafić do produkcyjnej binarki, więc umieszczamy go w osobnym punkcie wejścia w katalogu `tool/`. Konwencja: `bin/` zawiera programy, które pakiet udostępnia, a `tool/` skrypty dla programistów.

Sam plik jest krótki. Importuje `bin/server.dart` z prefiksem `server`, żeby dostać się do jego funkcji `main`. Najpierw tworzy `HotReloader`, który zaczyna obserwować pliki, a potem uruchamia serwer dokładnie tak, jak zrobiłby to `dart run bin/server.dart`:

```dart nocheck
// Plik: proba/tool/dev.dart
import 'package:hotreloader/hotreloader.dart';

import '../bin/server.dart' as server;

Future<void> main(List<String> args) async {
  await HotReloader.create(
    onAfterReload: (ctx) => print('Hot reload: ${ctx.result.name}'),
  );
  server.main(args);
}
```

Uruchomienie:

```bash
dart run --enable-vm-service tool/dev.dart
```

```
The Dart VM service is listening on http://127.0.0.1:8181/5PgnSeuG0ck=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8181/5PgnSeuG0ck=/devtools/?uri=ws://127.0.0.1:8181/5PgnSeuG0ck=/ws
Server listening on port 8080
```

`hotreloader` obserwuje katalogi `bin/`, `lib/` i `test/`. Po zapisaniu zmiany w którymś z nich wypisze `Hot reload: Succeeded`, a kolejne żądania wykonają już nowy kod. Adres DevTools z drugiej linii otwiera w przeglądarce debugger i profiler działającego serwera.

### Czego hot reload nie przeładuje

Hot reload podmienia **kod funkcji**, ale nie wykonuje ponownie kodu, który już się wykonał. Zrób eksperyment: przy działającym `tool/dev.dart` zmień w `bin/server.dart` treść `Hello, World!` na `Witaj, świecie!` i jednocześnie dopisz nową trasę:

```dart nocheck
final _router = Router()
  ..get('/', _rootHandler)
  ..get('/echo/<message>', _echoHandler)
  ..get('/czas', (Request r) => Response.ok('${DateTime.now()}\n'));
```

Po zapisie:

```bash
curl localhost:8080/
curl localhost:8080/czas
```

```
Witaj, świecie!
Route not found
```

Zmiana w ciele `_rootHandler` zadziałała, a nowa trasa nie. `_router` to zmienna globalna, a jej inicjalizator (budowa routera) wykonał się raz, przy pierwszym użyciu. Hot reload nie wykonuje go ponownie, więc router dalej zna tylko dwie stare trasy. To samo dotyczy każdego stanu zbudowanego przy starcie: middleware w `Pipeline`, połączenia z bazą, konfiguracji.

Praktyczne zasady:

- **Zmiany w ciałach funkcji i metod** przeładowują się. To większość codziennej pracy.
- **Nowe trasy, middleware, zmiany w `main` i inicjalizatory globalne** wymagają restartu albo przebudowania handlera po przeładowaniu. W module 0.3 tablica zadań dostanie handler przebudowywany automatycznie po każdym hot reloadzie, więc ten problem zniknie.
- **Błąd składni** kończy się komunikatem `Hot reload: Failed` i serwer działa dalej ze **starym** kodem. Popraw błąd i zapisz plik ponownie.
- **Zmiany w `pubspec.yaml`** (nowe zależności) zawsze wymagają restartu.

W razie wątpliwości restart (`Ctrl+C` i ponowne uruchomienie) jest zawsze bezpieczny.

---

## 7. `sqlite3`: podgląd bazy z wiersza poleceń

Od modułu 3 tablica zadań trzyma dane w pliku SQLite. Program `sqlite3` pozwala zajrzeć do tego pliku bez pisania kodu: sprawdzić schemat, policzyć wiersze, poprawić dane w trakcie eksperymentów.

```bash
sqlite3 proba.db "create table notatki(id integer primary key, tresc text not null);
insert into notatki(tresc) values ('pierwsza'), ('druga');"
sqlite3 -box proba.db "select * from notatki;"
```

```
╭────┬──────────╮
│ id │  tresc   │
╞════╪══════════╡
│  1 │ pierwsza │
│  2 │ druga    │
╰────┴──────────╯
```

(Kształt ramek zależy od wersji `sqlite3`. Starsze wersje rysują proste linie.) Najprzydatniejsze polecenia:

| Polecenie | Co robi |
|-----------|---------|
| `sqlite3 plik.db` | tryb interaktywny; wyjście: `.quit` albo `Ctrl+D` |
| `.tables` | lista tabel |
| `.schema nazwa` | `CREATE TABLE` danej tabeli |
| `sqlite3 -box plik.db "select ..."` | wynik w czytelnej tabelce |
| `sqlite3 -json plik.db "select ..."` | wynik jako JSON |
| `.mode box` | przełącza tryb interaktywny na tabelki |

```bash
sqlite3 proba.db ".tables" ".schema notatki"
```

```
notatki
CREATE TABLE notatki(id integer primary key, tresc text not null);
```

**Pułapka:** `sqlite3` w systemie i SQLite używany przez program w Darcie to dwie osobne kopie biblioteki, zwykle w różnych wersjach. Funkcja SQL, która działa w CLI, może nie istnieć w wersji wbudowanej w program, i odwrotnie. Moduł 3.1 pokazuje, jak sprawdzić wersję, z której korzysta serwer.

---

## 8. Organizacja pracy: kilka terminali

Typowy układ podczas ćwiczeń to dwa, trzy terminale obok siebie:

| Terminal | Co w nim działa |
|----------|----------------|
| 1 | serwer (`dart run --enable-vm-service tool/dev.dart`) i jego logi |
| 2 | `curl` i klient CLI |
| 3 | od modułu 5: drugi klient, np. nasłuchujący zmian przez WebSocket |

W VS Code nowy terminal obok bieżącego otworzysz przyciskiem *Split Terminal* (albo `Cmd+\` na macOS, `Ctrl+Shift+5` na Windowsie i Linuksie). Pod koniec pracy zatrzymaj serwery przez `Ctrl+C`, a nie zamykając okno terminala w ciemno. Procesy pozostawione w tle to źródło pułapki z sekcji 5.

---

## Ściągawka

| Zadanie | Narzędzie / polecenie | Na co uważać |
|---------|----------------------|--------------|
| Nowy serwer | `dart create -t server-shelf nazwa` | Szablon nasłuchuje na **wszystkich** interfejsach sieciowych. |
| Uruchomienie | `dart run bin/server.dart` | Zatrzymanie: `Ctrl+C`. |
| Żądanie z podglądem odpowiedzi | `curl -i localhost:8080/` | `-i` pokazuje status i nagłówki; bez niego widać tylko treść. |
| Konfiguracja | `PORT=9000 dart run bin/server.dart` | Sekretów nie zapisuje się w kodzie ani w repozytorium. |
| Adres nasłuchu | `InternetAddress.loopbackIPv4` w trakcie pracy | `0.0.0.0` udostępnia serwer każdemu w twojej sieci. |
| Kto zajmuje port | `lsof -nP -iTCP:8080 -sTCP:LISTEN` | Stary, zapomniany serwer w tle to częsty powód „niewidocznych” zmian. |
| Hot reload | `package:hotreloader` + `dart run --enable-vm-service` | Inicjalizatory zmiennych globalnych **nie** wykonują się ponownie. |
| Podgląd bazy | `sqlite3 -box plik.db "select ..."` | Wersja SQLite w CLI może się różnić od tej w programie (moduł 3.1). |

---

## Podsumowanie

- Szablon `dart create -t server-shelf` daje działający serwer z routingiem, logowaniem i `Dockerfile`. Projekt `proba` służy jako brudnopis do przykładów.
- `curl -i` pokazuje surową odpowiedź HTTP (status, nagłówki, treść), czyli dokładnie to, co dostanie aplikacja.
- Konfigurację przekazuje się w zmiennych środowiskowych. Sekrety nie trafiają do kodu ani repozytorium.
- W trakcie pracy serwer nasłuchuje na `127.0.0.1`. `0.0.0.0` jest potrzebny w kontenerze i w produkcji. Gdy zmiany „nie działają”, sprawdź `lsof`, czy port nie jest zajęty przez stary proces.
- Hot reload (`hotreloader` + `--enable-vm-service`) podmienia kod funkcji, ale nie wykonuje ponownie inicjalizatorów zmiennych globalnych ani `main`.
- `sqlite3 -box plik.db "..."` to najszybszy podgląd bazy.

---

## Ćwiczenia

### Ćwiczenie 1: Co przeżyje hot reload? (Przewidź wynik)

Serwer działa przez `dart run --enable-vm-service tool/dev.dart` (tak jak w sekcji 6) z takim `bin/server.dart`:

```dart nocheck
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart';
import 'package:shelf_router/shelf_router.dart';

final powitanie = 'Hello';
var licznik = 0;

final _router = Router()..get('/', _rootHandler);

Response _rootHandler(Request req) {
  licznik++;
  return Response.ok('$powitanie #$licznik\n');
}

void main(List<String> args) async {
  final handler = Pipeline().addHandler(_router.call);
  final server = await serve(handler, InternetAddress.loopbackIPv4, 8080);
  print('Server listening on port ${server.port}');
}
```

Wykonujesz dwa razy `curl localhost:8080/`. Potem w pliku zmieniasz trzy rzeczy naraz: `'Hello'` na `'Cześć'`, `var licznik = 0;` na `var licznik = 100;` oraz `#$licznik` na `nr $licznik`. Zapisujesz, `hotreloader` wypisuje `Hot reload: Succeeded`. Co zwróci trzecie `curl localhost:8080/`?

<details><summary>Odpowiedź</summary>

```
Hello #1
Hello #2
Hello nr 3
```

Trzecia odpowiedź to `Hello nr 3`. Hot reload podmienił ciało `_rootHandler`, więc zmienił się format (`nr` zamiast `#`). Inicjalizatory `powitanie` i `licznik` wykonały się jednak przy pierwszym użyciu i nie są uruchamiane ponownie. `powitanie` dalej ma wartość `'Hello'`, a `licznik` zachował stan (2) i nie wrócił do 100. Zachowanie stanu to zaleta hot reloadu, a niewykonanie inicjalizatorów to cena tej zalety.

</details>

### Ćwiczenie 2: Zmiany, których nie widać (Znajdź błąd)

Ktoś pracuje nad serwerem z szablonu. Uruchamia go w terminalu, dodaje do `_router` nową trasę `/wersja`, zatrzymuje serwer `Ctrl+C`, uruchamia ponownie i widzi `Server listening on port 8080`. Mimo to `curl localhost:8080/wersja` zwraca `Route not found`, a w terminalu serwera **nie pojawia się żadna linia logu**. Co się dzieje i jak to sprawdzić?

<details><summary>Odpowiedź</summary>

Brak linii logu oznacza, że żądanie nie dotarło do serwera, który właśnie widzisz. Najpewniej wcześniej działał inny serwer na `127.0.0.1:8080`, np. uruchomiony w tle albo w zapomnianym terminalu. Nowy serwer z szablonu nasłuchuje na `0.0.0.0:8080` i na macOS uruchamia się bez błędu, ale `curl localhost:8080` trafia do starego procesu, który nie zna trasy `/wersja`.

Sprawdzenie i naprawa:

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN   # pokaże dwa procesy dartvm
kill <PID starego procesu>
```

Długofalowo pomaga nasłuchiwanie na `127.0.0.1` w trakcie pracy (ćwiczenie 3). Dwa serwery na tym samym adresie i porcie dają od razu błąd `Address already in use` zamiast cichego przechwytywania żądań.

</details>

### Ćwiczenie 3: Bezpieczniejszy szablon (Zadanie)

Zmień `bin/server.dart` w projekcie `proba`:

1. Adres nasłuchu czytaj ze zmiennej `HOST`. Gdy jej nie ma albo nie jest poprawnym adresem IP, nasłuchuj na `127.0.0.1`.
2. Dodaj trasę `GET /health`, która zwraca `ok`.
3. Komunikat startowy niech pokazuje adres i port, np. `Server listening on 127.0.0.1:8080`.

Sprawdź oba warianty: `dart run bin/server.dart` oraz `HOST=0.0.0.0 PORT=9000 dart run bin/server.dart`, i porównaj wynik `lsof`.

<details><summary>Rozwiązanie</summary>

```dart nocheck
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart';
import 'package:shelf_router/shelf_router.dart';

// Configure routes.
final _router = Router()
  ..get('/', _rootHandler)
  ..get('/echo/<message>', _echoHandler)
  ..get('/health', _healthHandler);

Response _rootHandler(Request req) {
  return Response.ok('Hello, World!\n');
}

Response _echoHandler(Request request) {
  final message = request.params['message'];
  return Response.ok('$message\n');
}

Response _healthHandler(Request request) => Response.ok('ok\n');

void main(List<String> args) async {
  // Domyślnie tylko ten komputer; HOST=0.0.0.0 otwiera serwer na sieć.
  final ip =
      InternetAddress.tryParse(Platform.environment['HOST'] ?? '') ??
      InternetAddress.loopbackIPv4;

  // Configure a pipeline that logs requests.
  final handler = Pipeline()
      .addMiddleware(logRequests())
      .addHandler(_router.call);

  // For running in containers, we respect the PORT environment variable.
  final port = int.parse(Platform.environment['PORT'] ?? '8080');
  final server = await serve(handler, ip, port);
  print('Server listening on ${server.address.address}:${server.port}');
}
```

```bash
dart run bin/server.dart                       # Server listening on 127.0.0.1:8080
HOST=0.0.0.0 PORT=9000 dart run bin/server.dart  # Server listening on 0.0.0.0:9000
lsof -nP -iTCP -sTCP:LISTEN | grep dartvm
```

```
dartvm    28612 kamil    9u  IPv4 0x1712e11bc56d354f      0t0  TCP 127.0.0.1:8080 (LISTEN)
dartvm    28614 kamil    9u  IPv4  0xff61c240693b36d      0t0  TCP *:9000 (LISTEN)
```

`*:9000` oznacza wszystkie interfejsy. Pod tym portem serwer jest osiągalny z sieci, pod `8080` tylko lokalnie. `InternetAddress.tryParse('')` zwraca `null`, więc brak zmiennej i pusta zmienna dają ten sam, bezpieczny wynik.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Backend w Darcie w pigułce](01-backend-w-pigulce.md) · **Następny moduł:** [Monorepo i wspólny kod](03-monorepo-i-wspolny-kod.md) · [Spis treści](../README.md)
