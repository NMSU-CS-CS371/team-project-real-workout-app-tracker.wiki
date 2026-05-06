# System Overview
The software diagram is an overview of our implemented classes and code interactions thus far, becoming a foundational blueprint towards creating a workout app tracker that enables users to manage exercise libraries, build and edit workout routines, track completed workouts via a calendar, and receive recovery suggestions. The system follows a layered architecture that is separated into:
- **Presentation Layer (User Interface)**
- **Service Layer (Logic)**
- **Model Layer (Objects)**

## Presentation Layer
This section contains all of the JavaFX Controllers and entry points.

**Classes:**
- Main
- MainController
- RoutineEditorController
- Workout Controller
- ProfileController

**Relationships & Highlights:**
- Main is the application entry point (start() method)
- MainController acts as the coordinator
- RoutineEditorController handles routine editing logic
- Controllers depend on the service classes and do not directly interact with Models

## Service Layer
The core logic ties the system together.

**Classes:**
- ExerciseService
- RoutineService
- CalendarService
- ProfileService
- DataStorage<T>
- LocalDateTimeAdapter
- WorkoutService

**Relationships & Highlights:**
- Each service maintains an in-memory collection and uses DataStorage<T> for persistence
- DataStorage is a generic abstraction for JSON read/write
- LocalDateTimeAdapter supports serialization of date and time objects
- Services use DataStorage
- DataStorage<T> is used across all services
- Services are stateless where possible, relies on the model layer for data representation

## Model Layer
Core data structures of the application

**Classes:**
- Exercise
- ExerciseType
- ExerciseInstance
- Routine
- Workout
- CalendarEvent
- RecoverySuggestion
- Profile / User

**Relationships & Highlights:**
- Models are plain data objects
- Routine contains Exercise
- Workout contains ExerciseInstance
- CalendarEvent contains Workout
- ExerciseInstance references Exercise
- RecoverySuggestion is stateless, pending implementation

# Key Relationships
- Controller calls service methods
- Each service delegates persistence to DataStorage<T>
- Services manipulate model objects
- Composition Relationships include Routine -> Exercise, Workout -> ExerciseInstance, and CalendarEvent -> Workout.

[Final UML Software Design](https://github.com/user-attachments/assets/3568eefa-b6f1-42b6-8fff-bb5611346064)
