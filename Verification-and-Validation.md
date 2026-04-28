# Verification (Did we build product right?)
We used JUnit 6 to verify core domain and service classes. In the model layer the classes Routine, Workout, Exercise, RecoverySuggestion, and ExerciseInstance were tested. For the service layer, DataStorage was tested to verify the program correctly saves and loads data to JSON file. Test classes are located under the main repository in a package "com.workoutapptests" and are run via Apache Ant. The goal is to ensure that each class behaves as specified (correct constructor, getters/setters, persistence, date filtering, operations and validation logic).

**Sample test code:**

`@Test`

`public void testAddEvent() {`

    `cs = new CalendarService(PROFILE);`
    `CalendarEvent e = new CalendarEvent(LocalDateTime.now(), new Workout(), "Test");`
    `cs.addEvent(e);`
    `assertEquals(1, cs.getEvents().size());`
`}`

### Test Classes
- **RoutineTest** - Verifies that routines correctly manage list of ``Exercise`` objects
- **WorkoutTest** - Verifies that workouts correctly manage ''ExerciseInstance'' objects and can go based on routine
- **ExerciseInstanceTest** - Verifies ''ExerciseInstance'' validation logic on cardio/strength exercises, error handling, and manages sets, etc.
- **RecoverySuggestionTest** - Verifies classification of workouts based on large, small and mixed muscle groups, and cardio and returns correct recovery suggestion strings.
- **DataStorageTest** - Verifies JSON persistance, saving/loading and empty file behavior.
- **CalendarServiceTest** - Verifies adding and removing events, and date/time filtering

### Negative/Edge-Case Testing
We also tested invalid inputs, operations, and edge cases across the models, ensuring it throws exceptions as needed. On ``ExerciseInstance``, we tested sets on cardio and strength vs cardio constructors with invalid inputs. Also, we tested negative reps/weight as invalid inputs. Furthermore, on ``DataStorage`` and ``RecoverySuggestion`` we tested empty workouts and files.

### Test Execution
Figure 1: Ant output from JUnit tests showing that all 30 JUnit tests ran successfully with no failures.
<img width="1035" height="306" alt="2026-04-27 JUnit Verification" src="https://github.com/user-attachments/assets/740be2dc-3b34-4132-872b-fc41b5d4ffea" />

### Code Coverage (JaCoCo)

Future report explanation to add 

# Validation (Did we build right product?)

# Page Requirements

Explain how you performed verification and validation activities. Mostly this will involve explaining your testing activities. Recall that verification is the idea of internal function working as intended (“Did we build the product right?"), while validation is the idea of whether the product actually meets the customer’s needs (“Did we build the right product?").

It would be great to refer to using JUnit on some parts of your product; if you do, explain what parts, and be sure your JUnit tests are part of your project repository (not the wiki repository). You can embed screenshots in this page if you want, of JUnit tests running.

It would also be great to show some JaCoCo code coverage analysis results; this is actually easier than JUnit because you don’t need to actually create any tests. If you do this, you can commit your final JaCoCo html report into your project repository, and you can embed screenshots into this p

(Project Wiki Requirements)