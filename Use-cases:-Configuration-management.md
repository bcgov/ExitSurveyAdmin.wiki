### Configuration management

* [Edit email schedule](#edit-email-schedule)
* [Edit email template](#edit-email-template)
* [Configure scheduled data import from CSV](#configure-scheduled-data-import-from-CSV)

## Edit email schedule

### Notes

* The scheduled task sending the emails can send them all at once, once per day, so we have no need to edit this.
* We should, however, be able to re-run the task if necessary.


## Edit email template

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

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

* Verify: do we want to send that sample email? Do we want to send it to all admins? Should it be filled-in with sample data?
* Do we maybe want to have a "live preview" with some sample data?

### Observations / assumptions

* Currently there are three email templates:
    * Initial email
    * First reminder
    * Second reminder
* Currently only two variables are used in these templates:
    * Employee first name
    * Employee user ID [telkey?]
* A nice-to-have feature is the ability to add more templates in the future.
* Another nice-to-have feature would be the ability to create rules around which template a user gets based on some rules about them.
* Emails are sent as HTML. We can inject the text content edited via the user in this use case into the HTML "frame".
* Editing will initially be done in plain text. Markdown support would be a valuable addition.
* We should have the ability to add variables in the future. They can be based on database fields.


## Configure scheduled data import from CSV

### Notes

The idea here would be that a user could edit which fields are pulled in, or add filters on what's pulled in, or maybe even adjust the reconciliation logic (?). But right now, Alan from the PSA determines what's in the CSV. For a minimum viable product, there is no requirement to edit any of these things.