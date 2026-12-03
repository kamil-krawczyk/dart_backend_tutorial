---
id: "9.1"
title: "Backend tablicy zadań"
difficulty: "advanced"
section: "09-capstone"
prerequisites:
  - "Wdrożenie"
---

# 9.1 Backend tablicy zadań

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Wdrożenie](../08-production/03-wdrozenie.md)
- **Cele nauki:**
  1. Zobaczyć całość: pakiety, warstwy, kolejność middleware, model danych i procesy w tle
  2. Uruchomić kompletny serwer domyślnie po HTTPS i przejść przez wszystkie funkcje
  3. Domknąć dokumentację API testem, który pilnuje zgodności w obie strony
  4. Przejść przez listę kontrolną bezpieczeństwa: co, gdzie i czym sprawdzone
  5. Znać ograniczenia tego, co zbudowaliśmy

---

## 1. Co zbudowaliśmy

Przez osiem części tablica zadań rosła kawałek po kawałku: każdy moduł dokładał jedną warstwę i patrzył głównie na nią. Ten moduł robi krok w tył i pokazuje całość. Jak łączą się pakiety, w jakiej kolejności żądanie przechodzi przez serwer, co dzieje się w tle i jak to wszystko uruchomić razem.

Przegląd całości ujawnia też to, czego z bliska nie widać. Dokumentacja API przez kilka części nie nadążała za kodem, i dopiero test w drugą stronę to pokazał (sekcja 4). Na koniec zbieramy, przed czym serwer chroni i czego nie robi.

Funkcje według części samouczka:

| Sekcja | Funkcje |
|--------|---------|
| 0–1 | monorepo z pakietem wspólnym, shelf: handlery, middleware, routing |
| 2 | REST: zasoby, JSON, walidacja, Problem Details, ETag, stronicowanie, OpenAPI, załączniki z miniaturami |
| 3 | SQLite: migracje, repozytorium z kontraktem, optimistic locking, indeksy i FTS5 |
| 4 | TLS, konta z Argon2id, tokeny JWT z rotacją, OIDC, role w projektach, nagłówki, CORS, limity |
| 5 | WebSocket z protokołem w `shared`, rozgłaszanie, nadrabianie po zerwaniu, SSE |
| 6 | wersje aplikacji, praca offline z synchronizacją, idempotencja, powiadomienia przez outbox |
| 7 | testy jednostkowe, pokrycie, wirtualny czas, scenariusze pod chaosem, test procesu |
| 8 | logi strukturalne, audyt, `/ready`, zamykanie, wiele izolatów, pakiet `dart build`, kopie, porządki |

### Co zbudujemy

Nowego kodu jest tu niewiele, bo projekt jest już kompletny. Plan modułu:

1. **Architektura** (sekcja 2): pakiety, warstwy serwera, kolejność middleware, model danych, procesy w tle i droga jednej zmiany przez cały system.
2. **Uruchomienie po HTTPS** (sekcja 3): skrypt `tool/start_https.sh` i przejście przez wszystkie funkcje z dwóch kont.
3. **Kontrakt API w obie strony** (sekcja 4): rejestr tras w `methods()`, uzupełniona specyfikacja OpenAPI i test, który sprawdza, że każda trasa jest udokumentowana.
4. **Bezpieczeństwo, testy, ograniczenia** (sekcje 5–7): lista kontrolna, stan testów i uczciwa lista kompromisów.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Architektura

### Pakiety

```
                ┌──────────────────────────────┐
                │        taskboard_shared       │  bez dart:io:
                │ modele · walidacja · Problem  │  VM, Flutter, web
                │ protokół na żywo · AppVersion │
                │ TaskboardApi · LiveWatcher    │
                │ ProjectReplica · podpisy      │
                └──────┬───────────┬───────────┘
                       │           │
        ┌──────────────┘           └──────────────┐
┌───────┴────────┐                       ┌────────┴────────┐
│taskboard_server│◄──── HTTPS / WSS ────►│ taskboard_client │  (i w 9.2:
│ shelf · SQLite │                       │  CLI na dart:io  │  taskboard_app)
└───────┬────────┘                       └──────────────────┘
        │ OIDC (moduł 4.4)
┌───────┴────────┐
│ taskboard_idp  │
└────────────────┘
```

Najważniejsza decyzja architektoniczna samouczka to pakiet wspólny. Modele, walidacja i protokół istnieją w jednym egzemplarzu, więc serwer i klient nie mogą się rozjechać. Klient API, obserwator na żywo i synchronizacja offline są napisane raz i działają w CLI, a w module 9.2 także w aplikacji Flutter.

### Warstwy serwera

```
żądanie HTTP
   │
   ▼
pipeline middleware (app.dart) ── kolejność poniżej
   │
   ▼
routing (shelf_router): trasy publiczne i chronione (requireUser)
   │
   ▼
trasy (routes/*.dart): uprawnienia, walidacja, odpowiedź
   │            │                 │
   ▼            ▼                 ▼
repozytorium   LiveHub,        NotificationOutbox,
(SQLite)       EventLog        AuditLog, DeviceStore
```

Kolejność middleware w `buildHandler`, od zewnątrz:

| # | Middleware | Dlaczego tutaj |
|---|------------|----------------|
| 1 | `forwardedFor` | Adres klienta potrzebny wszystkim dalej (moduł 8.3). |
| 2 | `hsts` | Nagłówek na każdej odpowiedzi HTTPS (moduł 4.1). |
| 3 | `requestId` | Numer żądania dla logu, błędów i audytu (moduł 1.2). |
| 4 | `requestLog` | Widzi numer żądania i ostateczny status, także `500` (moduł 8.1). |
| 5 | `securityHeaders`, `cors` | Także na odpowiedziach błędów (moduł 4.6). |
| 6 | `errorHandling` | Zamienia wyjątki na Problem Details (moduł 2.3). |
| 7 | `requireAppVersion` | Zbyt stara aplikacja nie zużywa limitów ani bazy (moduł 6.1). |
| 8 | `rateLimit` | Przed kosztowną pracą (moduł 4.6). |
| 9 | `limitBody`, `serverTiming`, `conditionalGet` | Ochrona i wygoda HTTP (moduły 2.5, 1.2, 2.1). |
| 10 | `authentication` | Użytkownik z tokenu w kontekście (moduł 4.3). |
| 11 | `auditing` | `request.audit(...)` dla tras (moduł 8.1). |
| | trasy chronione: `requireUser`, `idempotency` | Tylko zalogowani; klucze prywatne dla użytkownika (moduły 4.3, 6.3). |

### Model danych

| Migracja | Tabele | Moduł |
|----------|--------|-------|
| 1–2 | `projects`, `tasks`, indeksy, `tasks_fts` | 3.2, 3.5 |
| 3 | `users`, `account_tokens` | 4.2 |
| 4 | `sessions`, `refresh_tokens` | 4.3 |
| 5 | `user_identities` | 4.4 |
| 6 | `project_members` | 4.5 |
| 7 | `task_events` | 5.3 |
| 8 | `event_log_state` | 6.2 |
| 9 | `idempotency_keys` | 6.3 |
| 10 | `devices`, `notification_outbox` | 6.4 |
| 11 | `audit_log` | 8.1 |

### Procesy w tle

| Proces | Kiedy | Zatrzymanie |
|--------|-------|-------------|
| `NotificationDispatcher` | co sekundę i po każdym wpisie | `stop()` czeka na bieżące przejście |
| `Maintenance.runOnce` | co godzinę | anulowany timer |
| kopia zapasowa | co dobę i przed migracjami | anulowany timer |
| `LiveHub`: pingi, limit uwierzytelnienia | na każde połączenie | `closeAll(4503)` |
| wymiana certyfikatu | `SIGHUP` | razem z procesem |

### Droga jednej zmiany

Wszystkie te elementy spotykają się przy najzwyklejszej operacji: ktoś oznacza zadanie jako zrobione. Tak przechodzi ta zmiana przez system:

```mermaid
flowchart LR
    C["taskboard_client<br/>TaskboardApi"] -->|"PATCH /api/tasks/1"| M["pipeline middleware<br/>app.dart"]
    M --> T["trasy zadań:<br/>rola, walidacja"]
    T -->|"updateTask"| DB["SQLite: tasks"]
    T -->|"onTaskChanged"| H["LiveHub.publish"]
    H -->|"append"| E["EventLog:<br/>task_events"]
    H -->|"WebSocket: taskChanged"| W["LiveWatcher<br/>innych klientów"]
    E -->|"GET /changes?since=N"| R["ProjectReplica<br/>po powrocie online"]
    T -->|"onTaskChanged"| O["NotificationOutbox<br/>pozostali członkowie"]
    O --> D["NotificationDispatcher<br/>w tle"]
    D --> N["webhook albo plik"]
```

Trasa nie wie nic o kanale na żywo ani o powiadomieniach: dostaje tylko wywołanie zwrotne `onTaskChanged`, a `buildHandler` podpina do niego `LiveHub` i kolejkę powiadomień. `LiveHub.publish` najpierw zapisuje zdarzenie w dzienniku `EventLog`, a dopiero potem rozsyła je połączonym klientom. Dzięki temu klient, który był offline, nadrobi zmianę z tego samego dziennika (moduły 5.4 i 6.2).

## 3. Uruchomienie po HTTPS

Projekt końcowy domyślnie działa po HTTPS: lokalne CA z modułu 4.1, przekierowanie z HTTP, logi w JSON, kopie zapasowe.

```
#!/usr/bin/env bash
# Plik: packages/taskboard_server/tool/start_https.sh
# Projekt końcowy (moduł 9.1): serwer po HTTPS z lokalnym CA, przekierowanie
# z HTTP, logi w JSON. Certyfikaty powstają przy pierwszym uruchomieniu.
#   bash tool/start_https.sh            # https://localhost:8443
# Klient: dart run taskboard_client --server https://localhost:8443 \
#           --ca packages/taskboard_server/certs/ca.crt <polecenie>
set -euo pipefail
cd "$(dirname "$0")/.."

[ -f certs/server.crt ] || bash tool/certs.sh certs

export PORT="${PORT:-8443}"
export HTTP_REDIRECT_PORT="${HTTP_REDIRECT_PORT:-8080}"
export TLS_CERT=certs/server.crt TLS_KEY=certs/server.key
export PUBLIC_URL="${PUBLIC_URL:-https://localhost:$PORT}"
export LOG_FORMAT="${LOG_FORMAT:-json}"
export BACKUP_DIR="${BACKUP_DIR:-data/backups}"
export WEBHOOKS_ALLOW_LOCALHOST="${WEBHOOKS_ALLOW_LOCALHOST:-true}" # ćwiczenia

exec dart run bin/server.dart
```

Przebieg przez wszystkie warstwy (fragmenty, nagłówki `date`, `x-request-id`, `server-timing`, `etag` i `content-length` pominięte):

```
$ bash tool/start_https.sh &
$ curl -sI http://localhost:8080/api/info
HTTP/1.1 308 Status 308
location: https://localhost:8443/api/info
$ curl -sI --cacert certs/ca.crt https://localhost:8443/api/info
HTTP/1.1 200 OK
vary: origin
strict-transport-security: max-age=31536000
referrer-policy: no-referrer
x-frame-options: SAMEORIGIN
content-type: application/json; charset=utf-8
x-xss-protection: 0
x-content-type-options: nosniff
content-security-policy: default-src 'none'; frame-ancestors 'none'
$ openssl s_client -connect localhost:8443 -CAfile certs/ca.crt
Protocol: TLSv1.3
Verify return code: 0 (ok)
```

Klient z opcjami `--server https://localhost:8443 --ca certs/ca.crt`, po rejestracji, potwierdzeniu e-maila i zalogowaniu Ali i Olka:

```
[ala] $ taskboard_client project-add Dom
Utworzono projekt 1: Dom
[ala] $ taskboard_client member-add 1 olek@example.com editor
olek@example.com ma teraz rolę editor
[ala] $ taskboard_client task-add 1 Mleko
1	[ ] Mleko  v1
[ala] $ taskboard_client attach 1 paragon.png
Dołączono 1ac50d4e-paragon.png (70 B)
[olek] $ taskboard_client task-done 1
1	[x] Mleko  v2
[olek] $ taskboard_client task-add 1 Chleb
2	[ ] Chleb  v1
```

W tym czasie `watch 1` Ali przez `wss://`:

```
Obserwuję projekt 1 (ostatnie zdarzenie: 1)
#2 updated zadanie 1: Mleko [x]
#3 created zadanie 2: Chleb [ ]
```

Sesje i aktywność na koncie Ali, a na koniec porządne zamknięcie serwera:

```
[ala] $ taskboard_client sessions
* 1	laptop	ostatnio: 2026-12-03T22:43:36.421032Z
[ala] $ taskboard_client activity
2026-12-03T22:43:37.298855Z  member.set  project:1  z 127.0.0.1
2026-12-03T22:43:36.420428Z  login.succeeded  z 127.0.0.1
$ kill -TERM <pid>
{"time":"2026-12-03T22:43:40.861089Z","level":"info","msg":"shutdown","signal":"SIGTERM"}
{"time":"2026-12-03T22:43:40.864428Z","level":"info","msg":"stopped"}
```

`308 Status 308`: ten sam brak opisu w `dart:io` co przy `422` i `426`. Przeglądarki i klienci kierują się liczbą.

## 4. Kontrakt API w obie strony

Specyfikacja OpenAPI powstała w module 2.4, a test pilnował, żeby każda operacja ze specyfikacji istniała w routerze. Nie pilnował odwrotnego kierunku i przez sekcje 4–8 przybyło tras, których nikt nie dopisał do dokumentacji. Żeby to sprawdzić, test musi znać listę wszystkich tras serwera. `shelf_router` jej nie udostępnia, ale prawie każda trasa przechodzi przez naszą metodę `methods()` z modułu 1.3. Wystarczy, że przy rejestracji zapisze metodę i ścieżkę w zbiorze `registeredRoutes`:

Plik `packages/taskboard_server/lib/src/http/routing.dart`:

```diff
 import 'package:shelf_router/shelf_router.dart';
 
+/// Wszystkie trasy zarejestrowane przez [MethodRouting.methods]: metoda
+/// i ścieżka względem routera. Test specyfikacji OpenAPI (moduł 9.1)
+/// sprawdza, że każda z nich jest udokumentowana.
+final registeredRoutes = <(String, String)>{};
+
 extension MethodRouting on Router {
@@ methods(...) @@
   void methods(String route, Map<String, Function> handlers) {
-    handlers.forEach((method, handler) => add(method, route, handler));
+    handlers.forEach((method, handler) {
+      registeredRoutes.add((method, route));
+      add(method, route, handler);
+    });
     final allowed = {
```

Rejestr jest zmienną globalną i tylko rośnie. Każde zbudowanie handlera dopisuje do niego te same trasy jeszcze raz, ale zbiór (`Set` rekordów) pomija powtórzenia. Ścieżki są zapisane względem routera, w składni `shelf_router` (`/projects/<id|[0-9]{1,18}>/tasks`), więc test zamienia je na zapis OpenAPI. Trasy dodane z pominięciem `methods()`, np. przez `router.get`, do rejestru nie trafią. To jeszcze jeden powód, żeby nowe trasy dodawać zawsze przez `methods()` (ćwiczenie 2).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/routing.dart</code> (24 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/routing.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';

/// Wszystkie trasy zarejestrowane przez [MethodRouting.methods]: metoda
/// i ścieżka względem routera. Test specyfikacji OpenAPI (moduł 9.1)
/// sprawdza, że każda z nich jest udokumentowana.
final registeredRoutes = <(String, String)>{};

extension MethodRouting on Router {
  /// Rejestruje handlery dla [route] według metody HTTP. Na pozostałe metody
  /// odpowiada `405 Method Not Allowed` z listą dozwolonych w nagłówku `allow`.
  void methods(String route, Map<String, Function> handlers) {
    handlers.forEach((method, handler) {
      registeredRoutes.add((method, route));
      add(method, route, handler);
    });
    final allowed = {
      ...handlers.keys,
      if (handlers.containsKey('GET')) 'HEAD',
    }.join(', ');
    all(route, (Request request) => Response(405, headers: {'allow': allowed}));
  }
}
```

</details>

Nowy test (pokazany niżej, w `openapi_test.dart`) na specyfikacji sprzed tego modułu:

```
  Expected: empty
    Actual: [
              'GET /api/devices',
              'POST /api/devices',
              'DELETE /api/devices/{id}',
              'GET /api/tasks/{id}/attachments',
              'POST /api/tasks/{id}/attachments',
              'GET /api/tasks/{id}/attachments/{name}',
              'GET /api/tasks/{id}/attachments/{name}/thumbnail',
              'GET /api/projects/{id}/events',
              'GET /api/projects/{id}/changes',
              'POST /api/auth/logout-all',
              'GET /api/info',
              'GET /api/live',
              'GET /api/openapi.json',
              'GET /api/audit',
              'POST /api/auth/verify-email',
              'POST /api/auth/password-reset',
              'POST /api/auth/password-reset/confirm'
            ]
```

17 operacji bez dokumentacji. Aplikacja, która powstawałaby na podstawie specyfikacji (np. generowany klient), nie wiedziałaby o synchronizacji, urządzeniach ani załącznikach. Uzupełniona specyfikacja opisuje też odpowiedzi inne niż JSON: strumień SSE, pliki, miniatury i przejście na WebSocket.

### Uzupełniona specyfikacja

Zmiana w `openapi.dart` to ponad dwieście nowych linii, prawie same nowe wpisy, więc zamiast diffu przejdźmy przez nie po kolei. Są trzy grupy:

- **brakujące ścieżki**: zdrowie i gotowość, `info`, sama specyfikacja, kanał na żywo, potwierdzanie e-maila i reset hasła, `logout-all`, log audytowy, urządzenia, synchronizacja, SSE i załączniki,
- **nowe schematy** w `components`: `TokenConfirmation`, `PasswordResetRequest`, `AuditEntry`, `Device`, `NewDevice`, `DeviceRegistration`, `Attachment`, `ProjectChanges`,
- **dwa nowe parametry** funkcji pomocniczej `_op`, potrzebne dla odpowiedzi i treści innych niż JSON.

Trasy publiczne mają `public: true`, co daje `security: []`, czyli wyjątek od domyślnego wymogu tokenu. Opis `info` mówi wprost, które pola są zawsze, a `minAppVersion` zostawia jako opcjonalne, bo serwer podaje je tylko przy ustawionym `MIN_APP_VERSION` (moduł 6.1):

```dart nocheck
    infoPath: {
      'get': _op(
        'Wersja API, czas serwera i minimalna wersja aplikacji',
        ok: _object(
          {
            'apiVersion': _int,
            'serverTime': _dateTime,
            'minAppVersion': _string,
          },
          required: ['apiVersion', 'serverTime'],
        ),
        public: true,
      ),
    },
```

OpenAPI nie umie opisać protokołu WebSocket. Specyfikacja może jednak powiedzieć, że trasa istnieje, odpowiada `101 Switching Protocols` i gdzie szukać opisu wiadomości. Do takich odpowiedzi służy nowy parametr `raw`: gotowe wpisy `responses`, wstawiane bez zmian:

```dart nocheck
    '$apiPrefix/live': {
      'get': _op(
        'Kanał na żywo: WebSocket (101 Switching Protocols); protokół '
        'wiadomości w taskboard_shared/lib/src/live/messages.dart',
        raw: {
          '101': {'description': 'Połączenie WebSocket'},
        },
        errors: [400, 403],
        public: true,
      ),
    },
```

Tak samo `raw` opisuje strumień SSE (`text/event-stream`), treść załącznika (`application/octet-stream`) i miniaturę (`image/jpeg`). Wysyłanie załącznika to z kolei treść `multipart/form-data` z polem `file`, a nie JSON, więc dochodzi parametr `multipart`:

```dart nocheck
      'post': _op(
        'Dołączenie pliku (obraz albo PDF) w polu file',
        multipart: true,
        created: 'Attachment',
        errors: [400, 404, 413, 415, 422],
      ),
```

Obie opcje obsługuje `_op`. Jedna zmiana w istniejącym kodzie jest łatwa do przeoczenia: odpowiedź `204 Bez treści` była dotąd domyślna dla operacji bez `ok`, `created` i `accepted`. Operacja z `raw` ma własne odpowiedzi, więc `204` nie może jej zostać dopisane:

```diff
   bool public = false,
+  bool multipart = false,
+  Map<String, Object?> raw = const {},
 }) {
@@ … @@
     'responses': {
+      ...raw,
       if (ok != null) '200': {'description': 'OK', ...json(ok)},
@@ … @@
-      if (ok == null && created == null && !accepted)
+      if (ok == null && created == null && !accepted && raw.isEmpty)
         '204': {'description': 'Bez treści'},
```

Schemat `ProjectChanges` opisuje odpowiedź synchronizacji (moduł 6.2). Elementy `changes` to wiadomości `taskChanged` z kanału na żywo. Specyfikacja nie powtarza ich budowy, tylko odsyła do protokołu opisem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/openapi.dart</code> (517 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/openapi.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Specyfikacja API w formacie OpenAPI 3.1, serwowana pod
/// `/api/openapi.json`. Testy pilnują, żeby zgadzała się z routerem
/// i z modelami.
Map<String, Object?> openApiSpec() => {
  'openapi': '3.1.0',
  'info': {'title': 'Tablica zadań', 'version': '$apiVersion'},
  // Domyślnie każda operacja wymaga tokenu; publiczne mają `security: []`.
  'security': [
    {'bearer': <String>[]},
  ],
  'paths': {
    healthPath: {
      'get': _op(
        'Proces żyje (liveness)',
        ok: _object({'status': _string, 'apiVersion': _int}),
        public: true,
      ),
    },
    '/ready': {
      'get': _op(
        'Gotowość do przyjmowania ruchu (readiness); 503 przy zamykaniu',
        ok: _object({'status': _string, 'pendingNotifications': _int}),
        public: true,
      ),
    },
    infoPath: {
      'get': _op(
        'Wersja API, czas serwera i minimalna wersja aplikacji',
        ok: _object(
          {
            'apiVersion': _int,
            'serverTime': _dateTime,
            'minAppVersion': _string,
          },
          required: ['apiVersion', 'serverTime'],
        ),
        public: true,
      ),
    },
    '$apiPrefix/openapi.json': {
      'get': _op('Ta specyfikacja', ok: {'type': 'object'}, public: true),
    },
    '$apiPrefix/live': {
      'get': _op(
        'Kanał na żywo: WebSocket (101 Switching Protocols); protokół '
        'wiadomości w taskboard_shared/lib/src/live/messages.dart',
        raw: {
          '101': {'description': 'Połączenie WebSocket'},
        },
        errors: [400, 403],
        public: true,
      ),
    },
    '$apiPrefix/auth/register': {
      'post': _op(
        'Rejestracja (odpowiedź taka sama dla zajętego adresu)',
        body: 'Credentials',
        accepted: true,
        errors: [422],
        public: true,
      ),
    },
    '$apiPrefix/auth/login': {
      'post': _op(
        'Logowanie: para tokenów',
        body: 'LoginRequest',
        ok: _ref('TokenPair'),
        errors: [401, 422, 429],
        public: true,
      ),
    },
    '$apiPrefix/auth/refresh': {
      'post': _op(
        'Nowa para tokenów za token odświeżania',
        body: 'RefreshRequest',
        ok: _ref('TokenPair'),
        errors: [401],
        public: true,
      ),
    },
    '$apiPrefix/auth/verify-email': {
      'post': _op(
        'Potwierdzenie adresu e-mail tokenem z wiadomości',
        body: 'TokenConfirmation',
        errors: [400, 422],
        public: true,
      ),
    },
    '$apiPrefix/auth/password-reset': {
      'post': _op(
        'Link do resetu hasła (odpowiedź taka sama dla nieznanego adresu)',
        body: 'PasswordResetRequest',
        accepted: true,
        errors: [422],
        public: true,
      ),
    },
    '$apiPrefix/auth/password-reset/confirm': {
      'post': _op(
        'Nowe hasło z tokenem z wiadomości',
        body: 'TokenConfirmation',
        errors: [400, 422],
        public: true,
      ),
    },
    '$apiPrefix/auth/logout': {
      'post': _op('Wylogowanie tego urządzenia', errors: [401]),
    },
    '$apiPrefix/auth/logout-all': {
      'post': _op('Wylogowanie wszystkich urządzeń', errors: [401]),
    },
    '$apiPrefix/audit': {
      'get': _op(
        'Ostatnia aktywność na koncie (log audytowy)',
        ok: _arrayOf('AuditEntry'),
        errors: [401],
      ),
    },
    '$apiPrefix/devices': {
      'get': _op('Urządzenia do powiadomień', ok: _arrayOf('Device')),
      'post': _op(
        'Rejestracja urządzenia; sekret tylko w tej odpowiedzi',
        body: 'NewDevice',
        created: 'DeviceRegistration',
        errors: [422],
      ),
    },
    '$apiPrefix/devices/{id}': {
      'parameters': [_idParam],
      'delete': _op('Wyrejestrowanie urządzenia', errors: [404]),
    },
    '$apiPrefix/auth/sessions': {
      'get': _op(
        'Zalogowane urządzenia',
        ok: _arrayOf('SessionInfo'),
        errors: [401],
      ),
    },
    '$apiPrefix/auth/sessions/{id}': {
      'parameters': [_idParam],
      'delete': _op('Wylogowanie wskazanego urządzenia', errors: [401, 404]),
    },
    '$apiPrefix/projects': {
      'get': _op('Lista projektów', ok: _arrayOf('Project')),
      'post': _op(
        'Nowy projekt',
        body: 'NewProject',
        created: 'Project',
        errors: [422],
      ),
    },
    '$apiPrefix/projects/{id}': {
      'parameters': [_idParam],
      'get': _op('Jeden projekt', ok: _ref('Project'), errors: [404]),
      'delete': _op(
        'Usunięcie projektu z zadaniami (właściciel)',
        errors: [403, 404],
      ),
    },
    '$apiPrefix/projects/{id}/members': {
      'parameters': [_idParam],
      'get': _op('Członkowie projektu', ok: _arrayOf('Member'), errors: [404]),
      'post': _op(
        'Dodanie członka albo zmiana roli (właściciel)',
        body: 'MemberRequest',
        ok: _ref('Member'),
        errors: [403, 404, 409, 422],
      ),
    },
    '$apiPrefix/projects/{id}/members/{userId}': {
      'parameters': [
        _idParam,
        {'name': 'userId', 'in': 'path', 'required': true, 'schema': _int},
      ],
      'delete': _op(
        'Usunięcie członka (właściciel) albo odejście z projektu',
        errors: [403, 404, 409],
      ),
    },
    '$apiPrefix/projects/{id}/changes': {
      'parameters': [_idParam],
      'get': _op(
        'Synchronizacja: zmiany od numeru since albo pełny stan',
        params: [
          _query('since', {'type': 'integer', 'minimum': 0}),
        ],
        ok: _ref('ProjectChanges'),
        errors: [400, 404],
      ),
    },
    '$apiPrefix/projects/{id}/events': {
      'parameters': [_idParam],
      'get': _op(
        'Zmiany na żywo jako Server-Sent Events; wznowienie: Last-Event-ID',
        raw: {
          '200': {
            'description': 'Strumień zdarzeń bez końca',
            'content': {
              'text/event-stream': {
                'schema': {'type': 'string'},
              },
            },
          },
        },
        errors: [400, 404],
      ),
    },
    '$apiPrefix/projects/{id}/tasks': {
      'parameters': [_idParam],
      'get': _op(
        'Zadania projektu, stronicowane kursorem',
        params: [
          _query('done', {'type': 'boolean'}),
          _query('q', {'type': 'string', 'maxLength': 100}),
          _query('cursor', {'type': 'string'}),
          _query('limit', {'type': 'integer', 'minimum': 1, 'maximum': 100}),
        ],
        ok: _ref('TaskPage'),
        errors: [400, 404],
      ),
      'post': _op(
        'Nowe zadanie',
        body: 'NewTask',
        created: 'Task',
        errors: [404, 422],
      ),
    },
    '$apiPrefix/tasks/{id}': {
      'parameters': [_idParam],
      'get': _op('Jedno zadanie', ok: _ref('Task'), errors: [404]),
      'patch': _op(
        'Zmiana części pól zadania',
        body: 'TaskPatch',
        ok: _ref('Task'),
        errors: [404, 409, 422],
      ),
      'delete': _op('Usunięcie zadania', errors: [404]),
    },
    '$apiPrefix/tasks/{id}/attachments': {
      'parameters': [_idParam],
      'get': _op('Załączniki zadania', ok: _arrayOf('Attachment')),
      'post': _op(
        'Dołączenie pliku (obraz albo PDF) w polu file',
        multipart: true,
        created: 'Attachment',
        errors: [400, 404, 413, 415, 422],
      ),
    },
    '$apiPrefix/tasks/{id}/attachments/{name}': {
      'parameters': [_idParam, _nameParam],
      'get': _op(
        'Treść załącznika',
        raw: {
          '200': {
            'description': 'Plik',
            'content': {
              'application/octet-stream': {
                'schema': {'type': 'string', 'format': 'binary'},
              },
            },
          },
        },
        errors: [404],
      ),
    },
    '$apiPrefix/tasks/{id}/attachments/{name}/thumbnail': {
      'parameters': [_idParam, _nameParam],
      'get': _op(
        'Miniatura obrazu (JPEG)',
        raw: {
          '200': {
            'description': 'Miniatura',
            'content': {
              'image/jpeg': {
                'schema': {'type': 'string', 'format': 'binary'},
              },
            },
          },
        },
        errors: [404],
      ),
    },
  },
  'components': {
    'securitySchemes': {
      'bearer': {'type': 'http', 'scheme': 'bearer', 'bearerFormat': 'JWT'},
    },
    'schemas': {
      'Credentials': _object({'email': _string, 'password': _string}),
      'LoginRequest': _object(
        {'email': _string, 'password': _string, 'device': _string},
        required: ['email', 'password'],
      ),
      'RefreshRequest': _object({'refreshToken': _string}),
      'TokenPair': _object({
        'tokenType': _string,
        'accessToken': _string,
        'refreshToken': _string,
        'expiresIn': _int,
      }),
      'SessionInfo': _object({
        'id': _int,
        'device': _string,
        'createdAt': _dateTime,
        'lastUsedAt': _dateTime,
        'current': {'type': 'boolean'},
      }),
      'Project': _object({
        'id': _int,
        'name': _string,
        'createdAt': _dateTime,
        'role': _role,
      }),
      'Member': _object({'userId': _int, 'email': _string, 'role': _role}),
      'MemberRequest': _object({'email': _string, 'role': _role}),
      'NewProject': _object({
        'name': {..._string, 'maxLength': maxProjectNameLength},
      }),
      'Task': _object({
        'id': _int,
        'projectId': _int,
        'title': _string,
        'done': {'type': 'boolean'},
        'due': {
          'type': ['string', 'null'],
          'format': 'date-time',
        },
        'version': _int,
        'updatedAt': _dateTime,
      }),
      'NewTask': _object(
        {
          'title': {..._string, 'maxLength': maxTaskTitleLength},
          'due': _dateTime,
        },
        required: ['title'],
      ),
      'TaskPatch': _object({
        'title': {..._string, 'maxLength': maxTaskTitleLength},
        'done': {'type': 'boolean'},
        'due': {
          'type': ['string', 'null'],
          'format': 'date-time',
          'description': 'null usuwa termin, brak pola = bez zmian',
        },
        'version': {
          ..._int,
          'description': 'wersja, którą klient widział; inna aktualna = 409',
        },
      }, required: []),
      'TaskPage': _object({
        'items': _arrayOf('Task'),
        'nextCursor': {
          'type': ['string', 'null'],
        },
      }),
      'TokenConfirmation': _object(
        {'token': _string, 'password': _string},
        required: ['token'],
      ),
      'PasswordResetRequest': _object({'email': _string}),
      'AuditEntry': _object(
        {'at': _dateTime, 'action': _string, 'target': _string, 'ip': _string},
        required: ['at', 'action'],
      ),
      'Device': _object({
        'id': _int,
        'kind': _deviceKind,
        'address': _string,
        'createdAt': _dateTime,
      }),
      'NewDevice': _object(
        {'kind': _deviceKind, 'address': _string},
        required: ['kind'],
      ),
      'DeviceRegistration': _object({
        'device': _ref('Device'),
        'secret': _string,
      }),
      'Attachment': _object({
        'name': _string,
        'size': _int,
        'contentType': _string,
        'hasThumbnail': {'type': 'boolean'},
      }),
      'ProjectChanges': _object(
        {
          'lastSeq': _int,
          'snapshot': _arrayOf('Task'),
          'changes': {
            'type': 'array',
            'items': {
              'type': 'object',
              'description': 'wiadomość taskChanged z kanału na żywo',
            },
          },
          'hasMore': {'type': 'boolean'},
        },
        required: ['lastSeq'],
      ),
      'Problem': _object(
        {
          'type': _string,
          'title': _string,
          'status': _int,
          'detail': _string,
          'errors': {
            'type': 'array',
            'items': _object({'field': _string, 'message': _string}),
          },
          'requestId': _string,
        },
        required: ['title', 'status'],
      ),
    },
  },
};

const _int = {'type': 'integer'};
const _role = {
  'type': 'string',
  'enum': ['viewer', 'editor', 'owner'],
};
const _string = {'type': 'string'};
const _dateTime = {'type': 'string', 'format': 'date-time'};

const _idParam = {'name': 'id', 'in': 'path', 'required': true, 'schema': _int};
const _nameParam = {
  'name': 'name',
  'in': 'path',
  'required': true,
  'schema': _string,
};
const _deviceKind = {
  'type': 'string',
  'enum': ['webhook', 'file'],
};

Map<String, Object?> _ref(String schema) => {
  r'$ref': '#/components/schemas/$schema',
};

Map<String, Object?> _arrayOf(String schema) => {
  'type': 'array',
  'items': _ref(schema),
};

Map<String, Object?> _query(String name, Map<String, Object?> schema) => {
  'name': name,
  'in': 'query',
  'schema': schema,
};

/// Obiekt JSON; domyślnie wszystkie pola są wymagane.
Map<String, Object?> _object(
  Map<String, Object?> properties, {
  List<String>? required,
}) => {
  'type': 'object',
  'properties': properties,
  'required': required ?? properties.keys.toList(),
};

Map<String, Object?> _op(
  String summary, {
  List<Map<String, Object?>> params = const [],
  String? body,
  Map<String, Object?>? ok,
  String? created,
  bool accepted = false,
  List<int> errors = const [],
  bool public = false,
  bool multipart = false,
  Map<String, Object?> raw = const {},
}) {
  Map<String, Object?> json(Object? schema) => {
    'content': {
      'application/json': {'schema': schema},
    },
  };
  return {
    'summary': summary,
    if (public) 'security': <Object>[],
    if (params.isNotEmpty) 'parameters': params,
    if (body != null) 'requestBody': {'required': true, ...json(_ref(body))},
    if (multipart)
      'requestBody': {
        'required': true,
        'content': {
          'multipart/form-data': {
            'schema': _object({
              'file': {'type': 'string', 'format': 'binary'},
            }),
          },
        },
      },
    'responses': {
      ...raw,
      if (ok != null) '200': {'description': 'OK', ...json(ok)},
      if (created != null)
        '201': {'description': 'Utworzono', ...json(_ref(created))},
      if (accepted) '202': {'description': 'Przyjęto'},
      if (ok == null && created == null && !accepted && raw.isEmpty)
        '204': {'description': 'Bez treści'},
      for (final status in errors)
        '$status': {
          'description': 'Błąd',
          'content': {
            problemContentType: {'schema': _ref('Problem')},
          },
        },
    },
  };
}
```

</details>

### Testy w obie strony

`testHandler` dostaje domyślnie `Readiness`, żeby `/ready` istniało w testach tak jak w serwerze:

Plik `packages/taskboard_server/test/helpers.dart`:

```diff
     audit: AuditLog(database),
-    readiness: readiness,
+    readiness: readiness ?? Readiness(database),
   );
```

`buildHandler` dodaje trasę `/ready` tylko wtedy, gdy dostanie obiekt `Readiness` (moduł 8.1). Bez tej zmiany test „każda operacja ze specyfikacji istnieje w routerze” nie znalazłby nowo udokumentowanego `/ready`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (124 linii)</summary>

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
  NotificationOutbox? notifications,
  bool allowLocalhostWebhooks = false,
  Logger? logger,
  Readiness? readiness,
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
    idempotencyDb: database,
    devices: DeviceStore(database),
    notifications: notifications,
    allowLocalhostWebhooks: allowLocalhostWebhooks,
    // Testy nie zaśmiecają wyjścia logiem każdego żądania.
    logger: logger ?? Logger.silent(),
    audit: AuditLog(database),
    readiness: readiness ?? Readiness(database),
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

W `openapi_test.dart` dochodzi test drugiego kierunku i sprawdzanie pól nowych schematów:

Plik `packages/taskboard_server/test/openapi_test.dart`:

```diff
 import 'package:shelf/shelf.dart';
+import 'package:taskboard_server/src/http/routing.dart';
 import 'package:taskboard_server/src/openapi.dart';
@@ … @@
     }
   });
 
+  test('każda trasa routera jest w specyfikacji', () {
+    testHandler(); // buduje router, a `methods` zapisuje trasy w rejestrze
+    final documented = {
+      for (final MapEntry(key: path, value: item) in paths.entries)
+        for (final method in (item as Map).keys.where((k) => k != 'parameters'))
+          '${method.toUpperCase()} $path',
+    };
+    // '/projects/<id|[0-9]{1,18}>/tasks' → '/api/projects/{id}/tasks'
+    final undocumented = [
+      for (final (method, route) in registeredRoutes)
+        if ('$method $apiPrefix${route.replaceAllMapped(RegExp(r'<(\w+)(\|[^>]*)?>'), (m) => '{${m[1]}}')}'
+            case final operation when !documented.contains(operation))
+          operation,
+    ];
+    expect(registeredRoutes, isNotEmpty);
+    expect(undocumented, isEmpty);
+  });
+
   test('schematy mają dokładnie pola z toJson()', () {
@@ … @@
     expect(
+      propertiesOf('Attachment'),
+      const Attachment(
+        name: 'a.png',
+        size: 1,
+        contentType: 'image/png',
+        hasThumbnail: true,
+      ).toJson().keys.toSet(),
+    );
+    final device = Device(
+      id: 1,
+      kind: DeviceKind.webhook,
+      address: 'https://example.com',
+      createdAt: DateTime.utc(2026),
+    );
+    expect(propertiesOf('Device'), device.toJson().keys.toSet());
+    expect(
+      propertiesOf('DeviceRegistration'),
+      DeviceRegistration(device, 's').toJson().keys.toSet(),
+    );
+    expect(
+      propertiesOf('TokenConfirmation'),
+      const TokenConfirmation('t', password: 'p').toJson().keys.toSet(),
+    );
+    expect(
       propertiesOf('TaskPatch'),
```

Test zbiera wszystkie udokumentowane operacje w zbiór napisów `METODA ścieżka`, a każdą trasę z rejestru zamienia na ten sam zapis: dokleja prefiks `/api` i zastępuje parametr `<id|[0-9]{1,18}>` zapisem `{id}`. Wzorzec `if (... case final operation when ...)` w kolekcji wylicza napis raz i od razu go filtruje. Pusty rejestr też byłby błędem, stąd `expect(registeredRoutes, isNotEmpty)`: bez niego test przeszedłby, gdyby router w ogóle nie został zbudowany.

Pełny plik zawiera też wcześniejsze zmiany tego testu, opisane w modułach 2.5, 3.4, 4.3 i 4.5: `testHandler` i `loggedInHandler` zamiast `buildHandler`, podstawianie dowolnych parametrów ścieżki, `role` w projekcie i `version` w `TaskPatch`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/openapi_test.dart</code> (170 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/openapi_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/src/http/routing.dart';
import 'package:taskboard_server/src/openapi.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  final spec = openApiSpec();
  final paths = spec['paths'] as Map<String, Object?>;
  final schemas =
      (spec['components'] as Map)['schemas'] as Map<String, Object?>;

  Set<String> propertiesOf(String schema) =>
      ((schemas[schema] as Map)['properties'] as Map).keys.toSet().cast();

  group('każda operacja ze specyfikacji istnieje w routerze', () {
    late Handler handler;
    setUpAll(() async => handler = await loggedInHandler());
    for (final MapEntry(key: path, value: item) in paths.entries) {
      for (final method in (item as Map).keys.where((k) => k != 'parameters')) {
        test('${method.toUpperCase()} $path', () async {
          final response = await handler(
            Request(
              method.toUpperCase(),
              Uri.parse(
                'http://localhost${path.replaceAll(RegExp(r'\{\w+\}'), '1')}',
              ),
            ),
          );
          final body = await response.readAsString();
          // Trasa istnieje, jeśli nie dostaliśmy 405 ani 404 „nie ma
          // takiego zasobu API” (404 „nie ma projektu 1” jest w porządku).
          expect(response.statusCode, isNot(405));
          expect(body, isNot(contains('Nie ma takiego zasobu API')));
        });
      }
    }
  });

  test('każda trasa routera jest w specyfikacji', () {
    testHandler(); // buduje router, a `methods` zapisuje trasy w rejestrze
    final documented = {
      for (final MapEntry(key: path, value: item) in paths.entries)
        for (final method in (item as Map).keys.where((k) => k != 'parameters'))
          '${method.toUpperCase()} $path',
    };
    // '/projects/<id|[0-9]{1,18}>/tasks' → '/api/projects/{id}/tasks'
    final undocumented = [
      for (final (method, route) in registeredRoutes)
        if ('$method $apiPrefix${route.replaceAllMapped(RegExp(r'<(\w+)(\|[^>]*)?>'), (m) => '{${m[1]}}')}'
            case final operation when !documented.contains(operation))
          operation,
    ];
    expect(registeredRoutes, isNotEmpty);
    expect(undocumented, isEmpty);
  });

  test('schematy mają dokładnie pola z toJson()', () {
    final task = Task(
      id: 1,
      projectId: 1,
      title: 't',
      done: false,
      due: DateTime.utc(2026),
      version: 1,
      updatedAt: DateTime.utc(2026),
    );
    final project = Project(
      id: 1,
      name: 'p',
      createdAt: DateTime.utc(2026),
      role: ProjectRole.owner,
    );
    const problem = Problem(
      title: 't',
      status: 422,
      detail: 'd',
      errors: [FieldError('f', 'm')],
      requestId: 'r',
    );
    expect(propertiesOf('Task'), task.toJson().keys.toSet());
    expect(propertiesOf('Project'), project.toJson().keys.toSet());
    expect(propertiesOf('Problem'), problem.toJson().keys.toSet());
    expect(
      propertiesOf('Member'),
      const Member(
        userId: 1,
        email: 'e',
        role: ProjectRole.viewer,
      ).toJson().keys.toSet(),
    );
    expect(
      propertiesOf('TokenPair'),
      const TokenPair(
        accessToken: 'a',
        refreshToken: 'r',
        expiresIn: 1,
      ).toJson().keys.toSet(),
    );
    expect(
      propertiesOf('SessionInfo'),
      SessionInfo(
        id: 1,
        device: 'd',
        createdAt: DateTime.utc(2026),
        lastUsedAt: DateTime.utc(2026),
        current: true,
      ).toJson().keys.toSet(),
    );
    expect(
      propertiesOf('LoginRequest'),
      const LoginRequest(Credentials(email: 'e', password: 'p'))
          .toJson()
          .keys
          .toSet(),
    );
    expect(
      propertiesOf('NewTask'),
      NewTask(title: 't', due: DateTime.utc(2026)).toJson().keys.toSet(),
    );
    expect(
      propertiesOf('Attachment'),
      const Attachment(
        name: 'a.png',
        size: 1,
        contentType: 'image/png',
        hasThumbnail: true,
      ).toJson().keys.toSet(),
    );
    final device = Device(
      id: 1,
      kind: DeviceKind.webhook,
      address: 'https://example.com',
      createdAt: DateTime.utc(2026),
    );
    expect(propertiesOf('Device'), device.toJson().keys.toSet());
    expect(
      propertiesOf('DeviceRegistration'),
      DeviceRegistration(device, 's').toJson().keys.toSet(),
    );
    expect(
      propertiesOf('TokenConfirmation'),
      const TokenConfirmation('t', password: 'p').toJson().keys.toSet(),
    );
    expect(
      propertiesOf('TaskPatch'),
      const TaskPatch(
        title: 't',
        done: true,
        due: (value: null),
        version: 1,
      ).toJson().keys.toSet(),
    );
  });

  test('specyfikacja jest dostępna pod /api/openapi.json', () async {
    final handler = testHandler();
    final response = await handler(
      Request('GET', Uri.parse('http://localhost/api/openapi.json')),
    );
    expect(response.statusCode, 200);
    final json = jsonDecode(await response.readAsString()) as Map;
    expect(json['openapi'], '3.1.0');
  });
}
```

</details>

## 5. Lista kontrolna bezpieczeństwa

| Zagrożenie | Ochrona | Moduł | Sprawdzane w |
|------------|---------|-------|--------------|
| Podsłuch, podmiana treści | TLS 1.3, przekierowanie z HTTP, HSTS | 4.1, 4.6 | `tls_test` |
| Wyciek bazy → hasła | Argon2id w formacie PHC, podnoszenie parametrów | 4.2 | `accounts_test` |
| Zgadywanie haseł | blokada na konto i adres, `429` z `Retry-After` | 4.2 | `login_api_test` |
| Sprawdzanie, czy konto istnieje | te same odpowiedzi i ten sam czas | 4.2 | `accounts_test`, `auth_api_test` |
| Kradzież tokenu | krótki token dostępu, rotacja tokenu odświeżania, wykrycie ponownego użycia | 4.3 | `tokens_test` |
| Wylogowanie nie działa | sesje w bazie, zamknięcie połączeń na żywo | 4.3, 5.3 | `tokens_test`, `hub_test` |
| Fałszywy token dostawcy | weryfikacja `iss`, `aud`, `exp`, podpisu i algorytmu | 4.4 | `oidc_test` |
| Dostęp do cudzych danych (IDOR) | rola przy każdej operacji, `404` dla obcych | 4.5 | `authorization_test` |
| Złośliwe dane | walidacja, limity rozmiaru, typ treści | 2.3, 2.5 | `errors_test`, `validation_test` |
| SQL injection | wyłącznie parametry, cytowanie zapytań FTS | 3.1, 3.5 | `search_test` |
| XSS, clickjacking | tylko JSON, CSP, `X-Frame-Options`, `nosniff` | 4.6 | `hardening_test` |
| CSRF | tokeny w nagłówku, nie w ciasteczkach; CORS z listą originów | 4.6 | `hardening_test` |
| Zalanie żądaniami | limit na adres, limit rozmiaru treści | 4.6 | `hardening_test` |
| Złośliwe pliki | typ z treści (sygnatury), bezpieczne nazwy, limit | 2.5 | `attachments_test` |
| Nieuwierzytelnione WebSockety | uwierzytelnienie pierwszą wiadomością z limitem czasu, `Origin` | 5.3 | `hub_test` |
| SSRF przez webhooki | tylko HTTPS i adresy publiczne, bez przekierowań | 6.4 | `notifications_test` |
| Podrobione webhooki | podpis HMAC z czasem, porównanie w stałym czasie | 6.4 | `webhook_signature_test` |
| Podwójne operacje | klucze idempotencji osobne dla użytkowników | 6.3 | `idempotency_test` |
| Podatna stara aplikacja | minimalna wersja (`426`), także w kanale na żywo | 6.1 | `app_version_test` |
| Brak śladów po incydencie | log audytowy, logi z `requestId` | 8.1 | `observability_test` |
| Sekrety w logach | brak nagłówków i treści w logu | 8.1 | `process_test` |
| Słaby lub ujawniony sekret | `TOKEN_SECRET` ≥ 32 znaki ze zmiennej albo plik `600` | 4.3 | `config_test`, `secret_test` |
| Podszywanie się pod adres IP | `X-Forwarded-For` tylko od zaufanych proxy | 8.3 | `forwarded_test` |
| Utrata danych | `VACUUM INTO` co dobę i przed migracjami, próba odtworzenia | 8.3 | `maintenance_test` |
| Podatne zależności | `dart pub outdated`, ostrzeżenia o podatnościach w `dart pub get` | 4.6 | ręcznie |

Lista nie kończy się na kodzie. W produkcji dochodzą aktualizacje systemu i Darta, zasada najmniejszych uprawnień dla procesu (użytkownik `taskboard`, `ProtectSystem=strict` w module 8.3), szyfrowane kopie poza serwerem i monitorowanie logów audytowych.

## 6. Stan testów

```
00:00 +35: All tests passed!
```

```
00:08 +253: All tests passed!
```

```
00:00 +1: All tests passed!
```

```
00:00 +2: All tests passed!
```

Pokrycie serwera:

```
$ dart run tool/coverage_summary.dart
   0.0%        0/8  lib/src/auth/oidc_setup.dart
  12.5%        1/8  lib/src/auth/mailer.dart
  73.7%      42/57  lib/src/config.dart
  75.0%       9/12  lib/src/observability/health.dart
  80.8%      21/26  lib/src/http/rate_limit.dart
  ...
  95.8%  1884/1966  razem
```

## 7. Ograniczenia

Uczciwa lista tego, czego ten serwer **nie** robi albo robi z kompromisem:

- **Jedna instancja.** SQLite i stan w pamięci (kanał na żywo, limity, blokady logowania) zakładają jeden proces. Moduł 8.2 pokazuje, co się psuje przy wielu.
- **Outbox poza transakcją.** Zmiana zadania i wpis powiadomienia to dwa zapisy. Awaria między nimi gubi powiadomienie (moduł 6.4).
- **Okno w idempotencji.** Awaria między wykonaniem operacji a zapisem odpowiedzi daje po minucie duplikat (moduł 6.3).
- **Ochrona przed SSRF bez rozwiązywania nazw.** Nazwa DNS wskazująca na adres prywatny przejdzie (moduł 6.4).
- **Poczta do plików.** `FileMailer` zastępuje prawdziwy serwer SMTP albo usługę wysyłki.
- **Brak usuwania konta.** RODO daje użytkownikowi prawo do usunięcia danych (ćwiczenie 3).
- **Brak panelu administracyjnego** i ról globalnych: administrator pracuje na bazie i logach.

Każdy z tych punktów to świadoma decyzja na potrzeby nauki, a nie przeoczenie. Moduł 10.1 podpowiada, dokąd iść dalej.

---

## Ściągawka

| Element | Gdzie |
|---------|-------|
| Wspólny kod (modele, walidacja, protokół, klient API, synchronizacja) | `taskboard_shared` |
| Serwer (REST, WebSocket, SSE, SQLite, auth, powiadomienia) | `taskboard_server` |
| Klient wiersza poleceń | `taskboard_client` |
| Lokalny dostawca tożsamości OIDC | `taskboard_idp` |
| Uruchomienie po HTTPS | `bash tool/start_https.sh` |
| Dokumentacja API | `GET /api/openapi.json`, test zgodności w obie strony |
| Testy | `dart test` w każdym pakiecie; `-x integration` dla szybkiego przebiegu |

## Podsumowanie

- Pakiet wspólny trzyma modele, walidację, protokół i logikę klienta w jednym miejscu dla serwera, CLI i aplikacji.
- Kolejność middleware ma znaczenie: adres klienta i numer żądania najpierw, obsługa błędów przed limitami, uwierzytelnienie na końcu.
- Projekt końcowy działa domyślnie po HTTPS, z przekierowaniem, HSTS, logami w JSON i kopiami.
- Dokumentacja API jest sprawdzana testem w obie strony; bez tego przez cztery sekcje rozjechała się z kodem.
- Lista kontrolna wiąże każde zagrożenie z ochroną, modułem i testem.

---

## Ćwiczenia

### Ćwiczenie 1: Zła kolejność (Przewidź wynik)

Co się zepsuje, jeśli w `buildHandler`:

1. `authentication` przenieść przed `errorHandling`,
2. `rateLimit` przenieść za `authentication`, żeby limitować użytkowników, a nie adresy,
3. `requestLog` przenieść przed `requestId`?

<details><summary>Odpowiedź</summary>

1. Zły token rzuca `Unauthorized`, ale żaden `errorHandling` go nie łapie, bo stoi wewnątrz. Wyjątek dociera do `shelf_io`, który odpowiada ogólnym `500 Internal Server Error` bez Problem Details i bez nagłówków CORS. Aplikacja zamiast „zaloguj się ponownie” dostaje błąd serwera.
2. Żądania ze złym tokenem kończą się `401` w `authentication`, zanim dotrą do limitu, więc zgadywanie tokenów nie ma żadnych ograniczeń. A jeśli kluczem limitu ma być użytkownik, żądania anonimowe (logowanie, rejestracja, reset hasła) nie mają klucza i i tak potrzebują limitu po adresie. Limit na użytkownika ma sens jako **dodatkowy**, obok limitu na adres stojącego przed uwierzytelnieniem.
3. Log nie zna jeszcze numeru żądania: pole `requestId` jest puste, a numer z odpowiedzi błędu nie pozwala znaleźć linii w logu.

</details>

### Ćwiczenie 2: Nowy endpoint (Znajdź błąd)

Ktoś dodał eksport projektu:

```dart nocheck
api.get('/projects/<id>/export', (Request request, String id) async {
  final tasks = await repo.listTasks(int.parse(id), limit: 100000);
  final csv = tasks.map((t) => '${t.id},${t.title},${t.done}').join('\n');
  log.info('export', {'user': request.user?.userId, 'csv': csv});
  return Response.ok(csv, headers: {'content-type': 'text/csv'});
});
```

Wskaż co najmniej sześć problemów, odnosząc się do listy kontrolnej.

<details><summary>Odpowiedź</summary>

1. **Brak sprawdzenia roli** (`requireProjectRole`): każdy zalogowany, a przy rejestracji na routerze publicznym nawet niezalogowany, eksportuje dowolny projekt (IDOR).
2. **`api.get` zamiast `methods`:** trasa nie trafi do rejestru, test zgodności z OpenAPI jej nie zauważy, a inne metody dostaną `404` zamiast `405`.
3. **`int.parse` bez wzorca `[0-9]{1,18}` w ścieżce:** `/projects/abc/export` to `500` zamiast `404`.
4. **Treść w logu:** cały eksport (dane użytkowników) trafia do logów.
5. **Brak audytu:** eksport danych to zdarzenie, które warto mieć w `audit_log`.
6. **CSV bez cytowania:** przecinek albo nowa linia w tytule psuje plik, a tytuł zaczynający się od `=` to wstrzyknięcie formuły w arkuszu kalkulacyjnym (*CSV injection*).
7. **`limit: 100000` w pamięci:** duży projekt zajmie dużo pamięci w jednym izolacie; lepszy byłby strumień.
8. **`content-type` bez `charset`:** polskie znaki mogą się zepsuć (moduł 1.1).

</details>

### Ćwiczenie 3: Usunięcie konta (Zadanie)

Zaprojektuj `DELETE /api/account` zgodny z RODO: użytkownik usuwa swoje konto i dane. Co z projektami, których jest jedynym właścicielem, co z projektami współdzielonymi, z logiem audytowym, kopiami zapasowymi i kanałem na żywo?

<details><summary>Propozycja rozwiązania</summary>

- **Potwierdzenie:** wymagane hasło (albo świeże logowanie). Skradziony token dostępu nie powinien wystarczyć do usunięcia konta.
- **Projekty, w których jest jedynym członkiem:** usunięcie razem z zadaniami i załącznikami.
- **Projekty współdzielone, w których jest jedynym właścicielem:** `409` z listą projektów. Najpierw trzeba przekazać własność (moduł 4.5: ostatni właściciel jest chroniony). Automatyczne przekazanie komuś byłoby niespodzianką dla obu stron.
- **Pozostałe członkostwa:** usunięcie; zadania w projektach współdzielonych zostają, bo należą do projektu.
- **Sesje, urządzenia, tokeny, klucze idempotencji:** usunięte kaskadą (`ON DELETE CASCADE` na `users`). Połączenia na żywo: `closeUser`.
- **Log audytowy:** wpisy zostają (obowiązek rozliczalności), ale bez danych osobowych: `user_id` na `NULL` albo identyfikator zastępczy, adres e-mail z `details` usunięty. Wpis `account.deleted` bez danych osobowych.
- **Kopie zapasowe:** usuniętych danych nie wycina się z kopii. Wygasają razem z rotacją (`BACKUP_KEEP`), a polityka prywatności mówi, jak długo. Przy odtwarzaniu kopii trzeba ponownie usunąć konta skasowane w międzyczasie, więc listę usuniętych identyfikatorów warto trzymać osobno.
- **Test:** scenariusz w stylu modułu 7.2. Po usunięciu konta logowanie zwraca `401`, projekty jedynego członka znikają, a w bazie nie ma adresu e-mail (`SELECT` po wszystkich tabelach tekstowych).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Wdrożenie](../08-production/03-wdrozenie.md) · **Następny moduł:** [Podłączenie aplikacji Flutter](02-aplikacja-flutter.md) · [Spis treści](../README.md)
