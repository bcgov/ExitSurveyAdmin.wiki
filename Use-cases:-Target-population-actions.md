### Target population actions

* [View exiting employee list](#View-exiting-employee-list)
* [View exiting employee status detail](#View-exiting-employee-status-detail)
* [Edit exiting employee detail](#Edit-exiting-employee-detail)
* [Add a comment to an employee status](#Add-a-comment-to-an-employee-status)
* [Export exiting employee data](#Export-exiting-employee-data)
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

[To be added.]


## Export exiting employee data

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

[To be added.]


## Manually email an exiting employee

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

[To be added.]