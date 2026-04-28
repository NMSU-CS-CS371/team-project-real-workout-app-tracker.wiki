# Verification (Did we build product right?)
We used JUnit 6 to verify core domain and service classes. In the model layer the classes Routine, Workout, Exercise, RecoverySuggestion, and ExerciseInstance were tested. For the service layer, DataStorage was tested to verify the program correctly saves and loads data to JSON file. Test classes are located under the main repository in a package "com.workoutapptests" and are run via Apache Ant. The goal is to ensure that each class behaves as specified (correct constructor, getters/setters, persistence, date filtering, operations and validation logic).

**Sample test code:**

``@Test``
''public void testAddEvent() {       cs = new CalendarService(PROFILE);
        CalendarEvent e = new CalendarEvent(LocalDateTime.now(), new Workout(), "Test");
        cs.addEvent(e);

        assertEquals(1, cs.getEvents().size());
    }
``

### Test Classes
- **RoutineTest** - Verifies that routines correctly manage list of ``Exercise`` objects
- **Test** - 
- **Test** - 
- **Test** - 
- **Test** - 
- **Test** - 

# Validation (Did we build right product?)

# Page Requirements

Explain how you performed verification and validation activities. Mostly this will involve explaining your testing activities. Recall that verification is the idea of internal function working as intended (“Did we build the product right?"), while validation is the idea of whether the product actually meets the customer’s needs (“Did we build the right product?").

It would be great to refer to using JUnit on some parts of your product; if you do, explain what parts, and be sure your JUnit tests are part of your project repository (not the wiki repository). You can embed screenshots in this page if you want, of JUnit tests running.

It would also be great to show some JaCoCo code coverage analysis results; this is actually easier than JUnit because you don’t need to actually create any tests. If you do this, you can commit your final JaCoCo html report into your project repository, and you can embed screenshots into this p

(Project Wiki Requirements)