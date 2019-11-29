### Configuration management

* [Log in to the ESA configuration interface](#log-in-to-the-ESA-configuration-interface)
* [Edit email schedule](#edit-email-schedule)
* [Edit email template](#edit-email-template)
* [Configure scheduled data import from CSV](#configure-scheduled-data-import-from-CSV)
* [Configure automated queries](#configure-automated-queries)
* [Configure scheduled email process](#configure-scheduled-email-process)

## Log in to the ESA configuration interface

### Flow

1. An **admin user** logs in to the ESA web interface.
2. The user navigates to the ESA configuration interface.

### Post-conditions

The admin user is now logged in and ready to perform ESA configuration actions.


## Edit email schedule

### Pre-conditions

The admin user is logged in to the ESA configuration interface ([see use case](#Log-in-to-the-ESA-configuration-interface)).

### Flow

1. The user selects the "Edit email schedule" action.
2. The user is presented an interface that allows them to select the frequency that emails are sent (e.g. weekly, daily, twice daily) and the time(s) of day the emails are sent (e.g. 10am, 3pm).
3. The user clicks a button to confirm the desired email frequency.
4. A success message is shown and the user is returned to the ESA configuration interface.

### Post-conditions

* The new time for the email has been saved to the database.
* The next time the scheduled task is invoked, it will respect the scheduled time and send the emails only if it is being run at that time.

### Questions

* What are the appropriate frequencies? (See below for observations on this, as well.)
* Do we want to treat all scheduled emails the same? (i.e. send them all at once no matter the kind of email?)

### Observations / assumptions

* Since directly adjusting the frequency of something like a Windows Scheduled Task or cronjob is not straightforward, this implies that the scheduled task will run on a minimum frequency (e.g. hourly).
* This, in turn, suggests that there is a set list of possible times that the email can be run at — e.g. "on the hour" — corresponding to the running of the scheduled task.
* **Is this desirable?**


## Edit email template

### Pre-conditions

The admin user is logged in to the ESA configuration interface ([see use case](#Log-in-to-the-ESA-configuration-interface)).

### Flow

1. The user selects the "Edit email templates" action.
2. The user is presented a list of the various email templates used by the system.
3. The user selects the template they would like to edit.
4. The user is shown a text box containing the text of the email in question.
5. The user edits the text of the email in the text box. As they edit the text, the interface validates that any required placeholder variables (e.g. perhaps something like `$NAME$` for an employee's full name) are present in the text. If any are not present, it is clear from the interface what is missing.
6. Given that the text is valid (all required placeholder variables are present), the user saves the text.
7. The system sends a test email to the ESA admins containing the new email text, filled in with some sample data. [?]
8. A success message is shown and the user is returned to the ESA configuration interface.

### Post-conditions

* The new template text of the email has been saved to the database.
* The next time the scheduled task is invoked, it will use the new template text when sending the email.
* A sample email has been sent to the ESA admins.

### Questions

* What are the templates that need to be edited?
* What are the variables that need to be retained in each of those templates?
* How are emails sent? (Text? HTML?)
* Verify: do we want to send that sample email? Do we want to send it to all admins? Should it be filled-in with sample data?
* Do we maybe want to have a "live preview" with some sample data?
* What if we want to add a variable someday? Should there be some automatic mapping of the variables to database columns? (Is this risky?) How would we do it?

### Observations / assumptions

* We will probably want to send text emails as it is vastly simpler to edit these templates. However, if the “frame” of an HTML templste


## Configure scheduled data import from CSV

### Pre-conditions

The admin user is logged in to the ESA configuration interface ([see use case](#Log-in-to-the-ESA-configuration-interface)).

### Flow

[What configuration needs to be done here?]


## Configure automated queries

### Pre-conditions

The admin user is logged in to the ESA configuration interface ([see use case](#Log-in-to-the-ESA-configuration-interface)).

### Flow

[What configuration needs to be done here?]

## Configure scheduled email process

### Pre-conditions

The admin user is logged in to the ESA configuration interface ([see use case](#Log-in-to-the-ESA-configuration-interface)).

### Flow

[What configuration needs to be done here?]