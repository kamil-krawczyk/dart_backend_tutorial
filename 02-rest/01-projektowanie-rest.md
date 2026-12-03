---
id: "2.1"
title: "Projektowanie REST API"
difficulty: "intermediate"
section: "02-rest"
prerequisites:
  - "Routing"
---

# 2.1 Projektowanie REST API

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Routing](../01-http/03-routing.md)
- **Cele nauki:**
  1. Projektować adresy wokół zasobów i dobierać metody HTTP zgodnie z ich semantyką
  2. Rozróżniać metody bezpieczne i idempotentne oraz rozumieć, dlaczego to ważne dla aplikacji mobilnej
  3. Dobierać kody statusu tak, żeby klient wiedział, co zrobić z odpowiedzią
  4. Stronicować listy kursorem zamiast offsetem i filtrować je bezpiecznie
  5. Oszczędzać transfer dzięki `ETag` i warunkowemu `GET`
  6. Znać kontrakt API tablicy zadań, który zbudujemy w kolejnych modułach

---

## 1. Zasoby i adresy

Serwer z modułów 1.1–1.3 umie już przyjąć żądanie, przepuścić je przez middleware i skierować do właściwego handlera. Zanim dopiszemy pierwsze prawdziwe trasy tablicy zadań, trzeba ustalić, **jak** API ma wyglądać: jakie adresy, jakie metody, jakie kody statusu. To decyzje, które trudno później odwrócić, bo aplikacje mobilne zainstalowane u użytkowników będą od nich zależeć miesiącami (moduł 6.1).

Ten moduł jest więc głównie projektowy. Kodu jest niewiele: trzy funkcje pomocnicze do stronicowania i jeden middleware, z których skorzystają kolejne moduły.

REST porządkuje API wokół **zasobów**, czyli rzeczy, którymi aplikacja się zajmuje: projektów, zadań, użytkowników. Każdy zasób ma adres, a **operację** na nim wyraża metoda HTTP, nie adres:

| Zamiast | Pisz |
|---------|------|
| `POST /api/createTask` | `POST /api/projects/7/tasks` |
| `GET /api/getTask?id=42` | `GET /api/tasks/42` |
| `POST /api/tasks/42/delete` | `DELETE /api/tasks/42` |
| `POST /api/tasks/42/markDone` | `PATCH /api/tasks/42` z treścią `{"done": true}` |

Kilka konwencji, które ułatwiają życie klientom:

- **Liczba mnoga dla kolekcji:** `/projects` to lista, `/projects/7` to jeden element tej listy.
- **Zagnieżdżanie najwyżej na jeden poziom.** `/projects/7/tasks` dobrze wyraża „zadania tego projektu”. Do konkretnego zadania lepiej jednak prowadzić krótszą drogą: `/tasks/42`, a nie `/projects/7/tasks/42`. Klient, który ma tylko identyfikator zadania (np. z powiadomienia, moduł 6.4), nie musi wtedy znać projektu.
- **Identyfikatory w ścieżce, filtry w zapytaniu:** `/projects/7/tasks?done=false`.

### Co zbudujemy

1. **Zasady** (sekcje 1–3): adresy wokół zasobów, znaczenie metod HTTP i kody statusu, których używa tablica zadań.
2. **Kontrakt API** (sekcja 4): lista endpointów projektów i zadań, które zaimplementujemy w modułach 2.2–2.5.
3. **Stronicowanie** (sekcja 5): funkcje `encodeCursor`, `decodeCursor` i `parseLimit` w pliku `http/pagination.dart`. Użyje ich lista zadań w module 2.2.
4. **Warunkowy `GET`** (sekcja 6): middleware `conditionalGet`, który dodaje nagłówek `etag` i odpowiada `304`, gdy dane się nie zmieniły.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Metody: bezpieczne i idempotentne

| Metoda | Znaczenie | Bezpieczna | Idempotentna | Typowa odpowiedź |
|--------|-----------|-----------|--------------|------------------|
| `GET` | odczyt | ✅ | ✅ | `200` z zasobem |
| `HEAD` | jak `GET`, bez treści | ✅ | ✅ | `200` z nagłówkami |
| `POST` | utworzenie elementu w kolekcji, akcja | ❌ | ❌ | `201` + `location` |
| `PUT` | zastąpienie całego zasobu | ❌ | ✅ | `200` albo `204` |
| `PATCH` | zmiana części zasobu | ❌ | zależy od treści | `200` z nowym stanem |
| `DELETE` | usunięcie | ❌ | ✅ | `204` |

**Bezpieczna** znaczy: nie zmienia stanu serwera. **Idempotentna** znaczy: wykonana dwa razy daje ten sam stan co wykonana raz. `DELETE /api/tasks/42` powtórzony usuwa to samo zadanie. Drugi raz odpowiedź może brzmieć `404`, ale stan jest ten sam. `POST /api/projects/7/tasks` powtórzony tworzy **dwa** zadania.

To nie jest teoria. Aplikacja mobilna wysyła żądanie, sieć zrywa się, zanim przyjdzie odpowiedź, i aplikacja nie wie, czy zadanie powstało. Dla metod idempotentnych odpowiedź jest prosta: wyślij jeszcze raz. Dla `POST` potrzebny jest dodatkowy mechanizm, klucz idempotencji z modułu 6.3. `PATCH` z treścią `{"done": true}` jest idempotentny, ale `{"increment": 1}` już nie, stąd „zależy od treści”.

**Pułapka:** `GET`, który zmienia stan, np. `GET /api/tasks/42/archive`. Przeglądarki pobierają linki z wyprzedzeniem, proxy powtarzają `GET` po błędzie sieci, narzędzia indeksują adresy. Każde z nich może „zarchiwizować” zadanie, choć nikt tego nie chciał.

## 3. Kody statusu

Status mówi klientowi, **co zrobić** z odpowiedzią, zanim przeczyta treść. Kody, których używa tablica zadań:

| Kod | Znaczenie | Kiedy | Co robi klient |
|-----|-----------|-------|----------------|
| `200 OK` | sukces z treścią | odczyt, zmiana | pokazuje dane |
| `201 Created` | utworzono | `POST`, z nagłówkiem `location` | może pobrać nowy zasób spod `location` |
| `204 No Content` | sukces bez treści | `DELETE` | nic do pokazania |
| `304 Not Modified` | bez zmian od ostatniego razu | warunkowy `GET` (sekcja 6) | używa kopii z pamięci |
| `400 Bad Request` | żądanie zepsute | niepoprawny JSON, zły format parametru | błąd w kodzie klienta |
| `401 Unauthorized` | brak albo zły token | moduł 4.3 | loguje użytkownika ponownie |
| `403 Forbidden` | wiadomo kto, ale nie wolno | moduł 4.5 | pokazuje „brak dostępu” |
| `404 Not Found` | nie ma takiego zasobu | | pokazuje „nie znaleziono” |
| `405 Method Not Allowed` | zła metoda | moduł 1.3 | błąd w kodzie klienta |
| `409 Conflict` | konflikt ze stanem zasobu | równoczesna edycja (moduł 3.4) | pobiera aktualny stan, pyta użytkownika |
| `415 Unsupported Media Type` | zły `content-type` | moduł 2.3 | błąd w kodzie klienta |
| `422 Unprocessable Content` | dane poprawne składniowo, ale niepoprawne | pusty tytuł, za długa nazwa | pokazuje błędy przy polach formularza |
| `426 Upgrade Required` | za stara wersja aplikacji | moduł 6.1 | prosi o aktualizację |
| `429 Too Many Requests` | przekroczony limit | moduł 4.6 | odczekuje `retry-after` |
| `500 Internal Server Error` | błąd serwera | wyjątek | ponawia później, zgłasza błąd |
| `503 Service Unavailable` | chwilowo niedostępny | konserwacja, przeciążenie | odczekuje `retry-after` |

**Pułapka:** `200 OK` z treścią `{"success": false, "error": "..."}`. Biblioteki HTTP, proxy, monitoring i logi uznają takie żądanie za udane. Klient musi zaglądać w treść każdej odpowiedzi, a automatyczne ponawianie i statystyki błędów przestają działać.

## 4. Kontrakt API tablicy zadań

To API zbudujemy w modułach 2.2–2.5 i rozbudujemy w kolejnych sekcjach:

| Metoda i ścieżka | Opis | Sukces |
|------------------|------|--------|
| `GET /api/projects` | lista projektów | `200` |
| `POST /api/projects` | nowy projekt: `{"name": "..."}` | `201` + `location` |
| `GET /api/projects/{id}` | jeden projekt | `200` |
| `DELETE /api/projects/{id}` | usunięcie projektu razem z zadaniami | `204` |
| `GET /api/projects/{id}/tasks` | zadania projektu, stronicowane; filtr `?done=true\|false` | `200` |
| `POST /api/projects/{id}/tasks` | nowe zadanie: `{"title": "...", "due": "..."}` | `201` + `location` |
| `GET /api/tasks/{id}` | jedno zadanie | `200` |
| `PATCH /api/tasks/{id}` | zmiana: `{"title"?, "done"?, "due"?}` | `200` |
| `DELETE /api/tasks/{id}` | usunięcie zadania | `204` |

Zadanie w JSON-ie:

```json
{
  "id": 42,
  "projectId": 7,
  "title": "Kupić mleko",
  "done": false,
  "due": "2026-12-24T18:00:00.000Z",
  "version": 1,
  "updatedAt": "2026-12-03T16:30:00.000Z"
}
```

Pole `version` przyda się w module 3.4 do wykrywania równoczesnych edycji. Daty są zawsze w UTC, w formacie ISO 8601 (moduł 2.2).

## 5. Stronicowanie i filtrowanie

Lista zadań może mieć tysiące elementów, a telefon pokazuje kilkanaście. API zwraca je więc **stronami**. Popularne stronicowanie przez przesunięcie (`?offset=20&limit=20`) ma jednak poważną wadę: gdy ktoś doda lub usunie element między pobraniem dwóch stron, przesunięcie wskazuje inne miejsce niż wcześniej. Elementy są wtedy pomijane albo pokazywane dwa razy. Kursor (`?cursor=...`) wskazuje **ostatni pobrany element**, a nie pozycję, więc zmiany na liście mu nie przeszkadzają:

```dart
/// Lista zadań posortowana od najnowszego (największe id na początku).
final zadania = [for (var id = 6; id >= 1; id--) id];

List<int> stronaOffset(int offset, int limit) =>
    zadania.skip(offset).take(limit).toList();

/// Kursor: id ostatniego elementu poprzedniej strony.
List<int> stronaKursor(int? przed, int limit) =>
    zadania.where((id) => przed == null || id < przed).take(limit).toList();

void main() {
  final o1 = stronaOffset(0, 3);
  final k1 = stronaKursor(null, 3);
  print('strona 1: offset $o1, kursor $k1');

  zadania.insert(0, 7); // ktoś dodał zadanie między pobraniem stron

  final o2 = stronaOffset(3, 3);
  final k2 = stronaKursor(k1.last, 3);
  print('strona 2: offset $o2, kursor $k2');
}
// Oczekiwane wyjście:
// strona 1: offset [6, 5, 4], kursor [6, 5, 4]
// strona 2: offset [4, 3, 2], kursor [3, 2, 1]
```

Z offsetem zadanie 4 pojawia się na obu stronach, bo nowe zadanie przesunęło listę o jedną pozycję. Kursor („daj elementy starsze niż 4”) jest odporny na takie zmiany. Przy usuwaniu działa to odwrotnie: offset przeskakuje element, który nikt nie zobaczy.

Odpowiedź stronicowana w tablicy zadań:

```json
{
  "items": [ ... ],
  "nextCursor": "aWQ6NDI"
}
```

`nextCursor` równe `null` oznacza ostatnią stronę. Klient traktuje kursor jako **nieprzezroczysty** napis: odsyła go, ale go nie interpretuje. Dzięki temu serwer może zmienić jego budowę (np. dodać sortowanie po dacie) bez psucia klientów. Dlatego kodujemy go w Base64, a nie wysyłamy gołego identyfikatora: klient nie powinien ulec pokusie składania kursora z liczb.

**Filtrowanie** to parametry zapytania z jawnie określonym zestawem nazw i wartości: `?done=true`, `?q=mleko` (wyszukiwanie od modułu 3.5). Nieznane wartości odrzuca się z `400`, a nie ignoruje po cichu. Klient, który wysłał `?done=tak`, powinien dowiedzieć się o błędzie, a nie dostać wszystkich zadań.

Funkcje pomocnicze do kursorów i limitu trafiają do osobnego pliku, bo użyje ich każda stronicowana lista. Są w nim trzy rzeczy:

- **`encodeCursor`** zamienia identyfikator ostatniego elementu strony na napis Base64 (`id:42` → `aWQ6NDI`), bez końcowych znaków `=`, żeby kursor dało się wkleić do adresu bez kodowania,
- **`decodeCursor`** robi odwrotnie i zwraca `null` dla wszystkiego, co nie jest poprawnym kursorem,
- **`parseLimit`** odczytuje parametr `limit` z wartością domyślną 20 i górną granicą 100.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/pagination.dart
import 'dart:convert';

/// Domyślna i maksymalna liczba elementów na stronie.
const defaultPageSize = 20;
const maxPageSize = 100;

/// Kursor wskazuje ostatni element poprzedniej strony. Dla klienta to
/// nieprzezroczysty napis: może go tylko odesłać, nie powinien go budować.
String encodeCursor(int lastId) =>
    base64Url.encode(utf8.encode('id:$lastId')).replaceAll('=', '');

/// Odczytuje kursor; `null` oznacza brak kursora albo kursor niepoprawny.
int? decodeCursor(String? cursor) {
  if (cursor == null || cursor.isEmpty) return null;
  try {
    final text = utf8.decode(base64Url.decode(base64Url.normalize(cursor)));
    return switch (text.split(':')) {
      ['id', final id] => int.tryParse(id),
      _ => null,
    };
  } on FormatException {
    return null;
  }
}

/// Liczba elementów na stronie z parametru `limit`, przycięta do zakresu.
int parseLimit(String? value) {
  final limit = int.tryParse(value ?? '') ?? defaultPageSize;
  return limit.clamp(1, maxPageSize);
}
```

`parseLimit` przycina wartość do zakresu 1–100. Klient, który poprosi o milion elementów, dostanie sto, zamiast zablokować serwer na sekundy (moduł 0.1). `decodeCursor` zwraca `null` dla każdego niepoprawnego kursora, a w module 2.3 handler zamieni to na `400`.

Testy sprawdzają, że kursor nie zdradza identyfikatora wprost, że zepsuty kursor (pusty, spoza alfabetu Base64, z nieliczbowym id, obcięty) daje `null` i że `limit` zawsze mieści się w zakresie:

```dart nocheck
// Plik: packages/taskboard_server/test/pagination_test.dart
import 'package:taskboard_server/src/http/pagination.dart';
import 'package:test/test.dart';

void main() {
  test('kursor koduje i dekoduje identyfikator', () {
    final cursor = encodeCursor(42);
    expect(cursor, isNot(contains('42')));
    expect(decodeCursor(cursor), 42);
  });

  test('niepoprawny kursor to null', () {
    for (final bad in ['', '!!!', 'aWQ6eA', encodeCursor(1).substring(1)]) {
      expect(decodeCursor(bad), isNull, reason: bad);
    }
    expect(decodeCursor(null), isNull);
  });

  test('limit: domyślny, przycięty, odporny na śmieci', () {
    expect(parseLimit(null), defaultPageSize);
    expect(parseLimit('5'), 5);
    expect(parseLimit('0'), 1);
    expect(parseLimit('100000'), maxPageSize);
    expect(parseLimit('abc'), defaultPageSize);
  });
}
```

## 6. `ETag` i warunkowy `GET`

Aplikacja mobilna co chwilę odświeża listę zadań, a lista zwykle się nie zmienia. Szkoda transferu i baterii na przesyłanie tych samych danych. HTTP ma na to mechanizm:

1. Serwer dołącza do odpowiedzi nagłówek `etag`, czyli znacznik wersji treści, np. skrót.
2. Klient zapamiętuje odpowiedź razem z `etag`, a przy następnym żądaniu wysyła `if-none-match: <etag>`.
3. Jeśli treść się nie zmieniła, serwer odpowiada `304 Not Modified` **bez treści**, a klient używa swojej kopii.

Cała wymiana wygląda tak:

```mermaid
sequenceDiagram
    participant K as Klient
    participant S as Serwer
    K->>S: GET /api/projects
    S-->>K: 200, etag W/"19591d5b75a3df31", pełna treść
    Note over K: zapamiętuje treść i etag
    K->>S: GET /api/projects, if-none-match W/"19591d5b75a3df31"
    Note over S: buduje odpowiedź, liczy skrót:<br/>znacznik ten sam
    S-->>K: 304 Not Modified, etag, bez treści
    Note over K: używa zapamiętanej kopii
```

`W/` na początku oznacza znacznik „słaby”: ta sama treść znaczeniowo, niekoniecznie bajt w bajt. Dla odpowiedzi JSON to właściwy wybór.

Middleware dla tablicy zadań liczy `etag` jako skrót SHA-256 treści każdej udanej odpowiedzi na `GET`. Działa **po** handlerze, na gotowej odpowiedzi:

- przepuszcza bez zmian wszystko, co nie jest `GET` ze statusem `200`,
- czyta treść odpowiedzi i liczy z niej skrót (pierwsze 16 znaków szesnastkowych wystarczy do odróżnienia wersji),
- porównuje go z nagłówkiem `if-none-match` w funkcji `_matches`, która obsługuje też listę znaczników po przecinku i `*`,
- zwraca `304` albo pierwotną odpowiedź z dołożonym nagłówkiem `etag`.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/etag.dart
import 'package:crypto/crypto.dart';
import 'package:shelf/shelf.dart';

/// Warunkowy GET: dodaje do udanych odpowiedzi na `GET` nagłówek `etag`
/// (skrót treści) i odpowiada `304 Not Modified`, gdy klient przysłał
/// w `if-none-match` ten sam znacznik.
Middleware conditionalGet() {
  return (Handler inner) {
    return (Request request) async {
      final response = await inner(request);
      if (request.method != 'GET' || response.statusCode != 200) {
        return response;
      }
      final bytes = await response.read().expand((chunk) => chunk).toList();
      final etag = 'W/"${sha256.convert(bytes).toString().substring(0, 16)}"';
      if (_matches(request.headers['if-none-match'], etag)) {
        return Response.notModified(headers: {'etag': etag});
      }
      return response.change(body: bytes, headers: {'etag': etag});
    };
  };
}

bool _matches(String? ifNoneMatch, String etag) {
  if (ifNoneMatch == null) return false;
  return ifNoneMatch == '*' ||
      ifNoneMatch.split(',').map((tag) => tag.trim()).contains(etag);
}
```

`response.read()` pobiera treść, która z założenia jest jednorazowa (moduł 1.1), więc middleware odtwarza odpowiedź przez `change(body: bytes)`. Potrzebny jest pakiet `crypto`:

```bash
cd packages/taskboard_server && dart pub add crypto && cd ../..
```

**Pułapka:** warunkowy `GET` liczony ze skrótu treści oszczędza **transfer**, ale nie **pracę serwera**. Serwer i tak musi zbudować pełną odpowiedź, żeby policzyć skrót. Przy listach to zwykle wystarczy, bo najwolniejsza jest sieć komórkowa, nie serwer. Gdy liczy się też praca serwera, `etag` buduje się z numeru wersji zasobu (pole `version`), bez generowania treści. Wrócimy do tego w module 3.4.

Middleware trafia do pipeline'u zaraz przed routerem. Jako najbardziej wewnętrzna warstwa dostaje odpowiedź handlera pierwszy, zanim wrócą przez nią pozostałe middleware (kolejność warstw: moduł 1.2):

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'package:taskboard_shared/taskboard_shared.dart';
 
+import 'http/etag.dart';
 import 'http/json.dart';
@@ buildHandler(...) @@
       .addMiddleware(serverTiming())
+      .addMiddleware(conditionalGet())
       .addHandler(root.call);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (54 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'http/etag.dart';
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

Response _apiNotFound(Request request) {
  return jsonResponse({
    'error': 'Nie ma takiego zasobu API: ${request.requestedUri.path}',
  }, statusCode: 404);
}
```

</details>

Test składa pipeline z samym `conditionalGet` i handlerem, który zawsze zwraca ten sam JSON. Sprawdza cztery przypadki: pierwsze żądanie dostaje `etag`, powtórzone z tym znacznikiem dostaje `304` bez treści, inny znacznik daje pełną odpowiedź, a `POST` jest pomijany:

```dart nocheck
// Plik: packages/taskboard_server/test/etag_test.dart
import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/http/etag.dart';
import 'package:test/test.dart';

void main() {
  final handler = const Pipeline()
      .addMiddleware(conditionalGet())
      .addHandler((request) => Response.ok('{"status":"ok"}'));

  Future<Response> get([Map<String, String> headers = const {}]) async =>
      handler(Request('GET', Uri.parse('http://localhost/'), headers: headers));

  test('dodaje etag i zachowuje treść', () async {
    final response = await get();
    expect(response.headers['etag'], matches(r'^W/"[0-9a-f]{16}"$'));
    expect(await response.readAsString(), '{"status":"ok"}');
  });

  test('ten sam etag w if-none-match daje 304 bez treści', () async {
    final etag = (await get()).headers['etag']!;
    final response = await get({'if-none-match': etag});
    expect(response.statusCode, 304);
    expect(response.headers['etag'], etag);
    expect(await response.readAsString(), isEmpty);
  });

  test('inny etag daje pełną odpowiedź', () async {
    final response = await get({'if-none-match': 'W/"inny"'});
    expect(response.statusCode, 200);
  });

  test('POST nie dostaje etagu', () async {
    final response = await handler(
      Request('POST', Uri.parse('http://localhost/')),
    );
    expect(response.headers['etag'], isNull);
  });
}
```

```bash
dart test packages/taskboard_server
```

```
00:00 +23: All tests passed!
```

Sprawdzenie przez sieć (pomijam powtarzające się nagłówki):

```bash
curl -si localhost:8080/health | grep -iE 'HTTP|etag'
```

```
HTTP/1.1 200 OK
etag: W/"19591d5b75a3df31"
```

```bash
curl -i -H 'if-none-match: W/"19591d5b75a3df31"' localhost:8080/health
```

```
HTTP/1.1 304 Not Modified
content-length: 0
etag: W/"19591d5b75a3df31"
...
```

**We Flutterze:** `package:http` nie zarządza cache'em za ciebie. Klient API w aplikacji (moduł 9.2) przechowuje `etag` i treść ostatniej odpowiedzi dla każdego adresu i sam dokłada `if-none-match`. Przy `304` zwraca zapamiętaną treść.

---

## Ściągawka

| Zagadnienie | Zasada | Na co uważać |
|-------------|--------|--------------|
| Adresy | rzeczowniki w liczbie mnogiej: `/api/projects/7/tasks` | Czasowniki w adresie (`/api/createTask`) to znak, że metoda HTTP jest źle użyta. |
| Metody | `GET` czyta, `POST` tworzy, `PATCH` zmienia część, `PUT` zastępuje, `DELETE` usuwa | `GET` nie może niczego zmieniać, bo przeglądarki, proxy i biblioteki mogą go powtarzać. |
| Idempotencja | `GET`, `PUT`, `DELETE` można bezpiecznie powtórzyć; `POST` i `PATCH` nie zawsze | Telefon w słabej sieci **będzie** powtarzał żądania (moduł 6.3). |
| Statusy | `201` + `location` po utworzeniu, `204` bez treści, `4xx` błąd klienta, `5xx` błąd serwera | `200` z `{"error": ...}` w treści oszukuje każdego klienta HTTP. |
| Błędy walidacji | `400` dla zepsutego JSON-a, `422` dla poprawnego JSON-a z błędnymi danymi | Szczegóły w module 2.3. |
| Stronicowanie | kursor (`?cursor=...&limit=20`) | Offset gubi i dubluje elementy, gdy lista zmienia się między stronami. |
| Filtrowanie | jawna lista dozwolonych parametrów | Parametr wklejany do SQL-a to SQL injection (moduł 3.1). |
| Cache | `ETag` + `if-none-match` → `304 Not Modified` | `304` oszczędza transfer, nie pracę serwera. |

---

## Podsumowanie

- Adresy opisują zasoby (rzeczowniki), a operacje wyraża metoda HTTP.
- `GET`, `HEAD`, `PUT` i `DELETE` są idempotentne i klient może je powtarzać. `POST` nie jest, co w słabej sieci wymaga kluczy idempotencji (moduł 6.3).
- Status mówi klientowi, co zrobić: `201` + `location`, `204`, `4xx` dla błędów klienta, `5xx` dla błędów serwera. Nigdy `200` z błędem w treści.
- Stronicowanie kursorem jest odporne na zmiany listy. Kursor jest nieprzezroczysty, a `limit` przycięty do bezpiecznego zakresu.
- `ETag` i `if-none-match` dają `304 Not Modified` bez treści i oszczędzają transfer.

---

## Ćwiczenia

### Ćwiczenie 1: Popraw projekt API (Znajdź błąd)

Ktoś zaprojektował API do komentarzy pod zadaniami:

| Żądanie | Odpowiedź |
|---------|-----------|
| `GET /api/tasks/42/getComments?page=3` | `200` z listą |
| `POST /api/tasks/42/addComment` | `200 {"success": true, "id": 9}` |
| `GET /api/comments/9/delete` | `200 {"success": true}` |
| `POST /api/tasks/42/addComment` z pustą treścią | `200 {"success": false, "error": "Pusty komentarz"}` |

Wskaż problemy i zaproponuj poprawiony kontrakt.

<details><summary>Odpowiedź</summary>

1. **Czasowniki w adresach** (`getComments`, `addComment`, `delete`). Operację wyraża metoda.
2. **`GET` usuwający komentarz.** Prefetch w przeglądarce czy ponowienie przez proxy usunie komentarz bez wiedzy użytkownika.
3. **`200` dla utworzenia** zamiast `201` z `location`.
4. **`200` z błędem w treści.** Klient HTTP uzna żądanie za udane. Poprawnie: `422` z opisem błędu (format w module 2.3).
5. **Stronicowanie numerem strony**, czyli tak naprawdę offsetem, ma problem z sekcji 5. Nowe komentarze przesuną strony.

| Żądanie | Odpowiedź |
|---------|-----------|
| `GET /api/tasks/42/comments?cursor=...&limit=20` | `200 {"items": [...], "nextCursor": ...}` |
| `POST /api/tasks/42/comments` | `201`, `location: /api/comments/9`, treść: komentarz |
| `DELETE /api/comments/9` | `204` |
| `POST /api/tasks/42/comments` z pustą treścią | `422` z opisem błędu pola |

</details>

### Ćwiczenie 2: Bezpiecznie i idempotentnie? (Przewidź wynik)

Dla każdego żądania określ, czy jest bezpieczne i czy jest idempotentne. Czy aplikacja może je powtórzyć automatycznie po zerwaniu połączenia?

1. `GET /api/projects/7/tasks?done=false`
2. `PATCH /api/tasks/42` z `{"title": "Kupić mleko"}`
3. `POST /api/projects/7/tasks` z `{"title": "Kupić mleko"}`
4. `DELETE /api/tasks/42`
5. `PATCH /api/projects/7` z `{"taskCount": {"add": 1}}`

<details><summary>Odpowiedź</summary>

1. Bezpieczne i idempotentne. Można powtarzać zawsze.
2. Niebezpieczne (zmienia stan), ale idempotentne: ustawienie tytułu dwa razy daje ten sam wynik. Można powtórzyć.
3. Ani bezpieczne, ani idempotentne: każde powtórzenie tworzy nowe zadanie. Automatyczne ponowienie wymaga klucza idempotencji (moduł 6.3).
4. Niebezpieczne, ale idempotentne. Powtórzenie może dostać `404`, a klient powinien wtedy uznać usunięcie za udane.
5. Niebezpieczne i **nieidempotentne**: każde powtórzenie zwiększa licznik. To argument, żeby takich operacji w API unikać. Licznik zadań serwer może policzyć sam.

</details>

### Ćwiczenie 3: Warunkowy `GET` z wersją (Zadanie)

Middleware `conditionalGet` liczy skrót z treści. Napisz funkcję `Response taskResponse(Request request, int id, int version, String json)`, która buduje odpowiedź dla pojedynczego zadania z `etag` w postaci `W/"v<version>"`. Gdy `if-none-match` zawiera ten znacznik, funkcja ma zwrócić `304` **bez używania** `json`. Zaplanuj to tak, żeby w module 3.4 można było nie pobierać zadania z bazy, gdy wersja się zgadza. Co trzeba by wtedy znać przed zbudowaniem odpowiedzi?

<details><summary>Rozwiązanie</summary>

```dart nocheck
Response taskResponse(Request request, int id, int version, String json) {
  final etag = 'W/"v$version"';
  final ifNoneMatch = request.headers['if-none-match'];
  if (ifNoneMatch != null &&
      ifNoneMatch.split(',').map((t) => t.trim()).contains(etag)) {
    return Response.notModified(headers: {'etag': etag});
  }
  return Response.ok(
    json,
    headers: {'content-type': 'application/json; charset=utf-8', 'etag': etag},
  );
}
```

Żeby nie pobierać całego zadania, serwer musi najpierw znać **samą wersję**, czyli wykonać tanie zapytanie `SELECT version FROM tasks WHERE id = ?`. Pełne dane pobiera tylko wtedy, gdy wersja się różni. Przy dużych zasobach (np. zadanie z długim opisem i listą komentarzy) to realna oszczędność. Wersja musi rosnąć przy **każdej** zmianie zasobu, inaczej klient dostanie `304` dla nieaktualnych danych. W module 3.4 zapewni to baza.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Routing](../01-http/03-routing.md) · **Następny moduł:** [Modele i JSON we wspólnym pakiecie](02-modele-json.md) · [Spis treści](../README.md)
