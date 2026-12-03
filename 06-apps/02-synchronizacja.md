---
id: "6.2"
title: "Offline i synchronizacja"
difficulty: "advanced"
section: "06-apps"
prerequisites:
  - "Ponowne łączenie i nadrabianie"
  - "Optimistic locking"
---

# 6.2 Offline i synchronizacja

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Ponowne łączenie i nadrabianie](../05-live/04-nadrabianie.md), [Optimistic locking](../03-sqlite/04-optimistic-locking.md)
- **Cele nauki:**
  1. Udostępnić synchronizację przyrostową z dziennika zmian, z pełnym stanem jako planem awaryjnym
  2. Rozumieć ślady usunięć (*tombstones*) i to, dlaczego bez nich synchronizacja nie działa
  3. Prowadzić po stronie klienta lokalną kopię z kolejką zmian zrobionych offline
  4. Rozwiązywać konflikty na poziomie pól i mówić użytkownikowi, kiedy jego zmiana coś nadpisała
  5. Projektować kroki synchronizacji tak, żeby powtórzenie ich niczego nie psuło

---

## 1. Aplikacja, która działa bez sieci

Użytkownik w metrze dopisuje „Jajka” do listy zakupów, odznacza „Mleko” i poprawia tytuł innego zadania. Aplikacja nie może odpowiedzieć „brak połączenia”: zmiany mają być widoczne od razu i trafić na serwer, gdy sieć wróci. W tym czasie ktoś inny mógł zmienić te same zadania.

Potrzebujemy:

1. **Lokalnej kopii** projektu, którą aplikacja pokazuje i zmienia bez czekania na serwer.
2. **Kolejki zmian** zrobionych offline, wysyłanej przy najbliższej okazji.
3. **Pobierania zmian innych** od ostatniej synchronizacji, bez pobierania wszystkiego.
4. **Zasad rozwiązywania konfliktów**, gdy dwie osoby zmieniły to samo.

Kanał na żywo z modułów 5.3–5.4 już dostarcza zmiany, gdy aplikacja działa. Synchronizacja obsługuje resztę: start aplikacji, powrót z tła i powrót sieci. Obie korzystają z tego samego dziennika `task_events` i tego samego licznika `seq`.

### Co zbudujemy

1. **Endpoint zmian na serwerze** (sekcja 2): `GET /projects/{id}/changes?since=N` zwraca zmiany z dziennika albo, gdy się nie da, pełny stan projektu. Przy okazji poprawimy wykrywanie przyciętego dziennika z modułu 5.4.
2. **Lokalną kopię we wspólnym kodzie** (sekcja 3): klasę `ProjectReplica` z kolejką zmian i funkcję `synchronize`, która uzgadnia kopię z serwerem.
3. **Rozwiązywanie konfliktów** (sekcja 4): co robić, gdy serwer odpowie `409`, `404` albo `403`.
4. **Testy** (sekcja 5), w tym test z „wyłączoną siecią”.
5. **Pracę offline w CLI** (sekcja 6): polecenia `local-*` i `sync` na kopii zapisanej w pliku JSON.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Serwer: zmiany od numeru N

Nowy endpoint `GET /api/projects/{id}/changes?since=N` ma dwa rodzaje odpowiedzi:

```json
{"lastSeq": 7, "changes": [{"type": "taskChanged", "seq": 5, ...}, ...], "hasMore": false}
```

```json
{"lastSeq": 7, "snapshot": [{"id": 1, "title": "Mleko", ...}, ...]}
```

Pierwsza to zmiany po `N`, w formacie wiadomości `taskChanged` z kanału na żywo, najwyżej 500 na raz (dalsze z `hasMore: true`). Druga to pełny stan projektu: przy pierwszej synchronizacji (bez `since`) albo gdy dziennika po `N` już nie ma.

Serwer wybiera odpowiedź tak:

```mermaid
flowchart TB
    R["GET /projects/1/changes?since=N"] --> Q{"jest since<br/>i dziennik po N kompletny?"}
    Q -->|"nie"| S["lastSeq projektu,<br/>potem wszystkie zadania"]
    S --> S2["odpowiedź: lastSeq + snapshot"]
    Q -->|"tak"| C["zdarzenia z task_events<br/>o seq większym niż N, najwyżej 500"]
    C --> C2["odpowiedź: lastSeq + changes + hasMore"]
    C2 -. "hasMore: true,<br/>klient pyta znowu z since = lastSeq" .-> R
```

Obie odpowiedzi opisuje jedna klasa we wspólnym pakiecie, `ProjectChanges`, bo serwer ją zapisuje, a klient odczytuje. Jest w niej:

- `lastSeq`: numer, od którego klient zacznie następną synchronizację,
- albo `snapshot` (lista zadań), albo `changes` z `hasMore`; o rodzaju odpowiedzi decyduje to, czy `snapshot` jest `null`,
- `fromJson` i `toJson`, które rozpoznają oba kształty JSON-a.

Zmiany są zwykłymi wiadomościami `ServerMessage`, więc odczytuje je ten sam kod co w kanale na żywo, razem z tolerancją na nieznane typy z modułu 6.1.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/sync.dart
import '../live/messages.dart';
import 'task.dart';

/// Odpowiedź `GET /projects/{id}/changes`: zmiany od numeru `since`
/// albo, gdy nie da się ich odtworzyć, pełny stan projektu ([snapshot]).
final class ProjectChanges {
  /// Numer, od którego klient zacznie następną synchronizację.
  final int lastSeq;

  /// Wszystkie zadania projektu; `null`, gdy odpowiedź zawiera zmiany.
  final List<Task>? snapshot;

  /// Zmiany po kolei. Usunięcie zadania to zmiana `deleted` bez zadania:
  /// ślad usunięcia (*tombstone*), bez którego klient nie wiedziałby, że
  /// zadanie zniknęło.
  final List<ServerMessage> changes;

  /// Są dalsze zmiany: zapytaj ponownie z `since` równym [lastSeq].
  final bool hasMore;

  const ProjectChanges({
    required this.lastSeq,
    this.snapshot,
    this.changes = const [],
    this.hasMore = false,
  });

  factory ProjectChanges.fromJson(Map<String, Object?> json) => switch (json) {
    {'lastSeq': int lastSeq, 'snapshot': List<Object?> tasks} => ProjectChanges(
      lastSeq: lastSeq,
      snapshot: [
        for (final t in tasks) Task.fromJson(t as Map<String, Object?>),
      ],
    ),
    {
      'lastSeq': int lastSeq,
      'changes': List<Object?> changes,
      'hasMore': bool hasMore,
    } =>
      ProjectChanges(
        lastSeq: lastSeq,
        // Ten sam format co w kanale na żywo; nieznana zmiana (nowszy
        // serwer) to UnknownServerMessage, nie błąd (moduł 6.1).
        changes: [for (final c in changes) ServerMessage.fromJson(c)],
        hasMore: hasMore,
      ),
    _ => throw FormatException('Niepoprawna odpowiedź synchronizacji', json),
  };

  Map<String, Object?> toJson() => {
    'lastSeq': lastSeq,
    if (snapshot case final tasks?)
      'snapshot': [for (final t in tasks) t.toJson()]
    else ...{
      'changes': [for (final c in changes) c.toJson()],
      'hasMore': hasMore,
    },
  };
}
```

Biblioteka pakietu eksportuje nowy model, a od razu także lokalną kopię `project_replica.dart` z sekcji 3:

Plik `packages/taskboard_shared/lib/taskboard_shared.dart`:

```diff
 export 'src/client/live_watcher.dart';
+export 'src/client/project_replica.dart';
 export 'src/client/taskboard_api.dart';
@@ … @@
 export 'src/models/project.dart';
+export 'src/models/sync.dart';
 export 'src/models/task.dart';
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (22 linii)</summary>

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
export 'src/client/project_replica.dart';
export 'src/client/taskboard_api.dart';
export 'src/live/messages.dart';
export 'src/models/attachment.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/sync.dart';
export 'src/models/task.dart';
export 'src/problem.dart';
export 'src/validation.dart';
```

</details>

### Ślady usunięć

Gdyby synchronizacja zwracała „zadania zmienione od N” na podstawie kolumny `updated_at` w tabeli `tasks`, usunięte zadania by w niej nie wystąpiły, bo usuniętego wiersza nie ma. Klient nigdy by się nie dowiedział, że „Mleko” zniknęło. Dlatego potrzebny jest **ślad usunięcia** (*tombstone*): zapis „zadanie 1 usunięto”, który przeżywa samo zadanie. U nas jest nim zdarzenie `deleted` w dzienniku, istniejące od modułu 5.3.

### Przycięty dziennik: poprawka z modułu 5.4

Dziennik nie może rosnąć bez końca, a w module 8.3 będziemy usuwać stare zdarzenia. W module 5.4 serwer wykrywał brakujące zdarzenia, porównując `since` z najstarszym zachowanym zdarzeniem **projektu**. Ma to lukę: gdy usunięto **wszystkie** zdarzenia projektu, najstarszego nie ma (`null`) i serwer uznaje, że niczego nie brakuje. Klient, który przegapił usunięcie zadania, nigdy się o nim nie dowie. Test „usunięty dziennik: pełny stan zamiast dziury” w sekcji 5 pokazuje dokładnie ten przypadek.

Pewniejszy jest jeden wspólny znacznik: „usunięto zdarzenia do numeru X włącznie”. Klient z `since` mniejszym niż X mógł coś przegapić. Znacznik trafia do bazy w migracji 8, a usuwanie zdarzeń i przesunięcie znacznika dzieje się w jednej transakcji.

Migracja tworzy tabelę z jednym wierszem. `CHECK (id = 1)` pilnuje, żeby drugi wiersz nie mógł powstać, a `INSERT` od razu wpisuje wartość startową `0`, czyli „nic jeszcze nie usunięto”. Dzięki temu kod odczytu nie musi obsługiwać pustej tabeli:

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX task_events_by_project ON task_events (project_id, seq);
   ''',
+
+  // 8: do którego numeru usunięto dziennik zmian (jeden wiersz)
+  '''
+  CREATE TABLE event_log_state (
+    id INTEGER PRIMARY KEY CHECK (id = 1),
+    pruned_through INTEGER NOT NULL
+  ) STRICT;
+  INSERT INTO event_log_state VALUES (1, 0);
+  ''',
 ];
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (179 linii)</summary>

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

W `EventLog` metoda `oldestSeq` z modułu 5.4 znika. Na jej miejsce dochodzą trzy elementy:

- getter `prunedThrough` czyta znacznik,
- `isComplete(since)` odpowiada na jedyne pytanie, które zadaje reszta serwera: „czy zdarzenia po `since` są kompletne?”,
- `pruneThrough(seq)` usuwa stare zdarzenia i przesuwa znacznik. Użyjemy jej w module 8.3, a już teraz w testach.

Plik `packages/taskboard_server/lib/src/live/event_log.dart`:

```diff
 import 'package:taskboard_shared/taskboard_shared.dart';
 
+import '../data/transactions.dart';
+
@@ class EventLog @@
-  /// Najstarszy przechowywany numer zdarzenia projektu (`null`: brak).
-  int? oldestSeq(int projectId) =>
-      _db.select(
-            'SELECT min(seq) AS seq FROM task_events WHERE project_id = ?',
-            [projectId],
-          ).single['seq']
-          as int?;
+  /// Zdarzenia o numerach do tego włącznie zostały usunięte (0: nic).
+  int get prunedThrough =>
+      _db
+              .select('SELECT pruned_through FROM event_log_state')
+              .single
+              .columnAt(0)
+          as int;
+
+  /// Czy zdarzenia po [since] są kompletne. Gdy klient zna numer
+  /// starszy niż usunięta część dziennika, nie wiadomo, co przegapił.
+  ///
+  /// Znacznik jest wspólny dla wszystkich projektów. Wcześniejsze
+  /// porównanie z najstarszym zdarzeniem *projektu* (moduł 5.4) nie
+  /// zauważało dziury, gdy usunięto **wszystkie** zdarzenia projektu.
+  bool isComplete(int since) => since >= prunedThrough;
+
+  /// Usuwa zdarzenia o numerach do [seq] włącznie (moduł 8.3).
+  void pruneThrough(int seq) => _db.transaction(() {
+    _db.execute('DELETE FROM task_events WHERE seq <= ?', [seq]);
+    _db.execute(
+      'UPDATE event_log_state SET pruned_through = max(pruned_through, ?)',
+      [seq],
+    );
+  });
 }
```

Warunek `since >= prunedThrough` czyta się tak: klient zna wszystko do `since`, a usunięte są zdarzenia do `prunedThrough`. Jeśli `since` nie jest mniejsze od znacznika, wszystko po `since` nadal leży w dzienniku. Import `transactions.dart` daje metodę `transaction` z modułu 3.3: `DELETE` i `UPDATE` wykonają się razem albo wcale, więc znacznik nigdy nie zostanie w tyle za usuniętymi zdarzeniami. `max(pruned_through, ?)` w SQL sprawia, że znacznik tylko rośnie, nawet gdy ktoś wywoła `pruneThrough` z mniejszym numerem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/event_log.dart</code> (99 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/live/event_log.dart
import 'dart:convert';

import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/transactions.dart';

/// Dziennik zmian zadań w bazie. Każde zdarzenie dostaje kolejny numer
/// `seq` (AUTOINCREMENT: numery nigdy się nie powtarzają, także po
/// usunięciu najnowszych wierszy).
class EventLog {
  final Database _db;
  final DateTime Function() _now;

  EventLog(this._db, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  TaskChanged append(
    int projectId,
    TaskChange change,
    int taskId, {
    Task? task,
  }) {
    final row = _db.select(
      'INSERT INTO task_events (project_id, change, task_id, task, created_at) '
      'VALUES (?, ?, ?, ?, ?) RETURNING seq',
      [
        projectId,
        change.name,
        taskId,
        task == null ? null : jsonEncode(task.toJson()),
        dateToJson(_now()),
      ],
    ).single;
    return TaskChanged(
      seq: row['seq'] as int,
      projectId: projectId,
      change: change,
      taskId: taskId,
      task: task,
    );
  }

  /// Numer ostatniego zdarzenia projektu (0, gdy nie było żadnego).
  int lastSeq(int projectId) =>
      _db.select(
            'SELECT coalesce(max(seq), 0) AS seq FROM task_events '
            'WHERE project_id = ?',
            [projectId],
          ).single['seq']
          as int;

  /// Zdarzenia projektu o numerach większych niż [afterSeq], rosnąco.
  List<TaskChanged> since(int projectId, int afterSeq, {int limit = 500}) => [
    for (final row in _db.select(
      'SELECT * FROM task_events WHERE project_id = ? AND seq > ? '
      'ORDER BY seq LIMIT ?',
      [projectId, afterSeq, limit],
    ))
      TaskChanged(
        seq: row['seq'] as int,
        projectId: projectId,
        change: TaskChange.values.byName(row['change'] as String),
        taskId: row['task_id'] as int,
        task: switch (row['task']) {
          final String json => Task.fromJson(
            jsonDecode(json) as Map<String, Object?>,
          ),
          _ => null,
        },
      ),
  ];

  /// Zdarzenia o numerach do tego włącznie zostały usunięte (0: nic).
  int get prunedThrough =>
      _db
              .select('SELECT pruned_through FROM event_log_state')
              .single
              .columnAt(0)
          as int;

  /// Czy zdarzenia po [since] są kompletne. Gdy klient zna numer
  /// starszy niż usunięta część dziennika, nie wiadomo, co przegapił.
  ///
  /// Znacznik jest wspólny dla wszystkich projektów. Wcześniejsze
  /// porównanie z najstarszym zdarzeniem *projektu* (moduł 5.4) nie
  /// zauważało dziury, gdy usunięto **wszystkie** zdarzenia projektu.
  bool isComplete(int since) => since >= prunedThrough;

  /// Usuwa zdarzenia o numerach do [seq] włącznie (moduł 8.3).
  void pruneThrough(int seq) => _db.transaction(() {
    _db.execute('DELETE FROM task_events WHERE seq <= ?', [seq]);
    _db.execute(
      'UPDATE event_log_state SET pruned_through = max(pruned_through, ?)',
      [seq],
    );
  });
}
```

</details>

Centrum korzysta z tego samego sprawdzenia, a test z modułu 5.4 usuwa zdarzenia przez `pruneThrough` zamiast surowego SQL. W `_catchUp` (nadrabianie po ponownym połączeniu, moduł 5.4) własne porównanie z najstarszym zdarzeniem zastępuje wywołanie `isComplete`:

Plik `packages/taskboard_server/lib/src/live/hub.dart`:

```diff
@@ _catchUp(...) @@
   void _catchUp(_Connection connection, int projectId, int since) {
-    final oldest = events.oldestSeq(projectId);
     final missed = events.since(projectId, since, limit: maxCatchUp + 1);
-    // Zdarzenia sprzed `oldest` zostały usunięte (moduł 8.3): nie wiemy,
+    // Część dziennika po `since` została usunięta (moduł 8.3): nie wiemy,
     // co klient przegapił.
-    final pruned = oldest != null && since < oldest - 1;
-    if (pruned || missed.length > maxCatchUp) {
+    if (!events.isComplete(since) || missed.length > maxCatchUp) {
       connection.send(ResyncRequired(projectId));
       return;
```

Test musi przejść przez `pruneThrough`, bo samo `DELETE` nie przesunęłoby znacznika i serwer nie zauważyłby dziury:

Plik `packages/taskboard_server/test/hub_test.dart`:

```diff
     await rest(ala, 'PATCH', '/api/tasks/1', {'done': false}); // seq 3
-    db.execute('DELETE FROM task_events WHERE seq <= 2');
+    EventLog(db).pruneThrough(2);
 
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/live/hub.dart</code> (241 linii)</summary>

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
    final missed = events.since(projectId, since, limit: maxCatchUp + 1);
    // Część dziennika po `since` została usunięta (moduł 8.3): nie wiemy,
    // co klient przegapił.
    if (!events.isComplete(since) || missed.length > maxCatchUp) {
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/hub_test.dart</code> (272 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/hub_test.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/src/live/live_handler.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';
import 'package:web_socket_channel/io.dart';
import 'package:web_socket_channel/web_socket_channel.dart';

import 'helpers.dart';

/// Klient kanału na żywo do testów: wiadomości czytane po kolei.
class LiveClient {
  final IOWebSocketChannel socket;
  final StreamIterator<ServerMessage> _messages;

  LiveClient(this.socket)
    : _messages = StreamIterator(
        socket.stream.map(
          (m) => ServerMessage.fromJson(jsonDecode(m as String)),
        ),
      );

  void send(ClientMessage message) =>
      socket.sink.add(jsonEncode(message.toJson()));

  /// Następna wiadomość albo `null`, gdy połączenie się zamknęło.
  Future<ServerMessage?> next() async =>
      await _messages.moveNext().timeout(const Duration(seconds: 2))
      ? _messages.current
      : null;

  Future<void> close() => socket.sink.close(CloseCodes.normal);
}

void main() {
  late Database db;
  late SessionService sessions;
  late LiveHub hub;
  late HttpServer server;
  late String ala, olek;

  Future<void> rest(
    String token,
    String method,
    String path, [
    Object? body,
  ]) async {
    final client = HttpClient();
    final request = await client.openUrl(
      method,
      Uri.parse('http://localhost:${server.port}$path'),
    );
    request.headers.set('authorization', 'Bearer $token');
    if (body != null) {
      request.headers.contentType = ContentType.json;
      request.write(jsonEncode(body));
    }
    await (await request.close()).drain<void>();
    client.close();
  }

  Future<LiveClient> connect({String? token, String? origin}) async {
    final client = LiveClient(
      IOWebSocketChannel.connect(
        'ws://localhost:${server.port}/api/live',
        headers: {'origin': ?origin},
      ),
    );
    expect(await client.next(), isA<Welcome>());
    if (token != null) {
      client.send(Authenticate(token));
      expect(await client.next(), isA<Authenticated>());
    }
    return client;
  }

  setUp(() async {
    db = testDatabase();
    sessions = testSessions(db);
    final repo = testRepository(db);
    hub = LiveHub(
      repo,
      sessions,
      EventLog(db),
      authTimeout: const Duration(milliseconds: 300),
    );
    server = await shelf_io.serve(
      testHandler(
        db: db,
        repository: repo,
        sessions: sessions,
        live: hub,
        corsOrigins: {'http://localhost:5000'},
      ),
      'localhost',
      0,
    );
    ala = await loginAs(db, sessions, email: 'ala@example.com');
    olek = await loginAs(db, sessions, email: 'olek@example.com');
    await rest(ala, 'POST', '/api/projects', {'name': 'Dom'});
    await rest(ala, 'POST', '/api/projects/1/members', {
      'email': 'olek@example.com',
      'role': 'editor',
    });
    await rest(ala, 'POST', '/api/projects/1/tasks', {'title': 'Mleko'});
  });
  tearDown(() => server.close(force: true));

  test('brak uwierzytelnienia w czasie: 4408', () async {
    final client = await connect();
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.authTimeout);
  });

  test('zły token: 4401', () async {
    final client = await connect();
    client.send(const Authenticate('śmieci'));
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
  });

  test('subskrypcja przed uwierzytelnieniem: 4401', () async {
    final client = await connect();
    client.send(const Subscribe(1));
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
  });

  test('zmiana przez REST trafia do subskrybentów projektu', () async {
    final watcher = await connect(token: ala);
    watcher.send(const Subscribe(1));
    final subscribed = await watcher.next() as Subscribed;
    expect(subscribed.lastSeq, 1); // utworzenie „Mleko” w setUp

    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});
    final event = await watcher.next() as TaskChanged;
    expect(event.change, TaskChange.updated);
    expect(event.seq, 2);
    expect(event.task?.done, isTrue);

    await rest(olek, 'DELETE', '/api/tasks/1');
    final deleted = await watcher.next() as TaskChanged;
    expect((deleted.change, deleted.task), (TaskChange.deleted, null));
    await watcher.close();
  });

  test('cudzy projekt: not_found', () async {
    final eve = await loginAs(db, sessions, email: 'ewa@example.com');
    final client = await connect(token: eve);
    client.send(const Subscribe(1));
    expect(
      await client.next(),
      isA<LiveError>().having((e) => e.code, 'code', 'not_found'),
    );
    await client.close();
  });

  test('wylogowanie zamyka połączenie tej sesji', () async {
    final client = await connect(token: ala);
    await rest(ala, 'POST', '/api/auth/logout');
    expect(await client.next(), isNull);
    expect(client.socket.closeCode, CloseCodes.unauthorized);
    expect(client.socket.closeReason, 'Wylogowano');
  });

  test('usunięty z projektu przestaje dostawać zdarzenia', () async {
    final watcher = await connect(token: olek);
    watcher.send(const Subscribe(1));
    expect(await watcher.next(), isA<Subscribed>());
    await rest(ala, 'DELETE', '/api/projects/1/members/2');
    await rest(ala, 'PATCH', '/api/tasks/1', {'title': 'Ser'});
    watcher.send(const Ping(1));
    expect(await watcher.next(), isA<Pong>()); // a nie TaskChanged
    await watcher.close();
  });

  test('połączenie z obcego originu jest odrzucane', () async {
    final foreign = IOWebSocketChannel.connect(
      'ws://localhost:${server.port}/api/live',
      headers: {'origin': 'https://zla-strona.example'},
    );
    await expectLater(
      foreign.ready,
      throwsA(
        isA<WebSocketChannelException>().having(
          (e) => e.message,
          'message',
          contains('403'),
        ),
      ),
    );
    final allowed = await connect(origin: 'http://localhost:5000');
    await allowed.close();
  });
  test('po ponownym połączeniu nadrabia przegapione zdarzenia', () async {
    var watcher = await connect(token: ala);
    watcher.send(const Subscribe(1));
    final seen = (await watcher.next() as Subscribed).lastSeq;

    hub.closeAll(CloseCodes.serverShutdown, 'Restart');
    expect(await watcher.next(), isNull);
    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});
    await rest(olek, 'POST', '/api/projects/1/tasks', {'title': 'Chleb'});

    watcher = await connect(token: ala);
    watcher.send(Subscribe(1, since: seen));
    final missed = [await watcher.next(), await watcher.next()];
    expect(
      [for (final e in missed.cast<TaskChanged>()) (e.seq, e.change)],
      [(2, TaskChange.updated), (3, TaskChange.created)],
    );
    expect(
      await watcher.next(),
      isA<Subscribed>().having((s) => s.lastSeq, 'lastSeq', 3),
    );
    await watcher.close();
  });

  test('usunięte zdarzenia: resync_required zamiast dziury', () async {
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': true}); // seq 2
    await rest(ala, 'PATCH', '/api/tasks/1', {'done': false}); // seq 3
    EventLog(db).pruneThrough(2);

    final watcher = await connect(token: ala);
    watcher.send(const Subscribe(1, since: 1)); // klient zna tylko seq 1
    expect(await watcher.next(), isA<ResyncRequired>());
    expect(await watcher.next(), isA<Subscribed>());

    watcher.send(const Subscribe(1, since: 2)); // tu niczego nie brakuje
    final event = await watcher.next() as TaskChanged;
    expect(event.seq, 3);
    await watcher.close();
  });

  test('LiveWatcher łączy się ponownie i nadrabia zaległości', () async {
    final api = TaskboardApi(
      Uri.parse('http://localhost:${server.port}'),
      tokens: MemoryTokenStore(),
    );
    await api.tokens.write(
      TokenPair(accessToken: ala, refreshToken: '-', expiresIn: 900),
    );
    final watcher = LiveWatcher(api, 1);
    final updates = StreamIterator(watcher.updates);
    Future<LiveUpdate> next() async {
      expect(
        await updates.moveNext().timeout(const Duration(seconds: 3)),
        isTrue,
      );
      return updates.current;
    }

    expect(await next(), isA<LiveConnected>());
    hub.closeAll(CloseCodes.serverShutdown, 'Restart');
    // Pierwsza próba najwcześniej za 250 ms: zmiana trafi w przerwę.
    expect(await next(), isA<LiveDisconnected>());
    await rest(olek, 'PATCH', '/api/tasks/1', {'done': true});

    final missed = await next() as LiveTaskChanged;
    expect(missed.event.seq, 2);
    expect(await next(), isA<LiveConnected>());
    expect(watcher.lastSeq, 2);
    await watcher.stop();
    api.close();
  });
}
```

</details>

Znacznik jest wspólny dla wszystkich projektów, więc czasem wywoła fałszywy alarm: pełny stan dla projektu, w którym nic nie usunięto. To tylko jedno większe żądanie, a przeoczone usunięcie oznaczałoby nieaktualne dane bez żadnego sygnału.

### Trasa

Sam endpoint to nowy plik z jedną funkcją `addSyncRoutes`, w stylu pozostałych plików z trasami. Handler robi cztery rzeczy po kolei:

1. sprawdza, czy użytkownik ma w projekcie co najmniej rolę `viewer` (`requireProjectRole` z modułu 4.5),
2. odczytuje opcjonalne `since`; tekst, który nie jest liczbą, daje `400`,
3. gdy `since` nie ma albo `isComplete` mówi, że dziennik ma dziurę, zwraca pełny stan,
4. w przeciwnym razie zwraca jedną stronę zmian.

Stronicowanie zmian robi znaną sztuczkę: prosi dziennik o `maxChanges + 1` zdarzeń. Jeśli przyszło więcej niż `maxChanges`, istnieje następna strona (`hasMore`), a nadmiarowego zdarzenia nie wysyłamy. Pełny stan składa pomocnicza funkcja `_allTasks`, która pobiera zadania z repozytorium stronami po 500 (stronicowanie kursorem `afterId`).

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/sync_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';
import '../live/event_log.dart';

/// `GET /projects/{id}/changes?since=N`: synchronizacja przyrostowa.
///
/// Z `since` zwraca zmiany z dziennika (najwyżej [maxChanges], dalej
/// `hasMore`). Bez `since` albo gdy dziennik po `since` jest niekompletny,
/// zwraca pełny stan projektu (`snapshot`).
void addSyncRoutes(
  Router api,
  TaskboardRepository repo,
  EventLog events, {
  int maxChanges = 500,
}) {
  api.methods('/projects/<id|[0-9]{1,18}>/changes', {
    'GET': (Request request, String id) async {
      final projectId = int.parse(id);
      await requireProjectRole(
        repo,
        projectId,
        request.requiredUser,
        ProjectRole.viewer,
      );
      final since = switch (request.url.queryParameters['since']) {
        null => null,
        final raw =>
          int.tryParse(raw) ??
              (throw const BadRequest('since: oczekiwano liczby')),
      };

      if (since == null || !events.isComplete(since)) {
        // Numer czytamy PRZED zadaniami. Zmiana, która wejdzie pomiędzy,
        // będzie już w zadaniach, a przy następnej synchronizacji przyjdzie
        // jeszcze raz jako zdarzenie. Zastosowanie jej drugi raz niczego
        // nie psuje. W odwrotnej kolejności zmiana mogłaby przepaść.
        final lastSeq = events.lastSeq(projectId);
        return jsonResponse(
          ProjectChanges(
            lastSeq: lastSeq,
            snapshot: await _allTasks(repo, projectId),
          ).toJson(),
        );
      }

      final changes = events.since(projectId, since, limit: maxChanges + 1);
      final page = changes.take(maxChanges).toList();
      return jsonResponse(
        ProjectChanges(
          lastSeq: page.isEmpty ? since : page.last.seq,
          changes: page,
          hasMore: changes.length > maxChanges,
        ).toJson(),
      );
    },
  });
}

Future<List<Task>> _allTasks(TaskboardRepository repo, int projectId) async {
  final all = <Task>[];
  while (true) {
    final page = await repo.listTasks(
      projectId,
      afterId: all.lastOrNull?.id,
      limit: 500,
    );
    all.addAll(page);
    if (page.length < 500) return all;
  }
}
```

Kolejność odczytów przy pełnym stanie ma znaczenie, bo odczyt zadań z repozytorium jest asynchroniczny (moduł 3.3) i między odczytami może wejść inna zmiana:

| Kolejność | Zmiana nr 8 wchodzi pomiędzy | Skutek |
|-----------|------------------------------|--------|
| `lastSeq` (7), potem zadania | jest w zadaniach | Następna synchronizacja (`since=7`) przyniesie ją jeszcze raz. Zastosowana drugi raz daje ten sam wynik. |
| zadania, potem `lastSeq` (8) | nie ma jej w zadaniach | Następna synchronizacja (`since=8`) jej nie przyniesie. **Zmiana przepadła.** |

To zasada, która wraca w całym module: lepiej coś powtórzyć niż zgubić, a operacje projektuje się tak, żeby powtórzenie niczego nie psuło (są **idempotentne**).

Trasa trafia do chronionej części API, obok pozostałych. Dostaje repozytorium i dziennik zdarzeń, który już ma centrum kanału na żywo (`live.events`), więc oba mechanizmy na pewno czytają ten sam dziennik:

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
 import 'routes/session_routes.dart';
+import 'routes/sync_routes.dart';
 import 'routes/task_routes.dart';
@@ buildHandler(...) @@
   addSseRoutes(protected, repository, live);
+  addSyncRoutes(protected, repository, live.events);
   addSessionRoutes(
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (134 linii)</summary>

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

## 3. Klient: lokalna kopia z kolejką

Wspólny pakiet dostaje `ProjectReplica`: kopię projektu z mapą zadań, numerem `lastSeq` i kolejką zmian `PendingChange`. Każda lokalna zmiana od razu trafia do kopii, bo aplikacja pokazuje ją natychmiast, a jednocześnie do kolejki.

Kod trafia do `taskboard_shared`, bo ma z niego korzystać i CLI, i aplikacja Flutter. Plik `project_replica.dart` jest długi, ale składa się z trzech warstw:

1. **Zmiany w kolejce:** zapieczętowana klasa `PendingChange` z trzema przypadkami: `PendingCreate`, `PendingUpdate` i `PendingDelete`. Każdy umie zapisać się do JSON-a, bo kolejka musi przetrwać zamknięcie aplikacji.
2. **Kopia:** klasa `ProjectReplica` z metodami `add`, `update` i `delete` (zmiany lokalne), `apply` (zmiana z serwera) oraz zapisem do JSON-a i odczytem.
3. **Synchronizacja:** funkcja `synchronize` z pomocniczymi `_push` (wysłanie jednej zmiany z kolejki) i `_pull` (pobranie zmian innych). Co się wydarzyło, opisuje `SyncReport`.

Zacznijmy od zmiany lokalnej. `update` od razu zmienia zadanie w kopii, a do kolejki dopisuje `PendingUpdate` z **bazą**: zadaniem w takiej wersji, jaką ostatnio widział serwer. Jeśli dla tego zadania jakaś zmiana już czeka, nowa łączy się z nią, a baza zostaje stara:

```dart nocheck
  void update(int id, TaskPatch patch) {
    final current = tasks[id] ?? (throw ArgumentError.value(id, 'id'));
    tasks[id] = _patched(current, patch);
    // Kilka zmian tego samego zadania przed synchronizacją to jedna
    // zmiana z pierwotną bazą: konflikt liczymy względem stanu serwera.
    final i = pending.indexWhere((p) => p is PendingUpdate && p.taskId == id);
    if (i == -1) {
      pending.add(PendingUpdate(id, patch, current));
    } else {
      final earlier = pending[i] as PendingUpdate;
      pending[i] = PendingUpdate(
        id,
        TaskPatch(
          title: patch.title ?? earlier.patch.title,
          done: patch.done ?? earlier.patch.done,
          due: patch.due ?? earlier.patch.due,
        ),
        earlier.base,
      );
    }
  }
```

Baza przyda się w sekcji 4: porównując ją z aktualną wersją z serwera, ustalimy, które pola zmienił w międzyczasie ktoś inny.

Sama synchronizacja ma dwie fazy, zawsze w tej kolejności:

```dart nocheck
Future<SyncReport> synchronize(TaskboardApi api, ProjectReplica replica) async {
  final report = SyncReport();
  while (replica.pending.isNotEmpty) {
    if (!await _push(api, replica, replica.pending.first, report)) {
      report.conflicts.add('Synchronizacja przerwana: spróbuj ponownie');
      return report;
    }
    replica.pending.removeAt(0);
    report.pushed++;
  }
  await _pull(api, replica, report);
  return report;
}
```

Zmiana znika z kolejki (`removeAt(0)`) dopiero **po** udanym `_push`. Jeśli `_push` rzuci wyjątek, bo nie ma sieci, ta zmiana i wszystkie za nią zostają w kolejce. Przebieg całości:

```mermaid
sequenceDiagram
    participant K as ProjectReplica
    participant S as synchronize
    participant API as serwer
    loop dopóki kolejka nie jest pusta
        S->>API: POST, PATCH albo DELETE dla pierwszej zmiany
        API-->>S: odpowiedź, np. zadanie z nadanym id
        S->>K: kopia poprawiona według odpowiedzi, zmiana znika z kolejki
    end
    loop dopóki hasMore
        S->>API: GET /projects/1/changes?since=lastSeq
        API-->>S: changes albo snapshot, nowe lastSeq
        S->>K: apply dla każdej zmiany, w tym deleted, zapis lastSeq
    end
```

`_pull` w pętli prosi o kolejne strony zmian. Odpowiedź z pełnym stanem zastępuje wszystkie zadania w kopii. Kolejka jest w tym momencie pusta, więc nic lokalnego nie ginie. Zmiany stosuje `apply`, które dla `deleted` usuwa zadanie z kopii, a dla `created` i `updated` wstawia wersję z serwera:

```dart nocheck
  void apply(TaskChanged change) {
    switch (change) {
      case TaskChanged(change: TaskChange.deleted, :final taskId):
        tasks.remove(taskId);
      case TaskChanged(:final task?):
        tasks[task.id] = task;
      case TaskChanged():
        break; // created/updated bez zadania: niepoprawne, pomijamy
    }
  }
```

Pełny plik zawiera jeszcze `_push`, czyli wysłanie każdego rodzaju zmiany razem z obsługą odpowiedzi `409`, `404` i `403`. Obsługę błędów omawia sekcja 4.

<details><summary>Pełny plik: <code>packages/taskboard_shared/lib/src/client/project_replica.dart</code> (358 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/project_replica.dart
import '../live/messages.dart';
import '../models/task.dart';
import 'taskboard_api.dart';

/// Zmiana zrobiona lokalnie (offline), czekająca na wysłanie.
sealed class PendingChange {
  const PendingChange();

  Map<String, Object?> toJson();

  factory PendingChange.fromJson(Map<String, Object?> json) => switch (json) {
    {'op': 'create', 'localId': int id, 'task': Map<String, Object?> task} =>
      PendingCreate(id, NewTask.fromJson(task)),
    {
      'op': 'update',
      'taskId': int id,
      'patch': Map<String, Object?> patch,
      'base': Map<String, Object?> base,
    } =>
      PendingUpdate(id, TaskPatch.fromJson(patch), Task.fromJson(base)),
    {'op': 'delete', 'taskId': int id} => PendingDelete(id),
    _ => throw FormatException('Niepoprawna zmiana w kolejce', json),
  };
}

/// Nowe zadanie. Do czasu wysłania ma ujemny, lokalny identyfikator.
final class PendingCreate extends PendingChange {
  final int localId;
  final NewTask task;
  const PendingCreate(this.localId, this.task);

  @override
  Map<String, Object?> toJson() => {
    'op': 'create',
    'localId': localId,
    'task': task.toJson(),
  };
}

/// Zmiana zadania. [base] to zadanie w wersji z serwera sprzed lokalnych
/// zmian: z niego wiadomo, które pola zmienił w międzyczasie ktoś inny.
final class PendingUpdate extends PendingChange {
  final int taskId;
  final TaskPatch patch;
  final Task base;
  const PendingUpdate(this.taskId, this.patch, this.base);

  @override
  Map<String, Object?> toJson() => {
    'op': 'update',
    'taskId': taskId,
    'patch': patch.toJson(),
    'base': base.toJson(),
  };
}

final class PendingDelete extends PendingChange {
  final int taskId;
  const PendingDelete(this.taskId);

  @override
  Map<String, Object?> toJson() => {'op': 'delete', 'taskId': taskId};
}

/// Lokalna kopia projektu: zadania, numer ostatniej znanej zmiany
/// i kolejka zmian zrobionych bez połączenia. Aplikacja pokazuje
/// [tasks] od razu, także offline; [synchronize] uzgadnia je z serwerem.
class ProjectReplica {
  final int projectId;

  /// Numer ostatniej zmiany z serwera; `null`: jeszcze nie pobrano stanu.
  int? lastSeq;
  final Map<int, Task> tasks;
  final List<PendingChange> pending;
  int _nextLocalId;

  ProjectReplica(this.projectId) : tasks = {}, pending = [], _nextLocalId = -1;

  // --- zmiany lokalne: od razu w [tasks] i w kolejce ---

  Task add(NewTask input) {
    final task = Task(
      id: _nextLocalId--,
      projectId: projectId,
      title: input.title,
      done: false,
      due: input.due,
      version: 0,
      updatedAt: DateTime.now().toUtc(),
    );
    tasks[task.id] = task;
    pending.add(PendingCreate(task.id, input));
    return task;
  }

  void update(int id, TaskPatch patch) {
    final current = tasks[id] ?? (throw ArgumentError.value(id, 'id'));
    tasks[id] = _patched(current, patch);
    // Kilka zmian tego samego zadania przed synchronizacją to jedna
    // zmiana z pierwotną bazą: konflikt liczymy względem stanu serwera.
    final i = pending.indexWhere((p) => p is PendingUpdate && p.taskId == id);
    if (i == -1) {
      pending.add(PendingUpdate(id, patch, current));
    } else {
      final earlier = pending[i] as PendingUpdate;
      pending[i] = PendingUpdate(
        id,
        TaskPatch(
          title: patch.title ?? earlier.patch.title,
          done: patch.done ?? earlier.patch.done,
          due: patch.due ?? earlier.patch.due,
        ),
        earlier.base,
      );
    }
  }

  void delete(int id) {
    if (tasks.remove(id) == null) throw ArgumentError.value(id, 'id');
    pending.removeWhere((p) => p is PendingUpdate && p.taskId == id);
    if (id < 0) {
      // Zadanie nie dotarło na serwer: wystarczy zapomnieć o nim lokalnie.
      pending.removeWhere((p) => p is PendingCreate && p.localId == id);
    } else {
      pending.add(PendingDelete(id));
    }
  }

  /// Zmiana z serwera. Zastosowana drugi raz daje ten sam wynik
  /// (idempotentna), więc powtórzone zdarzenie niczego nie psuje.
  void apply(TaskChanged change) {
    switch (change) {
      case TaskChanged(change: TaskChange.deleted, :final taskId):
        tasks.remove(taskId);
      case TaskChanged(:final task?):
        tasks[task.id] = task;
      case TaskChanged():
        break; // created/updated bez zadania: niepoprawne, pomijamy
    }
  }

  static Task _patched(Task task, TaskPatch patch) => Task(
    id: task.id,
    projectId: task.projectId,
    title: patch.title ?? task.title,
    done: patch.done ?? task.done,
    due: switch (patch.due) {
      null => task.due,
      (:final value) => value,
    },
    version: task.version,
    updatedAt: task.updatedAt,
  );

  // --- zapis na dysk (CLI) albo w lokalnej bazie (aplikacja) ---

  Map<String, Object?> toJson() => {
    'projectId': projectId,
    'lastSeq': lastSeq,
    'nextLocalId': _nextLocalId,
    'tasks': [for (final t in tasks.values) t.toJson()],
    'pending': [for (final p in pending) p.toJson()],
  };

  factory ProjectReplica.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'projectId': int projectId,
      'lastSeq': final int? lastSeq,
      'nextLocalId': int nextLocalId,
      'tasks': List<Object?> tasks,
      'pending': List<Object?> pending,
    } =>
      ProjectReplica(projectId)
        ..lastSeq = lastSeq
        .._nextLocalId = nextLocalId
        ..tasks.addAll({
          for (final t in tasks)
            if (Task.fromJson(t as Map<String, Object?>) case final task)
              task.id: task,
        })
        ..pending.addAll([
          for (final p in pending)
            PendingChange.fromJson(p as Map<String, Object?>),
        ]),
    _ => throw FormatException('Niepoprawny zapis repliki', json),
  };
}

/// Co zrobiła synchronizacja.
final class SyncReport {
  var pushed = 0;
  var pulled = 0;
  var snapshot = false;

  /// Opisy sytuacji, o których warto powiedzieć użytkownikowi.
  final conflicts = <String>[];
}

/// Uzgadnia replikę z serwerem: najpierw wysyła kolejkę zmian, potem
/// pobiera zmiany innych. Błąd sieci przerywa synchronizację, ale nic
/// nie ginie: niewysłane zmiany zostają w kolejce na następny raz.
Future<SyncReport> synchronize(TaskboardApi api, ProjectReplica replica) async {
  final report = SyncReport();
  while (replica.pending.isNotEmpty) {
    if (!await _push(api, replica, replica.pending.first, report)) {
      report.conflicts.add('Synchronizacja przerwana: spróbuj ponownie');
      return report;
    }
    replica.pending.removeAt(0);
    report.pushed++;
  }
  await _pull(api, replica, report);
  return report;
}

/// Wysyła jedną zmianę. `false`: zostaje w kolejce na następny raz.
Future<bool> _push(
  TaskboardApi api,
  ProjectReplica replica,
  PendingChange change,
  SyncReport report,
) async {
  final tasks = replica.tasks;
  switch (change) {
    case PendingCreate(:final localId, :final task):
      final created = await api.createTask(replica.projectId, task);
      // Lokalny identyfikator zamieniamy na nadany przez serwer: w kopii
      // i w czekających zmianach tego zadania.
      final local = tasks.remove(localId);
      tasks[created.id] = local == null
          ? created
          : Task(
              id: created.id,
              projectId: created.projectId,
              title: local.title,
              done: local.done,
              due: local.due,
              version: created.version,
              updatedAt: created.updatedAt,
            );
      for (var i = 0; i < replica.pending.length; i++) {
        if (replica.pending[i]
            case PendingUpdate(taskId: final id, :final patch)
            when id == localId) {
          replica.pending[i] = PendingUpdate(created.id, patch, created);
        }
      }
      return true;

    case PendingDelete(:final taskId):
      try {
        await api.deleteTask(taskId);
      } on ApiException catch (e) {
        switch (e.status) {
          case 404:
            break; // ktoś usunął je przed nami: cel osiągnięty
          case 403:
            tasks[taskId] = await api.getTask(taskId); // przywracamy
            report.conflicts.add(
              'Zadanie $taskId: brak uprawnień do usunięcia',
            );
          default:
            rethrow;
        }
      }
      return true;

    case PendingUpdate(:final taskId, :final patch, :final base):
      var version = base.version;
      for (var attempt = 0; attempt < 3; attempt++) {
        try {
          tasks[taskId] = await api.updateTask(
            taskId,
            TaskPatch(
              title: patch.title,
              done: patch.done,
              due: patch.due,
              version: version,
            ),
          );
          return true;
        } on ApiException catch (e) {
          switch (e.status) {
            case 409:
              // Ktoś zmienił zadanie po nas. Pola, które zmieniliśmy, wygrywają;
              // resztę bierzemy z serwera. Konflikt zgłaszamy tylko, gdy
              // ktoś zmienił TO SAMO pole na inną wartość.
              final server = await api.getTask(taskId);
              final clashes = _clashes(patch, base, server);
              if (clashes.isNotEmpty) {
                report.conflicts.add(
                  'Zadanie $taskId: ${clashes.join(', ')} zmienione też przez '
                  'kogoś innego; zostaje twoja wersja',
                );
              }
              version = server.version;
            case 404:
              tasks.remove(taskId);
              report.conflicts.add(
                'Zadanie $taskId usunięto na serwerze; twoja zmiana przepadła',
              );
              return true;
            case 403 || 422:
              tasks[taskId] = await api.getTask(taskId); // wersja serwera
              report.conflicts.add(
                'Zadanie $taskId: serwer odrzucił zmianę (${e.problem.title})',
              );
              return true;
            default:
              rethrow;
          }
        }
      }
      return false; // trzy konflikty z rzędu: spróbujemy przy następnej
  }
}

List<String> _clashes(TaskPatch ours, Task base, Task server) => [
  if (ours.title case final title?
      when server.title != base.title && server.title != title)
    'title',
  if (ours.done case final done?
      when server.done != base.done && server.done != done)
    'done',
  if (ours.due case (:final value)
      when server.due != base.due && server.due != value)
    'due',
];

Future<void> _pull(
  TaskboardApi api,
  ProjectReplica replica,
  SyncReport report,
) async {
  while (true) {
    final response = await api.getChanges(
      replica.projectId,
      since: replica.lastSeq,
    );
    if (response.snapshot case final tasks?) {
      replica.tasks
        ..clear()
        ..addAll({for (final t in tasks) t.id: t});
      report.snapshot = true;
    } else if (response.changes.any((c) => c is! TaskChanged)) {
      // Zmiana, której ta wersja nie rozumie (nowszy serwer, moduł 6.1):
      // pominięcie jej rozjechałoby kopię, więc pobieramy pełny stan.
      replica.lastSeq = null;
      continue;
    } else {
      response.changes.cast<TaskChanged>().forEach(replica.apply);
      report.pulled += response.changes.length;
    }
    replica.lastSeq = response.lastSeq;
    if (!response.hasMore) return;
  }
}
```

</details>

Najważniejsze decyzje:

- **Ujemne identyfikatory nowych zadań.** Serwer nadaje id dopiero przy zapisie, a zadanie utworzone offline trzeba jakoś oznaczyć i móc zmienić, zanim dotrze na serwer. Ujemne liczby nie zderzą się z identyfikatorami serwera. Po wysłaniu `-1` zamienia się na nadane id w kopii i w czekających zmianach tego zadania.
- **Kilka zmian tego samego zadania to jedna zmiana.** „Odznacz”, potem „zmień tytuł” daje jeden `PATCH`. Zachowujemy przy tym **pierwotną bazę**, czyli zadanie w wersji z serwera sprzed pierwszej lokalnej zmiany.
- **Najpierw wysyłanie, potem pobieranie.** Pobranie zmian nadpisuje zadania w kopii wersją z serwera. Gdyby szło pierwsze, zgubiłoby lokalne zmiany, które jeszcze czekają w kolejce. Po wysłaniu nasze własne zmiany wrócą w pobranych zdarzeniach, co jest nieszkodliwe, bo `apply` jest idempotentne.
- **Błąd sieci przerywa, ale nie gubi.** Zmiana znika z kolejki dopiero po udanym wysłaniu. Wyjątek wychodzi do aplikacji, a reszta kolejki czeka na następną próbę.
- **Nieznana zmiana z serwera** (nowsza wersja, moduł 6.1) wymusza pobranie pełnego stanu. Pominięcie jej, jak w kanale na żywo, rozjechałoby kopię na stałe.

> **Pułapka:** jest jeden przypadek, w którym „błąd sieci nie gubi” zamienia się w „powtarza”. Serwer utworzył zadanie, ale odpowiedź nie dotarła do klienta (zerwane połączenie, limit czasu). Zmiana zostaje w kolejce i przy następnej synchronizacji zadanie powstaje drugi raz. To problem idempotencji, który rozwiążemy w module 6.3 nagłówkiem `Idempotency-Key`.

`TaskboardApi` dostaje metodę `getChanges`:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
 import '../models/project.dart';
+import '../models/sync.dart';
 import '../models/task.dart';
@@ class TaskboardApi @@
   Future<void> deleteTask(int id) => _send('DELETE', '$apiPrefix/tasks/$id');
 
+  /// Zmiany w projekcie od numeru [since]; bez niego pełny stan (moduł 6.2).
+  Future<ProjectChanges> getChanges(int projectId, {int? since}) async =>
+      ProjectChanges.fromJson(
+        await _send(
+          'GET',
+          Uri(
+            path: '$apiPrefix/projects/$projectId/changes',
+            queryParameters: {'since': ?since?.toString()},
+          ).toString(),
+        ) as Map<String, Object?>,
+      );
+
```

Adres budujemy przez `Uri`, a nie sklejanie tekstu, żeby parametr był poprawnie zakodowany. `'since': ?since?.toString()` to ten sam element mapy *null-aware* co w module 6.1: bez `since` w mapie nie ma klucza, więc adres nie ma parametru i serwer odpowie pełnym stanem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (353 linii)</summary>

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
import '../models/sync.dart';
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

## 4. Konflikty

Ala offline odznacza „Mleko”. W tym czasie Olek zmienia jego tytuł na „Mleko owsiane”. Przy synchronizacji `PATCH` Ali z `version: 1` dostaje `409`, bo zadanie ma już wersję 2 (moduł 3.4). Co teraz?

| Strategia | Wynik | Kiedy |
|-----------|-------|-------|
| Serwer wygrywa | zmiana Ali przepada | Dane, których klient nie powinien nadpisywać (np. stan płatności). |
| Klient wygrywa w całości | tytuł Olka przepada, choć Ala go nie ruszała | Prawie nigdy: gubi cudzą pracę bez powodu. |
| **Pola zmienione lokalnie wygrywają** | „Mleko owsiane” i odznaczone | Większość aplikacji typu lista zadań czy notatki. |
| Zapytaj użytkownika | ekran „twoja wersja / ich wersja” | Długie teksty, dokumenty: gdy pomyłka jest kosztowna. |

Wybieramy trzecią strategię. Pobieramy aktualne zadanie i wysyłamy te same pola z nową wersją. Prawdziwy konflikt (ktoś zmienił **to samo** pole na inną wartość) rozpoznajemy, porównując wersję z serwera z zapamiętaną bazą. Wtedy też wygrywa lokalna zmiana, ale użytkownik dostaje komunikat, bo nadpisał czyjąś pracę.

Dla Ali i Olka wygląda to tak:

```mermaid
sequenceDiagram
    participant A as synchronize u Ali
    participant S as serwer
    Note over A: w kolejce PendingUpdate zadania 1<br/>patch done true, baza Mleko v1
    A->>S: PATCH /tasks/1 done true, version 1
    S-->>A: 409, zadanie ma już wersję 2
    A->>S: GET /tasks/1
    S-->>A: Mleko owsiane, v2
    Note over A: porównanie z bazą: zmienił się tytuł,<br/>a Ala zmieniała tylko done, więc bez konfliktu
    A->>S: PATCH /tasks/1 done true, version 2
    S-->>A: 200, Mleko owsiane, odznaczone, v3
```

W kodzie to gałąź `409` w `_push`. Pętla `for` robi najwyżej trzy próby `PATCH`, każdą następną z wersją odczytaną z serwera. Pola do komunikatu wybiera `_clashes`: pole się zderza, gdy zmieniliśmy je lokalnie, ktoś inny też je zmienił (wersja z serwera różni się od bazy) i to na inną wartość niż nasza:

```dart nocheck
List<String> _clashes(TaskPatch ours, Task base, Task server) => [
  if (ours.title case final title?
      when server.title != base.title && server.title != title)
    'title',
  if (ours.done case final done?
      when server.done != base.done && server.done != done)
    'done',
  if (ours.due case (:final value)
      when server.due != base.due && server.due != value)
    'due',
];
```

Termin `due` ma inny wzorzec niż reszta, bo w `TaskPatch` jest rekordem `(value: ...)`: dzięki temu da się odróżnić „nie zmieniaj terminu” (`null`) od „usuń termin” (rekord z `value: null`, moduł 2.2). Jeśli oboje ustawili tę samą wartość, konfliktu nie ma, bo niczyja praca nie przepadła.

Pozostałe odpowiedzi serwera:

- **`404`:** zadanie usunięto. Zmiana przepada i usuwamy zadanie z kopii, z komunikatem.
- **`403` / `422`:** serwer odrzucił zmianę, bo straciliśmy uprawnienia albo dane są niepoprawne. Przywracamy wersję z serwera, żeby kopia nie pokazywała czegoś, czego nie ma, i informujemy użytkownika.
- **Trzy konflikty z rzędu:** ktoś zmienia zadanie bardzo intensywnie. Zostawiamy zmianę w kolejce na następny raz, zamiast próbować w nieskończoność.

## 5. Testy

`FlakyClient` symuluje utratę sieci: owija klienta HTTP i na żądanie rzuca `ClientException`, jak przy braku połączenia.

Klienci `TaskboardApi` w testach rozmawiają z handlerem bez prawdziwej sieci, przez `clientFor` z testów klienta. W `setUp` Ala zakłada projekt z jednym zadaniem „Mleko” i dodaje Olka jako edytora. Każdy test sprawdza jedną decyzję z tego modułu:

| Test | Sprawdza |
|------|----------|
| pierwsza synchronizacja: pełny stan projektu | odpowiedź `snapshot` bez `since` (sekcja 2) |
| potem tylko zmiany, a usunięcie zostawia ślad | zmiany przyrostowe i *tombstone* (sekcja 2) |
| zmiany offline trafiają na serwer po synchronizacji | kolejkę, łączenie zmian, zamianę lokalnego id i to, że błąd sieci nic nie gubi (sekcja 3) |
| konflikt: różne pola łączą się, to samo pole jest zgłaszane | rozwiązywanie `409` (sekcja 4) |
| zadanie usunięte na serwerze: zmiana przepada z komunikatem | obsługę `404` (sekcja 4) |
| usunięty dziennik: pełny stan zamiast dziury | znacznik `pruned_through` (sekcja 2) |
| wiele zmian: kilka stron (`hasMore`) | stronicowanie zmian: 520 zdarzeń to dwie strony |
| replika z kolejką przeżywa zapis do JSON | `toJson` i `fromJson` kopii razem z licznikiem lokalnych id |

```dart nocheck
// Plik: packages/taskboard_server/test/sync_test.dart
import 'dart:convert';

import 'package:http/http.dart' as http;
import 'package:shelf/shelf.dart';
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

/// Klient, któremu można „wyłączyć sieć”.
class FlakyClient extends http.BaseClient {
  final http.Client inner;
  var offline = false;

  FlakyClient(this.inner);

  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) {
    if (offline) throw http.ClientException('Brak sieci', request.url);
    return inner.send(request);
  }
}

void main() {
  late Database db;
  late TaskboardApi ala, olek;
  late FlakyClient alaNetwork;

  Future<TaskboardApi> apiFor(
    Handler handler,
    String email, {
    http.Client? client,
  }) async {
    final sessions = testSessions(db);
    final token = await loginAs(db, sessions, email: email);
    final api = TaskboardApi(
      Uri.parse('http://localhost'),
      client: client ?? clientFor(handler),
    );
    await api.tokens.write(
      TokenPair(accessToken: token, refreshToken: '-', expiresIn: 900),
    );
    return api;
  }

  setUp(() async {
    db = testDatabase();
    final handler = testHandler(db: db);
    alaNetwork = FlakyClient(clientFor(handler));
    ala = await apiFor(handler, 'ala@example.com', client: alaNetwork);
    olek = await apiFor(handler, 'olek@example.com');
    await ala.createProject(const NewProject(name: 'Dom'));
    await ala.setMember(
      1,
      const MemberRequest(email: 'olek@example.com', role: ProjectRole.editor),
    );
    await ala.createTask(1, const NewTask(title: 'Mleko')); // seq 1
  });

  Map<int, String> titles(ProjectReplica replica) => {
    for (final t in replica.tasks.values) t.id: t.title,
  };

  test('pierwsza synchronizacja: pełny stan projektu', () async {
    final replica = ProjectReplica(1);
    final report = await synchronize(ala, replica);
    expect(report.snapshot, isTrue);
    expect(titles(replica), {1: 'Mleko'});
    expect(replica.lastSeq, 1);
  });

  test('potem tylko zmiany, a usunięcie zostawia ślad', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    await olek.createTask(1, const NewTask(title: 'Chleb')); // seq 2
    await olek.deleteTask(1); // seq 3: tombstone

    final report = await synchronize(ala, replica);
    expect((report.snapshot, report.pulled), (false, 2));
    expect(titles(replica), {2: 'Chleb'});
    expect(replica.lastSeq, 3);
  });

  test('zmiany offline trafiają na serwer po synchronizacji', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    alaNetwork.offline = true;

    final local = replica.add(const NewTask(title: 'Ser'));
    expect(local.id, -1); // lokalny identyfikator
    replica.update(local.id, const TaskPatch(done: true));
    replica.update(1, const TaskPatch(title: 'Mleko 2%'));
    replica.update(1, const TaskPatch(done: true)); // łączy się z poprzednią
    expect(replica.pending, hasLength(3));

    await expectLater(
      synchronize(ala, replica),
      throwsA(isA<http.ClientException>()),
    );
    expect(replica.pending, hasLength(3)); // nic nie zginęło

    alaNetwork.offline = false;
    final report = await synchronize(ala, replica);
    expect(report.pushed, 3);
    expect(replica.pending, isEmpty);
    final server = (await olek.listTasks(1)).items;
    expect(
      [for (final t in server) (t.id, t.title, t.done)],
      [(1, 'Mleko 2%', true), (2, 'Ser', true)],
    );
    expect(titles(replica), {1: 'Mleko 2%', 2: 'Ser'}); // -1 zamienione na 2
  });

  test('konflikt: różne pola łączą się, to samo pole jest zgłaszane', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    await olek.createTask(1, const NewTask(title: 'Chleb'));
    await synchronize(ala, replica);

    replica.update(1, const TaskPatch(done: true)); // Ala offline: done
    replica.update(2, const TaskPatch(title: 'Chleb razowy')); // i tytuł
    await olek.updateTask(1, const TaskPatch(title: 'Mleko owsiane'));
    await olek.updateTask(2, const TaskPatch(title: 'Bułki'));

    final report = await synchronize(ala, replica);
    expect(report.conflicts, [
      'Zadanie 2: title zmienione też przez kogoś innego; zostaje twoja wersja',
    ]);
    final server = {for (final t in (await olek.listTasks(1)).items) t.id: t};
    expect((server[1]!.title, server[1]!.done), ('Mleko owsiane', true));
    expect(server[2]!.title, 'Chleb razowy');
    expect(replica.tasks[1]!.title, 'Mleko owsiane');
  });

  test('zadanie usunięte na serwerze: zmiana przepada z komunikatem', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    replica.update(1, const TaskPatch(done: true));
    await olek.deleteTask(1);

    final report = await synchronize(ala, replica);
    expect(report.conflicts.single, contains('usunięto na serwerze'));
    expect(replica.tasks, isEmpty);
  });

  test('usunięty dziennik: pełny stan zamiast dziury', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica); // lastSeq 1, widzi „Mleko”
    await olek.createTask(1, const NewTask(title: 'Chleb')); // seq 2
    await olek.deleteTask(1); // seq 3: „Mleko” usunięte
    EventLog(db).pruneThrough(3); // dziennik projektu jest teraz pusty

    final report = await synchronize(ala, replica);
    // Bez pełnego stanu Ala dalej widziałaby usunięte „Mleko”, a „Chleb”
    // nigdy by się nie pojawił.
    expect(report.snapshot, isTrue);
    expect(titles(replica), {2: 'Chleb'});
  });

  test('wiele zmian: kilka stron (hasMore)', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    for (var i = 0; i < 520; i++) {
      await olek.createTask(1, NewTask(title: 'Zadanie $i'));
    }
    final report = await synchronize(ala, replica);
    expect(report.pulled, 520); // dwie strony: 500 + 20
    expect(replica.tasks, hasLength(521));
  });

  test('replika z kolejką przeżywa zapis do JSON', () async {
    final replica = ProjectReplica(1);
    await synchronize(ala, replica);
    replica
      ..add(const NewTask(title: 'Ser'))
      ..update(1, const TaskPatch(done: true))
      ..delete(1);
    final copy = ProjectReplica.fromJson(
      jsonDecode(jsonEncode(replica.toJson())) as Map<String, Object?>,
    );
    expect(jsonEncode(copy.toJson()), jsonEncode(replica.toJson()));
    expect(copy.add(const NewTask(title: 'Jajka')).id, -2);
  });
}
```

Czy testy coś sprawdzają? Dwa sprawdzenia kontrfaktyczne:

- `isComplete` zawsze zwracające `true` (czyli brak wykrywania przyciętego dziennika):

  ```
  00:00 +5 -1: test/sync_test.dart: usunięty dziennik: pełny stan zamiast dziury [E]
  00:00 +16 -2: test/hub_test.dart: usunięte zdarzenia: resync_required zamiast dziury [E]
  ```

- brak zamiany lokalnego id w czekających zmianach (`PendingUpdate(id, ...)` zamiast `PendingUpdate(created.id, ...)`):

  ```
  00:00 +2 -1: zmiany offline trafiają na serwer po synchronizacji [E]
  ```

Z poprawnym kodem przechodzi cały zestaw:

```
00:06 +194: All tests passed!
```

## 6. CLI: praca offline

Polecenia `local-*` zmieniają tylko lokalną kopię w pliku JSON, bez połączenia z serwerem. `sync` wysyła kolejkę i pobiera zmiany. Nowe zadania mają ujemne id, a argument zaczynający się od `-` pakiet `args` bierze za opcję, więc podaje się je po separatorze `--`: `local-done 1 -- -1`.

Kopia musi przetrwać między wywołaniami CLI, więc trafia do pliku. Zajmuje się tym mała klasa `ReplicaFile` w pakiecie klienta (nie w `taskboard_shared`, bo używa `dart:io`). Wie, gdzie leży plik danego projektu, wczytuje kopię albo tworzy pustą, gdy pliku jeszcze nie ma, i zapisuje ją bezpiecznie, przez plik tymczasowy:

```dart nocheck
// Plik: packages/taskboard_client/lib/src/replica_file.dart
import 'dart:convert';
import 'dart:io';

import 'package:taskboard_shared/taskboard_shared.dart';

/// Lokalna kopia projektu w pliku JSON: `TASKBOARD_REPLICA_DIR`
/// (domyślnie katalog domowy) / `.taskboard_replica_<projekt>.json`.
class ReplicaFile {
  final File file;

  ReplicaFile(int projectId)
    : file = File('${_directory()}/.taskboard_replica_$projectId.json');

  static String _directory() {
    final env = Platform.environment;
    return env['TASKBOARD_REPLICA_DIR'] ??
        env['HOME'] ??
        env['USERPROFILE'] ??
        '.';
  }

  ProjectReplica load(int projectId) => file.existsSync()
      ? ProjectReplica.fromJson(
          jsonDecode(file.readAsStringSync()) as Map<String, Object?>,
        )
      : ProjectReplica(projectId);

  /// Zapis przez plik tymczasowy i `rename`: przerwany zapis (awaria,
  /// Ctrl+C) zostawia starą kopię, a nie pół pliku, którego nie da się
  /// odczytać. `rename` w obrębie jednego katalogu jest niepodzielny.
  void save(ProjectReplica replica) {
    final temporary = File('${file.path}.tmp')
      ..writeAsStringSync(jsonEncode(replica.toJson()), flush: true);
    temporary.renameSync(file.path);
  }
}
```

W samym CLI dochodzą dwa nowe przypadki w `switch` po poleceniach. Pierwszy obsługuje wszystkie polecenia `local-*` naraz: wczytuje kopię, zmienia ją i zapisuje. Żadne z nich nie łączy się z serwerem. Drugi, `sync`, wywołuje `synchronize` i wypisuje raport:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
 import 'package:taskboard_client/src/live.dart';
+import 'package:taskboard_client/src/replica_file.dart';
 import 'package:taskboard_client/src/sse.dart';
@@ … @@
       await sigint.cancel();
+    case [
+      'local' || 'local-add' || 'local-done' || 'local-title' || 'local-rm',
+      final id,
+      ...final rest,
+    ]:
+      final projectId = int.parse(id);
+      final file = ReplicaFile(projectId);
+      final replica = file.load(projectId);
+      try {
+        switch ([args.rest.first, ...rest]) {
+          case ['local']:
+            final tasks = replica.tasks.values.toList()
+              ..sort((a, b) => a.id.compareTo(b.id));
+            tasks.forEach(printTask);
+            print(
+              'W kolejce: ${replica.pending.length}, '
+              'ostatnia zmiana z serwera: ${replica.lastSeq ?? '-'}',
+            );
+          case ['local-add', final title]:
+            printTask(replica.add(NewTask(title: title)));
+          case ['local-done', final task]:
+            replica.update(int.parse(task), const TaskPatch(done: true));
+          case ['local-title', final task, final title]:
+            replica.update(int.parse(task), TaskPatch(title: title));
+          case ['local-rm', final task]:
+            replica.delete(int.parse(task));
+          default:
+            stderr.writeln(_usage);
+            return 64;
+        }
+      } on ArgumentError catch (e) {
+        stderr.writeln('Nie ma zadania ${e.invalidValue} w lokalnej kopii');
+        return 1;
+      }
+      file.save(replica);
+    case ['sync', final id]:
+      final projectId = int.parse(id);
+      final file = ReplicaFile(projectId);
+      final replica = file.load(projectId);
+      try {
+        final report = await synchronize(api, replica);
+        print(
+          'Wysłano: ${report.pushed}, '
+          '${report.snapshot ? 'pobrano pełny stan' : 'pobrano zmian: ${report.pulled}'}, '
+          'ostatnia zmiana: ${replica.lastSeq}',
+        );
+        report.conflicts.forEach(print);
+      } finally {
+        file.save(replica); // także po błędzie: wysłane zmiany są już z kolejki
+      }
     case ['events', final id]:
```

Kilka rzeczy wartych uwagi:

- **Dwa poziomy dopasowania.** Zewnętrzny wzorzec łapie nazwę polecenia i numer projektu, a resztę argumentów zbiera w `rest`. Wewnętrzny `switch` dopasowuje nazwę razem z resztą i sprawdza liczbę argumentów każdego polecenia. Kod wczytania i zapisu kopii jest dzięki temu w jednym miejscu.
- **Nieznane zadanie.** `update` i `delete` w `ProjectReplica` rzucają `ArgumentError`, gdy zadania nie ma w kopii. CLI zamienia go na czytelny komunikat.
- **`finally` w `sync`.** Kopia jest zapisywana także wtedy, gdy synchronizacja przerwie się wyjątkiem. Zmiany wysłane przed błędem zniknęły już z kolejki w pamięci. Bez zapisu plik dalej by je zawierał i następne `sync` wysłałoby je drugi raz.

Diff pomija tekst pomocy (`_usage`), który dostał nową grupę poleceń „Praca offline”.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (452 linii)</summary>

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
  Nowe zadania mają ujemne id; podawaj je po --, np. local-done 1 -- -1''';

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

Scenariusz: Ala synchronizuje projekt, serwer zostaje wyłączony, Ala pracuje offline, a po ponownym uruchomieniu serwera Olek zmienia te same zadania.

```
[ala] $ taskboard_client sync 1
Wysłano: 0, pobrano pełny stan, ostatnia zmiana: 2
```

Serwer wyłączony:

```
[ala] $ taskboard_client local-add 1 Jajka
-1	[ ] Jajka  v0
[ala] $ taskboard_client local-done 1 1
[ala] $ taskboard_client local-title 1 2 Chleb razowy
[ala] $ taskboard_client local 1
-1	[ ] Jajka  v0
1	[x] Mleko  v1
2	[ ] Chleb razowy  v1
W kolejce: 3, ostatnia zmiana z serwera: 2
[ala] $ taskboard_client sync 1
Nie można połączyć się z serwerem: Connection refused
```

Serwer znowu działa, Olek zmienia oba zadania:

```
[olek] $ taskboard_client task-title 1 Mleko owsiane
1	[ ] Mleko owsiane  v2
[olek] $ taskboard_client task-title 2 Bułki
2	[ ] Bułki  v2
```

Synchronizacja Ali:

```
[ala] $ taskboard_client sync 1
Wysłano: 3, pobrano zmian: 5, ostatnia zmiana: 7
Zadanie 2: title zmienione też przez kogoś innego; zostaje twoja wersja
[ala] $ taskboard_client local 1
1	[x] Mleko owsiane  v3
2	[ ] Chleb razowy  v3
3	[ ] Jajka  v1
W kolejce: 0, ostatnia zmiana z serwera: 7
```

- Zadanie 1: zmiany się połączyły. Tytuł jest od Olka, odznaczenie od Ali, i bez komunikatu, bo zmieniono różne pola.
- Zadanie 2: oboje zmienili tytuł. Wygrała Ala, a komunikat mówi jej, że nadpisała czyjąś zmianę.
- „Jajka” dostały od serwera id 3.
- „Pobrano zmian: 5” to dwie zmiany Olka i trzy własne zmiany Ali, które wróciły z dziennika. Ich ponowne zastosowanie niczego nie zmienia.

> **We Flutterze:** kopia trafia zwykle do lokalnej bazy (`sqlite3` działa także we Flutterze, a moduł 3.6 pokazał Drift), a nie do pliku JSON. Synchronizację uruchamia się przy starcie, przy powrocie aplikacji na pierwszy plan i po odzyskaniu sieci. Komunikaty z `SyncReport.conflicts` dobrze pokazać jako dyskretne powiadomienie z możliwością cofnięcia.

> **W produkcji:** aplikacje, które synchronizują wiele typów danych, zwykle mają jeden dziennik zmian dla wszystkiego, a nie po jednym na typ. Dla danych edytowanych przez wiele osób naraz (wspólne dokumenty) zamiast „pole wygrywa” stosuje się struktury CRDT, które scalają zmiany bez konfliktów. To temat na osobny kurs.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Co się zmieniło? | `GET /projects/{id}/changes?since=N` z dziennika `task_events` | Ten sam dziennik co w kanale na żywo. |
| Pierwsza synchronizacja | bez `since`: pełny stan (`snapshot`) i `lastSeq` | `lastSeq` czytamy **przed** zadaniami. |
| Usunięcia | zdarzenie `deleted` w dzienniku (*tombstone*) | Bez śladu klient nie dowie się, że zadanie zniknęło. |
| Przycięty dziennik | znacznik `pruned_through`, wtedy pełny stan | Porównanie z najstarszym zdarzeniem projektu nie wystarcza. |
| Zmiany offline | lokalna kopia + kolejka `PendingChange` | Nowe zadanie ma ujemne, lokalne id do czasu wysłania. |
| Kolejność | najpierw wysłanie kolejki, potem pobranie zmian | Pobranie nie może nadpisać niewysłanych zmian. |
| Konflikt (`409`) | pola zmienione lokalnie wygrywają, resztę bierzemy z serwera | Zgłaszamy, gdy ktoś zmienił **to samo** pole. |
| Przerwana synchronizacja | niewysłane zmiany zostają w kolejce | Zapis kopii przez plik tymczasowy i `rename`. |

## Podsumowanie

- `GET /projects/{id}/changes?since=N` zwraca zmiany z dziennika albo pełny stan, gdy dziennik po `N` jest niekompletny lub klient synchronizuje się pierwszy raz.
- Usunięcia muszą zostawiać ślad (*tombstone*); u nas to zdarzenie `deleted`.
- Znacznik `pruned_through` wykrywa przycięty dziennik także wtedy, gdy projekt nie ma już żadnych zdarzeń.
- Klient trzyma lokalną kopię z kolejką zmian. Synchronizacja najpierw wysyła, potem pobiera, a zmiana znika z kolejki dopiero po udanym wysłaniu.
- Konflikty: pola zmienione lokalnie wygrywają, a zmiana tego samego pola przez kogoś innego trafia do komunikatu dla użytkownika.
- Operacje są idempotentne, więc powtórzenie kroku niczego nie psuje, a zgubienie go byłoby błędem.

---

## Ćwiczenia

### Ćwiczenie 1: Co będzie w kopii? (Przewidź wynik)

Kopia Ali: zadania `1 Mleko v1` i `2 Chleb v1`, pusta kolejka. Offline Ala robi kolejno:

1. `local-title 1 1 Kefir`
2. `local-add 1 Ser` (dostaje `-1`)
3. `local-done 1 -- -1`
4. `local-rm 1 2`
5. `local-rm 1 -- -1`

W tym czasie Olek oznacza zadanie 1 jako zrobione i usuwa zadanie 2. Jak wygląda kolejka przed synchronizacją, co zostanie wysłane, jakie komunikaty zobaczy Ala i jaki będzie stan po synchronizacji?

<details><summary>Odpowiedź</summary>

- Kolejka: `PendingUpdate(1, title: Kefir, base: v1)` i `PendingDelete(2)`. Utworzenie `-1` i jego zmiana zniknęły w kroku 5, bo zadanie nie dotarło na serwer, więc nie ma czego usuwać.
- Wysłanie: `PATCH /tasks/1` z `version: 1` dostaje `409`, bo Olek zrobił v2. Pobranie zadania: tytuł bez zmian względem bazy, więc nie ma konfliktu. Ponowny `PATCH` z `version: 2` się udaje. `DELETE /tasks/2` dostaje `404`, bo Olek je usunął. To nie jest błąd, cel jest osiągnięty.
- Komunikaty: brak.
- Stan: `1 Kefir [x]` (tytuł Ali, odznaczenie Olka).

</details>

### Ćwiczenie 2: Synchronizacja „po dacie” (Znajdź błąd)

```dart nocheck
// Serwer
router.get('/projects/<id>/tasks/changed', (Request request, String id) async {
  final since = DateTime.parse(request.url.queryParameters['since']!);
  final tasks = db.select(
    'SELECT * FROM tasks WHERE project_id = ? AND updated_at > ?',
    [int.parse(id), since.toIso8601String()],
  );
  return jsonResponse({
    'tasks': [for (final row in tasks) taskFromRow(row).toJson()],
    'now': DateTime.now().toIso8601String(),
  });
});

// Klient: since = 'now' z poprzedniej odpowiedzi
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **Brak śladów usunięć:** usunięte zadania nigdy nie dotrą do klienta.
2. **Zegar zamiast licznika:** `now` jest czytane **po** zapytaniu. Zmiana zapisana między zapytaniem a odczytem `now` ma `updated_at` mniejsze niż `now` i przepadnie przy następnej synchronizacji. Na dodatek zegar serwera może się cofnąć (synchronizacja NTP), a dwie zmiany w tej samej milisekundzie są nierozróżnialne. Licznik `seq` z AUTOINCREMENT nie ma tych problemów.
3. **Brak sprawdzenia dostępu do projektu:** każdy zalogowany (albo nawet niezalogowany, zależnie od miejsca trasy) czyta zadania dowolnego projektu.
4. **Brak stronicowania:** po miesiącu offline odpowiedź może mieć tysiące zadań.
5. **Brak walidacji `since`:** brak parametru albo zły format daje `500` zamiast `400`.
6. **`DateTime.now()` bez `toUtc()`:** porównanie z `updated_at` w UTC zależy od strefy czasowej serwera.

</details>

### Ćwiczenie 3: Strategia „zapytaj użytkownika” (Zadanie)

Dodaj do `synchronize` parametr `resolve`: funkcję, która dla prawdziwego konfliktu (to samo pole) dostaje bazę, wersję serwera i lokalną zmianę, a zwraca, która wersja ma wygrać: `ours` albo `theirs`. Domyślnie `ours`, jak dotąd. W CLI dodaj opcję `sync --theirs`, która w konfliktach zostawia wersję serwera. Co trzeba zrobić z kopią, gdy wygrywa `theirs`?

<details><summary>Propozycja rozwiązania</summary>

- Typ: `enum Resolution { ours, theirs }` i `Future<Resolution> Function(Task base, Task server, TaskPatch ours)`. Asynchroniczny, bo aplikacja Flutter pokaże okno i poczeka na wybór.
- W gałęzi `409`, gdy `clashes` nie jest puste, wywołujemy `resolve`. Przy `theirs` usuwamy z łatki pola, które się zderzyły (np. `TaskPatch(title: null, done: patch.done, ...)`). Jeśli łatka stała się pusta, nie wysyłamy jej wcale. Inaczej wysyłamy resztę z nową wersją.
- Kopia: przy `theirs` zadanie w kopii trzeba ustawić na wersję z serwera z nałożonymi pozostałymi polami. Najprościej przypisać wynik `updateTask`, a gdy łatka była pusta, pobrane wcześniej zadanie `server`.
- CLI: `--theirs` przekazuje `(_, _, _) async => Resolution.theirs`, a komunikat w raporcie mówi „zostaje wersja serwera”.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Wersjonowanie API i wymuszanie aktualizacji](01-wersjonowanie.md) · **Następny moduł:** [Idempotencja i ponawianie](03-idempotencja.md) · [Spis treści](../README.md)
