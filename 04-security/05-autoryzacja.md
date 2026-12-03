---
id: "4.5"
title: "Autoryzacja"
difficulty: "intermediate"
section: "04-security"
prerequisites:
  - "Tokeny dla aplikacji"
---

# 4.5 Autoryzacja

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tokeny dla aplikacji](03-tokeny.md)
- **Cele nauki:**
  1. Odróżniać uwierzytelnianie („kim jesteś”) od autoryzacji („co ci wolno”)
  2. Rozpoznawać i zamykać lukę IDOR: dostęp do cudzych zasobów przez podmianę identyfikatora
  3. Zaprojektować role w projekcie i sprawdzać je w każdym endpoincie
  4. Świadomie wybierać między `404` a `403`
  5. Pilnować niezmienników, np. że projekt zawsze ma właściciela
  6. Znać założenia kluczy API dla komunikacji maszyna–maszyna

---

## 1. Uwierzytelnianie to nie autoryzacja

Moduł 4.3 skończył się problemem: Olek, zalogowany na własne konto, widział projekt Ali i mógł go zmienić albo usunąć. Serwer wiedział, **kim** jest Olek (uwierzytelnianie), ale nie sprawdzał, **do czego** Olek ma dostęp (autoryzacja).

Ta luka ma nazwę **IDOR** (*Insecure Direct Object Reference*): dostęp do obiektu tylko na podstawie identyfikatora z żądania. Identyfikatory projektów to kolejne liczby, więc wystarczy pętla `for id in 1..10000: GET /api/projects/$id`. Losowe identyfikatory (UUID) utrudniają zgadywanie, ale nie są zabezpieczeniem: identyfikatory wyciekają w linkach, logach i zrzutach ekranu. Jedyną obroną jest sprawdzenie uprawnień przy **każdym** dostępie.

OWASP od lat umieszcza błędy kontroli dostępu na pierwszym miejscu listy najczęstszych podatności aplikacji webowych. Nie dlatego, że są trudne do naprawienia, tylko dlatego, że łatwo o jednym endpoincie zapomnieć.

### Co zbudujemy

Zmiana przechodzi przez cały serwer, od bazy po CLI, ale idea jest jedna: projekt ma członków z rolami, a każdy dostęp do projektu, zadania czy załącznika sprawdza rolę zalogowanego użytkownika.

1. **Role i członkostwo** (sekcja 2): `enum ProjectRole` we wspólnym kodzie i tabela `project_members` w bazie.
2. **Repozytorium** (sekcja 3): listy i odczyty filtrowane po użytkowniku, metody do zarządzania członkami i pilnowanie, żeby projekt zawsze miał właściciela.
3. **Sprawdzanie dostępu** (sekcja 4): dwie funkcje, `requireProjectRole` i `requireTaskRole`, wywoływane na początku każdego handlera, nowy błąd `403` i endpointy członków.
4. **Testy** (sekcja 5) z perspektywy dwóch użytkowników: właścicielki projektu i obcego.
5. **Klient i CLI** (sekcja 6): polecenia do zarządzania członkami i poprawka błędu klienta, który wyszedł przy okazji.
6. **Klucze API** (sekcja 7): tylko założenia, bez implementacji.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Role w projekcie

Każdy projekt ma członków z rolami:

| Rola | Może |
|------|------|
| `viewer` | czytać projekt, zadania, załączniki i listę członków |
| `editor` | to co `viewer` oraz tworzyć, zmieniać i usuwać zadania i załączniki |
| `owner` | to co `editor` oraz zarządzać członkami i usunąć projekt |

Role trafiają do pakietu wspólnego, bo potrzebuje ich też aplikacja: pokaże lub ukryje przyciski według roli. W pliku modeli dochodzą trzy rzeczy:

- `enum ProjectRole` z metodą `includes`, która odpowiada na pytanie „czy ta rola wystarcza?”,
- pole `role` w `Project`, czyli rola **zalogowanego** użytkownika w tym projekcie (ten sam projekt Ala widzi jako `owner`, a Olek jako `viewer`),
- dwie nowe klasy dla endpointów członków z sekcji 4: `Member` (członek w odpowiedzi) i `MemberRequest` (treść żądania „dodaj albo zmień rolę”).

Plik `packages/taskboard_shared/lib/src/models/project.dart`:

```diff
-/// Projekt: nazwana grupa zadań.
+/// Rola w projekcie. Kolejność ma znaczenie: każda rola ma uprawnienia
+/// poprzednich.
+enum ProjectRole {
+  /// Czyta projekt i zadania.
+  viewer,
+
+  /// Dodatkowo tworzy, zmienia i usuwa zadania.
+  editor,
+
+  /// Dodatkowo zarządza członkami i usuwa projekt.
+  owner;
+
+  bool includes(ProjectRole other) => index >= other.index;
+
+  static ProjectRole fromJson(Object? value) => switch (value) {
+    'viewer' => viewer,
+    'editor' => editor,
+    'owner' => owner,
+    _ => throw FormatException('Nieznana rola', value),
+  };
+}
+
+/// Projekt: nazwana grupa zadań. [role] to rola zalogowanego użytkownika.
 final class Project {
   final int id;
   final String name;
   final DateTime createdAt;
+  final ProjectRole role;
 
   const Project({
     required this.id,
     required this.name,
     required this.createdAt,
+    required this.role,
   });
@@ factory Project.fromJson(...) @@
-    {'id': int id, 'name': String name, 'createdAt': Object createdAt} =>
-      Project(id: id, name: name, createdAt: dateFromJson(createdAt)),
+    {
+      'id': int id,
+      'name': String name,
+      'createdAt': Object createdAt,
+      'role': Object role,
+    } =>
+      Project(
+        id: id,
+        name: name,
+        createdAt: dateFromJson(createdAt),
+        role: ProjectRole.fromJson(role),
+      ),
@@ toJson() @@
     'createdAt': dateToJson(createdAt),
+    'role': role.name,
   };
```

Kolejność wartości w `enum` wyraża hierarchię: `includes` porównuje indeksy, więc `editor.includes(viewer)` jest prawdą. Nowa rola wstawiona w środek listy automatycznie znajdzie się we właściwym miejscu hierarchii.

`ProjectRole.fromJson` rzuca `FormatException` dla nieznanej nazwy, tak jak `fromJson` pozostałych modeli dla niepoprawnych danych. Klasy `Member` i `MemberRequest` na końcu pliku są zbudowane według tego samego wzoru co `Project` (dopasowanie mapy w `fromJson`, `toJson`), więc diff je pomija.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/models/project.dart</code> (115 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/project.dart
import 'json.dart';

/// Rola w projekcie. Kolejność ma znaczenie: każda rola ma uprawnienia
/// poprzednich.
enum ProjectRole {
  /// Czyta projekt i zadania.
  viewer,

  /// Dodatkowo tworzy, zmienia i usuwa zadania.
  editor,

  /// Dodatkowo zarządza członkami i usuwa projekt.
  owner;

  bool includes(ProjectRole other) => index >= other.index;

  static ProjectRole fromJson(Object? value) => switch (value) {
    'viewer' => viewer,
    'editor' => editor,
    'owner' => owner,
    _ => throw FormatException('Nieznana rola', value),
  };
}

/// Projekt: nazwana grupa zadań. [role] to rola zalogowanego użytkownika.
final class Project {
  final int id;
  final String name;
  final DateTime createdAt;
  final ProjectRole role;

  const Project({
    required this.id,
    required this.name,
    required this.createdAt,
    required this.role,
  });

  factory Project.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'id': int id,
      'name': String name,
      'createdAt': Object createdAt,
      'role': Object role,
    } =>
      Project(
        id: id,
        name: name,
        createdAt: dateFromJson(createdAt),
        role: ProjectRole.fromJson(role),
      ),
    _ => throw FormatException('Niepoprawny projekt', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'name': name,
    'createdAt': dateToJson(createdAt),
    'role': role.name,
  };
}

/// Dane nowego projektu, wysyłane przez klienta.
final class NewProject {
  final String name;

  const NewProject({required this.name});

  factory NewProject.fromJson(Map<String, Object?> json) => switch (json) {
    {'name': String name} => NewProject(name: name),
    _ => throw FormatException('Oczekiwano {"name": "..."}', json),
  };

  Map<String, Object?> toJson() => {'name': name};
}

/// Członek projektu.
final class Member {
  final int userId;
  final String email;
  final ProjectRole role;

  const Member({required this.userId, required this.email, required this.role});

  factory Member.fromJson(Map<String, Object?> json) => switch (json) {
    {'userId': int userId, 'email': String email, 'role': Object role} =>
      Member(userId: userId, email: email, role: ProjectRole.fromJson(role)),
    _ => throw FormatException('Niepoprawny członek', json),
  };

  Map<String, Object?> toJson() => {
    'userId': userId,
    'email': email,
    'role': role.name,
  };
}

/// Dodanie członka (albo zmiana jego roli) po adresie e-mail.
final class MemberRequest {
  final String email;
  final ProjectRole role;

  const MemberRequest({required this.email, required this.role});

  factory MemberRequest.fromJson(Map<String, Object?> json) => switch (json) {
    {'email': String email, 'role': Object role} => MemberRequest(
      email: email,
      role: ProjectRole.fromJson(role),
    ),
    _ => throw FormatException('Oczekiwano {"email", "role"}', json),
  };

  Map<String, Object?> toJson() => {'email': email, 'role': role.name};
}
```

</details>

W bazie członkostwo to osobna tabela: para (projekt, użytkownik) z rolą. Dochodzi jako szósty krok migracji. Wcześniejszych kroków nie zmieniamy, bo raz wdrożona migracja jest nienaruszalna (moduł 3.2).

Plik `packages/taskboard_server/lib/src/data/migrations.dart`:

```diff
   CREATE INDEX user_identities_by_user ON user_identities (user_id);
   ''',
+
+  // 6: członkowie projektów i ich role
+  '''
+  CREATE TABLE project_members (
+    project_id INTEGER NOT NULL REFERENCES projects (id) ON DELETE CASCADE,
+    user_id INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE,
+    role TEXT NOT NULL CHECK (role IN ('viewer', 'editor', 'owner')),
+    PRIMARY KEY (project_id, user_id)
+  ) STRICT;
+  CREATE INDEX project_members_by_user ON project_members (user_id);
+  ''',
 ];
```

- **Klucz główny `(project_id, user_id)`**: użytkownik ma w projekcie najwyżej jedną rolę.
- **`ON DELETE CASCADE`** po obu stronach: usunięcie projektu albo konta usuwa też członkostwo.
- **`CHECK`** wpuszcza tylko trzy znane role, nawet gdyby ktoś zapisał rolę z pominięciem kodu Darta.
- **Indeks po `user_id`**: klucz główny zaczyna się od `project_id`, więc nie pomoże w zapytaniu „projekty użytkownika”, którego używa lista projektów (sekcja 3).

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/migrations.dart</code> (157 linii)</summary>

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

**Pułapka:** projekty utworzone przed tą migracją nie mają członków, więc po niej nikt ich nie widzi. W prawdziwym systemie krok migracji przypisałby je komuś, np. pierwszemu użytkownikowi albo administratorowi. W tablicy zadań do tej pory testowaliśmy na świeżych bazach, więc wystarczy zacząć od nowej: usuń `data/taskboard.db`.

## 3. Repozytorium

Repozytorium musi teraz odpowiadać na pytania „czyje?” i „z jaką rolą?”. Interfejs zmienia się na dwa sposoby: metody projektów przyjmują użytkownika, a dochodzą metody członkostwa. Do tego nowy wyjątek `LastOwner` dla operacji, która zostawiłaby projekt bez właściciela.

Plik `packages/taskboard_server/lib/src/data/repository.dart`:

```diff
 abstract interface class TaskboardRepository {
-  Future<List<Project>> listProjects();
-  Future<Project?> getProject(int id);
-  Future<Project> createProject(NewProject input);
+  /// Projekty, do których należy użytkownik, z jego rolą.
+  Future<List<Project>> listProjects(int userId);
 
+  /// Projekt z rolą użytkownika albo `null`, gdy projektu nie ma
+  /// LUB użytkownik do niego nie należy.
+  Future<Project?> getProject(int id, {required int userId});
+
+  /// Nowy projekt; [ownerId] zostaje jego właścicielem.
+  Future<Project> createProject(NewProject input, {required int ownerId});
+
@@ … @@
   Future<List<int>?> deleteProject(int id);
 
+  /// Rola użytkownika w projekcie albo `null`, gdy do niego nie należy.
+  Future<ProjectRole?> roleFor(int projectId, int userId);
+
+  /// Projekt, do którego należy zadanie, albo `null`, gdy zadania nie ma.
+  Future<int?> projectOfTask(int taskId);
+
+  Future<List<Member>> listMembers(int projectId);
+
+  /// Dodaje użytkownika o adresie [email] albo zmienia jego rolę.
+  /// `null`, gdy nie ma konta z tym adresem. Odebranie roli ostatniemu
+  /// właścicielowi rzuca [LastOwner].
+  Future<Member?> setMember(int projectId, String email, ProjectRole role);
+
+  /// Usuwa członka; `false`, gdy nie należał. Ostatni właściciel: [LastOwner].
+  Future<bool> removeMember(int projectId, int userId);
+
@@ … @@
+
+/// Operacja zostawiłaby projekt bez właściciela.
+final class LastOwner implements Exception {
+  const LastOwner();
+}
```

`deleteProject` i metody zadań nie dostają użytkownika. Uprawnienia do nich sprawdza handler przed wywołaniem (sekcja 4), a `roleFor` i `projectOfTask` są właśnie po to, żeby miał czym je sprawdzić.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/repository.dart</code> (66 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/repository.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Dostęp do danych tablicy zadań. Handlery znają tylko ten interfejs,
/// więc magazyn danych (pamięć, SQLite) można podmienić bez ich zmiany.
abstract interface class TaskboardRepository {
  /// Projekty, do których należy użytkownik, z jego rolą.
  Future<List<Project>> listProjects(int userId);

  /// Projekt z rolą użytkownika albo `null`, gdy projektu nie ma
  /// LUB użytkownik do niego nie należy.
  Future<Project?> getProject(int id, {required int userId});

  /// Nowy projekt; [ownerId] zostaje jego właścicielem.
  Future<Project> createProject(NewProject input, {required int ownerId});

  /// Usuwa projekt razem z zadaniami i zwraca identyfikatory usuniętych
  /// zadań (np. do posprzątania załączników) albo `null`, gdy projektu
  /// nie było.
  Future<List<int>?> deleteProject(int id);

  /// Rola użytkownika w projekcie albo `null`, gdy do niego nie należy.
  Future<ProjectRole?> roleFor(int projectId, int userId);

  /// Projekt, do którego należy zadanie, albo `null`, gdy zadania nie ma.
  Future<int?> projectOfTask(int taskId);

  Future<List<Member>> listMembers(int projectId);

  /// Dodaje użytkownika o adresie [email] albo zmienia jego rolę.
  /// `null`, gdy nie ma konta z tym adresem. Odebranie roli ostatniemu
  /// właścicielowi rzuca [LastOwner].
  Future<Member?> setMember(int projectId, String email, ProjectRole role);

  /// Usuwa członka; `false`, gdy nie należał. Ostatni właściciel: [LastOwner].
  Future<bool> removeMember(int projectId, int userId);

  /// Zadania projektu o id większym niż [afterId], rosnąco po id.
  /// [query] to słowa do wyszukania w tytule (każde jako początek słowa).
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    String? query,
    int? afterId,
    required int limit,
  });
  Future<Task?> getTask(int id);
  Future<Task> createTask(int projectId, NewTask input);

  /// Zwraca `null`, gdy zadania nie ma. Gdy [TaskPatch.version] jest
  /// podane i różni się od wersji zadania, rzuca [VersionConflict].
  Future<Task?> updateTask(int id, TaskPatch patch);
  Future<bool> deleteTask(int id);
}

/// Zmiana oparta na nieaktualnej wersji zasobu.
final class VersionConflict implements Exception {
  final Task current;

  const VersionConflict(this.current);
}

/// Operacja zostawiłaby projekt bez właściciela.
final class LastOwner implements Exception {
  const LastOwner();
}
```

</details>

Implementacja SQLite zmienia się w ponad stu liniach, więc zamiast jednego długiego diffu przejdziemy po niej w trzech krokach.

**Odczyt projektów przez tabelę członków.** `listProjects` i `getProject` łączą `projects` z `project_members` i filtrują po użytkowniku. Rola przychodzi w tym samym wierszu (`m.role`). `createProject` robi teraz dwie rzeczy, więc działa w transakcji: wstawia projekt i od razu zapisuje twórcę jako właściciela. Projekt bez właściciela nie powinien istnieć nawet przez chwilę.

Plik `packages/taskboard_server/lib/src/data/sqlite_repository.dart`:

```diff
-  Future<List<Project>> listProjects() async => [
-    for (final row in _db.select('SELECT * FROM projects ORDER BY id'))
+  Future<List<Project>> listProjects(int userId) async => [
+    for (final row in _db.select(
+      'SELECT p.*, m.role FROM projects p '
+      'JOIN project_members m ON m.project_id = p.id '
+      'WHERE m.user_id = ? ORDER BY p.id',
+      [userId],
+    ))
       _project(row),
   ];
 
   @override
-  Future<Project?> getProject(int id) async => _db
-      .select('SELECT * FROM projects WHERE id = ?', [id])
+  Future<Project?> getProject(int id, {required int userId}) async => _db
+      .select(
+        'SELECT p.*, m.role FROM projects p '
+        'JOIN project_members m ON m.project_id = p.id '
+        'WHERE p.id = ? AND m.user_id = ?',
+        [id, userId],
+      )
       .map(_project)
       .firstOrNull;
 
   @override
-  Future<Project> createProject(NewProject input) async => _project(
-    _db.select(
+  Future<Project> createProject(
+    NewProject input, {
+    required int ownerId,
+  }) async => _db.transaction(() {
+    final row = _db.select(
       'INSERT INTO projects (name, created_at) VALUES (?, ?) RETURNING *',
       [input.name.trim(), _timestamp()],
-    ).single,
-  );
+    ).single;
+    _db.execute(
+      "INSERT INTO project_members (project_id, user_id, role) "
+      "VALUES (?, ?, 'owner')",
+      [row['id'], ownerId],
+    );
+    return _project({...row, 'role': 'owner'});
+  });
@@ … @@
-  static Project _project(Row row) => Project(
+  static Project _project(Map<String, Object?> row) => Project(
     id: row['id'] as int,
     name: row['name'] as String,
     createdAt: dateFromJson(row['created_at']),
+    role: ProjectRole.fromJson(row['role']),
   );
```

`RETURNING *` z `INSERT` zwraca kolumny tabeli `projects`, a roli w niej nie ma. Dlatego `createProject` dokłada ją do mapy: `{...row, 'role': 'owner'}`. Wynik tego zapisu to zwykła mapa, a nie `Row`, i stąd zmiana typu parametru w `_project` na `Map<String, Object?>`.

**Członkowie.** `setMember` szuka konta po znormalizowanym adresie (`normalizeEmail` z modułu 4.2) i robi *upsert*: dodaje członka albo zmienia mu rolę. `removeMember` usuwa wiersz. Obie metody na końcu, jeszcze w transakcji, wołają `_ensureOwner`:

```dart nocheck
  @override
  Future<bool> removeMember(int projectId, int userId) async =>
      _db.transaction(() {
        _db.execute(
          'DELETE FROM project_members WHERE project_id = ? AND user_id = ?',
          [projectId, userId],
        );
        if (_db.updatedRows == 0) return false;
        _ensureOwner(projectId);
        return true;
      });

  /// Wywoływane W TRANSAKCJI po zmianie członków: wyjątek ją wycofa.
  void _ensureOwner(int projectId) {
    final owners = _db.select(
      "SELECT count(*) AS n FROM project_members "
      "WHERE project_id = ? AND role = 'owner'",
      [projectId],
    ).single['n'];
    if (owners == 0) throw const LastOwner();
  }
```

Zmiana jest już zapisana, gdy `_ensureOwner` liczy właścicieli. Jeśli żadnego nie zostało, wyjątek wychodzi z funkcji przekazanej do `transaction` i cała transakcja się wycofuje. Dlaczego sprawdzamy po zmianie, a nie przed, wyjaśnia ostatni punkt listy pod kodem.

**Pozostałe nowe metody** to pojedyncze zapytania: `roleFor` (rola z `project_members`), `projectOfTask` (kolumna `project_id` zadania) i `listMembers` (członkowie z adresami e-mail z tabeli `users`, posortowani po adresie). Wiersz członka zamienia na obiekt pomocnicza funkcja `_member`, odpowiednik `_project`.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/data/sqlite_repository.dart</code> (273 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/sqlite_repository.dart
import 'package:sqlite3/sqlite3.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'repository.dart';
import 'transactions.dart';

/// Repozytorium na bazie SQLite. Metody są `async` tylko z nazwy:
/// `package:sqlite3` działa synchronicznie (moduł 3.5).
class SqliteRepository implements TaskboardRepository {
  final Database _db;
  final DateTime Function() _now;

  SqliteRepository(this._db, {DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  String _timestamp() => dateToJson(_now());

  @override
  Future<List<Project>> listProjects(int userId) async => [
    for (final row in _db.select(
      'SELECT p.*, m.role FROM projects p '
      'JOIN project_members m ON m.project_id = p.id '
      'WHERE m.user_id = ? ORDER BY p.id',
      [userId],
    ))
      _project(row),
  ];

  @override
  Future<Project?> getProject(int id, {required int userId}) async => _db
      .select(
        'SELECT p.*, m.role FROM projects p '
        'JOIN project_members m ON m.project_id = p.id '
        'WHERE p.id = ? AND m.user_id = ?',
        [id, userId],
      )
      .map(_project)
      .firstOrNull;

  @override
  Future<Project> createProject(
    NewProject input, {
    required int ownerId,
  }) async => _db.transaction(() {
    final row = _db.select(
      'INSERT INTO projects (name, created_at) VALUES (?, ?) RETURNING *',
      [input.name.trim(), _timestamp()],
    ).single;
    _db.execute(
      "INSERT INTO project_members (project_id, user_id, role) "
      "VALUES (?, ?, 'owner')",
      [row['id'], ownerId],
    );
    return _project({...row, 'role': 'owner'});
  });

  @override
  Future<ProjectRole?> roleFor(int projectId, int userId) async {
    final row = _db.select(
      'SELECT role FROM project_members WHERE project_id = ? AND user_id = ?',
      [projectId, userId],
    ).firstOrNull;
    return row == null ? null : ProjectRole.fromJson(row['role']);
  }

  @override
  Future<int?> projectOfTask(int taskId) async =>
      _db.select('SELECT project_id FROM tasks WHERE id = ?', [
            taskId,
          ]).firstOrNull?['project_id']
          as int?;

  @override
  Future<List<Member>> listMembers(int projectId) async => [
    for (final row in _db.select(
      'SELECT m.user_id, u.email, m.role FROM project_members m '
      'JOIN users u ON u.id = m.user_id WHERE m.project_id = ? '
      'ORDER BY u.email',
      [projectId],
    ))
      _member(row),
  ];

  @override
  Future<Member?> setMember(
    int projectId,
    String email,
    ProjectRole role,
  ) async => _db.transaction(() {
    final user = _db.select('SELECT id FROM users WHERE email = ?', [
      normalizeEmail(email),
    ]).firstOrNull;
    if (user == null) return null;
    _db.execute(
      'INSERT INTO project_members (project_id, user_id, role) VALUES (?, ?, ?) '
      'ON CONFLICT (project_id, user_id) DO UPDATE SET role = excluded.role',
      [projectId, user['id'], role.name],
    );
    _ensureOwner(projectId);
    return _member(
      _db.select(
        'SELECT m.user_id, u.email, m.role FROM project_members m '
        'JOIN users u ON u.id = m.user_id '
        'WHERE m.project_id = ? AND m.user_id = ?',
        [projectId, user['id']],
      ).single,
    );
  });

  @override
  Future<bool> removeMember(int projectId, int userId) async =>
      _db.transaction(() {
        _db.execute(
          'DELETE FROM project_members WHERE project_id = ? AND user_id = ?',
          [projectId, userId],
        );
        if (_db.updatedRows == 0) return false;
        _ensureOwner(projectId);
        return true;
      });

  /// Wywoływane W TRANSAKCJI po zmianie członków: wyjątek ją wycofa.
  void _ensureOwner(int projectId) {
    final owners = _db.select(
      "SELECT count(*) AS n FROM project_members "
      "WHERE project_id = ? AND role = 'owner'",
      [projectId],
    ).single['n'];
    if (owners == 0) throw const LastOwner();
  }

  @override
  Future<List<int>?> deleteProject(int id) async => _db.transaction(() {
    // Identyfikatory zadań odczytane w tej samej transakcji co usunięcie:
    // nikt nie doda zadania między odczytem a DELETE.
    final taskIds = [
      for (final row in _db.select(
        'SELECT id FROM tasks WHERE project_id = ?',
        [id],
      ))
        row['id'] as int,
    ];
    _db.execute('DELETE FROM projects WHERE id = ?', [id]);
    return _db.updatedRows == 0 ? null : taskIds;
  });

  @override
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    String? query,
    int? afterId,
    required int limit,
  }) async {
    final rows = _db.select(
      '''
      SELECT * FROM tasks
      WHERE project_id = ?1
        AND (?2 IS NULL OR done = ?2)
        AND (?3 IS NULL OR id > ?3)
        AND (?5 IS NULL OR id IN (
          SELECT rowid FROM tasks_fts WHERE tasks_fts MATCH ?5))
      ORDER BY id
      LIMIT ?4
      ''',
      [projectId, done, afterId, limit, ftsQuery(query)],
    );
    return [for (final row in rows) _task(row)];
  }

  @override
  Future<Task?> getTask(int id) async => _db
      .select('SELECT * FROM tasks WHERE id = ?', [id])
      .map(_task)
      .firstOrNull;

  @override
  Future<Task> createTask(int projectId, NewTask input) async => _task(
    _db
        .select(
          '''
      INSERT INTO tasks (project_id, title, due, updated_at)
      VALUES (?, ?, ?, ?)
      RETURNING *
      ''',
          [projectId, input.title.trim(), _date(input.due), _timestamp()],
        )
        .single,
  );

  @override
  Future<Task?> updateTask(int id, TaskPatch patch) async {
    final due = patch.due;
    // Jedno UPDATE: niezmienione pola zostają dzięki coalesce, a wersja
    // rośnie atomowo w bazie, nie w kodzie. Warunek na wersję sprawia, że
    // zmiana oparta na nieaktualnych danych nie zmienia żadnego wiersza.
    final rows = _db.select(
      '''
      UPDATE tasks SET
        title = coalesce(?1, title),
        done = coalesce(?2, done),
        due = CASE WHEN ?3 THEN ?4 ELSE due END,
        version = version + 1,
        updated_at = ?5
      WHERE id = ?6 AND (?7 IS NULL OR version = ?7)
      RETURNING *
      ''',
      [
        patch.title?.trim(),
        patch.done,
        due != null,
        _date(due?.value),
        _timestamp(),
        id,
        patch.version,
      ],
    );
    if (rows.isNotEmpty) return _task(rows.single);
    // Nic nie zmieniono: albo zadania nie ma, albo wersja się nie zgadza.
    final current = await getTask(id);
    if (current == null) return null;
    throw VersionConflict(current);
  }

  @override
  Future<bool> deleteTask(int id) async {
    _db.execute('DELETE FROM tasks WHERE id = ?', [id]);
    return _db.updatedRows > 0;
  }

  static String? _date(DateTime? date) =>
      date == null ? null : dateToJson(date);

  static Project _project(Map<String, Object?> row) => Project(
    id: row['id'] as int,
    name: row['name'] as String,
    createdAt: dateFromJson(row['created_at']),
    role: ProjectRole.fromJson(row['role']),
  );

  static Member _member(Row row) => Member(
    userId: row['user_id'] as int,
    email: row['email'] as String,
    role: ProjectRole.fromJson(row['role']),
  );

  static Task _task(Row row) => Task(
    id: row['id'] as int,
    projectId: row['project_id'] as int,
    title: row['title'] as String,
    done: row['done'] == 1,
    due: switch (row['due']) {
      null => null,
      final due => dateFromJson(due),
    },
    version: row['version'] as int,
    updatedAt: dateFromJson(row['updated_at']),
  );
}

/// Zamienia tekst od użytkownika na bezpieczne zapytanie FTS5: każde słowo
/// w cudzysłowie (operatory i znaki specjalne tracą znaczenie) z `*`
/// (dopasowanie początku słowa). Zwraca `null` dla pustego tekstu.
String? ftsQuery(String? text) {
  final words = (text ?? '')
      .replaceAll('ł', 'l')
      .replaceAll('Ł', 'L')
      .split(RegExp(r'\s+'))
      .where((word) => word.isNotEmpty);
  if (words.isEmpty) return null;
  return words.map((word) => '"${word.replaceAll('"', '""')}"*').join(' ');
}
```

</details>

Kilka decyzji:

- **`listProjects(userId)` filtruje w SQL-u** przez `JOIN project_members`. Pobranie wszystkich projektów i filtrowanie w Darcie działałoby, ale przy tysiącach projektów byłoby wolne (moduł 3.5), a jeden pominięty filtr zwracałby wszystko.
- **`getProject(id, userId: ...)` zwraca `null` dla obcego projektu**, tak samo jak dla nieistniejącego. Handler nie musi nawet wiedzieć, który przypadek zaszedł.
- **`setMember` używa `INSERT ... ON CONFLICT DO UPDATE`** (*upsert*): to samo żądanie dodaje członka albo zmienia jego rolę.
- **„Projekt ma właściciela” sprawdzane po zmianie, w tej samej transakcji.** Sprawdzenie przed zmianą („czy ten użytkownik nie jest ostatnim właścicielem?”) przegrałoby z równoczesnymi żądaniami: dwóch właścicieli jednocześnie odbiera sobie nawzajem rolę i każde żądanie przed zmianą widzi „jest jeszcze ten drugi”. Sprawdzenie po zmianie w transakcji widzi stan końcowy, a wyjątek `LastOwner` cofa całą zmianę.

## 4. Sprawdzanie dostępu

Repozytorium umie już powiedzieć, jaką rolę ma użytkownik. Teraz potrzebne jest jedno miejsce, które zamieni tę wiedzę na decyzję: przepuścić, `404` albo `403`. Gdyby każdy handler porównywał role po swojemu, prędzej czy później któryś zrobiłby to inaczej.

Nowy plik `access.dart` zawiera dwie funkcje:

- `requireProjectRole` sprawdza, czy zalogowany użytkownik (`AuthUser` z modułu 4.3) ma w projekcie co najmniej wskazaną rolę, i zwraca jego faktyczną rolę,
- `requireTaskRole` robi to samo dla zadania: najpierw ustala jego projekt (`projectOfTask`), a potem woła `requireProjectRole`.

Obie nie zwracają „tak/nie”, tylko rzucają wyjątek z hierarchii `ApiError`. Handler nie musi więc niczego sprawdzać: jeśli wywołanie się zakończy, dostęp jest przyznany.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/auth/access.dart
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/errors.dart';
import 'sessions.dart';

/// Sprawdza, czy [user] ma w projekcie co najmniej rolę [minimum].
///
/// Kto do projektu nie należy, dostaje `404`, a nie `403`: odpowiedź
/// „nie wolno” zdradzałaby, że projekt o tym numerze istnieje.
/// Członek z za niską rolą dostaje `403`: wie o projekcie, więc nie ma
/// czego ukrywać, a komunikat mówi mu, czego brakuje.
Future<ProjectRole> requireProjectRole(
  TaskboardRepository repo,
  int projectId,
  AuthUser user,
  ProjectRole minimum,
) async {
  final role = await repo.roleFor(projectId, user.userId);
  if (role == null) throw NotFound('Nie ma projektu $projectId');
  if (!role.includes(minimum)) {
    throw Forbidden('Ta operacja wymaga roli „${minimum.name}”');
  }
  return role;
}

/// Jak [requireProjectRole], dla projektu, do którego należy zadanie.
Future<void> requireTaskRole(
  TaskboardRepository repo,
  int taskId,
  AuthUser user,
  ProjectRole minimum,
) async {
  final projectId = await repo.projectOfTask(taskId);
  if (projectId == null) throw NotFound('Nie ma zadania $taskId');
  try {
    await requireProjectRole(repo, projectId, user, minimum);
  } on NotFound {
    // Cudze zadanie wygląda dokładnie jak nieistniejące.
    throw NotFound('Nie ma zadania $taskId');
  }
}
```

### `404` czy `403`?

| Sytuacja | Odpowiedź | Dlaczego |
|----------|-----------|----------|
| projekt nie istnieje | `404` | |
| projekt istnieje, ale użytkownik do niego nie należy | **`404`** | `403` potwierdziłoby, że projekt o tym numerze istnieje. Pętla po identyfikatorach dałaby atakującemu mapę cudzych projektów. |
| użytkownik należy, ale ma za niską rolę | `403` | wie o projekcie; komunikat „wymaga roli editor” pomaga zrozumieć, czego brakuje |

`requireTaskRole` idzie dalej i zamienia komunikat „Nie ma projektu 7” na „Nie ma zadania 42”. Inaczej z komunikatu o cudzym zadaniu dałoby się odczytać numer projektu.

Cała decyzja dla żądania o zadanie wygląda tak:

```mermaid
flowchart TB
    S["requireTaskRole<br/>zadanie 42, minimum editor"] --> P{"projectOfTask(42)"}
    P -->|"null"| N1["404 Nie ma zadania 42"]
    P -->|"projekt 7"| R{"roleFor(7, użytkownik)"}
    R -->|"null: nie należy"| N2["404 Nie ma zadania 42<br/>tak samo jak wyżej"]
    R -->|"viewer"| F["403 Ta operacja wymaga roli editor"]
    R -->|"editor albo owner"| OK["handler działa dalej"]
```

Hierarchia błędów dostaje `Forbidden` (`403`). `Conflict` do tej pory oznaczał tylko konflikt wersji, a teraz zgłasza też „projekt musi mieć właściciela”, więc dostaje własny tytuł. Domyślna wartość zostaje `'Konflikt wersji'`, dzięki czemu istniejące wywołania `Conflict(...)` w handlerach zadań działają bez zmian.

Plik `packages/taskboard_server/lib/src/http/errors.dart`:

```diff
+/// Wiadomo, kim jest użytkownik, ale nie wolno mu tego zrobić.
+final class Forbidden extends ApiError {
+  const Forbidden(super.detail);
+}
+
 final class NotFound extends ApiError {
   const NotFound(super.detail);
 }
 
 final class Conflict extends ApiError {
-  const Conflict(super.detail);
+  final String title;
+
+  const Conflict(super.detail, {this.title = 'Konflikt wersji'});
 }
@@ problemFor(...) @@
     Unauthorized() => (401, 'about:blank', 'Unauthorized'),
+    Forbidden() => (403, 'about:blank', 'Forbidden'),
     NotFound() => (404, 'about:blank', 'Not Found'),
-    Conflict() => (409, 'conflict', 'Konflikt wersji'),
+    Conflict(title: final conflictTitle) => (409, 'conflict', conflictTitle),
```

`Conflict(title: final conflictTitle)` to wzorzec obiektu: dopasowuje `Conflict` i od razu wyciąga z niego pole `title` do zmiennej. Typ błędu (`conflict`) zostaje ten sam, zmienia się tylko tytuł.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/errors.dart</code> (136 linii)</summary>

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

### Handlery

Każdy handler zaczyna od sprawdzenia dostępu. Jeśli sprawdzenie rzuci wyjątek, reszta handlera się nie wykona. Wymagane role dla poszczególnych endpointów:

| Endpoint | Wymagana rola |
|----------|---------------|
| `GET /projects`, `POST /projects` | zalogowany (lista: tylko własne; nowy: twórca jest właścicielem) |
| `GET /projects/{id}`, `GET .../members` | `viewer` |
| `DELETE /projects/{id}`, `POST .../members` | `owner` |
| `DELETE .../members/{userId}` | `owner`, albo każdy, kto usuwa **siebie** |
| `GET /projects/{id}/tasks`, `GET /tasks/{id}`, odczyt załączników | `viewer` |
| `POST .../tasks`, `PATCH`/`DELETE /tasks/{id}`, nowy załącznik | `editor` |

#### Projekty

Lista i tworzenie projektu nie potrzebują sprawdzania roli: lista zawiera tylko projekty użytkownika, a twórca nowego projektu zostaje jego właścicielem. `GET /projects/{id}` też obchodzi się bez `requireProjectRole`, bo `getProject` z `userId` zwraca `null` dla cudzego projektu, a to daje to samo `404` co dla nieistniejącego. `DELETE` wymaga roli `owner`.

Diff liczymy od wersji z modułu 3.3, w której `DELETE` dostał już identyfikatory usuniętych zadań i funkcję `onTaskDeleted`.

Plik `packages/taskboard_server/lib/src/routes/project_routes.dart`:

```diff
+import '../auth/access.dart';
 import '../data/repository.dart';
+import '../http/authentication.dart';
 import '../http/body.dart';
@@ … @@
   api
     ..methods('/projects', {
       'GET': (Request request) async {
-        final projects = await repo.listProjects();
+        final projects = await repo.listProjects(request.requiredUser.userId);
@@ … @@
-        final project = await repo.createProject(input);
+        final project = await repo.createProject(
+          input,
+          ownerId: request.requiredUser.userId,
+        );
@@ … @@
       'GET': (Request request, String id) async {
-        final project = await repo.getProject(int.parse(id));
+        final project = await repo.getProject(
+          int.parse(id),
+          userId: request.requiredUser.userId,
+        );
         if (project == null) throw NotFound('Nie ma projektu $id');
         return jsonResponse(project.toJson());
       },
       'DELETE': (Request request, String id) async {
-        final taskIds = await repo.deleteProject(int.parse(id));
+        final projectId = int.parse(id);
+        await requireProjectRole(
+          repo,
+          projectId,
+          request.requiredUser,
+          ProjectRole.owner,
+        );
+        final taskIds = await repo.deleteProject(projectId);
         if (taskIds == null) throw NotFound('Nie ma projektu $id');
         for (final taskId in taskIds) {
           await onTaskDeleted?.call(taskId);
         }
         return Response(204);
       },
```

#### Członkowie projektu

Na końcu pliku dochodzą dwie nowe trasy: `/projects/{id}/members` (`GET` lista, `POST` dodanie albo zmiana roli) i `/projects/{id}/members/{userId}` (`DELETE`). Najciekawszy jest `DELETE`, bo wymagana rola zależy od tego, **kogo** się usuwa:

```dart nocheck
      'DELETE': (Request request, String id, String userId) async {
        final projectId = int.parse(id);
        final user = request.requiredUser;
        final leaving = int.parse(userId) == user.userId;
        await requireProjectRole(
          repo,
          projectId,
          user,
          leaving ? ProjectRole.viewer : ProjectRole.owner,
        );
        try {
          if (!await repo.removeMember(projectId, int.parse(userId))) {
            throw NotFound('Użytkownik $userId nie należy do projektu');
          }
        } on LastOwner {
          throw const Conflict(
            'Projekt musi mieć co najmniej jednego właściciela',
            title: 'Konflikt',
          );
        }
        return Response(204);
      },
```

Odejście z projektu wymaga tylko członkostwa (`viewer`), usunięcie kogoś innego roli `owner`. Wyjątek `LastOwner` z repozytorium handler tłumaczy na `409` z tytułem „Konflikt”.

`POST` robi to samo z `LastOwner` (właściciel nie odbierze sobie roli, jeśli jest jedynym). Do tego, gdy `setMember` zwróci `null`, bo nie ma konta z podanym adresem, odpowiada `422` z błędem pola `email`, tak jak inne błędy walidacji z modułu 2.3.

#### Zadania i załączniki

W handlerach zadań było już sprawdzenie „czy projekt istnieje” (`existingProject`). Zastępuje je funkcja `project(request, id, minimum)`, która sprawdza rolę, a obok niej pojawia się `task(...)` dla tras `/tasks/{id}`:

Plik `packages/taskboard_server/lib/src/routes/task_routes.dart`:

```diff
+import '../auth/access.dart';
 import '../data/repository.dart';
+import '../http/authentication.dart';
 import '../http/body.dart';
@@ addTaskRoutes(...) @@
-  Future<int> existingProject(String id) async {
+  /// Identyfikator projektu, w którym użytkownik ma co najmniej [minimum].
+  Future<int> project(Request request, String id, ProjectRole minimum) async {
     final projectId = int.parse(id);
-    if (await repo.getProject(projectId) == null) {
-      throw NotFound('Nie ma projektu $id');
-    }
+    await requireProjectRole(repo, projectId, request.requiredUser, minimum);
     return projectId;
   }
 
+  /// Identyfikator zadania z projektu, w którym użytkownik ma [minimum].
+  Future<int> task(Request request, String id, ProjectRole minimum) async {
+    final taskId = int.parse(id);
+    await requireTaskRole(repo, taskId, request.requiredUser, minimum);
+    return taskId;
+  }
+
   api
     ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
       'GET': (Request request, String id) async {
-        final projectId = await existingProject(id);
+        final projectId = await project(request, id, ProjectRole.viewer);
@@ … @@
       'POST': (Request request, String id) async {
-        final projectId = await existingProject(id);
+        final projectId = await project(request, id, ProjectRole.editor);
@@ … @@
     ..methods('/tasks/<id|[0-9]{1,18}>', {
       'GET': (Request request, String id) async {
-        final task = await repo.getTask(int.parse(id));
-        if (task == null) throw NotFound('Nie ma zadania $id');
-        return jsonResponse(task.toJson());
+        final found = await repo.getTask(
+          await task(request, id, ProjectRole.viewer),
+        );
+        if (found == null) throw NotFound('Nie ma zadania $id');
+        return jsonResponse(found.toJson());
       },
       'PATCH': (Request request, String id) async {
+        final taskId = await task(request, id, ProjectRole.editor);
         final patch = await readBody(
@@ … @@
         try {
-          final task = await repo.updateTask(int.parse(id), patch);
-          if (task == null) throw NotFound('Nie ma zadania $id');
-          return jsonResponse(task.toJson());
+          final updated = await repo.updateTask(taskId, patch);
+          if (updated == null) throw NotFound('Nie ma zadania $id');
+          return jsonResponse(updated.toJson());
         } on VersionConflict catch (e) {
@@ … @@
       'DELETE': (Request request, String id) async {
-        final taskId = int.parse(id);
+        final taskId = await task(request, id, ProjectRole.editor);
```

Zmienne lokalne `task` w `GET` i `PATCH` zmieniły nazwy na `found` i `updated`. Gdyby zostały, zasłoniłyby funkcję `task(...)` w tym samym handlerze. W `PATCH` sprawdzenie roli stoi **przed** odczytem treści żądania: nie ma sensu walidować danych od kogoś, komu i tak odmówimy.

W załącznikach zmiana jest taka sama: `existingTask` zamienia się w `task(request, id, minimum)`. Pomocnicza funkcja `download` dostaje teraz `request`, bo bez niego nie wie, kto pobiera plik:

Plik `packages/taskboard_server/lib/src/routes/attachment_routes.dart`:

```diff
-  Future<int> existingTask(String id) async {
+  Future<int> task(Request request, String id, ProjectRole minimum) async {
     final taskId = int.parse(id);
-    if (await repo.getTask(taskId) == null) {
-      throw NotFound('Nie ma zadania $id');
-    }
+    await requireTaskRole(repo, taskId, request.requiredUser, minimum);
     return taskId;
   }
 
   Future<Response> download(
+    Request request,
     String id,
     String name, {
     bool thumbnail = false,
   }) async {
     final file = await store.open(
-      await existingTask(id),
+      await task(request, id, ProjectRole.viewer),
@@ … @@
       'GET': (Request request, String id) async {
-        final attachments = await store.list(await existingTask(id));
+        final attachments = await store.list(
+          await task(request, id, ProjectRole.viewer),
+        );
@@ … @@
       'POST': (Request request, String id) async {
-        final taskId = await existingTask(id);
+        final taskId = await task(request, id, ProjectRole.editor);
@@ … @@
-      'GET': (Request request, String id, String name) => download(id, name),
+      'GET': (Request request, String id, String name) =>
+          download(request, id, name),
@@ … @@
-          download(id, name, thumbnail: true),
+          download(request, id, name, thumbnail: true),
```

Importy są takie same jak w `task_routes.dart` (`access.dart` i `authentication.dart`).

Lokalne funkcje `project(...)` i `task(...)` zamieniają identyfikator z adresu na liczbę **i** sprawdzają uprawnienia. Handler nie ma jak dostać identyfikatora bez sprawdzenia, co jest prostą, ale skuteczną ochroną przed zapomnieniem.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/project_routes.dart</code> (137 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/project_routes.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
import '../http/body.dart';
import '../http/errors.dart';
import '../http/json.dart';
import '../http/routing.dart';

/// [onTaskDeleted] dostaje identyfikator każdego zadania usuniętego
/// razem z projektem.
void addProjectRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
}) {
  api
    ..methods('/projects', {
      'GET': (Request request) async {
        final projects = await repo.listProjects(request.requiredUser.userId);
        return jsonResponse([for (final p in projects) p.toJson()]);
      },
      'POST': (Request request) async {
        final input = await readBody(
          request,
          NewProject.fromJson,
          validate: validateNewProject,
        );
        final project = await repo.createProject(
          input,
          ownerId: request.requiredUser.userId,
        );
        return jsonResponse(
          project.toJson(),
          statusCode: 201,
          headers: {'location': '$apiPrefix/projects/${project.id}'},
        );
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>', {
      'GET': (Request request, String id) async {
        final project = await repo.getProject(
          int.parse(id),
          userId: request.requiredUser.userId,
        );
        if (project == null) throw NotFound('Nie ma projektu $id');
        return jsonResponse(project.toJson());
      },
      'DELETE': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.owner,
        );
        final taskIds = await repo.deleteProject(projectId);
        if (taskIds == null) throw NotFound('Nie ma projektu $id');
        for (final taskId in taskIds) {
          await onTaskDeleted?.call(taskId);
        }
        return Response(204);
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>/members', {
      'GET': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.viewer,
        );
        final members = await repo.listMembers(projectId);
        return jsonResponse([for (final m in members) m.toJson()]);
      },
      // Dodanie członka albo zmiana jego roli: tylko właściciel.
      'POST': (Request request, String id) async {
        final projectId = int.parse(id);
        await requireProjectRole(
          repo,
          projectId,
          request.requiredUser,
          ProjectRole.owner,
        );
        final body = await readBody(
          request,
          MemberRequest.fromJson,
          validate: (m) => [?validateEmail(m.email)],
        );
        final Member? member;
        try {
          member = await repo.setMember(projectId, body.email, body.role);
        } on LastOwner {
          throw const Conflict(
            'Projekt musi mieć co najmniej jednego właściciela',
            title: 'Konflikt',
          );
        }
        if (member == null) {
          throw ValidationFailed(const [
            FieldError('email', 'nie ma konta z tym adresem'),
          ]);
        }
        return jsonResponse(member.toJson());
      },
    })
    ..methods('/projects/<id|[0-9]{1,18}>/members/<userId|[0-9]{1,18}>', {
      // Właściciel usuwa dowolnego członka; każdy może odejść sam.
      'DELETE': (Request request, String id, String userId) async {
        final projectId = int.parse(id);
        final user = request.requiredUser;
        final leaving = int.parse(userId) == user.userId;
        await requireProjectRole(
          repo,
          projectId,
          user,
          leaving ? ProjectRole.viewer : ProjectRole.owner,
        );
        try {
          if (!await repo.removeMember(projectId, int.parse(userId))) {
            throw NotFound('Użytkownik $userId nie należy do projektu');
          }
        } on LastOwner {
          throw const Conflict(
            'Projekt musi mieć co najmniej jednego właściciela',
            title: 'Konflikt',
          );
        }
        return Response(204);
      },
    });
}
```

</details>

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/task_routes.dart</code> (126 linii)</summary>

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
void addTaskRoutes(
  Router api,
  TaskboardRepository repo, {
  Future<void> Function(int taskId)? onTaskDeleted,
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

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/routes/attachment_routes.dart</code> (127 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/attachment_routes.dart
import 'dart:async';
import 'dart:typed_data';

import 'package:mime/mime.dart';
import 'package:shelf/shelf.dart';
import 'package:shelf_multipart/shelf_multipart.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../auth/access.dart';
import '../data/repository.dart';
import '../http/authentication.dart';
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
  Future<int> task(Request request, String id, ProjectRole minimum) async {
    final taskId = int.parse(id);
    await requireTaskRole(repo, taskId, request.requiredUser, minimum);
    return taskId;
  }

  Future<Response> download(
    Request request,
    String id,
    String name, {
    bool thumbnail = false,
  }) async {
    final file = await store.open(
      await task(request, id, ProjectRole.viewer),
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
        final attachments = await store.list(
          await task(request, id, ProjectRole.viewer),
        );
        return jsonResponse([for (final a in attachments) a.toJson()]);
      },
      'POST': (Request request, String id) async {
        final taskId = await task(request, id, ProjectRole.editor);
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
      'GET': (Request request, String id, String name) =>
          download(request, id, name),
    })
    ..methods('/tasks/<id|[0-9]{1,18}>/attachments/$_name/thumbnail', {
      'GET': (Request request, String id, String name) =>
          download(request, id, name, thumbnail: true),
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

Specyfikacja OpenAPI dostaje role, członków i odpowiedzi `403`. Test zgodności z modułu 2.4 od razu wskazał brak pola `role` w schemacie `Project`. Zmiany to nowe ścieżki członków, nowe schematy i wspólna stała `_role` z listą dozwolonych wartości:

Plik `packages/taskboard_server/lib/src/openapi.dart`:

```diff
       'get': _op('Jeden projekt', ok: _ref('Project'), errors: [404]),
-      'delete': _op('Usunięcie projektu z zadaniami', errors: [404]),
+      'delete': _op(
+        'Usunięcie projektu z zadaniami (właściciel)',
+        errors: [403, 404],
+      ),
+    },
+    '$apiPrefix/projects/{id}/members': {
+      'parameters': [_idParam],
+      'get': _op('Członkowie projektu', ok: _arrayOf('Member'), errors: [404]),
+      'post': _op(
+        'Dodanie członka albo zmiana roli (właściciel)',
+        body: 'MemberRequest',
+        ok: _ref('Member'),
+        errors: [403, 404, 409, 422],
+      ),
+    },
+    '$apiPrefix/projects/{id}/members/{userId}': {
+      'parameters': [
+        _idParam,
+        {'name': 'userId', 'in': 'path', 'required': true, 'schema': _int},
+      ],
+      'delete': _op(
+        'Usunięcie członka (właściciel) albo odejście z projektu',
+        errors: [403, 404, 409],
+      ),
     },
@@ … @@
-      'Project': _object({'id': _int, 'name': _string, 'createdAt': _dateTime}),
+      'Project': _object({
+        'id': _int,
+        'name': _string,
+        'createdAt': _dateTime,
+        'role': _role,
+      }),
+      'Member': _object({'userId': _int, 'email': _string, 'role': _role}),
+      'MemberRequest': _object({'email': _string, 'role': _role}),
@@ … @@
 const _int = {'type': 'integer'};
+const _role = {
+  'type': 'string',
+  'enum': ['viewer', 'editor', 'owner'],
+};
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/openapi.dart</code> (287 linii)</summary>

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
    '$apiPrefix/auth/logout': {
      'post': _op('Wylogowanie tego urządzenia', errors: [401]),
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
    'responses': {
      if (ok != null) '200': {'description': 'OK', ...json(ok)},
      if (created != null)
        '201': {'description': 'Utworzono', ...json(_ref(created))},
      if (accepted) '202': {'description': 'Przyjęto'},
      if (ok == null && created == null && !accepted)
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

## 5. Testy

Kontrakt repozytorium dostaje dwóch użytkowników. `Fixture` to rekord z repozytorium i ich identyfikatorami, a `setUp` rozkłada go wzorcem `(repo, :ala, :olek) = create()`. Konta zakładamy prostym `INSERT` do tabeli `users`, bo repozytorium projektów nie ma metod do tworzenia użytkowników. Hasło `'!'` nie jest poprawnym skrótem, ale w tych testach nikt się nie loguje:

Plik `packages/taskboard_server/test/repository_contract_test.dart`:

```diff
+/// Implementacja repozytorium i identyfikatory dwóch użytkowników.
+typedef Fixture = (TaskboardRepository, {int ala, int olek});
+
 /// Ten sam zestaw scenariuszy dla każdej implementacji repozytorium.
 void main() {
-  final implementations = <String, TaskboardRepository Function()>{
+  final implementations = <String, Fixture Function()>{
     'SQLite': () {
       final db = openDatabase(':memory:');
       migrate(db);
       addTearDown(db.close);
-      return SqliteRepository(db, now: now);
+      for (final email in ['ala@example.com', 'olek@example.com']) {
+        db.execute(
+          "INSERT INTO users (email, password_hash, created_at) VALUES (?, '!', 'x')",
+          [email],
+        );
+      }
+      return (SqliteRepository(db, now: now), ala: 1, olek: 2);
     },
@@ … @@
-void repositoryContract(TaskboardRepository Function() create) {
+void repositoryContract(Fixture Function() create) {
   late TaskboardRepository repo;
+  late int ala, olek;
   late Project project;
 
   setUp(() async {
-    repo = create();
-    project = await repo.createProject(const NewProject(name: 'Dom'));
+    (repo, :ala, :olek) = create();
+    project = await repo.createProject(
+      const NewProject(name: 'Dom'),
+      ownerId: ala,
+    );
   });
```

Dalej w pliku istniejące testy dostają `userId: ala` albo `ownerId: ala` przy wywołaniach metod projektów, a dochodzą trzy nowe:

- **„cudzy projekt jest niewidoczny”**: dla Olka `getProject` daje `null`, lista jest pusta, a `roleFor` nie zna jego roli,
- **„członkowie: dodanie, zmiana roli, usunięcie”**: cały cykl `setMember`/`removeMember`, w tym adres pisany wielkimi literami (`OLEK@example.com`) i adres bez konta,
- **„projekt nie może zostać bez właściciela”**: usunięcie Ali i odebranie jej roli `owner` rzucają `LastOwner`, a po obu próbach Ala nadal jest właścicielką. To sprawdza, że transakcja naprawdę się wycofała.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/repository_contract_test.dart</code> (209 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/repository_contract_test.dart
import 'package:taskboard_server/src/data/database.dart';
import 'package:taskboard_server/src/data/migrations.dart';
import 'package:taskboard_server/src/data/repository.dart';
import 'package:taskboard_server/src/data/sqlite_repository.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

final clock = DateTime.utc(2026, 12, 3, 12);
DateTime now() => clock;

/// Implementacja repozytorium i identyfikatory dwóch użytkowników.
typedef Fixture = (TaskboardRepository, {int ala, int olek});

/// Ten sam zestaw scenariuszy dla każdej implementacji repozytorium.
void main() {
  final implementations = <String, Fixture Function()>{
    'SQLite': () {
      final db = openDatabase(':memory:');
      migrate(db);
      addTearDown(db.close);
      for (final email in ['ala@example.com', 'olek@example.com']) {
        db.execute(
          "INSERT INTO users (email, password_hash, created_at) VALUES (?, '!', 'x')",
          [email],
        );
      }
      return (SqliteRepository(db, now: now), ala: 1, olek: 2);
    },
  };
  implementations.forEach((name, create) {
    group(name, () => repositoryContract(create));
  });
}

void repositoryContract(Fixture Function() create) {
  late TaskboardRepository repo;
  late int ala, olek;
  late Project project;

  setUp(() async {
    (repo, :ala, :olek) = create();
    project = await repo.createProject(
      const NewProject(name: 'Dom'),
      ownerId: ala,
    );
  });

  test('projekt: utworzenie i odczyt', () async {
    expect(project.name, 'Dom');
    expect(project.createdAt, clock);
    expect(project.role, ProjectRole.owner);
    expect((await repo.getProject(project.id, userId: ala))?.name, 'Dom');
    expect(await repo.getProject(999, userId: ala), isNull);
    expect([for (final p in await repo.listProjects(ala)) p.id], [project.id]);
  });

  test('cudzy projekt jest niewidoczny', () async {
    expect(await repo.getProject(project.id, userId: olek), isNull);
    expect(await repo.listProjects(olek), isEmpty);
    expect(await repo.roleFor(project.id, olek), isNull);
  });

  test('członkowie: dodanie, zmiana roli, usunięcie', () async {
    final added = await repo.setMember(
      project.id,
      'OLEK@example.com',
      ProjectRole.viewer,
    );
    expect(added?.userId, olek);
    expect(await repo.roleFor(project.id, olek), ProjectRole.viewer);
    expect(
      (await repo.getProject(project.id, userId: olek))?.role,
      ProjectRole.viewer,
    );
    await repo.setMember(project.id, 'olek@example.com', ProjectRole.editor);
    expect(await repo.roleFor(project.id, olek), ProjectRole.editor);
    expect(
      [for (final m in await repo.listMembers(project.id)) m.email],
      ['ala@example.com', 'olek@example.com'],
    );
    expect(await repo.removeMember(project.id, olek), isTrue);
    expect(await repo.removeMember(project.id, olek), isFalse);
    expect(
      await repo.setMember(project.id, 'nikt@example.com', ProjectRole.viewer),
      isNull,
    );
  });

  test('projekt nie może zostać bez właściciela', () async {
    await expectLater(
      repo.removeMember(project.id, ala),
      throwsA(isA<LastOwner>()),
    );
    await expectLater(
      repo.setMember(project.id, 'ala@example.com', ProjectRole.editor),
      throwsA(isA<LastOwner>()),
    );
    expect(await repo.roleFor(project.id, ala), ProjectRole.owner);
  });

  test('nowe zadanie: wartości domyślne', () async {
    final task = await repo.createTask(
      project.id,
      NewTask(title: 'Mleko', due: DateTime.utc(2026, 12, 24)),
    );
    expect(task.projectId, project.id);
    expect(task.done, isFalse);
    expect(task.version, 1);
    expect(task.due, DateTime.utc(2026, 12, 24));
    expect(task.updatedAt, clock);
    expect((await repo.getTask(task.id))?.title, 'Mleko');
  });

  test('nazwy i tytuły bez białych znaków na brzegach', () async {
    final p = await repo.createProject(
      const NewProject(name: '  Praca '),
      ownerId: ala,
    );
    final t = await repo.createTask(p.id, const NewTask(title: ' Raport\n'));
    expect(p.name, 'Praca');
    expect(t.title, 'Raport');
  });

  test('lista: filtr, kursor i limit', () async {
    final ids = [
      for (var i = 0; i < 5; i++)
        (await repo.createTask(project.id, NewTask(title: 'Z$i'))).id,
    ];
    await repo.updateTask(ids[1], const TaskPatch(done: true));

    List<int> idsOf(List<Task> tasks) => [for (final t in tasks) t.id];
    expect(
      idsOf(await repo.listTasks(project.id, limit: 2)),
      ids.sublist(0, 2),
    );
    expect(
      idsOf(await repo.listTasks(project.id, afterId: ids[2], limit: 10)),
      ids.sublist(3),
    );
    expect(idsOf(await repo.listTasks(project.id, done: true, limit: 10)), [
      ids[1],
    ]);
    expect(
      (await repo.listTasks(project.id, done: false, limit: 10)).length,
      4,
    );
  });

  test('PATCH zmienia tylko podane pola i zwiększa wersję', () async {
    final task = await repo.createTask(
      project.id,
      NewTask(title: 'Mleko', due: DateTime.utc(2026, 12, 24)),
    );
    final renamed = await repo.updateTask(
      task.id,
      const TaskPatch(title: 'Ser'),
    );
    expect(renamed?.title, 'Ser');
    expect(renamed?.due, DateTime.utc(2026, 12, 24));
    expect(renamed?.version, 2);

    final cleared = await repo.updateTask(
      task.id,
      const TaskPatch(due: (value: null)),
    );
    expect(cleared?.due, isNull);
    expect(cleared?.title, 'Ser');
    expect(cleared?.version, 3);

    expect(await repo.updateTask(999, const TaskPatch(done: true)), isNull);
  });

  test('zmiana z aktualną wersją przechodzi, z nieaktualną nie', () async {
    final task = await repo.createTask(project.id, const NewTask(title: 'a'));
    final first = await repo.updateTask(
      task.id,
      const TaskPatch(title: 'b', version: 1),
    );
    expect(first?.version, 2);

    await expectLater(
      repo.updateTask(task.id, const TaskPatch(title: 'c', version: 1)),
      throwsA(
        isA<VersionConflict>().having((e) => e.current.title, 'title', 'b'),
      ),
    );
    expect((await repo.getTask(task.id))?.title, 'b'); // bez zmian
    expect(
      await repo.updateTask(999, const TaskPatch(title: 'x', version: 1)),
      isNull,
    );
  });

  test('usunięcie zadania', () async {
    final task = await repo.createTask(project.id, const NewTask(title: 'x'));
    expect(await repo.deleteTask(task.id), isTrue);
    expect(await repo.deleteTask(task.id), isFalse);
    expect(await repo.getTask(task.id), isNull);
  });

  test('usunięcie projektu zwraca usunięte zadania', () async {
    final a = await repo.createTask(project.id, const NewTask(title: 'a'));
    final b = await repo.createTask(project.id, const NewTask(title: 'b'));
    expect(await repo.deleteProject(project.id), unorderedEquals([a.id, b.id]));
    expect(await repo.getTask(a.id), isNull);
    expect(await repo.deleteProject(project.id), isNull);
  });
}
```

</details>

W `search_test.dart` projekt potrzebuje teraz właściciela, więc `setUp` wstawia użytkownika bezpośrednio do bazy (plik `packages/taskboard_server/test/search_test.dart`):

```diff
   setUp(() async {
-    repo = testRepository();
-    projectId = (await repo.createProject(const NewProject(name: 'Dom'))).id;
+    final db = testDatabase();
+    repo = testRepository(db);
+    db.execute(
+      "INSERT INTO users (email, password_hash, created_at) VALUES ('a@b.c', '!', 'x')",
+    );
+    projectId = (await repo.createProject(
+      const NewProject(name: 'Dom'),
+      ownerId: 1,
+    )).id;
     for (final title in [
```

W `openapi_test.dart` `Project` dostaje `role`, a podstawianie parametrów obejmuje `{userId}` (`RegExp(r'\{\w+\}')`).

Najważniejsze testy modułu sprawdzają API z perspektywy dwóch użytkowników. Nowy plik `authorization_test.dart` wywołuje handler bezpośrednio, bez sieci. Ala i Olek logują się pomocniczą funkcją `loginAs` z `helpers.dart`, a w `setUp` Ala zakłada projekt 1 z zadaniem 1. Dwie lokalne funkcje skracają zapis: `call` wysyła żądanie z tokenem wskazanego użytkownika, a `status` zwraca sam kod odpowiedzi. Testy idą od najsłabszej pozycji do najmocniejszej:

1. obcy (Olek spoza projektu) dostaje `404` na każdym endpoincie projektu i zadania,
2. `viewer` czyta, ale każda zmiana daje `403`, także próba nadania sobie roli `owner`,
3. `editor` zmienia zadania, ale nie usuwa projektu,
4. członek może odejść, a ostatnia właścicielka nie (`409`),
5. dodanie adresu bez konta daje `422`.

```dart nocheck
// Plik: packages/taskboard_server/test/authorization_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:test/test.dart';

import 'helpers.dart';

void main() {
  late Handler handler;
  late String ala, olek;

  /// Żądanie w imieniu użytkownika z tokenem [token].
  Future<Response> call(
    String token,
    String method,
    String path, [
    Map<String, Object?>? body,
  ]) async => handler(
    Request(
      method,
      Uri.parse('http://localhost$path'),
      headers: {
        'authorization': 'Bearer $token',
        if (body != null) 'content-type': 'application/json',
      },
      body: body == null ? null : jsonEncode(body),
    ),
  );

  setUp(() async {
    final db = testDatabase();
    final sessions = testSessions(db);
    handler = testHandler(db: db, sessions: sessions);
    ala = await loginAs(db, sessions, email: 'ala@example.com');
    olek = await loginAs(db, sessions, email: 'olek@example.com');
    // Ala: projekt 1 z zadaniem 1.
    await call(ala, 'POST', '/api/projects', {'name': 'Zakupy Ali'});
    await call(ala, 'POST', '/api/projects/1/tasks', {'title': 'Mleko'});
  });

  Future<int> status(
    String token,
    String method,
    String path, [
    Map<String, Object?>? body,
  ]) async => (await call(token, method, path, body)).statusCode;

  test('obcy: cudzy projekt wygląda jak nieistniejący', () async {
    for (final (method, path) in [
      ('GET', '/api/projects/1'),
      ('GET', '/api/projects/1/tasks'),
      ('GET', '/api/tasks/1'),
      ('DELETE', '/api/tasks/1'),
      ('GET', '/api/tasks/1/attachments'),
      ('GET', '/api/projects/1/members'),
    ]) {
      expect(await status(olek, method, path), 404, reason: '$method $path');
    }
    expect(await status(olek, 'PATCH', '/api/tasks/1', {'done': true}), 404);
    // Dokładnie tak samo jak projekt, który nie istnieje.
    final foreign = await call(olek, 'GET', '/api/projects/1');
    final missing = await call(olek, 'GET', '/api/projects/999');
    expect(
      (jsonDecode(await foreign.readAsString()) as Map)['title'],
      (jsonDecode(await missing.readAsString()) as Map)['title'],
    );
    final list = await call(olek, 'GET', '/api/projects');
    expect(jsonDecode(await list.readAsString()), isEmpty);
  });

  test('przeglądający czyta, ale nie zmienia', () async {
    await call(ala, 'POST', '/api/projects/1/members', {
      'email': 'olek@example.com',
      'role': 'viewer',
    });
    expect(await status(olek, 'GET', '/api/tasks/1'), 200);
    expect(await status(olek, 'PATCH', '/api/tasks/1', {'done': true}), 403);
    expect(
      await status(olek, 'POST', '/api/projects/1/tasks', {'title': 'x'}),
      403,
    );
    expect(await status(olek, 'DELETE', '/api/projects/1'), 403);
    expect(
      await status(olek, 'POST', '/api/projects/1/members', {
        'email': 'olek@example.com',
        'role': 'owner',
      }),
      403, // nie nada sobie uprawnień
    );
  });

  test('edytor zmienia zadania, ale nie usuwa projektu', () async {
    await call(ala, 'POST', '/api/projects/1/members', {
      'email': 'olek@example.com',
      'role': 'editor',
    });
    expect(await status(olek, 'PATCH', '/api/tasks/1', {'done': true}), 200);
    expect(await status(olek, 'DELETE', '/api/projects/1'), 403);
    final project = await call(olek, 'GET', '/api/projects/1');
    expect(
      jsonDecode(await project.readAsString()),
      containsPair('role', 'editor'),
    );
  });

  test('odejście z projektu i ochrona ostatniego właściciela', () async {
    await call(ala, 'POST', '/api/projects/1/members', {
      'email': 'olek@example.com',
      'role': 'viewer',
    });
    expect(await status(olek, 'DELETE', '/api/projects/1/members/2'), 204);
    expect(await status(olek, 'GET', '/api/projects/1'), 404);
    expect(await status(ala, 'DELETE', '/api/projects/1/members/1'), 409);
  });

  test('nieznany adres członka to 422', () async {
    expect(
      await status(ala, 'POST', '/api/projects/1/members', {
        'email': 'nikt@example.com',
        'role': 'viewer',
      }),
      422,
    );
  });
}
```

Pierwszy test zawiera **listę** endpointów, które obcy użytkownik musi widzieć jako nieistniejące. Gdy dojdzie nowy endpoint projektu czy zadania, dopisanie go do tej listy to najprostszy sposób, żeby nie powtórzyć IDOR-a. Test sprawdza też, że odpowiedź dla cudzego projektu jest **taka sama** jak dla nieistniejącego.

```
00:05 +155: All tests passed!
```

## 6. Klient i sprawdzenie

Klient dostaje metody członkostwa. Każda to jedno wywołanie `_send` i zamiana odpowiedzi na model ze wspólnego pakietu:

Plik `packages/taskboard_shared/lib/src/client/taskboard_api.dart`:

```diff
   Future<void> deleteProject(int id) =>
       _send('DELETE', '$apiPrefix/projects/$id');
+
+  Future<List<Member>> listMembers(int projectId) async => [
+    for (final m
+        in await _send('GET', '$apiPrefix/projects/$projectId/members') as List)
+      Member.fromJson(m as Map<String, Object?>),
+  ];
+
+  /// Dodaje członka albo zmienia jego rolę (wymaga roli właściciela).
+  Future<Member> setMember(int projectId, MemberRequest request) async =>
+      Member.fromJson(
+        await _send(
+          'POST',
+          '$apiPrefix/projects/$projectId/members',
+          request.toJson(),
+        ) as Map<String, Object?>,
+      );
+
+  Future<void> removeMember(int projectId, int userId) =>
+      _send('DELETE', '$apiPrefix/projects/$projectId/members/$userId');
```

### Poprawka: nieważny token a publiczne endpointy

Przy pierwszej próbie na żywo wyszedł błąd klienta z modułu 4.3. Olek miał na dysku plik sesji z poprzedniego uruchomienia, z tokenami podpisanymi innym sekretem. Klient dołączał nieważny token nawet do **rejestracji**, serwer słusznie odpowiadał `401`, a po nieudanym odświeżeniu klient nie ponawiał żądania i rejestracja się nie udawała. Teraz po nieudanym odświeżeniu klient ponawia żądanie bez tokenu. Publiczne endpointy działają, a chronione dają czytelne „Wymagane zalogowanie”.

Zmiana jest w `_sendRequest`, w obsłudze odpowiedzi `401`. Wcześniej ponowienie zależało od wyniku odświeżania (`refreshed`). Teraz żądanie jest ponawiane zawsze, a o tym, czy pójdzie z tokenem, decyduje to, co po odświeżeniu zostało w magazynie:

```diff
       final current = await tokens.read();
       // Ktoś już odświeżył tokeny, gdy to żądanie było w drodze: wystarczy
-      // ponowić je z nowym tokenem. Inaczej odświeżamy sami (raz).
-      final refreshed =
-          current != null && current.accessToken != used.accessToken ||
-          await _refreshTokens();
-      if (refreshed) response = await _sendOnce(build(), await tokens.read());
+      // je ponowić. Inaczej odświeżamy sami (jedno odświeżanie naraz).
+      if (current == null || current.accessToken == used.accessToken) {
+        await _refreshTokens();
+      }
+      // Po udanym odświeżeniu ponawiamy z nowym tokenem. Po nieudanym
+      // tokenów już nie ma: ponawiamy bez nich, bo żądanie mogło być
+      // publiczne (np. rejestracja), a odrzucił je tylko nieważny token.
+      response = await _sendOnce(build(), await tokens.read());
     }
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/src/client/taskboard_api.dart</code> (322 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/client/taskboard_api.dart
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../api.dart';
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

  /// Trwające odświeżanie, wspólne dla wszystkich żądań, które w tym
  /// samym czasie dostały `401`.
  Future<bool>? _refreshing;

  TaskboardApi(this.baseUrl, {http.Client? client, TokenStore? tokens})
    : _http = client ?? http.Client(),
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
    if (tokens != null) {
      request.headers['authorization'] = 'Bearer ${tokens.accessToken}';
    }
    return http.Response.fromStream(await _http.send(request));
  }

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

Test regresyjny na końcu `client_auth_test.dart` odtwarza tę sytuację: w magazynie leżą tokeny, których serwer nie zna, a rejestracja i tak ma się udać i zostawić magazyn pusty.

Plik `packages/taskboard_server/test/client_auth_test.dart`:

```diff
     await expectLater(api.listProjects(), throwsA(isA<ApiException>()));
     expect(await api.tokens.read(), isNull);
   });
+
+  test('nieważne tokeny w magazynie nie blokują rejestracji', () async {
+    // Np. plik sesji z poprzedniej instalacji serwera.
+    await api.tokens.write(
+      const TokenPair(
+        accessToken: 'stary',
+        refreshToken: 'stary',
+        expiresIn: 1,
+      ),
+    );
+    expect(
+      await api.register(
+        const Credentials(email: 'olek@example.com', password: 'hasło olka 12'),
+      ),
+      startsWith('Sprawdź skrzynkę'),
+    );
+    expect(await api.tokens.read(), isNull);
+  });
 }
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/test/client_auth_test.dart</code> (91 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/test/client_auth_test.dart
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

import 'client_test.dart' show clientFor;
import 'helpers.dart';

void main() {
  late TaskboardApi api;
  late List<String> paths; // ścieżki żądań, które dotarły do serwera
  var clock = DateTime.utc(2026, 12, 3, 12);

  setUp(() async {
    clock = DateTime.utc(2026, 12, 3, 12);
    final db = testDatabase();
    final server = clientFor(
      testHandler(
        db: db,
        sessions: testSessions(db, now: () => clock),
      ),
    );
    paths = [];
    api = TaskboardApi(
      Uri.parse('http://localhost'),
      client: MockClient((request) async {
        paths.add(request.url.path);
        // Kopia: sfinalizowanego żądania nie da się wysłać drugi raz.
        final copy = http.Request(request.method, request.url)
          ..headers.addAll(request.headers)
          ..bodyBytes = request.bodyBytes;
        return http.Response.fromStream(await server.send(copy));
      }),
    );
    await api.register(
      const Credentials(email: 'ala@example.com', password: 'hasło ali 123'),
    );
    await api.login(
      const LoginRequest(
        Credentials(email: 'ala@example.com', password: 'hasło ali 123'),
        device: 'test',
      ),
    );
    paths.clear();
  });

  test('po wygaśnięciu tokenu: jedno odświeżenie dla wielu żądań', () async {
    clock = clock.add(const Duration(minutes: 16));
    final results = await Future.wait([
      api.listProjects(),
      api.listProjects(),
      api.listSessions(),
    ]);
    expect(results, hasLength(3));
    expect(paths.where((p) => p == '/api/auth/refresh'), hasLength(1));
  });

  test('zakończona sesja: 401 i wyczyszczone tokeny', () async {
    await api.logoutEverywhere();
    await expectLater(
      api.listProjects(),
      throwsA(isA<ApiException>().having((e) => e.status, 'status', 401)),
    );
    expect(await api.tokens.read(), isNull);
  });

  test('wygasła sesja: odświeżenie się nie udaje, tokeny znikają', () async {
    clock = clock.add(const Duration(days: 31));
    await expectLater(api.listProjects(), throwsA(isA<ApiException>()));
    expect(await api.tokens.read(), isNull);
  });

  test('nieważne tokeny w magazynie nie blokują rejestracji', () async {
    // Np. plik sesji z poprzedniej instalacji serwera.
    await api.tokens.write(
      const TokenPair(
        accessToken: 'stary',
        refreshToken: 'stary',
        expiresIn: 1,
      ),
    );
    expect(
      await api.register(
        const Credentials(email: 'olek@example.com', password: 'hasło olka 12'),
      ),
      startsWith('Sprawdź skrzynkę'),
    );
    expect(await api.tokens.read(), isNull);
  });
}
```

</details>

### CLI

CLI dostaje polecenia `members`, `member-add` i `member-rm`, a `projects` pokazuje rolę. Rolę z linii poleceń zamienia na enum ta sama funkcja `ProjectRole.fromJson`, której używa odczyt JSON-a:

Plik `packages/taskboard_client/bin/taskboard_client.dart`:

```diff
     case ['projects']:
       for (final project in await api.listProjects()) {
-        print('${project.id}\t${project.name}');
+        print('${project.id}\t${project.name}\t(${project.role.name})');
+      }
+    case ['members', final projectId]:
+      for (final m in await api.listMembers(int.parse(projectId))) {
+        print('${m.userId}\t${m.email}\t${m.role.name}');
       }
+    case ['member-add', final projectId, final email, final role]:
+      final member = await api.setMember(
+        int.parse(projectId),
+        MemberRequest(email: email, role: ProjectRole.fromJson(role)),
+      );
+      print('${member.email} ma teraz rolę ${member.role.name}');
+    case ['member-rm', final projectId, final userId]:
+      await api.removeMember(int.parse(projectId), int.parse(userId));
+      print('Usunięto użytkownika $userId z projektu $projectId');
     case ['project-add', final name]:
```

Diff pomija tekst pomocy (`_usage`), który wymienia nowe polecenia.

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_client/bin/taskboard_client.dart</code> (268 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_client/bin/taskboard_client.dart
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';
import 'package:taskboard_client/src/file_token_store.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

const _usage = '''
Użycie: taskboard_client [--server URL] [--ca plik.crt] <polecenie>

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
  attach <zadanie> <plik>      dołącz plik (obraz albo PDF)''';

Future<void> main(List<String> arguments) async {
  final parser = ArgParser()
    ..addOption('server', defaultsTo: 'http://localhost:$defaultPort')
    ..addOption('ca', help: 'certyfikat CA, któremu ufamy (HTTPS)')
    ..addOption('done', allowed: ['true', 'false'])
    ..addOption('due')
    ..addOption('q')
    ..addOption('version')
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
  );
  try {
    exitCode = await run(api, args);
  } on ApiException catch (e) {
    stderr.writeln('Błąd API: $e');
    exitCode = 1;
  } on FormatException catch (e) {
    stderr.writeln('Niepoprawny argument: ${e.message} (${e.source})');
    exitCode = 64; // EX_USAGE
  } on HandshakeException catch (e) {
    stderr.writeln('Błąd TLS: ${(e.osError?.message ?? e.message).trim()}');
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

### Sprawdzenie

Na świeżej bazie, z dwoma plikami sesji (`TASKBOARD_SESSION`) dla Ali i Olka:

```bash
ala project-add 'Zakupy Ali'      # ala: alias na dart run taskboard_client z sesją Ali
ala task-add 1 Mleko
olek projects
olek tasks 1
```

```
Utworzono projekt 1: Zakupy Ali
1	[ ] Mleko  v1
Błąd API: 404 Not Found
Nie ma projektu 1
(id żądania: 56004f94a6007fd0134786ef6aeacd5c)
```

`olek projects` nie wypisuje nic: Olek nie ma projektów. Ala dodaje Olka jako przeglądającego:

```bash
ala member-add 1 olek@example.com viewer
ala members 1
olek projects
olek tasks 1
olek task-done 1
```

```
olek@example.com ma teraz rolę viewer
1	ala@example.com	owner
2	olek@example.com	viewer
1	Zakupy Ali	(viewer)
1	[ ] Mleko  v1
Błąd API: 403 Forbidden
Ta operacja wymaga roli „editor”
(id żądania: 3d9f7af24422fc0aef1eb74229947cfa)
```

Po awansie na edytora Olek może odhaczyć zadanie, ale nie usunie projektu, a Ala nie może odejść jako jedyna właścicielka:

```
olek@example.com ma teraz rolę editor
1	[x] Mleko  v2
Błąd API: 409 Konflikt
Projekt musi mieć co najmniej jednego właściciela
(id żądania: b75eeba300565f0b2697ea3a07fb0131)
```

```bash
curl -i -X DELETE -H "authorization: Bearer $TOKEN_OLKA" localhost:8080/api/projects/1
```

```
HTTP/1.1 403 Forbidden
content-length: 149
content-type: application/problem+json; charset=utf-8

{"type":"about:blank","title":"Forbidden","status":403,"detail":"Ta operacja wymaga roli „owner”","requestId":"ed1d2b3603cc8368e391d79b0123fcf5"}
```

## 7. Klucze API

Tokeny z modułu 4.3 służą **ludziom** z aplikacjami. Skrypt raportów uruchamiany co noc, integracja z innym systemem czy webhook potrzebują innego mechanizmu: **klucza API**. Tablica zadań go nie implementuje, ale założenia są proste i warto je znać:

- **Klucz to długi, losowy sekret** z rozpoznawalnym przedrostkiem, np. `tb_live_` + 32 losowe bajty w Base64url. Przedrostek pozwala narzędziom do skanowania repozytoriów wykryć klucz, który przypadkiem trafił do kodu.
- **W bazie tylko skrót**, jak przy tokenach z e-maili (moduł 4.2). Klucz pokazuje się użytkownikowi **raz**, przy tworzeniu.
- **Zakres:** klucz należy do użytkownika (albo projektu) i ma ograniczone uprawnienia, np. tylko odczyt jednego projektu. Zasada najmniejszych uprawnień.
- **Odwołanie i termin:** lista kluczy z datą ostatniego użycia, przycisk „odwołaj”, opcjonalnie data wygaśnięcia.
- **Przesyłanie:** w nagłówku (`Authorization: Bearer tb_live_...` albo `X-Api-Key`), nigdy w adresie, bo adresy trafiają do logów serwerów i proxy.

Dla integracji między serwerami mocniejszą alternatywą jest mTLS (moduł 4.1).

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| IDOR | każdy dostęp do zasobu sprawdza, czy użytkownik ma do niego prawo | „Zalogowany” to nie „uprawniony”. Identyfikatory w adresach są do zgadnięcia. |
| Model | tabela `project_members (project_id, user_id, role)` | Role uporządkowane: `viewer` < `editor` < `owner`. |
| Gdzie sprawdzać | `requireProjectRole` / `requireTaskRole` na początku handlera | Zapomniane sprawdzenie w jednym handlerze to dziura w całym API. |
| Obcy zasób | `404`, identyczne jak dla nieistniejącego | `403` zdradza, że zasób o tym numerze istnieje. |
| Za niska rola | `403` z informacją, jakiej roli brakuje | Członek wie o projekcie, więc nie ma czego ukrywać. |
| Lista | tylko zasoby użytkownika (`JOIN project_members`) | Filtr w SQL-u, nie w Darcie po pobraniu wszystkiego. |
| Niezmienniki | sprawdzane w tej samej transakcji co zmiana | „Co najmniej jeden właściciel” sprawdzony przed zmianą nie chroni przed równoczesną zmianą. |
| Klucze API | losowy sekret, w bazie skrót, zakres uprawnień, możliwość odwołania | Klucz to hasło: pokazujesz go raz, przy tworzeniu. |

## Podsumowanie

- Uwierzytelnianie ustala, kim jest użytkownik, a autoryzacja, co mu wolno. IDOR to brak autoryzacji przy dostępie po identyfikatorze.
- Role w projekcie (`viewer` < `editor` < `owner`) w tabeli członkostwa. Listy filtrowane w SQL-u.
- Każdy handler zaczyna od sprawdzenia roli. Identyfikator z adresu zamieniamy na liczbę tylko razem ze sprawdzeniem.
- Obcy zasób daje `404` identyczne jak nieistniejący, a za niska rola `403`.
- Niezmienniki (właściciel projektu) sprawdzamy po zmianie, w tej samej transakcji.
- Testy z dwoma użytkownikami i listą endpointów, które obcy musi widzieć jako nieistniejące.
- Klucze API: losowe, skrót w bazie, ograniczony zakres, możliwość odwołania.

---

## Ćwiczenia

### Ćwiczenie 1: Jaki status? (Przewidź wynik)

Ala jest właścicielką projektu 1 z zadaniem 1. Olek jest `viewer` w projekcie 1. Ewa nie należy do niego. Jaki status dostanie każde żądanie?

1. Ewa: `GET /api/tasks/1`
2. Ewa: `GET /api/tasks/999` (nie istnieje)
3. Olek: `GET /api/tasks/1/attachments`
4. Olek: `POST /api/projects/1/members` z `{"email": "ewa@example.com", "role": "viewer"}`
5. Olek: `DELETE /api/projects/1/members/2` (2 to identyfikator Olka)
6. Ala: `POST /api/projects/1/members` z `{"email": "ala@example.com", "role": "viewer"}`

<details><summary>Odpowiedź</summary>

1. `404` „Nie ma zadania 1”.
2. `404` „Nie ma zadania 999”: dla Ewy nie do odróżnienia od 1.
3. `200`: przeglądający czyta załączniki.
4. `403`: dodawać członków może tylko właściciel.
5. `204`: każdy może odejść z projektu sam.
6. `409` „Projekt musi mieć co najmniej jednego właściciela”: Ala odebrałaby rolę ostatniemu właścicielowi, czyli sobie.

</details>

### Ćwiczenie 2: Szybki endpoint (Znajdź błąd)

Ktoś dodał endpoint z licznikiem zadań:

```dart nocheck
..methods('/projects/<id|[0-9]{1,18}>/stats', {
  'GET': (Request request, String id) async {
    final tasks = await repo.listTasks(int.parse(id), limit: 10000);
    return jsonResponse({
      'total': tasks.length,
      'done': tasks.where((t) => t.done).length,
    });
  },
})
```

Endpoint jest w routerze chronionym, więc wymaga logowania. Co jest nie tak? Jak test z sekcji 5 mógł to wyłapać?

<details><summary>Odpowiedź</summary>

Brak sprawdzenia roli: każdy zalogowany użytkownik pozna statystyki dowolnego projektu, a pętla po identyfikatorach powie mu, które projekty istnieją (`{"total": 0}` dla nieistniejącego i inne liczby dla istniejących). Poprawka: `await project(request, id, ProjectRole.viewer)` na początku handlera. Do tego `limit: 10000` i liczenie w Darcie to zła praktyka wydajnościowa: lepiej `SELECT count(*), sum(done) ...` w repozytorium.

Test „obcy: cudzy projekt wygląda jak nieistniejący” wyłapie błąd, jeśli dopiszesz nowy endpoint do jego listy. Dlatego warto, żeby przegląd kodu każdego nowego endpointu sprawdzał też ten test.

</details>

### Ćwiczenie 3: Zaproszenia (Zadanie)

`member-add` wymaga, żeby użytkownik już miał konto. Zaprojektuj zaproszenia: właściciel zaprasza adres, który może jeszcze nie mieć konta, a zaproszony dołącza po kliknięciu linku z e-maila. Jakie tabele, endpointy i zabezpieczenia są potrzebne? Na co uważać, żeby zaproszenia nie zdradzały, kto ma konto?

<details><summary>Propozycja rozwiązania</summary>

- **Tabela `project_invitations`:** skrót tokenu (jak w module 4.2), `project_id`, zaproszony adres, rola, termin ważności, kto zaprosił.
- **`POST /api/projects/{id}/invitations`** (`owner`): zawsze `202` i e-mail z linkiem, niezależnie od tego, czy adres ma konto. Odpowiedź nie zdradza istnienia konta, tak jak przy rejestracji.
- **`POST /api/invitations/accept`** `{"token"}` (zalogowany): sprawdza token i termin, a potem dodaje **zalogowanego** użytkownika z rolą z zaproszenia. Czy jego adres musi być równy zaproszonemu? Bezpieczniej tak: inaczej przekazany dalej link daje dostęp komuś innemu. Ten wybór warto opisać w dokumentacji.
- **Jednorazowość** przez `DELETE ... RETURNING`, jak tokeny e-mail.
- **Limit:** zaproszenia to e-maile wysyłane na dowolne adresy, więc bez limitu (moduł 4.6) staną się narzędziem do spamu.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Logowanie przez zewnętrznego dostawcę (OIDC)](04-oidc.md) · **Następny moduł:** [Bezpieczeństwo w praktyce](06-bezpieczenstwo-w-praktyce.md) · [Spis treści](../README.md)
