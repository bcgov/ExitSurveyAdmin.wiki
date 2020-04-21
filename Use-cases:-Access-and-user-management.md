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

Tracked [here](https://github.com/bcgov/ExitSurveyAdmin/issues/9).


## Add an admin user

This is done via Keycloak.


## Remove an admin user

This is done via Keycloak.