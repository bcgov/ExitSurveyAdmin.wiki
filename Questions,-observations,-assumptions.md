# Existing system

* **Is the [`EmplID`](https://github.com/bcgov/ExitSurveyAdmin/wiki/CSV-from-the-PSA) consistent for the same person across different employment periods?**
* **Which of the [dates](https://github.com/bcgov/ExitSurveyAdmin/wiki/CSV-from-the-PSA) (`Last Day Worked`, `Effdt`) is used to generate the email timings?**
* **What is the manual [mailing list export](https://github.com/bcgov/ExitSurveyAdmin/wiki/Exit-Survey-workflow)?**
* **How does the CSV change from day to day?**
* **How is [reconciliation](https://github.com/bcgov/ExitSurveyAdmin/wiki/Current-state#reconciliation) done?**

# Access and user management

### [Login](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#questions)

* What credentials are required?
* Is there already a standard login screen?
* Is there SSO for government apps?
* What are best practices here for BC government apps?

### [Adding admins](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#questions-1)

* **Who is a "valid" admin? BC Stats employees...?**
* What system are we searching employee data for? Is there an API?
* What criteria do we want to search on? Employee number, employee name...?
* Do we want to be able to "batch add"? (Probably not, extra effort)
* We will need to bootstrap / seed the system with some valid admin users. Who?

### [Removing admins](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#observations--assumptions-1)

* We assume that the list of all admins in the system is short enough that we don't need to worry about such things as pagination.
* A user should not be able to revoke their own access.
* If there are only two admin users left in the system (i.e. the currently-logged-in user and one other), the last-but-one user cannot be removed. (This helps prevent the logged-in user from locking out everyone else but their own account.)

# Configuration management

### [Edit email schedule](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#questions)

* What are the appropriate frequencies? (See below for observations on this, as well.)
* **Do we want to treat all scheduled emails the same? (i.e. send them all at once no matter the kind of email?)**
* **Since directly adjusting the frequency of something like a Windows Scheduled Task or cronjob is not straightforward, this implies that the scheduled task will run on a minimum frequency (e.g. hourly).**
* **This, in turn, suggests that there is a set list of possible times that the email can be run at — e.g. "on the hour" — corresponding to the running of the scheduled task.**
* **Is this desirable?**


### [Edit email template](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#questions-1)

* **What are the templates that need to be edited?**
* **What are the variables that need to be retained in each of those templates?**
* How are emails sent? (Text? HTML?)
* Verify: do we want to send that sample email? Do we want to send it to all admins? Should it be filled-in with sample data?
* Do we maybe want to have a "live preview" with some sample data?
* **What if we want to add a variable someday? Should there be some automatic mapping of the variables to database columns? (Is this risky?) How would we do it?**
* We will probably want to send text emails as it is vastly simpler to edit these templates. However, if the “frame” of an HTML template is used, that could allow us to simply inject the content.

### [Configure scheduled data import from CSV](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-scheduled-data-import-from-csv)

* **What configuration needs to be done here?**

### [Configure automated queries](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-automated-queries)

* **What configuration needs to be done here?**

### [Configure scheduled email process](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-scheduled-email-process)

* **What configuration needs to be done here?**

# Target population actions

### [View exiting employee list](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions)

* How many users per page if we paginate?
* **What are the default filters we want, if any?**
* We could have some pre-set searches or filters based on the most common use cases.
* This should probably be the default view when a user logs in.


### [Export exiting employee data](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions-1)

* **Which fields do we want to export?**
* Should the field list be configurable?
* Do we want to provide the user with any kind of metadata on the export? If so, how to package with the CSV, if at all?
    * Or do we want to perhaps send an email that might contain the metadata, with the CSV file as an attachment?
* We may want to have some reports be pre-defined and ready for export.


### [View exiting employee status detail](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions-2)

* Do we want users each on their own page, or inline like in the current app?
* In the current app, all these fields are visible but are separated into tabs. Is this desirable?
* What are “relevant” fields?
* We should show a timeline of actions performed on the user (data imported, emails sent, etc.)


### [Edit exiting employee detail](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions-3)

* Which fields are editable?


### [Add a comment to an employee status](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions-4)

* Maybe this should just be rolled in to the "Edit detail" use case above?


### [Manually email an exiting employee](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#questions-5)

* **What are the various kinds of emails?**

# Monitoring / health checks

### [Monitor scheduled task status](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Monitoring-and-health-checks#questions)

* How will we store this in the database?
* Do we want a separate detail screen, or an in-line expansion ability?

### [Manually run scheduled process](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Monitoring-and-health-checks#questions-1)

* Confirm: do we want the user to be able to run just portions of the task?
* To the extent possible, we will want to print the status of the action to screen, especially if it takes a while.

# Scheduled tasks

### [Reconcile PSA CSV with ESA database](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Scheduled-tasks#questions)

* What will the scheduler be?
* **We need a detailed description of the reconciliation process and how it works.**
* **Do we want to save the raw, un-parsed contents of the CSV to the database at all? (For debugging or tracking purposes?)**


### [Send email to exiting employees](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Scheduled-tasks#questions-1)

* What kinds of emails do we need to send?
* What kind of success modes can we log? Certainly we can log that the email was sent... but what about bouncebacks, etc.? Can we access this data?


### [Receive exit survey results](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Scheduled-tasks#questions-2)

* **What indicates that a survey is complete?**