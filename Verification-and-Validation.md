# Verification (Did we build the product right?)
We used JUnit 6 to verify core domain and service classes. In the model layer, the classes Routine, Workout, Exercise, RecoverySuggestion, and ExerciseInstance were tested. For the service layer, DataStorage was tested to verify that the program correctly saves and loads data to JSON file. Test classes are located under the main repository in the "com.workoutapptests" package and are run via Apache Ant. The goal is to ensure that each class behaves as specified (correct constructor, getters/setters, persistence, date filtering, operations, and validation logic).

**Sample test code:**

`@Test`

`public void testAddEvent() {`

    cs = new CalendarService(PROFILE);
    CalendarEvent e = new CalendarEvent(LocalDateTime.now(), new Workout(), "Test");
    cs.addEvent(e);
    assertEquals(1, cs.getEvents().size());
`}`

### Test Classes
- **RoutineTest** - Verifies that routines correctly manage list of ``Exercise`` objects
- **WorkoutTest** - Verifies that workouts correctly manage ''ExerciseInstance'' objects and can go based on routine
- **ExerciseInstanceTest** - Verifies ''ExerciseInstance'' validation logic on cardio/strength exercises, error handling, and manages sets, etc.
- **RecoverySuggestionTest** - Verifies classification of workouts based on large, small, and mixed muscle groups, and cardio, and returns correct recovery suggestion strings.
- **DataStorageTest** - Verifies JSON persistence, saving/loading, and empty file behavior.
- **CalendarServiceTest** - Verifies adding and removing events, and date/time filtering

### Negative/Edge-Case Testing
We also tested invalid inputs, operations, and edge cases across the models, ensuring it throws exceptions as needed. On ``ExerciseInstance``, we tested sets on cardio and strength vs cardio constructors with invalid inputs. Also, we tested negative reps/weight as invalid inputs. Furthermore, on ``DataStorage`` and ``RecoverySuggestion`` we tested empty workouts and files.

### Test Execution
Figure 1: Ant output from JUnit tests showing that all 30 JUnit tests ran successfully with no failures.
<img width="1035" height="306" alt="2026-04-27 JUnit Verification" src="https://github.com/user-attachments/assets/740be2dc-3b34-4132-872b-fc41b5d4ffea" />

# Validation (Did we build the right product?)

For validation, we used a user-story-driven approach. We considered the elaboration and constraints of each user story and compared our implementation against them. For each user story, we ensured our implementation included everything in the elaboration while meeting the provided constraints. Each user story also has a detailed acceptance test, which we used to run manual testing sessions to compare actual and expected behavior, fixing differences as they arose.

### User Story #1: Build/Save Routines
This is implemented through a `Routine` model, service, and Routine Editor view in the user interface. To perform the acceptance test, we created routines with different types of exercises and performed manual functionality testing. This included testing, creating new routines, editing existing ones (adding or removing exercises), and renaming. Other routines remain unchanged when editing one. Lastly, persistence is demonstrated by closing and reopening the app, and saved routine data is loaded correctly, so the acceptance criteria are met. Routines serve as reusable templates for workouts and are selected when you start a workout.

### User Story #2: Routine Analysis and Recovery Suggestions
This is implemented using a `RecoverySuggestion` model and displayed on the UI's home view. To validate, we logged several high-volume workouts across two exercise types. On the UI, it displays total recent muscle group volume, a graphical representation, and percentage by type from workouts over the last 7 days. Overuse advisories are displayed if any muscle group is worked out more than 2 times in the past few days, but do not stop the user from exercising these groups if they wish. This meets the acceptance test criteria.

### User Story #3: Workout Data Export (Future Work)
We were planning to implement a data export feature that could generate a pdf report of a user's workout history. This feature was partially implemented and could generate a pdf report containing workout sessions. These reports met the criteria of dynamically scaling, legibility and are locally generated. However, this feature was removed and delayed. However, a progress report can be exported as a PNG file, showing a graph of maximum or average weight for an excercise. Future work can include detailed analytics, records, and report customization.

### User Story #4: Create Multiple User Profiles
Our product uses a profile-based system that stores multiple users' workout data and operates independently. The data storage service stores each profile's data files separately, and all services and UI display load/save data based on the current profile, meeting the independence criteria. To perform acceptance tests, we created 5 profiles, built routines, and logged workouts in 2 of them. We confirmed that doing so updates data in the correct profile, and switching profiles doesn't affect other profiles' data.

### User Story #5: Track Rest Periods
During development, the team determined that the original rest period-tracking feature was unnecessary and no longer aligned with project priorities. It has been removed and replaced with a dedicated cardio exercise timer that counts down when a user starts cardio exercises, and is optional. This alternative helps users maintain their planned cardio exercise timing. The existing acceptance criteria for rest periods are no longer applicable, and the story is now considered validated by the successful integration and operation of the new cardio timer. 

### User Story #6: Review Workout History
Workout history can be accessed via a dedicated UI page that displays all completed workout sessions in chronological order. Each workout displays its date and time, along with a list of exercises, sets, and reps. Detailed workout data can be accessed by clicking on a specific workout session. Our implementation met most of the acceptance criteria, including chronological sorting and detailed workout data. However, filtering by exercise or muscle group has not been implemented due to higher priorities.
