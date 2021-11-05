### HabitModel
Responsibilities | Collaborators
------------ | -------------
Model representation for a user's habit | DatabaseService
Handles saving and listening for changes to database | HabitScheduleModel

### HabitScheduleModel
Responsibilities | Collaborators
------------ | -------------
Model representation for a habit's schedule | 
Handles how to serialize model for database storage |

### HabitScheduleModelFactory
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### WeeklyHabitScheduleModel
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### HabitEventModel
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### UserInfoModel
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### FollowedUserModel
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### ActiveUserModel
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### AuthorizationService
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### DatabaseService
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### HabitController
Responsibilities | Collaborators
------------ | -------------
Model representation for a user's habit | DatabaseService
Handles saving and listening for changes to database | HabitScheduleModel

### WeeklyHabitScheduleController
Responsibilities | Collaborators
------------ | -------------
Model representation for a habit's schedule | 
Handles how to serialize model for database storage |

### HabitEventController
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel

### UserInfoController
Responsibilities | Collaborators
------------ | -------------
Factory for creating the appropriate habit schedule model given the provided data | HabitScheduleModel
Parses given data or provides a new model based on the current default | WeeklyHabitScheduleModel
