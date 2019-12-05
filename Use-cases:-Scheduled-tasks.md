### Scheduled tasks

* [Reconcile PSA CSV with ESA database](#reconcile-psa-csv-with-esa-database)
* [Send email to exiting employees](#send-email-to-exiting-employees)
* [Receive exit survey results](#receive-exit-survey-results)

## Reconcile PSA CSV with ESA database

### Flow

1. The scheduled task is triggered by the scheduler.
2. The scheduled task triggers the retrieval of the CSV coming from the PSA, and loads the CSV.
3. The scheduled task reconciles the CSV contents with the existing entries in the ESA database.
4. The scheduled task creates the appropriate entries in each exiting employee's record in the database, describing any changes to fields, status, etc.
5. The scheduled task saves the overall status of the task (success / warning / failure) to the log in the database.

### Post-conditions

* The success or failure of the task has been logged to the ESA database.
* If successful, the CSV has been correctly reconciled with existing entries in the ESA database, and the ESA database has been updated as necessary.

### Questions

* What will the scheduler be?
* We need a detailed description of the reconciliation process and how it works.
* Where will the functionality to compress / archive / save to file system the .CSVs "live"? API? Scheduled task?

## Send email to exiting employees

### Flow

1. The scheduled task is triggered by the scheduler.
2. The scheduled task loads a list of exiting employees who need to be emailed.
3. The scheduled task sends the appropriate kind of email to each of the exiting employees.
4. The scheduled task creates the appropriate entries in each exiting employee's record in the database, describing whether the email was sent or not, success, etc.
5. The scheduled task saves the overall status of the task (success / warning / failure) to the log in the database.

### Post-conditions

* The success or failure of the task has been logged to the ESA database.
* All emails have been sent / queued into the mail system.

### Questions

* What kinds of emails do we need to send?
* What kind of success modes can we log? Certainly we can log that the email was sent... but what about bouncebacks, etc.? Can we access this data?


## Receive exit survey results

1. The scheduled task is triggered by the scheduler.
2. The scheduled task connects to the CallWeb app.
3. The scheduled task retrieves a list of exiting employees who have not yet had their status as "closed", as well as their survey completion status.
4. The scheduled task updates the appropriate entries in each exiting employee's record in the database, e.g. whether the survey has been completed.
5. The scheduled task saves the overall status of the task (success / warning / failure) to the log in the database.

### Post-conditions

* The success or failure of the task has been logged to the ESA database.
* If successful, the details of the appropriate employees have been updated, and the ESA database has been updated as necessary.

### Observations / assumptions

* The CallWeb results are currently in a MySQL database that is connected to directly.
* The "QComp" status indicates completion: 0 for incomplete, 1 for complete.