# Sprint Documentation
## Sprint 1 "The Foundation"
**Dates:** 25 February to 4 March 2026

**Goals:** For Sprint 1, the purpose is to implement foundational components of the workout tracking app to create and store routines, exercises, and logging workouts/profiles.
- *Exercise Definition*: Implement the Exercise class to define an exercise for the menu
- *Routine Structure*: Implement WorkoutRoutine and RoutineEntry classes to represent workout routines and exercises in that routine.
- *Data Persistence*: Implement basic save/load functionality for exercises, routines, logs, and profiles using JSON files.
- *Exercise Logging*: Start structure for exercise logging, including date/time tracking
- *Profile Setup*: Create a simple Profile class for users
- *Unit Tests*: Write JUnit tests for each class to validate object creation, getters/setters, and file input/output.

**Scrum Master:** Mason

**Technical Lead:** Austin

**Sprint Velocity:** 8 Issues Completed - Attempted implementing user story 1, which was originally 21. Partially built routine builder/saving. 

**Team Performance:**
- **Mason (40%):** Contributed wiki documentation and set up pages, one idea for exercise/routine classes.
- **Roderick (30%):** Contributed user stories, persistence, rudimentary exercise logging, and calendar implementation.
- **Austin (30%):** Produced simplified demo code for Sprint 1 and refined foundational coding functions.

**Reflection:**
Throughout the sprint, our planning was poor, and the team lacked a clear idea of the exact classes, features, and infrastructure for implementation. The initial implementation was confusing, requiring several refactoring runs to reduce errors and produce a working product. Despite the initial divide on code implementation, the team managed to refine complex code and simplified crucial foundational classes to build upon in future sprints. While we ran into inefficiencies that made proofing difficult, the team managed to produce a working demo for the sprint.

Demo: Wednesday, 4 March

## Sprint 2 "Refactoring the Foundation"
**Dates:** 5 to 25 March 2026

**Goals:** Implement persistence - successfully save and load routine/exercise/profile data to files. Implement profiles and a storage system. Test classes to cover each part. Workout logging within profile (possibly pushed to future sprint). Primitive UI with basic navigation. Discussion on whether to implement an exercise library or custom user-generated exercises.

**Scrum Master:** Roderick

**Technical Lead:** Austin

**Sprint Velocity:** 7 Issues Completed -- Issue #13 Pushed into Sprint 3 due to complexity.

**Team Performance:** 
- **Roderick (40%):** Contributed calendar refactoring, Domain Model information, primitive make-up of Recovery Suggestions, creation of issues, and overall provided group direction.
- **Austin (30%):** Contributed Persistence Services, Storage System, created workout file.
- **Mason (30%):** Contributed pictorial Domain Model, user profile, requirements documentation, and carry-over issues from Sprint 1.

**Reflection:** 
This sprint performed better than Sprint 1 in issue completion and group execution. The team held a clear vision of the goals and details beyond each issue created. Throughout the process, the group maintained clear and concise communication with clearly defined roles for each member. Despite utilizing branches for our progress, the team successfully merged each portion together seamlessly. A key determinant in our performance is our communication and assuming group roles. Ultimately, the team managed to produce a working demo for this sprint.

Demo: Wednesday, 25 March

## Sprint 3 "Integration and Design"
**Dates:** 26 March to 8 April 2026

**Goals:** User interface design - basic. Suggested recovery times post-workout for muscle groups. Persistence refactoring to accommodate the profile system. 

**Scrum Master: Roderick** 

**Technical Lead: Austin** 

**Sprint Velocity: 9 Issues Completed -- No carryover issues that weren't completed within Sprint 3.** 

**Team Performance:** 
- **Roderick (30%):** Contributed a more developed recovery suggestion code, created the Software Project Diagram, provided team coordination, and workload distribution.
- **Austin (35%):** Contributed to refactoring the services folder, which included 5-6 files.
- **Mason (35%):** Contributed to the creation of the User Interface code and issue creation.

**Reflection:** 
This sprint performed on par with Sprint 2 in upholding the factors that contributed to its success. While communication wasn't held as frequently as before, the effectiveness was maintained to ensure clear and concise delegation of work. The workload of this sprint wasn't as heavy as the prior one, with certain areas, such as User Interface and Service refactoring, being crucially handled by individual group members. There were no flaws to speak of during this sprint, as all issues and objectives were completed without complication, while setting up room for the objectives of Sprint 4.

Demo: Wednesday, 8 April

## Sprint 4 "Fast-track Developments"
**Dates:** 9 to 22 April 2026

**Goals:** Major user interface development (catching up with current integrated code alongside encompassing future implementations), data export features, functioning workout process, built-in rest timers, connecting the stateless recovery suggestion code, and graphical representation (recovery code and the beginning steps in making the UI itself look appealing in design).

**Scrum Master: Mason** 

**Technical Lead: Roderick** 

**Sprint Velocity: 13 Issues Completed -- 1 issue will carry over into Sprint 5.** 

**Team Performance:** 
- **Roderick (40%):** Contributed to the code for backend recovery suggestions, created the Workout Service (encompasses rest timers, adjustable sets, and weights, etc), tied together recovery suggestions and calendar with Workout Service, and wiki documentation.
- **Austin (20%):** Contributed to the foundation code for exporting and displaying metrics 
- **Mason (40%):** Contributed to the majority of UI code, created additional pages (workout logging), code simplification, profile additions, and bug fixes

**Reflection:** 
This sprint maintained the optimal momentum of previous iterations. Comparatively, the workload of this sprint gaps any in goals and material from previous sprints. Workload distribution, while unpreferred, falls within a 5-10% gap in terms of each team member's overall contribution this sprint. In awareness of external pressures, communication could have been the issue noted in this discrepancy of workload distribution. Despite our faults in communication, another factor is general knowledge in certain fields. By delegating one person for the user interface, a bottleneck is presented; it subtracts from the capacity of other team members and their ability to also contribute to said area. This ties to poor communication in part of the team as well. Despite the coordination challenges, the team has successfully made functional progress that has propelled the sprint towards a final design and other goals for our final iteration period.

Demo: Wednesday, 22 April

## Sprint 5 "Revisions and Finalization"
**Dates:** 23 April to 6 May 2026

**Goals:** Additional features (to be determined), anything unfinished from previous sprints, prepare for deployment as an executable, installable application. Finish up any carryover, ensure functionality, ensure UI is met or close to on par with actually designed code, etc. Graphical presentation in making the UI look "pretty".
- **Refactor/Combine Workout History and Report View**
- **Add Report Types** (Exercise Progress & Exercise Frequency)
- **Modify the Workout Process** (Making the process clearer)
- **Modify UI Appearances and Intuitive Navigation** (Homepage, graphics, etc)
- **Recovery Suggestions** (Graphical Representation)
- **Documentation** (Verification and Validation)

**Scrum Master: Roderick** 

**Technical Lead: Austin** 

**Sprint Velocity: 17 Issues Completed -- no carryover** 

**Team Performance:**
- **Roderick (40%):** Contributed to assisting in UI appearance set-up, created a graphical representation for recovery suggestions, finalized recovery suggestion codes, minor documentation work, and finalized software UML design.
- **Austin (40%):** Contributed to the massive overhaul/reworks of UI, fixed bugs, revamped UI appearance, finalized export code, finalized workout history, created additional views for progress comparisons, and overall technical management
- **Mason (20%):** Contributed to the documentation, verification, and minor test creation.

**Reflection:** 
As a finalization of our project, the project was successful in executing the necessary additions and reducing the identified bugs. With two members focusing on revamping code and additions while another handles purely documentation, progress was maintained and more thorough than prior sprints. Unresolved issues or bottlenecks were promptly resolved, culminating in a final product with strong content to present. Outside of observable progress, communication remained a poor aspect within the team. While some conflicts are a result of character, it was finally resolved towards the halfway point of sprint 5. As an ultimate overview of the project, the strongest weakness was primarily the team coordination and effective cohesion rather than the project itself. Though this provided a worthy experience of note on how to deal with all working parts in project work, from the team to the assets.

Demo: Wednesday, 6 May