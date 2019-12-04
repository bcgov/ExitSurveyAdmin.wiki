# Access and user management

### [Login](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#questions)

* What credentials are required?
* Is there already a standard login screen?
* Is there SSO for government apps?
* What are best practices here for BC government apps?

### [Adding admins](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#questions-1)

* Who is a "valid" admin? BC Stats employees...?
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
* Do we want to treat all scheduled emails the same? (i.e. send them all at once no matter the kind of email?)
* Since directly adjusting the frequency of something like a Windows Scheduled Task or cronjob is not straightforward, this implies that the scheduled task will run on a minimum frequency (e.g. hourly).
* This, in turn, suggests that there is a set list of possible times that the email can be run at — e.g. "on the hour" — corresponding to the running of the scheduled task.
* **Is this desirable?**


### [Edit email template](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#questions-1)

* What are the templates that need to be edited?
* What are the variables that need to be retained in each of those templates?
* How are emails sent? (Text? HTML?)
* Verify: do we want to send that sample email? Do we want to send it to all admins? Should it be filled-in with sample data?
* Do we maybe want to have a "live preview" with some sample data?
* What if we want to add a variable someday? Should there be some automatic mapping of the variables to database columns? (Is this risky?) How would we do it?
* We will probably want to send text emails as it is vastly simpler to edit these templates. However, if the “frame” of an HTML template is used, that could allow us to simply inject the content.


### [Configure scheduled data import from CSV](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-scheduled-data-import-from-csv)

* What configuration needs to be done here?


### [Configure automated queries](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-automated-queries)

* What configuration needs to be done here?


### [Configure scheduled email process](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases:-Configuration-management#configure-scheduled-email-process)

* What configuration needs to be done here?