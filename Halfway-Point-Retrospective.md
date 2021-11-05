## Purpose

To document what requirements weren't completed for current sprint
To document what went well, what needs to be fixed, cleaned up, etc.

## Requirements Not Completed
- FR-ID #27
- UR-HFS #29
- UR-HFS #30
- UR-HFS #31
- UR-HFS #32
- UR-H #35

## What needs to be fixed/cleaned up
- UI mockups needs to be redone to include new requirements
- Project Deadline requirements need to be expanded upon further
- Create and Edit Habit screens do not fully match UI mockups completely
- References to FirebaseFirestore need to be replaced with DatabaseService
- DatabaseService does not have any tests for it
- Finish implementing DatabaseService
- Refactor package structure to better categorize each class
- AuthorizationService needs to not return FirebaseAuth related classes (hide the dependency)
- Controllers that have Business Logic in them need to have that moved to the Models
- View Habit Details screen needs to be refactored to use the HabitScheduleFragment to display habit schedule
- Whether or not a user is currently logged in needs to be checked on app startup
- LegacyHabitModel needs to be removed