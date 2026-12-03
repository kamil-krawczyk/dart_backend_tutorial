---
id: "9.2"
title: "Podłączenie aplikacji Flutter"
difficulty: "intermediate"
section: "09-capstone"
prerequisites:
  - "Backend tablicy zadań"
---

# 9.2 Podłączenie aplikacji Flutter *(opcjonalny)*

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Backend tablicy zadań](01-backend.md), zainstalowany Flutter
- **Cele nauki:**
  1. Dodać aplikację Flutter do workspace i korzystać z pakietu wspólnego bez kopiowania kodu
  2. Połączyć się z serwerem HTTPS z lokalnym CA na desktopie i rozumieć, dlaczego w przeglądarce wygląda to inaczej
  3. Pokazywać dane na żywo z `LiveWatcher` i bronić się przed nadpisaniem nowszych danych starszymi
  4. Ominąć pułapki: sandbox macOS, kolizje nazw, przekazywanie konfiguracji przy budowaniu, CORS
  5. Testować ekrany bez serwera, a połączenie bez okna

---

## 1. Aplikacja w workspace

Ten samouczek zakłada pracę na jednym komputerze, bez telefonu i emulatora. Flutter tworzy aplikacje desktopowe (macOS, Windows, Linux) i webowe z tego samego kodu co mobilne. Klient API, obserwator na żywo i synchronizacja z `taskboard_shared` działają w nich tak samo jak w CLI.

Aplikacja powstaje poleceniem `flutter create` i dołącza do workspace:

```bash
cd packages
flutter create --platforms=macos,web --org pl.example.taskboard \
  --project-name taskboard_app --empty taskboard_app
```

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
  - packages/taskboard_app

dev_dependencies:
  lints: ^6.0.0
```

```yaml
# Plik: packages/taskboard_app/pubspec.yaml
name: taskboard_app
description: Aplikacja Flutter (desktop i web) do tablicy zadań.
publish_to: none
# Wersja wysyłana w x-app-version (moduł 6.1); po + numer kompilacji.
version: 1.2.0+1
resolution: workspace

environment:
  sdk: ^3.14.0

dependencies:
  flutter:
    sdk: flutter
  http: ^1.6.0
  material_ui: ^1.1.0
  taskboard_shared: ^0.1.0
  web_socket_channel: ^3.0.3

dev_dependencies:
  flutter_lints: ^6.0.0
  flutter_test:
    sdk: flutter
  stream_channel: ^2.1.4

flutter:
  uses-material-design: true
```

Od dodania pakietu z Flutterem zależności całego workspace najpewniej pobiera się przez `flutter pub get`. `dart pub get` też zadziała, ale tylko gdy `dart` pochodzi z instalacji Fluttera (jak na maszynie, na której powstał ten samouczek). Osobno zainstalowany Dart SDK nie rozwiąże zależności `sdk: flutter`. Pozostałe polecenia (`dart test` w pakietach serwera, `dart analyze`) działają jak dotąd.

> **Pułapka:** w nowszych wersjach Fluttera widżety Material są w osobnym pakiecie `material_ui` (szablon `flutter create` dodaje go sam), a nie w `package:flutter/material.dart`. Przykłady z internetu sprzed tej zmiany trzeba dostosować o jeden import.

### Co zbudujemy

Aplikacja jest mała: dziesięć plików, z czego część to testy i narzędzia. Prawie cała logika rozmowy z serwerem jest już gotowa w `taskboard_shared`, więc kod aplikacji to głównie połączenie i ekrany:

1. **Połączenie** (sekcja 2): klient HTTP i otwieranie WebSocketu, osobno dla desktopu (z naszym CA) i przeglądarki, oraz konfiguracja przekazywana przy budowaniu.
2. **Ekrany** (sekcja 3): logowanie, lista projektów i zadania projektu z aktualizacjami na żywo.
3. **Testy widżetów** (sekcja 4): cała aplikacja na atrapach serwera HTTP i kanału na żywo.
4. **Budowanie** (sekcja 5): uprawnienia macOS, sprawdzenie połączenia bez okna i wersja webowa.

Tak łączą się pliki aplikacji z pakietem wspólnym:

```mermaid
flowchart TB
    M["main.dart:<br/>adres serwera, CA, appVersion"] --> C["createConnection<br/>connection.dart"]
    C -->|"desktop"| IO["connection_io.dart:<br/>SecurityContext z naszym CA"]
    C -->|"przeglądarka"| WEB["connection_web.dart:<br/>zaufanie przeglądarki"]
    M -->|"client"| API["TaskboardApi<br/>z taskboard_shared"]
    M -->|"api i connect"| APP["TaskboardApp<br/>app.dart"]
    APP --> L["LoginScreen"]
    L --> P["ProjectsScreen"]
    P --> T["TasksScreen"]
    T -->|"connect"| W["LiveWatcher<br/>z taskboard_shared"]
```

Wynik `createConnection` ma dwie części i każda trafia gdzie indziej: klient HTTP do `TaskboardApi`, a funkcja `connect` przez kolejne ekrany aż do `LiveWatcher` na ekranie zadań. Tokeny nie przechodzą przez ekrany wcale. Po `login` przechowuje je sam `TaskboardApi` w swoim `TokenStore` (tu domyślny `MemoryTokenStore`), dokłada do żądań i odświeża, a `LiveWatcher` bierze z niego token do wiadomości `authenticate`.

## 2. Połączenie zależne od platformy

Na desktopie aplikacja działa na maszynie wirtualnej Darta z `dart:io`, więc może sama zdecydować, którym certyfikatom ufać. Robi to tak jak CLI w module 4.1: dokłada nasze CA do `SecurityContext`. W przeglądarce `dart:io` nie istnieje, a o zaufaniu do certyfikatu decyduje przeglądarka i system. Kod różni się więc między platformami. Import warunkowy wybiera plik w czasie kompilacji.

Plik `connection.dart` to wspólne wejście dla reszty aplikacji. Zawiera:

- **import warunkowy**: domyślnie `connection_web.dart`, a tam, gdzie istnieje `dart:io` (`dart.library.io`), `connection_io.dart`; oba pliki mają funkcję o tej samej nazwie i sygnaturze,
- **typ `Connection`**: rekord z klientem HTTP i funkcją otwierającą WebSocket,
- **funkcję `createConnection`**, którą woła `main.dart` i która przekazuje wywołanie do wybranego pliku.

```dart nocheck
// Plik: packages/taskboard_app/lib/src/connection.dart
import 'package:http/http.dart' as http;
import 'package:web_socket_channel/web_socket_channel.dart';

// Import warunkowy: w przeglądarce nie ma dart:io, więc wersja dla VM
// (desktop) trafia do aplikacji tylko tam, gdzie dart:io istnieje.
import 'connection_web.dart'
    if (dart.library.io) 'connection_io.dart'
    as platform;

/// Jak aplikacja łączy się z serwerem: klient HTTP dla `TaskboardApi`
/// i funkcja otwierająca WebSocket dla `LiveWatcher`.
typedef Connection = ({
  http.Client client,
  WebSocketChannel Function(Uri) connect,
});

/// [trustedCa]: certyfikat lokalnego CA (PEM) z modułu 4.1. Na desktopie
/// aplikacja ufa mu sama; przeglądarka korzysta z zaufania systemu.
Connection createConnection({String trustedCa = ''}) =>
    platform.createConnection(trustedCa);
```

Wersja desktopowa robi to samo co CLI z opcją `--ca` (moduł 4.1). `SecurityContext(withTrustedRoots: true)` zachowuje zaufanie do zwykłych certyfikatów z systemu i dokłada nasze CA. Funkcja `httpClient()` tworzy takiego klienta i jest używana dwa razy: dla zapytań REST (`IOClient`) i dla WebSocketu (`IOWebSocketChannel.connect` z `customClient`). Bez podanego CA powstaje zwykły `HttpClient`.

```dart nocheck
// Plik: packages/taskboard_app/lib/src/connection_io.dart
import 'dart:convert';
import 'dart:io';

import 'package:http/io_client.dart';
import 'package:web_socket_channel/io.dart';

import 'connection.dart';

Connection createConnection(String trustedCa) {
  HttpClient httpClient() {
    if (trustedCa.isEmpty) return HttpClient();
    final context = SecurityContext(withTrustedRoots: true)
      ..setTrustedCertificatesBytes(utf8.encode(trustedCa));
    return HttpClient(context: context);
  }

  return (
    client: IOClient(httpClient()),
    // LiveWatcher łączy się domyślnie przez WebSocketChannel.connect,
    // który nie zna naszego CA: podajemy własne połączenie.
    connect: (Uri uri) =>
        IOWebSocketChannel.connect(uri, customClient: httpClient()),
  );
}
```

Wersja webowa nie ma czego konfigurować: zwykły `http.Client` i `WebSocketChannel.connect`, które w przeglądarce korzystają z jej mechanizmów.

```dart nocheck
// Plik: packages/taskboard_app/lib/src/connection_web.dart
import 'package:http/http.dart' as http;
import 'package:web_socket_channel/web_socket_channel.dart';

import 'connection.dart';

/// W przeglądarce o zaufaniu do certyfikatu decyduje przeglądarka
/// (i system), a nie aplikacja: [trustedCa] nie ma tu zastosowania.
Connection createConnection(String trustedCa) =>
    (client: http.Client(), connect: WebSocketChannel.connect);
```

> **Pułapka:** `LiveWatcher` domyślnie łączy się przez `WebSocketChannel.connect`, który na desktopie używa zwykłego `HttpClient`, bez naszego CA. Klient HTTP z własnym `SecurityContext` nie wystarczy: zapytania REST działałyby, a kanał na żywo kończyłby się błędem certyfikatu. Dlatego `Connection` niesie dwie rzeczy: klienta HTTP i funkcję `connect` dla obserwatora (parametr z modułu 5.4).

### Konfiguracja przy budowaniu

Adres serwera i certyfikat CA trafiają do aplikacji przez `--dart-define`, czyli stałe znane w czasie kompilacji (`String.fromEnvironment`). Pierwsza wersja przekazywała PEM wprost: `--dart-define=TASKBOARD_CA="$(cat ca.crt)"`. `flutter build web` to przyjęło, ale `flutter build macos` zakończył się błędem:

```
Error: Error when reading '-DTASKBOARD_CA=-----BEGIN%20CERTIFICATE-----%0AMIIBaTCC...': No such file or directory
Target kernel_snapshot_program failed: Exception
** BUILD FAILED **
```

Budowanie na macOS przechodzi przez Xcode, który przekazuje stałe dalej zakodowane jak w adresie URL, i wartość ze spacjami oraz znakami nowej linii zostaje wzięta za nazwę pliku. Rozwiązanie: PEM w base64, w jednej linii, w pliku dla `--dart-define-from-file`:

```
#!/usr/bin/env bash
# Plik: packages/taskboard_app/tool/local_config.sh
# Tworzy local.json dla --dart-define-from-file: adres serwera i lokalne
# CA (moduł 4.1) jako base64 w jednej linii. Wartości ze spacjami
# i znakami nowej linii psują budowanie na macOS.
set -euo pipefail
cd "$(dirname "$0")/.."
ca=../taskboard_server/certs/ca.crt
[ -f "$ca" ] || { echo "Brak $ca: uruchom najpierw tool/start_https.sh serwera"; exit 1; }
jq -n --arg server "${1:-https://localhost:8443}" \
      --arg ca "$(base64 < "$ca" | tr -d '\n')" \
      '{TASKBOARD_SERVER: $server, TASKBOARD_CA: $ca}' > local.json
echo "Zapisano local.json"
```

```bash
bash tool/local_config.sh        # → local.json (dopisz go do .gitignore aplikacji)
flutter run -d macos --dart-define-from-file=local.json
```

`main.dart` składa wszystko w całość. Odczytuje stałe z czasu budowania (`TASKBOARD_SERVER`, `TASKBOARD_CA`), dekoduje CA z base64 z powrotem do PEM, tworzy połączenie i `TaskboardApi` z wersją aplikacji (nagłówek `x-app-version`, moduł 6.1), a na koniec uruchamia `TaskboardApp`. Bez `TASKBOARD_CA` stała jest pustym napisem, po dekodowaniu też pustym, i `connection_io.dart` nie dokłada żadnego CA.

```dart nocheck
// Plik: packages/taskboard_app/lib/main.dart
import 'dart:convert';

import 'package:material_ui/material_ui.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'src/app.dart';
import 'src/connection.dart';

/// Adres serwera i certyfikat lokalnego CA (PEM zakodowany w base64,
/// w jednej linii) przekazywane przy budowaniu z pliku local.json:
///   flutter run -d macos --dart-define-from-file=local.json
const server = String.fromEnvironment(
  'TASKBOARD_SERVER',
  defaultValue: 'https://localhost:8443',
);
const trustedCaBase64 = String.fromEnvironment('TASKBOARD_CA');

/// Wersja aplikacji dla nagłówka x-app-version (moduł 6.1): ta sama co
/// `version` w pubspec.yaml, bez numeru kompilacji.
const appVersion = '1.2.0';

void main() {
  final connection = createConnection(
    trustedCa: utf8.decode(base64.decode(trustedCaBase64)),
  );
  final api = TaskboardApi(
    Uri.parse(server),
    client: connection.client,
    appVersion: appVersion,
  );
  runApp(TaskboardApp(api: api, connect: connection.connect));
}
```

## 3. Ekrany

Trzy ekrany bez dodatkowych pakietów do zarządzania stanem: logowanie, projekty i zadania. W prawdziwej aplikacji warto sięgnąć po Riverpod, Bloc czy podobne narzędzie, ale tu chodzi o współpracę z backendem, a nie o architekturę interfejsu. Każdy ekran dostaje w konstruktorze `api` i `connect` i przekazuje je dalej, do następnego.

`app.dart` zawiera to, czego używają wszystkie ekrany:

- **`TaskboardApp`**: korzeń aplikacji z motywem i ekranem logowania na start,
- **typ `Connect`**: funkcja otwierająca WebSocket (ta sama sygnatura co pole `connect` w `Connection`),
- **`showError`**: zamienia wyjątek na komunikat dla użytkownika. `ApiException` pokazuje opis z Problem Details, błąd sieci (`http.ClientException`) daje „Brak połączenia z serwerem”,
- **`showUpgradeRequired`**: okno bez przycisków, którego nie zamknie kliknięcie obok (`barrierDismissible: false`), dla zbyt starej wersji aplikacji (moduł 6.1).

```dart nocheck
// Plik: packages/taskboard_app/lib/src/app.dart
import 'package:http/http.dart' as http;
import 'package:material_ui/material_ui.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import 'login_screen.dart';

typedef Connect = WebSocketChannel Function(Uri);

class TaskboardApp extends StatelessWidget {
  final TaskboardApi api;
  final Connect connect;

  const TaskboardApp({super.key, required this.api, required this.connect});

  @override
  Widget build(BuildContext context) => MaterialApp(
    title: 'Tablica zadań',
    theme: ThemeData(colorSchemeSeed: Colors.indigo),
    home: LoginScreen(api: api, connect: connect),
  );
}

/// Błąd API albo sieci jako komunikat dla użytkownika. Za stara wersja
/// aplikacji (moduł 6.1) dostaje okno z prośbą o aktualizację.
void showError(BuildContext context, Object error) {
  if (error is ApiException && error.upgradeRequired) {
    showUpgradeRequired(context);
    return;
  }
  final message = switch (error) {
    ApiException(:final problem) => problem.detail ?? problem.title,
    http.ClientException() => 'Brak połączenia z serwerem',
    _ => 'Coś poszło nie tak',
  };
  ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(message)));
}

void showUpgradeRequired(BuildContext context) => showDialog<void>(
  context: context,
  barrierDismissible: false,
  builder: (_) => const AlertDialog(
    title: Text('Wymagana aktualizacja'),
    content: Text('Ta wersja aplikacji nie jest już obsługiwana.'),
  ),
);
```

Ekran logowania wywołuje `api.login` z nazwą urządzenia, np. `Flutter (macOS)` albo `Flutter (web)`. Ta nazwa pojawi się na liście sesji (`taskboard_client sessions`, moduł 4.3). Po udanym logowaniu `pushReplacement` zastępuje ekran logowania listą projektów, więc przycisk „wstecz” do niego nie wraca. Sprawdzenia `mounted` po każdym `await` chronią przed użyciem `context` ekranu, który w międzyczasie zniknął.

```dart nocheck
// Plik: packages/taskboard_app/lib/src/login_screen.dart
import 'package:flutter/foundation.dart';
import 'package:material_ui/material_ui.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'app.dart';
import 'projects_screen.dart';

class LoginScreen extends StatefulWidget {
  final TaskboardApi api;
  final Connect connect;

  const LoginScreen({super.key, required this.api, required this.connect});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final _email = TextEditingController();
  final _password = TextEditingController();
  var _busy = false;

  Future<void> _login() async {
    setState(() => _busy = true);
    try {
      await widget.api.login(
        LoginRequest(
          Credentials(email: _email.text.trim(), password: _password.text),
          device: 'Flutter (${kIsWeb ? 'web' : defaultTargetPlatform.name})',
        ),
      );
      if (!mounted) return;
      await Navigator.of(context).pushReplacement(
        MaterialPageRoute<void>(
          builder: (_) =>
              ProjectsScreen(api: widget.api, connect: widget.connect),
        ),
      );
    } catch (e) {
      if (mounted) showError(context, e);
    } finally {
      if (mounted) setState(() => _busy = false);
    }
  }

  @override
  void dispose() {
    _email.dispose();
    _password.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(title: const Text('Logowanie')),
    body: Center(
      child: ConstrainedBox(
        constraints: const BoxConstraints(maxWidth: 360),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(
              key: const Key('email'),
              controller: _email,
              decoration: const InputDecoration(labelText: 'E-mail'),
              keyboardType: TextInputType.emailAddress,
            ),
            TextField(
              key: const Key('password'),
              controller: _password,
              decoration: const InputDecoration(labelText: 'Hasło'),
              obscureText: true,
              onSubmitted: (_) => _login(),
            ),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: _busy ? null : _login,
              child: const Text('Zaloguj'),
            ),
          ],
        ),
      ),
    ),
  );
}
```

Lista projektów to `FutureBuilder` nad `api.listProjects()`. Wzorce na `AsyncSnapshot` rozróżniają trzy stany: dane, błąd i oczekiwanie. Pociągnięcie listy w dół (`RefreshIndicator`) pobiera ją jeszcze raz. Wylogowanie wraca do ekranu logowania nawet wtedy, gdy serwer jest nieosiągalny, bo `logout` usuwa tokeny lokalnie w każdym przypadku.

```dart nocheck
// Plik: packages/taskboard_app/lib/src/projects_screen.dart
import 'package:material_ui/material_ui.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'app.dart';
import 'login_screen.dart';
import 'tasks_screen.dart';

class ProjectsScreen extends StatefulWidget {
  final TaskboardApi api;
  final Connect connect;

  const ProjectsScreen({super.key, required this.api, required this.connect});

  @override
  State<ProjectsScreen> createState() => _ProjectsScreenState();
}

class _ProjectsScreenState extends State<ProjectsScreen> {
  late Future<List<Project>> _projects = widget.api.listProjects();

  Future<void> _logout() async {
    try {
      await widget.api.logout();
    } catch (_) {
      // Wylogowanie lokalne i tak następuje: tokeny są już usunięte.
    }
    if (!mounted) return;
    await Navigator.of(context).pushReplacement(
      MaterialPageRoute<void>(
        builder: (_) => LoginScreen(api: widget.api, connect: widget.connect),
      ),
    );
  }

  @override
  Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Projekty'),
      actions: [
        IconButton(
          tooltip: 'Wyloguj',
          icon: const Icon(Icons.logout),
          onPressed: _logout,
        ),
      ],
    ),
    body: FutureBuilder(
      future: _projects,
      builder: (context, snapshot) => switch (snapshot) {
        AsyncSnapshot(:final List<Project> data) => RefreshIndicator(
          onRefresh: () async {
            setState(() => _projects = widget.api.listProjects());
            await _projects;
          },
          child: ListView(
            children: [
              for (final project in data)
                ListTile(
                  title: Text(project.name),
                  subtitle: Text('rola: ${project.role.name}'),
                  onTap: () => Navigator.of(context).push(
                    MaterialPageRoute<void>(
                      builder: (_) => TasksScreen(
                        api: widget.api,
                        connect: widget.connect,
                        project: project,
                      ),
                    ),
                  ),
                ),
            ],
          ),
        ),
        AsyncSnapshot(:final Object error) => Center(child: Text('$error')),
        _ => const Center(child: CircularProgressIndicator()),
      },
    ),
  );
}
```

Ekran zadań łączy wszystko z części 5 kursu (moduły 5.3–5.4) i modułu 6.1: stan początkowy z REST, potem zdarzenia z `LiveWatcher`, ikonę stanu połączenia, ponowne pobranie przy `LiveResyncNeeded`, powrót do logowania przy `LiveSessionEnded` i okno przy `LiveUpgradeRequired`. Odznaczenie wysyła wersję zadania, a konflikt (`409`, moduł 3.4) kończy się odświeżeniem listy i komunikatem.

Stan ekranu to mapa zadań `_tasks` (klucz: identyfikator) i flaga `_live` dla ikony połączenia. Najważniejsze miejsca w pliku:

- **`initState` i `dispose`**: obserwator żyje tyle co ekran. Powstaje z funkcją `connect` z sekcji 2, a przy zamknięciu ekranu jest zatrzymywany (moduł 5.4).
- **`_reload`**: pełna lista z REST. Przy starcie ekranu, przy `LiveResyncNeeded` i po konflikcie.
- **`_put`**: jedyne miejsce, które zapisuje zadanie w mapie, i to tylko wtedy, gdy nie mamy już nowszej wersji (pułapka pod kodem).
- **`_onUpdate`**: `switch` po wszystkich zdarzeniach obserwatora. `LiveUpdate` jest klasą zapieczętowaną, więc kompilator pilnuje, żeby żadnego nie pominąć.
- **`_add` i `_toggle`**: zmiany przez REST. Odpowiedź serwera od razu trafia do `_put`, a to samo zdarzenie przyjdzie chwilę później kanałem na żywo.

Dane przychodzą dwiema drogami, które nie czekają na siebie nawzajem:

```mermaid
sequenceDiagram
    participant E as TasksScreen
    participant A as TaskboardApi
    participant W as LiveWatcher
    participant S as serwer
    E->>W: initState: nowy obserwator
    E->>A: _reload: listTasks
    W->>S: WebSocket: authenticate, subscribe
    S-->>W: taskChanged
    W-->>E: LiveTaskChanged
    Note over E: _put zapisuje zadanie
    A-->>E: lista zadań z REST
    Note over E: _put dla każdego zadania:<br/>starsza wersja nie nadpisze nowszej
    S-->>W: resyncRequired
    W-->>E: LiveResyncNeeded
    E->>A: _reload
```

Trzy metody niosą całą logikę. `_put` pilnuje, żeby starsza wersja nie nadpisała nowszej:

```dart nocheck
  /// Zapisuje zadanie, chyba że mamy już nowszą wersję. Odpowiedź REST
  /// i zdarzenie na żywo przychodzą w dowolnej kolejności: starsza wersja
  /// nie może nadpisać nowszej.
  void _put(Task task) {
    if ((_tasks[task.id]?.version ?? 0) <= task.version) _tasks[task.id] = task;
  }
```

`_onUpdate` rozdziela zdarzenia obserwatora. Każda gałąź odpowiada jednej sytuacji z modułów 5.4 i 6.1: połączenie gotowe albo zerwane, zmiana zadania, luka w historii, koniec sesji, za stara aplikacja. `task == null` w `TaskChanged` oznacza usunięcie zadania:

```dart nocheck
  void _onUpdate(LiveUpdate update) {
    switch (update) {
      case LiveConnected():
        setState(() => _live = true);
      case LiveTaskChanged(event: TaskChanged(:final taskId, :final task)):
        setState(() => task == null ? _tasks.remove(taskId) : _put(task));
      case LiveResyncNeeded():
        _reload();
      case LiveDisconnected():
        setState(() => _live = false);
      case LiveSessionEnded():
        Navigator.of(context).pushAndRemoveUntil(
          MaterialPageRoute<void>(
            builder: (_) => LoginScreen(api: _api, connect: widget.connect),
          ),
          (_) => false,
        );
      case LiveUpgradeRequired():
        showUpgradeRequired(context);
    }
  }
```

`_toggle` wysyła zmianę razem z wersją, którą widział użytkownik. `409` nie jest tu błędem do pokazania, tylko sygnałem, że ekran ma nieaktualne dane:

```dart nocheck
  Future<void> _toggle(Task task) async {
    try {
      final updated = await _api.updateTask(
        task.id,
        TaskPatch(done: !task.done, version: task.version),
      );
      setState(() => _put(updated));
    } catch (e) {
      if (e is ApiException && e.status == 409) {
        // Ktoś zmienił zadanie przed nami (moduł 3.4): pokazujemy aktualny
        // stan, a użytkownik zdecyduje jeszcze raz.
        await _reload();
        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(content: Text('Ktoś właśnie zmienił to zadanie')),
          );
        }
      } else if (mounted) {
        showError(context, e);
      }
    }
  }
```

Reszta pliku to `initState`, `dispose`, `_reload`, `_add` i `build` z polem nowego zadania (tylko dla ról z prawem edycji) i listą `CheckboxListTile`.

<details><summary>Pełny plik: <code>packages/taskboard_app/lib/src/tasks_screen.dart</code> (190 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_app/lib/src/tasks_screen.dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'app.dart';
import 'login_screen.dart';

/// Zadania projektu: stan z REST, potem zmiany na żywo (moduły 5.3–5.4).
class TasksScreen extends StatefulWidget {
  final TaskboardApi api;
  final Connect connect;
  final Project project;

  const TasksScreen({
    super.key,
    required this.api,
    required this.connect,
    required this.project,
  });

  @override
  State<TasksScreen> createState() => _TasksScreenState();
}

class _TasksScreenState extends State<TasksScreen> {
  final _tasks = <int, Task>{};
  final _newTitle = TextEditingController();
  late final LiveWatcher _watcher;
  StreamSubscription<LiveUpdate>? _updates;
  var _live = false;

  TaskboardApi get _api => widget.api;

  @override
  void initState() {
    super.initState();
    _watcher = LiveWatcher(_api, widget.project.id, connect: widget.connect);
    _updates = _watcher.updates.listen(_onUpdate);
    _reload();
  }

  @override
  void dispose() {
    _updates?.cancel();
    _watcher.stop();
    _newTitle.dispose();
    super.dispose();
  }

  Future<void> _reload() async {
    try {
      final page = await _api.listTasks(widget.project.id, limit: 100);
      if (!mounted) return;
      setState(() {
        _tasks.clear();
        page.items.forEach(_put);
      });
    } catch (e) {
      if (mounted) showError(context, e);
    }
  }

  /// Zapisuje zadanie, chyba że mamy już nowszą wersję. Odpowiedź REST
  /// i zdarzenie na żywo przychodzą w dowolnej kolejności: starsza wersja
  /// nie może nadpisać nowszej.
  void _put(Task task) {
    if ((_tasks[task.id]?.version ?? 0) <= task.version) _tasks[task.id] = task;
  }

  void _onUpdate(LiveUpdate update) {
    switch (update) {
      case LiveConnected():
        setState(() => _live = true);
      case LiveTaskChanged(event: TaskChanged(:final taskId, :final task)):
        setState(() => task == null ? _tasks.remove(taskId) : _put(task));
      case LiveResyncNeeded():
        _reload();
      case LiveDisconnected():
        setState(() => _live = false);
      case LiveSessionEnded():
        Navigator.of(context).pushAndRemoveUntil(
          MaterialPageRoute<void>(
            builder: (_) => LoginScreen(api: _api, connect: widget.connect),
          ),
          (_) => false,
        );
      case LiveUpgradeRequired():
        showUpgradeRequired(context);
    }
  }

  Future<void> _add() async {
    final title = _newTitle.text.trim();
    if (title.isEmpty) return;
    try {
      final task = await _api.createTask(
        widget.project.id,
        NewTask(title: title),
      );
      _newTitle.clear();
      setState(() => _put(task));
    } catch (e) {
      if (mounted) showError(context, e);
    }
  }

  Future<void> _toggle(Task task) async {
    try {
      final updated = await _api.updateTask(
        task.id,
        TaskPatch(done: !task.done, version: task.version),
      );
      setState(() => _put(updated));
    } catch (e) {
      if (e is ApiException && e.status == 409) {
        // Ktoś zmienił zadanie przed nami (moduł 3.4): pokazujemy aktualny
        // stan, a użytkownik zdecyduje jeszcze raz.
        await _reload();
        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(content: Text('Ktoś właśnie zmienił to zadanie')),
          );
        }
      } else if (mounted) {
        showError(context, e);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    final tasks = _tasks.values.toList()..sort((a, b) => a.id.compareTo(b.id));
    final canEdit = widget.project.role.includes(ProjectRole.editor);
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.project.name),
        actions: [
          Padding(
            padding: const EdgeInsets.all(16),
            child: Icon(
              _live ? Icons.cloud_done : Icons.cloud_off,
              semanticLabel: _live ? 'na żywo' : 'łączenie',
            ),
          ),
        ],
      ),
      body: Column(
        children: [
          if (canEdit)
            Padding(
              padding: const EdgeInsets.all(8),
              child: Row(
                children: [
                  Expanded(
                    child: TextField(
                      key: const Key('new-task'),
                      controller: _newTitle,
                      decoration: const InputDecoration(
                        labelText: 'Nowe zadanie',
                      ),
                      onSubmitted: (_) => _add(),
                    ),
                  ),
                  IconButton(
                    tooltip: 'Dodaj',
                    icon: const Icon(Icons.add),
                    onPressed: _add,
                  ),
                ],
              ),
            ),
          Expanded(
            child: ListView(
              children: [
                for (final task in tasks)
                  CheckboxListTile(
                    value: task.done,
                    title: Text(task.title),
                    onChanged: canEdit ? (_) => _toggle(task) : null,
                  ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

</details>

> **Pułapka:** odpowiedź `GET /tasks` i zdarzenia na żywo przychodzą w dowolnej kolejności. Gdy lista z REST dotrze **po** zdarzeniu z nowszą wersją zadania, zwykłe przypisanie nadpisałoby nowsze dane starszymi. `_put` porównuje wersje (`version` z modułu 3.4) i nigdy się nie cofa. Test „starsza wersja z kanału nie nadpisuje nowszej” pilnuje tego z drugiej strony: spóźnione zdarzenie z wersją 1 nie zmienia zadania w wersji 2. Bez sprawdzenia wersji:
>
> ```
> 00:01 +1 -1: starsza wersja z kanału nie nadpisuje nowszej [E]
> ```

## 4. Testy bez serwera

Testy widżetów (`flutter test`) nie mogą łączyć się z siecią: `flutter_test` podmienia `HttpClient` na atrapę, która każdemu żądaniu odpowiada `400`. Zamiast serwera dostają więc atrapy w stylu modułu 7.1: `MockClient` z kilkoma endpointami i `FakeLiveServer`, czyli kanał WebSocket w pamięci, który odgrywa protokół (`welcome` → `authenticated` → `subscribed`), a test dokłada zdarzenia.

Plik testów ma cztery części:

- **`FakeLiveServer` i `_Sink`**: kanał WebSocket w pamięci. Wiadomości od klienta trafiają do `_fromClient`, który odpowiada jak serwer, a metoda `serverSends` pozwala testowi wysłać dowolne zdarzenie.
- **`_task`**: skrót do budowania zadań w różnych wersjach.
- **`fakeServer`**: `MockClient` z pakietu `http`, który obsługuje logowanie, listę projektów, listę zadań i `PATCH` z kontrolą wersji. Z `statusForEverything: 426` każde żądanie kończy się błędem „za stara aplikacja”.
- **trzy testy**: pełna ścieżka od złego hasła do zmiany na żywo, kolejność wersji (pułapka z sekcji 3) i okno aktualizacji.

Funkcja `app` w `main` buduje `TaskboardApp` tak jak `main.dart`, tylko z atrapami: `MockClient` zamiast klienta HTTP i `FakeLiveServer` zamiast prawdziwego połączenia w `connect`. Przy okazji zapamiętuje ostatni kanał w zmiennej `live`, żeby test mógł przez niego wysyłać zdarzenia.

Atrapa kanału na żywo jest prosta, bo odgrywa tylko szczęśliwą ścieżkę protokołu. Na `authenticate` i `subscribe` odpowiada od razu, resztę pomija:

```dart nocheck
  void serverSends(ServerMessage message) =>
      _toClient.add(jsonEncode(message.toJson()));

  void _fromClient(ClientMessage message) => switch (message) {
    Authenticate() => serverSends(const Authenticated(1)),
    Subscribe(:final projectId) => serverSends(
      Subscribed(projectId, lastSeq: 1),
    ),
    _ => null,
  };
```

Atrapa HTTP pamięta wersję zadania „Mleko”, więc może odpowiedzieć na `PATCH` tak jak prawdziwy serwer: nową wersją albo konfliktem:

```dart nocheck
      ('PATCH', '/api/tasks/1') =>
        (jsonDecode(request.body) as Map)['version'] == milk.version
            ? json((milk = _task(1, 'Mleko', done: true, version: 2)).toJson())
            : problem(409, 'Konflikt wersji'),
```

Test steruje kanałem z zewnątrz. Zdarzenie wysłane przez `live.serverSends` przechodzi tę samą drogę co prawdziwe: `LiveWatcher`, `_onUpdate`, `_put`, nowa klatka ekranu:

```dart nocheck
    // Olek dodaje zadanie na innym urządzeniu: przychodzi przez kanał.
    live.serverSends(
      TaskChanged(
        seq: 2,
        projectId: 1,
        change: TaskChange.created,
        taskId: 2,
        task: _task(2, 'Chleb'),
      ),
    );
    await tester.pumpAndSettle();
    expect(find.text('Chleb'), findsOneWidget);
```

<details><summary>Pełny plik: <code>packages/taskboard_app/test/app_test.dart</code> (232 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_app/test/app_test.dart
import 'dart:async';
import 'dart:convert';

import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
// `Page` z Fluttera (nawigacja) koliduje z naszym `Page` (stronicowanie).
import 'package:material_ui/material_ui.dart' hide Page;
import 'package:stream_channel/stream_channel.dart';
import 'package:taskboard_app/src/app.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Kanał na żywo w pamięci, który odgrywa serwer: welcome, authenticated,
/// subscribed. Test dokłada zdarzenia przez [serverSends].
class FakeLiveServer
    with StreamChannelMixin<dynamic>
    implements WebSocketChannel {
  final _toClient = StreamController<dynamic>();
  late final WebSocketSink _sink = _Sink(this);

  FakeLiveServer() {
    serverSends(const Welcome(liveProtocolVersion));
  }

  void serverSends(ServerMessage message) =>
      _toClient.add(jsonEncode(message.toJson()));

  void _fromClient(ClientMessage message) => switch (message) {
    Authenticate() => serverSends(const Authenticated(1)),
    Subscribe(:final projectId) => serverSends(
      Subscribed(projectId, lastSeq: 1),
    ),
    _ => null,
  };

  @override
  Stream<dynamic> get stream => _toClient.stream;
  @override
  WebSocketSink get sink => _sink;
  @override
  Future<void> get ready => Future.value();
  @override
  int? get closeCode => null;
  @override
  String? get closeReason => null;
  @override
  String? get protocol => null;
}

class _Sink implements WebSocketSink {
  final FakeLiveServer server;
  _Sink(this.server);

  @override
  void add(Object? data) => server._fromClient(
    ClientMessage.fromJson(jsonDecode(data as String) as Map<String, Object?>),
  );
  @override
  Future<void> close([int? code, String? reason]) async =>
      server._toClient.close();
  @override
  void addError(Object error, [StackTrace? stack]) {}
  @override
  Future<void> addStream(Stream<dynamic> stream) => stream.forEach(add);
  @override
  Future<void> get done => Future.value();
}

final _created = DateTime.utc(2026, 12, 3);
Task _task(int id, String title, {bool done = false, int version = 1}) => Task(
  id: id,
  projectId: 1,
  title: title,
  done: done,
  due: null,
  version: version,
  updatedAt: _created,
);

/// Serwer HTTP w pamięci z kilkoma endpointami i licznikiem wersji.
http.Client fakeServer({int? statusForEverything}) {
  var milk = _task(1, 'Mleko');
  return MockClient((request) async {
    http.Response json(Object body, [int status = 200]) => http.Response(
      jsonEncode(body),
      status,
      headers: {'content-type': 'application/json; charset=utf-8'},
    );
    http.Response problem(
      int status,
      String title, {
      String type = 'about:blank',
    }) => http.Response(
      jsonEncode(Problem(type: type, title: title, status: status).toJson()),
      status,
      // Jak prawdziwy serwer: z charset. Bez niego http.Response koduje
      // treść jako Latin-1 i „ł” kończy się wyjątkiem.
      headers: {'content-type': '$problemContentType; charset=utf-8'},
    );
    if (statusForEverything == 426) {
      return problem(
        426,
        'Wymagana aktualizacja aplikacji',
        type: upgradeRequiredType,
      );
    }
    return switch ((request.method, request.url.path)) {
      ('POST', '/api/auth/login') =>
        (jsonDecode(request.body) as Map)['password'] == 'dobre hasło 123'
            ? json(
                const TokenPair(
                  accessToken: 'a',
                  refreshToken: 'r',
                  expiresIn: 900,
                ).toJson(),
              )
            : problem(401, 'Zły e-mail lub hasło'),
      ('GET', '/api/projects') => json([
        Project(
          id: 1,
          name: 'Dom',
          createdAt: _created,
          role: ProjectRole.owner,
        ).toJson(),
      ]),
      ('GET', '/api/projects/1/tasks') => json(
        Page(items: [milk], nextCursor: null).toJson((t) => t.toJson()),
      ),
      ('PATCH', '/api/tasks/1') =>
        (jsonDecode(request.body) as Map)['version'] == milk.version
            ? json((milk = _task(1, 'Mleko', done: true, version: 2)).toJson())
            : problem(409, 'Konflikt wersji'),
      _ => problem(404, 'Nie ma'),
    };
  });
}

void main() {
  late FakeLiveServer live;

  Widget app(http.Client client, {String? appVersion}) => TaskboardApp(
    api: TaskboardApi(
      Uri.parse('https://localhost:8443'),
      client: client,
      appVersion: appVersion,
    ),
    connect: (_) => live = FakeLiveServer(),
  );

  Future<void> logIn(WidgetTester tester, String password) async {
    await tester.enterText(find.byKey(const Key('email')), 'ala@example.com');
    await tester.enterText(find.byKey(const Key('password')), password);
    await tester.tap(find.text('Zaloguj'));
    await tester.pumpAndSettle();
  }

  testWidgets('logowanie, projekty, zadania i zmiana na żywo', (tester) async {
    await tester.pumpWidget(app(fakeServer()));
    await logIn(tester, 'złe hasło 123');
    expect(find.text('Zły e-mail lub hasło'), findsOneWidget);

    await logIn(tester, 'dobre hasło 123');
    expect(find.text('Dom'), findsOneWidget);
    expect(find.text('rola: owner'), findsOneWidget);

    await tester.tap(find.text('Dom'));
    await tester.pumpAndSettle();
    expect(find.text('Mleko'), findsOneWidget);
    expect(find.byIcon(Icons.cloud_done), findsOneWidget); // na żywo

    // Olek dodaje zadanie na innym urządzeniu: przychodzi przez kanał.
    live.serverSends(
      TaskChanged(
        seq: 2,
        projectId: 1,
        change: TaskChange.created,
        taskId: 2,
        task: _task(2, 'Chleb'),
      ),
    );
    await tester.pumpAndSettle();
    expect(find.text('Chleb'), findsOneWidget);

    // Odznaczenie z wersją (moduł 3.4).
    await tester.tap(find.text('Mleko'));
    await tester.pumpAndSettle();
    final milk = tester.widget<CheckboxListTile>(
      find.widgetWithText(CheckboxListTile, 'Mleko'),
    );
    expect(milk.value, isTrue);

    await tester.pumpWidget(const SizedBox()); // zamyka ekran i kanał
  });

  testWidgets('starsza wersja z kanału nie nadpisuje nowszej', (tester) async {
    await tester.pumpWidget(app(fakeServer()));
    await logIn(tester, 'dobre hasło 123');
    await tester.tap(find.text('Dom'));
    await tester.pumpAndSettle();
    await tester.tap(find.text('Mleko')); // v2, zrobione
    await tester.pumpAndSettle();

    // Spóźnione zdarzenie z wersją 1 (np. z nadrabiania).
    live.serverSends(
      TaskChanged(
        seq: 2,
        projectId: 1,
        change: TaskChange.updated,
        taskId: 1,
        task: _task(1, 'Mleko'),
      ),
    );
    await tester.pumpAndSettle();
    final milk = tester.widget<CheckboxListTile>(
      find.widgetWithText(CheckboxListTile, 'Mleko'),
    );
    expect(milk.value, isTrue);
    await tester.pumpWidget(const SizedBox());
  });

  testWidgets('za stara aplikacja: okno z prośbą o aktualizację', (
    tester,
  ) async {
    await tester.pumpWidget(
      app(fakeServer(statusForEverything: 426), appVersion: '1.0.0'),
    );
    await logIn(tester, 'dobre hasło 123');
    expect(find.text('Wymagana aktualizacja'), findsOneWidget);
  });
}
```

</details>

```
$ flutter test
00:00 +3: All tests passed!
```

Dwie pułapki, które wyszły przy pisaniu tego testu:

- **`Page`:** pakiet wspólny ma klasę `Page` (strona wyników, moduł 2.1), a Flutter swoją (strona nawigacji). W pliku, który importuje oba pakiety, kompilator zgłasza `'Page' is imported from both ...`. Pomaga `hide Page` przy imporcie, którego nazwy nie potrzebujemy. W kodzie aplikacji problem nie wystąpił, bo typ wyniku `listTasks` nie jest tam nazwany.
- **`charset`:** `http.Response('...', 401, headers: {'content-type': 'application/problem+json'})` koduje treść w Latin-1, jeśli nagłówek nie podaje `charset`, a „ł” w „Zły e-mail” kończy się wtedy wyjątkiem. Atrapa ma wysyłać to samo co prawdziwy serwer, czyli `; charset=utf-8` (moduł 1.1).

## 5. Budowanie i sprawdzenie połączenia

### macOS

Aplikacje macOS działają w piaskownicy (*App Sandbox*). Szablon `flutter create` pozwala w wersji deweloperskiej przyjmować połączenia (`network.server`, potrzebne narzędziom deweloperskim), ale nie **nawiązywać** ich. Bez uprawnienia `com.apple.security.network.client` każde żądanie do serwera kończy się błędem systemu (`Operation not permitted`). Trzeba je dodać w **obu** plikach, `macos/Runner/DebugProfile.entitlements` i `macos/Runner/Release.entitlements`, bo inaczej wersja wydawnicza przestanie działać, choć deweloperska działała:

```xml
<key>com.apple.security.app-sandbox</key>
<true/>
<key>com.apple.security.network.client</key>
<true/>
```

```
$ flutter build macos --debug --dart-define-from-file=local.json
✓ Built build/macos/Build/Products/Debug/taskboard_app.app
$ codesign -d --entitlements - build/macos/Build/Products/Debug/taskboard_app.app | grep -A1 network.client
	[Key] com.apple.security.network.client
	[Value]
```

Kod połączenia (`connection_io.dart`) nie zależy od Fluttera, więc da się go sprawdzić z prawdziwym serwerem HTTPS bez otwierania okna, tą samą konfiguracją co aplikacja. `tool/smoke.dart` czyta `local.json`, loguje się, pobiera projekty przez REST, a potem czeka najwyżej 5 sekund na `LiveConnected` z obserwatora pierwszego projektu. Oba kanały, REST i WebSocket, idą więc przez to samo `createConnection` co w aplikacji:

```dart nocheck
// Plik: packages/taskboard_app/tool/smoke.dart
// Narzędzie wiersza poleceń: print jest tu właściwym wyjściem.
// ignore_for_file: avoid_print
import 'dart:convert';
import 'dart:io';

import 'package:taskboard_app/src/connection.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Sprawdzenie połączenia aplikacji bez okna: ta sama konfiguracja
/// (local.json) i ten sam kod połączenia co w aplikacji desktopowej.
///   dart run tool/smoke.dart E-MAIL HASŁO
Future<void> main(List<String> args) async {
  final config =
      jsonDecode(File('local.json').readAsStringSync()) as Map<String, Object?>;
  final connection = createConnection(
    trustedCa: utf8.decode(base64.decode(config['TASKBOARD_CA'] as String)),
  );
  final api = TaskboardApi(
    Uri.parse(config['TASKBOARD_SERVER'] as String),
    client: connection.client,
    appVersion: '1.2.0',
  );
  await api.login(LoginRequest(Credentials(email: args[0], password: args[1])));
  final projects = await api.listProjects();
  print('REST: ${projects.map((p) => p.name).join(', ')}');

  final watcher = LiveWatcher(
    api,
    projects.first.id,
    connect: connection.connect,
  );
  final connected = await watcher.updates
      .firstWhere((u) => u is LiveConnected)
      .timeout(const Duration(seconds: 5));
  print('Na żywo: ${(connected as LiveConnected).lastSeq}');
  await watcher.stop();
  api.close();
}
```

```
$ bash ../taskboard_server/tool/start_https.sh &
$ dart run tool/smoke.dart ala@example.com tajne-haslo-123
REST: Dom
Na żywo: 3
```

REST i WebSocket przeszły przez TLS z lokalnym CA, a log serwera ma linię `"path":"/api/live","status":101`.

### Web

```
$ flutter build web --dart-define=TASKBOARD_SERVER=https://localhost:8443
Compiling lib/main.dart for the Web...                             19.0s
✓ Built build/web
```

To, że wersja webowa się kompiluje, jest jednocześnie dowodem, że `taskboard_shared` naprawdę nie zależy od `dart:io` (zasada z modułu 0.3). Uruchomienie w przeglądarce wymaga dwóch rzeczy po stronie serwera i systemu:

1. **CORS:** aplikacja webowa ma inny origin niż API, np. `http://localhost:5000` przy `flutter run -d web-server --web-port 5000`. Serwer musi go znać: `CORS_ORIGINS=http://localhost:5000` (moduł 4.6). Ta sama lista sprawdza `Origin` przy połączeniu WebSocket (moduł 5.3).
2. **Zaufanie do CA:** przeglądarka nie zaufa naszemu certyfikatowi tylko dlatego, że ufa mu aplikacja. Na macOS Chrome i Safari korzystają z pęku kluczy systemu. Dodanie CA do pęku kluczy użytkownika: `security add-trusted-cert -r trustRoot -k ~/Library/Keychains/login.keychain-db certs/ca.crt` (system zapyta o hasło). Po ćwiczeniach warto to CA usunąć. Prostszą drogą przy pracy nad samym interfejsem jest serwer deweloperski po HTTP (`dart run --enable-vm-service tool/dev.dart` w katalogu serwera) i `TASKBOARD_SERVER=http://localhost:8080`.

Ten samouczek nie uruchamia aplikacji w przeglądarce ani okna macOS automatycznie: wymagałoby to zmiany zaufania w systemie albo otwierania okien na pulpicie. Zachowanie interfejsu sprawdzają testy widżetów, a połączenie `tool/smoke.dart`.

> **We Flutterze:** w aplikacji mobilnej doszłyby: przechowywanie tokenów w `flutter_secure_storage` zamiast `MemoryTokenStore` (po restarcie aplikacji użytkownik nie musi logować się ponownie), `ProjectReplica` w lokalnej bazie i synchronizacja przy powrocie z tła (moduł 6.2), token FCM jako urządzenie (moduł 6.4) i `AppLifecycleListener` zatrzymujący obserwatora w tle (moduł 5.4). Serwer nie wymaga do tego żadnych zmian: wszystko, czego potrzebuje aplikacja, już jest w API.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Kod wspólny | `taskboard_shared: ^0.1.0` w `pubspec.yaml` aplikacji | Wszystko z części 5–6 kursu działa w aplikacji bez zmian. |
| Platforma | import warunkowy: `connection_io.dart` (desktop), `connection_web.dart` | `dart:io` nie istnieje w przeglądarce. |
| Lokalne CA (desktop) | `SecurityContext.setTrustedCertificatesBytes` dla HTTP **i** WebSocketu | `WebSocketChannel.connect` nie zna naszego CA. |
| Lokalne CA (web) | zaufanie w systemie albo w przeglądarce | Aplikacja webowa nie ma wpływu na TLS. |
| Konfiguracja | `--dart-define-from-file=local.json` | Wartość ze spacjami i nowymi liniami psuje budowanie macOS. |
| macOS | `com.apple.security.network.client` w obu plikach `.entitlements` | Bez tego każde połączenie kończy się błędem. |
| Web | `CORS_ORIGINS` z originem aplikacji | Dotyczy też WebSocketu (`Origin`, moduł 5.3). |
| Nazwy | `Page` z Fluttera i z `taskboard_shared` | `import ... hide Page`. |
| Kolejność danych | wersja zadania: starsza nie nadpisuje nowszej | REST i kanał na żywo przychodzą w dowolnej kolejności. |

## Podsumowanie

- Aplikacja Flutter dołącza do workspace i korzysta z `taskboard_shared` bez kopiowania kodu: klient API, protokół na żywo, obserwator.
- Import warunkowy oddziela kod desktopowy (`dart:io`, własne CA) od webowego (przeglądarka decyduje o TLS).
- Własne CA trzeba przekazać zarówno do klienta HTTP, jak i do połączenia WebSocket.
- macOS wymaga uprawnienia `network.client`; konfigurację najlepiej przekazywać przez `--dart-define-from-file`, z wartościami w jednej linii.
- Dane z REST i z kanału na żywo łączymy według wersji, żeby starsze nie nadpisały nowszych.
- Testy widżetów działają na atrapach, a połączenie z prawdziwym serwerem sprawdza osobny skrypt bez okna.

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie zadziała? (Przewidź wynik)

Aplikacja zbudowana na macOS (`--debug`) i web, serwer z `tool/start_https.sh`, CA **nie** dodane do pęku kluczy. Co się stanie w każdym przypadku?

1. macOS z `local.json` (z CA), bez zmian w `.entitlements`.
2. macOS z `local.json`, z `network.client` w `DebugProfile.entitlements`.
3. Ta sama aplikacja zbudowana z `--release`, z `network.client` tylko w `DebugProfile.entitlements`.
4. Web w Chrome, `TASKBOARD_SERVER=https://localhost:8443`.
5. Web w Chrome z serwerem `tool/dev.dart` po HTTP, bez `CORS_ORIGINS`.

<details><summary>Odpowiedź</summary>

1. Każde połączenie kończy się błędem systemu (`Operation not permitted`): piaskownica nie pozwala nawiązywać połączeń.
2. Działa: REST i kanał na żywo ufają CA z `local.json`.
3. Znowu `Operation not permitted`: wersja wydawnicza używa `Release.entitlements`.
4. Przeglądarka odrzuca certyfikat (`net::ERR_CERT_AUTHORITY_INVALID`), a aplikacja dostaje `ClientException` i pokazuje „Brak połączenia z serwerem”. `TASKBOARD_CA` jest w wersji webowej pomijane.
5. Przeglądarka blokuje odpowiedzi bez nagłówków CORS: preflight `OPTIONS` nie dostaje zgody (moduł 4.6). Aplikacja widzi to jako błąd sieci, a szczegóły są tylko w konsoli przeglądarki. WebSocket z obcego originu dostałby `403`, gdyby lista CORS była ustawiona, ale bez niej sprawdzanie `Origin` jest wyłączone.

</details>

### Ćwiczenie 2: Prostszy ekran zadań (Znajdź błąd)

```dart nocheck
class _TasksState extends State<TasksScreen> {
  List<Task> tasks = [];

  @override
  void initState() {
    super.initState();
    widget.api.listTasks(widget.projectId).then((p) => setState(() => tasks = p.items));
    LiveWatcher(widget.api, widget.projectId).updates.listen((u) {
      if (u case LiveTaskChanged(:final event)) {
        setState(() => tasks = [...tasks.where((t) => t.id != event.taskId), event.task!]);
      }
    });
  }
  // build: ListView z tasks
}
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Obserwator nigdy nie jest zatrzymywany:** po wyjściu z ekranu połączenie WebSocket działa dalej, a `setState` na usuniętym widżecie rzuca wyjątek. Potrzebne `dispose` z `cancel` i `stop()`.
2. **`event.task!` przy usunięciu:** zdarzenie `deleted` nie ma zadania, więc `!` rzuca wyjątek, a usuniętych zadań nie da się zobaczyć jako usuniętych.
3. **Brak porównania wersji:** lista z REST, która dotrze po zdarzeniu, nadpisuje nowsze dane starszymi.
4. **Brak `connect`:** na desktopie z lokalnym CA kanał na żywo nie połączy się wcale.
5. **Ignorowane `LiveResyncNeeded`, `LiveSessionEnded`, `LiveUpgradeRequired`:** po długiej przerwie lista przestaje być aktualna, a po wylogowaniu aplikacja nic nie mówi.
6. **Brak obsługi błędów `listTasks`:** wyjątek w `then` bez `catchError` to nieobsłużony błąd, a użytkownik widzi pustą listę bez wyjaśnienia.
7. **Kolejność listy zależy od kolejności zdarzeń:** zmienione zadanie „skacze” na koniec. Lepiej trzymać mapę po id i sortować przy budowaniu.

</details>

### Ćwiczenie 3: Praca offline w aplikacji (Zadanie)

Zmień ekran zadań tak, żeby korzystał z `ProjectReplica` (moduł 6.2) zamiast bezpośrednich wywołań `createTask` i `updateTask`: zmiany trafiają od razu do kopii i kolejki, a `synchronize` działa po każdej zmianie, przy `LiveConnected` i przy przycisku „Synchronizuj”. Gdzie trzymać kopię na desktopie i w przeglądarce, i jak pokazać użytkownikowi, że ma niewysłane zmiany?

<details><summary>Propozycja rozwiązania</summary>

- Stan ekranu to `ProjectReplica`; lista pokazuje `replica.tasks.values`, a zadania z ujemnym id (jeszcze niewysłane) mają ikonę chmurki z kreską.
- Dodanie i odznaczenie: `replica.add(...)` / `replica.update(...)`, zapis kopii, `setState`, a potem `synchronize` w tle (bez `await` w obsłudze przycisku). Błąd sieci zostawia zmiany w kolejce, a licznik „niewysłane: N” w pasku zostaje.
- Zdarzenia z kanału: `replica.apply(event)` zamiast własnej mapy. `apply` nadpisuje zadanie bez sprawdzania wersji, więc albo dopisz to sprawdzenie w `apply`, albo synchronizuj zamiast stosować zdarzenia, gdy kolejka nie jest pusta (pobranie po wysłaniu wszystko uzgodni).
- Konflikty z `SyncReport.conflicts` jako `SnackBar`.
- Przechowywanie: na desktopie plik JSON w katalogu z `path_provider` (`getApplicationSupportDirectory`) albo SQLite; w przeglądarce `shared_preferences` (localStorage) dla małych kopii albo IndexedDB dla większych. `ProjectReplica.toJson` już jest.
- Kluczy idempotencji (`PendingCreate.key`) nie trzeba niczym uzupełniać: zapisują się razem z kopią (moduł 6.3).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Backend tablicy zadań](01-backend.md) · **Następny moduł:** [Co dalej](../10-next/01-co-dalej.md) · [Spis treści](../README.md)
