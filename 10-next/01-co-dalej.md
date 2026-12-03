---
id: "10.1"
title: "Co dalej"
difficulty: "beginner"
section: "10-next"
prerequisites:
  - "Backend tablicy zadań"
---

# 10.1 Co dalej

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Backend tablicy zadań](../09-capstone/01-backend.md)
- **Cele nauki:**
  1. Rozpoznać, które elementy zbudowane ręcznie dają gotowe frameworki i usługi
  2. Wiedzieć, co zmienia się przy przejściu z SQLite na PostgreSQL i z jednego serwera na wiele
  3. Wiedzieć, kiedy oddać uwierzytelnianie zewnętrznemu dostawcy
  4. Zaplanować drogę od aplikacji na hoście do aplikacji na prawdziwych urządzeniach

Tablica zadań jest gotowa: działa na jednym serwerze, z bazą SQLite, własnym uwierzytelnianiem i aplikacją uruchamianą na tym samym komputerze. Prawdziwe projekty szybko wychodzą poza te założenia. Ten moduł przegląda najczęstsze kierunki dalszej drogi i dla każdego pokazuje, co z samouczka przenosi się bez zmian, a czego trzeba się jeszcze nauczyć.

---

## 1. Co zbudowaliśmy ręcznie, a co dają frameworki

Ten samouczek celowo budował wszystko z małych klocków: shelf, `sqlite3`, `crypto`, `web_socket_channel`. Dzięki temu wiesz, **co** dzieje się w środku: dlaczego middleware ma kolejność, skąd bierze się `409`, dlaczego token odświeżania jest jednorazowy, czemu kanał na żywo potrzebuje numerów zdarzeń. Frameworki robią wiele z tych rzeczy za ciebie, ale nie zwalniają z rozumienia ich. Gdy coś się psuje, debuguje się mechanizm, a nie framework.

### Serverpod

Serverpod to pełny framework backendowy w Darcie, pomyślany dla aplikacji Flutter. Modele i punkty końcowe opisuje się w plikach konfiguracyjnych, a narzędzie generuje kod serwera, klienta dla Fluttera i migracje bazy PostgreSQL. Ma wbudowane strumienie na żywo, uwierzytelnianie, pamięć podręczną i zadania w tle.

W tym samouczku odpowiadają temu: pakiet `taskboard_shared` (wspólne modele, sekcja 0), `TaskboardApi` (klient, moduł 2.3), protokół na żywo w `shared` (moduł 5.2) i migracje (moduł 3.2). Różnica: tam generuje je narzędzie, tu pisaliśmy je sami i mogliśmy decydować o każdym szczególe, np. o formacie błędów Problem Details czy o synchronizacji offline.

### Dart Frog

Dart Frog to lżejszy framework zbudowany na shelf. Trasy wynikają ze struktury katalogów (`routes/projects/[id]/tasks.dart`), a middleware i wstrzykiwanie zależności mają gotowy schemat. Wszystko z sekcji 1 (handlery, `Request`, `Response`, middleware jako funkcje) przenosi się prawie bez zmian. Wiele middleware z tego samouczka (`requestId`, `errorHandling`, `securityHeaders`, `cors`, `idempotency`) da się użyć wprost, bo to zwykłe `Middleware` z shelf.

### Kiedy który

- **Sam shelf** (jak tutaj): gdy chcesz pełnej kontroli, mały serwer albo usługę o nietypowych wymaganiach.
- **Dart Frog:** gdy chcesz struktury i konwencji, ale wciąż blisko shelf.
- **Serverpod:** gdy budujesz backend głównie dla aplikacji Flutter i wolisz generowany kod zamiast pisania warstwy komunikacji ręcznie.

## 2. PostgreSQL

SQLite wystarcza zaskakująco długo (moduł 8.2: ponad sto milionów odczytów dziennie na jednym rdzeniu), ale ma granice: jeden zapisujący naraz, jeden serwer, brak dostępu przez sieć. Przy kilku instancjach serwera albo dużym ruchu zapisów naturalnym następnym krokiem jest PostgreSQL (pakiet `postgres` w Darcie).

Co się zmienia:

- **Zapytania są asynchroniczne.** Wszystkie miejsca, w których polegaliśmy na tym, że między odczytem a zapisem nie ma `await` (moduły 3.3, 5.4, 6.3), wymagają transakcji albo zapytań atomowych (`INSERT ... ON CONFLICT`, `UPDATE ... WHERE ... RETURNING`).
- **Pula połączeń** zamiast jednego połączenia. Transakcja musi korzystać z jednego połączenia od początku do końca.
- **Repozytorium:** nowa implementacja `TaskboardRepository`. Kontrakt z modułu 3.3 sprawdza ją tymi samymi scenariuszami co SQLite: dopisujesz jedną pozycję w `implementations` (moduł 7.1).
- **Wyszukiwanie:** FTS5 z modułu 3.5 zamienia się na `tsvector` i indeks GIN.
- **Kanał na żywo między instancjami:** `LISTEN/NOTIFY` rozsyła numery nowych zdarzeń do wszystkich serwerów, a każdy czyta zdarzenie z bazy (ćwiczenie 3 w module 8.2).
- **Kopie:** `pg_dump` i ciągła archiwizacja WAL zamiast `VACUUM INTO`.

## 3. Wiele serwerów

Moduł 8.2 wymienił, co w naszym serwerze trzyma stan w pamięci: kanał na żywo, limity żądań, blokady logowania, wysyłka powiadomień. Przy wielu instancjach każdy z tych elementów potrzebuje wspólnego miejsca:

| Element | Wspólne miejsce |
|---------|-----------------|
| Kanał na żywo | pub/sub: `LISTEN/NOTIFY` albo Redis |
| Limity żądań, blokady logowania | Redis (liczniki z wygasaniem) albo równoważnik obciążenia |
| Powiadomienia | rezerwacja wierszy w bazie (`UPDATE ... SET claimed_by = ... WHERE claimed_by IS NULL`) |
| Pliki załączników | magazyn obiektów (S3 i zgodne) zamiast katalogu `DATA_DIR` |
| Sekrety | menedżer sekretów platformy zamiast zmiennych w pliku usługi |

## 4. Zewnętrzny dostawca tożsamości

Moduły 4.2–4.4 zbudowały konta, hasła, tokeny i OIDC samodzielnie. W produkcji często lepiej oddać tę część wyspecjalizowanej usłudze: Keycloak (do samodzielnego utrzymania), Auth0, Firebase Authentication i inne. Dostajesz od razu logowanie przez Google i Apple, uwierzytelnianie dwuskładnikowe, odzyskiwanie konta, wykrywanie podejrzanych logowań i zgodność z przepisami.

Serwer z tego samouczka jest na to przygotowany. `OidcVerifier` z modułu 4.4 sprawdza tokeny dowolnego dostawcy zgodnego z OpenID Connect, a `loginWithIdentity` łączy tożsamość dostawcy z lokalnym kontem. Role w projektach (moduł 4.5), sesje urządzeń i log audytowy zostają u ciebie, bo to logika twojej aplikacji, a nie tożsamość użytkownika.

## 5. gRPC

REST z JSON (sekcja 2) jest czytelny, łatwy do debugowania curlem i przyjazny dla przeglądarek. gRPC (pakiet `grpc`) to alternatywa: kontrakt w plikach `.proto`, generowany kod klienta i serwera, binarny format Protocol Buffers i strumienie w obie strony przez HTTP/2. Sprawdza się między usługami backendowymi i w aplikacjach z dużym ruchem danych. W przeglądarce wymaga dodatkowej warstwy (gRPC-Web). Zasady z modułu 6.1 obowiązują tu tak samo: pola dodaje się, nie usuwa, a stare aplikacje muszą rozumieć nowe wiadomości.

## 6. Prawdziwe urządzenia

Samouczek celowo zakładał pracę na jednym komputerze. Przejście na telefony dokłada rzeczy po stronie aplikacji i infrastruktury, ale prawie nic po stronie serwera:

- **Powiadomienia push:** adaptery `Notifier` dla FCM i APNs (moduł 6.4). Kolejka, ponawianie i rejestracja urządzeń już działają.
- **Adres serwera:** telefon nie zna `localhost`. Potrzebny jest serwer dostępny w sieci, z prawdziwym certyfikatem (Let's Encrypt, moduł 8.3). Lokalne CA na telefonie da się zainstalować, ale aplikacje zwykle mu nie ufają bez dodatkowej konfiguracji.
- **Sieć komórkowa:** zerwane połączenia, przejścia Wi-Fi ↔ LTE, uśpione aplikacje. Tu zwracają się moduły 5.4 (ponowne łączenie), 6.2 (praca offline) i 6.3 (idempotencja).
- **Sklepy:** stare wersje aplikacji żyją miesiącami, więc wersjonowanie API i minimalna wersja (moduł 6.1) przestają być teorią.
- **Prywatność:** zgody na powiadomienia, polityka prywatności, usuwanie konta (ćwiczenie 3 w module 9.1).

---

## Ściągawka

| Kierunek | Co z samouczka się przyda | Co nowego |
|----------|---------------------------|-----------|
| Serverpod | modele w pakiecie wspólnym, protokół na żywo, migracje | generowanie kodu klienta i serwera, ORM dla PostgreSQL |
| Dart Frog | shelf: handlery, middleware, `Request`/`Response` | routing według plików, gotowa struktura projektu |
| PostgreSQL | kontrakt repozytorium, transakcje, optimistic locking | asynchroniczne zapytania, pula połączeń, `LISTEN/NOTIFY` |
| Wiele instancji | moduł 8.2: co jest w pamięci, co w bazie | Redis/pub-sub, wspólne limity, równoważenie obciążenia |
| Zewnętrzny dostawca tożsamości | OIDC (moduł 4.4), sesje i role | Keycloak, Auth0, Firebase Auth, logowanie przez Google/Apple |
| gRPC | protokół w `shared`, wersjonowanie | Protocol Buffers, generowany kod, strumienie dwukierunkowe |
| Prawdziwe urządzenia | wszystko po stronie serwera | FCM/APNs, podpisywanie aplikacji, sklepy, sieć komórkowa |

---

## Podsumowanie

- Frameworki (Serverpod, Dart Frog) dają gotowe to, co tu powstało ręcznie. Znajomość mechanizmów pomaga je dobrze wykorzystać i debugować.
- PostgreSQL wymaga zastąpienia założenia „między odczytem a zapisem nie ma `await`” transakcjami i zapytaniami atomowymi; kontrakt repozytorium sprawdzi nową implementację.
- Wiele instancji to stan we wspólnych miejscach: pub/sub, Redis, magazyn obiektów.
- Zewnętrzny dostawca tożsamości zastępuje konta i hasła, ale role, sesje i audyt zostają w aplikacji.
- Przejście na prawdziwe urządzenia dotyczy głównie aplikacji i infrastruktury; serwer z tego samouczka jest na nie przygotowany.

---

## Ćwiczenia

### Ćwiczenie 1: Co przenieść? (Przewidź wynik)

Przenosisz serwer z shelf do Dart Frog. Które elementy przeniesiesz bez zmian, które wymagają przepisania, a których framework nie zastąpi?

1. `errorHandling` i `ApiError`
2. `addTaskRoutes` z `shelf_router`
3. `LiveHub` i `liveHandler`
4. `SqliteRepository` i migracje
5. `NotificationDispatcher` i `Maintenance`

<details><summary>Odpowiedź</summary>

1. Bez zmian: to zwykłe `Middleware` z shelf, a Dart Frog używa tych samych typów.
2. Do przepisania: trasy wynikają ze struktury plików, więc każda funkcja `'GET': (request, id) => ...` trafia do pliku w `routes/` z funkcją `onRequest`. Logika wewnątrz (uprawnienia, walidacja, repozytorium) zostaje.
3. Logika centrum zostaje bez zmian, zmienia się tylko miejsce podpięcia `webSocketHandler` (Dart Frog ma do tego pakiet `dart_frog_web_socket`).
4. Bez zmian: framework nie dotyka bazy.
5. Bez zmian, ale trzeba je uruchomić i zatrzymać w punkcie wejścia serwera (Dart Frog pozwala na własny `main`). Framework nie ma wbudowanej kolejki zadań w tle.

</details>

### Ćwiczenie 2: Założenia do sprawdzenia (Znajdź błąd)

Ktoś przeniósł `idempotency` na PostgreSQL, zmieniając tylko wywołania bazy:

```dart nocheck
final stored = await pg.execute('SELECT * FROM idempotency_keys WHERE user_id = \$1 AND key = \$2', [userId, key]);
if (stored.isEmpty) {
  await pg.execute('INSERT INTO idempotency_keys (user_id, key, request_hash, created_at) VALUES (\$1, \$2, \$3, now())', [userId, key, hash]);
  final response = await inner(request);
  // ... zapis odpowiedzi
}
```

Co przestało działać i jak to naprawić?

<details><summary>Odpowiedź</summary>

- Między `SELECT` a `INSERT` jest teraz `await`, a zapytania idą przez pulę połączeń. Dwa równoległe żądania z tym samym kluczem mogą oba zobaczyć pustą tabelę. Jedno wykona `INSERT`, drugie dostanie błąd klucza głównego, czyli `500` zamiast `409`. Przy innym schemacie, bez klucza głównego, oba wykonałyby operację.
- Naprawa: rezerwacja jednym atomowym zapytaniem, `INSERT ... ON CONFLICT (user_id, key) DO NOTHING RETURNING 1`. Gdy nic nie zwróci, klucz już istnieje: wtedy `SELECT` i odtworzenie odpowiedzi albo `409`.
- Ogólniej: każde miejsce oznaczone w samouczku komentarzem „bez `await` między…” to miejsce do przepisania przy zmianie bazy. Warto je wyszukać przed migracją.

</details>

### Ćwiczenie 3: Twój następny projekt (Zadanie)

Wybierz jedną rozbudowę tablicy zadań i zaplanuj ją od API po test integracyjny: przypisywanie zadań osobom z powiadomieniem, komentarze do zadań na żywo, terminy z przypomnieniami w tle albo udostępnianie projektu linkiem z ograniczonym czasem ważności.

<details><summary>Propozycja rozwiązania</summary>

Dla każdej z rozbudów warto przejść tę samą listę, co przez cały samouczek:

1. **Model i walidacja** w `taskboard_shared` (sekcja 2), z polami opcjonalnymi, żeby starsze aplikacje działały (moduł 6.1).
2. **Migracja** i repozytorium z testem kontraktowym (sekcja 3).
3. **Uprawnienia:** kto może to robić? `404` dla obcych, `403` dla zbyt niskiej roli (moduł 4.5).
4. **Kanał na żywo i synchronizacja:** nowe zdarzenia w dzienniku albo nowy typ wiadomości (moduły 5.2, 6.2).
5. **Zadania w tle:** przypomnienia to kolejny wpis w kolejce z terminem `next_attempt_at` (moduł 6.4), a link z czasem ważności to token jak w e-mailach (moduł 4.2).
6. **Audyt** dla zmian uprawnień (moduł 8.1), dokumentacja w OpenAPI i test zgodności (moduł 9.1).
7. **Scenariusz integracyjny** pod chaosem z niezmiennikami (moduł 7.2).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Podłączenie aplikacji Flutter](../09-capstone/02-aplikacja-flutter.md) · **Koniec samouczka.** · [Spis treści](../README.md)
