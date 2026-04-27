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

**Acceptance Test:** Log high-volume workouts 3 days in a row, and app calculates cumulative volume. Navigate to Workout History Page, ensure app displays total volume, muscle group frequency, and suggestion to consider 48-hour recovery. 

## **3: Workout Data Export **

**Story:** As a fitness influencer, I want to generate reports or images using templates so I can share my workouts and achievements in a way that fits my style.

**Elaboration:** Users should be able to generate reports containing tables and data using templates (customizable options of what to export) that display various metrics such as volume/intensity changes, completed exercises, and workout history / analytics.

**Constraints:**
* Reports are locally generated
* Export to PDF or file that displays selected data in a legible format
* Doesn't distort metric data
* Templates must dynamically scale for long exercise names

**Effort Estimation:** 34

**Acceptance Test:** Go to workout report page, select some export options, app generates report with analytics like total volume, exercises completed, personal records, etc. Select accent color and perform an export - app exports PDF file which displays correct metrics and formatting. 

## **4: Create Multiple Profiles (Implemented)**

**Story:** As a personal trainer, I want to create multiple user profiles so that I can track each of my clients workouts and progress.

**Elaboration:** Users should be able to create profiles for different individuals. Each profile will store routines, workout history, and progress independently.

**Constraints:**
* Profiles must be isolated
* Switching profiles must refresh data
* Minimum support: 5 profiles
* No cross-profile data leakage

**Effort Estimation:** 21

**Acceptance Test:** Create 5 separate profiles, build routines and log 1 or more workout(s) in at least 2 profiles. Switch between these profiles. Confirm each profile displays it's corresponding data upon switching. Modify a routine or log a workout in one profile, and ensure others remain unchanged.

## **5: Track Rest Periods (In Progress)**
**Story:** As an independent trainer, I want to track my rest periods so that I can maintain proper pace during my workouts.

**Elaboration:** Users should be presented with a rest timer that can be started and stopped between sets and exercises. Rest periods should be customizable on a per-user basis and can be changed mid-workout.

**Constraints:**
* Timer starts automatically upon finishing a set or exercise.
* Default rest duration is customizable for each user.
* Rest timer can be stopped early or duration changed mid-workout.

**Effort Estimation:** 13
**Acceptance Test:** Open a routine and start an exercise within that routine and log a set, starting rest timer. At 0 seconds, alert triggers and visual notification appears. User can start next set or exercise. Change rest timer in profile settings and do a second workout, make sure that rest timer has the new duration. Repeat the same mid-workout and on next set.

## **6: Review Workout History (In Progress)**

**Story:** As an independent trainer, I want to view the workout history of each day so that I can make determinations about my consistency and track past performance.

**Elaboration:** Users should be able to access details each day that they logged workout data. The application should display this data in a way that allows the user to view a detailed history of their workout from that day.

**Constraints:**
* Must load quickly with X amount of data
* History must be chronologically accurate
* Must support filtering by exercise or muscle group
* Delete workout events without affecting others (say mistakes were entered).

**Effort Estimation:** 34

**Acceptance Test:** Log workouts on 3 separate days and navigate to history page. Confirm that the calendar shows those days as marked or in list by date. Open a marked date, and show that logged workout including sets, rep, weight, and total volume is visible. Perform a search filtering by a muscle category and app shows relevant entries.