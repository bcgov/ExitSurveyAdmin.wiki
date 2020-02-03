The Exit Survey Admin (ESA) application currently has the following components.

# PSA exiting employee CSV

The PSA exiting employee CSV file is copied daily [at what time?] to a SharePoint drive [link]. Its contents are an export from the PSA’s HR application that indicates which employees are leaving and are therefore candidates for being sent an email invitation to the exit survey app. 

## Data dictionary
A [[CSV from the PSA]] imported daily records the Exiting employee information.
[[Additional information for the Exit Survey]] is used to manage the [[Exit Survey workflow]].

## File contents

The CSV file will contain [all employees who are exiting this year?]. Newly-exiting employees will be added to the list. Employees who have changed (e.g. by changing their exit date) will have that data changed appropriately. [Do employees leave the list?]

# Exit Survey scheduled task

The Exit Survey import scheduled task runs Monday through Friday at 10:32am. It performs serveral sub-tasks, as described below. It is written in VB6. The task is run by Windows Task Scheduler.

Currently the import process logs
* Constants - settings used by the import
* Duplicates - [define]
* Errors - any errors encountered
* Mail - who was sent an initial, reminder 1 or reminder 2 emails
* Status - is a trace of the state and actions taken during the execution.  There is some duplication with other logs.
The logs are only accessible to the host administrators.

## Reconciliation
The scheduled task will load the PSA exiting employee CSV and reconcile the data in that CSV with the data in the Exit Survey database, using the following rules:

* [TBD]
* If a user appears in the CSV who does not already exist in the Exit Survey database, create that user in the Exit Survey database.
* If a user is no longer in the CSV who does exist in the Exit Survey database, [TBD].
* If a user is in the CSV and their personal information (including e.g. exit date) is different from what is in the Exit Survey database, [overwrite the Exit Survey database row with the new information?].

## Emailing

The scheduled task will determine [how? TBD] which employees in the Exit Survey database need to be sent an email invitiation (either initial or reminder) to the CallWeb survey app. [The task will also generate links to CallWeb? IDs?] [What formatting do the emails currently have? HTML? Text?] The task will then send the emails as appropriate. Editing the text of the emails requires [changing the task code? editing some local text documents?]

## Loading data from CallWeb

The scheduled task will connect to CallWeb [how?] and retrieve the status of any users who have successfully completed a survey. If they have, it will update the Exit Survey database as appropriate. [Add more details on this process.]

# Participation Reminders
An extract (  [[EXIT Survey reminders]]  ) is manually run monthly to compose a list of active participants who have not yet completed the survey.


# Exit Survey database

The current Exit Survey database is a single table called [[EXIT_Users]] running on Oracle. Each row in the table represents employee who is exiting for the i'th time.  The rows are created by the scheduled task.

## Data dictionary

[TBD]
