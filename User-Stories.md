## **1: Build/Save Routines (Implemented)**
**Story:** As an independent trainer, I want to create and save workout routines so that I can reuse them in the future.

**Elaboration:** Users should be able to create, name, and save and update workout routines that include various exercises.

**Constraints:**
* All data is stored locally
* Must support editing without corrupting existing routines
* Can handle multiple saved routines without performance issues
* No internet connection required

**Effort Estimation:** 21

**Acceptance Test:** Create a routine "Upper Body Day", add 3 exercises and save them. Return to Saved Routines page, open "Upper Body Day", and ensure all exercises are saved with accurate customization values. Add a new exercise and edit values of an existing one, and ensure rest of routine remains unchanged. Create a second routine "Lower Body Day" and add 3 exercises, and ensure "Upper Body Day" remains unchanged. Finally, close and restart app and make sure routines are saved.

## **2: Routine Analysis and Recovery Suggestions (In Progress)**

**Story:** As an independent trainer, I want personalized workout and recovery suggestions so I avoid over-training.

**Elaboration:** Users should be able to view information related to recent workouts, such as volume, intensity, and body parts worked. The application should use this data to notify the user of potential over-training, as well as recommend rest periods. 

**Constraints:**
* Must rely on only locally stored workout data
* No medical claims
* Should analyze at least past 7 days
* Doesn't block user from training -- advisory only
* **Effort Estimation:** 34

**Acceptance Test:** Log high-volume workouts 3 days in a row, and app cumulates cumulative volume. Navigate to Insights Page, ensure app displays total volume, muscle group frequency, and suggestion to consider 48-hour recovery. 

## **3: Social Media Post Template (Discussion for Changes)**

**Story:** As a fitness influencer, I want to generate images using templates so I can share my workouts and achievements in a way that fits my style.

**Elaboration:** Users should be able to generate tables or images using templates that display various metrics such as volume/intensity changes, completed exercises, and personal milestones.

**Constraints:**
* Images are locally generated
* Export resolution is 1080x1080 minimum
* Doesn't distort metric data
* Templates must dynamically scale for long exercise names

**Effort Estimation:** 34

**Acceptance Test:** Select a template, app autofills analytics like total volume, exercises completed, personal records, etc. Select accent color and perform an export - app exports png file and image displays correct metrics and formatting. 

## **4: Create Multiple Profiles (In Progress)**

**Story:** As a personal trainer, I want to create multiple user profiles so that I can track each of my clients workouts and progress.

**Elaboration:** Users should be able to create profiles for different individuals. Each profile will store routines, workout history, and progress independently.

**Constraints:**
* Profiles must be isolated
* Switching profiles must refresh data
* Minimum support: 5 profiles
* No cross-profile data leakage

**Effort Estimation:** 21

**Acceptance Test:** Create 2 profiles with routines "Leg Day" and "Arm Day" and switch to each profile. Confirm the other profile's routine does not
appear for each profile. 

## **5: Track Rest Periods (Pending Implementation)**
**Story:** As an independent trainer, I want to track my rest periods so that I can maintain proper pace during my workouts.

**Elaboration:** Users should be presented with a rest timer that can be started, paused, and reset between sets and exercises. Rest periods should be customizable on a per-workout basis and stored with each workout event.

**Constraints:**
* Timer must continue running if user navigates within and outside app.
* Default rest duration is customizable per workout event.
* Audio alert, notification, etc is configurable

**Effort Estimation:** 13
**Acceptance Test:** Open a routine and start an exercise within that routine and log a set, starting rest timer. Navigate outside app and back and ensure timer continues. At 0 seconds, alert triggers and visual notification appears. User can start next set or exercise.

## **6: Review Workout History (In Progress)**

**Story:** As an independent trainer, I want to view the workout history of each day so that I can make determinations about my consistency and track past performance.

**Elaboration:** Users should be able to access details each day that they logged workout data. The application should display this data in a way that allows the user to view a detailed history of their workout from that day.

**Constraints:**
* Must load quickly with X amount of data
* History must be chronologically accurate
* Must support filtering by exercise or muscle group
* Delete workout events without affecting others (say mistakes were entered).

**Effort Estimation:** 34

**Acceptance Test:** Log workouts on 3 separate days and navigate to history page. Confirm that the calendar shows those days as marked or in list by date. Open a marked date, and show that logged workout including sets, rep, weight is vissible, and total volume. Perform a search filtering by a muscle category and app shows relevant entries.

# Requirements
Refine and adjust them to requirements on this page. All 6 or more stories must be independent. [https://nmsu.instructure.com/courses/1730298/pages/user-stories](https://nmsu.instructure.com/courses/1730298/pages/user-stories)