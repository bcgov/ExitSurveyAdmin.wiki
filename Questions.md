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
