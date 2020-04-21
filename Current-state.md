The Exit Survey Admin (ESA) application currently has the following components. See also the [[Exit Survey workflow]].

# Exit Survey scheduled task

The Exit Survey import scheduled task runs Monday through Friday at 10:32am. It performs serveral sub-tasks, as described below. It is written in VB6. The task is run by Windows Task Scheduler.

Currently the import process logs:

* Constants - settings used by the import
* Duplicates - [define]
* Errors - any errors encountered
* Mail - who was sent an initial, reminder 1 or reminder 2 emails
* Status - a trace of the state and actions taken during the execution; there is some duplication with other logs

The logs are only accessible to the host administrators.

# PSA exiting employee CSV

A [[CSV from the PSA]] file is copied daily to a SharePoint drive. Its contents are an export from the PSA’s HR application that indicates which employees are leaving and are therefore candidates for being sent an email invitation to the exit survey app. 

## File contents

The CSV file contains a list of all employees who are exiting. Newly-exiting employees will be added to the list. Employees who have changed (e.g. by changing their exit date) will have that data changed appropriately. If an employee is no longer leaving, they will leave the list.

## Reconciliation

The scheduled task will load the PSA exiting employee CSV and reconcile the data in that CSV with the data in the Exit Survey database, using the following rules:

* If a user appears in the CSV who does not already exist in the Exit Survey database, create that user in the Exit Survey database.
* If a user is no longer in the CSV who does exist in the Exit Survey database, expire that user.
* If a user is in the CSV and their personal information (including e.g. exit date) is different from what is in the Exit Survey database, overwrite the Exit Survey database row with the new information.

# Emailing

The scheduled task will determine which employees in the Exit Survey database need to be sent an email invitation (either initial or reminder) to the CallWeb survey app. The emails are in HTML format, exported from Word templates. The task will also generate links to CallWeb.  The task will then send the emails as appropriate.

# Loading data from CallWeb

The scheduled task will connect to CallWeb via direct database access and retrieve the status of any users who have successfully completed a survey. If they have, it will update the Exit Survey database as appropriate.

# Participation reminders

An extract ([[EXIT Survey reminders]]) is manually run monthly to compose a list of active participants who have not yet completed the survey.

# Exit Survey database

The current Exit Survey database is a single table called [[EXIT_Users]] running on Oracle. Each row in the table represents employee who is exiting for the i'th time.  The rows are created by the scheduled task.
