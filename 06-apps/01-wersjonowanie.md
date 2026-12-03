---
id: "6.1"
title: "Wersjonowanie API i wymuszanie aktualizacji"
difficulty: "intermediate"
section: "06-apps"
prerequisites:
  - "Protokół wiadomości w shared"
  - "Walidacja i błędy"
---

# 6.1 Wersjonowanie API i wymuszanie aktualizacji

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Protokół wiadomości](../05-live/02-protokol.md), [Walidacja i błędy](../02-rest/03-walidacja-bledy.md)
- **Cele nauki:**
  1. Rozróżniać zmiany API zgodne wstecz od niezgodnych
  2. Pisać klientów odpornych na nowe pola, typy wiadomości i wartości enumów
  3. Przesyłać wersję aplikacji w nagłówku `X-App-Version` i porównywać wersje poprawnie
  4. Wymuszać aktualizację zbyt starych aplikacji odpowiedzią `426` z czytelnym typem błędu
  5. Rozszerzać protokół WebSocket o nowe pole bez psucia starszych klientów

---

## 1. Problem: stare aplikacje nie znikają

Serwer wdrażasz w kilka minut. Aplikację mobilną użytkownicy aktualizują, kiedy chcą: część od razu, część po tygodniach, a część nigdy. Nawet aplikacja desktopowa czy webowa z otwartą kartą może działać na starym kodzie godzinami. W każdej chwili serwer rozmawia więc z **kilkoma wersjami** klienta.

Z tego wynikają dwie zasady:

1. **Zmieniaj API tak, żeby stare aplikacje dalej działały** (sekcja 2). To podstawowy tryb pracy.
2. **Miej wyłącznik awaryjny:** sposób, żeby powiedzieć aplikacji „ta wersja jest już nieobsługiwana, zaktualizuj się” (sekcje 4–6). Przydaje się, gdy stara wersja ma lukę bezpieczeństwa, błąd psujący dane albo gdy utrzymywanie zgodności przestaje się opłacać.

### Co zbudujemy

Moduł idzie od teorii do działającego mechanizmu w czterech krokach:

1. **Zasady** (sekcja 2): które zmiany API są bezpieczne dla starych aplikacji, a które nie. Przy okazji naprawimy w kliencie miejsce, w którym nowa wartość enuma od serwera wywróciłaby starą aplikację.
2. **Wersja aplikacji** (sekcja 3): klient przedstawia się numerem wersji, a wspólny kod umie dwie wersje poprawnie porównać.
3. **Wyłącznik awaryjny na serwerze** (sekcje 4–5): serwer odrzuca zbyt stare aplikacje, osobno dla zwykłych żądań HTTP i dla kanału na żywo.
4. **Reakcja klienta** (sekcja 6): aplikacja rozpoznaje „jesteś za stara” i mówi użytkownikowi, co zrobić, zamiast pokazywać ogólny błąd.

Na koniec obie ścieżki będą wyglądać tak:

```mermaid
flowchart LR
    A["Aplikacja 1.1.0"] -->|"HTTP, nagłówek x-app-version: 1.1.0"| M{"requireAppVersion<br/>minimum 1.2.0"}
    M -->|"za stara"| E["426, type: upgrade-required"]
    M -->|"aktualna albo bez nagłówka"| H["dalej: limit żądań,<br/>uwierzytelnianie, trasy"]
    A -->|"WebSocket, authenticate z polem appVersion"| L{"LiveHub"}
    L -->|"za stara"| C["zamknięcie kodem 4426"]
    L -->|"aktualna"| S["zwykła subskrypcja"]
```

> **Jak czytać kod w tym module.** Zmiana dotyka kilkunastu plików projektu, ale w większości z nich to kilka linii. Dlatego dla plików, które już znasz, pokazujemy tylko **zmiany** w formie diffu: linie z `+` dochodzą, linie z `-` znikają, pozostałe są kontekstem, żeby było wiadomo, gdzie jesteś. Pełna treść pliku po zmianach jest zawsze pod diffem, w rozwijanym bloku „Pełny plik po zmianach”. Nowe pliki pokazujemy w całości.

## 2. Zmiany zgodne i niezgodne wstecz

| Zmiana | Zgodna wstecz? | Dlaczego |
|--------|----------------|----------|
| Nowe pole w odpowiedzi | tak | Stary klient go nie czyta. Nasze `fromJson` pomija nieznane klucze. |
| Nowe **opcjonalne** pole w żądaniu | tak | Stary klient go nie wysyła, serwer przyjmuje wartość domyślną. |
| Nowe **wymagane** pole w żądaniu | **nie** | Żądania starych klientów dostaną `422`. |
| Nowy endpoint | tak | Stary klient go nie wywołuje. |
| Usunięcie lub zmiana nazwy pola | **nie** | Stary klient go oczekuje. |
| Zmiana typu pola (`"5"` → `5`) | **nie** | Wzorzec `final int x` nie pasuje. |
| Nowy typ wiadomości WebSocket | tak, jeśli klient ma `UnknownServerMessage` (moduł 5.2) | Stary klient ją pominie. |
| Nowa wartość enuma w istniejącym polu | **zależy od klienta** | Zobacz pułapkę niżej. |
| Ostrzejsza walidacja | **nie** | Dane, które wczoraj przechodziły, dziś dostaną `422`. |

Gdy zmiana niezgodna jest naprawdę potrzebna, zwykle dodaje się nowe pole lub endpoint obok starego, a stare usuwa dopiero wtedy, gdy nikt już go nie używa. Pomaga w tym minimalna wersja aplikacji z sekcji 4. Alternatywą jest wersja w adresie (`/api/v2/...`), z dwiema wersjami API działającymi obok siebie. To przydatne przy dużej przebudowie, ale kosztowne, bo każdą poprawkę trzeba wprowadzić dwa razy.

> **Pułapka:** w module 5.2 klient pomijał nieznane **typy** wiadomości, ale nie nieznane **wartości** w znanych wiadomościach. `TaskChange.values.byName('moved')` rzuca `ArgumentError`. Gdyby serwer dodał `TaskChange.moved`, `LiveWatcher` u wszystkich starych klientów zakończyłby się nieobsłużonym błędem. Test, który to pokazuje, przed poprawką kończył się tak:
>
> ```
> 00:00 +3 -1: nieznana wartość enuma (nowszy serwer) nie jest błędem [E]
> ```
>
### Poprawka: tolerancyjny odczyt wartości enuma

Klient powinien być *tolerancyjnym czytelnikiem*: to, czego nie rozumie, pomija, zamiast się wywracać. Typy wiadomości już tak obsługiwał (przypadek `UnknownServerMessage` z modułu 5.2). Wystarczy, że wiadomość `taskChanged` z nieznaną wartością `change` trafi do tego samego przypadku.

Służy do tego warunek `when` we wzorcu. Zamiast `values.byName`, które rzuca wyjątek, sprawdzamy wartość w mapie nazw `asNameMap()`. Jeśli jej tam nie ma, wzorzec nie pasuje i `switch` przechodzi do kolejnych przypadków, aż do `UnknownServerMessage`:

Plik `packages/taskboard_shared/lib/src/live/messages.dart`:

```diff
       'change': final String change,
       'taskId': final int taskId,
-    } =>
+    }
+        // Wartość, której ta wersja nie zna (np. dodana na serwerze później):
+        // `byName` rzuciłby ArgumentError, więc wiadomość trafia niżej,
+        // do UnknownServerMessage.
+        when _changes.containsKey(change) =>
       TaskChanged(
         seq: seq,
         projectId: projectId,
-        change: TaskChange.values.byName(change),
+        change: _changes[change]!,
         taskId: taskId,
@@ … @@
 enum TaskChange { created, updated, deleted }
 
+final _changes = TaskChange.values.asNameMap();
```

Mapa `_changes` powstaje raz, przy pierwszym użyciu (zmienne globalne w Darcie są leniwe). Wykrzyknik w `_changes[change]!` jest bezpieczny, bo warunek `when` sprawdził już, że klucz istnieje.

Drugie zabezpieczenie jest w obserwatorze kanału na żywo. Do tej pory wiadomość, której nie dało się odczytać (`FormatException` z `fromJson`), kończyła całą pętlę. Teraz obserwator ją pomija i czeka na następną:

Plik `packages/taskboard_shared/lib/src/client/live_watcher.dart` (pełny plik w sekcji 5):

```diff
         await for (final data in socket.stream) {
-          switch (ServerMessage.fromJson(jsonDecode(data as String))) {
+          final ServerMessage message;
+          try {
+            message = ServerMessage.fromJson(jsonDecode(data as String));
+          } on FormatException {
+            continue; // uszkodzona wiadomość nie może zatrzymać obserwacji
+          }
+          switch (message) {
```

Test, który wcześniej kończył się `[E]`, teraz przechodzi. Udaje serwer z przyszłości, który wysyła wartość `moved`:

Plik `packages/taskboard_shared/test/messages_test.dart`:

```diff
+  test('nieznana wartość enuma (nowszy serwer) nie jest błędem', () {
+    final message = ServerMessage.fromJson({
+      'type': 'taskChanged',
+      'seq': 7,
+      'projectId': 1,
+      'change': 'moved', // wartość dodana w przyszłej wersji serwera
+      'taskId': 3,
+    });
+    expect(message, isA<UnknownServerMessage>());
+  });
```

W pełnym pliku `messages.dart` poniżej jest już też nowe pole `appVersion` w wiadomości `Authenticate`. Omawiamy je w sekcji 5.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/live/messages.dart</code> (246 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/live/messages.dart
import '../models/task.dart';

/// Wersja protokołu kanału na żywo. Rośnie przy zmianach niezgodnych
/// wstecz; dodanie nowej wiadomości jej nie zmienia (sekcja 4 modułu 5.2).
const liveProtocolVersion = 1;

// ─── klient → serwer ────────────────────────────────────────────────────

/// Wiadomość od klienta. Każda ma pole `type`.
sealed class ClientMessage {
  const ClientMessage();

  Map<String, Object?> toJson();

  /// Odczytuje wiadomość; [FormatException] dla nieznanego typu albo
  /// złego kształtu (serwer odpowiada wtedy błędem).
  static ClientMessage fromJson(Object? json) => switch (json) {
    {'type': 'authenticate', 'accessToken': final String token} => Authenticate(
      token,
      appVersion: json['appVersion'] as String?,
    ),
    {'type': 'subscribe', 'projectId': final int projectId} => Subscribe(
      projectId,
      since: json['since'] as int?,
    ),
    {'type': 'unsubscribe', 'projectId': final int projectId} => Unsubscribe(
      projectId,
    ),
    {'type': 'ping', 'id': final int id} => Ping(id),
    _ => throw FormatException('Nieznana wiadomość', json),
  };
}

/// Pierwsza wiadomość po połączeniu: token dostępu (moduł 5.3).
final class Authenticate extends ClientMessage {
  final String accessToken;

  /// Wersja aplikacji (moduł 6.1). Pole opcjonalne: starsze klienty go
  /// nie wysyłają, więc zmiana jest zgodna wstecz.
  final String? appVersion;
  const Authenticate(this.accessToken, {this.appVersion});

  @override
  Map<String, Object?> toJson() => {
    'type': 'authenticate',
    'accessToken': accessToken,
    'appVersion': ?appVersion,
  };
}

/// Prośba o zdarzenia projektu; [since] to numer ostatniego znanego
/// zdarzenia (moduł 5.4).
final class Subscribe extends ClientMessage {
  final int projectId;
  final int? since;
  const Subscribe(this.projectId, {this.since});

  @override
  Map<String, Object?> toJson() => {
    'type': 'subscribe',
    'projectId': projectId,
    'since': ?since,
  };
}

final class Unsubscribe extends ClientMessage {
  final int projectId;
  const Unsubscribe(this.projectId);

  @override
  Map<String, Object?> toJson() => {
    'type': 'unsubscribe',
    'projectId': projectId,
  };
}

final class Ping extends ClientMessage {
  final int id;
  const Ping(this.id);

  @override
  Map<String, Object?> toJson() => {'type': 'ping', 'id': id};
}

// ─── serwer → klient ────────────────────────────────────────────────────

/// Wiadomość od serwera.
sealed class ServerMessage {
  const ServerMessage();

  Map<String, Object?> toJson();

  /// Odczytuje wiadomość. Nieznany typ to [UnknownServerMessage], a nie
  /// błąd: starsza aplikacja musi przeżyć nowe wiadomości serwera.
  static ServerMessage fromJson(Object? json) => switch (json) {
    {'type': 'welcome', 'protocolVersion': final int version} => Welcome(
      version,
    ),
    {'type': 'authenticated', 'userId': final int userId} => Authenticated(
      userId,
    ),
    {
      'type': 'subscribed',
      'projectId': final int id,
      'lastSeq': final int seq,
    } =>
      Subscribed(id, lastSeq: seq),
    {'type': 'pong', 'id': final int id} => Pong(id),
    {
      'type': 'taskChanged',
      'seq': final int seq,
      'projectId': final int projectId,
      'change': final String change,
      'taskId': final int taskId,
    }
        // Wartość, której ta wersja nie zna (np. dodana na serwerze później):
        // `byName` rzuciłby ArgumentError, więc wiadomość trafia niżej,
        // do UnknownServerMessage.
        when _changes.containsKey(change) =>
      TaskChanged(
        seq: seq,
        projectId: projectId,
        change: _changes[change]!,
        taskId: taskId,
        task: switch (json['task']) {
          final Map<String, Object?> task => Task.fromJson(task),
          _ => null,
        },
      ),
    {'type': 'resyncRequired', 'projectId': final int projectId} =>
      ResyncRequired(projectId),
    {'type': 'error', 'code': final String code, 'message': final String m} =>
      LiveError(code, m),
    {'type': final String type} => UnknownServerMessage(type),
    _ => throw FormatException('Niepoprawna wiadomość serwera', json),
  };
}

final class Welcome extends ServerMessage {
  final int protocolVersion;
  const Welcome(this.protocolVersion);

  @override
  Map<String, Object?> toJson() => {
    'type': 'welcome',
    'protocolVersion': protocolVersion,
  };
}

final class Authenticated extends ServerMessage {
  final int userId;
  const Authenticated(this.userId);

  @override
  Map<String, Object?> toJson() => {'type': 'authenticated', 'userId': userId};
}

/// Potwierdzenie subskrypcji z numerem ostatniego zdarzenia projektu.
final class Subscribed extends ServerMessage {
  final int projectId;
  final int lastSeq;
  const Subscribed(this.projectId, {required this.lastSeq});

  @override
  Map<String, Object?> toJson() => {
    'type': 'subscribed',
    'projectId': projectId,
    'lastSeq': lastSeq,
  };
}

final class Pong extends ServerMessage {
  final int id;
  const Pong(this.id);

  @override
  Map<String, Object?> toJson() => {'type': 'pong', 'id': id};
}

enum TaskChange { created, updated, deleted }

final _changes = TaskChange.values.asNameMap();

/// Zmiana zadania. [seq] rośnie w obrębie całego serwera; [task] jest
/// `null` dla usuniętego zadania.
final class TaskChanged extends ServerMessage {
  final int seq;
  final int projectId;
  final TaskChange change;
  final int taskId;
  final Task? task;

  const TaskChanged({
    required this.seq,
    required this.projectId,
    required this.change,
    required this.taskId,
    this.task,
  });

  @override
  Map<String, Object?> toJson() => {
    'type': 'taskChanged',
    'seq': seq,
    'projectId': projectId,
    'change': change.name,
    'taskId': taskId,
    'task': task?.toJson(),
  };
}

/// Klient był offline zbyt długo: brakujących zdarzeń już nie ma, trzeba
/// pobrać stan projektu przez REST (moduł 5.4).
final class ResyncRequired extends ServerMessage {
  final int projectId;
  const ResyncRequired(this.projectId);

  @override
  Map<String, Object?> toJson() => {
    'type': 'resyncRequired',
    'projectId': projectId,
  };
}

final class LiveError extends ServerMessage {
  final String code;
  final String message;
  const LiveError(this.code, this.message);

  @override
  Map<String, Object?> toJson() => {
    'type': 'error',
    'code': code,
    'message': message,
  };
}

/// Wiadomość nowszego serwera, której ta wersja klienta nie zna.
final class UnknownServerMessage extends ServerMessage {
  final String type;
  const UnknownServerMessage(this.type);

  @override
  Map<String, Object?> toJson() => {'type': type};
}
```

</details>

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/test/messages_test.dart</code> (83 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/test/messages_test.dart
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

/// JSON w obie strony, przez prawdziwe kodowanie.
Object? roundTrip(Map<String, Object?> json) => jsonDecode(jsonEncode(json));

void main() {
  final task = Task(
    id: 3,
    projectId: 1,
    title: 'Mleko',
    done: false,
    due: null,
    version: 2,
    updatedAt: DateTime.utc(2026, 12, 3),
  );

  test('wiadomości klienta w obie strony', () {
    for (final message in <ClientMessage>[
      const Authenticate('token'),
      const Subscribe(1, since: 41),
      const Subscribe(2),
      const Unsubscribe(1),
      const Ping(7),
    ]) {
      final copy = ClientMessage.fromJson(roundTrip(message.toJson()));
      expect(copy.toJson(), message.toJson());
    }
  });

  test('wiadomości serwera w obie strony', () {
    for (final message in <ServerMessage>[
      const Welcome(1),
      const Authenticated(5),
      const Subscribed(1, lastSeq: 42),
      const Pong(7),
      TaskChanged(
        seq: 42,
        projectId: 1,
        change: TaskChange.updated,
        taskId: 3,
        task: task,
      ),
      const TaskChanged(
        seq: 43,
        projectId: 1,
        change: TaskChange.deleted,
        taskId: 3,
      ),
      const ResyncRequired(1),
      const LiveError('bad_message', 'Nieznana wiadomość'),
    ]) {
      final copy = ServerMessage.fromJson(roundTrip(message.toJson()));
      expect(copy.toJson(), message.toJson());
    }
  });

  test('nieznana wiadomość serwera nie jest błędem', () {
    final message = ServerMessage.fromJson({'type': 'commentAdded', 'id': 1});
    expect(message, isA<UnknownServerMessage>());
  });

  test('nieznana wartość enuma (nowszy serwer) nie jest błędem', () {
    final message = ServerMessage.fromJson({
      'type': 'taskChanged',
      'seq': 7,
      'projectId': 1,
      'change': 'moved', // wartość dodana w przyszłej wersji serwera
      'taskId': 3,
    });
    expect(message, isA<UnknownServerMessage>());
  });

  test('nieznana wiadomość klienta to FormatException', () {
    expect(
      () => ClientMessage.fromJson({'type': 'teleport'}),
      throwsFormatException,
    );
  });
}
```

</details>

Pominięcie wiadomości nie psuje aplikacji, ale jej dane mogą przestać być aktualne. Dlatego serwer, który wprowadza nową wartość, powinien starszym klientom wysyłać coś, co rozumieją, np. `updated` zamiast `moved`. Serwer wie, z którą wersją rozmawia, bo dowiaduje się tego z sekcji 4.

## 3. Wersja aplikacji we wspólnym kodzie

Klient przedstawia się nagłówkiem `x-app-version` z wersją w postaci `major.minor.patch`. Porównanie wersji wymaga własnej klasy: porównanie napisów daje `'1.9.0' > '1.10.0'`, bo znak `9` jest większy od `1`.

Klasa `AppVersion` trafia do `taskboard_shared`, bo potrzebują jej obie strony: serwer porównuje wersje, a klient je wysyła. Robi trzy rzeczy:

- **parsuje** tekst `1.4.2` na trzy liczby i odrzuca wszystko inne (`v1.4`, `1.4.2-beta`),
- **porównuje** wersje liczbowo, pole po polu: najpierw `major`, przy remisie `minor`, potem `patch`,
- **pomija numer kompilacji** po `+` (wyjaśnienie pod kodem).

W tym samym pliku są dwie stałe, których używa reszta modułu: nazwa nagłówka i typ błędu. Dzięki temu serwer i klient nie mogą się różnić nawet literówką.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/app_version.dart

/// Nagłówek, w którym klient podaje wersję aplikacji (np. `1.4.2`).
const appVersionHeader = 'x-app-version';

/// Typ błędu (Problem Details), gdy wersja aplikacji jest za stara.
const upgradeRequiredType = 'upgrade-required';

/// Wersja aplikacji w postaci `major.minor.patch`. Dopisek po `+`
/// (numer kompilacji, np. `1.4.2+57` z pubspec aplikacji Flutter) jest
/// pomijany: nie wpływa na zgodność z API.
final class AppVersion implements Comparable<AppVersion> {
  final int major, minor, patch;

  const AppVersion(this.major, this.minor, this.patch);

  static final _pattern = RegExp(r'^(\d{1,6})\.(\d{1,6})\.(\d{1,6})(\+.*)?$');

  factory AppVersion.parse(String text) {
    final match = _pattern.firstMatch(text.trim());
    if (match == null) {
      throw FormatException('Wersja musi mieć postać 1.2.3', text);
    }
    return AppVersion(
      int.parse(match[1]!),
      int.parse(match[2]!),
      int.parse(match[3]!),
    );
  }

  static AppVersion? tryParse(String text) {
    try {
      return AppVersion.parse(text);
    } on FormatException {
      return null;
    }
  }

  /// Porównanie liczbowe, pole po polu: `1.10.0` > `1.9.0`
  /// (porównanie napisów dałoby odwrotny wynik).
  @override
  int compareTo(AppVersion other) => switch (major.compareTo(other.major)) {
    0 => switch (minor.compareTo(other.minor)) {
      0 => patch.compareTo(other.patch),
      final c => c,
    },
    final c => c,
  };

  bool operator <(AppVersion other) => compareTo(other) < 0;

  @override
  bool operator ==(Object other) =>
      other is AppVersion && compareTo(other) == 0;

  @override
  int get hashCode => Object.hash(major, minor, patch);

  @override
  String toString() => '$major.$minor.$patch';
}
```

```dart nocheck
// Plik: packages/taskboard_shared/test/app_version_test.dart
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  test('porównanie liczbowe, nie napisów', () {
    expect(AppVersion.parse('1.9.0') < AppVersion.parse('1.10.0'), isTrue);
    expect('1.9.0'.compareTo('1.10.0'), greaterThan(0)); // napisy: odwrotnie
    expect(AppVersion.parse('2.0.0') < AppVersion.parse('1.99.99'), isFalse);
  });

  test('numer kompilacji po + nie ma znaczenia', () {
    expect(AppVersion.parse('1.4.2+57'), AppVersion.parse('1.4.2'));
  });

  test('niepoprawne wersje', () {
    for (final bad in ['1.4', 'v1.4.2', '1.4.2-beta', '', '1.2.3.4']) {
      expect(AppVersion.tryParse(bad), isNull, reason: bad);
    }
  });
}
```

Dopisek po `+` jest pomijany: aplikacja Flutter ma w `pubspec.yaml` wersję w postaci `1.4.2+57`, gdzie `57` to numer kompilacji dla sklepów. Na zgodność z API wpływa tylko część przed `+`.

Nowy plik trzeba jeszcze wyeksportować z biblioteki pakietu:

```diff
 export 'src/api.dart';
+export 'src/app_version.dart';
 export 'src/auth.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (20 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
export 'src/app_version.dart';
export 'src/auth.dart';
export 'src/client/live_watcher.dart';
export 'src/client/taskboard_api.dart';
export 'src/live/messages.dart';
export 'src/models/attachment.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/task.dart';
export 'src/problem.dart';
export 'src/validation.dart';
```

</details>

## 4. Serwer: `426 Upgrade Required`

Po stronie serwera potrzebne są trzy elementy: **błąd**, którym odpowiemy zbyt staremu klientowi, **middleware**, który go rzuci, i **konfiguracja**, która powie, jaka wersja jest minimalna. Po kolei.

### Nowy błąd API

Błędy API mamy już opisane jako zamknięta hierarchia `ApiError` (moduł 2.3), a funkcja `problemFor` zamienia każdy z nich na odpowiedź Problem Details. Nowy błąd to nowa podklasa i jeden nowy przypadek w `switch`. Kompilator pilnuje, żeby żadnego przypadku nie zabrakło, bo hierarchia jest `sealed`:

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
+/// Wersja aplikacji klienta jest starsza niż minimalna (moduł 6.1).
+final class UpgradeRequired extends ApiError {
+  const UpgradeRequired(super.detail);
+}
+
 final class ValidationFailed extends ApiError {
@@ … @@
     ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
+    UpgradeRequired() => (
+      426,
+      upgradeRequiredType,
+      'Wymagana aktualizacja aplikacji',
+    ),
     TooManyRequests() => (429, 'about:blank', 'Too Many Requests'),
```

Typ błędu to stała `upgradeRequiredType` ze wspólnego kodu. Klient porówna go z tą samą stałą.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (151 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/errors.dart
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'middleware.dart';

/// Błąd, który handler zgłasza klientowi. Rzucony w dowolnym miejscu
/// obsługi żądania, zamienia się w odpowiedź Problem Details.
sealed class ApiError implements Exception {
  final String? detail;

  const ApiError([this.detail]);
}

final class BadRequest extends ApiError {
  const BadRequest(super.detail);
}

/// Brak albo niepoprawny token: `401` z `www-authenticate: Bearer`.
final class Unauthorized extends ApiError {
  const Unauthorized(super.detail);
}

final class TooManyRequests extends ApiError {
  final Duration retryAfter;

  const TooManyRequests(super.detail, {required this.retryAfter});
}

/// Wiadomo, kim jest użytkownik, ale nie wolno mu tego zrobić.
final class Forbidden extends ApiError {
  const Forbidden(super.detail);
}

final class NotFound extends ApiError {
  const NotFound(super.detail);
}

final class Conflict extends ApiError {
  final String title;

  const Conflict(super.detail, {this.title = 'Konflikt wersji'});
}

final class UnsupportedMediaType extends ApiError {
  const UnsupportedMediaType(super.detail);
}

final class PayloadTooLarge extends ApiError {
  const PayloadTooLarge(super.detail);
}

/// Wersja aplikacji klienta jest starsza niż minimalna (moduł 6.1).
final class UpgradeRequired extends ApiError {
  const UpgradeRequired(super.detail);
}

final class ValidationFailed extends ApiError {
  final List<FieldError> errors;

  const ValidationFailed(this.errors, [super.detail]);
}

/// Opis błędu dla danego wyjątku. Wyczerpujący `switch`: nowa podklasa
/// [ApiError] bez obsługi tutaj to błąd kompilacji.
Problem problemFor(ApiError error, {String? requestId}) {
  final (status, type, title) = switch (error) {
    BadRequest() => (400, 'about:blank', 'Bad Request'),
    Unauthorized() => (401, 'about:blank', 'Unauthorized'),
    Forbidden() => (403, 'about:blank', 'Forbidden'),
    NotFound() => (404, 'about:blank', 'Not Found'),
    Conflict(title: final conflictTitle) => (409, 'conflict', conflictTitle),
    PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
    UnsupportedMediaType() => (415, 'about:blank', 'Unsupported Media Type'),
    ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
    UpgradeRequired() => (
      426,
      upgradeRequiredType,
      'Wymagana aktualizacja aplikacji',
    ),
    TooManyRequests() => (429, 'about:blank', 'Too Many Requests'),
  };
  return Problem(
    type: type,
    title: title,
    status: status,
    detail: error.detail,
    errors: switch (error) {
      ValidationFailed(:final errors) => errors,
      _ => const [],
    },
    requestId: requestId,
  );
}

Response problemResponse(
  Problem problem, {
  Map<String, String> headers = const {},
}) => Response(
  problem.status,
  body: jsonEncode(problem.toJson()),
  headers: {...headers, 'content-type': '$problemContentType; charset=utf-8'},
);

/// Nagłówki, których wymaga dany rodzaj błędu.
Map<String, String> headersFor(ApiError error) => switch (error) {
  Unauthorized() => const {'www-authenticate': 'Bearer'},
  TooManyRequests(:final retryAfter) => {
    // Zaokrąglamy w górę: 0,4 s to „spróbuj za 1 s”, nie „za 0 s”.
    'retry-after': '${(retryAfter.inMilliseconds / 1000).ceil()}',
  },
  _ => const {},
};

/// Zamienia wyjątki z warstw wewnętrznych na odpowiedzi Problem Details.
/// [ApiError] to błąd klienta; każdy inny wyjątek to `500`, a szczegóły
/// trafiają tylko do logu serwera.
Middleware errorHandling() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } on HijackException {
        // To nie błąd: shelf przejął połączenie (np. WebSocket) i sygnalizuje
        // to wyjątkiem, który musi dotrzeć do shelf_io. Odpowiedź na
        // przejęte połączenie to błąd.
        rethrow;
      } on ApiError catch (error) {
        return problemResponse(
          problemFor(error, requestId: request.requestId),
          headers: headersFor(error),
        );
      } catch (error, stack) {
        stderr.writeln(
          '[${request.requestId}] ${request.method} '
          '${request.requestedUri.path}: $error\n$stack',
        );
        return problemResponse(
          Problem(
            title: 'Internal Server Error',
            status: 500,
            requestId: request.requestId,
          ),
        );
      }
    };
  };
}
```

</details>

> **Pułapka:** RFC 9110 przewiduje status `426` dla zmiany **protokołu** (np. „przejdź na TLS”) i wymaga wtedy nagłówka `Upgrade`. Używanie go dla wersji aplikacji to popularna konwencja, ale nie zapis ze specyfikacji. Dlatego klient rozpoznaje sytuację po polu `type: "upgrade-required"` w treści błędu, a nie po samym statusie. Tak samo zadziałałoby to z `400` albo `403`.

### Middleware `requireAppVersion`

Middleware sprawdza nagłówek przy każdym żądaniu. Logika mieści się w kilku warunkach: nagłówka nie ma albo to trasa zawsze dostępna → przepuść; nagłówek nieczytelny → `400`; wersja za stara → `426`; w pozostałych przypadkach → przepuść.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/app_version.dart
import 'package:shelf/shelf.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'errors.dart';

/// Odrzuca żądania aplikacji starszych niż [minimum] (`426` z typem
/// `upgrade-required`).
///
/// Żądania bez nagłówka przechodzą: wysyłają je curl, skrypty
/// i integracje, które nie są „aplikacją” w żadnej wersji. Zawsze
/// przechodzą też `/health` i `/api/info`: z drugiego aplikacja może się
/// dowiedzieć, jakiej wersji serwer wymaga.
Middleware requireAppVersion(AppVersion minimum) {
  return (Handler inner) {
    return (Request request) {
      final header = request.headers[appVersionHeader];
      final path = '/${request.url.path}';
      if (header == null || path == healthPath || path == infoPath) {
        return inner(request);
      }
      final version =
          AppVersion.tryParse(header) ??
          (throw BadRequest('$appVersionHeader: oczekiwano wersji 1.2.3'));
      if (version < minimum) {
        throw UpgradeRequired(
          'Ta wersja aplikacji ($version) nie jest już obsługiwana. '
          'Minimalna wersja: $minimum.',
        );
      }
      return inner(request);
    };
  };
}
```

Decyzje projektowe:

- **Brak nagłówka przechodzi.** curl, skrypty administracyjne, integracje innych systemów: nie są „aplikacją w wersji X”. Wymaganie nagłówka od nich tylko by przeszkadzało. Nie jest to luka bezpieczeństwa: wymuszanie wersji to mechanizm zgodności, nie kontroli dostępu, i każdy może wysłać dowolny nagłówek.
- **Nieczytelna wersja to `400`.** Aplikacja, która wysyła `x-app-version: jutro`, ma błąd i warto, żeby programista dowiedział się o nim od razu.
- **`/health` i `/api/info` zawsze działają.** `info` podaje `minAppVersion`, więc aplikacja może pokazać „Zaktualizuj do wersji 1.2.0 lub nowszej”.

### Konfiguracja: `MIN_APP_VERSION`

Minimalna wersja pochodzi ze zmiennej środowiskowej `MIN_APP_VERSION`, tak jak reszta ustawień serwera. Pole jest opcjonalne: bez zmiennej serwer nie wymusza żadnej wersji. Niepoprawna wartość (`MIN_APP_VERSION=jutro`) przerywa start serwera komunikatem „Błędna konfiguracja”, tak samo jak niepoprawny port. Lepiej dowiedzieć się o literówce przy wdrożeniu niż po tygodniu.

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
+  /// Najstarsza obsługiwana wersja aplikacji (`null`: każda).
+  final AppVersion? minAppVersion;
+
@@ … @@
     this.rateLimitPerMinute = 300,
+    this.minAppVersion,
@@ fromEnvironment @@
       rateLimitPerMinute: number('RATE_LIMIT', 0, 1000000) ?? 300,
+      minAppVersion: switch (text('MIN_APP_VERSION')) {
+        null => null,
+        final value => AppVersion.parse(value), // FormatException jak wyżej
+      },
     );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (153 linii)</summary>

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

  /// Najstarsza obsługiwana wersja aplikacji (`null`: każda).
  final AppVersion? minAppVersion;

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
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CA`,
  /// `CORS_ORIGINS` (lista po przecinkach), `RATE_LIMIT` (na minutę)
  /// i `MIN_APP_VERSION`.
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
    );
  }
}
```

</details>

### Włączenie middleware w `buildHandler`

`buildHandler` dostaje opcjonalny parametr `minAppVersion`. Dzieją się w nim dwie rzeczy. Po pierwsze, `/api/info` podaje teraz minimalną wersję, żeby aplikacja mogła napisać użytkownikowi, do jakiej wersji ma się zaktualizować. Handler stał się przez to domknięciem nad `minAppVersion`, więc z osobnej funkcji `_info` przeniesiono go do definicji trasy. Zapis `'minAppVersion': ?minAppVersion?.toString()` to element mapy *null-aware*: gdy wartość jest `null`, klucza w ogóle nie ma w odpowiedzi.

Po drugie, middleware trafia do potoku, ale tylko wtedy, gdy minimalna wersja jest ustawiona:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
+import 'http/app_version.dart';
@@ buildHandler(...) @@
   TokenBuckets? rateLimiter,
+  AppVersion? minAppVersion,
 }) {
@@ … @@
   final api = Router()
-    ..methods('/info', {'GET': _info})
+    ..methods('/info', {
+      'GET': (Request request) => jsonResponse({
+        'apiVersion': apiVersion,
+        'serverTime': DateTime.now().toUtc().toIso8601String(),
+        'minAppVersion': ?minAppVersion?.toString(),
+      }),
+    })
@@ … @@
       .addMiddleware(cors(corsOrigins))
       .addMiddleware(errorHandling());
+  if (minAppVersion != null) {
+    pipeline = pipeline.addMiddleware(requireAppVersion(minAppVersion));
+  }
   if (rateLimiter != null) {
@@ … @@
-Response _info(Request request) {
-  return jsonResponse({
-    'apiVersion': apiVersion,
-    'serverTime': DateTime.now().toUtc().toIso8601String(),
-  });
-}
```

Miejsce w potoku nie jest przypadkowe. Żądanie przechodzi przez middleware od góry do dołu:

```mermaid
flowchart TB
    R["żądanie"] --> L["logRequests, requestId"]
    L --> S["securityHeaders, cors"]
    S --> E["errorHandling"]
    E --> V["requireAppVersion"]
    V --> RL["rateLimit"]
    RL --> A["limitBody … authentication"]
    A --> T["trasy"]
    V -. "za stara wersja:<br/>wyjątek UpgradeRequired" .-> E
```

`requireAppVersion` stoi zaraz **za** obsługą błędów. Wyjątek `UpgradeRequired` wraca więc do `errorHandling`, który zamienia go na odpowiedź `426`, a ta po drodze dostaje nagłówki CORS i bezpieczeństwa. Bez CORS aplikacja webowa nie mogłaby odczytać treści błędu. Jednocześnie middleware stoi **przed** limitem żądań i uwierzytelnianiem, więc stara aplikacja nie zużywa limitu i nie dociera do sprawdzania tokenu. Nie ma sensu sprawdzać tokenu klienta, którego i tak odrzucimy.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (132 linii)</summary>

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
import 'http/app_version.dart';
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
import 'live/hub.dart';
import 'live/live_handler.dart';
import 'live/sse_routes.dart';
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
  required LiveHub live,
  OidcVerifier? oidc,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
  Set<String> corsOrigins = const {},
  TokenBuckets? rateLimiter,
  AppVersion? minAppVersion,
}) {
  // Trasy chronione: wszystko, czego nie ma na liście publicznej.
  final protected = Router(notFoundHandler: _apiNotFound);
  addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
  addTaskRoutes(
    protected,
    repository,
    onTaskDeleted: attachments.deleteAll,
    onTaskChanged: (projectId, change, taskId, task) =>
        live.publish(projectId, change, taskId, task: task),
  );
  addAttachmentRoutes(protected, repository, attachments);
  addSseRoutes(protected, repository, live);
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
  if (minAppVersion != null) {
    pipeline = pipeline.addMiddleware(requireAppVersion(minAppVersion));
  }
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

Response _apiNotFound(Request request) =>
    throw NotFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

</details>

### Przekazanie konfiguracji przy starcie

Serwer startuje w dwóch miejscach: `bin/server.dart` (produkcja) i `tool/dev.dart` (tryb deweloperski z przeładowaniem). W obu dochodzi ta sama zmiana: minimalna wersja z konfiguracji trafia do `buildHandler` (dla HTTP) i do `LiveHub` (dla kanału na żywo, sekcja 5):

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart` (w obu tak samo):

```diff
-  final live = LiveHub(repository, sessions, EventLog(db));
+  final live = LiveHub(
+    repository,
+    sessions,
+    EventLog(db),
+    minAppVersion: config.minAppVersion,
+  );
@@ … @@
     maxBodyBytes: config.maxBodyBytes,
+    minAppVersion: config.minAppVersion,
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (103 linii)</summary>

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
  final repository = SqliteRepository(db);
  final oidc = oidcVerifierFor(config);
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (69 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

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
  final live = LiveHub(
    repository,
    sessions,
    EventLog(db),
    minAppVersion: config.minAppVersion,
  );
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
  );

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

## 5. Kanał na żywo: nowe pole w protokole

Połączenie WebSocket zaczyna się zwykłym żądaniem HTTP, więc middleware widzi je jak każde inne. Przeglądarkowe API WebSocket nie pozwala jednak ustawić własnych nagłówków, a `WebSocketChannel.connect` ze wspólnego kodu też ich nie przyjmuje. Wersję przesyłamy więc w wiadomości `authenticate`, jako **nowe, opcjonalne pole** `appVersion`. To zmiana zgodna wstecz: stary klient go nie wysyła, a serwer bez niego zachowuje się jak dotąd.

Przebieg dla zbyt starej aplikacji:

```mermaid
sequenceDiagram
    participant W as LiveWatcher (aplikacja 1.0.0)
    participant H as LiveHub (minimum 1.2.0)
    W->>H: połączenie WebSocket
    H-->>W: welcome
    W->>H: authenticate { accessToken, appVersion: "1.0.0" }
    Note over H: wersja za stara:<br/>tokenu nawet nie sprawdzamy
    H-->>W: zamknięcie, kod 4426
    Note over W: ponowne łączenie nic nie da:<br/>zdarzenie LiveUpgradeRequired, koniec pracy
```

### Nowe pole w wiadomości `authenticate`

Pole jest opcjonalne w obie strony. Przy odczycie brak klucza daje `null`, a przy zapisie element `'appVersion': ?appVersion` pomija klucz, gdy wartości nie ma. Stary serwer, który nie zna pola, po prostu je zignoruje:

Plik `packages/taskboard_shared/lib/src/live/messages.dart`:

```diff
     {'type': 'authenticate', 'accessToken': final String token} => Authenticate(
       token,
+      appVersion: json['appVersion'] as String?,
     ),
@@ … @@
 final class Authenticate extends ClientMessage {
   final String accessToken;
-  const Authenticate(this.accessToken);
 
+  /// Wersja aplikacji (moduł 6.1). Pole opcjonalne: starsze klienty go
+  /// nie wysyłają, więc zmiana jest zgodna wstecz.
+  final String? appVersion;
+  const Authenticate(this.accessToken, {this.appVersion});
+
   @override
   Map<String, Object?> toJson() => {
     'type': 'authenticate',
     'accessToken': accessToken,
+    'appVersion': ?appVersion,
   };
```

### Serwer: kod zamknięcia `4426`

Kody zamknięcia z zakresu `4000–4999` są do dowolnego użytku aplikacji. Nasze naśladują statusy HTTP (`4401`, `4403`), więc za starą wersję oznacza `4426`:

Plik `packages/taskboard_server/lib/src/live/live_handler.dart`:

```diff
   static const authTimeout = 4408;
+  static const upgradeRequired = 4426;
   static const serverShutdown = 4503;
```

`LiveHub` sprawdza wersję jako **pierwszą** rzecz po otrzymaniu `authenticate`, jeszcze przed tokenem. Reguły są takie same jak w middleware HTTP: brak wersji przepuszcza, za stara albo nieczytelna wersja zamyka połączenie. Kanał na żywo nie ma osobnej odpowiedzi „400”, więc nieczytelna wersja też kończy się kodem `4426`:

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
   final Duration authTimeout;
+
+  /// Najstarsza obsługiwana wersja aplikacji (moduł 6.1).
+  final AppVersion? minAppVersion;
@@ … @@
     this.authTimeout = const Duration(seconds: 5),
+    this.minAppVersion,
   });
@@ … @@
-      case Authenticate(:final accessToken):
+      case Authenticate(:final accessToken, :final appVersion):
+        if (!_versionAccepted(appVersion)) {
+          connection.close(CloseCodes.upgradeRequired, 'Zaktualizuj aplikację');
+          return;
+        }
         final authenticated = _sessions.authenticate(accessToken);
@@ … @@
+  /// Jak middleware `requireAppVersion`: brak wersji jest w porządku,
+  /// wersja za stara (albo nieczytelna) nie.
+  bool _versionAccepted(String? text) {
+    final minimum = minAppVersion;
+    if (minimum == null || text == null) return true;
+    final version = AppVersion.tryParse(text);
+    return version != null && !(version < minimum);
+  }
```

Lokalna zmienna `minimum` w `_versionAccepted` nie jest tu przypadkowa. Promocja typu z `AppVersion?` na `AppVersion` po sprawdzeniu `== null` działa dla zmiennych lokalnych, ale nie dla publicznych pól klasy. Podklasa mogłaby takie pole zastąpić getterem, który za drugim razem zwróci `null`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/live_handler.dart</code> (47 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/live_handler.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_web_socket/shelf_web_socket.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import '../http/errors.dart';
import 'hub.dart';

/// Kody zamknięcia połączenia. Aplikacja może użyć tylko 1000 (normalne
/// zamknięcie) albo kodów 3000–4999; resztę zastrzega RFC 6455.
/// Kody 4xxx naśladują statusy HTTP, żeby łatwo je było zapamiętać.
abstract final class CloseCodes {
  static const normal = 1000;
  static const invalidMessage = 4400;
  static const unauthorized = 4401;
  static const forbidden = 4403;
  static const authTimeout = 4408;
  static const upgradeRequired = 4426;
  static const serverShutdown = 4503;
}

/// Kanał na żywo pod `/api/live`: protokół obsługuje [hub].
///
/// [pingInterval] to ping na poziomie protokołu WebSocket: wykrywa
/// zerwane połączenia (telefon bez zasięgu nie wyśle „zamykam”).
/// [allowedOrigins] (z CORS, moduł 4.6) ogranicza połączenia
/// z przeglądarek; klienci natywni nie wysyłają nagłówka `Origin`.
Handler liveHandler(
  LiveHub hub, {
  Duration pingInterval = const Duration(seconds: 20),
  Set<String> allowedOrigins = const {},
}) {
  final upgrade = webSocketHandler(
    (WebSocketChannel socket, String? _) => hub.accept(socket),
    pingInterval: pingInterval,
    allowedOrigins: allowedOrigins.isEmpty ? null : allowedOrigins,
  );

  return (Request request) {
    // Bez tego zwykłe żądanie HTTP dostałoby od shelf_web_socket stronę
    // HTML z kodem 404, a nie błąd API.
    if (request.headers['upgrade']?.toLowerCase() != 'websocket') {
      throw const BadRequest('Oczekiwano połączenia WebSocket');
    }
    return upgrade(request);
  };
}
```

</details>

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/hub.dart</code> (243 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/hub.dart
import 'dart:async';
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import '../auth/sessions.dart';
import '../data/repository.dart';
import 'event_log.dart';
import 'live_handler.dart' show CloseCodes;

/// Jedno połączenie kanału na żywo i jego stan: WebSocket albo strumień
/// SSE (moduł 5.5). Centrum nie musi wiedzieć, którym z nich wysyła.
class _Connection {
  final void Function(ServerMessage) _send;
  final void Function(int code, String reason) _close;
  AuthUser? user;
  final projects = <int>{};
  Timer? authTimer;
  var _closed = false;

  /// Strumień SSE obserwuje jeden projekt: bez niego nie ma po co trwać.
  final bool endsWithLastProject;

  _Connection(this._send, this._close, {this.endsWithLastProject = false});

  _Connection.socket(WebSocketChannel socket)
    : this(
        (message) => socket.sink.add(jsonEncode(message.toJson())),
        (code, reason) => socket.sink.close(code, reason),
      );

  /// Po zamknięciu nic nie wysyła: `publish` mógł wybrać to połączenie,
  /// zanim zostało zamknięte, a zapis do zamkniętego ujścia rzuca błąd.
  void send(ServerMessage message) {
    if (!_closed) _send(message);
  }

  void close(int code, String reason) {
    if (_closed) return;
    _closed = true;
    authTimer?.cancel();
    _close(code, reason);
  }
}

/// Centrum kanału na żywo: połączenia, uwierzytelnianie, subskrypcje
/// projektów i rozsyłanie zmian.
class LiveHub {
  final TaskboardRepository _repo;
  final SessionService _sessions;
  final EventLog events;
  final Duration authTimeout;

  /// Najstarsza obsługiwana wersja aplikacji (moduł 6.1).
  final AppVersion? minAppVersion;
  final _connections = <_Connection>{};

  LiveHub(
    this._repo,
    this._sessions,
    this.events, {
    this.authTimeout = const Duration(seconds: 5),
    this.minAppVersion,
  });

  int get connectionCount => _connections.length;

  /// Obsługuje nowe połączenie WebSocket.
  void accept(WebSocketChannel socket) {
    final connection = _Connection.socket(socket);
    _connections.add(connection);
    connection.send(const Welcome(liveProtocolVersion));
    // Kto nie przedstawi się w czasie, zostaje rozłączony: niezalogowane
    // połączenia nie mogą wisieć w nieskończoność.
    connection.authTimer = Timer(authTimeout, () {
      if (connection.user == null) {
        connection.close(CloseCodes.authTimeout, 'Brak uwierzytelnienia');
      }
    });
    socket.stream.listen(
      (data) => _onMessage(connection, data),
      onDone: () {
        connection.authTimer?.cancel();
        _connections.remove(connection);
      },
      onError: (Object _) {}, // zerwane połączenie: onDone posprząta
    );
  }

  Future<void> _onMessage(_Connection connection, Object? data) async {
    final ClientMessage message;
    try {
      if (data is! String) throw const FormatException('Oczekiwano tekstu');
      message = ClientMessage.fromJson(jsonDecode(data));
    } on FormatException catch (e) {
      connection.send(LiveError('bad_message', e.message));
      return;
    }

    final user = connection.user;
    switch (message) {
      case Ping(:final id):
        connection.send(Pong(id));
      case Authenticate(:final accessToken, :final appVersion):
        if (!_versionAccepted(appVersion)) {
          connection.close(CloseCodes.upgradeRequired, 'Zaktualizuj aplikację');
          return;
        }
        final authenticated = _sessions.authenticate(accessToken);
        if (authenticated == null) {
          connection.close(CloseCodes.unauthorized, 'Nieprawidłowy token');
          return;
        }
        connection
          ..user = authenticated
          ..authTimer?.cancel();
        connection.send(Authenticated(authenticated.userId));
      case Subscribe() || Unsubscribe() when user == null:
        connection.close(CloseCodes.unauthorized, 'Najpierw authenticate');
      case Subscribe(:final projectId, :final since):
        if (await _repo.roleFor(projectId, user!.userId) == null) {
          // Jak w REST: cudzy projekt wygląda jak nieistniejący.
          connection.send(LiveError('not_found', 'Nie ma projektu $projectId'));
          return;
        }
        // Od tego miejsca do końca gałęzi nie ma `await`: nowe zdarzenie
        // nie wejdzie między odtworzenie zaległych a dopisanie subskrypcji,
        // więc nic nie zginie i nic nie przyjdzie dwa razy.
        connection.projects.add(projectId);
        if (since case final since?) _catchUp(connection, projectId, since);
        connection.send(
          Subscribed(projectId, lastSeq: events.lastSeq(projectId)),
        );
      case Unsubscribe(:final projectId):
        connection.projects.remove(projectId);
    }
  }

  /// Jak middleware `requireAppVersion`: brak wersji jest w porządku,
  /// wersja za stara (albo nieczytelna) nie.
  bool _versionAccepted(String? text) {
    final minimum = minAppVersion;
    if (minimum == null || text == null) return true;
    final version = AppVersion.tryParse(text);
    return version != null && !(version < minimum);
  }

  /// Zdarzenia projektu dla odbiorcy spoza WebSocketu (SSE, moduł 5.5).
  /// Rolę w projekcie sprawdza wywołujący. Jak przy `subscribe`: od
  /// dopisania odbiorcy do odtworzenia zaległości nie ma `await`.
  Stream<ServerMessage> watch(AuthUser user, int projectId, {int? since}) {
    final controller = StreamController<ServerMessage>();
    final connection =
        _Connection(
            controller.add,
            (_, _) => controller.close(),
            endsWithLastProject: true,
          )
          ..user = user
          ..projects.add(projectId);
    // Wywoływane po rozłączeniu klienta (shelf anuluje subskrypcję
    // strumienia) i po zamknięciu przez centrum (po zdarzeniu „koniec”).
    controller.onCancel = () => _connections.remove(connection);
    _connections.add(connection);
    if (since case final since?) _catchUp(connection, projectId, since);
    return controller.stream;
  }

  /// Najwięcej zaległych zdarzeń odtwarzanych przy subskrypcji. Przy
  /// większej zaległości taniej pobrać stan projektu przez REST.
  static const maxCatchUp = 500;

  /// Wysyła zdarzenia o numerach większych niż [since] albo prośbę
  /// o resynchronizację, gdy części z nich już nie ma w dzienniku.
  void _catchUp(_Connection connection, int projectId, int since) {
    final oldest = events.oldestSeq(projectId);
    final missed = events.since(projectId, since, limit: maxCatchUp + 1);
    // Zdarzenia sprzed `oldest` zostały usunięte (moduł 8.3): nie wiemy,
    // co klient przegapił.
    final pruned = oldest != null && since < oldest - 1;
    if (pruned || missed.length > maxCatchUp) {
      connection.send(ResyncRequired(projectId));
      return;
    }
    missed.forEach(connection.send);
  }

  /// Zamyka wszystkie połączenia (np. przy wyłączaniu serwera, moduł 8.1).
  void closeAll(int code, String reason) {
    for (final connection in [..._connections]) {
      connection.close(code, reason);
    }
  }

  /// Zapisuje zmianę w dzienniku i rozsyła ją subskrybentom projektu.
  Future<void> publish(
    int projectId,
    TaskChange change,
    int taskId, {
    Task? task,
  }) async {
    final event = events.append(projectId, change, taskId, task: task);
    // Odbiorców wybieramy od razu po zapisie, przed pierwszym `await`.
    // Kto zasubskrybuje później, dostanie to zdarzenie w odtworzeniu
    // zaległości; gdyby trafił też tutaj, dostałby je dwa razy.
    final recipients = [
      for (final connection in _connections)
        if (connection.projects.contains(projectId)) connection,
    ];
    for (final connection in recipients) {
      final user = connection.user!; // subskrybuje tylko uwierzytelniony
      // Uprawnienia sprawdzamy przy KAŻDYM zdarzeniu: sesja mogła się
      // skończyć, a użytkownik mógł zostać usunięty z projektu.
      if (!_sessions.isActive(user.sessionId)) {
        connection.close(CloseCodes.unauthorized, 'Sesja wygasła');
      } else if (await _repo.roleFor(projectId, user.userId) == null) {
        connection.projects.remove(projectId);
        if (connection.projects.isEmpty && connection.endsWithLastProject) {
          connection.close(CloseCodes.forbidden, 'Brak dostępu do projektu');
        }
      } else {
        connection.send(event);
      }
    }
  }

  /// Zamyka połączenia sesji (wylogowanie z jednego urządzenia).
  void closeSession(int sessionId) =>
      _closeWhere((user) => user.sessionId == sessionId);

  /// Zamyka połączenia użytkownika (wylogowanie ze wszystkich urządzeń).
  void closeUser(int userId) => _closeWhere((user) => user.userId == userId);

  void _closeWhere(bool Function(AuthUser) test) {
    for (final connection in [..._connections]) {
      if (connection.user case final user? when test(user)) {
        connection.close(CloseCodes.unauthorized, 'Wylogowano');
      }
    }
  }
}
```

</details>

### Klient: `LiveWatcher` przestaje się łączyć

Do tej pory `LiveWatcher` po każdym zerwaniu połączenia próbował ponownie, z rosnącym odstępem (moduł 5.4). Przy kodzie `4426` to nie ma sensu: aplikacja nie zrobi się nowsza od czekania. Obserwator kończy więc pracę i informuje o tym nowym zdarzeniem `LiveUpgradeRequired`. Aplikacja może wtedy pokazać ekran aktualizacji zamiast wskaźnika „łączę ponownie”.

Do tej pory jedynym powodem zakończenia była wygasła sesja, więc `_end()` zawsze wysyłało `LiveSessionEnded`. Teraz powody są dwa, więc `_end` dostaje powód jako parametr:

Plik `packages/taskboard_shared/lib/src/client/live_watcher.dart`:

```diff
+/// Serwer nie obsługuje już tej wersji aplikacji (moduł 6.1): obserwator
+/// przestaje działać, trzeba zaktualizować aplikację.
+final class LiveUpgradeRequired extends LiveUpdate {
+  const LiveUpgradeRequired();
+}
@@ … @@
             case Welcome():
               final tokens = await api.tokens.read();
-              if (tokens == null) return _end();
-              send(Authenticate(tokens.accessToken));
+              if (tokens == null) return _end(const LiveSessionEnded());
+              send(
+                Authenticate(tokens.accessToken, appVersion: api.appVersion),
+              );
@@ … @@
       if (_stopped) return;
+      // Ponowne łączenie nic nie da: ta wersja aplikacji jest za stara.
+      if (socket.closeCode == 4426) return _end(const LiveUpgradeRequired());
       if (socket.closeCode == 4401 && !await _refreshSession()) {
-        return _end(); // token odrzucony, a odświeżenie się nie udało
+        // Token odrzucony, a odświeżenie się nie udało.
+        return _end(const LiveSessionEnded());
       }
@@ … @@
-  void _end() {
-    _updates.add(const LiveSessionEnded());
+  void _end(LiveUpdate reason) {
+    _updates.add(reason);
     unawaited(stop());
   }
```

`LiveUpdate` to klasa zapieczętowana, więc każdy `switch` po zdarzeniach obserwatora, który nie obsługuje nowego przypadku, przestanie się kompilować. To pożądane: kompilator pokaże wszystkie miejsca w aplikacji, które muszą zareagować na „za starą wersję”. W CLI jest jedno takie miejsce (sekcja 6).

Pełny plik poniżej zawiera też pominięcie nieczytelnych wiadomości z sekcji 2.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/live_watcher.dart</code> (186 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/live_watcher.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:web_socket_channel/web_socket_channel.dart';

import '../live/messages.dart';
import 'taskboard_api.dart';

/// Adres kanału na żywo dla adresu serwera: http → ws, https → wss.
Uri liveUri(Uri server) => server
    .replace(scheme: server.scheme == 'https' ? 'wss' : 'ws')
    .resolve('/api/live');

/// Co obserwator projektu zgłasza aplikacji.
sealed class LiveUpdate {
  const LiveUpdate();
}

/// Połączono i nadrobiono zaległości: dane są aktualne.
final class LiveConnected extends LiveUpdate {
  final int lastSeq;
  const LiveConnected(this.lastSeq);
}

final class LiveTaskChanged extends LiveUpdate {
  final TaskChanged event;
  const LiveTaskChanged(this.event);
}

/// Zaległości są za duże albo usunięte: pobierz stan projektu przez REST.
final class LiveResyncNeeded extends LiveUpdate {
  const LiveResyncNeeded();
}

/// Połączenie zerwane; następna próba za [retryIn].
final class LiveDisconnected extends LiveUpdate {
  final Duration retryIn;
  const LiveDisconnected(this.retryIn);
}

/// Sesja się skończyła: obserwator przestaje działać, trzeba się zalogować.
final class LiveSessionEnded extends LiveUpdate {
  const LiveSessionEnded();
}

/// Serwer nie obsługuje już tej wersji aplikacji (moduł 6.1): obserwator
/// przestaje działać, trzeba zaktualizować aplikację.
final class LiveUpgradeRequired extends LiveUpdate {
  const LiveUpgradeRequired();
}

/// Obserwuje projekt na żywo: łączy się ponownie po zerwaniu połączenia
/// (z rosnącym, losowo rozrzuconym odstępem) i nadrabia przegapione
/// zdarzenia od ostatniego znanego numeru.
class LiveWatcher {
  final TaskboardApi api;
  final int projectId;
  final WebSocketChannel Function(Uri) _connect;
  final Duration initialBackoff;
  final Duration maxBackoff;
  final _random = Random();
  final _updates = StreamController<LiveUpdate>();

  /// Numer ostatniego zdarzenia, które dotarło do aplikacji.
  int? lastSeq;

  WebSocketChannel? _socket;
  var _stopped = false;
  Timer? _retryTimer;
  Completer<void>? _retry;

  LiveWatcher(
    this.api,
    this.projectId, {
    WebSocketChannel Function(Uri)? connect,
    this.initialBackoff = const Duration(milliseconds: 500),
    this.maxBackoff = const Duration(seconds: 30),
    this.lastSeq,
  }) : _connect = connect ?? WebSocketChannel.connect;

  /// Zdarzenia dla aplikacji. Obserwacja zaczyna się przy subskrypcji.
  Stream<LiveUpdate> get updates {
    if (!_updates.hasListener) unawaited(_run());
    return _updates.stream;
  }

  Future<void> stop() async {
    if (_stopped) return;
    _stopped = true;
    // Przerywamy czekanie na ponowną próbę: aktywny Timer nie pozwoliłby
    // programowi się zakończyć.
    _retryTimer?.cancel();
    if (_retry case final retry? when !retry.isCompleted) retry.complete();
    // Zamknięcie czeka na odpowiedź serwera, której może nie być.
    await _socket?.sink
        .close(1000)
        .timeout(const Duration(seconds: 1), onTimeout: () {});
    // Bez `await`: przyszłość z close() kończy się dopiero, gdy słuchacz
    // odbierze koniec strumienia, a wstrzymany słuchacz nie odbierze go nigdy.
    unawaited(_updates.close());
  }

  Future<void> _run() async {
    var attempt = 0;
    while (!_stopped) {
      final socket = _socket = _connect(liveUri(api.baseUrl));
      void send(ClientMessage m) => socket.sink.add(jsonEncode(m.toJson()));
      try {
        // Bez `await ready` błąd połączenia byłby nieobsłużonym wyjątkiem.
        await socket.ready;
        await for (final data in socket.stream) {
          final ServerMessage message;
          try {
            message = ServerMessage.fromJson(jsonDecode(data as String));
          } on FormatException {
            continue; // uszkodzona wiadomość nie może zatrzymać obserwacji
          }
          switch (message) {
            case Welcome():
              final tokens = await api.tokens.read();
              if (tokens == null) return _end(const LiveSessionEnded());
              send(
                Authenticate(tokens.accessToken, appVersion: api.appVersion),
              );
            case Authenticated():
              send(Subscribe(projectId, since: lastSeq));
            // Zdarzenie, które już znamy (np. z odtworzenia), pomijamy.
            case TaskChanged event when event.seq <= (lastSeq ?? 0):
              break;
            case TaskChanged event:
              lastSeq = event.seq;
              _updates.add(LiveTaskChanged(event));
            case ResyncRequired():
              _updates.add(const LiveResyncNeeded());
            case Subscribed(lastSeq: final seq):
              attempt = 0; // udane połączenie zeruje odstęp
              lastSeq = seq;
              _updates.add(LiveConnected(seq));
            case Pong() || LiveError() || UnknownServerMessage():
              break;
          }
        }
      } on WebSocketChannelException {
        // nie udało się połączyć: spróbujemy ponownie
      }
      if (_stopped) return;
      // Ponowne łączenie nic nie da: ta wersja aplikacji jest za stara.
      if (socket.closeCode == 4426) return _end(const LiveUpgradeRequired());
      if (socket.closeCode == 4401 && !await _refreshSession()) {
        // Token odrzucony, a odświeżenie się nie udało.
        return _end(const LiveSessionEnded());
      }
      final delay = _backoff(attempt++);
      _updates.add(LiveDisconnected(delay));
      final retry = _retry = Completer<void>();
      _retryTimer = Timer(delay, retry.complete);
      await retry.future;
    }
  }

  /// Odstęp rośnie dwukrotnie z każdą próbą, do [maxBackoff], z losowym
  /// rozrzutem 50–100%: po awarii serwera tysiące telefonów nie połączą
  /// się ponownie w tej samej milisekundzie.
  Duration _backoff(int attempt) {
    final base = initialBackoff * pow(2, min(attempt, 16));
    final capped = base > maxBackoff ? maxBackoff : base;
    return capped * (0.5 + _random.nextDouble() * 0.5);
  }

  /// `false`: sesja się skończyła. Błąd sieci przy odświeżaniu jej nie
  /// kończy: obserwator spróbuje ponownie po zwykłym odstępie.
  Future<bool> _refreshSession() async {
    try {
      return await api.refreshSession();
    } on Exception {
      return true;
    }
  }

  void _end(LiveUpdate reason) {
    _updates.add(reason);
    unawaited(stop());
  }
}
```

</details>

## 6. Klient

Klient ma dwa zadania: **przedstawiać się** w każdym żądaniu i **rozpoznawać** odpowiedź „jesteś za stary”, żeby aplikacja mogła zareagować inaczej niż na zwykły błąd.

### `TaskboardApi`: nagłówek i rozpoznanie błędu

Wersję aplikacji podaje się raz, w konstruktorze. Wszystkie żądania przechodzą przez jedną metodę `_sendOnce`, więc nagłówek wystarczy dołożyć w jednym miejscu. Rozpoznanie błędu to getter na `ApiException`, który porównuje typ z Problem Details ze wspólną stałą. Nie porównuje statusu `426`: dlaczego, wyjaśnia pułapka w sekcji 4.

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
+import '../app_version.dart';
@@ class ApiException @@
   int get status => problem.status;
 
+  /// Serwer nie obsługuje już tej wersji aplikacji (moduł 6.1).
+  bool get upgradeRequired => problem.type == upgradeRequiredType;
+
@@ class TaskboardApi @@
   final TokenStore tokens;
 
+  /// Wersja aplikacji wysyłana w każdym żądaniu (moduł 6.1).
+  final String? appVersion;
+
@@ … @@
-  TaskboardApi(this.baseUrl, {http.Client? client, TokenStore? tokens})
-    : _http = client ?? http.Client(),
-      tokens = tokens ?? MemoryTokenStore();
+  TaskboardApi(
+    this.baseUrl, {
+    http.Client? client,
+    TokenStore? tokens,
+    this.appVersion,
+  }) : _http = client ?? http.Client(),
+       tokens = tokens ?? MemoryTokenStore();
@@ _sendOnce(...) @@
     request.headers['accept'] = 'application/json';
+    if (appVersion case final version?) {
+      request.headers[appVersionHeader] = version;
+    }
     if (tokens != null) {
```

`if (appVersion case final version?)` to wzorzec *null-check*: dopasuje się tylko wtedy, gdy pole nie jest `null`, i od razu daje niepustą zmienną `version`. To ten sam problem z promocją pól co w `LiveHub`, rozwiązany bez osobnej zmiennej lokalnej.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (340 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
import '../app_version.dart';
import '../auth.dart';
import '../models/attachment.dart';
import '../models/page.dart';
import '../models/project.dart';
import '../models/task.dart';
import '../problem.dart';

/// Błąd zwrócony przez API: status `4xx` albo `5xx` z opisem [problem].
final class ApiException implements Exception {
  final Problem problem;

  const ApiException(this.problem);

  int get status => problem.status;

  /// Serwer nie obsługuje już tej wersji aplikacji (moduł 6.1).
  bool get upgradeRequired => problem.type == upgradeRequiredType;

  @override
  String toString() => problem.toString();
}

/// Gdzie klient trzyma tokeny: w pamięci, w pliku (CLI), w bezpiecznym
/// magazynie systemu (aplikacja Flutter, moduł 9.2).
abstract interface class TokenStore {
  Future<TokenPair?> read();
  Future<void> write(TokenPair? tokens);
}

class MemoryTokenStore implements TokenStore {
  TokenPair? _tokens;

  @override
  Future<TokenPair?> read() async => _tokens;

  @override
  Future<void> write(TokenPair? tokens) async => _tokens = tokens;
}

/// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
/// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
///
/// Dokłada token dostępu do żądań, a po `401` raz odświeża tokeny
/// i ponawia żądanie.
class TaskboardApi {
  final Uri baseUrl;
  final http.Client _http;
  final TokenStore tokens;

  /// Wersja aplikacji wysyłana w każdym żądaniu (moduł 6.1).
  final String? appVersion;

  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
  /// samym czasie dostały `401`.
  Future<bool>? _refreshing;

  TaskboardApi(
    this.baseUrl, {
    http.Client? client,
    TokenStore? tokens,
    this.appVersion,
  }) : _http = client ?? http.Client(),
       tokens = tokens ?? MemoryTokenStore();

  void close() => _http.close();

  Future<Map<String, Object?>> health() async =>
      await _send('GET', healthPath) as Map<String, Object?>;

  Future<Map<String, Object?>> info() async =>
      await _send('GET', infoPath) as Map<String, Object?>;

  /// Rejestracja; zwraca komunikat dla użytkownika.
  Future<String> register(Credentials credentials) async =>
      ((await _send('POST', '$apiPrefix/auth/register', credentials.toJson())
              as Map)['message']
          as String);

  Future<void> verifyEmail(String token) => _send(
    'POST',
    '$apiPrefix/auth/verify-email',
    TokenConfirmation(token).toJson(),
  );

  Future<void> requestPasswordReset(String email) => _send(
    'POST',
    '$apiPrefix/auth/password-reset',
    PasswordResetRequest(email).toJson(),
  );

  Future<void> resetPassword(String token, String password) => _send(
    'POST',
    '$apiPrefix/auth/password-reset/confirm',
    TokenConfirmation(token, password: password).toJson(),
  );

  Future<void> login(LoginRequest request) async => tokens.write(
    TokenPair.fromJson(
      await _send('POST', '$apiPrefix/auth/login', request.toJson())
          as Map<String, Object?>,
    ),
  );

  /// Logowanie ID tokenem od zewnętrznego dostawcy tożsamości.
  Future<void> loginWithIdToken(OidcLoginRequest request) async => tokens.write(
    TokenPair.fromJson(
      await _send('POST', '$apiPrefix/auth/oidc', request.toJson())
          as Map<String, Object?>,
    ),
  );

  /// Wylogowuje bieżące urządzenie. Tokeny znikają lokalnie nawet wtedy,
  /// gdy serwer jest nieosiągalny.
  Future<void> logout() async {
    try {
      await _send('POST', '$apiPrefix/auth/logout');
    } finally {
      await tokens.write(null);
    }
  }

  Future<void> logoutEverywhere() async {
    await _send('POST', '$apiPrefix/auth/logout-all');
    await tokens.write(null);
  }

  Future<List<SessionInfo>> listSessions() async => [
    for (final s in await _send('GET', '$apiPrefix/auth/sessions') as List)
      SessionInfo.fromJson(s as Map<String, Object?>),
  ];

  Future<void> revokeSession(int id) =>
      _send('DELETE', '$apiPrefix/auth/sessions/$id');

  Future<List<Project>> listProjects() async => [
    for (final p in await _send('GET', '$apiPrefix/projects') as List)
      Project.fromJson(p as Map<String, Object?>),
  ];

  Future<Project> createProject(NewProject input) async => Project.fromJson(
    await _send('POST', '$apiPrefix/projects', input.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteProject(int id) =>
      _send('DELETE', '$apiPrefix/projects/$id');

  Future<List<Member>> listMembers(int projectId) async => [
    for (final m
        in await _send('GET', '$apiPrefix/projects/$projectId/members') as List)
      Member.fromJson(m as Map<String, Object?>),
  ];

  /// Dodaje członka albo zmienia jego rolę (wymaga roli właściciela).
  Future<Member> setMember(int projectId, MemberRequest request) async =>
      Member.fromJson(
        await _send(
          'POST',
          '$apiPrefix/projects/$projectId/members',
          request.toJson(),
        ) as Map<String, Object?>,
      );

  Future<void> removeMember(int projectId, int userId) =>
      _send('DELETE', '$apiPrefix/projects/$projectId/members/$userId');

  Future<Page<Task>> listTasks(
    int projectId, {
    bool? done,
    String? search,
    String? cursor,
    int? limit,
  }) async {
    final query = {
      if (done != null) 'done': '$done',
      'q': ?search,
      'cursor': ?cursor,
      if (limit != null) 'limit': '$limit',
    };
    final path = Uri(
      path: '$apiPrefix/projects/$projectId/tasks',
      queryParameters: query.isEmpty ? null : query,
    ).toString();
    return Page.fromJson(
      await _send('GET', path) as Map<String, Object?>,
      Task.fromJson,
    );
  }

  Future<Task> getTask(int id) async => Task.fromJson(
    await _send('GET', '$apiPrefix/tasks/$id') as Map<String, Object?>,
  );

  Future<Task> createTask(int projectId, NewTask input) async => Task.fromJson(
    await _send('POST', '$apiPrefix/projects/$projectId/tasks', input.toJson())
        as Map<String, Object?>,
  );

  Future<Task> updateTask(int id, TaskPatch patch) async => Task.fromJson(
    await _send('PATCH', '$apiPrefix/tasks/$id', patch.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');

  Future<List<Attachment>> listAttachments(int taskId) async => [
    for (final a
        in await _send('GET', '$apiPrefix/tasks/$taskId/attachments') as List)
      Attachment.fromJson(a as Map<String, Object?>),
  ];

  /// Wysyła plik jako `multipart/form-data` w polu `file`.
  Future<Attachment> uploadAttachment(
    int taskId,
    String filename,
    List<int> bytes,
  ) async {
    http.BaseRequest build() =>
        http.MultipartRequest(
            'POST',
            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
          )
          ..files.add(
            http.MultipartFile.fromBytes('file', bytes, filename: filename),
          );
    return Attachment.fromJson(
      await _sendRequest(build) as Map<String, Object?>,
    );
  }

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) {
    http.BaseRequest build() {
      final request = http.Request(method, baseUrl.resolve(path));
      if (body != null) {
        request.headers['content-type'] = 'application/json; charset=utf-8';
        request.body = jsonEncode(body);
      }
      return request;
    }

    return _sendRequest(build);
  }

  /// [build] tworzy żądanie od nowa: wysłanego `BaseRequest` nie da się
  /// wysłać drugi raz, a po odświeżeniu tokenów ponawiamy żądanie.
  Future<Object?> _sendRequest(http.BaseRequest Function() build) async {
    final used = await tokens.read();
    final first = build();
    // 401 z logowania czy odświeżania to ostateczna odpowiedź.
    final retryable = !{
      '$apiPrefix/auth/login',
      '$apiPrefix/auth/oidc',
      '$apiPrefix/auth/refresh',
    }.contains(first.url.path);
    var response = await _sendOnce(first, used);
    if (response.statusCode == 401 && used != null && retryable) {
      final current = await tokens.read();
      // Ktoś już odświeżył tokeny, gdy to żądanie było w drodze: wystarczy
      // je ponowić. Inaczej odświeżamy sami (jedno odświeżanie naraz).
      if (current == null || current.accessToken == used.accessToken) {
        await _refreshTokens();
      }
      // Po udanym odświeżeniu ponawiamy z nowym tokenem. Po nieudanym
      // tokenów już nie ma: ponawiamy bez nich, bo żądanie mogło być
      // publiczne (np. rejestracja), a odrzucił je tylko nieważny token.
      response = await _sendOnce(build(), await tokens.read());
    }
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
  }

  Future<http.Response> _sendOnce(
    http.BaseRequest request,
    TokenPair? tokens,
  ) async {
    request.headers['accept'] = 'application/json';
    if (appVersion case final version?) {
      request.headers[appVersionHeader] = version;
    }
    if (tokens != null) {
      request.headers['authorization'] = 'Bearer ${tokens.accessToken}';
    }
    return http.Response.fromStream(await _http.send(request));
  }

  /// Odświeża tokeny (np. gdy kanał na żywo odrzucił token). `false`:
  /// sesja się skończyła, trzeba zalogować się ponownie.
  Future<bool> refreshSession() => _refreshTokens();

  /// Jedno odświeżanie naraz: równoczesne wywołania dostają ten sam
  /// `Future`. Dwa odświeżenia tym samym tokenem serwer uznałby za
  /// kradzież tokenu i zakończyłby sesję.
  Future<bool> _refreshTokens() =>
      _refreshing ??= _refresh().whenComplete(() => _refreshing = null);

  Future<bool> _refresh() async {
    final current = await tokens.read();
    if (current == null) return false;
    final request = http.Request(
      'POST',
      baseUrl.resolve('$apiPrefix/auth/refresh'),
    );
    request.headers['content-type'] = 'application/json; charset=utf-8';
    request.body = jsonEncode(RefreshRequest(current.refreshToken).toJson());
    final response = await _sendOnce(request, null);
    if (response.statusCode != 200) {
      await tokens.write(null); // sesja się skończyła: trzeba się zalogować
      return false;
    }
    await tokens.write(
      TokenPair.fromJson(jsonDecode(response.body) as Map<String, Object?>),
    );
    return true;
  }

  Problem _problemFrom(http.Response response, String text) {
    final type = response.headers['content-type'] ?? '';
    if (type.startsWith(problemContentType)) {
      return Problem.fromJson(jsonDecode(text) as Map<String, Object?>);
    }
    // Błąd spoza naszego API, np. z proxy: budujemy opis ze statusu.
    return Problem(
      title: response.reasonPhrase ?? 'Błąd HTTP',
      status: response.statusCode,
      detail: text.isEmpty ? null : text,
    );
  }
}
```

</details>

### CLI: własna wersja i czytelne komunikaty

Klient CLI to też „aplikacja” i ma swój numer wersji, stałą `clientVersion`. Do ćwiczeń dochodzi opcja `--app-version`, którą można udawać starszego (albo nowszego) klienta bez budowania go od nowa. Pozostałe zmiany są w trzech miejscach, w których CLI rozmawia z użytkownikiem:

1. przy błędzie API: zamiast ogólnego „Błąd API” wyjaśnia, że trzeba się zaktualizować,
2. w poleceniu `info`: wypisuje minimalną wersję, jeśli serwer ją podał,
3. w poleceniu `watch`: obsługuje nowe zdarzenie `LiveUpgradeRequired` (bez tego kod by się nie skompilował, sekcja 5).

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
+/// Wersja tego klienta, wysyłana w nagłówku `x-app-version` (moduł 6.1).
+const clientVersion = '1.2.0';
+
@@ … @@
     ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
+    // Do ćwiczeń: udajemy starszą (albo nowszą) wersję klienta.
+    ..addOption('app-version', defaultsTo: clientVersion)
@@ … @@
     tokens: FileTokenStore.standard(),
+    appVersion: args.option('app-version'),
   );
   try {
     exitCode = await run(api, args);
   } on ApiException catch (e) {
-    stderr.writeln('Błąd API: $e');
+    stderr.writeln(
+      e.upgradeRequired
+          ? 'Ta wersja klienta (${api.appVersion}) jest za stara dla serwera. '
+                'Zaktualizuj klienta.\n${e.problem.detail}'
+          : 'Błąd API: $e',
+    );
@@ case ['info'] @@
+      if (info['minAppVersion'] case final String minimum) {
+        print('minimalna wersja klienta: $minimum (ta: ${api.appVersion})');
+      }
@@ case ['watch', final id] @@
+          case LiveUpgradeRequired():
+            print('Serwer wymaga nowszej wersji klienta: zaktualizuj go');
+            await sigint.cancel();
+            return 1;
```

Diff pomija jeszcze jedną drobną zmianę: tekst pomocy (`_usage`) wymienia nową opcję.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (391 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';
import 'package:taskboard_client/src/file_token_store.dart';
import 'package:taskboard_client/src/live.dart';
import 'package:taskboard_client/src/sse.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

/// Wersja tego klienta, wysyłana w nagłówku `x-app-version` (moduł 6.1).
const clientVersion = '1.2.0';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt]
                         [--app-version 1.0.0] <polecenie>

  health                       stan serwera
  register <e-mail>            załóż konto (hasło ze standardowego wejścia)
  verify-email <token>         potwierdź adres e-mail
  reset-request <e-mail>       poproś o link do resetu hasła
  reset-password <token>       ustaw nowe hasło (ze standardowego wejścia)
  login <e-mail> [--device=nazwa]
                               zaloguj (hasło ze standardowego wejścia)
  login-oidc <e-mail> [--idp=URL]
                               zaloguj przez lokalnego dostawcę tożsamości
  logout | logout-all          wyloguj to urządzenie | wszystkie
  sessions                     zalogowane urządzenia
  session-rm <sesja>           wyloguj wskazane urządzenie
  info                         wersja API i czas serwera
  projects                     lista projektów (z twoją rolą)
  members <projekt>            członkowie projektu
  member-add <projekt> <e-mail> viewer|editor|owner
                               dodaj członka albo zmień rolę
  member-rm <projekt> <użytkownik>
                               usuń członka (albo odejdź z projektu)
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
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)
  live-ping [liczba]           ping przez WebSocket i czas odpowiedzi
  watch <projekt>              zmiany zadań projektu na żywo (Ctrl+C kończy)
  events <projekt> [--since=N] to samo przez Server-Sent Events''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    // Do ćwiczeń: udajemy starszą (albo nowszą) wersję klienta.
    ..addOption('app-version', defaultsTo: clientVersion)
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
    ..addOption('since')
    ..addOption('idp', defaultsTo: 'https://localhost:9443')
    ..addOption('device', defaultsTo: 'CLI (${Platform.localHostname})');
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
    tokens: FileTokenStore.standard(),
    appVersion: args.option('app-version'),
  );
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln(
      e.upgradeRequired
          ? 'Ta wersja klienta (${api.appVersion}) jest za stara dla serwera. '
                'Zaktualizuj klienta.\n${e.problem.detail}'
          : 'Błąd API: $e',
    );
    exitCode = 1;
  } on FormatException catch (e) {
    stderr.writeln('Niepoprawny argument: ${e.message} (${e.source})');
    exitCode = 64; // EX_USAGE
  } on HandshakeException catch (e) {
    stderr.writeln('Błąd TLS: ${(e.osError?.message ?? e.message).trim()}');
    exitCode = 69; // EX_UNAVAILABLE
  } on WebSocketChannelException catch (e) {
    stderr.writeln('Błąd połączenia na żywo: ${e.message}');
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
      if (info['minAppVersion'] case final String minimum) {
        print('minimalna wersja klienta: $minimum (ta: ${api.appVersion})');
      }
    case ['register', final email]:
      final password = readPassword('Hasło: ');
      print(await api.register(Credentials(email: email, password: password)));
    case ['verify-email', final token]:
      await api.verifyEmail(token);
      print('Adres e-mail potwierdzony');
    case ['reset-request', final email]:
      await api.requestPasswordReset(email);
      print('Jeśli konto istnieje, link do resetu jest w drodze');
    case ['reset-password', final token]:
      await api.resetPassword(token, readPassword('Nowe hasło: '));
      print('Hasło zmienione');
    case ['login', final email]:
      final password = readPassword('Hasło: ');
      await api.login(
        LoginRequest(
          Credentials(email: email, password: password),
          device: args.option('device')!,
        ),
      );
      print('Zalogowano jako ${normalizeEmail(email)}');
    case ['login-oidc', final email]:
      // Prawdziwa aplikacja otworzyłaby stronę logowania dostawcy
      // (Authorization Code + PKCE). Lokalny dostawca ma skrót /dev/login.
      final idp = httpClient(args.option('ca'));
      final response = await idp.post(
        Uri.parse(args.option('idp')!).resolve('/dev/login'),
        body: jsonEncode({'email': email, 'audience': 'taskboard'}),
      );
      idp.close();
      final idToken = (jsonDecode(response.body) as Map)['id_token'] as String;
      await api.loginWithIdToken(
        OidcLoginRequest(idToken, device: args.option('device')!),
      );
      print('Zalogowano przez dostawcę tożsamości jako $email');
    case ['logout']:
      await api.logout();
      print('Wylogowano');
    case ['logout-all']:
      await api.logoutEverywhere();
      print('Wylogowano ze wszystkich urządzeń');
    case ['sessions']:
      for (final s in await api.listSessions()) {
        final mark = s.current ? '*' : ' ';
        print(
          '$mark ${s.id}\t${s.device}\tostatnio: ${dateToJson(s.lastUsedAt)}',
        );
      }
    case ['session-rm', final id]:
      await api.revokeSession(int.parse(id));
      print('Wylogowano sesję $id');
    case ['projects']:
      for (final project in await api.listProjects()) {
        print('${project.id}\t${project.name}\t(${project.role.name})');
      }
    case ['members', final projectId]:
      for (final m in await api.listMembers(int.parse(projectId))) {
        print('${m.userId}\t${m.email}\t${m.role.name}');
      }
    case ['member-add', final projectId, final email, final role]:
      final member = await api.setMember(
        int.parse(projectId),
        MemberRequest(email: email, role: ProjectRole.fromJson(role)),
      );
      print('${member.email} ma teraz rolę ${member.role.name}');
    case ['member-rm', final projectId, final userId]:
      await api.removeMember(int.parse(projectId), int.parse(userId));
      print('Usunięto użytkownika $userId z projektu $projectId');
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
    case ['watch', final id]:
      final projectId = int.parse(id);
      final watcher = LiveWatcher(
        api,
        projectId,
        connect: (uri) => connectLive(uri, caFile: args.option('ca')),
      );
      // Ctrl+C: zamykamy połączenie porządnie, kodem 1000.
      final sigint = ProcessSignal.sigint.watch().listen((_) => watcher.stop());
      await for (final update in watcher.updates) {
        switch (update) {
          case LiveConnected(:final lastSeq):
            print(
              'Obserwuję projekt $projectId (ostatnie zdarzenie: $lastSeq)',
            );
          case LiveTaskChanged(
            event: TaskChanged(
              :final seq,
              :final change,
              :final taskId,
              :final task,
            ),
          ):
            print(
              '#$seq ${change.name} zadanie $taskId'
              '${task == null ? '' : ': ${task.title} [${task.done ? 'x' : ' '}]'}',
            );
          case LiveResyncNeeded():
            print('Za dużo zaległości: pobieram zadania od nowa');
            final page = await api.listTasks(projectId);
            page.items.forEach(printTask);
          case LiveDisconnected(:final retryIn):
            print('Rozłączono; ponowna próba za ${retryIn.inMilliseconds} ms');
          case LiveSessionEnded():
            print('Sesja wygasła: zaloguj się ponownie');
            await sigint.cancel();
            return 1;
          case LiveUpgradeRequired():
            print('Serwer wymaga nowszej wersji klienta: zaktualizuj go');
            await sigint.cancel();
            return 1;
        }
      }
      await sigint.cancel();
    case ['events', final id]:
      final projectId = int.parse(id);
      await api.listTasks(projectId); // dostęp + ewentualne odświeżenie
      final tokens = await api.tokens.read();
      final client = httpClient(args.option('ca'));
      final request = http.Request(
        'GET',
        api.baseUrl.resolve('/api/projects/$projectId/events'),
      )..headers['authorization'] = 'Bearer ${tokens!.accessToken}';
      if (args.option('since') case final since?) {
        request.headers['last-event-id'] = since;
      }
      final response = await client.send(request);
      if (response.statusCode != 200) {
        stderr.writeln('Błąd: HTTP ${response.statusCode}');
        return 1;
      }
      print('Obserwuję projekt $projectId przez SSE');
      await for (final event in parseSse(response.stream)) {
        final message = ServerMessage.fromJson(jsonDecode(event.data));
        if (message case TaskChanged(
          :final seq,
          :final change,
          :final taskId,
        )) {
          print('#$seq ${change.name} zadanie $taskId');
        } else {
          print('${event.event}: ${event.data}');
        }
      }
      client.close();
    case ['live-ping', ...final rest]:
      final count = rest.isEmpty ? 3 : int.parse(rest.single);
      final socket = connectLive(
        liveUri(Uri.parse(args.option('server')!)),
        caFile: args.option('ca'),
      );
      final messages = StreamIterator(
        socket.stream.map(
          (m) => ServerMessage.fromJson(jsonDecode(m as String)),
        ),
      );
      await messages.moveNext();
      print('Połączono: ${messages.current.toJson()}');
      for (var id = 1; id <= count; id++) {
        final stopwatch = Stopwatch()..start();
        socket.sink.add(jsonEncode(Ping(id).toJson()));
        await messages.moveNext();
        if (messages.current case Pong(id: final pongId)) {
          print('pong $pongId: ${stopwatch.elapsedMicroseconds} µs');
        }
      }
      await socket.sink.close(1000, 'koniec');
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

/// Czyta hasło ze standardowego wejścia. W terminalu bez echa, żeby nie
/// było widać go na ekranie ani w historii powłoki.
String readPassword(String prompt) {
  final terminal = stdin.hasTerminal;
  if (terminal) {
    stdout.write(prompt);
    stdin.echoMode = false;
  }
  try {
    return stdin.readLineSync() ?? '';
  } finally {
    if (terminal) {
      stdin.echoMode = true;
      stdout.writeln();
    }
  }
}
```

</details>

## 7. Testy

Pomocnicza funkcja `testHandler`, która buduje serwer do testów, przekazuje dalej nowy parametr.

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   TokenBuckets? rateLimiter,
+  AppVersion? minAppVersion,
 }) {
@@ … @@
     rateLimiter: rateLimiter,
+    minAppVersion: minAppVersion,
   );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (112 linii)</summary>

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
  LiveHub? live,
  Mailer? mailer,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
  bool tls = false,
  Set<String> corsOrigins = const {},
  TokenBuckets? rateLimiter,
  AppVersion? minAppVersion,
}) {
  final database = db ?? testDatabase();
  final repo = repository ?? SqliteRepository(database);
  final allSessions = sessions ?? testSessions(database);
  return buildHandler(
    repository: repo,
    attachments: AttachmentStore(
      Directory.systemTemp.createTempSync('taskboard_test').path,
    ),
    accounts: accounts ?? testAccounts(database, mailer: mailer),
    sessions: allSessions,
    live: live ?? LiveHub(repo, allSessions, EventLog(database)),
    oidc: oidc,
    publicDir: publicDir,
    maxBodyBytes: maxBodyBytes,
    tls: tls,
    corsOrigins: corsOrigins,
    rateLimiter: rateLimiter,
    minAppVersion: minAppVersion,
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

Nowy plik testów sprawdza po kolei każdą decyzję z tego modułu. Większość testów wywołuje handler bezpośrednio, bez sieci (technika z modułu 1.1). Tylko ostatni uruchamia prawdziwy serwer, bo potrzebuje połączenia WebSocket:

| Test | Sprawdza decyzję z |
|------|--------------------|
| za stara wersja: `426` z typem `upgrade-required` | sekcji 4: nowy błąd API |
| wersja minimalna i nowsza przechodzą dalej | sekcji 3: porównanie liczbowe (`1.10.0`, numer kompilacji `+99`) |
| bez nagłówka przechodzi, nieczytelna wersja: `400` | sekcji 4: decyzje projektowe middleware |
| `health` i `info` działają dla każdej wersji | sekcji 4: trasy zawsze dostępne |
| klient z `shared`: nagłówek i `upgradeRequired` | sekcji 6: klient wysyła wersję i rozpoznaje błąd |
| kanał na żywo: kod `4426` | sekcji 5: wersja w `authenticate` |

„Przechodzą dalej” sprawdzamy statusem `401`: żądanie bez tokenu, które minęło sprawdzenie wersji, zatrzymuje się dopiero na uwierzytelnianiu. To prosty sposób, żeby potwierdzić, że middleware przepuścił żądanie, bez logowania się w teście.

```dart nocheck
// Plik: packages/taskboard_server/test/app_version_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/live/live_handler.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/io.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

void main() {
  const minimum = AppVersion(1, 2, 0);
  late Handler handler;

  setUp(() => handler = testHandler(minAppVersion: minimum));

  Future<Response> get(String path, {String? version}) async => handler(
    Request(
      'GET',
      Uri.parse('http://localhost$path'),
      headers: {appVersionHeader: ?version},
    ),
  );

  test('za stara wersja: 426 z typem upgrade-required', () async {
    final response = await get('/api/projects', version: '1.1.9');
    expect(response.statusCode, 426);
    final problem = Problem.fromJson(jsonDecode(await response.readAsString()));
    expect(problem.type, upgradeRequiredType);
    expect(problem.detail, contains('1.2.0'));
  });

  test('wersja minimalna i nowsza przechodzą dalej (tu: do 401)', () async {
    for (final version in ['1.2.0', '1.10.0', '2.0.0+99']) {
      expect((await get('/api/projects', version: version)).statusCode, 401);
    }
  });

  test('bez nagłówka przechodzi, nieczytelna wersja: 400', () async {
    expect((await get('/api/projects')).statusCode, 401);
    expect((await get('/api/projects', version: 'jutro')).statusCode, 400);
  });

  test('health i info działają dla każdej wersji', () async {
    expect((await get('/health', version: '0.1.0')).statusCode, 200);
    final info = await get('/api/info', version: '0.1.0');
    expect(jsonDecode(await info.readAsString()), {
      'apiVersion': apiVersion,
      'serverTime': isA<String>(),
      'minAppVersion': '1.2.0',
    });
  });

  test('klient z shared: nagłówek i upgradeRequired', () async {
    final old = TaskboardApi(
      Uri.parse('http://localhost'),
      client: clientFor(handler),
      appVersion: '1.0.0',
    );
    await expectLater(
      old.listProjects(),
      throwsA(
        isA<ApiException>().having((e) => e.upgradeRequired, 'upgrade', true),
      ),
    );
    final info = await old.info(); // info działa: można pokazać wymaganą wersję
    expect(info['minAppVersion'], '1.2.0');
  });

  test('kanał na żywo: za stara wersja zamyka połączenie kodem 4426', () async {
    final db = testDatabase();
    final sessions = testSessions(db);
    final repo = testRepository(db);
    final hub = LiveHub(repo, sessions, EventLog(db), minAppVersion: minimum);
    final server = await shelf_io.serve(
      testHandler(db: db, repository: repo, sessions: sessions, live: hub),
      'localhost',
      0,
    );
    addTearDown(() => server.close(force: true));
    final token = await loginAs(db, sessions);

    Future<IOWebSocketChannel> authenticate(String version) async {
      final socket = IOWebSocketChannel.connect(
        'ws://localhost:${server.port}/api/live',
      );
      socket.sink.add(
        jsonEncode(Authenticate(token, appVersion: version).toJson()),
      );
      await socket.stream.take(2).drain<void>().catchError((_) {});
      return socket;
    }

    final old = await authenticate('1.0.0');
    await old.sink.done;
    expect(old.closeCode, CloseCodes.upgradeRequired);

    final current = await authenticate('1.2.0'); // welcome + authenticated
    expect(current.closeCode, isNull);
    await current.sink.close();
  });
}
```

```
00:06 +186: All tests passed!
```

## 8. Sprawdzenie: stary i nowy klient

Serwer z minimalną wersją 1.2.0:

```bash
MIN_APP_VERSION=1.2.0 dart run bin/server.dart
```

Klient w aktualnej wersji i ten sam klient udający wersję 1.1.0:

```
$ dart run taskboard_client projects
1	Dom	(owner)
$ dart run taskboard_client --app-version 1.1.0 projects
Ta wersja klienta (1.1.0) jest za stara dla serwera. Zaktualizuj klienta.
Ta wersja aplikacji (1.1.0) nie jest już obsługiwana. Minimalna wersja: 1.2.0.
$ dart run taskboard_client --app-version 1.1.0 info
apiVersion=1 serverTime=… różnica zegarów=…
minimalna wersja klienta: 1.2.0 (ta: 1.1.0)
$ dart run taskboard_client --app-version 1.1.0 watch 1
Serwer wymaga nowszej wersji klienta: zaktualizuj go
```

curl z nagłówkiem starej wersji (bez nagłówków `date`, `x-request-id` i `server-timing`) i bez niego:

```
$ curl -i -H 'x-app-version: 1.1.0' http://localhost:8080/api/projects
HTTP/1.1 426 Status 426
vary: origin
content-length: 221
referrer-policy: no-referrer
x-frame-options: SAMEORIGIN
content-type: application/problem+json; charset=utf-8
x-xss-protection: 0
x-content-type-options: nosniff
content-security-policy: default-src 'none'; frame-ancestors 'none'

{"type":"upgrade-required","title":"Wymagana aktualizacja aplikacji","status":426,"detail":"Ta wersja aplikacji (1.1.0) nie jest już obsługiwana. Minimalna wersja: 1.2.0.","requestId":"89e880c73ddafa466f65c206789b725d"}
$ curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/api/projects
401
```

`Status 426` w linii statusu to ten sam drobiazg co `422` w module 2.3: `dart:io` nie ma opisu dla tego kodu. Klientom to nie przeszkadza, bo czytają liczbę i treść błędu.

> **We Flutterze:** wersję aplikacji odczytuje pakiet `package_info_plus` (`PackageInfo.fromPlatform()`, pole `version`). Przy `upgradeRequired` aplikacja pokazuje ekran „Zaktualizuj aplikację” z przyciskiem do sklepu, zamiast komunikatu o błędzie. Warto też sprawdzić `/api/info` przy starcie: użytkownik dowie się o konieczności aktualizacji, zanim zacznie coś wpisywać.

> **W produkcji:** oprócz twardego minimum przydaje się wersja **zalecana**, przy której aplikacja tylko proponuje aktualizację (ćwiczenie 3). Minimum podnosi się ostrożnie: najpierw sprawdź w logach (moduł 8.1), ile żądań przychodzi ze starszych wersji. Podniesienie minimum odcina tych użytkowników od razu.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Stare aplikacje | żyją miesiącami, serwer musi je obsługiwać | Serwera i aplikacji nie zaktualizujesz w tej samej chwili. |
| Zmiany zgodne wstecz | nowe opcjonalne pola, endpointy, typy wiadomości | Nowa wartość enuma **nie** jest bezpieczna dla starego klienta. |
| Tolerancyjny czytelnik | nieznane pola i wiadomości pomijane, nie błąd | `values.byName` rzuca `ArgumentError` dla nieznanej wartości. |
| Wersja aplikacji | nagłówek `x-app-version: 1.4.2` | Porównanie liczbowe: `1.10.0` > `1.9.0`. |
| Za stara wersja | `426` + `type: upgrade-required` | Klient rozpoznaje typ błędu, nie sam status. |
| Brak nagłówka | przepuszczamy (curl, skrypty, integracje) | Wymuszanie dotyczy tylko aplikacji, które się przedstawiły. |
| `/health`, `/api/info` | zawsze dostępne | Z `info` aplikacja wie, do jakiej wersji się zaktualizować. |
| WebSocket | `appVersion` w `authenticate`, zamknięcie `4426` | Przeglądarka nie wyśle własnego nagłówka przy połączeniu WebSocket. |

## Podsumowanie

- Serwer rozmawia jednocześnie z wieloma wersjami aplikacji, więc API zmieniamy przede wszystkim w sposób zgodny wstecz.
- Klienci muszą być tolerancyjni: nieznane pola, typy wiadomości i wartości enumów pomijają, a nie kończą pracy.
- Aplikacja przedstawia się nagłówkiem `x-app-version`; wersje porównujemy liczbowo, pole po polu.
- Za stara wersja dostaje `426` z `type: upgrade-required`, a w kanale na żywo zamknięcie `4426`. `/health` i `/api/info` działają zawsze.
- Nowe pole `appVersion` w `authenticate` pokazuje, jak rozszerzać protokół bez psucia starszych klientów.

---

## Ćwiczenia

### Ćwiczenie 1: Zgodna czy nie? (Przewidź wynik)

Które zmiany zepsują aplikację w wersji 1.2.0 (zbudowanej z obecnego `taskboard_shared`)?

1. `Task` w odpowiedzi dostaje pole `"priority": "high"`.
2. `POST /projects/{id}/tasks` zaczyna wymagać pola `priority`.
3. Pole `due` zmienia nazwę na `dueAt`.
4. Serwer zaczyna wysyłać wiadomość `{"type": "projectRenamed", ...}`.
5. Serwer zaczyna wysyłać `taskChanged` z `"change": "archived"`.
6. Maksymalna długość tytułu zadania spada z 200 do 100 znaków.

<details><summary>Odpowiedź</summary>

1. Bezpieczna: `Task.fromJson` pomija nieznane pola.
2. Zepsuje tworzenie zadań: stara aplikacja nie wysyła `priority` i dostanie `422`. Bezpiecznie: pole opcjonalne z wartością domyślną.
3. Zepsuje całą aplikację: wzorzec w `Task.fromJson` wymaga klucza `due` (nawet z wartością `null`), więc odczyt **każdego** zadania rzuci `FormatException`. Zmiana nazwy pola to w praktyce dodanie nowego (`dueAt`) i usunięcie starego dopiero wtedy, gdy minimalna wersja aplikacji zna już nowe.
4. Bezpieczna: `UnknownServerMessage`.
5. Po poprawce z tego modułu aplikacja przeżyje, ale pominie zdarzenie, więc lista zadań przestanie być aktualna. Przed poprawką `LiveWatcher` zakończyłby się błędem. Bezpiecznie: starszym klientom wysyłać `updated` albo `deleted`.
6. Zepsuje edycję dłuższych tytułów: stara aplikacja przepuści 150 znaków, a serwer odpowie `422`. Istniejące zadania z dłuższymi tytułami też staną się problemem przy każdej edycji.

</details>

### Ćwiczenie 2: Porównanie wersji (Znajdź błąd)

```dart nocheck
Middleware requireAppVersion(String minimum) {
  return (inner) => (request) {
    final version = request.headers['x-app-version'] ?? '0.0.0';
    if (version.compareTo(minimum) < 0) {
      return Response(426, body: 'Upgrade required');
    }
    return inner(request);
  };
}
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Porównanie napisów:** przy minimum `1.9.0` wersja `1.10.0` zostanie odrzucona, bo `'1.10.0' < '1.9.0'`.
2. **Brak nagłówka to `0.0.0`:** curl, skrypty i integracje dostaną `426`.
3. **Brak wyjątku dla `/health` i `/api/info`:** monitoring przestaje działać, a aplikacja nie może sprawdzić, jakiej wersji wymaga serwer.
4. **Odpowiedź tekstowa zamiast Problem Details:** klient nie ma po czym rozpoznać błędu (`type`), a odpowiedź nie przechodzi przez wspólną obsługę błędów (brak `requestId`).
5. **Numer kompilacji:** `1.2.0+57` porównany jako napis z `1.2.0` jest „większy”. Przy innym minimum podobne dopiski mogą dać błędny wynik.

</details>

### Ćwiczenie 3: Zalecana aktualizacja (Zadanie)

Dodaj zmienną `RECOMMENDED_APP_VERSION`. Gdy aplikacja jest nowsza niż minimum, ale starsza niż wersja zalecana, serwer obsługuje żądanie normalnie i dokłada nagłówek `x-app-update-available: 1.5.0`. CLI wypisuje wtedy na stderr jedną linię „Dostępna jest nowsza wersja klienta: 1.5.0”. O czym trzeba pamiętać, żeby aplikacja Flutter Web mogła odczytać ten nagłówek?

<details><summary>Propozycja rozwiązania</summary>

- Config: `recommendedAppVersion` (opcjonalne, nie mniejsze niż minimum, sprawdzane przy starcie).
- Middleware: po `await inner(request)` dla wersji starszej niż zalecana: `response.change(headers: {'x-app-update-available': '$recommended'})`. Jeśli ma też trafiać do odpowiedzi błędów, middleware musi stać **przed** `errorHandling` (na zewnątrz), bo wyjątek `ApiError` przelatuje przez middleware wewnętrzne bez odpowiedzi.
- `TaskboardApi`: zapamiętuje wartość nagłówka (np. `String? updateAvailable`) albo wywołuje callback przekazany w konstruktorze. CLI po zakończeniu polecenia wypisuje komunikat.
- Flutter Web: nagłówek musi być na liście `access-control-expose-headers` w CORS (moduł 4.6). Inaczej przeglądarka ukryje go przed aplikacją, choć widać go w narzędziach deweloperskich.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Server-Sent Events](../05-live/05-sse.md) · **Następny moduł:** [Offline i synchronizacja](02-synchronizacja.md) · [Spis treści](../README.md)
