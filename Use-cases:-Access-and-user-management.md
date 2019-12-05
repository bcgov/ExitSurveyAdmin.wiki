# Access and user management

* [Log in to the ESA web app](#log-in-to-the-esa-web-app)
* [Add an admin user](#add-an-admin-user)
* [Remove an admin user](#remove-an-admin-user)

## Log in to the ESA web app

### Flow

1. The user navigates to the ESA web app via their browser.
2. The user is presented with a login screen.
3. The user enters their login credentials.
4. The app verifies the credentials. If the credentials are incorrect, an error message is displayed and the user may return to step 3. If the credentials are correct, the flow continues.
5. The app checks if the user is an admin user. If the user is not an admin user, they are presented with a screen where they are told how to request access. If the user is an admin user, the flow continues.
6. The user is brought to the ESA web app homepage.

### Post-conditions

If the flow above has been successfully completed, the user is now logged-in and ready to use the ESA web app.

### Questions

* What credentials are required?
* Is there already a standard login screen?
* Is there SSO for government apps?
* What are best practices here for BC government apps?


## Add an admin user

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

A valid admin will typically be a BC Stats or IT employee. However, we can initially keep this flexible.

### Flow

1. The user navigates to the ESA admin interface.
2. The user selects the "Add admin" action.
3. The user is presented with a search interface, where they can search all valid possible admin users who do not already exist in the system.
4. The user enters search criteria and submits the criteria.
5. The user is presented with a list of all employees matching the criteria.
6. The user selects a single employee and clicks a button to add them as a valid admin user.
7. A success message is shown and the user is redirected to the ESA admin interface.

### Post-conditions

* The newly-added admin user is able to log in to the application and has all privileges associated with admin users.

### Questions

* What system are we searching employee data for? Is there an API?
* What criteria do we want to search on? Employee number, employee name...?
* Do we want to be able to "batch add"? (Probably not, extra effort)

### Observations / assumptions

* We will need to bootstrap / seed the system with some valid admin users.


## Remove an admin user

### Pre-conditions

The current user has successfully [[logged in to the ESA web interface|Use cases: Access and user management#log-in-to-the-ESA-web-app]].

### Flow

1. The user navigates to the ESA admin interface.
2. The user selects the "Manage admins" action.
3. The user is presented with a list of all admins in the system. The list may be sorted by various criteria (employee ID, email, name).
4. The user finds the admin whose access they would like to revoke, then selects the respective "Remove access" action.
5. The user is prompted to ensure they would like to proceed with revoking this user's access.
6. The user verifies their action.
7. A success message is shown and the user is returned to the "Manage admins" screen.

### Post-conditions

* The user whose access has been revoked can no longer log into the ESA web app.
* There are at least two admin users in the system.

### Observations / assumptions

* We assume that the list of all admins in the system is short enough that we don't need to worry about such things as pagination.
* A user should not be able to revoke their own access.
* If there are only two admin users left in the system (i.e. the currently-logged-in user and one other), the last-but-one user cannot be removed. (This helps prevent the logged-in user from locking out everyone else but their own account.)