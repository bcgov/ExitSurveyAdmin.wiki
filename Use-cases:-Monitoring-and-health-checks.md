### Monitoring / health checks

* [Monitor scheduled tasks](#monitor-scheduled-tasks)
* [Manually run scheduled email process](#manually-run-scheduled-email-process)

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

## Manually run scheduled email process

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

[To be added]