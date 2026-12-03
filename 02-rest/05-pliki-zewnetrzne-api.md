---
id: "2.5"
title: "Pliki i zewnętrzne API"
difficulty: "intermediate"
section: "02-rest"
prerequisites:
  - "Walidacja i obsługa błędów"
  - "Isolate'y — prawdziwa równoległość (samouczek Darta, 8.4)"
---

# 2.5 Pliki i zewnętrzne API

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Walidacja i obsługa błędów](03-walidacja-bledy.md), z pierwszego samouczka: [Isolate'y](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/04-isolates.md)
- **Cele nauki:**
  1. Przyjmować pliki w żądaniach `multipart/form-data` i omijać pułapkę zawieszającego się parsera
  2. Ograniczać rozmiar treści żądań, także tych bez `content-length`
  3. Bezpiecznie zapisywać pliki od użytkowników: typ po zawartości, nazwa bez ścieżek
  4. Robić miniatury obrazów w osobnym isolacie i serwować pliki strumieniowo
  5. Wywoływać zewnętrzne usługi z timeoutem, który naprawdę przerywa żądanie

---

## 1. Załączniki w tablicy zadań

Do tej pory API przyjmowało i zwracało tylko JSON: małe porcje danych, które serwer w całości odczytuje, sprawdza wzorcem i zapisuje. Pliki od użytkowników działają inaczej. Są duże, przychodzą w innym formacie (`multipart/form-data`), a ich treść i nazwa mogą być złośliwe. Serwer musi je przyjąć, nie wpuszczając przy tym atakującego do systemu plików i nie dając się zapchać gigabajtami danych.

Na końcu modułu odwrócimy role: serwer sam będzie klientem zewnętrznej usługi i nauczy się przerywać żądania, które trwają za długo.

Zadania dostają załączniki: zdjęcia i dokumenty PDF. API:

| Metoda i ścieżka | Opis |
|------------------|------|
| `GET /api/tasks/{id}/attachments` | lista załączników |
| `POST /api/tasks/{id}/attachments` | nowy plik w polu `file` formularza `multipart/form-data` |
| `GET /api/tasks/{id}/attachments/{name}` | pobranie pliku |
| `GET /api/tasks/{id}/attachments/{name}/thumbnail` | miniatura obrazu (JPEG, 200 px szerokości) |

Pliki leżą na dysku w `<DATA_DIR>/attachments/<idZadania>/`. W bazie danych (od sekcji 3) nie trzymamy ich treści: bazy nie są dobrym miejscem na duże pliki, a katalog łatwo przenieść na osobny dysk albo do magazynu obiektów w chmurze.

### Co zbudujemy

1. **Magazyn plików** (sekcja 2): klasa `AttachmentStore`, która zapisuje pliki pod bezpieczną nazwą, rozpoznaje ich typ po zawartości i robi miniatury obrazów w osobnym isolacie.
2. **Limit rozmiaru** (sekcja 3): middleware `limitBody` i nowy błąd `413`, a w konfiguracji zmienne `DATA_DIR` i `MAX_BODY_BYTES`.
3. **Endpointy załączników** (sekcja 4): odbiór formularza `multipart` odporny na pułapkę zawieszającego się parsera i strumieniowe pobieranie plików.
4. **Spięcie z resztą** (sekcja 5): `buildHandler`, sprzątanie plików po usunięciu zadania, wspólna funkcja do testów, metody w `TaskboardApi` i polecenia w kliencie CLI.
5. **Wywołania zewnętrznych usług** (sekcja 6): timeout, który naprawdę przerywa żądanie HTTP. To przykład w osobnym projekcie, bez zmian w tablicy zadań.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

Zaczynamy od modelu załącznika w pakiecie wspólnym. To opis pliku zwracany przez API: bezpieczna nazwa na serwerze, rozmiar, rozpoznany typ i informacja, czy istnieje miniatura. Odczyt JSON-a działa tak samo jak w modelach z modułu 2.2:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/attachment.dart
/// Plik dołączony do zadania.
final class Attachment {
  /// Nazwa pliku na serwerze, bezpieczna do użycia w adresie.
  final String name;
  final int size;
  final String contentType;
  final bool hasThumbnail;

  const Attachment({
    required this.name,
    required this.size,
    required this.contentType,
    required this.hasThumbnail,
  });

  factory Attachment.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'name': String name,
      'size': int size,
      'contentType': String contentType,
      'hasThumbnail': bool hasThumbnail,
    } =>
      Attachment(
        name: name,
        size: size,
        contentType: contentType,
        hasThumbnail: hasThumbnail,
      ),
    _ => throw FormatException('Niepoprawny załącznik', json),
  };

  Map<String, Object?> toJson() => {
    'name': name,
    'size': size,
    'contentType': contentType,
    'hasThumbnail': hasThumbnail,
  };
}
```

Żeby aplikacja i klient API widzieli ten typ, model trzeba dopisać do eksportów biblioteki `packages/taskboard_shared/lib/taskboard_shared.dart`, tak jak pozostałe modele:

```dart nocheck
export 'src/models/attachment.dart';
```

## 2. Bezpieczny zapis plików od użytkowników

Plik od użytkownika to jedno z najgroźniejszych wejść do serwera. Trzy zasady:

1. **Nie ufaj nazwie.** Nazwa `../../.ssh/authorized_keys` doklejona do ścieżki katalogu wyjdzie poza niego. Nazwa z ukośnikami, znakami spoza ASCII czy setką znaków zepsuje adresy i systemy plików. Dlatego zapisujemy plik pod **własną** nazwą: losowy przedrostek (żeby dwa pliki `zdjecie.png` się nie nadpisały) i oczyszczona nazwa oryginalna (żeby użytkownik ją rozpoznał).
2. **Nie ufaj typowi.** Nagłówek `content-type` części formularza i rozszerzenie nazwy ustawia klient. Plik HTML z rozszerzeniem `.png`, serwowany potem jako `text/html`, to atak XSS na każdego, kto go otworzy. Typ rozpoznajemy po **sygnaturze**, czyli pierwszych bajtach pliku (PNG zaczyna się od `\x89PNG`, PDF od `%PDF-`). Rozszerzenie nazwy na dysku nadajemy według rozpoznanego typu.
3. **Biała lista typów.** Przyjmujemy tylko to, co aplikacja umie obsłużyć: obrazy i PDF.

Zasady realizuje plik `attachment_store.dart` w nowym katalogu `files/`. Są w nim:

- **`allowedContentTypes`**: biała lista typów, a obok niej mniejszy zbiór typów, dla których robimy miniatury (WebP i PDF jej nie dostają),
- **`AttachmentStore`**: magazyn z metodami `list`, `save`, `open` i `deleteAll`. Każde zadanie ma własny katalog, a miniatura leży obok pliku z końcówką `.thumb.jpg`,
- **`safeFileName`**: oczyszczanie nazwy od klienta (zasada 1),
- **`makeThumbnail`**: zmniejszenie obrazu do szerokości najwyżej 200 pikseli i zapis jako JPEG.

Najważniejsza jest metoda `save`. Najpierw rozpoznaje typ po pierwszych bajtach (`lookupMimeType` z pustą nazwą, więc rozszerzenie nie ma wpływu) i zwraca `null` dla typu spoza listy. Dopiero potem składa nazwę z losowego przedrostka, oczyszczonej nazwy bez rozszerzenia i rozszerzenia wynikającego z typu, i zapisuje plik:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/files/attachment_store.dart
import 'dart:io';
import 'dart:isolate';
import 'dart:math';
import 'dart:typed_data';

import 'package:image/image.dart' as img;
import 'package:mime/mime.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Typy plików, które przyjmujemy. Typ rozpoznajemy po zawartości,
/// a nie po nagłówku od klienta ani po rozszerzeniu.
const allowedContentTypes = {
  'image/png',
  'image/jpeg',
  'image/gif',
  'image/webp',
  'application/pdf',
};

const _imageTypes = {'image/png', 'image/jpeg', 'image/gif'};
const _thumbnailSuffix = '.thumb.jpg';

/// Załączniki zadań na dysku: `<dataDir>/attachments/<idZadania>/<nazwa>`.
class AttachmentStore {
  final String root;
  final _random = Random.secure();

  AttachmentStore(String dataDir) : root = '$dataDir/attachments';

  Directory _dir(int taskId) => Directory('$root/$taskId');

  Future<List<Attachment>> list(int taskId) async {
    final dir = _dir(taskId);
    if (!await dir.exists()) return const [];
    final files = await dir
        .list()
        .where((e) => e is File && !e.path.endsWith(_thumbnailSuffix))
        .cast<File>()
        .toList();
    return [for (final file in files..sort(_byPath)) await _describe(file)];
  }

  /// Zapisuje treść pod nową, bezpieczną nazwą. Zwraca `null`, gdy typ
  /// pliku jest niedozwolony. Typ rozpoznajemy po sygnaturze (pierwszych
  /// bajtach), a rozszerzenie nazwy na dysku nadajemy według tego typu.
  Future<Attachment?> save(
    int taskId,
    String? filename,
    Uint8List bytes,
  ) async {
    final detected = lookupMimeType(
      '',
      headerBytes: bytes.take(defaultMagicNumbersMaxLength).toList(),
    );
    if (detected == null || !allowedContentTypes.contains(detected)) {
      return null;
    }

    final dir = await _dir(taskId).create(recursive: true);
    final base = safeFileName(filename).split('.').first;
    final name = '${_randomPrefix()}-$base.${extensionFromMime(detected)}';
    final file = await File('${dir.path}/$name').writeAsBytes(bytes);

    if (_imageTypes.contains(detected)) {
      // Dekodowanie i skalowanie obrazu to ciężka praca procesora:
      // robimy ją w osobnym isolacie, żeby nie blokować serwera.
      final thumbnail = await Isolate.run(() => makeThumbnail(bytes));
      if (thumbnail != null) {
        await File('${file.path}$_thumbnailSuffix').writeAsBytes(thumbnail);
      }
    }
    return _describe(file);
  }

  /// Plik załącznika albo `null`, gdy nie istnieje.
  Future<File?> open(int taskId, String name, {bool thumbnail = false}) async {
    final file = File(
      '${_dir(taskId).path}/$name${thumbnail ? _thumbnailSuffix : ''}',
    );
    return await file.exists() ? file : null;
  }

  Future<void> deleteAll(int taskId) async {
    final dir = _dir(taskId);
    if (await dir.exists()) await dir.delete(recursive: true);
  }

  Future<Attachment> _describe(File file) async => Attachment(
    name: file.uri.pathSegments.last,
    size: await file.length(),
    contentType: lookupMimeType(file.path) ?? 'application/octet-stream',
    hasThumbnail: await File('${file.path}$_thumbnailSuffix').exists(),
  );

  String _randomPrefix() => _random.nextInt(1 << 32).toRadixString(16);

  static int _byPath(File a, File b) => a.path.compareTo(b.path);
}

/// Nazwa pliku bez ścieżek i znaków specjalnych, najwyżej 100 znaków.
String safeFileName(String? original) {
  final base = (original ?? '').split(RegExp(r'[/\\]')).last;
  final cleaned = base
      .replaceAll(RegExp(r'[^A-Za-z0-9._-]'), '_')
      .replaceFirst(RegExp(r'^[._]+'), '');
  if (cleaned.isEmpty) return 'plik';
  return cleaned.length > 100
      ? cleaned.substring(cleaned.length - 100)
      : cleaned;
}

/// Miniatura JPEG o szerokości 200 pikseli albo `null` dla uszkodzonego
/// obrazu. Funkcja najwyższego poziomu: można ją wywołać w `Isolate.run`.
Uint8List? makeThumbnail(Uint8List bytes) {
  final image = img.decodeImage(bytes);
  if (image == null) return null;
  final thumbnail = img.copyResize(image, width: min(200, image.width));
  return img.encodeJpg(thumbnail, quality: 80);
}
```

Pakiety `mime` (rozpoznawanie typów) i `image` (miniatury):

```bash
cd packages/taskboard_server && dart pub add mime image shelf_multipart && cd ../..
```

`makeThumbnail` jest funkcją najwyższego poziomu i nie korzysta z niczego poza argumentem, więc `Isolate.run` może ją bez problemu wysłać do nowego isolate'u (moduł 8.4 pierwszego samouczka). Dekodowanie i skalowanie zdjęcia z aparatu to dziesiątki milisekund pracy procesora, a w głównym isolacie zablokowałoby wszystkie inne żądania. Uszkodzony obraz z poprawną sygnaturą daje po prostu brak miniatury.

## 3. Limit rozmiaru treści

Bez limitu wystarczy jeden klient wysyłający gigabajty, żeby wyczerpać pamięć albo dysk serwera. Limit pilnujemy w middleware:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/limits.dart
import 'package:shelf/shelf.dart';

import 'errors.dart';

/// Odrzuca żądania z treścią większą niż [maxBytes] (`413`).
///
/// Sprawdza nagłówek `content-length`, a przy jego braku (`chunked`)
/// liczy bajty w trakcie czytania i przerywa, gdy przekroczą limit.
Middleware limitBody(int maxBytes) {
  return (Handler inner) {
    return (Request request) {
      final declared = request.contentLength;
      if (declared != null && declared > maxBytes) {
        throw PayloadTooLarge('Treść może mieć najwyżej $maxBytes bajtów');
      }
      var received = 0;
      final limited = request.read().map((chunk) {
        received += chunk.length;
        if (received > maxBytes) {
          throw PayloadTooLarge('Treść może mieć najwyżej $maxBytes bajtów');
        }
        return chunk;
      });
      return inner(request.change(body: limited));
    };
  };
}
```

Dwa przypadki:

- Klient podał `content-length`: sprawdzamy od razu i odrzucamy, zanim przeczytamy choćby bajt.
- Klient wysyła `transfer-encoding: chunked` (bez długości): liczymy bajty w trakcie czytania i przerywamy, gdy przekroczą limit.

Nowa podklasa `PayloadTooLarge` (`413 Content Too Large`) trafia do zapieczętowanej hierarchii z modułu 2.3. Zanim dopisałem ją do `problemFor`, kompilator zatrzymał się dokładnie tam, gdzie obiecywał moduł 2.3:

```
error - errors.dart:43:33 - The type 'ApiError' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'PayloadTooLarge()'. Try adding a wildcard pattern or cases that match 'PayloadTooLarge()'. - non_exhaustive_switch_expression
```

Poprawka to nowa klasa i jeden przypadek w `switch`.

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
   const UnsupportedMediaType(super.detail);
 }
 
+final class PayloadTooLarge extends ApiError {
+  const PayloadTooLarge(super.detail);
+}
+
 final class ValidationFailed extends ApiError {
@@ problemFor(...) @@
     NotFound() => (404, 'about:blank', 'Not Found'),
+    PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
     UnsupportedMediaType() => (415, 'about:blank', 'Unsupported Media Type'),
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (94 linii)</summary>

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

final class NotFound extends ApiError {
  const NotFound(super.detail);
}

final class UnsupportedMediaType extends ApiError {
  const UnsupportedMediaType(super.detail);
}

final class PayloadTooLarge extends ApiError {
  const PayloadTooLarge(super.detail);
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
    NotFound() => (404, 'about:blank', 'Not Found'),
    PayloadTooLarge() => (413, 'about:blank', 'Content Too Large'),
    UnsupportedMediaType() => (415, 'about:blank', 'Unsupported Media Type'),
    ValidationFailed() => (422, 'validation', 'Niepoprawne dane'),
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

Response problemResponse(Problem problem) => Response(
  problem.status,
  body: jsonEncode(problem.toJson()),
  headers: {'content-type': '$problemContentType; charset=utf-8'},
);

/// Zamienia wyjątki z warstw wewnętrznych na odpowiedzi Problem Details.
/// [ApiError] to błąd klienta; każdy inny wyjątek to `500`, a szczegóły
/// trafiają tylko do logu serwera.
Middleware errorHandling() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } on ApiError catch (error) {
        return problemResponse(problemFor(error, requestId: request.requestId));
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

Limit i katalog danych są w konfiguracji (`DATA_DIR`, domyślnie `data`, i `MAX_BODY_BYTES`, domyślnie 10 MB). Klasa dostaje dwa nowe pola z wartościami domyślnymi:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final String? publicDir;
 
-  const ServerConfig({required this.host, required this.port, this.publicDir});
+  /// Katalog na dane serwera: załączniki, a od sekcji 3 baza danych.
+  final String dataDir;
+
+  /// Największa dopuszczalna treść żądania w bajtach.
+  final int maxBodyBytes;
+
+  const ServerConfig({
+    required this.host,
+    required this.port,
+    this.publicDir,
+    this.dataDir = 'data',
+    this.maxBodyBytes = 10 * 1024 * 1024,
+  });
```

Fabryka `fromEnvironment` zmienia się prawie w całości, więc zamiast diffu opis. Wcześniej każda zmienna miała własne wyrażenie `switch`. Przy pięciu zmiennych ten sam kod powtarzałby się pięć razy, dlatego fabryka ma teraz dwie funkcje lokalne:

```dart nocheck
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
```

`text` traktuje pustą zmienną jak brak zmiennej. `number` dodatkowo sprawdza zakres i dla `PORT` składa ten sam komunikat co dotąd: „PORT musi być liczbą 0–65535”. Limit treści może mieć od 1 KB do 1 GB (`1 << 30`).


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (57 linii)</summary>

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

  const ServerConfig({
    required this.host,
    required this.port,
    this.publicDir,
    this.dataDir = 'data',
    this.maxBodyBytes = 10 * 1024 * 1024,
  });

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR` i `MAX_BODY_BYTES`.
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
    );
  }
}
```

</details>

Komunikaty błędów są takie same jak wcześniej, więc dotychczasowe testy konfiguracji przechodzą bez zmian.

Limit działa dla całego API, także dla JSON-a. 10 MB to dużo jak na JSON, ale ten próg chroni przed atakiem, a nie przed zwykłym użyciem. Endpointy JSON mogłyby mieć niższy limit, gdyby był potrzebny.

## 4. Pułapka: zawieszający się parser `multipart`

Najprostszy handler czytałby formularz prosto z gniazda: `await for (final field in request.formData()!.formData)`. Przy testach limitu wyszedł jednak poważny problem. Gdy klient wysłał zbyt duży plik **bez** `content-length` (`curl -H 'transfer-encoding: chunked' ...`), żądanie wisiało bez końca. Serwer nie odpowiadał, a w logu nie było żadnego wpisu.

Przyczyna leży w parserze `multipart` (pakiet `mime`, z którego korzysta `shelf_multipart`). Sprawdziłem jego zachowanie osobno:

| Dane wejściowe | Zachowanie `part.readBytes()` |
|----------------|-------------------------------|
| strumień źródłowy kończy się **błędem** (przekroczony limit) | wisi w nieskończoność: błąd nie dociera do strumienia części |
| dane ucięte w nagłówkach formularza | `MimeMultipartException: Bad multipart ending` |
| dane ucięte **w środku pliku**, nawet podane w całości z pamięci | wisi w nieskończoność |

Wiszący handler to nie tylko zły komunikat dla klienta. Każde takie żądanie trzyma pamięć i połączenie, więc atakujący może celowo wysyłać ucięte formularze, aż serwer przestanie przyjmować nowe połączenia.

Rozwiązanie ma dwie części:

1. **Najpierw całą treść, potem parsowanie.** Handler sam czyta treść żądania. Błąd `PayloadTooLarge` ze strumienia dociera wtedy normalnie, bo czytamy go my, a nie parser. Formularz parsujemy z pamięci. Przy limicie 10 MB to rozsądny koszt.
2. **Timeout jako bezpiecznik** na formularze ucięte w środku pliku. Z pamięci parsowanie trwa milisekundy, więc 5 sekund bez wyniku oznacza uszkodzone dane, a nie wolnego klienta.

Cała droga pliku od klienta do dysku wygląda tak:

```mermaid
sequenceDiagram
    participant K as Klient
    participant L as limitBody
    participant H as handler POST attachments
    participant S as AttachmentStore
    participant I as Isolate.run
    K->>L: POST multipart/form-data
    Note over L: content-length ponad limit:<br/>od razu PayloadTooLarge, 413
    L->>H: żądanie z licznikiem bajtów w strumieniu
    Note over H: _readFile: cała treść do pamięci,<br/>potem parsowanie, timeout 5 s
    H->>S: save, nazwa od klienta i bajty
    Note over S: typ po sygnaturze,<br/>spoza listy: null i 415
    S->>I: makeThumbnail, tylko dla obrazów
    I-->>S: miniatura JPEG
    S-->>H: Attachment
    H-->>K: 201 Created z location
```

Plik `attachment_routes.dart` ma podobny układ jak trasy zadań. Funkcja `addAttachmentRoutes` dostaje oprócz repozytorium magazyn plików i rejestruje trzy ścieżki z tabeli w sekcji 1. W środku są dwie funkcje lokalne: `existingTask` (odpowiednik `existingProject` z modułu 2.3) i `download`, wspólna dla pliku i miniatury. Poza nią, na końcu pliku, jest `_readFile`, czyli rozwiązanie opisane wyżej. Jej sedno to trzy linie:

```dart nocheck
  final body = BytesBuilder(copy: false);
  await request.read().forEach(body.add);
  final form = request.change(body: body.takeBytes()).formData()!;
```

`request.read()` przechodzi przez strumień z licznikiem z `limitBody`, więc przekroczony limit kończy się tu zwykłym wyjątkiem `PayloadTooLarge`. Dopiero gotowe bajty trafiają do parsera, przez `request.change(body: ...)`. Czytanie pierwszego pola `file` jest opakowane w `timeout`, a oba sposoby porażki parsera zamieniają się w `400`:

```dart nocheck
  try {
    return await firstFile().timeout(const Duration(seconds: 5));
  } on MimeMultipartException catch (e) {
    throw BadRequest('Niepoprawne dane multipart: ${e.message}');
  } on TimeoutException {
    throw const BadRequest('Niekompletne dane multipart');
  }
```

Typ niedozwolony przez magazyn (`save` zwraca `null`) handler zamienia na `415` z listą dozwolonych typów. Formularz bez pola `file` to `422`.


<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/routes/attachment_routes.dart</code> (123 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/attachment_routes.dart
import 'dart:async';
import 'dart:typed_data';

import 'package:mime/mime.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf_multipart/shelf_multipart.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../files/attachment_store.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

const _name = '<name|[A-Za-z0-9][A-Za-z0-9._-]*>';

void addAttachmentRoutes(
  Router api,
  TaskboardRepository repo,
  AttachmentStore store,
) {
  Future<int> existingTask(String id) async {
    final taskId = int.parse(id);
    if (await repo.getTask(taskId) == null) {
      throw NotFound('Nie ma zadania $id');
    }
    return taskId;
  }

  Future<Response> download(
    String id,
    String name, {
    bool thumbnail = false,
  }) async {
    final file = await store.open(
      await existingTask(id),
      name,
      thumbnail: thumbnail,
    );
    if (file == null) throw NotFound('Nie ma załącznika $name');
    final type = thumbnail ? 'image/jpeg' : lookupMimeType(name)!;
    return Response.ok(
      file.openRead(),
      headers: {
        'content-type': type,
        'content-length': '${await file.length()}',
        // Obrazy przeglądarka może pokazać, resztę ma pobrać jako plik.
        'content-disposition': type.startsWith('image/')
            ? 'inline'
            : 'attachment; filename="$name"',
      },
    );
  }

  api
    ..methods('/tasks/<id|[0-9]{1,18}>/attachments', {
      'GET': (Request request, String id) async {
        final attachments = await store.list(await existingTask(id));
        return jsonResponse([for (final a in attachments) a.toJson()]);
      },
      'POST': (Request request, String id) async {
        final taskId = await existingTask(id);
        final (filename, bytes) = await _readFile(request);
        final attachment = await store.save(taskId, filename, bytes);
        if (attachment == null) {
          throw UnsupportedMediaType(
            'Dozwolone typy plików: ${allowedContentTypes.join(', ')}',
          );
        }
        return jsonResponse(
          attachment.toJson(),
          statusCode: 201,
          headers: {
            'location':
                '$apiPrefix/tasks/$taskId/attachments/${attachment.name}',
          },
        );
      },
    })
    ..methods('/tasks/<id|[0-9]{1,18}>/attachments/$_name', {
      'GET': (Request request, String id, String name) => download(id, name),
    })
    ..methods('/tasks/<id|[0-9]{1,18}>/attachments/$_name/thumbnail', {
      'GET': (Request request, String id, String name) =>
          download(id, name, thumbnail: true),
    });
}

/// Czyta pole `file` z formularza `multipart/form-data`.
///
/// Najpierw czytamy całą treść (limit pilnuje middleware `limitBody`),
/// a dopiero potem parsujemy formularz z pamięci. Parser multipart nie
/// przekazuje błędów strumienia źródłowego do strumienia części, więc
/// parsowanie „na żywo” z gniazda zawiesiłoby handler przy przekroczonym
/// limicie. Formularz ucięty w środku pliku zawiesza czytanie części nawet
/// z pamięci, stąd timeout jako bezpiecznik.
Future<(String?, Uint8List)> _readFile(Request request) async {
  if (request.multipart() == null) {
    throw const UnsupportedMediaType('Oczekiwano multipart/form-data');
  }
  final body = BytesBuilder(copy: false);
  await request.read().forEach(body.add);
  final form = request.change(body: body.takeBytes()).formData()!;

  Future<(String?, Uint8List)> firstFile() async {
    await for (final field in form.formData) {
      if (field.name == 'file') {
        return (field.filename, await field.part.readBytes());
      }
    }
    throw const ValidationFailed([FieldError('file', 'brak pliku')]);
  }

  try {
    return await firstFile().timeout(const Duration(seconds: 5));
  } on MimeMultipartException catch (e) {
    throw BadRequest('Niepoprawne dane multipart: ${e.message}');
  } on TimeoutException {
    throw const BadRequest('Niekompletne dane multipart');
  }
}
```

</details>

Inne szczegóły:

- **Parametr `{name}`** ma wzorzec `[A-Za-z0-9][A-Za-z0-9._-]*`. Nazwa z `/`, `..` na początku czy znakami specjalnymi w ogóle nie trafi do handlera.
- **Pobieranie** idzie strumieniem `file.openRead()` z jawnym `content-length`. Plik nie jest wczytywany do pamięci.
- **`content-disposition`**: obrazy `inline` (przeglądarka może je pokazać), reszta `attachment` (przeglądarka ma je pobrać, a nie otwierać w kontekście strony).

## 5. Spięcie z aplikacją

Nowe elementy trzeba jeszcze połączyć z aplikacją. `buildHandler` dostaje magazyn załączników i limit, a usunięcie zadania sprząta jego pliki przez wywołanie zwrotne `onTaskDeleted`.

Trasy zadań nie importują magazynu plików. Dostają tylko opcjonalną funkcję, którą wołają po udanym usunięciu zadania. Dzięki temu `task_routes.dart` nie musi wiedzieć, jakie dane są z zadaniem powiązane, a testy mogą tę funkcję pominąć:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
-void addTaskRoutes(Router api, TaskboardRepository repo) {
+/// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
+/// np. jego załączniki.
+void addTaskRoutes(
+  Router api,
+  TaskboardRepository repo, {
+  Future<void> Function(int taskId)? onTaskDeleted,
+}) {
@@ … @@
       'DELETE': (Request request, String id) async {
-        if (!await repo.deleteTask(int.parse(id))) {
+        final taskId = int.parse(id);
+        if (!await repo.deleteTask(taskId)) {
           throw NotFound('Nie ma zadania $id');
         }
+        await onTaskDeleted?.call(taskId);
         return Response(204);
```

`onTaskDeleted?.call(taskId)` wywołuje funkcję tylko wtedy, gdy ją podano. Gdy jej nie ma, całe wyrażenie daje `null`, a `await null` po prostu przechodzi dalej.


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (103 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/task_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/pagination.dart';
import '../http/routing.dart';

/// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
/// np. jego załączniki.
void addTaskRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
}) {
  Future<int> existingProject(String id) async {
    final projectId = int.parse(id);
    if (await repo.getProject(projectId) == null) {
      throw NotFound('Nie ma projektu $id');
    }
    return projectId;
  }

  api
    ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
      'GET': (Request request, String id) async {
        final projectId = await existingProject(id);
        final query = request.url.queryParameters;
        final done = switch (query['done']) {
          null => null,
          'true' => true,
          'false' => false,
          final other => throw BadRequest(
            'done musi być true albo false, jest: $other',
          ),
        };
        final cursor = query['cursor'];
        final afterId = decodeCursor(cursor);
        if (cursor != null && afterId == null) {
          throw const BadRequest('Niepoprawny kursor');
        }
        final limit = parseLimit(query['limit']);

        // Pobieramy o jeden więcej, żeby wiedzieć, czy jest następna strona.
        final tasks = await repo.listTasks(
          projectId,
          done: done,
          afterId: afterId,
          limit: limit + 1,
        );
        final page = Page(
          items: tasks.take(limit).toList(),
          nextCursor: tasks.length > limit
              ? encodeCursor(tasks[limit - 1].id)
              : null,
        );
        return jsonResponse(page.toJson((task) => task.toJson()));
      },
      'POST': (Request request, String id) async {
        final projectId = await existingProject(id);
        final input = await readBody(
          request,
          NewTask.fromJson,
          validate: validateNewTask,
        );
        final task = await repo.createTask(projectId, input);
        return jsonResponse(
          task.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/tasks/${task.id}'},
        );
      },
    })
    ..methods('/tasks/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final task = await repo.getTask(int.parse(id));
        if (task == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(task.toJson());
      },
      'PATCH': (Request request, String id) async {
        final patch = await readBody(
          request,
          TaskPatch.fromJson,
          validate: validateTaskPatch,
        );
        final task = await repo.updateTask(int.parse(id), patch);
        if (task == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(task.toJson());
      },
      'DELETE': (Request request, String id) async {
        final taskId = int.parse(id);
        if (!await repo.deleteTask(taskId)) {
          throw NotFound('Nie ma zadania $id');
        }
        await onTaskDeleted?.call(taskId);
        return Response(204);
      },
    });
}
```

</details>

W `buildHandler` dochodzą dwa parametry, nowe trasy i middleware limitu. Jako `onTaskDeleted` przekazujemy metodę `deleteAll` magazynu.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'data/repository.dart';
+import 'files/attachment_store.dart';
 import 'http/errors.dart';
@@ … @@
 import 'http/json.dart';
+import 'http/limits.dart';
 import 'http/middleware.dart';
 import 'http/routing.dart';
 import 'openapi.dart';
+import 'routes/attachment_routes.dart';
@@ buildHandler(...) @@
   required TaskboardRepository repository,
+  required AttachmentStore attachments,
   String? publicDir,
+  int maxBodyBytes = 10 * 1024 * 1024,
 }) {
@@ … @@
   addProjectRoutes(api, repository);
-  addTaskRoutes(api, repository);
+  addTaskRoutes(api, repository, onTaskDeleted: attachments.deleteAll);
+  addAttachmentRoutes(api, repository, attachments);
@@ … @@
       .addMiddleware(errorHandling())
+      .addMiddleware(limitBody(maxBodyBytes))
       .addMiddleware(serverTiming())
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (72 linii)</summary>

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
}) {
  final api = Router(notFoundHandler: _apiNotFound)
    ..methods('/info', {'GET': _info})
    ..methods('/openapi.json', {
      'GET': (Request request) => jsonResponse(openApiSpec()),
    });
  addProjectRoutes(api, repository);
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

  return const Pipeline()
      .addMiddleware(logRequests())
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

`limitBody` stoi **wewnątrz** `errorHandling`, bo rzuca `PayloadTooLarge`, który musi zamienić się w odpowiedź `413`.

Biblioteka serwera eksportuje z magazynu tylko klasę `AttachmentStore` (`show`), bo potrzebują jej `main`, tryb deweloperski i testy:

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/data/repository.dart';
+export 'src/files/attachment_store.dart' show AttachmentStore;
 export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (9 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/app.dart';
export 'src/config.dart';
export 'src/data/in_memory_repository.dart';
export 'src/data/repository.dart';
export 'src/files/attachment_store.dart' show AttachmentStore;
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

</details>

`main` tworzy magazyn w katalogu z konfiguracji i przekazuje limit:

Plik `packages/taskboard_server/bin/server.dart`:

```diff
   final handler = buildHandler(
     repository: InMemoryRepository(),
+    attachments: AttachmentStore(config.dataDir),
     publicDir: config.publicDir,
+    maxBodyBytes: config.maxBodyBytes,
   );
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (32 linii)</summary>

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

  final handler = buildHandler(
    repository: InMemoryRepository(),
    attachments: AttachmentStore(config.dataDir),
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
  );
  final server = await shelf_io.serve(handler, config.host, config.port);
  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
}
```

</details>

W trybie deweloperskim magazyn powstaje raz, obok repozytorium, z tego samego powodu: hot reload ma przebudować handler, a nie zgubić stan.

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
   final repository = InMemoryRepository();
-  Handler build() =>
-      buildHandler(repository: repository, publicDir: config.publicDir);
+  final attachments = AttachmentStore(config.dataDir);
+  Handler build() => buildHandler(
+    repository: repository,
+    attachments: attachments,
+    publicDir: config.publicDir,
+    maxBodyBytes: config.maxBodyBytes,
+  );
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (35 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

Future<void> main() async {
  final config = ServerConfig.fromEnvironment(Platform.environment);
  // Repozytorium tworzymy raz: hot reload nie kasuje danych.
  final repository = InMemoryRepository();
  final attachments = AttachmentStore(config.dataDir);
  Handler build() => buildHandler(
    repository: repository,
    attachments: attachments,
    publicDir: config.publicDir,
    maxBodyBytes: config.maxBodyBytes,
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

### Wspólna funkcja testowa

Każdy test, który budował handler, musiałby teraz tworzyć katalog na załączniki. Zamiast powtarzać to w pięciu plikach, wydzielamy funkcję pomocniczą. Plik nie kończy się na `_test.dart`, więc `dart test` nie traktuje go jak testu:

```dart nocheck
// Plik: packages/taskboard_server/test/helpers.dart
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';

/// Handler aplikacji do testów: repozytorium w pamięci i załączniki
/// w świeżym katalogu tymczasowym.
Handler testHandler({
  TaskboardRepository? repository,
  String? publicDir,
  int maxBodyBytes = 10 * 1024 * 1024,
}) => buildHandler(
  repository: repository ?? InMemoryRepository(),
  attachments: AttachmentStore(
    Directory.systemTemp.createTempSync('taskboard_test').path,
  ),
  publicDir: publicDir,
  maxBodyBytes: maxBodyBytes,
);
```

W `routing_test.dart`, `api_test.dart`, `errors_test.dart`, `client_test.dart` i `openapi_test.dart` wywołania `buildHandler(repository: InMemoryRepository())` zamieniają się na `testHandler()` (z `import 'helpers.dart';`), a `buildHandler(repository: ..., publicDir: dir.path)` na `testHandler(publicDir: dir.path)`. Import `package:taskboard_server/taskboard_server.dart` w tych plikach staje się zbędny i analizator zgłosi go jako nieużywany.

### Klient

`TaskboardApi` dostaje dwie metody. Wysyłka używa `http.MultipartRequest`, który działa także we Flutter Web. Metoda `_send` została rozdzielona: budowanie żądania JSON zostało w niej, a wysyłka i obsługa błędów przeszły do `_sendRequest`, z którego korzysta też wysyłka formularza. `_sendRequest` przyjmuje `http.BaseRequest`, wspólny typ bazowy `http.Request` i `http.MultipartRequest`.

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
 import '../api.dart';
+import '../models/attachment.dart';
 import '../models/page.dart';
@@ class TaskboardApi @@
   Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');
 
+  Future<List<Attachment>> listAttachments(int taskId) async => [
+    for (final a
+        in await _send('GET', '$apiPrefix/tasks/$taskId/attachments') as List)
+      Attachment.fromJson(a as Map<String, Object?>),
+  ];
+
+  /// Wysyła plik jako `multipart/form-data` w polu `file`.
+  Future<Attachment> uploadAttachment(
+    int taskId,
+    String filename,
+    List<int> bytes,
+  ) async {
+    final request =
+        http.MultipartRequest(
+            'POST',
+            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
+          )
+          ..files.add(
+            http.MultipartFile.fromBytes('file', bytes, filename: filename),
+          );
+    return Attachment.fromJson(
+      await _sendRequest(request) as Map<String, Object?>,
+    );
+  }
+
   /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
   /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
-  Future<Object?> _send(String method, String path, [Object? body]) async {
+  Future<Object?> _send(String method, String path, [Object? body]) {
     final request = http.Request(method, baseUrl.resolve(path));
-    request.headers['accept'] = 'application/json';
     if (body != null) {
       request.headers['content-type'] = 'application/json; charset=utf-8';
       request.body = jsonEncode(body);
     }
+    return _sendRequest(request);
+  }
+
+  Future<Object?> _sendRequest(http.BaseRequest request) async {
+    request.headers['accept'] = 'application/json';
     final response = await http.Response.fromStream(await _http.send(request));
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (150 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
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

  @override
  String toString() => problem.toString();
}

/// Typowany klient API tablicy zadań. Działa wszędzie, gdzie działa
/// `package:http`: w CLI, na serwerze, w aplikacji Flutter i w webie.
class TaskboardApi {
  final Uri baseUrl;
  final http.Client _http;

  TaskboardApi(this.baseUrl, {http.Client? client})
    : _http = client ?? http.Client();

  void close() => _http.close();

  Future<Map<String, Object?>> health() async =>
      await _send('GET', healthPath) as Map<String, Object?>;

  Future<Map<String, Object?>> info() async =>
      await _send('GET', infoPath) as Map<String, Object?>;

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

  Future<Page<Task>> listTasks(
    int projectId, {
    bool? done,
    String? cursor,
    int? limit,
  }) async {
    final query = {
      if (done != null) 'done': '$done',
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
    final request =
        http.MultipartRequest(
            'POST',
            baseUrl.resolve('$apiPrefix/tasks/$taskId/attachments'),
          )
          ..files.add(
            http.MultipartFile.fromBytes('file', bytes, filename: filename),
          );
    return Attachment.fromJson(
      await _sendRequest(request) as Map<String, Object?>,
    );
  }

  /// Wysyła żądanie i zwraca zdekodowaną treść odpowiedzi (albo `null`).
  /// Dla statusów `4xx`/`5xx` rzuca [ApiException].
  Future<Object?> _send(String method, String path, [Object? body]) {
    final request = http.Request(method, baseUrl.resolve(path));
    if (body != null) {
      request.headers['content-type'] = 'application/json; charset=utf-8';
      request.body = jsonEncode(body);
    }
    return _sendRequest(request);
  }

  Future<Object?> _sendRequest(http.BaseRequest request) async {
    request.headers['accept'] = 'application/json';
    final response = await http.Response.fromStream(await _http.send(request));
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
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

### Testy

Testy załączników przechodzą przez `TaskboardApi` i `clientFor` z modułu 2.3, z limitem obniżonym do 64 KB, żeby łatwo go przekroczyć. Obraz testowy to prawdziwy PNG 400×300 wygenerowany przez `package:image`. Po kolei sprawdzają:

- pełną drogę obrazu: zapis, miniaturę o szerokości 200 px, listę i pobranie,
- zasady z sekcji 2: typ po treści, a nie po nazwie, i nazwę, która nie wychodzi poza katalog,
- limit `413` i sprzątanie załączników po usunięciu zadania,
- formularz bez pola `file` (`422`),
- w grupie „bez content-length” trzy przypadki z tabeli w sekcji 4, wysyłane wprost do handlera jako strumień.

```dart nocheck
// Plik: packages/taskboard_server/test/attachments_test.dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:http/http.dart' as http;
import 'package:image/image.dart' as img;
import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/files/attachment_store.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

/// Prawdziwy obraz PNG 400×300.
final png = img.encodePng(img.Image(width: 400, height: 300));

void main() {
  late Handler handler;
  late TaskboardApi api;

  setUp(() async {
    handler = testHandler(maxBodyBytes: 64 * 1024);
    api = TaskboardApi(
      Uri.parse('http://localhost'),
      client: clientFor(handler),
    );
    final project = await api.createProject(const NewProject(name: 'Dom'));
    await api.createTask(project.id, const NewTask(title: 'Zdjęcia'));
  });

  Future<Response> get(String path) async =>
      handler(Request('GET', Uri.parse('http://localhost$path')));

  test('obraz: zapis, miniatura 200 px, lista, pobranie', () async {
    final attachment = await api.uploadAttachment(1, 'wakacje.png', png);
    expect(attachment.name, endsWith('-wakacje.png'));
    expect(attachment.contentType, 'image/png');
    expect(attachment.hasThumbnail, isTrue);
    expect((await api.listAttachments(1)).single.name, attachment.name);

    final file = await get('/api/tasks/1/attachments/${attachment.name}');
    expect(file.headers['content-type'], 'image/png');
    expect(await file.read().expand((c) => c).length, png.length);

    final thumb = await get(
      '/api/tasks/1/attachments/${attachment.name}/thumbnail',
    );
    final bytes = Uint8List.fromList(
      await thumb.read().expand((c) => c).toList(),
    );
    expect(img.decodeJpg(bytes)!.width, 200);
  });

  test('typ rozpoznawany po treści, nie po nazwie', () async {
    await expectLater(
      api.uploadAttachment(1, 'obraz.png', utf8.encode('to nie jest PNG')),
      throwsA(isA<ApiException>().having((e) => e.status, 'status', 415)),
    );
    // PNG udający PDF dostaje właściwe rozszerzenie.
    final a = await api.uploadAttachment(1, 'raport.pdf', png);
    expect(a.name, endsWith('-raport.png'));
  });

  test('nazwa pliku nie wychodzi poza katalog', () async {
    final a = await api.uploadAttachment(1, '../../../etc/passwd.png', png);
    expect(a.name, matches(RegExp(r'^[0-9a-f]+-passwd\.png$')));
  });

  test('za duża treść to 413', () async {
    await expectLater(
      api.uploadAttachment(1, 'duzy.png', Uint8List(100 * 1024)),
      throwsA(isA<ApiException>().having((e) => e.status, 'status', 413)),
    );
  });

  test('usunięcie zadania usuwa załączniki', () async {
    final a = await api.uploadAttachment(1, 'x.png', png);
    await api.deleteTask(1);
    expect((await get('/api/tasks/1/attachments/${a.name}')).statusCode, 404);
  });

  test('safeFileName', () {
    expect(safeFileName('Zdjęcie z wakacji.jpg'), 'Zdj_cie_z_wakacji.jpg');
    expect(safeFileName(r'C:\Users\ala\..\plan.pdf'), 'plan.pdf');
    expect(safeFileName('...'), 'plik');
    expect(safeFileName(null), 'plik');
  });

  test('multipart bez pola file to 422', () async {
    final request = http.MultipartRequest(
      'POST',
      Uri.parse('http://localhost/api/tasks/1/attachments'),
    )..fields['opis'] = 'bez pliku';
    final response = await clientFor(handler).send(request);
    expect(response.statusCode, 422);
  });

  group('treść bez content-length (chunked)', () {
    Future<Response> upload(
      Stream<List<int>> Function(Stream<List<int>>) f,
    ) async {
      final request = http.MultipartRequest('POST', Uri.parse('http://x/'))
        ..files.add(
          http.MultipartFile.fromBytes('file', png, filename: 'a.png'),
        );
      final body = request.finalize();
      return handler(
        Request(
          'POST',
          Uri.parse('http://localhost/api/tasks/1/attachments'),
          headers: {'content-type': request.headers['content-type']!},
          body: f(body),
        ),
      );
    }

    test('ponad limit: 413, a nie zawieszenie', () async {
      final response = await upload((body) async* {
        yield* body;
        yield Uint8List(100 * 1024);
      });
      expect(response.statusCode, 413);
    });

    test('ucięty formularz: 400, a nie zawieszenie', () async {
      final response = await upload((body) => body.take(1));
      expect(response.statusCode, 400);
    });

    test('formularz ucięty w środku pliku: 400 po timeoucie', () async {
      final response = await upload((body) async* {
        final bytes = await body.expand((chunk) => chunk).toList();
        yield bytes.sublist(0, bytes.length - 10);
      });
      expect(response.statusCode, 400);
    });
  });
}
```

Ostatnia grupa to testy regresyjne dla pułapki z sekcji 4. Ostatni test trwa 5 sekund, bo czeka na bezpiecznik. To świadomy koszt: bez tego testu przypadkowe usunięcie timeoutu przeszłoby niezauważone.

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:05 +72: All tests passed!
```

### Klient CLI i sprawdzenie przez sieć

Klient CLI dostaje polecenia `attachments <zadanie>` i `attach <zadanie> <plik>`. Plik czyta z dysku i wysyła pod jego własną nazwą (ostatni segment ścieżki), resztę robi `TaskboardApi`.

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
   task-done <zadanie>          oznacz jako zrobione
-  task-rm <zadanie>            usuń zadanie''';
+  task-rm <zadanie>            usuń zadanie
+  attachments <zadanie>        załączniki zadania
+  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)''';
@@ run(...) @@
       print('Usunięto zadanie $id');
+    case ['attachments', final id]:
+      for (final a in await api.listAttachments(int.parse(id))) {
+        print('${a.name}\t${a.contentType}\t${a.size} B');
+      }
+    case ['attach', final id, final path]:
+      final file = File(path);
+      final attachment = await api.uploadAttachment(
+        int.parse(id),
+        file.uri.pathSegments.last,
+        await file.readAsBytes(),
+      );
+      print('Dołączono ${attachment.name} (${attachment.size} B)');
     default:
```


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (131 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] <polecenie>

  health                       stan serwera
  info                         wersja API i czas serwera
  projects                     lista projektów
  project-add <nazwa>          nowy projekt
  tasks <projekt> [--done=true|false]
                               zadania projektu
  task-add <projekt> <tytuł> [--due=2026-12-24T18:00:00Z]
                               nowe zadanie
  task-done <zadanie>          oznacz jako zrobione
  task-rm <zadanie>            usuń zadanie
  attachments <zadanie>        załączniki zadania
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due');
  final ArgResults args;
  try {
    args = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln('${e.message}\n\n$_usage');
    exitCode = 64; // EX_USAGE
    return;
  }

  final api = TaskboardApi(Uri.parse(args.option('server')!));
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln('Błąd API: $e');
    exitCode = 1;
  } on FormatException catch (e) {
    stderr.writeln('Niepoprawny argument: ${e.message} (${e.source})');
    exitCode = 64; // EX_USAGE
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
  print('${task.id}\t[${task.done ? 'x' : ' '}] ${task.title}$due');
}
```

</details>

Serwer z niskim limitem, żeby łatwo go przekroczyć:

```bash
MAX_BODY_BYTES=200000 dart run taskboard_server:server
```

W drugim terminalu (`kot.png` to dowolny obraz PNG, `duzy.bin` to 300 000 bajtów, `udawany.pdf` to plik tekstowy):

```bash
dart run taskboard_client project-add Dom
dart run taskboard_client task-add 1 'Zdjęcia z wakacji'
dart run taskboard_client attach 1 kot.png
dart run taskboard_client attachments 1
```

```
Utworzono projekt 1: Dom
1	[ ] Zdjęcia z wakacji
Dołączono 74447cfe-kot.png (2785 B)
74447cfe-kot.png	image/png	2785 B
```

Nazwa z przedrostkiem będzie u ciebie inna. Ten sam plik wysłany przez `curl` z nazwą próbującą wyjść poza katalog:

```bash
curl -i -F 'file=@kot.png;filename=../../kot ze spacją.png' localhost:8080/api/tasks/1/attachments
```

```
HTTP/1.1 201 Created
location: /api/tasks/1/attachments/f3825d75-kot_ze_spacj_.png
content-length: 95
content-type: application/json; charset=utf-8
...

{"name":"f3825d75-kot_ze_spacj_.png","size":2785,"contentType":"image/png","hasThumbnail":true}
```

Plik udający PDF i plik ponad limit, z `content-length` i bez niego:

```bash
curl -F 'file=@udawany.pdf' localhost:8080/api/tasks/1/attachments
curl -F 'file=@duzy.bin' localhost:8080/api/tasks/1/attachments
curl -H 'transfer-encoding: chunked' -F 'file=@duzy.bin' localhost:8080/api/tasks/1/attachments
```

```
{"type":"about:blank","title":"Unsupported Media Type","status":415,"detail":"Dozwolone typy plików: image/png, image/jpeg, image/gif, image/webp, application/pdf","requestId":"cbcd1789aec0ea251be117d3765a63e1"}
{"type":"about:blank","title":"Content Too Large","status":413,"detail":"Treść może mieć najwyżej 200000 bajtów","requestId":"4d7caa9583c8096d44685d434485c386"}
{"type":"about:blank","title":"Content Too Large","status":413,"detail":"Treść może mieć najwyżej 200000 bajtów","requestId":"3963ba7c7284b3a141add31c63b802da"}
```

---

## 6. Zewnętrzne API: timeout, który naprawdę przerywa

Serwer często sam jest klientem: pobiera kursy walut, wysyła e-maile przez API dostawcy (moduł 4.2), powiadomienia przez FCM (moduł 6.4). Każde takie wywołanie potrzebuje **timeoutu**. Usługa, która przestała odpowiadać, nie może zatrzymać obsługi żądań twoich użytkowników.

Odruchowe rozwiązanie to `.timeout()` na `Future`. W Darcie `Future` nie da się jednak anulować (moduł 8.1 pierwszego samouczka): `.timeout()` tylko przestaje **czekać**. Żądanie HTTP trwa dalej, zajmuje połączenie, a jego odpowiedź zostaje odebrana i wyrzucona. `package:http` od wersji 1.5 ma prawdziwe przerywanie: `AbortableRequest` z `abortTrigger`, czyli `Future`, którego zakończenie przerywa żądanie.

Przykład w projekcie `proba` (wymaga `dart pub add http`):

```dart
import 'dart:async';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as shelf_io;

Future<void> main() async {
  // „Zewnętrzna usługa”, która odpowiada po 2 sekundach.
  final usluga = await shelf_io.serve(
    (Request request) async {
      await Future<void>.delayed(const Duration(seconds: 2));
      return Response.ok('kurs EUR: 4.27');
    },
    InternetAddress.loopbackIPv4,
    0,
  );
  final url = Uri.parse('http://localhost:${usluga.port}/kurs');
  final client = http.Client();
  final stoper = Stopwatch()..start();
  String t() => '${(stoper.elapsedMilliseconds / 1000).toStringAsFixed(1)} s';

  // 1. timeout() na Future: przestajemy czekać, ale żądanie trwa dalej.
  final odpowiedz = client.get(url);
  try {
    await odpowiedz.timeout(const Duration(milliseconds: 500));
  } on TimeoutException {
    print('[${t()}] timeout()');
  }
  unawaited(
    odpowiedz.then(
      (r) => print('[${t()}] mimo to przyszła odpowiedź: ${r.body}'),
    ),
  );
  await Future<void>.delayed(const Duration(seconds: 3));

  // 2. AbortableRequest: żądanie zostaje naprawdę przerwane.
  stoper.reset();
  try {
    await client.send(
      http.AbortableRequest(
        'GET',
        url,
        abortTrigger: Future.delayed(const Duration(milliseconds: 500)),
      ),
    );
  } on http.RequestAbortedException {
    print('[${t()}] przerwano żądanie');
  }
  await Future<void>.delayed(const Duration(seconds: 3));
  print('[${t()}] koniec');

  client.close();
  await usluga.close(force: true);
}
// Oczekiwane wyjście:
// [0.5 s] timeout()
// [2.1 s] mimo to przyszła odpowiedź: kurs EUR: 4.27
// [0.5 s] przerwano żądanie
// [3.5 s] koniec
```

Po `.timeout()` odpowiedź i tak przyszła po dwóch sekundach i została wyrzucona. Przez ten czas połączenie było zajęte, a gdyby usługa odpowiadała megabajtami, zostałyby pobrane na próżno. Po `abortTrigger` żądanie skończyło się po 0,5 s i nic już nie przyszło. Gdy zewnętrzna usługa zaczyna odpowiadać wolno, a ruch jest duży, różnica decyduje o tym, czy serwer zdusi sam siebie zaległymi połączeniami.

Dobre praktyki przy wywołaniach zewnętrznych:

- **Jeden `http.Client` na usługę**, tworzony przy starcie i zamykany przy wyłączaniu (moduł 8.1). Klient trzyma pulę połączeń, więc kolejne żądania nie płacą za nawiązanie połączenia i TLS.
- **Timeout przez `AbortableRequest`.** Wartość dobierz do usługi: kilka sekund dla API, które ma odpowiedzieć „od razu”.
- **Ponawianie tylko dla metod idempotentnych** (moduł 2.1) i tylko dla błędów przejściowych (`503`, zerwane połączenie). `package:http` ma gotowy `RetryClient` w `package:http/retry.dart`. Uwaga: ponawianie mnoży czas oczekiwania, więc całość musi zmieścić się w czasie, na który zgadza się twój użytkownik.
- **Błąd zewnętrznej usługi to nie błąd twojego klienta.** Zamień go na `502 Bad Gateway` albo `503`, nie na `500`, i zaloguj z identyfikatorem żądania.

---

## Ściągawka

| Zadanie | W Dart | Na co uważać |
|---------|--------|--------------|
| Odbiór pliku | `package:shelf_multipart`: `request.formData()` | Parser **zawiesza się** na uciętych danych i nie przekazuje błędów strumienia źródłowego. |
| Limit rozmiaru | middleware: `content-length` + liczenie bajtów w strumieniu | Bez limitu jeden klient może zapchać pamięć serwera. |
| Typ pliku | `lookupMimeType('', headerBytes: ...)` z `package:mime` | Nagłówek od klienta i rozszerzenie nazwy można dowolnie podrobić. |
| Nazwa pliku | własna, z losowym przedrostkiem i oczyszczoną nazwą | `../../etc/passwd` jako nazwa pliku to klasyczny atak na ścieżki. |
| Miniatury | `package:image` w `Isolate.run` | Dekodowanie obrazu na głównym isolacie blokuje cały serwer (moduł 0.1). |
| Pobieranie | `Response.ok(file.openRead(), headers: ...)` | Strumień: plik nie trafia w całości do pamięci. |
| Zewnętrzne API | `package:http` z `AbortableRequest` | `.timeout()` na `Future` tylko przestaje czekać, a żądanie trwa dalej. |

---

## Podsumowanie

- Pliki od użytkowników zapisuj pod własną nazwą, z typem rozpoznanym po sygnaturze, i tylko z białej listy typów.
- Limit treści sprawdza `content-length` i liczy bajty w strumieniu, bo `chunked` nie ma długości.
- Parser `multipart` nie przekazuje błędów strumienia i potrafi zawiesić się na uciętych danych. Czytaj treść w całości (z limitem), parsuj z pamięci i dodaj timeout jako bezpiecznik.
- Ciężką pracę na obrazach rób w `Isolate.run`, a pliki serwuj strumieniem z jawnym `content-length`.
- `.timeout()` na `Future` nie przerywa żądania HTTP. Przerywa je `AbortableRequest` z `abortTrigger`.

---

## Ćwiczenia

### Ćwiczenie 1: Która nazwa? (Przewidź wynik)

Jaką nazwę na dysku dostanie plik (pomijając losowy przedrostek) dla każdej pary „nazwa od klienta, zawartość”?

1. `Paragon 03.12.jpg`, zawartość PNG
2. `..\..\windows\system32\drivers.png`, zawartość PNG
3. `.htaccess`, zawartość PDF
4. `zdjęcie.png`, zawartość: tekst `<script>alert(1)</script>`

<details><summary>Odpowiedź</summary>

1. `Paragon_03.png`: spacja zamienia się w `_`, a z nazwy zostaje część przed pierwszą kropką (`Paragon_03.12.jpg` → `Paragon_03`). Rozszerzenie wynika z zawartości, więc `.png`, a nie `.jpg`.
2. `drivers.png`: `safeFileName` bierze ostatni segment po `/` **albo** `\`.
3. `htaccess.pdf`: kropka na początku zostaje usunięta, więc plik nie stanie się ukrytym plikiem konfiguracyjnym serwera WWW.
4. Nic: tekst nie ma sygnatury żadnego dozwolonego typu, więc serwer odpowiada `415`. Gdyby przyjął go jako `zdjęcie.png` i serwował według rozszerzenia z nagłówkiem od klienta, przeglądarka mogłaby wykonać skrypt.

</details>

### Ćwiczenie 2: Prosty upload (Znajdź błąd)

```dart nocheck
'POST': (Request request, String id) async {
  await for (final field in request.formData()!.formData) {
    if (field.name == 'file') {
      final bytes = await field.part.readBytes();
      await File('data/${field.filename}').writeAsBytes(bytes);
      return Response(201);
    }
  }
  return Response.badRequest();
},
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Ścieżka z nazwy od klienta:** `filename` równe `../bin/server.dart` nadpisze kod serwera, a `../../.ssh/authorized_keys` da atakującemu dostęp do maszyny.
2. **Brak weryfikacji typu:** przyjmie dowolny plik, także HTML czy skrypt.
3. **Parsowanie prosto z gniazda:** przekroczony limit albo ucięte dane zawieszą handler (sekcja 4). `request.formData()!` rzuci też `TypeError` (`Null check operator`), gdy żądanie nie jest formularzem multipart, a to da `500` zamiast `415`.
4. **Nadpisywanie:** dwa pliki `zdjecie.jpg` od różnych użytkowników nadpiszą się nawzajem.
5. **Brak powiązania z zadaniem i brak sprawdzenia jego istnienia** (`id` nieużywane).
6. **`filename` może być `null`** (pole formularza bez nazwy pliku), a wtedy plik nazywa się `data/null`.

</details>

### Ćwiczenie 3: Sprzątanie po projekcie (Zadanie)

Usunięcie zadania usuwa jego załączniki, ale usunięcie **projektu** usuwa zadania bez sprzątania plików. Na dysku zostają osierocone katalogi. Zaproponuj rozwiązanie. Czego potrzebujesz od repozytorium? Co się stanie, jeśli serwer padnie między usunięciem zadań z bazy a usunięciem plików?

<details><summary>Rozwiązanie</summary>

Najprościej, gdy `deleteProject` w repozytorium zwraca listę identyfikatorów usuniętych zadań (zamiast `bool`). Handler usuwa wtedy ich katalogi:

```dart nocheck
'DELETE': (Request request, String id) async {
  final deletedTaskIds = await repo.deleteProject(int.parse(id));
  if (deletedTaskIds == null) throw NotFound('Nie ma projektu $id');
  for (final taskId in deletedTaskIds) {
    await attachments.deleteAll(taskId);
  }
  return Response(204);
},
```

Awaria między usunięciem danych a usunięciem plików zostawi osierocone katalogi. Baza i system plików nie mają wspólnej transakcji. Dlatego w praktyce dodaje się **zadanie sprzątające** uruchamiane okresowo: przegląda katalogi w `attachments/` i usuwa te, których zadań nie ma już w bazie. Zadanie jest idempotentne, więc można je uruchamiać dowolnie często. Zadaniami w tle zajmuje się moduł 8.3. Odwrotna kolejność, najpierw pliki, potem baza, jest gorsza: po awarii zostałyby zadania z zepsutymi załącznikami widocznymi dla użytkownika.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Dokumentacja API: OpenAPI](04-openapi.md) · **Następny moduł:** [`package:sqlite3`](../03-sqlite/01-sqlite3.md) · [Spis treści](../README.md)
