# Technical requirements

## Security

[TBD]

## Coding language

[TBD]

## Code style

[TBD]

## Code structure

[Monorepo? How will this be deployed?]

## Versioning

[SemVer?]

## Code repository

[GitHub? Link?]

## Identity management

[TBD]

## Database

The database will use Microsoft SQL Server [v?].

# Logging

Whenever the Exit Survey scheduled task is run, upon either success or error:
Log the information to the database
Send an email to all ESA app admins
Whenever the ESA scheduled task “touches” an employee record in the ESA app database, that should be logged to the employee’s “timeline” (see below)

# ESA web app: admin user management

There must be functionality permitting admin users to add and remove other admin users.

* An ESA app admin can add [any other BCPSA employee?] as an admin
* There can never be fewer than [2?] admins
* A user cannot remove him/herself as an admin

# ESA web app: app management interface

There must be functionality permitting admin users to manage the logic of the application.

* Edit the text of the various emails
    * Emails to be sent:
        * First email to a user
        * Follow-up email to a user
        * [What other emails must be sent?]
    * When editing the text of the various emails, we will need placeholder variables for e.g. user name, link to CallWeb, etc.
        * [What are these variables?]
* Edit the frequency of the various emails
    * When is the first email sent? [Immediately?]
    * How long until any follow-up emails are sent?
    * How many follow-up emails get sent?

# ESA web app: exiting employee listing interface

The listing interface shows all exiting employees in the application. The list can be sorted. Filters are available to choose which employees are shown. Some commonly-used default filters are provided. There is also an export to CSV button.

* Show a paginated list of all employees in the application
* For each row in the list, show the following information:
    * Name
    * Exit date
    * [TBD]
* A link in each row takes the user to the exiting employee detail interface (described below)
* Column headers may be clicked to sort by that column (toggle between ascending/descending)
* Near the list, there are a series of filters which may be used,
    * These filters will have inputs and dropdowns as appropriate e.g. “Exit date before/after {date select}”, “Name includes {text input}”, “Has completed survey {checkbox}”
    * A combination of filters may be applied by clicking an “Apply” button, which will then filter the list appropriately
* Near the filter interface, there are a series of buttons that will automatically set various combinations of filters, e.g. “All users in 2019 who have not taken the survey”
    * [The list may have some default filters applied?]

# ESA web app: exiting employee detail interface

The detail interface shows information about the exiting employee in question. It also permits an edit mode to allow ESA admins to manually edit information, as required.

* For the exiting employee, a “timeline” showing the history of every edit made to that employee record, including a time stamp and, if applicable, the admin user or task that made the change:
    * Creation
    * Manual changes made through the ESA app interface
    * Errors / successes in sending emails
    * Completion of survey
* Button to toggle the detail interface between view and edit mode
* In edit mode, ability to edit the following fields and save changes back to the database:
    * [Employee address?]
    * [TBD]
* [Button to manually send a reminder email to the employee?]
* Button to toggle an employee as [inactive? better term?], allowing the admin user to also add a comment as to why the change is being made
    * This will prevent the scheduled task from sending any emails to the employee while the employee is marked inactive

# ESA web app: authentication

The system will link in with [TBD?] to perform all user authentication. 

# One-time ETL

There will need to be a script that does a one-off extract/transform/load from the existing ESA database to the new database. [Will Robin take care of this?] 
