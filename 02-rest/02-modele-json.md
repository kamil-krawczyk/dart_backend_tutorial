---
id: "2.2"
title: "Modele i JSON we wspólnym pakiecie"
difficulty: "intermediate"
section: "02-rest"
prerequisites:
  - "Projektowanie REST API"
  - "dart:convert — JSON i kodowania (samouczek Darta, 10.5)"
  - "Rekordy i dopasowywanie wzorców (samouczek Darta, 7.1)"
---

# 2.2 Modele i JSON we wspólnym pakiecie

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Projektowanie REST API](01-projektowanie-rest.md), z pierwszego samouczka: [dart:convert](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/10-standard-library/05-dart-convert.md), [Rekordy i wzorce](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/07-records-patterns/01-records-patterns.md)
- **Cele nauki:**
  1. Pisać modele danych API we wspólnym pakiecie, używane przez serwer i aplikację
  2. Odczytywać JSON wzorcami map tak, żeby każdy błąd danych kończył się `FormatException`, a nie `TypeError`
  3. Wiedzieć, kiedy wybrać ręczny JSON, a kiedy `json_serializable`
  4. Przesyłać daty bez niejednoznaczności stref czasowych
  5. Odróżniać w `PATCH` „pole pominięte” od „pole ustawione na `null`”
  6. Uruchomić pierwsze prawdziwe endpointy tablicy zadań z repozytorium w pamięci

---

## 1. Modele we wspólnym pakiecie

Kontrakt API z modułu 2.1 istnieje na razie tylko w tabeli. Żeby go zaimplementować, potrzebujemy dwóch rzeczy. Po pierwsze, **typów** w Darcie, które opisują projekt i zadanie, oraz kodu zamieniającego je na JSON i z powrotem. Po drugie, **serwera**, który przyjmie żądanie, odczyta JSON, zapisze dane i odeśle wynik.

Pierwsza część jest trudniejsza, niż wygląda. JSON z sieci może mieć dowolny kształt: brakujące pola, złe typy, daty bez strefy czasowej. Model musi każdy taki przypadek zamienić w jeden przewidywalny wyjątek, `FormatException`, na który serwer będzie mógł odpowiedzieć błędem klienta (zrobi to moduł 2.3). Dlatego większość modułu dotyczy odczytu danych, a serwer dostaje na koniec proste endpointy na tych modelach.

Model to klasa opisująca dane przesyłane przez API: `Project`, `Task`, a także dane wejściowe `NewTask` i `TaskPatch`. Trafiają do `taskboard_shared`, więc serwer i aplikacja Flutter używają **tej samej** definicji (moduł 0.3).

Zasady, których się trzymamy:

- **`final class`**: model nie jest do dziedziczenia. Klasa `final` blokuje też implementowanie go poza pakietem, więc nikt nie podsunie „podrobionego” `Task` (moduł 5.5 pierwszego samouczka).
- **Pola `final`, konstruktor `const`**: model jest niezmienny. Zmiana zadania to nowy obiekt, co przy przekazywaniu danych między warstwami serwera i do UI eliminuje całą klasę błędów („kto zmienił mi ten obiekt?”).
- **Osobne klasy na wejście i wyjście.** `Task` ma `id`, `version` i `updatedAt`, które nadaje serwer. Klient tworzący zadanie wysyła `NewTask`, w którym tych pól nie ma, więc nie może ich podrobić.

### Co zbudujemy

1. **Modele we wspólnym pakiecie** (sekcje 2–6): `Project`, `Task`, dane wejściowe `NewProject`, `NewTask`, `TaskPatch` i generyczna strona `Page<T>`, z odczytem JSON-a wzorcami, datami w UTC i rozróżnieniem „brak pola” od `null`.
2. **Repozytorium** (sekcja 7): interfejs `TaskboardRepository` i jego implementacja w pamięci.
3. **Endpointy** (sekcja 7): trasy projektów i zadań z kontraktu z modułu 2.1, podłączone do `buildHandler`.
4. **Testy** modeli i całego API oraz sprawdzenie przez `curl`.

> **Jak czytać kod.** Pliki znane z wcześniejszych modułów pokazujemy jako diff: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełna treść pliku po zmianach jest pod diffem, w rozwijanym bloku.

## 2. Odczyt JSON-a wzorcami

`jsonDecode` zwraca `Object?`: mapę, listę, napis, liczbę, `bool` albo `null`, a w środku dowolne zagnieżdżenia. Odczyt modelu to sprawdzenie, czy ta struktura ma dokładnie oczekiwany kształt. Najczytelniej robi się to **wzorcem mapy** w wyrażeniu `switch`.

Pierwszy model to projekt. Plik zawiera dwie klasy: `Project`, czyli projekt tak, jak go zwraca serwer, i `NewProject`, czyli to, co klient wysyła przy tworzeniu. Każda ma fabrykę `fromJson` i metodę `toJson`. Funkcje do dat (`dateFromJson`, `dateToJson`) pochodzą z pliku `json.dart`, który pokażemy w sekcji 4:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/project.dart
import 'json.dart';

/// Projekt: nazwana grupa zadań.
final class Project {
  final int id;
  final String name;
  final DateTime createdAt;

  const Project({
    required this.id,
    required this.name,
    required this.createdAt,
  });

  factory Project.fromJson(Map<String, Object?> json) => switch (json) {
    {'id': int id, 'name': String name, 'createdAt': Object createdAt} =>
      Project(id: id, name: name, createdAt: dateFromJson(createdAt)),
    _ => throw FormatException('Niepoprawny projekt', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'name': name,
    'createdAt': dateToJson(createdAt),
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
```

Wzorzec `{'id': int id, 'name': String name, ...}` pasuje tylko wtedy, gdy mapa ma te klucze **i** wartości mają te typy. Wtedy od razu wiąże zmienne `id` i `name`, już z właściwymi typami. Każdy inny kształt danych trafia do gałęzi `_` i kończy się `FormatException`. Dodatkowe, nieznane klucze są ignorowane, co pozwala serwerowi dodawać nowe pola bez psucia starszych klientów (moduł 6.1).

Dlaczego nie prościej, rzutowaniami?

```dart
void main() {
  final json = <String, Object?>{'title': 'Kupić mleko', 'done': 'nie'};

  try {
    final done = json['done'] as bool;
    print(done);
  } on FormatException {
    print('FormatException');
  } catch (e) {
    print('${e.runtimeType}: $e');
  }

  print(switch (json) {
    {'done': bool done} => 'done=$done',
    _ => 'niepoprawne dane',
  });
}
// Oczekiwane wyjście:
// _TypeError: type 'String' is not a subtype of type 'bool' in type cast
// niepoprawne dane
```

`json['done'] as bool` dla napisu rzuca `TypeError`, który jest **`Error`**, a nie `Exception`. Zgodnie z [modułem 4.1 pierwszego samouczka](https://github.com/kamil-krawczyk/dart_programming_tutorial/blob/main/04-errors/01-exceptions.md) `Error` oznacza błąd programisty i nie powinien być łapany. Tymczasem zły typ pola w żądaniu to błąd **klienta**, normalna sytuacja dla serwera, na którą trzeba odpowiedzieć `422`. Wzorzec zamienia ją w zwykłą gałąź `switch`, a gałąź `_` rzuca `FormatException`, czyli wyjątek przeznaczony właśnie do zgłaszania złych danych wejściowych.

Zadanie ma więcej pól i pole opcjonalne `due`. W pliku `task.dart` są trzy klasy:

- **`Task`**: zadanie zwracane przez serwer, odczytywane tym samym wzorcem mapy co projekt,
- **`NewTask`**: dane nowego zadania, czyli tytuł i opcjonalny termin,
- **`TaskPatch`**: częściowa zmiana zadania dla `PATCH`. Jej pole `due` ma nietypowy typ rekordu, który wyjaśnia sekcja 5.

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/task.dart
import 'json.dart';

/// Zadanie w projekcie.
final class Task {
  final int id;
  final int projectId;
  final String title;
  final bool done;
  final DateTime? due;
  final int version;
  final DateTime updatedAt;

  const Task({
    required this.id,
    required this.projectId,
    required this.title,
    required this.done,
    required this.due,
    required this.version,
    required this.updatedAt,
  });

  factory Task.fromJson(Map<String, Object?> json) => switch (json) {
    {
      'id': int id,
      'projectId': int projectId,
      'title': String title,
      'done': bool done,
      'due': final Object? due,
      'version': int version,
      'updatedAt': Object updatedAt,
    } =>
      Task(
        id: id,
        projectId: projectId,
        title: title,
        done: done,
        due: nullableDateFromJson(due),
        version: version,
        updatedAt: dateFromJson(updatedAt),
      ),
    _ => throw FormatException('Niepoprawne zadanie', json),
  };

  Map<String, Object?> toJson() => {
    'id': id,
    'projectId': projectId,
    'title': title,
    'done': done,
    'due': due == null ? null : dateToJson(due!),
    'version': version,
    'updatedAt': dateToJson(updatedAt),
  };
}

/// Dane nowego zadania, wysyłane przez klienta.
final class NewTask {
  final String title;
  final DateTime? due;

  const NewTask({required this.title, this.due});

  factory NewTask.fromJson(Map<String, Object?> json) => switch (json) {
    {'title': String title} => NewTask(
      title: title,
      due: nullableDateFromJson(json['due']),
    ),
    _ => throw FormatException('Oczekiwano {"title": "..."}', json),
  };

  Map<String, Object?> toJson() => {
    'title': title,
    if (due != null) 'due': dateToJson(due!),
  };
}

/// Częściowa zmiana zadania (`PATCH`). Pole `null` oznacza „bez zmian”.
///
/// Termin jest wyjątkiem, bo `null` to też poprawna nowa wartość („usuń
/// termin”). Dlatego [due] jest rekordem: `null` = bez zmian,
/// `(value: null)` = usuń termin, `(value: data)` = ustaw termin.
final class TaskPatch {
  final String? title;
  final bool? done;
  final ({DateTime? value})? due;

  const TaskPatch({this.title, this.done, this.due});

  bool get isEmpty => title == null && done == null && due == null;

  factory TaskPatch.fromJson(Map<String, Object?> json) => TaskPatch(
    title: switch (json['title']) {
      null => null,
      String title => title,
      final other => throw FormatException('title musi być napisem', other),
    },
    done: switch (json['done']) {
      null => null,
      bool done => done,
      final other => throw FormatException('done musi być true/false', other),
    },
    due: json.containsKey('due')
        ? (value: nullableDateFromJson(json['due']))
        : null,
  );

  Map<String, Object?> toJson() => {
    if (title != null) 'title': title,
    if (done != null) 'done': done,
    if (due case (:final value))
      'due': value == null ? null : dateToJson(value),
  };
}
```

Zapis `'due': final Object? due` we wzorcu wymaga, żeby klucz `due` **istniał**, ale przyjmuje dowolną wartość, także `null`. Odpowiedź serwera zawsze zawiera `due`, więc brak klucza oznacza uszkodzone dane. Wartość sprawdza dopiero `nullableDateFromJson`.

## 3. Ręcznie czy `json_serializable`?

Alternatywą dla ręcznego kodu jest generator:

```dart nocheck
import 'package:json_annotation/json_annotation.dart';

part 'task.g.dart';

@JsonSerializable()
class Task {
  final int id;
  final String title;
  final DateTime? due;
  ...
  factory Task.fromJson(Map<String, dynamic> json) => _$TaskFromJson(json);
  Map<String, dynamic> toJson() => _$TaskToJson(this);
}
```

Po `dart run build_runner build` w pliku `task.g.dart` pojawia się kod zamieniający mapę na obiekt i z powrotem.

| | Ręcznie (wzorce) | `json_serializable` |
|-|------------------|---------------------|
| Ilość kodu | więcej, rośnie z liczbą modeli | mało, generator pisze resztę |
| Błąd danych | `FormatException` z twoim komunikatem | `TypeError` lub `CheckedFromJsonException`, zależnie od opcji |
| Daty, `null` kontra brak pola | pełna kontrola | wymaga konwerterów i opcji (`includeIfNull`, `JsonKey`) |
| Narzędzia | brak | `build_runner` w każdym projekcie, który zmienia modele, także w aplikacji |
| Czytelność | widzisz cały format w jednym miejscu | format rozproszony między adnotacje i opcje |

Tablica zadań ma kilka modeli i precyzyjne wymagania (UTC, `null` kontra brak pola), więc piszemy JSON ręcznie. Przy dziesiątkach modeli generator zaczyna się opłacać. Wtedy włącz `checked: true`, żeby błędy danych były wyjątkami, a nie `TypeError`.

## 4. Daty

Data w JSON-ie to napis, a napis bez strefy czasowej jest niejednoznaczny:

```dart
void main() {
  final lokalna = DateTime(2026, 12, 24, 18); // czas lokalny tego komputera
  final utc = DateTime.utc(2026, 12, 24, 18);

  print(lokalna.toIso8601String());
  print(utc.toIso8601String());
  print(lokalna.toUtc().toIso8601String());

  final odczytana = DateTime.parse('2026-12-24T18:00:00');
  print('isUtc: ${odczytana.isUtc}');
  print(odczytana == lokalna);
}
// Oczekiwane wyjście:
// 2026-12-24T18:00:00.000
// 2026-12-24T18:00:00.000Z
// 2026-12-24T17:00:00.000Z
// isUtc: false
// true
```

(Wynik pochodzi z komputera w strefie Europe/Warsaw. U ciebie trzecia linia może być inna.)

`toIso8601String()` daty lokalnej nie dodaje strefy. Taki napis wysłany z telefonu w Warszawie i odczytany na serwerze w innej strefie zmienia moment w czasie o różnicę stref. `DateTime.parse` napisu bez `Z` daje datę **lokalną** komputera, który parsuje. Dlatego obowiązuje prosta zasada:

- **Wysyłaj zawsze UTC z `Z`** (`date.toUtc().toIso8601String()`).
- **Odrzucaj daty bez strefy**: lepiej zwrócić błąd, niż po cichu przesunąć termin o godzinę.
- Na czas lokalny zamieniaj dopiero w UI aplikacji (`date.toLocal()`).

Te zasady realizują trzy funkcje w `json.dart`, których używają modele: `dateToJson` zawsze zapisuje UTC, `dateFromJson` przyjmuje tylko napis, z którego `DateTime.tryParse` odczyta datę w UTC (czyli napis z `Z` albo z przesunięciem strefy, np. `+01:00`), a `nullableDateFromJson` dopuszcza dodatkowo `null` dla pól opcjonalnych:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/json.dart
/// Data w JSON-ie: zawsze UTC, ISO 8601, z `Z` na końcu.
String dateToJson(DateTime date) => date.toUtc().toIso8601String();

/// Odczytuje datę z JSON-a. Odrzuca daty bez strefy czasowej, bo nie
/// wiadomo, czy to czas lokalny klienta, czy serwera.
DateTime dateFromJson(Object? value) {
  if (value case String text) {
    final date = DateTime.tryParse(text);
    if (date != null && date.isUtc) return date;
  }
  throw FormatException('Oczekiwano daty ISO 8601 w UTC', value);
}

/// Jak [dateFromJson], ale dopuszcza `null`.
DateTime? nullableDateFromJson(Object? value) =>
    value == null ? null : dateFromJson(value);
```

**Pułapka:** `DateTime` porównuje się przez `==` jako moment w czasie **i** strefę. `DateTime.utc(2026, 12, 24, 17) == DateTime(2026, 12, 24, 18)` zwraca `false` nawet wtedy, gdy oba oznaczają tę samą chwilę. Do porównywania chwil służy `isAtSameMomentAs`.

## 5. `PATCH`: brak pola a `null`

`PATCH /api/tasks/42` zmienia tylko wysłane pola. `{"done": true}` znaczy „oznacz jako zrobione, termin zostaw”. `{"due": null}` znaczy „usuń termin”. Po `jsonDecode` oba przypadki wyglądają tak samo, jeśli patrzeć tylko na wartość:

```dart
import 'dart:convert';

void main() {
  for (final body in ['{"done": true}', '{"due": null}']) {
    final json = jsonDecode(body) as Map<String, Object?>;
    print(
      '$body -> json["due"] = ${json['due']}, '
      'containsKey: ${json.containsKey('due')}',
    );
  }
}
// Oczekiwane wyjście:
// {"done": true} -> json["due"] = null, containsKey: false
// {"due": null} -> json["due"] = null, containsKey: true
```

Różnicę widać tylko przez `containsKey`. W modelu trzeba ją jakoś przechować. `TaskPatch` używa do tego rekordu: pole `due` ma typ `({DateTime? value})?`, czyli:

| Wartość `due` | Znaczenie |
|---------------|-----------|
| `null` | pola nie było, termin bez zmian |
| `(value: null)` | usuń termin |
| `(value: DateTime(...))` | ustaw termin |

Ten rekord siedzi w `TaskPatch` w pliku `task.dart` powyżej. `toJson` odtwarza różnicę: pomija `due` dla `null`, a dla `(value: null)` wypisuje `"due": null`. Pola `title` i `done` nie mogą być „ustawione na `null`”, bo zadanie zawsze ma tytuł i stan, więc wystarcza im zwykłe `String?` i `bool?`.

## 6. Strony i eksport

Stronicowana lista (moduł 2.1) dostaje generyczny model:

```dart nocheck
// Plik: packages/taskboard_shared/lib/src/models/page.dart
/// Jedna strona listy. [nextCursor] równe `null` oznacza ostatnią stronę.
final class Page<T> {
  final List<T> items;
  final String? nextCursor;

  const Page({required this.items, this.nextCursor});

  factory Page.fromJson(
    Map<String, Object?> json,
    T Function(Map<String, Object?>) itemFromJson,
  ) => switch (json) {
    {'items': List<Object?> items, 'nextCursor': final String? next} => Page(
      items: [
        for (final item in items) itemFromJson(item as Map<String, Object?>),
      ],
      nextCursor: next,
    ),
    _ => throw FormatException('Niepoprawna strona', json),
  };

  Map<String, Object?> toJson(Map<String, Object?> Function(T) itemToJson) => {
    'items': [for (final item in items) itemToJson(item)],
    'nextCursor': nextCursor,
  };
}
```

`Page.fromJson` przyjmuje funkcję odczytującą pojedynczy element, więc ta sama klasa obsłuży strony zadań, projektów czy komentarzy: `Page.fromJson(json, Task.fromJson)`.

Nowe pliki trzeba jeszcze wyeksportować z biblioteki pakietu, żeby serwer i klienci widzieli je pod jednym importem `package:taskboard_shared/taskboard_shared.dart`.

Plik `packages/taskboard_shared/lib/taskboard_shared.dart`:

```diff
 export 'src/api.dart';
+export 'src/models/json.dart' show dateFromJson, dateToJson;
+export 'src/models/page.dart';
+export 'src/models/project.dart';
+export 'src/models/task.dart';
```

Z `json.dart` eksportujemy tylko `dateToJson` i `dateFromJson`, przydatne klientom. `nullableDateFromJson` zostaje wewnętrzną sprawą modeli.


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_shared/lib/taskboard_shared.dart</code> (12 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_shared/lib/taskboard_shared.dart
/// Kod wspólny serwera i klientów tablicy zadań.
///
/// Ten pakiet nie może importować `dart:io` ani Fluttera — musi się
/// kompilować wszędzie: na serwerze, w CLI, w aplikacji mobilnej i w webie.
library;

export 'src/api.dart';
export 'src/models/json.dart' show dateFromJson, dateToJson;
export 'src/models/page.dart';
export 'src/models/project.dart';
export 'src/models/task.dart';
```

</details>

### Testy modeli

Testy sprawdzają to, co w modelach najłatwiej zepsuć: zgodność `toJson` z `fromJson`, `FormatException` przy brakującym polu i złym typie, odrzucanie dat bez strefy, trzy stany `due` w `TaskPatch` oraz odczyt strony:

```dart nocheck
// Plik: packages/taskboard_shared/test/models_test.dart
import 'dart:convert';

import 'package:taskboard_shared/taskboard_shared.dart';
import 'package:test/test.dart';

void main() {
  final task = Task(
    id: 42,
    projectId: 7,
    title: 'Kupić mleko',
    done: false,
    due: DateTime.utc(2026, 12, 24, 18),
    version: 1,
    updatedAt: DateTime.utc(2026, 12, 3, 16, 30),
  );

  test('Task: toJson i fromJson są odwrotne', () {
    final json = jsonDecode(jsonEncode(task.toJson())) as Map<String, Object?>;
    expect(json['due'], '2026-12-24T18:00:00.000Z');
    expect(Task.fromJson(json).toJson(), task.toJson());
  });

  test('Task: brak wymaganego pola to FormatException', () {
    final json = task.toJson()..remove('title');
    expect(() => Task.fromJson(json), throwsFormatException);
  });

  test('Task: zły typ pola to FormatException', () {
    final json = task.toJson()..['done'] = 'nie';
    expect(() => Task.fromJson(json), throwsFormatException);
  });

  test('data bez strefy czasowej jest odrzucana', () {
    expect(() => dateFromJson('2026-12-24T18:00:00'), throwsFormatException);
    expect(
      dateFromJson('2026-12-24T18:00:00Z'),
      DateTime.utc(2026, 12, 24, 18),
    );
  });

  group('TaskPatch', () {
    test('brak pola due = bez zmian', () {
      expect(TaskPatch.fromJson({'done': true}).due, isNull);
    });

    test('due: null = usuń termin', () {
      final patch = TaskPatch.fromJson({'due': null});
      expect(patch.due, isNotNull);
      expect(patch.due!.value, isNull);
    });

    test('toJson zachowuje różnicę', () {
      expect(const TaskPatch(done: true).toJson(), {'done': true});
      expect(const TaskPatch(due: (value: null)).toJson(), {'due': null});
    });

    test('zły typ to FormatException', () {
      expect(() => TaskPatch.fromJson({'done': 'tak'}), throwsFormatException);
    });
  });

  test('Page: odczyt z JSON-a', () {
    final page = Page.fromJson({
      'items': [task.toJson()],
      'nextCursor': null,
    }, Task.fromJson);
    expect(page.items.single.title, 'Kupić mleko');
    expect(page.nextCursor, isNull);
  });
}
```

Pierwszy test sprawdza, że `toJson` i `fromJson` są wzajemnie odwrotne, i robi to przez prawdziwe `jsonEncode`/`jsonDecode`, a nie tylko na mapach w pamięci. Wychwyci to np. datę, która po drodze straciła `Z`.

```bash
dart test packages/taskboard_shared
```

```
00:00 +10: All tests passed!
```

---

## 7. Serwer: repozytorium i endpointy

Modele są gotowe, czas na serwer. Żądanie przechodzi w nim przez trzy warstwy:

```mermaid
flowchart LR
    R["żądanie HTTP"] --> H["handler trasy<br/>project_routes, task_routes"]
    H -->|"model z fromJson"| I["TaskboardRepository<br/>interfejs"]
    I --> M["InMemoryRepository<br/>od sekcji 3: SQLite"]
    H -->|"toJson, jsonResponse"| O["odpowiedź JSON"]
```

Handler zamienia JSON na model, woła repozytorium i zamienia wynik z powrotem na JSON. Handlery nie powinny wiedzieć, **gdzie** leżą dane. Rozmawiają z interfejsem repozytorium, który ma po jednej metodzie na każdą operację z kontraktu API:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/repository.dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Dostęp do danych tablicy zadań. Handlery znają tylko ten interfejs,
/// więc magazyn danych (pamięć, SQLite) można podmienić bez ich zmiany.
abstract interface class TaskboardRepository {
  Future<List<Project>> listProjects();
  Future<Project?> getProject(int id);
  Future<Project> createProject(NewProject input);

  /// Zwraca `false`, gdy projektu nie było.
  Future<bool> deleteProject(int id);

  /// Zadania projektu o id większym niż [afterId], rosnąco po id.
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    int? afterId,
    required int limit,
  });
  Future<Task?> getTask(int id);
  Future<Task> createTask(int projectId, NewTask input);

  /// Zwraca `null`, gdy zadania nie ma.
  Future<Task?> updateTask(int id, TaskPatch patch);
  Future<bool> deleteTask(int id);
}
```

Metody zwracają `Future`, choć implementacja w pamięci i SQLite z sekcji 3 mogłyby działać synchronicznie. Interfejs asynchroniczny pozwoli w module 3.5 przenieść bazę do osobnego isolate'u bez zmiany handlerów.

Implementacja w pamięci wystarczy do czasu, gdy pojawi się baza. Projekty i zadania trzyma w dwóch mapach według id, a identyfikatory nadaje z liczników. Dwie rzeczy warto zauważyć przed lekturą:

- `listTasks` filtruje po projekcie, `done` i kursorze (`afterId`), a potem bierze `limit` elementów. Mapa w Darcie zachowuje kolejność wstawiania, więc zadania wychodzą rosnąco po id, tak jak obiecuje interfejs.
- `updateTask` buduje nowy obiekt `Task`, bo model jest niezmienny. Dla `due` rozkłada rekord z `TaskPatch` wzorcem: `null` zostawia stary termin, `(:final value)` ustawia nowy, także `null`.

```dart nocheck
// Plik: packages/taskboard_server/lib/src/data/in_memory_repository.dart
import 'package:taskboard_shared/taskboard_shared.dart';

import 'repository.dart';

/// Repozytorium w pamięci: dane giną po restarcie. Wystarczy do czasu,
/// gdy w sekcji 3 pojawi się SQLite.
class InMemoryRepository implements TaskboardRepository {
  final DateTime Function() _now;
  final _projects = <int, Project>{};
  final _tasks = <int, Task>{};
  var _nextProjectId = 1;
  var _nextTaskId = 1;

  InMemoryRepository({DateTime Function()? now})
    : _now = now ?? (() => DateTime.now().toUtc());

  @override
  Future<List<Project>> listProjects() async => _projects.values.toList();

  @override
  Future<Project?> getProject(int id) async => _projects[id];

  @override
  Future<Project> createProject(NewProject input) async {
    final project = Project(
      id: _nextProjectId++,
      name: input.name,
      createdAt: _now(),
    );
    return _projects[project.id] = project;
  }

  @override
  Future<bool> deleteProject(int id) async {
    _tasks.removeWhere((_, task) => task.projectId == id);
    return _projects.remove(id) != null;
  }

  @override
  Future<List<Task>> listTasks(
    int projectId, {
    bool? done,
    int? afterId,
    required int limit,
  }) async => _tasks.values
      .where((t) => t.projectId == projectId)
      .where((t) => done == null || t.done == done)
      .where((t) => afterId == null || t.id > afterId)
      .take(limit)
      .toList();

  @override
  Future<Task?> getTask(int id) async => _tasks[id];

  @override
  Future<Task> createTask(int projectId, NewTask input) async {
    final task = Task(
      id: _nextTaskId++,
      projectId: projectId,
      title: input.title,
      done: false,
      due: input.due,
      version: 1,
      updatedAt: _now(),
    );
    return _tasks[task.id] = task;
  }

  @override
  Future<Task?> updateTask(int id, TaskPatch patch) async {
    final old = _tasks[id];
    if (old == null) return null;
    return _tasks[id] = Task(
      id: old.id,
      projectId: old.projectId,
      title: patch.title ?? old.title,
      done: patch.done ?? old.done,
      due: switch (patch.due) {
        null => old.due,
        (:final value) => value,
      },
      version: old.version + 1,
      updatedAt: _now(),
    );
  }

  @override
  Future<bool> deleteTask(int id) async => _tasks.remove(id) != null;
}
```

Zegar jest parametrem (`now`), więc w testach można podać stałą datę. Każda zmiana zadania zwiększa `version`. Na razie tylko liczymy wersje, a w module 3.4 zaczniemy ich używać.

Do zgłaszania błędów przydadzą się dwie funkcje w `json.dart`, dopisane pod istniejącym `jsonResponse`. To tymczasowy format: moduł 2.3 zastąpi go standardowym.

Plik `packages/taskboard_server/lib/src/http/json.dart`:

```diff
     headers: {...headers, 'content-type': jsonContentType},
   );
 }
+
+/// `404` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
+Response notFound(String message) =>
+    jsonResponse({'error': message}, statusCode: 404);
+
+/// `400` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
+Response badRequest(String message) =>
+    jsonResponse({'error': message}, statusCode: 400);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/http/json.dart</code> (27 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/http/json.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';

const jsonContentType = 'application/json; charset=utf-8';

/// Odpowiedź z treścią JSON i jawnie ustawionym `content-type`.
Response jsonResponse(
  Object? body, {
  int statusCode = 200,
  Map<String, String> headers = const {},
}) {
  return Response(
    statusCode,
    body: jsonEncode(body),
    headers: {...headers, 'content-type': jsonContentType},
  );
}

/// `404` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
Response notFound(String message) =>
    jsonResponse({'error': message}, statusCode: 404);

/// `400` z opisem w JSON-ie. Format błędów ujednolica moduł 2.3.
Response badRequest(String message) =>
    jsonResponse({'error': message}, statusCode: 400);
```

</details>

Trasy dzielimy na dwa pliki według zasobów. Każdy eksportuje jedną funkcję, która dopisuje trasy do routera API i dostaje repozytorium jako parametr.

Endpointy projektów to cztery handlery: lista i tworzenie pod `/projects`, odczyt i usuwanie pod `/projects/<id>`. `POST` odpowiada `201` z nagłówkiem `location`, a brak projektu kończy się `404`, zgodnie z modułem 2.1:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/project_routes.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/json.dart';
import '../http/routing.dart';

void addProjectRoutes(Router api, TaskboardRepository repo) {
  api
    ..methods('/projects', {
      'GET': (Request request) async {
        final projects = await repo.listProjects();
        return jsonResponse([for (final p in projects) p.toJson()]);
      },
      'POST': (Request request) async {
        final json = jsonDecode(await request.readAsString());
        final project = await repo.createProject(
          NewProject.fromJson(json as Map<String, Object?>),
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
        final project = await repo.getProject(int.parse(id));
        return project == null
            ? notFound('Nie ma projektu $id')
            : jsonResponse(project.toJson());
      },
      'DELETE': (Request request, String id) async {
        final deleted = await repo.deleteProject(int.parse(id));
        return deleted ? Response(204) : notFound('Nie ma projektu $id');
      },
    });
}
```

Zadania mają podobny układ, z dwiema różnicami. Lista pod `/projects/<id>/tasks` jest stronicowana i filtrowana, więc korzysta z funkcji z `pagination.dart` (moduł 2.1). Zmiana zadania to `PATCH`, który odczytuje `TaskPatch`. Oba handlery pod `/projects/<id>/tasks` najpierw sprawdzają, czy projekt istnieje:

```dart nocheck
// Plik: packages/taskboard_server/lib/src/routes/task_routes.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import '../data/repository.dart';
import '../http/json.dart';
import '../http/pagination.dart';
import '../http/routing.dart';

void addTaskRoutes(Router api, TaskboardRepository repo) {
  api
    ..methods('/projects/<id|[0-9]{1,18}>/tasks', {
      'GET': (Request request, String id) async {
        final projectId = int.parse(id);
        if (await repo.getProject(projectId) == null) {
          return notFound('Nie ma projektu $id');
        }
        final query = request.url.queryParameters;
        final bool? done;
        switch (query['done']) {
          case null:
            done = null;
          case 'true':
            done = true;
          case 'false':
            done = false;
          case final other:
            return badRequest('done musi być true albo false, jest: $other');
        }
        final cursor = query['cursor'];
        final afterId = decodeCursor(cursor);
        if (cursor != null && afterId == null) {
          return badRequest('Niepoprawny kursor');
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
        final projectId = int.parse(id);
        if (await repo.getProject(projectId) == null) {
          return notFound('Nie ma projektu $id');
        }
        final json = jsonDecode(await request.readAsString());
        final task = await repo.createTask(
          projectId,
          NewTask.fromJson(json as Map<String, Object?>),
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
        final task = await repo.getTask(int.parse(id));
        return task == null
            ? notFound('Nie ma zadania $id')
            : jsonResponse(task.toJson());
      },
      'PATCH': (Request request, String id) async {
        final json = jsonDecode(await request.readAsString());
        final task = await repo.updateTask(
          int.parse(id),
          TaskPatch.fromJson(json as Map<String, Object?>),
        );
        return task == null
            ? notFound('Nie ma zadania $id')
            : jsonResponse(task.toJson());
      },
      'DELETE': (Request request, String id) async {
        final deleted = await repo.deleteTask(int.parse(id));
        return deleted ? Response(204) : notFound('Nie ma zadania $id');
      },
    });
}
```

Lista zadań pobiera z repozytorium o **jeden element więcej**, niż wynosi `limit`. Jeśli przyszedł, istnieje następna strona i kursor wskazuje ostatni element bieżącej. To tańsze niż osobne zapytanie „czy jest coś dalej”. Nieznana wartość `done` i niepoprawny kursor dają `400`, zgodnie z zasadą z modułu 2.1.

Parametr `done` jest parsowany instrukcją `switch`, a nie wyrażeniem: z wnętrza wyrażenia `switch` nie można wykonać `return`, a tu nieznana wartość ma od razu zakończyć handler odpowiedzią `400`.

`buildHandler` dostaje repozytorium jako wymagany parametr i przekazuje je funkcjom dodającym trasy. Przy okazji `_apiNotFound` używa nowej funkcji `notFound` zamiast składać odpowiedź `404` ręcznie. Treść odpowiedzi się nie zmienia.

Plik `packages/taskboard_server/lib/src/app.dart`:

```diff
+import 'data/repository.dart';
 import 'http/etag.dart';
 import 'http/json.dart';
 import 'http/middleware.dart';
 import 'http/routing.dart';
+import 'routes/project_routes.dart';
+import 'routes/task_routes.dart';
@@ buildHandler(...) @@
-Handler buildHandler({String? publicDir}) {
+Handler buildHandler({
+  required TaskboardRepository repository,
+  String? publicDir,
+}) {
   final api = Router(notFoundHandler: _apiNotFound)
     ..methods('/info', {'GET': _info});
+  addProjectRoutes(api, repository);
+  addTaskRoutes(api, repository);
@@ _apiNotFound(...) @@
-Response _apiNotFound(Request request) {
-  return jsonResponse({
-    'error': 'Nie ma takiego zasobu API: ${request.requestedUri.path}',
-  }, statusCode: 404);
-}
+Response _apiNotFound(Request request) =>
+    notFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/src/app.dart</code> (59 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/src/app.dart
import 'package:shelf/shelf.dart';
import 'package:shelf_router/shelf_router.dart';
import 'package:shelf_static/shelf_static.dart';
import 'package:taskboard_shared/taskboard_shared.dart';

import 'data/repository.dart';
import 'http/etag.dart';
import 'http/json.dart';
import 'http/middleware.dart';
import 'http/routing.dart';
import 'routes/project_routes.dart';
import 'routes/task_routes.dart';

/// Buduje kompletny handler aplikacji: routing + middleware.
///
/// Gdy podano [publicDir], pliki z tego katalogu są serwowane pod `/`.
Handler buildHandler({
  required TaskboardRepository repository,
  String? publicDir,
}) {
  final api = Router(notFoundHandler: _apiNotFound)
    ..methods('/info', {'GET': _info});
  addProjectRoutes(api, repository);
  addTaskRoutes(api, repository);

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

Response _apiNotFound(Request request) =>
    notFound('Nie ma takiego zasobu API: ${request.requestedUri.path}');
```

</details>

Biblioteka serwera eksportuje repozytoria, bo `bin/server.dart`, `tool/dev.dart` i testy tworzą `InMemoryRepository` same.

Plik `packages/taskboard_server/lib/taskboard_server.dart`:

```diff
 export 'src/config.dart';
+export 'src/data/in_memory_repository.dart';
+export 'src/data/repository.dart';
 export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/lib/taskboard_server.dart</code> (8 linii)</summary>

```dart nocheck
// Plik: packages/taskboard_server/lib/taskboard_server.dart
library;

export 'src/app.dart';
export 'src/config.dart';
export 'src/data/in_memory_repository.dart';
export 'src/data/repository.dart';
export 'src/http/middleware.dart' show RequestIdAccess, requestIdHeader;
```

</details>

`main` i tryb deweloperski tworzą repozytorium w pamięci i przekazują je do `buildHandler`.

Plik `packages/taskboard_server/bin/server.dart`:

```diff
-  final handler = buildHandler(publicDir: config.publicDir);
+  final handler = buildHandler(
+    repository: InMemoryRepository(),
+    publicDir: config.publicDir,
+  );
   final server = await shelf_io.serve(handler, config.host, config.port);
```

<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/bin/server.dart</code> (30 linii)</summary>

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
    publicDir: config.publicDir,
  );
  final server = await shelf_io.serve(handler, config.host, config.port);
  print('Serwer nasłuchuje na http://${server.address.host}:${server.port}');
}
```

</details>

Plik `packages/taskboard_server/tool/dev.dart`:

```diff
   final config = ServerConfig.fromEnvironment(Platform.environment);
-  Handler build() => buildHandler(publicDir: config.publicDir);
+  // Repozytorium tworzymy raz: hot reload nie kasuje danych.
+  final repository = InMemoryRepository();
+  Handler build() =>
+      buildHandler(repository: repository, publicDir: config.publicDir);
```

W trybie deweloperskim repozytorium powstaje **raz**, poza funkcją `build`. Hot reload przebudowuje handler, ale dane zostają. Gdyby repozytorium powstawało w `build`, każdy zapis pliku kasowałby wszystkie zadania.


<details><summary>Pełny plik po zmianach: <code>packages/taskboard_server/tool/dev.dart</code> (30 linii)</summary>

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
  Handler build() =>
      buildHandler(repository: repository, publicDir: config.publicDir);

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

Istniejące testy routingu wywołują teraz `buildHandler(repository: InMemoryRepository())`. Nowe testy API sprawdzają pełne scenariusze: cykl życia projektu i zadania (z `PATCH`, który usuwa termin), stronicowanie z filtrem, `400` dla złych parametrów listy i `404` dla nieistniejącego projektu. Każdy test dostaje świeże repozytorium w `setUp`, więc testy nie widzą nawzajem swoich danych:

```dart nocheck
// Plik: packages/taskboard_server/test/api_test.dart
import 'dart:convert';

import 'package:shelf/shelf.dart';
import 'package:taskboard_server/taskboard_server.dart';
import 'package:test/test.dart';

void main() {
  late Handler handler;

  setUp(() => handler = buildHandler(repository: InMemoryRepository()));

  Future<(int, Object?, Map<String, String>)> call(
    String method,
    String path, [
    Object? body,
  ]) async {
    final response = await handler(
      Request(
        method,
        Uri.parse('http://localhost$path'),
        body: body == null ? null : jsonEncode(body),
      ),
    );
    final text = await response.readAsString();
    return (
      response.statusCode,
      text.isEmpty ? null : jsonDecode(text),
      response.headers,
    );
  }

  test('projekt: utworzenie, odczyt, usunięcie', () async {
    final (status, body, headers) = await call('POST', '/api/projects', {
      'name': 'Dom',
    });
    expect(status, 201);
    expect(headers['location'], '/api/projects/1');
    expect(body, containsPair('name', 'Dom'));

    expect((await call('GET', '/api/projects/1')).$1, 200);
    expect((await call('DELETE', '/api/projects/1')).$1, 204);
    expect((await call('GET', '/api/projects/1')).$1, 404);
  });

  test('zadanie: utworzenie, PATCH, usunięcie', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    final (status, created, headers) = await call(
      'POST',
      '/api/projects/1/tasks',
      {'title': 'Kupić mleko', 'due': '2026-12-24T18:00:00Z'},
    );
    expect(status, 201);
    expect(headers['location'], '/api/tasks/1');
    expect(created, containsPair('version', 1));

    final (_, patched, _) = await call('PATCH', '/api/tasks/1', {
      'done': true,
      'due': null,
    });
    expect(patched, containsPair('done', true));
    expect(patched, containsPair('due', null));
    expect(patched, containsPair('title', 'Kupić mleko'));
    expect(patched, containsPair('version', 2));

    expect((await call('DELETE', '/api/tasks/1')).$1, 204);
    expect((await call('DELETE', '/api/tasks/1')).$1, 404);
  });

  test('lista zadań: filtr done i stronicowanie kursorem', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    for (var i = 1; i <= 5; i++) {
      await call('POST', '/api/projects/1/tasks', {'title': 'Zadanie $i'});
    }
    await call('PATCH', '/api/tasks/2', {'done': true});

    final (_, page1, _) = await call('GET', '/api/projects/1/tasks?limit=2');
    page1 as Map<String, Object?>;
    expect([for (final t in page1['items'] as List) (t as Map)['id']], [1, 2]);

    final cursor = page1['nextCursor'];
    final (_, page2, _) = await call(
      'GET',
      '/api/projects/1/tasks?limit=2&done=false&cursor=$cursor',
    );
    page2 as Map<String, Object?>;
    expect([for (final t in page2['items'] as List) (t as Map)['id']], [3, 4]);
    expect(page2['nextCursor'], isNotNull);
  });

  test('błędne parametry listy to 400', () async {
    await call('POST', '/api/projects', {'name': 'Dom'});
    expect((await call('GET', '/api/projects/1/tasks?done=tak')).$1, 400);
    expect((await call('GET', '/api/projects/1/tasks?cursor=xyz')).$1, 400);
  });

  test('zadania nieistniejącego projektu to 404', () async {
    expect((await call('GET', '/api/projects/9/tasks')).$1, 404);
    expect(
      (await call('POST', '/api/projects/9/tasks', {'title': 'x'})).$1,
      404,
    );
  });
}
```

Funkcja pomocnicza `call` zwraca rekord `(status, treść, nagłówki)`, który test rozkłada wzorcem: `final (status, body, headers) = await call(...)`.

```bash
dart test packages/taskboard_shared packages/taskboard_server
```

```
00:00 +38: All tests passed!
```

### Sprawdzenie przez sieć

Pomijam stałe nagłówki z poprzednich modułów:

```bash
curl -i --json '{"name": "Dom"}' localhost:8080/api/projects
```

```
HTTP/1.1 201 Created
location: /api/projects/1
content-length: 63
content-type: application/json; charset=utf-8

{"id":1,"name":"Dom","createdAt":"2026-12-03T16:37:28.888412Z"}
```

```bash
curl -i --json '{"title": "Kupić mleko", "due": "2026-12-24T18:00:00Z"}' localhost:8080/api/projects/1/tasks
```

```
HTTP/1.1 201 Created
location: /api/tasks/1
content-length: 145
content-type: application/json; charset=utf-8

{"id":1,"projectId":1,"title":"Kupić mleko","done":false,"due":"2026-12-24T18:00:00.000Z","version":1,"updatedAt":"2026-12-03T16:37:28.899402Z"}
```

```bash
curl --json '{"title": "Wynieść śmieci"}' localhost:8080/api/projects/1/tasks
curl -X PATCH --json '{"done": true, "due": null}' localhost:8080/api/tasks/1
```

```
{"id":2,...}
{"id":1,"projectId":1,"title":"Kupić mleko","done":true,"due":null,"version":2,"updatedAt":"2026-12-03T16:37:28.914992Z"}
```

`--json` ustawia metodę `POST`, a `-X PATCH` ją nadpisuje, zachowując nagłówki JSON.

```bash
curl 'localhost:8080/api/projects/1/tasks?limit=1'
curl 'localhost:8080/api/projects/1/tasks?done=false'
curl 'localhost:8080/api/projects/1/tasks?done=tak'
```

```
{"items":[{"id":1,"projectId":1,"title":"Kupić mleko","done":true,"due":null,"version":2,"updatedAt":"2026-12-03T16:37:28.914992Z"}],"nextCursor":"aWQ6MQ"}
{"items":[{"id":2,"projectId":1,"title":"Wynieść śmieci","done":false,"due":null,"version":1,"updatedAt":"2026-12-03T16:37:28.907800Z"}],"nextCursor":null}
{"error":"done musi być true albo false, jest: tak"}
```

### Czego jeszcze brakuje

Wyślij zepsuty JSON:

```bash
curl -i --json '{"title": "Bez cudzysłowu}' localhost:8080/api/projects/1/tasks
```

```
HTTP/1.1 500 Internal Server Error
content-length: 21
content-type: text/plain

Internal Server Error
```

Tak samo kończą się `{"title": 42}` i data bez strefy (`"due": "2026-12-24T18:00:00"`). Wszystkie trzy to błędy **klienta**, a serwer odpowiada, jakby to on zawiódł. Klient nie dostaje informacji, co poprawić, a monitoring zapisze błąd serwera. Brakuje też walidacji treści: pusty tytuł czy tytuł na milion znaków zostanie przyjęty. Obie rzeczy naprawia moduł 2.3.

---

## Ściągawka

| Zagadnienie | W Dart | Na co uważać |
|-------------|--------|--------------|
| Model | `final class Task` z polami `final` i konstruktorem `const` | Niezmienność: zmiana to nowy obiekt. |
| Odczyt JSON | `switch (json) { {'id': int id, ...} => Task(...), _ => throw FormatException(...) }` | Rzutowania `json['x'] as bool` rzucają `TypeError`, którego nie należy łapać. |
| Zapis JSON | `Map<String, Object?> toJson()` | `jsonEncode` wywołuje `toJson()` sam, także w zagnieżdżonych obiektach. |
| Generacja kodu | `json_serializable` + `build_runner` | Szybciej przy wielu modelach, ale błędy danych to wyjątki generatora. |
| Daty | UTC, ISO 8601 z `Z`: `date.toUtc().toIso8601String()` | `DateTime.parse` bez `Z` zwraca czas **lokalny** komputera, który parsuje. |
| `PATCH` | `json.containsKey('due')` odróżnia brak pola od `null` | `json['due']` daje `null` w obu przypadkach. |
| Repozytorium | interfejs + implementacja w pamięci | Handlery znają tylko interfejs; SQLite w sekcji 3 podmieni implementację. |

---

## Podsumowanie

- Modele API leżą we wspólnym pakiecie jako niezmienne klasy `final`. Dane wejściowe (`NewTask`, `TaskPatch`) mają osobne klasy bez pól nadawanych przez serwer.
- JSON odczytuje się wzorcami map w `switch`. Zły kształt danych to `FormatException`, a nie `TypeError` z rzutowania.
- Ręczny JSON daje pełną kontrolę nad formatem. `json_serializable` opłaca się przy wielu modelach, z opcją `checked: true`.
- Daty przesyła się w UTC z `Z`, a daty bez strefy odrzuca.
- W `PATCH` brak pola i `null` znaczą co innego. Rozróżnia je `containsKey`, a w modelu rekord `({T? value})?`.
- Handlery rozmawiają z interfejsem repozytorium. Implementacja w pamięci wystarczy do sekcji 3.

---

## Ćwiczenia

Programy z ćwiczeń 1 i 3 korzystają z pakietu `taskboard_shared`. Zapisz je w `packages/taskboard_shared/example/` i uruchom z katalogu głównego, np. `dart run packages/taskboard_shared/example/zadanie.dart`.

### Ćwiczenie 1: Co zmienia `PATCH`? (Przewidź wynik)

```dart
import 'package:taskboard_shared/taskboard_shared.dart';

void main() {
  final bodies = <Map<String, Object?>>[
    {'done': true},
    {'due': null},
    {'title': null, 'done': false},
    {},
  ];
  for (final json in bodies) {
    final patch = TaskPatch.fromJson(json);
    print('$json -> ${patch.toJson()} pusty: ${patch.isEmpty}');
  }
}
```

<details><summary>Odpowiedź</summary>

```
{done: true} -> {done: true} pusty: false
{due: null} -> {due: null} pusty: false
{title: null, done: false} -> {done: false} pusty: false
{} -> {} pusty: true
```

- `{'done': true}` zmienia tylko `done`.
- `{'due': null}` usuwa termin: `toJson` zachowuje `"due": null`, bo klucz był w danych wejściowych.
- `{'title': null, 'done': false}`: `title: null` w `TaskPatch.fromJson` znaczy „bez zmian” (tytułu nie da się usunąć), więc znika z wyniku.
- `{}` to pusta zmiana. Serwer mógłby na nią odpowiedzieć `422` („nic do zmiany”). Do tego przyda się getter `isEmpty` w module 2.3.

</details>

### Ćwiczenie 2: Rzutowanie (Znajdź błąd)

Ktoś napisał model „szybciej”, rzutowaniami:

```dart nocheck
factory Task.fromJson(Map<String, dynamic> json) => Task(
  id: json['id'] as int,
  projectId: json['projectId'] as int,
  title: json['title'] as String,
  done: json['done'] as bool,
  due: json['due'] == null ? null : DateTime.parse(json['due'] as String),
  version: json['version'] as int,
  updatedAt: DateTime.parse(json['updatedAt'] as String),
);
```

Handler łapie błędy danych przez `on FormatException catch (e)` i odpowiada `422`. Jakie dane od klienta i tak skończą się odpowiedzią `500`? Jaki inny problem ma ten kod?

<details><summary>Odpowiedź</summary>

Każdy brakujący klucz albo zły typ, np. `"done": "nie"` czy brak `title`, kończy się `TypeError` z rzutowania (`type 'Null' is not a subtype of type 'String'`). To nie jest `FormatException`, więc przelatuje przez `catch` i daje `500`. `DateTime.parse` rzuca `FormatException` tylko dla napisu w złym formacie.

Drugi problem: `DateTime.parse` przyjmie datę bez strefy czasowej i zinterpretuje ją jako czas **lokalny serwera** (sekcja 4). Termin przesunie się o różnicę stref między klientem a serwerem i nikt nie dostanie błędu.

Wersja ze wzorcem i `dateFromJson` z tego modułu rozwiązuje oba problemy.

</details>

### Ćwiczenie 3: Najmniejsza zmiana (Zadanie)

Aplikacja offline (moduł 6.2) trzyma lokalną kopię zadania. Gdy użytkownik je edytuje, aplikacja powinna wysłać `PATCH` tylko ze zmienionymi polami, bo mniejsza zmiana to mniejsze ryzyko nadpisania cudzej edycji. Napisz `TaskPatch diff(Task before, Task after)` i sprawdź ją dla zmiany `done`, zmiany tytułu, usunięcia terminu i braku zmian.

<details><summary>Rozwiązanie</summary>

```dart
import 'package:taskboard_shared/taskboard_shared.dart';

/// Najmniejsza zmiana, która zamienia [before] w [after].
TaskPatch diff(Task before, Task after) => TaskPatch(
  title: after.title != before.title ? after.title : null,
  done: after.done != before.done ? after.done : null,
  due: after.due != before.due ? (value: after.due) : null,
);

void main() {
  final before = Task(
    id: 1,
    projectId: 1,
    title: 'Kupić mleko',
    done: false,
    due: DateTime.utc(2026, 12, 24),
    version: 3,
    updatedAt: DateTime.utc(2026, 12, 3),
  );
  Task edit({String? title, bool? done, DateTime? due}) => Task(
    id: before.id,
    projectId: before.projectId,
    title: title ?? before.title,
    done: done ?? before.done,
    due: due,
    version: before.version,
    updatedAt: before.updatedAt,
  );

  print(diff(before, edit(done: true, due: before.due)).toJson());
  print(
    diff(before, edit(title: 'Kupić mleko i chleb', due: before.due)).toJson(),
  );
  print(diff(before, edit(due: null)).toJson());
  print(diff(before, edit(due: before.due)).toJson());
}
// Oczekiwane wyjście:
// {done: true}
// {title: Kupić mleko i chleb}
// {due: null}
// {}
```

Usunięcie terminu daje `(value: null)`, czyli w JSON-ie `"due": null`, a brak zmian daje pustą zmianę. Porównanie dat przez `!=` działa tu poprawnie, bo obie daty pochodzą z modelu (zawsze UTC). Gdyby jedna mogła być lokalna, trzeba by użyć `isAtSameMomentAs` (sekcja 4).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Projektowanie REST API](01-projektowanie-rest.md) · **Następny moduł:** [Walidacja i obsługa błędów](03-walidacja-bledy.md) · [Spis treści](../README.md)
