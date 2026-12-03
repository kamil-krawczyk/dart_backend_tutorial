---
id: "1.2"
title: "Pipeline i middleware"
difficulty: "intermediate"
section: "01-http"
prerequisites:
  - "Model shelf: Handler, Request, Response"
  - "Domknięcia i funkcje wyższego rzędu (samouczek Darta, 3.3)"
  - "Błędy w kodzie asynchronicznym (samouczek Darta, 8.3)"
---

# 1.2 Pipeline i middleware

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Model shelf](01-model-shelf.md), z pierwszego samouczka: [Domknięcia i funkcje wyższego rzędu](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/03-functions/03-closures-hof.md), [Błędy w kodzie asynchronicznym](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/03-async-errors.md)
- **Cele nauki:**
  1. Rozumieć middleware jako funkcję, która opakowuje handler, i pisać własne
  2. Przewidywać kolejność wykonania warstw w `Pipeline` i świadomie ją układać
  3. Przekazywać dane między warstwami przez `context` z typowanym dostępem
  4. Łapać wyjątki w middleware poprawnie, czyli z `await`
  5. Dodać do tablicy zadań identyfikator żądania i pomiar czasu obsługi

Niektóre rzeczy serwer musi zrobić przy **każdym** żądaniu, niezależnie od tego, który endpoint je obsługuje: zapisać je w logu, zmierzyć czas, nadać identyfikator, sprawdzić, kto pyta, zamienić wyjątek na czytelny błąd. Gdyby każdy handler robił to sam, ten sam kod powtarzałby się w kilkudziesięciu miejscach, a wystarczy zapomnieć o nim w jednym, żeby powstała dziura.

Shelf rozwiązuje to przez **middleware**: warstwy, które owijają handler i wykonują wspólną pracę przed nim i po nim. Szablon z modułu 0.2 używał już jednej takiej warstwy, `logRequests()`. W tym module zobaczysz, jak middleware działa w środku, w jakiej kolejności wykonują się warstwy i jak napisać własne.

---

## 1. Middleware to funkcja, która opakowuje handler

Handler zamienia żądanie w odpowiedź. Middleware zamienia **handler w handler**:

```dart nocheck
typedef Middleware = Handler Function(Handler innerHandler);
```

Dostaje handler, który ma opakować (`innerHandler`), i zwraca nowy handler. Ten nowy handler może zrobić coś przed wywołaniem wewnętrznego, coś po nim, zmienić żądanie, zmienić odpowiedź albo w ogóle nie wywołać wewnętrznego handlera. To ten sam pomysł co dekorator funkcji: opakowanie dokłada zachowanie, a opakowywany kod nic o tym nie wie.

Najprostszy middleware dodaje nagłówek do każdej odpowiedzi:

```dart nocheck
Middleware addHeader(String name, String value) {
  return (Handler inner) {
    return (Request request) async {
      final response = await inner(request);
      return response.change(headers: {name: value});
    };
  };
}
```

Trzy poziomy funkcji wyglądają na początku groźnie, ale każdy ma jedną rolę:

1. `addHeader(name, value)` to **fabryka**: przyjmuje konfigurację i zwraca middleware. Dzięki niej piszesz `addHeader('x-app', 'taskboard')` zamiast tworzyć osobny middleware dla każdej wartości.
2. `(Handler inner) {...}` to **sam middleware**. Wywołuje go `Pipeline` raz, przy budowie serwera.
3. `(Request request) async {...}` to **nowy handler**, wywoływany przy każdym żądaniu. Przez domknięcie ma dostęp do `inner`, `name` i `value`.

### Co zbudujemy

Sekcje 1–4 pokazują mechanikę middleware na przykładach w projekcie `proba`: kolejność warstw, przerywanie żądań, przekazywanie danych i łapanie wyjątków. W sekcji 5 tablica zadań dostaje dwie pierwsze własne warstwy:

1. `requestId`: każde żądanie dostaje identyfikator, dostępny dla handlerów przez `request.requestId` i odsyłany klientowi w nagłówku `x-request-id`.
2. `serverTiming`: czas obsługi żądania w nagłówku `server-timing`.
3. Obie warstwy trafiają do potoku w `buildHandler`, a testy sprawdzają je bez sieci.

---

## 2. `Pipeline`: kolejność warstw

`Pipeline` składa middleware z handlerem. Zobaczmy, w jakiej kolejności to wszystko się wykonuje:

```dart
import 'package:shelf/shelf.dart';

Middleware warstwa(String nazwa) {
  return (Handler inner) {
    return (Request request) async {
      print('$nazwa: przed');
      final response = await inner(request);
      print('$nazwa: po');
      return response.change(headers: {'x-$nazwa': 'tak'});
    };
  };
}

Future<void> main() async {
  final handler = const Pipeline()
      .addMiddleware(warstwa('a'))
      .addMiddleware(warstwa('b'))
      .addHandler((request) {
        print('handler');
        return Response.ok('ok');
      });

  final response = await handler(
    Request('GET', Uri.parse('http://localhost/')),
  );
  print(response.headers);
}
// Oczekiwane wyjście:
// a: przed
// b: przed
// handler
// b: po
// a: po
// {content-length: 2, x-b: tak, x-a: tak}
```

Warstwy działają jak cebula. **Pierwsza dodana** (`a`) jest najbardziej zewnętrzna: widzi żądanie jako pierwsza i odpowiedź jako ostatnia. Żądanie idzie z zewnątrz do środka, a odpowiedź wraca ze środka na zewnątrz:

```
żądanie ──▶ a ──▶ b ──▶ handler
odpowiedź ◀── a ◀── b ◀──┘
```

Z tego wynikają praktyczne reguły układania:

| Warstwa | Gdzie | Dlaczego |
|---------|-------|----------|
| logowanie, pomiar czasu, identyfikator żądania | na zewnątrz | mają objąć całą obsługę, także odrzucone żądania |
| zamiana wyjątków na odpowiedzi błędów (moduł 2.3) | zaraz pod nimi | warstwy zewnętrzne zobaczą wtedy zwykłą odpowiedź, a nie wyjątek |
| CORS, limity (moduły 4.6, 2.5) | przed uwierzytelnianiem | odrzucenie tanie i niezależne od tożsamości |
| uwierzytelnianie (moduł 4.3) | blisko routingu | handlery dostają użytkownika w `context` |

### Przerwanie żądania

Middleware nie musi wywoływać wewnętrznego handlera. Może od razu zwrócić odpowiedź, a wtedy warstwy głębiej i sam handler w ogóle się nie wykonają. Tak działa każde „odrzucenie”: brak uwierzytelnienia (401), przekroczony limit (429), tryb konserwacji (503, ćwiczenie 3).

### `createMiddleware`

Dla prostych przypadków shelf ma pomocnika, który przyjmuje do trzech funkcji:

```dart nocheck
createMiddleware(
  requestHandler: (Request request) => ..., // zwraca Response (przerywa) albo null (idzie dalej)
  responseHandler: (Response response) => ..., // zmienia odpowiedź w drodze powrotnej
  errorHandler: (Object error, StackTrace stack) => ..., // zamienia wyjątek na odpowiedź
);
```

**Pułapka:** odpowiedź zwrócona przez `requestHandler` **nie** przechodzi przez `responseHandler` tej samej warstwy:

```dart
import 'package:shelf/shelf.dart';

Future<void> main() async {
  final middleware = createMiddleware(
    requestHandler: (request) =>
        request.url.path == 'stop' ? Response(503) : null,
    responseHandler: (response) =>
        response.change(headers: {'x-app': 'taskboard'}),
  );
  final handler = const Pipeline()
      .addMiddleware(middleware)
      .addHandler((request) => Response.ok('ok'));

  for (final path in ['stop', 'dalej']) {
    final response = await handler(
      Request('GET', Uri.parse('http://localhost/$path')),
    );
    print('$path: ${response.statusCode} x-app=${response.headers['x-app']}');
  }
}
// Oczekiwane wyjście:
// stop: 503 x-app=null
// dalej: 200 x-app=taskboard
```

Gdy zależy ci na tym, żeby odpowiedź „przerywająca” też dostała nagłówki, napisz middleware ręcznie (jak w sekcji 1) albo dodaj nagłówki w warstwie zewnętrznej.

---

## 3. Przekazywanie danych przez `context`

Middleware często ustala coś, czego potrzebuje handler: identyfikator żądania, zalogowanego użytkownika, otwartą transakcję. Kanałem do przekazania tego jest `request.change(context: {...})` z modułu 1.1. Odczyt `request.context['taskboard.requestId'] as String?` w każdym handlerze byłby jednak rozwlekły i podatny na literówki. W Darcie można to ukryć za **rozszerzeniem** z getterem:

```dart nocheck
const _requestIdKey = 'taskboard.requestId';

extension RequestIdAccess on Request {
  String? get requestId => context[_requestIdKey] as String?;
}

// w handlerze:
print(request.requestId);
```

Klucz jest prywatny w bibliotece middleware, więc nikt poza nią go nie zapisze, a handler dostaje typowany getter. Ten wzorzec wróci przy uwierzytelnianiu (`request.user`) i transakcjach. Rozszerzenia omawiał [moduł 9.2 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/09-libraries/02-extensions.md).

---

## 4. Wyjątki w middleware

Middleware, który łapie wyjątki z warstw wewnętrznych, to jeden z najczęstszych elementów każdego serwera. Łatwo go jednak napisać źle:

```dart nocheck
// ❌ nie łapie błędów asynchronicznych
Middleware catchErrors() => (Handler inner) {
  return (Request request) {
    try {
      return inner(request);
    } catch (e) {
      return Response.internalServerError(body: 'Błąd');
    }
  };
};
```

Gdy `inner` jest asynchroniczny (a prawie każdy handler jest), `inner(request)` zwraca `Future` od razu, a wyjątek pojawi się w nim **później**. `return inner(request)` oddaje ten `Future` na zewnątrz, zanim zdąży się zakończyć, więc `try` jest już opuszczony, gdy wyjątek wystąpi. Poprawnie:

```dart nocheck
Middleware catchErrors() => (Handler inner) {
  return (Request request) async {
    try {
      return await inner(request); // await wewnątrz try
    } catch (e) {
      return Response.internalServerError(body: 'Błąd');
    }
  };
};
```

To ta sama pułapka co `return` zamiast `return await` z [modułu 8.3 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/08-async/03-async-errors.md). Ćwiczenie 2 pokazuje ją na działającym kodzie.

### Wyjątek przechodzi obok warstw zewnętrznych

Druga konsekwencja: gdy handler rzuci wyjątek, warstwy, które dokładają coś do odpowiedzi „w drodze powrotnej”, **nie mają czego zmienić**. Wyjątek przelatuje przez nie aż do `shelf_io`, które wysyła standardowe `500 Internal Server Error`. Nagłówek `x-request-id` (sekcja 5) nie trafi więc do odpowiedzi właśnie w tej sytuacji, w której jest najbardziej potrzebny: gdy użytkownik zgłasza błąd i podaje identyfikator z odpowiedzi.

```mermaid
sequenceDiagram
    participant S as shelf_io
    participant R as requestId
    participant H as handler
    S->>R: żądanie
    R->>H: żądanie z identyfikatorem w context
    H--xR: wyjątek
    Note over R: await inner rzuca wyjątek,<br/>response.change się nie wykonuje
    R--xS: ten sam wyjątek
    Note over S: 500 Internal Server Error<br/>bez nagłówka x-request-id
```

Rozwiązaniem jest warstwa zamieniająca wyjątki na odpowiedzi, umieszczona **wewnątrz** warstw, które dokładają nagłówki. Wtedy wszystko, co jest na zewnątrz, dostaje zwykłą odpowiedź `500` i może ją uzupełnić. Tablica zadań dostanie taką warstwę w module 2.3, razem z formatem błędów API.

---

## 5. Tablica zadań: identyfikator żądania i czas obsługi

Dwa middleware, które przydadzą się przy każdym dalszym module:

- **Identyfikator żądania.** Każde żądanie dostaje unikalny identyfikator, który trafia do `context` (handlery mogą go logować) i do nagłówka odpowiedzi `x-request-id`. Gdy użytkownik zgłasza problem, podaje identyfikator, a ty znajdujesz w logach dokładnie to żądanie. Jeśli żądanie przyszło już z identyfikatorem (nadanym np. przez reverse proxy albo przez aplikację, która ponawia żądanie), zachowujemy go, ale tylko po sprawdzeniu formatu.
- **Czas obsługi** w standardowym nagłówku `server-timing`. Przeglądarkowe DevTools pokazują go w zakładce sieci, a `curl -i` wypisuje go wprost.

Oba trafiają do nowego pliku `lib/src/http/middleware.dart`. Oprócz dwóch fabryk middleware (`requestId` i `serverTiming`) są w nim: prywatny klucz w `context` i rozszerzenie `RequestIdAccess` z getterem (wzorzec z sekcji 3), stała z nazwą nagłówka, wyrażenie regularne do sprawdzania identyfikatorów z zewnątrz i funkcja `_randomId`, która generuje nowy identyfikator z 16 losowych bajtów zapisanych szesnastkowo.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/middleware.dart
import 'dart:math';

import 'package:shelf/shelf.dart';

const _requestIdKey = 'taskboard.requestId';
const requestIdHeader = 'x-request-id';
final _validRequestId = RegExp(r'^[A-Za-z0-9-]{1,64}$');

/// Typowany dostęp do danych, które middleware zapisał w `context`.
extension RequestIdAccess on Request {
  String? get requestId => context[_requestIdKey] as String?;
}

/// Nadaje żądaniu identyfikator: przyjmuje poprawny z nagłówka
/// `x-request-id` albo generuje nowy. Dodaje go do `context` i odpowiedzi.
Middleware requestId({String Function() generate = _randomId}) {
  return (Handler inner) {
    return (Request request) async {
      final incoming = request.headers[requestIdHeader];
      final id = incoming != null && _validRequestId.hasMatch(incoming)
          ? incoming
          : generate();
      final response = await inner(
        request.change(context: {_requestIdKey: id}),
      );
      return response.change(headers: {requestIdHeader: id});
    };
  };
}

/// Mierzy czas obsługi żądania i zapisuje go w nagłówku `server-timing`.
Middleware serverTiming() {
  return (Handler inner) {
    return (Request request) async {
      final stopwatch = Stopwatch()..start();
      final response = await inner(request);
      final ms = stopwatch.elapsedMicroseconds / 1000;
      return response.change(
        headers: {'server-timing': 'app;dur=${ms.toStringAsFixed(1)}'},
      );
    };
  };
}

final _random = Random.secure();

String _randomId() => [
  for (var i = 0; i < 16; i++)
    _random.nextInt(256).toRadixString(16).padLeft(2, '0'),
].join();
```

Kilka decyzji w tym kodzie:

- **Walidacja nagłówka.** Identyfikator z zewnątrz trafia do logów. Gdyby przyjmować dowolny tekst, klient mógłby wysłać np. znak nowej linii i dopisać do logów fałszywe wpisy (*log injection*). Dopuszczamy tylko litery, cyfry i myślniki, maksymalnie 64 znaki. Wszystko inne zastępujemy nowym identyfikatorem.
- **`generate` jako parametr.** W produkcji identyfikator jest losowy, a w testach podajemy funkcję zwracającą stałą wartość. Dzięki temu test może sprawdzić dokładną wartość, a nie tylko „jakiś tekst”.
- **`Random.secure()`** korzysta z generatora kryptograficznego systemu. Identyfikator żądania nie jest sekretem, ale przewidywalne identyfikatory ułatwiają podszywanie się pod cudze żądania w logach. Bezpieczny generator nic nie kosztuje.
- **`server-timing` mierzy czas do zwrócenia obiektu `Response`.** Przy odpowiedzi strumieniowej (moduł 1.1) dane płyną do klienta później, więc pomiar ich nie obejmuje.

Składamy warstwy w `buildHandler`. Jednolinijkowy potok z `logRequests()` rozrasta się do trzech warstw, więc zapisujemy go w kilku liniach.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'http/json.dart';
+import 'http/middleware.dart';
 
 /// Buduje kompletny handler aplikacji: routing + middleware.
 Handler buildHandler() {
   final router = Router()..get(healthPath, _health);
-  return const Pipeline().addMiddleware(logRequests()).addHandler(router.call);
+  return const Pipeline()
+      .addMiddleware(logRequests())
+      .addMiddleware(requestId())
+      .addMiddleware(serverTiming())
+      .addHandler(router.call);
 }
```

Kolejność wynika z reguł z sekcji 2. `logRequests()` jest najbardziej na zewnątrz, więc loguje każde żądanie, także takie, które warstwy głębiej by odrzuciły. `serverTiming` stoi najbliżej routera, więc mierzy samą obsługę w handlerze, bez czasu pracy pozostałych warstw. Droga żądania `GET /health` przez potok:

```mermaid
sequenceDiagram
    participant K as Klient
    participant L as logRequests
    participant I as requestId
    participant T as serverTiming
    participant R as Router
    K->>L: GET /health
    L->>I: żądanie
    Note over I: identyfikator z nagłówka<br/>albo nowy, zapis w context
    I->>T: żądanie z identyfikatorem
    Note over T: start stopera
    T->>R: żądanie
    R-->>T: 200 z _health
    Note over T: dodaje server-timing
    T-->>I: odpowiedź
    Note over I: dodaje x-request-id
    I-->>L: odpowiedź
    Note over L: wypisuje linię logu
    L-->>K: odpowiedź
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (21 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'http/json.dart';
import 'http/middleware.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
Handler buildHandler() {
  final router = Router()..get(healthPath, _health);
  return const Pipeline()
      .addMiddleware(logRequests())
      .addMiddleware(requestId())
      .addMiddleware(serverTiming())
      .addHandler(router.call);
}

Response _health(Request request) {
  return jsonResponse({'status': 'ok', 'apiVersion': apiVersion});
}
```

</details>

Rozszerzenie `RequestIdAccess` przyda się handlerom, więc eksportujemy je z biblioteki pakietu.

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/app.dart';
 export 'src/config.dart';
+export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (6 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/app.dart';
export 'src/config.dart';
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

</details>

`show` eksportuje tylko rozszerzenie i nazwę nagłówka. Same middleware zostają wewnętrzną sprawą serwera, a testy importują je bezpośrednio z `src/`.

### Testy

Testy wywołują middleware bez sieci, jak handlery w module 1.1. Grupa `requestId` buduje mały potok z handlerem, który zapamiętuje, co zobaczył, i sprawdza trzy przypadki: brak identyfikatora, poprawny identyfikator od klienta i identyfikator z próbą wstrzyknięcia nowej linii. Ostatni test sprawdza format nagłówka `server-timing`:

```dart nocheck
// Plik: packages/taskboard_server/test/middleware_test.dart
import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/http/middleware.dart';
import 'package:test/test.dart';

void main() {
  group('requestId', () {
    late String? seenInHandler;

    Handler build() => const Pipeline()
        .addMiddleware(requestId(generate: () => 'nowy-id'))
        .addHandler((request) {
          seenInHandler = request.requestId;
          return Response.ok('ok');
        });

    Request get([Map<String, String> headers = const {}]) =>
        Request('GET', Uri.parse('http://localhost/'), headers: headers);

    test('generuje identyfikator, gdy go brak', () async {
      final response = await build()(get());
      expect(seenInHandler, 'nowy-id');
      expect(response.headers[requestIdHeader], 'nowy-id');
    });

    test('zachowuje poprawny identyfikator z żądania', () async {
      final response = await build()(get({requestIdHeader: 'abc-123'}));
      expect(seenInHandler, 'abc-123');
      expect(response.headers[requestIdHeader], 'abc-123');
    });

    test('odrzuca identyfikator w złym formacie', () async {
      final response = await build()(
        get({requestIdHeader: 'abc\nFAŁSZYWY WPIS W LOGU'}),
      );
      expect(response.headers[requestIdHeader], 'nowy-id');
    });
  });

  test('serverTiming dodaje nagłówek z czasem w ms', () async {
    final handler = const Pipeline()
        .addMiddleware(serverTiming())
        .addHandler((request) => Response.ok('ok'));
    final response = await handler(
      Request('GET', Uri.parse('http://localhost/')),
    );
    expect(response.headers['server-timing'], matches(r'^app;dur=\d+\.\d$'));
  });
}
```

`late String? seenInHandler` zapamiętuje, co zobaczył handler. Dzięki temu test sprawdza obie drogi identyfikatora: do handlera przez `context` i do klienta przez nagłówek.

```bash
dart test packages/taskboard_server
```

```
00:00 +9: All tests passed!
```

Po restarcie serwera:

```bash
curl -i localhost:8080/health
```

```
HTTP/1.1 200 OK
x-powered-by: Dart with package:shelf
date: Thu, 03 Dec 2026 16:21:07 GMT
content-length: 30
server-timing: app;dur=0.1
x-frame-options: SAMEORIGIN
content-type: application/json; charset=utf-8
x-xss-protection: 1; mode=block
x-content-type-options: nosniff
x-request-id: 646cd904cb7915be8cbcc63cafb1a8bc

{"status":"ok","apiVersion":1}
```

Identyfikator i czas będą u ciebie inne. Z własnym identyfikatorem:

```bash
curl -si -H 'x-request-id: moje-zgloszenie-42' localhost:8080/health | grep x-request-id
```

```
x-request-id: moje-zgloszenie-42
```

---

## Ściągawka

| Element | W shelf | Na co uważać |
|---------|---------|--------------|
| Middleware | `typedef Middleware = Handler Function(Handler innerHandler)` | Dostaje handler „w środku” i zwraca nowy handler, który go opakowuje. |
| Składanie warstw | `const Pipeline().addMiddleware(a).addMiddleware(b).addHandler(h)` | Pierwsza dodana warstwa jest **najbardziej zewnętrzna**. |
| Przerwanie żądania | middleware zwraca odpowiedź, nie wywołując wewnętrznego handlera | Warstwy głębiej w ogóle się nie wykonają. |
| Prosty middleware | `createMiddleware(requestHandler:, responseHandler:, errorHandler:)` | Odpowiedź z `requestHandler` **pomija** `responseHandler` tej samej warstwy. |
| Dane dla handlera | `request.change(context: {...})` + rozszerzenie z getterem | Klucze z prefiksem pakietu, np. `taskboard.requestId`. |
| Łapanie wyjątków | `try { return await inner(request); } catch ...` | Bez `await` błąd asynchroniczny przeleci przez `catch`. |
| Wyjątek a nagłówki | warstwa po wyjątku nie dostaje odpowiedzi do zmiany | Nagłówki dokładane „w drodze powrotnej” giną przy `500`. |

---

## Podsumowanie

- Middleware to funkcja `Handler → Handler`. Fabryka middleware (`requestId(...)`) przyjmuje konfigurację, a nowy handler przez domknięcie korzysta z niej przy każdym żądaniu.
- W `Pipeline` pierwsza dodana warstwa jest zewnętrzna: widzi żądanie pierwsza, a odpowiedź ostatnia.
- Middleware może przerwać żądanie, zwracając odpowiedź bez wywołania wewnętrznego handlera. W `createMiddleware` taka odpowiedź omija `responseHandler` tej samej warstwy.
- Dane dla handlerów idą przez `context`, a dostęp do nich daje typowany getter w rozszerzeniu na `Request`.
- Łapanie wyjątków wymaga `return await inner(request)` wewnątrz `try`.
- Wyjątek przechodzi obok warstw zewnętrznych, więc ich nagłówki giną przy `500`. Warstwa zamieniająca wyjątki na odpowiedzi musi leżeć wewnątrz nich (moduł 2.3).
- Dane z nagłówków klienta (tu `x-request-id`) trafiają do logów, więc trzeba je walidować.

---

## Ćwiczenia

### Ćwiczenie 1: Kto pierwszy, kto ostatni? (Przewidź wynik)

```dart
import 'package:shelf/shelf.dart';

Middleware log(String nazwa, {bool przerwij = false}) {
  return (Handler inner) {
    return (Request request) async {
      print('-> $nazwa');
      if (przerwij) return Response.forbidden('stop');
      final response = await inner(request);
      print('<- $nazwa');
      return response;
    };
  };
}

Future<void> main() async {
  final handler = const Pipeline()
      .addMiddleware(log('zewnętrzna'))
      .addMiddleware(log('środkowa', przerwij: true))
      .addMiddleware(log('wewnętrzna'))
      .addHandler((request) {
        print('handler');
        return Response.ok('ok');
      });

  final response = await handler(
    Request('GET', Uri.parse('http://localhost/')),
  );
  print(response.statusCode);
}
```

<details><summary>Odpowiedź</summary>

```
-> zewnętrzna
-> środkowa
<- zewnętrzna
403
```

Warstwa środkowa przerywa żądanie: zwraca `403`, nie wywołując `inner`. Warstwa wewnętrzna i handler w ogóle się nie wykonują, a środkowa nie dochodzi do swojego `print('<- ...')`. Warstwa zewnętrzna dostaje odpowiedź `403` jak każdą inną i kończy normalnie.

</details>

### Ćwiczenie 2: Siatka z dziurą (Znajdź błąd)

```dart
import 'package:shelf/shelf.dart';

Middleware catchErrors() {
  return (Handler inner) {
    return (Request request) {
      try {
        return inner(request);
      } catch (e) {
        return Response.internalServerError(body: 'złapane: $e');
      }
    };
  };
}

Future<Response> handler(Request request) async {
  await Future<void>.delayed(Duration.zero);
  throw StateError('bum');
}

Future<void> main() async {
  final app = const Pipeline().addMiddleware(catchErrors()).addHandler(handler);
  try {
    final response = await app(Request('GET', Uri.parse('http://localhost/')));
    print('${response.statusCode} ${await response.readAsString()}');
  } catch (e) {
    print('wyciekło: $e');
  }
}
```

Co wypisze program? Popraw `catchErrors` tak, żeby wypisał `500 złapane: Bad state: bum`.

<details><summary>Odpowiedź</summary>

Program wypisze `wyciekło: Bad state: bum`. `inner(request)` zwraca `Future` natychmiast, `return` oddaje go na zewnątrz i opuszcza `try`. Wyjątek pojawia się w `Future` później, gdy `try` dawno nie obowiązuje, więc wylatuje do `main`.

Poprawka: funkcja `async` i `await` wewnątrz `try`.

```dart
import 'package:shelf/shelf.dart';

Middleware catchErrors() {
  return (Handler inner) {
    return (Request request) async {
      try {
        return await inner(request);
      } catch (e) {
        return Response.internalServerError(body: 'złapane: $e');
      }
    };
  };
}

Future<Response> handler(Request request) async {
  await Future<void>.delayed(Duration.zero);
  throw StateError('bum');
}

Future<void> main() async {
  final app = const Pipeline().addMiddleware(catchErrors()).addHandler(handler);
  try {
    final response = await app(Request('GET', Uri.parse('http://localhost/')));
    print('${response.statusCode} ${await response.readAsString()}');
  } catch (e) {
    print('wyciekło: $e');
  }
}
// Oczekiwane wyjście:
// 500 złapane: Bad state: bum
```

Uwaga: wersja bez `await` złapałaby wyjątek rzucony **synchronicznie**, np. z handlera bez `async`. Dlatego błąd potrafi przetrwać proste testy i wyjść dopiero przy prawdziwych, asynchronicznych handlerach. I jeszcze jedno: odsyłanie klientowi treści wyjątku (`złapane: $e`) to w produkcji zły pomysł (moduł 1.1, sekcja 4). Tu służy tylko pokazaniu, że wyjątek został złapany.

</details>

### Ćwiczenie 3: Tryb konserwacji (Zadanie)

Napisz middleware `maintenance(bool Function() enabled)`:

1. Gdy `enabled()` zwraca `false`, przepuszcza żądania bez zmian.
2. Gdy zwraca `true`, odpowiada `503 Service Unavailable` z nagłówkiem `retry-after: 120` i treścią `Trwa konserwacja, spróbuj za 2 minuty.` (z jawnym `content-type`).
3. Ścieżka `health` działa zawsze, także w trybie konserwacji, bo z niej korzystają systemy monitorujące.

Funkcja `enabled` (zamiast zwykłej wartości `bool`) pozwala włączać tryb konserwacji bez restartu serwera, np. na podstawie pliku czy flagi w bazie. Sprawdź middleware bez sieci dla `/health` i `/api/tasks`, przy włączonym i wyłączonym trybie.

<details><summary>Rozwiązanie</summary>

```dart
import 'package:shelf/shelf.dart';

Middleware maintenance(bool Function() enabled) {
  return (Handler inner) {
    return (Request request) {
      if (enabled() && request.url.path != 'health') {
        return Response(
          503,
          body: 'Trwa konserwacja, spróbuj za 2 minuty.\n',
          headers: {
            'content-type': 'text/plain; charset=utf-8',
            'retry-after': '120',
          },
        );
      }
      return inner(request);
    };
  };
}

Future<void> main() async {
  var wlaczona = false;
  final handler = const Pipeline()
      .addMiddleware(maintenance(() => wlaczona))
      .addHandler((request) => Response.ok('ok: ${request.url.path}\n'));

  for (final tryb in [false, true]) {
    wlaczona = tryb;
    for (final path in ['health', 'api/tasks']) {
      final response = await handler(
        Request('GET', Uri.parse('http://localhost/$path')),
      );
      final retry = response.headers['retry-after'] ?? '-';
      print(
        'konserwacja=$tryb /$path -> ${response.statusCode} '
        'retry-after=$retry ${(await response.readAsString()).trim()}',
      );
    }
  }
}
// Oczekiwane wyjście:
// konserwacja=false /health -> 200 retry-after=- ok: health
// konserwacja=false /api/tasks -> 200 retry-after=- ok: api/tasks
// konserwacja=true /health -> 200 retry-after=- ok: health
// konserwacja=true /api/tasks -> 503 retry-after=120 Trwa konserwacja, spróbuj za 2 minuty.
```

Handler zwrócony przez middleware nie jest `async`. Nie czeka na nic, więc może zwrócić `inner(request)` bez `await`, a `FutureOr<Response>` przekaże dalej to, co zwrócił wewnętrzny handler. Gdyby jednak ten middleware miał łapać wyjątki, musiałby mieć `async` i `await` (ćwiczenie 2).

`retry-after` to standardowy nagłówek: dobrze napisany klient, np. aplikacja Flutter z modułu 6.3, odczeka podany czas przed ponowieniem, zamiast bombardować serwer żądaniami.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Model shelf: Handler, Request, Response](01-model-shelf.md) · **Następny moduł:** [Routing](03-routing.md) · [Spis treści](../README.md)
