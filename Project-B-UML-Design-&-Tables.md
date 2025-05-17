
UML USE CASE TABLE
Use Case ID | Use Case Name | Actor | Description | Preconditions | Postconditions | Basic Flow (Main Success Scenario)
-- | -- | -- | -- | -- | -- | --
UC1 | Add Student | Admin | Adds a new student with ID and name | Admin is logged in | Student is added to the system | 1. Admin selects Add Student.2. System prompts for ID and name.3. Admin enters details.4. System confirms addition.
UC2 | Edit Student | Admin | Modifies a student's name | Student exists | Student's name is updated | 1. Admin selects Edit Student.2. Enters student ID.3. System prompts for new name.4. Admin enters name.5. System confirms update.
UC3 | Delete Student | Admin | Removes a student from the system | Student exists | Student is removed | 1. Admin selects Delete Student.2. Enters student ID.3. System confirms removal.
UC4 | Delete Module | Admin | Deletes a module from the system and all students' records | Module exists | Module removed from system and student marks | 1. Admin selects Delete Module.2. Selects module.3. System removes module.
UC5 | Input/Update Mark | Admin | Adds or updates a student's mark for a specific module | Student and module exist | Mark is recorded or updated | 1. Admin selects Input/Update Mark.2. Enters student ID and selects module.3. Enters mark.4. System updates record.
UC6 | Display Student Grades | Admin | Displays all module grades for a selected student | Student exists | Grades displayed on screen | 1. Admin selects Display Grades.2. Enters student ID.3. System displays module marks and grades.
UC7 | View Module Statistics | Admin | Displays mean, min, and max for a selected module | Module exists and has marks | Statistics shown | 1. Admin selects Module Statistics.2. Selects module.3. System shows statistics.
UC8 | View Grade Profile | Admin | Displays percentage breakdown of grades (A-F) for a module | Module exists and has marks | Grade profile chart/summary shown | 1. Admin selects Grade Profile.2. Selects module.3. System shows breakdown by grade.


