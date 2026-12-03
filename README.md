# Samouczek: backend w Darcie dla aplikacji Flutter

Samouczek dla osób, które znają Darta (na przykład z [pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/README.md)) i chcą zbudować **własny backend dla aplikacji Flutter**: z REST API, bazą danych SQLite, logowaniem, szyfrowaniem TLS, aktualizacjami na żywo przez WebSocket, synchronizacją offline i powiadomieniami. Nie powtarza podstaw języka, tylko odsyła do odpowiednich modułów pierwszego samouczka. Wyjaśnia za to od zera wszystko, co dotyczy backendu, i skupia się na pułapkach: blokowaniu pętli zdarzeń, bezpieczeństwie i zachowaniu klientów mobilnych w słabej sieci.

Wszystkie przykłady są zweryfikowane na **Dart SDK 3.14**. Każdy blok kodu kompiluje się i uruchamia, każde `// Oczekiwane wyjście:` i każda pokazana odpowiedź serwera pochodzą z prawdziwego uruchomienia.

## Wszystko na jednym komputerze

Samouczek przechodzisz w całości na `localhost`. Nie potrzebujesz telefonu, emulatora ani kont w Google, Apple czy Firebase. Tam, gdzie produkcja wymaga zewnętrznych usług (logowanie przez Google i Apple, powiadomienia push), ćwiczenia korzystają z lokalnych odpowiedników, a różnice opisują ramki **„W produkcji”**.

| Narzędzie | Status |
|-----------|--------|
| Dart SDK 3.14+, `curl` | wymagane |
| `sqlite3` (CLI) | zalecane (na macOS jest w systemie) |
| `openssl` | od modułu 4.1 (na macOS i Linuksie zwykle jest w systemie) |
| Flutter SDK | opcjonalny, tylko moduł 9.2 |
| `jq` | opcjonalny, tylko moduł 9.2 (`tool/local_config.sh`; na macOS 15+ jest w systemie) |
| Docker albo Podman | opcjonalny, tylko część modułu 8.3 |

## Projekt: tablica zadań

Przez cały samouczek budujesz jeden projekt, **tablicę zadań** (`taskboard`): użytkownicy zakładają projekty, a w nich zadania. To monorepo oparte na pub workspaces:

```
taskboard/
└── packages/
    ├── taskboard_shared/   ← modele, walidacja, protokół (czysty Dart, bez dart:io i Fluttera)
    ├── taskboard_server/   ← serwer: shelf + SQLite
    ├── taskboard_client/   ← klient wiersza poleceń do ćwiczeń
    ├── taskboard_idp/      ← minimalny lokalny dostawca tożsamości OIDC (od modułu 4.4)
    └── taskboard_app/      ← minimalna aplikacja Flutter, desktop lub web (moduł 9.2)
```

Identyfikatory w kodzie projektu są po angielsku, a komentarze, komunikaty i krótkie przykłady w modułach po polsku.

## Jak korzystać

1. Zacznij od modułów 0.1–0.3. Przygotowują środowisko i szkielet projektu.
2. Krótkie przykłady uruchamiasz w projekcie-brudnopisie `proba` (moduł 0.2). Pliki tablicy zadań mają w pierwszej linii komentarz `// Plik: ścieżka`. Gdy moduł zmienia plik, który już znasz, tekst pokazuje tylko zmiany, a aktualna wersja całego pliku czeka w rozwijanym bloku pod nimi.
3. Przykłady HTTP mają postać „komenda `curl` + dokładna odpowiedź”. Nagłówki zmienne w czasie, jak `date`, będą u ciebie inne.
4. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań. Wiele z nich rozbudowuje tablicę zadań.

### Jak testować przykłady

| Narzędzie | Od kiedy | Do czego |
|-----------|----------|----------|
| `curl -i` | od początku | każde żądanie HTTP, z podglądem statusu i nagłówków |
| Klient CLI (`taskboard_client`) | moduł 0.3, kilku użytkowników od 3.4, WebSockety od 5.1 | scenariusze wieloetapowe i połączenia na żywo |
| `dart test` | rozwiązania od początku, cała sekcja 7 | automatyczne sprawdzanie ćwiczeń |
| Aplikacja Flutter na hoście | moduł 9.2 | demonstracja całości |

Przykłady w modułach 1–3 i większość ćwiczeń po module 4.1 używają zwykłego HTTP, żeby komendy `curl` były krótkie i czytelne. Serwer ma przełącznik TLS, a projekt końcowy działa domyślnie po HTTPS.

### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze elementy tematu i to, co może zaskoczyć, w jednej tabeli do szybkiego powrotu |
| **Pułapka** | Miejsce, w którym intuicja prowadzi do błędu |
| **We Flutterze** | Jak temat wygląda po stronie aplikacji, także na telefonie (tylko notka, bez ćwiczenia) |
| **W produkcji** | Czym prawdziwe wdrożenie różni się od wersji ćwiczeniowej |
| `// Plik: ścieżka` | Plik projektu tablicy zadań, ścieżka względem katalogu `taskboard/` |
| blok `diff` | Zmiany w pliku znanym z wcześniejszego modułu: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełny plik po zmianach jest pod diffem, w rozwijanym bloku „Pełny plik po zmianach” |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

## Spis treści

Moduły bez linku są w przygotowaniu. Moduły oznaczone *(opcjonalny)* można pominąć bez straty dla głównego wątku.

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Backend w Darcie w pigułce](00-start/01-backend-w-pigulce.md) | beginner | Pętla zdarzeń w serwerze i co ją blokuje, ekosystem (shelf, Dart Frog, Serverpod, Firebase), mapa samouczka. |
| 0.2 | [Narzędzia i środowisko](00-start/02-narzedzia-i-srodowisko.md) | beginner | `curl`, zmienne środowiskowe, adres nasłuchu, zajęte porty, hot reload serwera, `sqlite3` CLI. |
| 0.3 | [Monorepo i wspólny kod](00-start/03-monorepo-i-wspolny-kod.md) | beginner | Pub workspaces, pakiet wspólny bez `dart:io`, szkielet tablicy zadań: serwer, klient CLI, testy. |

### 1. HTTP od podstaw
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Model shelf: Handler, Request, Response](01-http/01-model-shelf.md) | beginner | Handler jako funkcja, niezmienny `Request`, `request.context`, treść czytana tylko raz. |
| 1.2 | [Pipeline i middleware](01-http/02-pipeline-middleware.md) | intermediate | Middleware jako funkcja wyższego rzędu, kolejność warstw, identyfikator żądania, pomiar czasu. |
| 1.3 | [Routing](01-http/03-routing.md) | beginner | `shelf_router`: parametry ścieżki i zapytania, `mount`, 404 i 405, pliki statyczne. |

### 2. REST i JSON API
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Projektowanie REST API](02-rest/01-projektowanie-rest.md) | intermediate | Zasoby, metody, kody statusu, idempotencja, paginacja, filtrowanie, `ETag`. |
| 2.2 | [Modele i JSON we wspólnym pakiecie](02-rest/02-modele-json.md) | intermediate | Ręczny JSON kontra `json_serializable`, daty, `null` kontra brak pola w `PATCH`. |
| 2.3 | [Walidacja i obsługa błędów](02-rest/03-walidacja-bledy.md) | intermediate | Walidacja w `shared` i ponownie na serwerze, `sealed class ApiError`, Problem Details (RFC 9457). |
| 2.4 | [Dokumentacja API: OpenAPI](02-rest/04-openapi.md) | intermediate | Opis API jako kontrakt, generowanie i serwowanie specyfikacji. |
| 2.5 | [Pliki i zewnętrzne API](02-rest/05-pliki-zewnetrzne-api.md) | intermediate | Upload multipart, limity rozmiaru, miniatury; `package:http` z timeoutem. |

### 3. Bazy danych: SQLite
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [`package:sqlite3`](03-sqlite/01-sqlite3.md) | intermediate | Prepared statements, parametry kontra SQL injection, typy, `ResultSet`. |
| 3.2 | [Schemat i migracje](03-sqlite/02-migracje.md) | intermediate | `PRAGMA user_version`, migracje jako lista, klucze obce, tabele `STRICT`. |
| 3.3 | [Repozytorium i transakcje](03-sqlite/03-repozytorium.md) | intermediate | Mapowanie wierszy na modele, `BEGIN IMMEDIATE`, baza w pamięci w testach. |
| 3.4 | [Optimistic locking](03-sqlite/04-optimistic-locking.md) | intermediate | Kolumna `version` i `409 Conflict` przy równoczesnej edycji. |
| 3.5 | [Współbieżność i wydajność](03-sqlite/05-wydajnosc.md) | advanced | Synchroniczne API a pętla zdarzeń, WAL, `busy_timeout`, isolate, indeksy, FTS5. |
| 3.6 | [Przegląd: Drift](03-sqlite/06-drift.md) *(opcjonalny)* | intermediate | Kiedy biblioteka z typowanymi zapytaniami zamiast czystego SQL-a. |

### 4. Uwierzytelnianie i bezpieczeństwo
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [TLS: szyfrowanie transportu](04-security/01-tls.md) | advanced | Własne CA, certyfikaty z SAN, `SecurityContext`, `wss://`, diagnostyka, HSTS, mTLS. |
| 4.2 | [Hasła i konta](04-security/02-hasla-konta.md) | advanced | Argon2id/PBKDF2, rejestracja, weryfikacja e-maila, reset hasła, limit prób logowania. |
| 4.3 | [Tokeny dla aplikacji](04-security/03-tokeny.md) | advanced | Access i rotowany refresh token, sesje per urządzenie, wylogowanie, unieważnianie. |
| 4.4 | [Logowanie przez zewnętrznego dostawcę (OIDC)](04-security/04-oidc.md) | advanced | Lokalny dostawca tożsamości, JWKS, weryfikacja ID tokenu; Google i Apple w produkcji. |
| 4.5 | [Autoryzacja](04-security/05-autoryzacja.md) | intermediate | Role w projekcie, sprawdzanie właściciela zasobu (IDOR), klucze API. |
| 4.6 | [Bezpieczeństwo w praktyce](04-security/06-bezpieczenstwo-w-praktyce.md) | intermediate | Rate limiting, nagłówki bezpieczeństwa, sekrety, audyt zależności, CORS, CSRF, XSS. |

### 5. Dane na żywo
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Podstawy WebSocket](05-live/01-websocket.md) | intermediate | `shelf_web_socket`, klient `web_socket_channel`, ping, kody zamknięcia. |
| 5.2 | [Protokół wiadomości w `shared`](05-live/02-protokol.md) | intermediate | Koperta JSON z typem, wiadomości jako `sealed class`, wersjonowanie protokołu. |
| 5.3 | [Rozgłaszanie i stan połączeń](05-live/03-rozglaszanie.md) | advanced | Pokoje, zmiany z REST do WebSocket, auth przy połączeniu, `Origin`, wolni klienci. |
| 5.4 | [Ponowne łączenie i nadrabianie](05-live/04-nadrabianie.md) | advanced | Numery sekwencyjne zdarzeń, resynchronizacja, reconnect z backoffem. |
| 5.5 | [Server-Sent Events](05-live/05-sse.md) *(opcjonalny)* | intermediate | Prostsza alternatywa dla przepływu od serwera do klienta. |

### 6. Klienci aplikacyjni: niestabilna sieć i stare wersje
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Wersjonowanie API i wymuszanie aktualizacji](06-apps/01-wersjonowanie.md) | intermediate | `X-App-Version`, zmiany wstecznie zgodne, minimalna wersja aplikacji. |
| 6.2 | [Offline i synchronizacja](06-apps/02-synchronizacja.md) | advanced | Synchronizacja przyrostowa, tombstones, rozwiązywanie konfliktów. |
| 6.3 | [Idempotencja i ponawianie](06-apps/03-idempotencja.md) | advanced | `Idempotency-Key`, retry z timeoutem, middleware „chaos” w trybie deweloperskim. |
| 6.4 | [Powiadomienia poza aplikacją](06-apps/04-powiadomienia.md) | advanced | Wzorzec outbox, wysyłka w tle, interfejs `Notifier`; FCM i APNs w produkcji. |

### 7. Testowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Testy handlerów i repozytoriów](07-testing/01-testy-jednostkowe.md) | intermediate | Handler bez sieci, baza w pamięci, testy middleware i auth, atrapy. |
| 7.2 | [Testy integracyjne](07-testing/02-testy-integracyjne.md) | advanced | Serwer na porcie `0`, klient z `shared`, WebSockety, synchronizacja, testy pod „chaosem”. |

### 8. Produkcja
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 8.1 | [Logi, monitoring i zamykanie](08-production/01-logi-zamykanie.md) | intermediate | Logi strukturalne, log audytowy, health check, graceful shutdown. |
| 8.2 | [Wiele rdzeni](08-production/02-wiele-rdzeni.md) *(opcjonalny)* | advanced | `bind(shared: true)` i jego ograniczenia przy SQLite i WebSocketach. |
| 8.3 | [Wdrożenie](08-production/03-wdrozenie.md) | advanced | `dart build cli`, TLS w produkcji, Let's Encrypt, kopie zapasowe SQLite, obraz kontenera. |

### 9–10. Projekt końcowy i dalsze kroki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 9.1 | [Backend tablicy zadań](09-capstone/01-backend.md) | advanced | Wszystko razem po HTTPS, przegląd architektury, lista kontrolna bezpieczeństwa. |
| 9.2 | [Podłączenie aplikacji Flutter](09-capstone/02-aplikacja-flutter.md) *(opcjonalny)* | intermediate | Aplikacja desktop lub web na hoście: klient API, tokeny, WebSocket, synchronizacja. |
| 10.1 | [Co dalej](10-next/01-co-dalej.md) | beginner | Serverpod, Dart Frog, PostgreSQL, zewnętrzni dostawcy tożsamości, gRPC, prawdziwe urządzenia. |
