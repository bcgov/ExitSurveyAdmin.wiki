The redevelopment of the Exit Survey App will proceed in stages, as outlined below. Where available, the scope items are linked to the use cases identified earlier. See also the [technical notes](https://github.com/bcgov/ExitSurveyAdmin/wiki/Technical-requirements) page.

Timelines are approximate estimates of development effort and are not meant to necessarily indicate deployment time targets.

## Improved database

The main goal of this stage is to refine and rationalize the existing database design.

* New database — design and setup (see the proposed [data model](https://github.com/bcgov/ExitSurveyAdmin/wiki/Data-model) and [data mapping](https://github.com/bcgov/ExitSurveyAdmin/wiki/Data-mapping))

### Timeline

~2 weeks

## Replace existing scripts with API

The main goal of this stage is to take the existing scripts from their current state, which uses Visual Basic, to a REST-based API developed in .NET Core 3. See the [overall API specification](https://github.com/bcgov/ExitSurveyAdmin/wiki/API-specification).

* Set up new deployment to host tasks
* [Reconcile PSA CSV with ESA database, including logging](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Scheduled-tasks#reconcile-psa-csv-with-esa-database)
* [Receive exit survey results](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Scheduled-tasks#receive-exit-survey-results)

### Timeline

~3-4 weeks

## Basic interface

The main goal of this stage is to offer a web-based self-serve interface into the data to allow end-user monitoring of employee status.

* [Login to web interface](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#log-in-to-the-esa-web-app)
* User administration ([add](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#add-an-admin-user) or [remove](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Access-and-user-management#remove-an-admin-user) users)
* [View and filter exiting employee list](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#View-exiting-employee-list)
* [Export exiting employee list](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#Export-exiting-employee-data)

### Timeline

~3 weeks

## Interface enhancements

The main goal of this stage would be to enhance the functionality of the front-end interface.

* [Scheduled script status monitoring](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Monitoring-and-health-checks#monitor-scheduled-tasks))
* [View exiting employee status detail](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#View-exiting-employee-status-detail)
* [Edit exiting employee data](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#Edit-exiting-employee-data)
* [Add comment to exiting employee detail](https://github.com/bcgov/ExitSurveyAdmin/wiki/Use-cases%3A-Target-population-actions#Add-a-comment-to-an-employee-status)

### Timeline

~2 weeks

