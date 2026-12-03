---
id: "6.4"
title: "Powiadomienia poza aplikacją"
difficulty: "advanced"
section: "06-apps"
prerequisites:
  - "Idempotencja i ponawianie"
---

# 6.4 Powiadomienia poza aplikacją

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Idempotencja i ponawianie](03-idempotencja.md)
- **Cele nauki:**
  1. Oddzielić wysyłkę powiadomień od obsługi żądania wzorcem *outbox*
  2. Wysyłać w tle z ponawianiem, rosnącymi przerwami i kolejką „martwych” powiadomień
  3. Ukryć kanały (plik, webhook; w produkcji FCM i APNs) za jednym interfejsem `Notifier`
  4. Podpisywać webhooki HMAC i weryfikować podpis po stronie odbiorcy
  5. Chronić serwer przed SSRF, gdy adres docelowy podaje użytkownik

---

## 1. Powiadomienie, gdy aplikacja jest zamknięta

Kanał na żywo (moduły 5.1–5.4) działa tylko wtedy, gdy aplikacja jest otwarta i połączona. Gdy Olek doda zadanie do wspólnej listy, a telefon Ali leży w kieszeni z zamkniętą aplikacją, Ala powinna dostać **powiadomienie systemowe**. Na telefonach dostarcza je system operacyjny: Firebase Cloud Messaging (Android, web) albo Apple Push Notification service (iOS, macOS). Serwer wysyła żądanie do usługi Google'a lub Apple'a, a ta budzi telefon.

Na maszynie do ćwiczeń nie mamy telefonu ani kont w tych usługach, ale mechanika po stronie serwera jest ta sama, niezależnie od kanału:

1. Urządzenie **rejestruje się** i podaje adres. Dla FCM to token urządzenia, dla nas adres webhooka.
2. Zdarzenie w aplikacji (zmiana zadania) **tworzy powiadomienia** dla zainteresowanych urządzeń.
3. Powiadomienia są **wysyłane w tle**, z ponawianiem, bo zewnętrzna usługa bywa wolna albo niedostępna.

Zamiast FCM użyjemy dwóch kanałów, które da się sprawdzić lokalnie: **pliku** na serwerze i **webhooka**, czyli żądania HTTP `POST` pod adres podany przez użytkownika. Webhooki to zresztą pełnoprawny mechanizm produkcyjny, którym serwisy powiadamiają inne serwisy (płatności, repozytoria kodu, komunikatory).

### Co zbudujemy

1. **Uzasadnienie wzorca outbox** (sekcja 2): dlaczego trasa nie powinna wysyłać powiadomień sama.
2. **Rejestrację urządzeń** (sekcja 3): model we wspólnym kodzie, podpis HMAC dla webhooków, ochronę przed SSRF i trasy `/devices`.
3. **Kolejkę i dyspozytora** (sekcja 4): tabelę `notification_outbox`, kanały za interfejsem `Notifier`, wysyłkę w tle z ponawianiem oraz miejsce, w którym zmiana zadania tworzy powiadomienia.
4. **Testy** (sekcja 5) z udawanym kanałem i udawanym czasem.
5. **Odbiornik webhooków w CLI** (sekcja 6) i sprawdzenie całości (sekcja 7).

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Dlaczego nie wysłać od razu?

Najprostsze rozwiązanie wysyła powiadomienie w trasie, zaraz po zapisie zadania:

```dart nocheck
final task = await repo.createTask(projectId, input);
for (final device in await devicesOfMembers(projectId)) {
  await webhooks.send(device, task); // ← tu
}
return jsonResponse(task.toJson(), statusCode: 201);
```

Problemy:

- **Żądanie czeka na wszystkie kanały.** Wolny webhook (10 s limitu czasu) to 10 s czekania na odpowiedź „zadanie dodane”.
- **Błąd kanału to błąd żądania?** Jeśli webhook odpowie `500`, zadanie jest już zapisane. Zwrócić użytkownikowi błąd czy sukces? Oba wyjścia są złe.
- **Brak ponawiania.** Powiadomienie, które się nie udało, przepada.
- **Restart serwera** w trakcie wysyłki gubi wszystko, co jeszcze nie wyszło.

Wzorzec **outbox** rozdziela te sprawy. Obsługa żądania tylko **zapisuje** w bazie, co trzeba wysłać. To szybki zapis do tej samej bazy SQLite. Osobny proces w tle, **dyspozytor**, czyta kolejkę, wysyła i zapisuje wynik. Kolejka jest w bazie, więc przeżywa restart, a każde powiadomienie ma licznik prób i termin następnej.

Tak wygląda to w naszym serwerze. Dyspozytor nie jest osobnym programem: to `NotificationDispatcher` z timerem, działający w tym samym procesie co serwer HTTP:

```mermaid
flowchart TB
    subgraph R["obsługa żądania"]
        T["zapis zadania w tasks"] --> Q["enqueue: wiersz w notification_outbox<br/>dla każdego urządzenia innych członków"]
        Q --> O["odpowiedź 201, bez czekania na wysyłkę"]
    end
    Q -. "onEnqueued: wake" .-> D
    TM["Timer co sekundę"] --> D["NotificationDispatcher: runOnce"]
    D --> DUE["outbox.due: powiadomienia,<br/>na które przyszła pora"]
    DUE --> N["Notifier.send:<br/>WebhookNotifier albo FileNotifier"]
    N -->|"sukces"| S["markSent"]
    N -->|"wyjątek"| F["markFailed: następna próba za 2^n s,<br/>po maxAttempts martwe"]
```

Zapis zadania i wpis do kolejki to dwa osobne zapisy. Co z tego wynika, opisuje pułapka w sekcji 4.

## 3. Rejestracja urządzeń

### Model i podpis we wspólnym kodzie

Urządzenie to „adres, pod który wysyłamy powiadomienia”. Model trafia do `taskboard_shared`, bo używają go serwer i klient. Plik `device.dart` zawiera cztery typy:

- `DeviceKind`: rodzaj kanału, u nas `webhook` i `file`,
- `Device`: zarejestrowane urządzenie, takie jak zwraca lista,
- `NewDevice`: prośba o rejestrację; dla kanału `file` adres jest pomijany, więc domyślnie pusty,
- `DeviceRegistration`: odpowiedź na rejestrację, czyli urządzenie razem z sekretem.

Sekret ma osobny typ, bo serwer pokazuje go tylko raz. `Device` w ogóle nie ma pola na sekret, więc żadna lista urządzeń nie może go przypadkiem zwrócić.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/device.dart
import 'json.dart';

/// Rodzaj kanału powiadomień. W produkcji doszłyby `fcm` (Android,
/// web) i `apns` (iOS, macOS) z tokenem urządzenia jako adresem.
enum DeviceKind {
  /// Żądanie HTTP POST pod wskazany adres, podpisane HMAC.
  webhook,

  /// Plik na serwerze (do ćwiczeń i testów); adres jest pomijany.
  file,
}

/// Urządzenie zarejestrowane do powiadomień.
final class Device {
  final int id;
  final DeviceKind kind;
  final String address;
  final DateTime createdAt;

  const Device({
    required this.id,
    required this.kind,
    required this.address,
    required this.createdAt,
  });

  factory Device.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'id': int id,
      'kind': String kind,
      'address': String address,
      'createdAt': Object createdAt,
    } =>
      Device(
        id: id,
        kind: DeviceKind.values.byName(kind),
        address: address,
        createdAt: dateFromJson(createdAt),
      ),
    _ => throw FormatException('Niepoprawne urządzenie', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'kind': kind.name,
    'address': address,
    'createdAt': dateToJson(createdAt),
  };
}

/// Prośba o rejestrację urządzenia.
final class NewDevice {
  final DeviceKind kind;
  final String address;

  const NewDevice({required this.kind, this.address = ''});

  factory NewDevice.fromJson(Map<String, Object?> json) => switch (json) {
    {'kind': String kind} when DeviceKind.values.asNameMap()[kind] != null =>
      NewDevice(
        kind: DeviceKind.values.byName(kind),
        address: json['address'] as String? ?? '',
      ),
    _ => throw FormatException('Oczekiwano {"kind": "webhook|file"}', json),
  };

  Map<String, Object?> toJson() => {'kind': kind.name, 'address': address};
}

/// Odpowiedź na rejestrację: urządzenie i sekret do weryfikacji podpisów.
/// Sekret serwer pokazuje tylko raz, przy rejestracji.
final class DeviceRegistration {
  final Device device;
  final String secret;

  const DeviceRegistration(this.device, this.secret);

  factory DeviceRegistration.fromJson(Map<String, Object?> json) =>
      switch (json) {
        {'device': Map<String, Object?> device, 'secret': String secret} =>
          DeviceRegistration(Device.fromJson(device), secret),
        _ => throw FormatException('Niepoprawna rejestracja', json),
      };

  Map<String, Object?> toJson() => {
    'device': device.toJson(),
    'secret': secret,
  };
}
```

Webhook przychodzi do odbiorcy z internetu. Skąd odbiorca ma wiedzieć, że wysłał go nasz serwer, a nie ktoś, kto zgadł adres? Każde urządzenie dostaje przy rejestracji **sekret**, a serwer podpisuje nim każde powiadomienie:

```
x-taskboard-signature: t=1796299200,v1=5b0c…e1f2
x-taskboard-delivery: 17
```

`v1` to HMAC-SHA256 z tekstu `"<t>.<treść>"`. Odbiorca liczy to samo swoim egzemplarzem sekretu i porównuje. Czas `t` jest częścią podpisu: ktoś, kto przechwycił żądanie, nie wyśle go ponownie za tydzień, bo odbiorca odrzuca podpisy starsze niż 5 minut. Ten sam schemat stosują popularne serwisy płatności.

Podpisywanie i weryfikacja są we wspólnym pakiecie, bo podpisuje serwer, a weryfikuje klient (odbiornik w CLI). Pakiet `crypto` to czysty Dart, więc działa wszędzie:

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
  test: ^1.25.6
```

Sam plik z podpisem jest krótki. Są w nim stałe z nazwami obu nagłówków, funkcja `signWebhook`, która buduje nagłówek `t=…,v1=…`, i `verifyWebhook`, która rozbiera nagłówek, sprawdza wiek podpisu i porównuje go z policzonym na nowo:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/webhook_signature.dart
import 'dart:convert';

import 'package:crypto/crypto.dart';

/// Nagłówek z podpisem webhooka: `t=<sekundy unixowe>,v1=<hmac hex>`.
const webhookSignatureHeader = 'x-taskboard-signature';

/// Nagłówek z numerem doręczenia: ten sam przy każdej próbie wysłania
/// tego samego powiadomienia, więc odbiorca może pomijać powtórzenia.
const webhookDeliveryHeader = 'x-taskboard-delivery';

/// Podpis treści [body] wysłanej w chwili [time]: HMAC-SHA256 z sekretem
/// urządzenia, liczony z `"<t>.<body>"`. Czas w podpisie chroni przed
/// ponownym wysłaniem przechwyconego żądania po latach.
String signWebhook(String secret, DateTime time, String body) {
  final t = time.millisecondsSinceEpoch ~/ 1000;
  final mac = Hmac(
    sha256,
    utf8.encode(secret),
  ).convert(utf8.encode('$t.$body'));
  return 't=$t,v1=$mac';
}

/// Czy [header] to poprawny podpis [body], nie starszy niż [tolerance].
bool verifyWebhook(
  String secret,
  String? header,
  String body, {
  DateTime? now,
  Duration tolerance = const Duration(minutes: 5),
}) {
  final parts = {
    for (final part in (header ?? '').split(','))
      if (part.split('=') case [final key, final value]) key: value,
  };
  final t = int.tryParse(parts['t'] ?? '');
  final given = parts['v1'];
  if (t == null || given == null) return false;
  final sent = DateTime.fromMillisecondsSinceEpoch(t * 1000, isUtc: true);
  if ((now ?? DateTime.now()).difference(sent).abs() > tolerance) return false;
  final expected = signWebhook(secret, sent, body).split('v1=').last;
  return _equalInConstantTime(expected, given);
}

/// Porównanie, którego czas nie zależy od miejsca pierwszej różnicy:
/// po czasie odpowiedzi nie da się zgadywać podpisu znak po znaku.
bool _equalInConstantTime(String a, String b) {
  if (a.length != b.length) return false;
  var difference = 0;
  for (var i = 0; i < a.length; i++) {
    difference |= a.codeUnitAt(i) ^ b.codeUnitAt(i);
  }
  return difference == 0;
}
```

Test sprawdza trzy przypadki: poprawny podpis, podpis, który nie pasuje (inna treść, inny sekret, brak nagłówka), i podpis starszy niż 5 minut. Czas jest przekazywany parametrem `now`, więc test nie zależy od zegara:

```dart nocheck
// Plik: packages/taskboard_shared/test/webhook_signature_test.dart
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  final sent = DateTime.utc(2026, 12, 3, 12);
  const body = '{"event":"task.updated"}';
  final header = signWebhook('sekret', sent, body);

  test('poprawny podpis przechodzi', () {
    expect(header, startsWith('t=${sent.millisecondsSinceEpoch ~/ 1000},v1='));
    expect(verifyWebhook('sekret', header, body, now: sent), isTrue);
  });

  test('zmieniona treść, zły sekret, brak nagłówka: odrzucone', () {
    expect(
      verifyWebhook('sekret', header, '{"event":"x"}', now: sent),
      isFalse,
    );
    expect(verifyWebhook('inny', header, body, now: sent), isFalse);
    expect(verifyWebhook('sekret', null, body, now: sent), isFalse);
  });

  test('stary podpis (powtórzone przechwycone żądanie): odrzucony', () {
    final later = sent.add(const Duration(minutes: 6));
    expect(verifyWebhook('sekret', header, body, now: later), isFalse);
  });
}
```

> **Pułapka:** porównanie podpisów operatorem `==` kończy się na pierwszym różniącym się znaku. Mierząc czas odpowiedzi, napastnik może odgadywać podpis znak po znaku. `_equalInConstantTime` zawsze sprawdza wszystkie znaki. To ta sama zasada co przy porównywaniu skrótów haseł (moduł 4.2).

Biblioteka pakietu eksportuje oba nowe pliki. Plik `packages/taskboard_shared/lib/taskboard_shared.dart`:

```diff
 export 'src/models/attachment.dart';
+export 'src/models/device.dart';
 export 'src/models/json.dart' show dateFromJson, dateToJson;
@@ … @@
 export 'src/validation.dart';
+export 'src/webhook_signature.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (25 linii)</summary>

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
export 'src/client/idempotency_key.dart';
export 'src/client/live_watcher.dart';
export 'src/client/project_replica.dart';
export 'src/client/taskboard_api.dart';
export 'src/live/messages.dart';
export 'src/models/attachment.dart';
export 'src/models/device.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/sync.dart';
export 'src/models/task.dart';
export 'src/problem.dart';
export 'src/validation.dart';
export 'src/webhook_signature.dart';
```

</details>

### SSRF: adres podaje użytkownik

Webhook to adres podany przez użytkownika, pod który **nasz serwer** wyśle żądanie. Napastnik może podać `http://10.0.0.5:6379/` (baza w sieci wewnętrznej), `http://localhost:8080/admin` albo `http://169.254.169.254/latest/meta-data/`, czyli usługę metadanych w chmurze, która zwraca m.in. tymczasowe klucze dostępu serwera. Serwer stałby się narzędziem do zaglądania tam, dokąd napastnik sam nie sięga. To **SSRF** (*Server-Side Request Forgery*), jedna z kategorii listy OWASP Top 10.

Obrona przy rejestracji:

- tylko `https` (poza trybem ćwiczeń),
- żadnych adresów lokalnych, prywatnych i *link-local* (w tym `169.254.0.0/16`),
- żadnych haseł w adresie,
- przy wysyłce bez śledzenia przekierowań: publiczny adres mógłby odpowiedzieć `302` na `http://10.0.0.5/`.

Plik `devices.dart` po stronie serwera ma dwie części. `DeviceStore` zapisuje urządzenia w bazie: `register` losuje 32-bajtowy sekret z `Random.secure`, `list` zwraca urządzenia użytkownika, a `remove` usuwa tylko urządzenie, które należy do tego użytkownika. Funkcja `webhookUrlProblem` sprawdza adres według reguł z listy powyżej i zwraca opis problemu albo `null`, gdy adres jest w porządku. Ostatni punkt listy, przekierowania, obsługuje dopiero kanał webhooków w sekcji 4.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/notify/devices.dart
import 'dart:convert';
import 'dart:io';
import 'dart:math';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

/// Urządzenia użytkowników do powiadomień.
class DeviceStore {
  final Database _db;
  final _random = Random.secure();

  DeviceStore(this._db);

  /// Rejestruje urządzenie i zwraca je z nowym sekretem do podpisów.
  DeviceRegistration register(int userId, NewDevice input) {
    final secret = base64Url
        .encode([for (var i = 0; i < 32; i++) _random.nextInt(256)])
        .replaceAll('=', '');
    final row = _db.select(
      'INSERT INTO devices (user_id, kind, address, secret, created_at) '
      'VALUES (?, ?, ?, ?, ?) RETURNING *',
      [
        userId,
        input.kind.name,
        input.address,
        secret,
        dateToJson(DateTime.now()),
      ],
    ).single;
    return DeviceRegistration(_device(row), secret);
  }

  List<Device> list(int userId) => [
    for (final row in _db.select(
      'SELECT * FROM devices WHERE user_id = ? ORDER BY id',
      [userId],
    ))
      _device(row),
  ];

  /// `false`, gdy użytkownik nie ma takiego urządzenia.
  bool remove(int userId, int id) {
    _db.execute('DELETE FROM devices WHERE id = ? AND user_id = ?', [
      id,
      userId,
    ]);
    return _db.updatedRows == 1;
  }

  static Device _device(Row row) => Device(
    id: row['id'] as int,
    kind: DeviceKind.values.byName(row['kind'] as String),
    address: row['address'] as String,
    createdAt: dateFromJson(row['created_at']),
  );
}

/// Sprawdza adres webhooka. Serwer wyśle pod niego żądania, więc bez
/// kontroli użytkownik mógłby kazać mu pukać do usług w sieci
/// wewnętrznej (SSRF): bazy, panelu administracyjnego, metadanych chmury.
///
/// [allowLocalhost] dopuszcza `http://localhost` (ćwiczenia na jednej
/// maszynie). Bez niego wymagany jest HTTPS i adres publiczny.
String? webhookUrlProblem(String address, {required bool allowLocalhost}) {
  final uri = Uri.tryParse(address);
  if (uri == null || !uri.hasAuthority || uri.host.isEmpty) {
    return 'Oczekiwano pełnego adresu, np. https://example.com/hook';
  }
  if (uri.scheme != 'http' && uri.scheme != 'https') {
    return 'Dozwolone są tylko http i https';
  }
  if (uri.userInfo.isNotEmpty) return 'Adres nie może zawierać hasła';
  final host = uri.host.toLowerCase();
  final ip = InternetAddress.tryParse(host);
  final local =
      host == 'localhost' ||
      host.endsWith('.localhost') ||
      (ip != null && (ip.isLoopback || ip.isLinkLocal || _isPrivate(ip)));
  if (local) {
    final loopback = host == 'localhost' || (ip?.isLoopback ?? false);
    return allowLocalhost && loopback
        ? null
        : 'Adresy lokalne i prywatne są niedozwolone';
  }
  return uri.scheme == 'https' ? null : 'Wymagany jest HTTPS';
}

bool _isPrivate(InternetAddress ip) {
  final b = ip.rawAddress;
  return switch (ip.type) {
    InternetAddressType.IPv4 =>
      b[0] == 10 ||
          (b[0] == 172 && b[1] >= 16 && b[1] <= 31) ||
          (b[0] == 192 && b[1] == 168) ||
          b[0] == 0,
    _ => (b[0] & 0xfe) == 0xfc, // fc00::/7
  };
}
```

> **Pułapka:** sprawdzenie nazwy hosta przy rejestracji nie wystarcza. `hooks.zly-serwis.example` może dziś wskazywać na adres publiczny, a jutro na `10.0.0.5` (*DNS rebinding*). Pełna ochrona sprawdza adres IP **w chwili wysyłki**, już po rozwiązaniu nazwy, albo wysyła webhooki przez osobny serwer pośredniczący, który nie ma dostępu do sieci wewnętrznej. Nasze sprawdzenie łapie oczywiste przypadki: adresy IP podane wprost i `localhost`.

### Trasy

Trasy `/devices` to trzy operacje na urządzeniach zalogowanego użytkownika: `GET` (lista), `POST` (rejestracja) i `DELETE /devices/{id}`. Adres webhooka sprawdza walidacja w `readBody` (moduł 2.3), więc zły adres kończy się zwykłym błędem `422` z polem `address`. Cudze urządzenie przy usuwaniu daje `404`, tak samo jak nieistniejące: nie zdradzamy, że takie id w ogóle jest.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/device_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';
import '../notify/devices.dart';

/// `/devices`: rejestracja urządzeń do powiadomień zalogowanego
/// użytkownika. W aplikacji Flutter w tym miejscu trafia token FCM.
void addDeviceRoutes(
  Router api,
  DeviceStore devices, {
  bool allowLocalhostWebhooks = false,
}) {
  api
    ..methods('/devices', {
      'GET': (Request request) => jsonResponse([
        for (final d in devices.list(request.requiredUser.userId)) d.toJson(),
      ]),
      'POST': (Request request) async {
        final input = await readBody(
          request,
          NewDevice.fromJson,
          validate: (NewDevice d) => [
            if (d.kind == DeviceKind.webhook)
              if (webhookUrlProblem(
                    d.address,
                    allowLocalhost: allowLocalhostWebhooks,
                  )
                  case final problem?)
                FieldError('address', problem),
          ],
        );
        final registration = devices.register(
          request.requiredUser.userId,
          input,
        );
        return jsonResponse(registration.toJson(), statusCode: 201);
      },
    })
    ..methods('/devices/<id|[0-9]{1,18}>', {
      'DELETE': (Request request, String id) {
        if (!devices.remove(request.requiredUser.userId, int.parse(id))) {
          throw NotFound('Nie ma urządzenia $id');
        }
        return Response(204);
      },
    });
}
```

Sekret pojawia się tylko w odpowiedzi na rejestrację. Lista urządzeń go nie zawiera, więc wyciek listy (np. przez błąd w logach) nie zdradza sekretów.

## 4. Kolejka i dyspozytor

Tabele urządzeń i kolejki (migracja 10). Indeks częściowy (`WHERE sent_at IS NULL AND failed_at IS NULL`) obejmuje tylko powiadomienia czekające na wysyłkę, więc nie rośnie razem z historią wysłanych.

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX idempotency_keys_by_age ON idempotency_keys (created_at);
   ''',
+
+  // 10: urządzenia do powiadomień i kolejka powiadomień (outbox)
+  '''
+  CREATE TABLE devices (
+    id INTEGER PRIMARY KEY,
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    kind TEXT NOT NULL CHECK (kind IN ('webhook', 'file')),
+    address TEXT NOT NULL,
+    secret TEXT NOT NULL,
+    created_at TEXT NOT NULL
+  ) STRICT;
+  CREATE INDEX devices_by_user ON devices (user_id);
+
+  CREATE TABLE notification_outbox (
+    id INTEGER PRIMARY KEY,
+    device_id INTEGER NOT NULL REFERENCES devices (id) ON DELETE CASCADE,
+    payload TEXT NOT NULL,
+    created_at TEXT NOT NULL,
+    attempts INTEGER NOT NULL DEFAULT 0,
+    next_attempt_at TEXT NOT NULL,
+    last_error TEXT,
+    sent_at TEXT,
+    failed_at TEXT
+  ) STRICT;
+  CREATE INDEX notification_outbox_due ON notification_outbox (next_attempt_at)
+    WHERE sent_at IS NULL AND failed_at IS NULL;
+  ''',
 ];
```

Stan powiadomienia wynika z trzech kolumn. Czeka, gdy `sent_at` i `failed_at` są puste; wtedy `next_attempt_at` mówi, kiedy można próbować. Wysłane ma `sent_at`, martwe ma `failed_at`, a `last_error` przechowuje ostatni błąd do analizy. `ON DELETE CASCADE` sprawia, że wyrejestrowanie urządzenia usuwa też wszystkie jego wiersze w kolejce.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (221 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/migrations.dart
import 'package:sqlite3/sqlite3.dart';

/// Kolejne kroki schematu bazy. Krok o indeksie `i` prowadzi do wersji
/// `i + 1`. Raz wdrożonego kroku NIGDY się nie zmienia: zmiany schematu
/// to zawsze nowy krok dopisany na końcu.
const migrations = <String>[
  // 1: projekty i zadania
  '''
  CREATE TABLE projects (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    created_at TEXT NOT NULL
  ) STRICT;

  CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
    title TEXT NOT NULL CHECK (length(trim(title)) > 0),
    done INTEGER NOT NULL DEFAULT 0 CHECK (done IN (0, 1)),
    due TEXT,
    version INTEGER NOT NULL DEFAULT 1,
    updated_at TEXT NOT NULL
  ) STRICT;
  ''',

  // 2: indeks zadań projektu i wyszukiwanie pełnotekstowe
  '''
  CREATE INDEX tasks_by_project ON tasks (project_id);

  -- Kopia tytułów do wyszukiwania. remove_diacritics zdejmuje znaki
  -- diakrytyczne (ż→z, ó→o), ale „ł” to osobna litera: zamieniamy ją sami.
  CREATE VIRTUAL TABLE tasks_fts USING fts5(
    title,
    tokenize = 'unicode61 remove_diacritics 2'
  );
  INSERT INTO tasks_fts (rowid, title)
    SELECT id, replace(replace(title, 'ł', 'l'), 'Ł', 'L') FROM tasks;

  CREATE TRIGGER tasks_fts_insert AFTER INSERT ON tasks BEGIN
    INSERT INTO tasks_fts (rowid, title)
      VALUES (new.id, replace(replace(new.title, 'ł', 'l'), 'Ł', 'L'));
  END;
  CREATE TRIGGER tasks_fts_update AFTER UPDATE OF title ON tasks BEGIN
    UPDATE tasks_fts SET title = replace(replace(new.title, 'ł', 'l'), 'Ł', 'L')
      WHERE rowid = new.id;
  END;
  CREATE TRIGGER tasks_fts_delete AFTER DELETE ON tasks BEGIN
    DELETE FROM tasks_fts WHERE rowid = old.id;
  END;
  ''',

  // 3: konta użytkowników i jednorazowe tokeny z e-maili
  '''
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    email_verified INTEGER NOT NULL DEFAULT 0 CHECK (email_verified IN (0, 1)),
    created_at TEXT NOT NULL
  ) STRICT;

  -- W bazie tylko SKRÓT tokenu: wyciek bazy nie pozwala go użyć.
  CREATE TABLE account_tokens (
    token_hash TEXT PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    purpose TEXT NOT NULL CHECK (purpose IN ('verify_email', 'reset_password')),
    expires_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX account_tokens_by_user ON account_tokens (user_id);
  ''',

  // 4: sesje urządzeń i rotowane tokeny odświeżania
  '''
  CREATE TABLE sessions (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    device TEXT NOT NULL,
    created_at TEXT NOT NULL,
    last_used_at TEXT NOT NULL,
    expires_at TEXT NOT NULL,
    revoked INTEGER NOT NULL DEFAULT 0 CHECK (revoked IN (0, 1))
  ) STRICT;
  CREATE INDEX sessions_by_user ON sessions (user_id);

  CREATE TABLE refresh_tokens (
    token_hash TEXT PRIMARY KEY,
    session_id INTEGER NOT NULL REFERENCES sessions (id) ON DELETE CASCADE,
    used INTEGER NOT NULL DEFAULT 0 CHECK (used IN (0, 1))
  ) STRICT;
  CREATE INDEX refresh_tokens_by_session ON refresh_tokens (session_id);
  ''',

  // 5: konta zewnętrznych dostawców tożsamości (OIDC)
  '''
  CREATE TABLE user_identities (
    issuer TEXT NOT NULL,
    subject TEXT NOT NULL,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    PRIMARY KEY (issuer, subject)
  ) STRICT;
  CREATE INDEX user_identities_by_user ON user_identities (user_id);
  ''',

  // 6: członkowie projektów i ich role
  '''
  CREATE TABLE project_members (
    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('viewer', 'editor', 'owner')),
    PRIMARY KEY (project_id, user_id)
  ) STRICT;
  CREATE INDEX project_members_by_user ON project_members (user_id);
  ''',

  // 7: dziennik zmian zadań dla kanału na żywo i synchronizacji
  '''
  CREATE TABLE task_events (
    seq INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL,
    change TEXT NOT NULL CHECK (change IN ('created', 'updated', 'deleted')),
    task_id INTEGER NOT NULL,
    task TEXT,
    created_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX task_events_by_project ON task_events (project_id, seq);
  ''',

  // 8: do którego numeru usunięto dziennik zmian (jeden wiersz)
  '''
  CREATE TABLE event_log_state (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    pruned_through INTEGER NOT NULL
  ) STRICT;
  INSERT INTO event_log_state VALUES (1, 0);
  ''',

  // 9: odpowiedzi zapamiętane dla kluczy idempotencji
  '''
  CREATE TABLE idempotency_keys (
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    key TEXT NOT NULL,
    request_hash TEXT NOT NULL,
    status INTEGER,
    headers TEXT,
    body BLOB,
    created_at TEXT NOT NULL,
    PRIMARY KEY (user_id, key)
  ) STRICT;
  CREATE INDEX idempotency_keys_by_age ON idempotency_keys (created_at);
  ''',

  // 10: urządzenia do powiadomień i kolejka powiadomień (outbox)
  '''
  CREATE TABLE devices (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    kind TEXT NOT NULL CHECK (kind IN ('webhook', 'file')),
    address TEXT NOT NULL,
    secret TEXT NOT NULL,
    created_at TEXT NOT NULL
  ) STRICT;
  CREATE INDEX devices_by_user ON devices (user_id);

  CREATE TABLE notification_outbox (
    id INTEGER PRIMARY KEY,
    device_id INTEGER NOT NULL REFERENCES devices (id) ON DELETE CASCADE,
    payload TEXT NOT NULL,
    created_at TEXT NOT NULL,
    attempts INTEGER NOT NULL DEFAULT 0,
    next_attempt_at TEXT NOT NULL,
    last_error TEXT,
    sent_at TEXT,
    failed_at TEXT
  ) STRICT;
  CREATE INDEX notification_outbox_due ON notification_outbox (next_attempt_at)
    WHERE sent_at IS NULL AND failed_at IS NULL;
  ''',
];

/// Doprowadza schemat do najnowszej wersji i zwraca numery wykonanych
/// kroków. Każdy krok to osobna transakcja: albo wykona się w całości
/// razem ze zmianą `user_version`, albo wcale.
///
/// Na czas migracji klucze obce są wyłączone. Przy włączonych kluczach
/// przebudowa tabeli nadrzędnej (`DROP TABLE projects`) uruchomiłaby
/// kaskadę `ON DELETE CASCADE` i usunęła wszystkie zadania. Spójność
/// sprawdza `PRAGMA foreign_key_check` przed zatwierdzeniem kroku.
List<int> migrate(Database db, {List<String> steps = migrations}) {
  final current = db.userVersion;
  if (current > steps.length) {
    throw StateError(
      'Baza ma schemat w wersji $current, a program zna tylko '
      '${steps.length}. Czy uruchamiasz starszą wersję serwera?',
    );
  }
  final applied = <int>[];
  // PRAGMA foreign_keys nie działa wewnątrz transakcji.
  db.execute('PRAGMA foreign_keys = OFF');
  try {
    for (var version = current + 1; version <= steps.length; version++) {
      db.execute('BEGIN IMMEDIATE');
      try {
        db.execute(steps[version - 1]);
        final violations = db.select('PRAGMA foreign_key_check');
        if (violations.isNotEmpty) {
          throw StateError('Krok $version narusza klucze obce: $violations');
        }
        db.userVersion = version;
        db.execute('COMMIT');
      } catch (_) {
        db.execute('ROLLBACK');
        rethrow;
      }
      applied.add(version);
    }
  } finally {
    db.execute('PRAGMA foreign_keys = ON');
  }
  return applied;
}
```

</details>

Kanały za wspólnym interfejsem. Plik `notifier.dart` definiuje:

- `Delivery`: jedno powiadomienie dla jednego urządzenia, z numerem z kolejki, adresem, sekretem i treścią,
- `Notifier`: interfejs z jedną metodą `send`, która rzuca wyjątek, gdy wysyłka się nie udała,
- `FileNotifier`: dopisuje powiadomienie jako linię JSON do pliku `user-<id>.jsonl`,
- `WebhookNotifier`: wysyła podpisany `POST` z numerem doręczenia w nagłówku, z limitem czasu 10 s i bez śledzenia przekierowań. Każdy status inny niż `2xx` traktuje jako błąd.

Kolejka nie wie nic o kanałach: dostaje wyjątek albo jego brak. Dodanie FCM to nowa klasa implementująca `Notifier`.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/notify/notifier.dart
import 'dart:async';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:taskboard_shared/taskboard_shared.dart';

/// Jedno powiadomienie do wysłania na jedno urządzenie.
final class Delivery {
  /// Numer w kolejce: ten sam przy każdej próbie (odbiorca pomija
  /// powtórzenia po tym numerze).
  final int id;
  final int userId;
  final DeviceKind kind;
  final String address;
  final String secret;

  /// Treść powiadomienia (JSON).
  final String payload;

  const Delivery({
    required this.id,
    required this.userId,
    required this.kind,
    required this.address,
    required this.secret,
    required this.payload,
  });
}

/// Kanał powiadomień. [send] rzuca wyjątek, gdy się nie udało:
/// kolejka spróbuje ponownie później.
abstract interface class Notifier {
  Future<void> send(Delivery delivery);
}

/// Powiadomienia w plikach `<katalog>/user-<id>.jsonl`, po jednym w linii.
/// Do ćwiczeń i testów; w produkcji w tym miejscu byłby np. FCM.
class FileNotifier implements Notifier {
  final String directory;

  FileNotifier(this.directory);

  @override
  Future<void> send(Delivery delivery) async {
    await Directory(directory).create(recursive: true);
    await File('$directory/user-${delivery.userId}.jsonl').writeAsString(
      '${delivery.payload}\n',
      mode: FileMode.append,
      flush: true,
    );
  }
}

/// Webhook: `POST` z treścią powiadomienia, podpisany HMAC sekretem
/// urządzenia. Sukces to dowolny status `2xx`.
class WebhookNotifier implements Notifier {
  final http.Client _client;
  final Duration timeout;
  final DateTime Function() _now;

  WebhookNotifier(
    this._client, {
    this.timeout = const Duration(seconds: 10),
    DateTime Function()? now,
  }) : _now = now ?? DateTime.now;

  @override
  Future<void> send(Delivery delivery) async {
    final request = http.Request('POST', Uri.parse(delivery.address))
      // Przekierowanie mogłoby poprowadzić żądanie pod adres, którego
      // nie sprawdziliśmy przy rejestracji (SSRF). dart:io i tak śledzi
      // przekierowania tylko dla GET i HEAD, ale nie zależymy od tego:
      // inna implementacja http.Client mogłaby zachować się inaczej.
      ..followRedirects = false
      ..headers.addAll({
        'content-type': 'application/json; charset=utf-8',
        webhookDeliveryHeader: '${delivery.id}',
        webhookSignatureHeader: signWebhook(
          delivery.secret,
          _now(),
          delivery.payload,
        ),
      })
      ..body = delivery.payload;
    final response = await _client.send(request).timeout(timeout);
    await response.stream.drain<void>();
    if (response.statusCode ~/ 100 != 2) {
      throw HttpException('Webhook odpowiedział ${response.statusCode}');
    }
  }
}
```

Kolejka i dyspozytor są w jednym pliku `outbox.dart`, ale to dwie klasy o różnych zadaniach. `NotificationOutbox` to dostęp do tabeli: `enqueue` dodaje powiadomienia, `due` zwraca te, na które przyszła pora, a `markSent` i `markFailed` zapisują wynik próby. `NotificationDispatcher` decyduje, **kiedy** wysyłać, i woła kanały.

`enqueue` dostaje listę użytkowników, a nie urządzeń. Jedno `INSERT … SELECT` tworzy wiersz dla każdego urządzenia danego użytkownika, a transakcja obejmuje wszystkich odbiorców naraz:

```dart nocheck
  void enqueue(Iterable<int> userIds, Map<String, Object?> payload) {
    if (userIds.isEmpty) return;
    final now = dateToJson(_now());
    final body = jsonEncode(payload);
    _db.transaction(() {
      for (final userId in userIds) {
        _db.execute(
          'INSERT INTO notification_outbox '
          '(device_id, payload, created_at, next_attempt_at) '
          'SELECT id, ?, ?, ? FROM devices WHERE user_id = ?',
          [body, now, now, userId],
        );
      }
    });
    onEnqueued?.call();
  }
```

`next_attempt_at` równe chwili dodania oznacza „wyślij od razu”. Na koniec `onEnqueued` budzi dyspozytora. Dyspozytor pilnuje, żeby naraz trwało tylko jedno przejście przez kolejkę:

```dart nocheck
  void wake() {
    if (_running != null) {
      _again = true;
      return;
    }
    _running = _drain().whenComplete(() => _running = null);
  }

  Future<void> _drain() async {
    do {
      _again = false;
      await runOnce();
    } while (_again);
  }
```

Gdy przejście trwa, `wake` tylko ustawia flagę `_again`, a `_drain` po skończeniu robi jeszcze jedno przejście. Bez tego dwa równoległe przejścia mogłyby wziąć z `due` to samo powiadomienie i wysłać je dwa razy. `runOnce` dla każdego powiadomienia woła `send` kanału i zapisuje wynik przez `markSent` albo `markFailed`.

<details><summary>Pełny plik: <code>packages/taskboard_server/lib/src/notify/outbox.dart</code> (153 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/notify/outbox.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/transactions.dart';
import 'notifier.dart';

/// Kolejka powiadomień w bazie (wzorzec *outbox*): obsługa żądania
/// tylko zapisuje, co trzeba wysłać, a wysyłką zajmuje się
/// [NotificationDispatcher] w tle. Żądanie nie czeka na wolny webhook,
/// a powiadomienia przeżywają restart serwera i są ponawiane.
class NotificationOutbox {
  final Database _db;
  final DateTime Function() _now;

  /// Po tylu nieudanych próbach powiadomienie trafia do „martwych”.
  final int maxAttempts;

  /// Wywoływane po dodaniu powiadomień (dyspozytor może wysłać od razu).
  void Function()? onEnqueued;

  NotificationOutbox(this._db, {DateTime Function()? now, this.maxAttempts = 8})
    : _now = now ?? (() => DateTime.now().toUtc());

  /// Dodaje powiadomienie dla wszystkich urządzeń użytkowników [userIds].
  void enqueue(Iterable<int> userIds, Map<String, Object?> payload) {
    if (userIds.isEmpty) return;
    final now = dateToJson(_now());
    final body = jsonEncode(payload);
    _db.transaction(() {
      for (final userId in userIds) {
        _db.execute(
          'INSERT INTO notification_outbox '
          '(device_id, payload, created_at, next_attempt_at) '
          'SELECT id, ?, ?, ? FROM devices WHERE user_id = ?',
          [body, now, now, userId],
        );
      }
    });
    onEnqueued?.call();
  }

  /// Powiadomienia, na które przyszła pora, od najstarszych.
  List<Delivery> due({int limit = 50}) => [
    for (final row in _db.select(
      'SELECT o.id, o.payload, d.user_id, d.kind, d.address, d.secret '
      'FROM notification_outbox o JOIN devices d ON d.id = o.device_id '
      'WHERE o.sent_at IS NULL AND o.failed_at IS NULL '
      'AND o.next_attempt_at <= ? ORDER BY o.id LIMIT ?',
      [dateToJson(_now()), limit],
    ))
      Delivery(
        id: row['id'] as int,
        userId: row['user_id'] as int,
        kind: DeviceKind.values.byName(row['kind'] as String),
        address: row['address'] as String,
        secret: row['secret'] as String,
        payload: row['payload'] as String,
      ),
  ];

  void markSent(int id) => _db.execute(
    'UPDATE notification_outbox SET sent_at = ? WHERE id = ?',
    [dateToJson(_now()), id],
  );

  /// Nieudana próba: następna za 2^n sekund (najwyżej godzinę), a po
  /// [maxAttempts] próbach powiadomienie jest oznaczane jako martwe.
  void markFailed(int id, String error) {
    final attempts =
        (_db.select('SELECT attempts FROM notification_outbox WHERE id = ?', [
              id,
            ]).single['attempts']
            as int) +
        1;
    final now = _now();
    final delay = Duration(seconds: min(pow(2, attempts).toInt(), 3600));
    _db.execute(
      'UPDATE notification_outbox SET attempts = ?, last_error = ?, '
      'next_attempt_at = ?, failed_at = ? WHERE id = ?',
      [
        attempts,
        error,
        dateToJson(now.add(delay)),
        attempts >= maxAttempts ? dateToJson(now) : null,
        id,
      ],
    );
  }
}

/// Wysyła powiadomienia z kolejki: co [interval] i zaraz po dodaniu nowych.
class NotificationDispatcher {
  final NotificationOutbox outbox;
  final Map<DeviceKind, Notifier> notifiers;
  final Duration interval;
  Timer? _timer;
  Future<void>? _running;
  var _again = false;

  NotificationDispatcher(
    this.outbox,
    this.notifiers, {
    this.interval = const Duration(seconds: 1),
  }) {
    outbox.onEnqueued = wake;
  }

  void start() => _timer ??= Timer.periodic(interval, (_) => wake());

  /// Uruchamia wysyłkę; gdy już trwa, każe jej zrobić jeszcze jedno
  /// przejście (nowe powiadomienia nie czekają do następnego taktu).
  void wake() {
    if (_running != null) {
      _again = true;
      return;
    }
    _running = _drain().whenComplete(() => _running = null);
  }

  Future<void> _drain() async {
    do {
      _again = false;
      await runOnce();
    } while (_again);
  }

  /// Jedno przejście przez kolejkę; zwraca liczbę wysłanych.
  Future<int> runOnce() async {
    var sent = 0;
    for (final delivery in outbox.due()) {
      try {
        await notifiers[delivery.kind]!.send(delivery);
        outbox.markSent(delivery.id);
        sent++;
      } catch (e) {
        outbox.markFailed(delivery.id, '$e');
      }
    }
    return sent;
  }

  /// Zatrzymuje wysyłkę i czeka na koniec bieżącego przejścia (moduł 8.1).
  Future<void> stop() async {
    _timer?.cancel();
    _timer = null;
    await _running;
  }
}
```

</details>

Najważniejsze decyzje:

- **Jeden wiersz na urządzenie, nie na użytkownika.** Ala z telefonem i webhookiem ma dwa niezależne powiadomienia: awaria webhooka nie wstrzymuje telefonu.
- **Przerwy 2, 4, 8… sekund, najwyżej godzina**, i 8 prób. Potem powiadomienie jest „martwe” (`failed_at`): nie jest już wysyłane, ale zostaje w bazie do analizy. W produkcji okno ponawiania bywa dłuższe (godziny, doby), a urządzenie z wieloma martwymi powiadomieniami warto wyrejestrować.
- **`wake` po każdym wpisie i takt co sekundę.** Nowe powiadomienie wychodzi od razu, a takt podnosi te, na które przyszła pora ponowienia. Flaga `_again` sprawia, że wpis dodany w trakcie przejścia nie czeka do następnego taktu.
- **„Co najmniej raz”.** Jeśli webhook przyjął powiadomienie, ale jego odpowiedź `204` nie dotarła (moduł 6.3), wyślemy je ponownie. Dlatego każde doręczenie ma stały numer w nagłówku `x-taskboard-delivery`, a odbiorca pomija numery, które już widział. Dokładnie raz przez zawodną sieć nie da się zagwarantować; da się „co najmniej raz” plus idempotentny odbiorca.

### Gdzie powstają powiadomienia

Trasy zadań przekazują teraz autora zmiany, bo autor nie potrzebuje powiadomienia o własnej zmianie. Funkcja zwrotna `onTaskChanged` (moduł 5.3) dostaje nowy, piąty parametr `actorId`, a każde z trzech wywołań przekazuje identyfikator zalogowanego użytkownika:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
-/// [onTaskChanged] dostaje każdą udaną zmianę (kanał na żywo, moduł 5.3).
+/// [onTaskChanged] dostaje każdą udaną zmianę (kanał na żywo, moduł 5.3)
+/// razem z autorem zmiany (powiadomienia, moduł 6.4).
@@ addTaskRoutes(...) @@
     Task? task,
+    int actorId,
   )?
   onTaskChanged,
@@ … @@
         final task = await repo.createTask(projectId, input);
-        await onTaskChanged?.call(projectId, TaskChange.created, task.id, task);
+        await onTaskChanged?.call(
+          projectId,
+          TaskChange.created,
+          task.id,
+          task,
+          request.requiredUser.userId,
+        );
@@ … @@
             updated,
+            request.requiredUser.userId,
           );
@@ … @@
         await onTaskDeleted?.call(taskId);
-        await onTaskChanged?.call(projectId!, TaskChange.deleted, taskId, null);
+        await onTaskChanged?.call(
+          projectId!,
+          TaskChange.deleted,
+          taskId,
+          null,
+          request.requiredUser.userId,
+        );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (158 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/task_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/pagination.dart';
import '../http/routing.dart';

/// [onTaskDeleted] pozwala posprzątać dane powiązane z zadaniem,
/// np. jego załączniki.
/// [onTaskChanged] dostaje każdą udaną zmianę (kanał na żywo, moduł 5.3)
/// razem z autorem zmiany (powiadomienia, moduł 6.4).
void addTaskRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
  Future<void> Function(
    int projectId,
    TaskChange change,
    int taskId,
    Task? task,
    int actorId,
  )?
  onTaskChanged,
}) {
  /// Identyfikator projektu, w którym użytkownik ma co najmniej [minimum].
  Future<int> project(Request request, String id, ProjectRole minimum) async {
    final projectId = int.parse(id);
    await requireProjectRole(repo, projectId, request.requiredUser, minimum);
    return projectId;
  }

  /// Identyfikator zadania z projektu, w którym użytkownik ma [minimum].
  Future<int> task(Request request, String id, ProjectRole minimum) async {
    final taskId = int.parse(id);
    await requireTaskRole(repo, taskId, request.requiredUser, minimum);
    return taskId;
  }

  api
    ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
      'GET': (Request request, String id) async {
        final projectId = await project(request, id, ProjectRole.viewer);
        final query = request.url.queryParameters;
        final done = switch (query['done']) {
          null => null,
          'true' => true,
          'false' => false,
          final other => throw BadRequest(
            'done musi być true albo false, jest: $other',
          ),
        };
        final search = query['q'];
        if (search != null && search.length > 100) {
          throw const BadRequest('q może mieć najwyżej 100 znaków');
        }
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
          query: search,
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
        final projectId = await project(request, id, ProjectRole.editor);
        final input = await readBody(
          request,
          NewTask.fromJson,
          validate: validateNewTask,
        );
        final task = await repo.createTask(projectId, input);
        await onTaskChanged?.call(
          projectId,
          TaskChange.created,
          task.id,
          task,
          request.requiredUser.userId,
        );
        return jsonResponse(
          task.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/tasks/${task.id}'},
        );
      },
    })
    ..methods('/tasks/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final found = await repo.getTask(
          await task(request, id, ProjectRole.viewer),
        );
        if (found == null) throw NotFound('Nie ma zadania $id');
        return jsonResponse(found.toJson());
      },
      'PATCH': (Request request, String id) async {
        final taskId = await task(request, id, ProjectRole.editor);
        final patch = await readBody(
          request,
          TaskPatch.fromJson,
          validate: validateTaskPatch,
        );
        try {
          final updated = await repo.updateTask(taskId, patch);
          if (updated == null) throw NotFound('Nie ma zadania $id');
          await onTaskChanged?.call(
            updated.projectId,
            TaskChange.updated,
            updated.id,
            updated,
            request.requiredUser.userId,
          );
          return jsonResponse(updated.toJson());
        } on VersionConflict catch (e) {
          throw Conflict(
            'Zadanie zmieniło się w międzyczasie: wysłano wersję '
            '${patch.version}, aktualna to ${e.current.version}',
          );
        }
      },
      'DELETE': (Request request, String id) async {
        final taskId = await task(request, id, ProjectRole.editor);
        final projectId = await repo.projectOfTask(taskId);
        if (!await repo.deleteTask(taskId)) {
          throw NotFound('Nie ma zadania $id');
        }
        await onTaskDeleted?.call(taskId);
        await onTaskChanged?.call(
          projectId!,
          TaskChange.deleted,
          taskId,
          null,
          request.requiredUser.userId,
        );
        return Response(204);
      },
    });
}
```

</details>

Powiadomienia powstają w `buildHandler`, w tej samej funkcji zwrotnej, która dotąd tylko rozgłaszała zmianę w kanale na żywo. Teraz po rozgłoszeniu pobiera członków projektu i dodaje do kolejki powiadomienie dla wszystkich poza autorem. `buildHandler` dostaje też trzy nowe, opcjonalne parametry: magazyn urządzeń (gdy jest, dochodzą trasy `/devices`), kolejkę i zgodę na webhooki pod `localhost`:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'live/sse_routes.dart';
+import 'notify/devices.dart';
+import 'notify/outbox.dart';
 import 'openapi.dart';
 import 'routes/attachment_routes.dart';
+import 'routes/device_routes.dart';
@@ buildHandler(...) @@
   Database? idempotencyDb,
+  DeviceStore? devices,
+  NotificationOutbox? notifications,
+  bool allowLocalhostWebhooks = false,
 }) {
@@ … @@
     onTaskDeleted: attachments.deleteAll,
-    onTaskChanged: (projectId, change, taskId, task) =>
-        live.publish(projectId, change, taskId, task: task),
+    onTaskChanged: (projectId, change, taskId, task, actorId) async {
+      await live.publish(projectId, change, taskId, task: task);
+      if (notifications != null) {
+        // Powiadamiamy pozostałych członków projektu, nie autora zmiany.
+        final members = await repository.listMembers(projectId);
+        notifications.enqueue(
+          [
+            for (final m in members)
+              if (m.userId != actorId) m.userId,
+          ],
+          {
+            'event': 'task.${change.name}',
+            'projectId': projectId,
+            'taskId': taskId,
+            'title': ?task?.title,
+            'actorId': actorId,
+          },
+        );
+      }
+    },
   );
+  if (devices != null) {
+    addDeviceRoutes(
+      protected,
+      devices,
+      allowLocalhostWebhooks: allowLocalhostWebhooks,
+    );
+  }
   addAttachmentRoutes(protected, repository, attachments);
```

`'title': ?task?.title` to element mapy *null-aware* z modułu 6.1: przy usunięciu zadania (`task` jest `null`) klucza `title` w treści nie ma. Samo `enqueue` jest synchroniczne i szybkie, więc odpowiedź na żądanie nie czeka na żaden kanał.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (171 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:sqlite3/sqlite3.dart';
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
import 'http/idempotency.dart';
import 'http/json.dart';
import 'http/limits.dart';
import 'http/middleware.dart';
import 'http/rate_limit.dart';
import 'http/routing.dart';
import 'http/security_headers.dart';
import 'live/hub.dart';
import 'live/live_handler.dart';
import 'live/sse_routes.dart';
import 'notify/devices.dart';
import 'notify/outbox.dart';
import 'openapi.dart';
import 'routes/attachment_routes.dart';
import 'routes/device_routes.dart';
import 'routes/auth_routes.dart';
import 'routes/project_routes.dart';
import 'routes/session_routes.dart';
import 'routes/sync_routes.dart';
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
  Database? idempotencyDb,
  DeviceStore? devices,
  NotificationOutbox? notifications,
  bool allowLocalhostWebhooks = false,
}) {
  // Trasy chronione: wszystko, czego nie ma na liście publicznej.
  final protected = Router(notFoundHandler: _apiNotFound);
  addProjectRoutes(protected, repository, onTaskDeleted: attachments.deleteAll);
  addTaskRoutes(
    protected,
    repository,
    onTaskDeleted: attachments.deleteAll,
    onTaskChanged: (projectId, change, taskId, task, actorId) async {
      await live.publish(projectId, change, taskId, task: task);
      if (notifications != null) {
        // Powiadamiamy pozostałych członków projektu, nie autora zmiany.
        final members = await repository.listMembers(projectId);
        notifications.enqueue(
          [
            for (final m in members)
              if (m.userId != actorId) m.userId,
          ],
          {
            'event': 'task.${change.name}',
            'projectId': projectId,
            'taskId': taskId,
            'title': ?task?.title,
            'actorId': actorId,
          },
        );
      }
    },
  );
  if (devices != null) {
    addDeviceRoutes(
      protected,
      devices,
      allowLocalhostWebhooks: allowLocalhostWebhooks,
    );
  }
  addAttachmentRoutes(protected, repository, attachments);
  addSseRoutes(protected, repository, live);
  addSyncRoutes(protected, repository, live.events);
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
  var protectedPipeline = const Pipeline().addMiddleware(requireUser());
  if (idempotencyDb != null) {
    protectedPipeline = protectedPipeline.addMiddleware(
      idempotency(idempotencyDb),
    );
  }
  api.mount('/', protectedPipeline.addHandler(protected.call));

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

Treść powiadomienia jest mała: rodzaj zdarzenia, identyfikatory i tytuł. Aplikacja po kliknięciu i tak pobierze aktualne dane przez API.

> **Pułapka:** wpis do kolejki i zmiana zadania to dwa osobne zapisy, w dwóch miejscach kodu. Jeśli serwer padnie między nimi, zadanie zostanie zmienione bez powiadomienia. W klasycznym wzorcu outbox oba zapisy trafiają do **jednej transakcji**: zmiana i powiadomienie istnieją razem albo wcale. U nas wymagałoby to przekazania transakcji przez repozytorium, jak w ćwiczeniu 3 z modułu 6.3. Dla powiadomień o liście zakupów akceptujemy to okno. Dla e-maila „zamówienie przyjęte” już nie.

Konfiguracja i uruchomienie dyspozytora w `main`. Najpierw nowa zmienna środowiskowa `WEBHOOKS_ALLOW_LOCALHOST`, która włącza tryb ćwiczeń z webhookami pod `localhost`. Przyjmuje tylko `true` albo `false`. Każda inna wartość przerywa start, tak jak inne błędy konfiguracji:

Plik `packages/taskboard_server/lib/src/config.dart`:

```diff
   final AppVersion? minAppVersion;
 
+  /// Czy webhooki mogą wskazywać `localhost` (tylko do ćwiczeń).
+  final bool allowLocalhostWebhooks;
+
@@ … @@
     this.minAppVersion,
+    this.allowLocalhostWebhooks = false,
   }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
@@ … @@
-  /// i `MIN_APP_VERSION`.
+  /// `MIN_APP_VERSION` i `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`).
@@ fromEnvironment @@
+      allowLocalhostWebhooks: switch (text('WEBHOOKS_ALLOW_LOCALHOST')) {
+        null || 'false' => false,
+        'true' => true,
+        final value => throw FormatException(
+          'WEBHOOKS_ALLOW_LOCALHOST: true albo false',
+          value,
+        ),
+      },
     );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/config.dart</code> (165 linii)</summary>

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

  /// Czy webhooki mogą wskazywać `localhost` (tylko do ćwiczeń).
  final bool allowLocalhostWebhooks;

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
    this.allowLocalhostWebhooks = false,
  }) : databasePath = databasePath ?? '$dataDir/taskboard.db',
       publicUrl =
           publicUrl ??
           '${tlsCert == null ? 'http' : 'https'}://localhost:$port';

  /// Czyta `HOST`, `PORT`, `PUBLIC_DIR`, `DATA_DIR`, `MAX_BODY_BYTES`,
  /// `DATABASE`, `TLS_CERT`, `TLS_KEY`, `HTTP_REDIRECT_PORT`, `PUBLIC_URL`
  /// `TOKEN_SECRET`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CA`,
  /// `CORS_ORIGINS` (lista po przecinkach), `RATE_LIMIT` (na minutę)
  /// `MIN_APP_VERSION` i `WEBHOOKS_ALLOW_LOCALHOST` (`true`/`false`).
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
      allowLocalhostWebhooks: switch (text('WEBHOOKS_ALLOW_LOCALHOST')) {
        null || 'false' => false,
        'true' => true,
        final value => throw FormatException(
          'WEBHOOKS_ALLOW_LOCALHOST: true albo false',
          value,
        ),
      },
    );
  }
}
```

</details>

Biblioteka serwera eksportuje to, czego potrzebuje `main` i testy. Z `devices.dart` tylko `DeviceStore`, bo `webhookUrlProblem` jest szczegółem tras. Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/live/hub.dart';
+export 'src/notify/devices.dart' show DeviceStore;
+export 'src/notify/notifier.dart';
+export 'src/notify/outbox.dart';
```

W `bin/server.dart` i `tool/dev.dart` (w obu tak samo, poza miejscem importów) powstaje kolejka, a dyspozytor dostaje mapę kanałów: rodzaj urządzenia → `Notifier`. Pliki kanału `file` lądują w podkatalogu `notifications` katalogu danych. `start()` włącza takt co sekundę. Kolejka i magazyn urządzeń trafiają do `buildHandler`:

Pliki `packages/taskboard_server/bin/server.dart` i `packages/taskboard_server/tool/dev.dart`:

```diff
+import 'package:http/http.dart' as http;
+import 'package:taskboard_shared/taskboard_shared.dart';
@@ main() @@
   final oidc = oidcVerifierFor(config);
+  // Powiadomienia: kolejka w bazie i wysyłka w tle (moduł 6.4).
+  final notifications = NotificationOutbox(db);
+  NotificationDispatcher(notifications, {
+    DeviceKind.webhook: WebhookNotifier(http.Client()),
+    DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
+  }).start();
   final live = LiveHub(
@@ … @@
     idempotencyDb: db,
+    devices: DeviceStore(db),
+    notifications: notifications,
+    allowLocalhostWebhooks: config.allowLocalhostWebhooks,
```

Dyspozytor nie jest tu przypisany do zmiennej. Nie musi: konstruktor podpina jego `wake` pod `onEnqueued` kolejki, a `start()` uruchamia takt.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (25 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/auth/accounts.dart' show AccountService;
export 'src/auth/mailer.dart';
export 'src/auth/jwt.dart';
export 'src/auth/oidc.dart' show OidcVerifier;
export 'src/auth/oidc_setup.dart';
export 'src/auth/passwords.dart' show PasswordHasher;
export 'src/auth/secret.dart';
export 'src/auth/sessions.dart' show SessionService, AuthUser;
export 'src/app.dart';
export 'src/config.dart';
export 'src/data/database.dart';
export 'src/data/migrations.dart' show migrate;
export 'src/data/repository.dart';
export 'src/data/sqlite_repository.dart';
export 'src/files/attachment_store.dart' show AttachmentStore;
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
export 'src/http/rate_limit.dart' show TokenBuckets;
export 'src/live/event_log.dart';
export 'src/live/hub.dart';
export 'src/notify/devices.dart' show DeviceStore;
export 'src/notify/notifier.dart';
export 'src/notify/outbox.dart';
```

</details>

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (115 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/bin/server.dart
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/security_headers.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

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
  // Powiadomienia: kolejka w bazie i wysyłka w tle (moduł 6.4).
  final notifications = NotificationOutbox(db);
  NotificationDispatcher(notifications, {
    DeviceKind.webhook: WebhookNotifier(http.Client()),
    DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
  }).start();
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
    idempotencyDb: db,
    devices: DeviceStore(db),
    notifications: notifications,
    allowLocalhostWebhooks: config.allowLocalhostWebhooks,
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (86 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/tool/dev.dart
import 'dart:io';

import 'package:hotreloader/hotreloader.dart';
import 'package:shelf/shelf.dart';
import 'package:http/http.dart' as http;
import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/src/http/chaos.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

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
  // Powiadomienia: kolejka w bazie i wysyłka w tle (moduł 6.4).
  final notifications = NotificationOutbox(db);
  NotificationDispatcher(notifications, {
    DeviceKind.webhook: WebhookNotifier(http.Client()),
    DeviceKind.file: FileNotifier('${config.dataDir}/notifications'),
  }).start();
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
    idempotencyDb: db,
    devices: DeviceStore(db),
    notifications: notifications,
    allowLocalhostWebhooks: config.allowLocalhostWebhooks,
  );

  var handler = build();
  await HotReloader.create(
    onAfterReload: (ctx) {
      handler = build(); // routing zbudowany od nowa, z nowym kodem
      print('Hot reload: ${ctx.result.name}');
    },
  );

  // Zawodna sieć do ćwiczeń (moduł 6.3), np. CHAOS=drop=0.3,delay=200.
  final unreliable = chaosFromEnvironment(Platform.environment['CHAOS']);
  if (unreliable != null) print('CHAOS: ${Platform.environment['CHAOS']}');

  final server = await shelf_io.serve(
    (Request request) => (unreliable?.call(handler) ?? handler)(request),
    config.host,
    config.port,
  );
  print('Serwer (dev) na http://${server.address.host}:${server.port}');
}
```

</details>

W module 8.1 przy zamykaniu serwera wywołamy `stop()`, które czeka na koniec trwającego przejścia.

## 5. Testy

`FakeNotifier` udaje kanał, który działa albo zawodzi na żądanie. Czas kolejki jest wstrzykiwany (`now`), więc test przesuwa go o 2 s, 4 s i godzinę, zamiast czekać.

`testHandler` przekazuje dalej nowe parametry. Magazyn urządzeń jest zawsze włączony, a kolejkę test podaje sam, gdy jej potrzebuje. Plik `packages/taskboard_server/test/helpers.dart`:

```diff
   AppVersion? minAppVersion,
+  NotificationOutbox? notifications,
+  bool allowLocalhostWebhooks = false,
 }) {
@@ … @@
     idempotencyDb: database,
+    devices: DeviceStore(database),
+    notifications: notifications,
+    allowLocalhostWebhooks: allowLocalhostWebhooks,
   );
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/helpers.dart</code> (118 linii)</summary>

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

Plik `notifications_test.dart` ma trzy części: test samej funkcji `webhookUrlProblem`, grupę „z serwerem” (handler, kolejka z wstrzykniętym czasem i dwoje użytkowników w jednym projekcie) i grupę „webhook” z prawdziwym serwerem HTTP jako odbiorcą. Sprawdzają:

- autor zmiany nie dostaje powiadomienia, a reszta członków tak, z poprawną treścią,
- przerwy rosną (po porażce kolejka jest pusta, dopóki nie minie czas następnej próby),
- po `maxAttempts` porażkach powiadomienie jest martwe i nie wraca do kolejki,
- powiadomienia zapisane przed „awarią” wysyła nowy dyspozytor,
- webhook jest podpisany, a odpowiedź inna niż `2xx` (także `302` z adresem metadanych chmury w `location`) to błąd, bez żadnego żądania pod przekierowany adres.

Najciekawszy jest test ponawiania. Dyspozytor nie ma tu timera (`start()` nie jest wywołane), więc test steruje nim ręcznie: przesuwa czas kolejki i woła `runOnce`:

```dart nocheck
      expect(attempts(), 1);
      expect(outbox.due(), isEmpty); // następna próba za 2 s
      now = now.add(const Duration(seconds: 2));
      expect(await dispatcher.runOnce(), 0);
      expect(attempts(), 2);

      now = now.add(const Duration(seconds: 4));
      channel.failing = false;
      expect(await dispatcher.runOnce(), 1);
```

Pierwsza próba odbyła się od razu po dodaniu zadania, bo `enqueue` obudziło dyspozytora. `await dispatcher.stop()` przed sprawdzeniami czeka, aż ta próba się skończy.

<details><summary>Pełny plik: <code>packages/taskboard_server/test/notifications_test.dart</code> (238 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/notifications_test.dart
import 'dart:convert';
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/notify/devices.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

/// Atrapa kanału: zapamiętuje doręczenia, a na żądanie zawodzi.
class FakeNotifier implements Notifier {
  final sent = <Delivery>[];
  var failing = false;

  @override
  Future<void> send(Delivery delivery) async {
    if (failing) throw const HttpException('Kanał niedostępny');
    sent.add(delivery);
  }
}

void main() {
  test('adresy webhooków: ochrona przed SSRF', () {
    String? check(String url, {bool local = false}) =>
        webhookUrlProblem(url, allowLocalhost: local);
    expect(check('https://example.com/hook'), isNull);
    expect(check('http://example.com/hook'), 'Wymagany jest HTTPS');
    expect(check('ftp://example.com/hook'), isNotNull);
    for (final internal in [
      'https://localhost/hook',
      'https://127.0.0.1/hook',
      'https://10.0.0.5/admin',
      'https://192.168.1.1/',
      'https://169.254.169.254/latest/meta-data', // metadane chmury
      'https://[::1]/hook',
    ]) {
      expect(check(internal), isNotNull, reason: internal);
    }
    expect(check('http://localhost:9999/hook', local: true), isNull);
    expect(check('https://10.0.0.5/admin', local: true), isNotNull);
  });

  group('z serwerem', () {
    late Database db;
    late NotificationOutbox outbox;
    late TaskboardApi ala, olek;
    var now = DateTime.utc(2026, 12, 3, 12);

    Future<TaskboardApi> apiFor(Handler handler, String email) async {
      final token = await loginAs(db, testSessions(db), email: email);
      final api = TaskboardApi(
        Uri.parse('http://localhost'),
        client: clientFor(handler),
      );
      await api.tokens.write(
        TokenPair(accessToken: token, refreshToken: '-', expiresIn: 900),
      );
      return api;
    }

    setUp(() async {
      db = testDatabase();
      now = DateTime.utc(2026, 12, 3, 12);
      outbox = NotificationOutbox(db, now: () => now, maxAttempts: 3);
      final handler = testHandler(db: db, notifications: outbox);
      ala = await apiFor(handler, 'ala@example.com');
      olek = await apiFor(handler, 'olek@example.com');
      await ala.createProject(const NewProject(name: 'Dom'));
      await ala.setMember(
        1,
        const MemberRequest(
          email: 'olek@example.com',
          role: ProjectRole.editor,
        ),
      );
    });

    test('rejestracja: sekret raz, lista tylko własnych, cudze: 404', () async {
      final registration = await ala.registerDevice(
        const NewDevice(kind: DeviceKind.file),
      );
      expect(registration.secret, hasLength(43)); // 32 bajty w base64url
      expect(await olek.listDevices(), isEmpty);
      await expectLater(
        olek.removeDevice(registration.device.id),
        throwsA(isA<ApiException>().having((e) => e.status, 'status', 404)),
      );
      await expectLater(
        ala.registerDevice(
          const NewDevice(
            kind: DeviceKind.webhook,
            address: 'http://localhost:1/x',
          ),
        ),
        throwsA(isA<ApiException>().having((e) => e.status, 'status', 422)),
      );
    });

    test(
      'zmiana zadania: powiadomienie dla innych członków, nie autora',
      () async {
        await ala.registerDevice(const NewDevice(kind: DeviceKind.file));
        await olek.registerDevice(const NewDevice(kind: DeviceKind.file));
        await olek.createTask(1, const NewTask(title: 'Mleko'));

        final due = outbox.due();
        expect(due, hasLength(1));
        expect(due.single.userId, 1); // Ala, nie Olek
        expect(jsonDecode(due.single.payload), {
          'event': 'task.created',
          'projectId': 1,
          'taskId': 1,
          'title': 'Mleko',
          'actorId': 2,
        });
      },
    );

    test('wysyłka: sukces, ponawianie z przerwami, w końcu „martwe”', () async {
      await ala.registerDevice(const NewDevice(kind: DeviceKind.file));
      final channel = FakeNotifier()..failing = true;
      final dispatcher = NotificationDispatcher(outbox, {
        DeviceKind.file: channel,
      });
      await olek.createTask(1, const NewTask(title: 'Mleko'));
      await dispatcher.stop(); // czeka na wysyłkę uruchomioną przez enqueue

      int attempts() =>
          db
                  .select('SELECT attempts FROM notification_outbox')
                  .single
                  .columnAt(0)
              as int;
      expect(attempts(), 1);
      expect(outbox.due(), isEmpty); // następna próba za 2 s
      now = now.add(const Duration(seconds: 2));
      expect(await dispatcher.runOnce(), 0);
      expect(attempts(), 2);

      now = now.add(const Duration(seconds: 4));
      channel.failing = false;
      expect(await dispatcher.runOnce(), 1);
      expect(channel.sent.single.userId, 1);

      // Drugie powiadomienie zawodzi trzy razy: martwe, bez kolejnych prób.
      channel.failing = true;
      await olek.createTask(1, const NewTask(title: 'Chleb'));
      await dispatcher.stop();
      for (var i = 0; i < 3; i++) {
        now = now.add(const Duration(hours: 1));
        await dispatcher.runOnce();
      }
      final dead = db
          .select(
            'SELECT attempts, failed_at FROM notification_outbox WHERE id = 2',
          )
          .single;
      expect(dead['attempts'], 3);
      expect(dead['failed_at'], isNotNull);
      expect(outbox.due(), isEmpty);
    });

    test(
      'powiadomienia przeżywają restart: nowy dyspozytor je wyśle',
      () async {
        await ala.registerDevice(const NewDevice(kind: DeviceKind.file));
        outbox.onEnqueued = null; // „serwer padł”, zanim cokolwiek wysłał
        await olek.createTask(1, const NewTask(title: 'Mleko'));

        final channel = FakeNotifier();
        final restarted = NotificationDispatcher(
          NotificationOutbox(db, now: () => now),
          {DeviceKind.file: channel},
        );
        expect(await restarted.runOnce(), 1);
      },
    );
  });

  group('webhook', () {
    late HttpServer receiver;
    final received = <(String?, String?, String)>[];
    var status = 204;

    setUp(() async {
      received.clear();
      status = 204;
      receiver = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
      receiver.listen((request) async {
        received.add((
          request.headers.value(webhookSignatureHeader),
          request.headers.value(webhookDeliveryHeader),
          await utf8.decodeStream(request),
        ));
        request.response
          ..statusCode = status
          ..headers.set('location', 'http://169.254.169.254/');
        await request.response.close();
      });
    });
    tearDown(() => receiver.close(force: true));

    Delivery delivery() => Delivery(
      id: 7,
      userId: 1,
      kind: DeviceKind.webhook,
      address: 'http://localhost:${receiver.port}/hook',
      secret: 'sekret',
      payload: '{"event":"task.created"}',
    );

    test('podpisany POST z numerem doręczenia', () async {
      await WebhookNotifier(http.Client()).send(delivery());
      final (signature, deliveryId, body) = received.single;
      expect(deliveryId, '7');
      expect(body, '{"event":"task.created"}');
      expect(verifyWebhook('sekret', signature, body), isTrue);
    });

    test('odpowiedź inna niż 2xx (także przekierowanie) to błąd', () async {
      for (final code in [500, 302]) {
        status = code;
        await expectLater(
          WebhookNotifier(http.Client()).send(delivery()),
          throwsA(isA<HttpException>()),
          reason: '$code',
        );
      }
      expect(received, hasLength(2)); // żadnego żądania pod adres z location
    });
  });
}
```

</details>

Cały zestaw testów projektu:

```
00:06 +208: All tests passed!
```

## 6. Odbiornik w CLI

`webhook-listen` to mały serwer HTTP na `dart:io`: weryfikuje podpis, pomija powtórzone doręczenia, a opcja `--fail=N` udaje awarię przy pierwszych N żądaniach, żeby zobaczyć ponawianie.

```dart nocheck
// Plik: packages/taskboard_client/lib/src/webhook_listener.dart
import 'dart:convert';
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

/// Odbiornik webhooków na `http://localhost:<port>/hook`: sprawdza
/// podpis, pomija powtórzone doręczenia i wypisuje powiadomienia.
/// [failFirst] pierwszych żądań dostaje `500` (do ćwiczeń z ponawianiem).
Future<void> listenForWebhooks(
  int port,
  String secret, {
  int failFirst = 0,
}) async {
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, port);
  print('Czekam na webhooki: http://localhost:$port/hook (Ctrl+C kończy)');
  final seen = <String>{};
  var received = 0;
  await for (final request in server) {
    final body = await utf8.decodeStream(request);
    final response = request.response;
    final delivery = request.headers.value(webhookDeliveryHeader) ?? '?';
    if (request.method != 'POST' || request.uri.path != '/hook') {
      response.statusCode = HttpStatus.notFound;
    } else if (!verifyWebhook(
      secret,
      request.headers.value(webhookSignatureHeader),
      body,
    )) {
      print('Odrzucono doręczenie $delivery: zły podpis');
      response.statusCode = HttpStatus.unauthorized;
    } else if (++received <= failFirst) {
      print('Doręczenie $delivery: udajemy awarię (500)');
      response.statusCode = HttpStatus.internalServerError;
    } else if (!seen.add(delivery)) {
      // Doręczenie „co najmniej raz”: to samo powiadomienie może przyjść
      // ponownie (np. nasza odpowiedź 204 nie dotarła do serwera).
      print('Doręczenie $delivery: powtórzenie, pomijam');
      response.statusCode = HttpStatus.noContent;
    } else {
      final event = jsonDecode(body) as Map<String, Object?>;
      print(
        'Doręczenie $delivery: ${event['event']} zadanie ${event['taskId']}'
        '${event['title'] == null ? '' : ' „${event['title']}”'}'
        ' (projekt ${event['projectId']}, autor ${event['actorId']})',
      );
      response.statusCode = HttpStatus.noContent;
    }
    await response.close();
  }
}

/// Plik z sekretem webhooka dla portu: obok kopii projektu (moduł 6.2).
File webhookSecretFile(int port) {
  final env = Platform.environment;
  final dir =
      env['TASKBOARD_REPLICA_DIR'] ?? env['HOME'] ?? env['USERPROFILE'] ?? '.';
  return File('$dir/.taskboard_webhook_$port.secret');
}
```

`TaskboardApi` dostaje metody do urządzeń:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
 import '../models/attachment.dart';
+import '../models/device.dart';
 import '../models/page.dart';
@@ class TaskboardApi @@
   Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');
 
+  /// Urządzenia do powiadomień (moduł 6.4).
+  Future<List<Device>> listDevices() async => [
+    for (final d in await _send('GET', '$apiPrefix/devices') as List)
+      Device.fromJson(d as Map<String, Object?>),
+  ];
+
+  Future<DeviceRegistration> registerDevice(NewDevice device) async =>
+      DeviceRegistration.fromJson(
+        await _send('POST', '$apiPrefix/devices', device.toJson())
+            as Map<String, Object?>,
+      );
+
+  Future<void> removeDevice(int id) =>
+      _send('DELETE', '$apiPrefix/devices/$id');
+
```

W CLI dochodzi pięć poleceń. `device-add-webhook` rejestruje webhook pod `http://localhost:<port>/hook` i zapisuje sekret w pliku obok kopii z modułu 6.2 (`webhookSecretFile` z `webhook_listener.dart`), bo serwer pokazuje go tylko raz. `webhook-listen` odczytuje ten sekret i uruchamia odbiornik. Nowa opcja `--fail` przekazuje liczbę żądań, które odbiornik ma odrzucić:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
 import 'package:taskboard_client/src/sse.dart';
+import 'package:taskboard_client/src/webhook_listener.dart';
 import 'package:taskboard_shared/taskboard_shared.dart';
@@ … @@
     ..addOption('since')
+    ..addOption('fail', defaultsTo: '0')
@@ … @@
         file.save(replica); // także po błędzie: wysłane zmiany są już z kolejki
       }
+    case ['devices']:
+      for (final d in await api.listDevices()) {
+        print('${d.id}\t${d.kind.name}\t${d.address}');
+      }
+    case ['device-add-file']:
+      final registered = await api.registerDevice(
+        const NewDevice(kind: DeviceKind.file),
+      );
+      print('Zarejestrowano urządzenie ${registered.device.id} (plik)');
+    case ['device-add-webhook', final port]:
+      final registered = await api.registerDevice(
+        NewDevice(
+          kind: DeviceKind.webhook,
+          address: 'http://localhost:$port/hook',
+        ),
+      );
+      // Sekret serwer pokazuje tylko raz: zapisujemy go dla odbiornika.
+      webhookSecretFile(int.parse(port)).writeAsStringSync(registered.secret);
+      print(
+        'Zarejestrowano urządzenie ${registered.device.id}: '
+        '${registered.device.address}',
+      );
+    case ['device-rm', final id]:
+      await api.removeDevice(int.parse(id));
+      print('Usunięto urządzenie $id');
+    case ['webhook-listen', final port]:
+      final secretFile = webhookSecretFile(int.parse(port));
+      if (!secretFile.existsSync()) {
+        stderr.writeln('Brak sekretu: najpierw device-add-webhook $port');
+        return 1;
+      }
+      await listenForWebhooks(
+        int.parse(port),
+        secretFile.readAsStringSync(),
+        failFirst: int.parse(args.option('fail')!),
+      );
     case ['events', final id]:
```

Diff pomija tekst pomocy (`_usage`), który dostał grupę poleceń „Powiadomienia”.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (443 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:async';
import 'dart:convert';
import 'dart:math';

import 'package:http/http.dart' as http;

import '../api.dart';
import '../app_version.dart';
import '../auth.dart';
import '../models/attachment.dart';
import '../models/device.dart';
import '../models/page.dart';
import '../models/project.dart';
import '../models/sync.dart';
import 'idempotency_key.dart';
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

  /// Ponawianie po błędzie sieci, przekroczeniu czasu albo `503`
  /// (moduł 6.3): najwyżej [maxAttempts] prób, pierwsza przerwa
  /// [retryDelay], każda następna dwa razy dłuższa.
  final int maxAttempts;
  final Duration retryDelay;
  final Duration timeout;

  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
  /// samym czasie dostały `401`.
  Future<bool>? _refreshing;

  TaskboardApi(
    this.baseUrl, {
    http.Client? client,
    TokenStore? tokens,
    this.appVersion,
    this.maxAttempts = 3,
    this.retryDelay = const Duration(milliseconds: 200),
    this.timeout = const Duration(seconds: 15),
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

  /// [idempotencyKey]: patrz [createTask].
  Future<Project> createProject(
    NewProject input, {
    String? idempotencyKey,
  }) async => Project.fromJson(
    await _sendWith(
      'POST',
      '$apiPrefix/projects',
      body: input.toJson(),
      idempotencyKey: idempotencyKey ?? newIdempotencyKey(),
    ) as Map<String, Object?>,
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

  /// Klucz idempotencji pozwala bezpiecznie ponowić żądanie, którego
  /// odpowiedź zginęła. Bez podanego klucza każde wywołanie dostaje nowy:
  /// chroni to ponowienia w obrębie wywołania. Kto ponawia operację
  /// później (kolejka offline), podaje zapamiętany klucz.
  Future<Task> createTask(
    int projectId,
    NewTask input, {
    String? idempotencyKey,
  }) async => Task.fromJson(
    await _sendWith(
      'POST',
      '$apiPrefix/projects/$projectId/tasks',
      body: input.toJson(),
      idempotencyKey: idempotencyKey ?? newIdempotencyKey(),
    ) as Map<String, Object?>,
  );

  Future<Task> updateTask(int id, TaskPatch patch) async => Task.fromJson(
    await _send('PATCH', '$apiPrefix/tasks/$id', patch.toJson())
        as Map<String, Object?>,
  );

  Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');

  /// Urządzenia do powiadomień (moduł 6.4).
  Future<List<Device>> listDevices() async => [
    for (final d in await _send('GET', '$apiPrefix/devices') as List)
      Device.fromJson(d as Map<String, Object?>),
  ];

  Future<DeviceRegistration> registerDevice(NewDevice device) async =>
      DeviceRegistration.fromJson(
        await _send('POST', '$apiPrefix/devices', device.toJson())
            as Map<String, Object?>,
      );

  Future<void> removeDevice(int id) =>
      _send('DELETE', '$apiPrefix/devices/$id');

  /// Zmiany w projekcie od numeru [since]; bez niego pełny stan (moduł 6.2).
  Future<ProjectChanges> getChanges(int projectId, {int? since}) async =>
      ProjectChanges.fromJson(
        await _send(
          'GET',
          Uri(
            path: '$apiPrefix/projects/$projectId/changes',
            queryParameters: {'since': ?since?.toString()},
          ).toString(),
        ) as Map<String, Object?>,
      );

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
  Future<Object?> _send(String method, String path, [Object? body]) =>
      _sendWith(method, path, body: body);

  Future<Object?> _sendWith(
    String method,
    String path, {
    Object? body,
    String? idempotencyKey,
  }) {
    http.BaseRequest build() {
      final request = http.Request(method, baseUrl.resolve(path));
      if (idempotencyKey != null) {
        request.headers[idempotencyKeyHeader] = idempotencyKey;
      }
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
    var response = await _sendWithRetries(build, used);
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
      response = await _sendWithRetries(build, await tokens.read());
    }
    final text = utf8.decode(response.bodyBytes);
    if (response.statusCode >= 400) {
      throw ApiException(_problemFrom(response, text));
    }
    return text.isEmpty ? null : jsonDecode(text);
  }

  static const _idempotentMethods = {'GET', 'HEAD', 'PUT', 'DELETE'};
  final _jitter = Random();

  /// Ponawia żądanie, ale tylko gdy powtórzenie jest bezpieczne: metody
  /// idempotentne i `POST` z kluczem idempotencji. Zwykły `POST` po
  /// utracie odpowiedzi mógł się już wykonać; drugi utworzyłby duplikat.
  Future<http.Response> _sendWithRetries(
    http.BaseRequest Function() build,
    TokenPair? tokens,
  ) async {
    for (var attempt = 1; ; attempt++) {
      final request = build();
      final last =
          attempt >= maxAttempts ||
          !(_idempotentMethods.contains(request.method) ||
              request.headers.containsKey(idempotencyKeyHeader));
      try {
        final response = await _sendOnce(request, tokens).timeout(timeout);
        if (response.statusCode != 503 || last) return response;
      } on http.ClientException {
        if (last) rethrow;
      } on TimeoutException {
        // Przekroczenie czasu nie przerywa żądania: serwer mógł je wykonać.
        if (last) rethrow;
      }
      final delay = retryDelay * pow(2, attempt - 1);
      await Future<void>.delayed(delay * (0.5 + _jitter.nextDouble() * 0.5));
    }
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (498 linii)</summary>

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
import 'package:taskboard_client/src/replica_file.dart';
import 'package:taskboard_client/src/sse.dart';
import 'package:taskboard_client/src/webhook_listener.dart';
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
  events <projekt> [--since=N] to samo przez Server-Sent Events

Praca offline (lokalna kopia projektu, bez połączenia z serwerem):
  local <projekt>              zadania z kopii i liczba zmian w kolejce
  local-add <projekt> <tytuł>  nowe zadanie
  local-done <projekt> <zad.>  oznacz jako zrobione
  local-title <projekt> <zad.> <tytuł>
                               zmień tytuł
  local-rm <projekt> <zad.>    usuń zadanie
  sync <projekt>               wyślij kolejkę i pobierz zmiany innych
  Nowe zadania mają ujemne id; podawaj je po --, np. local-done 1 -- -1

Powiadomienia (moduł 6.4):
  devices                      zarejestrowane urządzenia
  device-add-file              powiadomienia do pliku na serwerze
  device-add-webhook <port>    webhook na http://localhost:<port>/hook
  device-rm <urządzenie>       wyrejestruj urządzenie
  webhook-listen <port> [--fail=N]
                               odbieraj webhooki (N pierwszych: błąd 500)''';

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
    ..addOption('fail', defaultsTo: '0')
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
    case [
      'local' || 'local-add' || 'local-done' || 'local-title' || 'local-rm',
      final id,
      ...final rest,
    ]:
      final projectId = int.parse(id);
      final file = ReplicaFile(projectId);
      final replica = file.load(projectId);
      try {
        switch ([args.rest.first, ...rest]) {
          case ['local']:
            final tasks = replica.tasks.values.toList()
              ..sort((a, b) => a.id.compareTo(b.id));
            tasks.forEach(printTask);
            print(
              'W kolejce: ${replica.pending.length}, '
              'ostatnia zmiana z serwera: ${replica.lastSeq ?? '-'}',
            );
          case ['local-add', final title]:
            printTask(replica.add(NewTask(title: title)));
          case ['local-done', final task]:
            replica.update(int.parse(task), const TaskPatch(done: true));
          case ['local-title', final task, final title]:
            replica.update(int.parse(task), TaskPatch(title: title));
          case ['local-rm', final task]:
            replica.delete(int.parse(task));
          default:
            stderr.writeln(_usage);
            return 64;
        }
      } on ArgumentError catch (e) {
        stderr.writeln('Nie ma zadania ${e.invalidValue} w lokalnej kopii');
        return 1;
      }
      file.save(replica);
    case ['sync', final id]:
      final projectId = int.parse(id);
      final file = ReplicaFile(projectId);
      final replica = file.load(projectId);
      try {
        final report = await synchronize(api, replica);
        print(
          'Wysłano: ${report.pushed}, '
          '${report.snapshot ? 'pobrano pełny stan' : 'pobrano zmian: ${report.pulled}'}, '
          'ostatnia zmiana: ${replica.lastSeq}',
        );
        report.conflicts.forEach(print);
      } finally {
        file.save(replica); // także po błędzie: wysłane zmiany są już z kolejki
      }
    case ['devices']:
      for (final d in await api.listDevices()) {
        print('${d.id}\t${d.kind.name}\t${d.address}');
      }
    case ['device-add-file']:
      final registered = await api.registerDevice(
        const NewDevice(kind: DeviceKind.file),
      );
      print('Zarejestrowano urządzenie ${registered.device.id} (plik)');
    case ['device-add-webhook', final port]:
      final registered = await api.registerDevice(
        NewDevice(
          kind: DeviceKind.webhook,
          address: 'http://localhost:$port/hook',
        ),
      );
      // Sekret serwer pokazuje tylko raz: zapisujemy go dla odbiornika.
      webhookSecretFile(int.parse(port)).writeAsStringSync(registered.secret);
      print(
        'Zarejestrowano urządzenie ${registered.device.id}: '
        '${registered.device.address}',
      );
    case ['device-rm', final id]:
      await api.removeDevice(int.parse(id));
      print('Usunięto urządzenie $id');
    case ['webhook-listen', final port]:
      final secretFile = webhookSecretFile(int.parse(port));
      if (!secretFile.existsSync()) {
        stderr.writeln('Brak sekretu: najpierw device-add-webhook $port');
        return 1;
      }
      await listenForWebhooks(
        int.parse(port),
        secretFile.readAsStringSync(),
        failFirst: int.parse(args.option('fail')!),
      );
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

## 7. Sprawdzenie

Serwer z dopuszczonym `localhost` dla webhooków:

```bash
WEBHOOKS_ALLOW_LOCALHOST=true dart run bin/server.dart
```

Ala rejestruje webhook i nasłuchuje (w osobnym terminalu); odbiornik udaje awarię przy dwóch pierwszych żądaniach:

```
[ala] $ taskboard_client device-add-webhook 9876
Zarejestrowano urządzenie 1: http://localhost:9876/hook
[ala] $ taskboard_client devices
1	webhook	http://localhost:9876/hook
[ala] $ taskboard_client webhook-listen 9876 --fail=2
```

Olek dodaje i odznacza zadanie:

```
[olek] $ taskboard_client task-add 1 Powiadom mnie
2	[ ] Powiadom mnie  v1
[olek] $ taskboard_client task-done 2
2	[x] Powiadom mnie  v2
```

Terminal Ali:

```
Czekam na webhooki: http://localhost:9876/hook (Ctrl+C kończy)
Doręczenie 1: udajemy awarię (500)
Doręczenie 2: udajemy awarię (500)
Doręczenie 1: task.created zadanie 2 „Powiadom mnie” (projekt 1, autor 2)
Doręczenie 2: task.updated zadanie 2 „Powiadom mnie” (projekt 1, autor 2)
```

Oba powiadomienia za pierwszym razem dostały `500` i zostały wysłane ponownie po około 2 sekundach. Olek zmiany wprowadził natychmiast: jego żądania nie czekały na webhook. Kolejka w bazie:

```
$ sqlite3 -header -column data/taskboard.db "SELECT id, device_id, attempts, sent_at IS NOT NULL AS sent, substr(last_error, 1, 40) AS last_error FROM notification_outbox ORDER BY id DESC LIMIT 2"
id  device_id  attempts  sent                last_error
--  ---------  --------  ----  ---------------------------------------
 2          1         1     1  HttpException: Webhook odpowiedział 500
 1          1         1     1  HttpException: Webhook odpowiedział 500
```

Adres metadanych chmury zostaje odrzucony także przy `WEBHOOKS_ALLOW_LOCALHOST=true`:

```
$ curl -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
    -d '{"kind":"webhook","address":"http://169.254.169.254/latest/meta-data"}' \
    http://localhost:8080/api/devices
{"type":"validation","title":"Niepoprawne dane","status":422,"errors":[{"field":"address","message":"Adresy lokalne i prywatne są niedozwolone"}],"requestId":"1f7064cc522f4c977e919fdc01a14e89"}
```

Kanał plikowy: Olek rejestruje urządzenie typu `file`, a Ala zmienia zadanie:

```
[olek] $ taskboard_client device-add-file
Zarejestrowano urządzenie 2 (plik)
[ala] $ taskboard_client task-title 2 Powiadom Olka
2	[x] Powiadom Olka  v3
$ cat data/notifications/user-2.jsonl
{"event":"task.updated","projectId":1,"taskId":2,"title":"Powiadom Olka","actorId":1}
```

> **We Flutterze:** aplikacja pobiera token z pakietu `firebase_messaging` (`FirebaseMessaging.instance.getToken()`) i rejestruje go jako urządzenie `fcm`. Token potrafi się zmienić (`onTokenRefresh`), więc rejestrację trzeba wtedy powtórzyć, a przy wylogowaniu urządzenie wyrejestrować. Inaczej telefon dostaje powiadomienia z konta, z którego się wylogowano.

> **W produkcji:** adapter FCM wysyła `POST https://fcm.googleapis.com/v1/projects/<projekt>/messages:send` z tokenem OAuth konta serwisowego Google; APNs przyjmuje żądania HTTP/2 z tokenem JWT podpisanym kluczem z konta Apple. Odpowiedź „token nieważny” (`UNREGISTERED` w FCM, `410` w APNs) oznacza, że aplikację odinstalowano: urządzenie trzeba usunąć, a nie ponawiać. Treści powiadomień na zablokowanym ekranie widzi każdy, więc nie umieszcza się w nich danych wrażliwych.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Gdzie wysyłać? | rejestracja urządzeń: `POST /api/devices` | W aplikacji mobilnej trafia tu token FCM/APNs. |
| Kiedy wysyłać? | po zmianie zadania: wpis w `notification_outbox` | Żądanie nie czeka na wolny kanał. |
| Kto wysyła? | `NotificationDispatcher` w tle: co sekundę i po każdym wpisie | Jedno przejście naraz. |
| Nieudana wysyłka | ponowienie za 2ⁿ s (najwyżej 1 h), po 8 próbach „martwe” | Bez limitu zepsuty adres zapychałby kolejkę na zawsze. |
| Gwarancja | „co najmniej raz” | Odbiorca pomija powtórzenia po `x-taskboard-delivery`. |
| Autentyczność | podpis HMAC-SHA256 z czasem: `t=…,v1=…` | Porównanie w stałym czasie, tolerancja 5 minut. |
| SSRF | tylko HTTPS i adresy publiczne; `localhost` tylko z `WEBHOOKS_ALLOW_LOCALHOST` | Bez przekierowań; nazwy DNS sprawdzaj też przy wysyłce. |
| Kanały | `Notifier`: `FileNotifier`, `WebhookNotifier` | Dodanie FCM to nowa klasa, bez zmian w kolejce. |

## Podsumowanie

- Wysyłka powiadomień nie należy do obsługi żądania: żądanie zapisuje wpis w kolejce (*outbox*), a dyspozytor wysyła w tle.
- Kolejka w bazie przeżywa restart, ma licznik prób, rosnące przerwy i „martwe” powiadomienia po wyczerpaniu prób.
- Kanały są wymienne za interfejsem `Notifier`. Plik i webhook do ćwiczeń, FCM i APNs w produkcji.
- Doręczenie jest „co najmniej raz”, więc odbiorca pomija powtórzenia po numerze doręczenia.
- Webhooki są podpisane HMAC z czasem, a odbiorca porównuje podpis w stałym czasie.
- Adres podany przez użytkownika to ryzyko SSRF: tylko HTTPS, tylko adresy publiczne, bez przekierowań.

---

## Ćwiczenia

### Ćwiczenie 1: Ile prób i kiedy? (Przewidź wynik)

Webhook Ali jest niedostępny od 12:00:00, a o 12:00:00 powstaje powiadomienie. Kolejka ma `maxAttempts = 8`, dyspozytor działa co sekundę, a każda próba kończy się błędem od razu. O której będą kolejne próby, kiedy powiadomienie stanie się martwe i co się stanie, jeśli webhook wróci o 12:01:00?

<details><summary>Odpowiedź</summary>

Przerwa po n-tej porażce to 2ⁿ s:

| Próba | Czas | Następna za |
|-------|------|-------------|
| 1 | 12:00:00 | 2 s |
| 2 | 12:00:02 | 4 s |
| 3 | 12:00:06 | 8 s |
| 4 | 12:00:14 | 16 s |
| 5 | 12:00:30 | 32 s |
| 6 | 12:01:02 | 64 s |
| 7 | 12:02:06 | 128 s |
| 8 | 12:04:14 | martwe |

(Takt co sekundę może przesunąć każdą próbę o ułamek sekundy.)

Jeśli webhook wróci o 12:01:00, próba 6 o 12:01:02 się uda. Gdyby wrócił dopiero o 12:05, powiadomienie jest już martwe i nie zostanie wysłane.

</details>

### Ćwiczenie 2: Odbiornik webhooków (Znajdź błąd)

```dart nocheck
await for (final request in server) {
  final body = await utf8.decodeStream(request);
  final signature = request.headers.value('x-taskboard-signature')!;
  final expected = Hmac(sha256, utf8.encode(secret)).convert(utf8.encode(body));
  if (signature.contains('$expected')) {
    final event = jsonDecode(body);
    await chargeCustomer(event['taskId']); // np. naliczenie opłaty
  }
  request.response.statusCode = 200;
  await request.response.close();
}
```

Wskaż co najmniej pięć problemów.

<details><summary>Odpowiedź</summary>

1. **Podpis bez czasu:** liczony z samej treści, a nie z `"<t>.<treść>"`. Nie pasuje do naszego formatu, a gdyby pasował, przechwycone żądanie można by powtarzać w nieskończoność.
2. **`contains` zamiast porównania pola `v1`,** w dodatku nie w stałym czasie.
3. **Brak pomijania powtórzeń:** przy doręczeniu „co najmniej raz” ta sama opłata zostanie naliczona dwa razy. Potrzebny zbiór numerów `x-taskboard-delivery`, najlepiej trwały (w bazie).
4. **`200` także przy złym podpisie:** nadawca myśli, że wszystko w porządku, a odbiorca po cichu odrzuca.
5. **`!` na nagłówku:** brak nagłówka wywraca pętlę obsługi wyjątkiem.
6. **Długa praca przed odpowiedzią:** `chargeCustomer` może trwać dłużej niż limit czasu nadawcy (10 s), który uzna doręczenie za nieudane i wyśle je ponownie. Lepiej zapisać zdarzenie, odpowiedzieć `204` i przetworzyć je w tle (odbiorca też może mieć swój outbox).

</details>

### Ćwiczenie 3: Wysyłka równoległa (Zadanie)

`runOnce` wysyła powiadomienia po kolei. Jeden wolny webhook (10 s) opóźnia wszystkie następne. Zmień dyspozytor tak, żeby wysyłał równolegle, najwyżej 8 naraz, ale **nigdy dwóch powiadomień na to samo urządzenie jednocześnie**, bo odbiorca mógłby dostać je w odwrotnej kolejności. Jak to sprawdzisz testem?

<details><summary>Propozycja rozwiązania</summary>

- Pogrupuj `outbox.due()` po urządzeniu (trzeba dodać `deviceId` do `Delivery`). Każda grupa to sekwencyjna pętla, jak dotąd.
- Uruchamiaj grupy przez prosty limiter: pula 8 „slotów”, np. lista `Future` i `Future.any` po zapełnieniu, albo podział grup na partie po 8 i `Future.wait` dla każdej partii (prościej, choć mniej wydajnie).
- `markSent` i `markFailed` są synchroniczne (SQLite), więc równoległe zadania nie wejdą sobie w drogę przy zapisie wyniku.
- Test: `FakeNotifier`, którego `send` czeka na `Completer` przypisany do urządzenia. Sprawdź, że przy dwóch urządzeniach oba `send` zaczęły się, zanim którykolwiek się skończył, a przy dwóch powiadomieniach na jedno urządzenie drugie zaczęło się dopiero po zakończeniu pierwszego.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Idempotencja i ponawianie](03-idempotencja.md) · **Następny moduł:** [Testy handlerów i repozytoriów](../07-testing/01-testy-jednostkowe.md) · [Spis treści](../README.md)
