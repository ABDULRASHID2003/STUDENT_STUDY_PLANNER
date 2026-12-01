# Student Study Planner

A PHP and MySQL web application for organising study tasks by subject and date.

## Features present in the source

- Add a study task with a subject, description, start date and end date.
- Display saved tasks in date order.
- Show whether a task is completed, has started, or is due to start.
- Delete a task.
- Export saved tasks to a CSV file.
- Save newly submitted task details to the database and append them to a CSV file.

## Technology

- PHP
- MySQL
- HTML and CSS
- JavaScript
- XAMPP for a local development environment

## Run locally with XAMPP

1. Install and start Apache and MySQL from the XAMPP Control Panel.
2. Copy this project folder into XAMPP's htdocs directory.
3. Open phpMyAdmin and import or execute create_table.sql.
4. Configure the local database connection in config.php.
5. Visit the project through your browser, for example http://localhost/STUDENT_STUDY_PLANNER/.

The database script creates the study_planner database and its tasks table.

## Main files

| File | Purpose |
| --- | --- |
| index.php | Main study planner page and task form |
| config.php | MySQL connection configuration |
| create_table.sql | Database and table creation script |
| save_task.php | Validates and saves a task |
| display_tasks.php | Retrieves and displays tasks |
| delete_task.php | Deletes a task by ID |
| export_tasks.php | Downloads all tasks as a CSV file |

## Important security note

This is a learning project, not a production-ready service. The database configuration file is currently tracked in the repository. Use only local test credentials, never commit real passwords, and do not deploy this version with real student information until configuration secrets, access controls, request validation and production error handling have been reviewed.

The application has not been independently tested as part of this documentation update.
