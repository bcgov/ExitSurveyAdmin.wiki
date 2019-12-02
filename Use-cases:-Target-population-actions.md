### Target population actions

* [View exiting employee list](#View-exiting-employee-list)
* [Export exiting employee data](#Export-exiting-employee-data)
* [View exiting employee status detail](#View-exiting-employee-status-detail)
* [Edit exiting employee detail](#Edit-exiting-employee-detail)
* [Add a comment to an employee status](#Add-a-comment-to-an-employee-status)
* [Manually email an exiting employee](#Manually-email-an-exiting-employee)


## View exiting employee list

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. The user sees a list of all exiting employees.
2. The user may use the interface to filter, sort, and search for employees.

### Questions

* How many users per page if we paginate?
* What are the default filters we want, if any?

### Observations / assumptions

* We could have some pre-set searches or filters based on the most common use cases.
* This should probably be the default view when a user logs in.


## Export exiting employee data

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. From the [listing page](#View-exiting-employee-list) described above, the user selects the "Export employee list" action. (They may apply searches and filters as appropriate.)
2. The application obtains the required data and returns it to the user as a comma-separated value (`.csv`) file.

### Questions

* Which fields do we want to export?
* Should the field list be configurable?
* Do we want to provide the user with any kind of metadata on the export? If so, how to package with the CSV, if at all?
    * Or do we want to perhaps send an email that might contain the metadata, with the CSV file as an attachment?

### Observations / assumptions

* We may want to have some reports be pre-defined and ready for export.


## View exiting employee status detail

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. From the list of exiting employees, the user selects which employee they are interested in viewing details on.
2. The interface shows the details for that employee, including all relevant fields and a timeline of actions associated with the user.

### Questions

* Do we want users each on their own page, or inline like in the current app?
* In the current app, all these fields are visible but are separated into tabs. Is this desirable?
* What are “relevant” fields?

### Observations / assumptions

* We should show a timeline of actions performed on the user (data imported, emails sent, etc.)


## Edit exiting employee detail

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. From the list of exiting employees, the user selects which employee they are interested in viewing details on.
2. The interface shows the details for that employee.
3. The user selects an “Edit” action to toggle editing mode.
4. The user may now edit any appropriate fields. The application performs live validation of the fields as appropriate, and does not let the user save changes if there are errors.
5. The user saves the changes.
6. The application inserts a log entry into the employee’s record indicating what was changed, by whom, and what the old and new values are.
7. A success message is shown, and the user is shown the “view” [link] mode for that employee.

### Post-conditions

* The changes have been saved to the database.
* A log entry has been created and attached to the employee in question.

### Questions

* Which fields are editable?

### Observations / assumptions

* We could have some pre-set searches or filters based on the most common use cases.
* This should probably be the default view when a user logs in.
* The API methods should be responsible for saving the log entries — not the client interface.


## Add a comment to an employee status

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. From the list of exiting employees, the user selects which employee they would like to add a comment to.
2. The interface shows the details for that employee.
3. The user selects the "Add comment" action.
4. The user is presented with a form with a text box in which they may enter a comment about the user.
5. The user enters the comment and submits the form.
6. The interface shows a success message, and returns the user to the employee detail screen.

### Questions

* Maybe this should just be rolled in to the "Edit detail" use case above?


## Manually email an exiting employee

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. From the [employee detail page](#View-exiting-employee-status-detail) (described above) for the employee they would like to email, the user selects the "Email user" action.
2. The user is presented with a list of the possible types of email they can send.
3. The user selects the action corresponding to the kind of email they would like to send.
4. The system sends the email.
5. The system shows a success message and returns the user to the employee detai page.

### Post-conditions

* The email has been sent to the exiting employee in question.
* The email has been logged, just as if it had been sent via the scheduled task [link].

### Questions

* What are the various kinds of emails?