### Monitoring / health checks

* [Monitor scheduled tasks](#monitor-scheduled-tasks)
* [Manually run scheduled process](#manually-run-scheduled-process)

## Monitor scheduled task status

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. The user selects the “Scheduled task monitoring” action.
2. A log of all times the scheduled task has run is shown, along with the overall status for each run on each of three main tasks: CSV import, email to users, and CallWeb import.
3. The user can expand the list item [or go to a detail screen?] to see the details of the run, as well as any associated messages.

### Questions

* How will we store this in the database?
* Do we want a separate detail screen, or an in-line expansion ability?


## Manually run scheduled process

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. The user selects the "Manually run scheduled task" action.
2. The user is presented with a list of the three main scheduled task actions (parse CSV, send emails, load CallWeb data [links]), as well as a "Run all" action.
3. The user selects one of these actions to run.
4. The app runs the action, and logs results as normal.
5. The interface shows the outcome of the action (success / warning / failure).
6. The user can choose to re-run the action.

### Post-conditions

The action has been run as if it had been scheduled, and any side-effects (such as logging) have occurred.

### Questions

* Confirm: do we want the user to be able to run just portions of the task?

### Observations / assumptions

* To the extent possible, we will want to print the status of the action to screen, especially if it takes a while.