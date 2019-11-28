# User management

## Add an admin user

### Flow

1. An **admin user** logs in to the ESA web interface.
2. The user navigates to the ESA admin interface.
3. The user selects the "Add admin" action.
4. The user is presented with a search interface, where they can search all valid possible admin users who do not already exist in the system.
5. The user enters search criteria and submits the criteria.
6. The user is presented with a list of all employees matching the criteria.
7. The user selects a single employee and clicks a button to add them as a valid admin user.
8. A success message is shown and the user is redirected to the ESA admin interface.

### Post-conditions

* The newly-added admin user is able to log in to the application and has all privileges associated with admin users.

### Questions

* Who is a "valid" admin? BC Stats employees...?
* What system are we searching employee data for? Is there an API?
* What criteria do we want to search on? Employee number, employee name...?
* Do we want to be able to "batch add"? (Probably not, extra effort)

### Observations / assumptions

* We will need to bootstrap / seed the system with some valid admin users.

## Remove an admin user

### Flow

1. An **admin user** logs in to the ESA web interface.
2. The user navigates to the ESA admin interface.
3. The user selects the "Manage admins" action.
4. The user is presented with a list of all admins in the system. The list may be sorted by various criteria (employee ID, email, name).
5. The user finds the admin whose access they would like to revoke, then selects the respective "Remove access" action.
6. The user is prompted to ensure they would like to proceed with revoking this user's access.
7. The user verifies their action.
8. A success message is shown and the user is returned to the "Manage admins" screen.

### Post-conditions

* The user whose access has been revoked can no longer log into the ESA web app.
* There are at least two admin users in the system.

### Observations / assumptions

* We assume that the list of all admins in the system is short enough that we don't need to worry about such things as pagination.
* A user should not be able to revoke their own access.
* If there are only two admin users left in the system (i.e. the currently-logged-in user and one other), the last-but-one user cannot be removed. (This helps prevent the logged-in user from locking out everyone else but their own account.)


# Configuration management

## Edit email schedule

## Edit email template

## Configure scheduled data import from CSV file

## Configure automated queries

## Configure scheduled email process


# Target population actions

## View exiting employee status

## Edit exiting employee data

## Export exiting employee data

## Manually email an exiting employee [?]

## Retrieve survey completion status


# Monitoring / health checks

## Monitor CSV data import process

## Monitor CallWeb data import process

## Monitor email interactions with survey invitees

## Manually run scheduled email process


# Automated tasks

## Store population exit data in database

## Reconcile PSA CSV with ESA database

## Receive exit survey results