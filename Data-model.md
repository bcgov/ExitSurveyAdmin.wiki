**Notes**

In-progress data model for the new system.

* 🔑 indicates the primary key for a table  
* 🔗 indicates a foreign key to another table
* `Ts` indicates a timestamp


# AdminUser

### Motivation

The users who can **access the ESA web app**. **Not** the actual exiting employees.

### Notes

* Anyone in this table can access the app. If a user is not in this table, they cannot access the app.
* Every time the user logs in, we will change their `Email`, `Name`, and  `LastUpdateTs` if necessary, as well as update the `LastLoginDate` field.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 EmployeeId | String | 6-digit employee Id |
| Email | String | |
| Name | String | |
| CreateTs | Datetime | Date user was created in this table |
| LastUpdateTs | Datetime | Date user was last updated (e.g. name change) |
| LastLoginTs | Datetime | Date user last logged in |


# Employee

### Motivation

An exiting employee whose survey status needs to be maintained.

### Notes

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 TelKey | String | The key for this employee's exit |
| EmployeeId | String | 6-digit employee Id |
| *Empl_Rcd | String | ??? |
| FirstName | String | |
| LastName | String | |
| BirthDate | Date | |
| Gender | String | |
| *Classification | String | |
| Ministry | String | |
| *DeptId_Desc | String | |
| JobFunction | String | |
| LocationCity | String | |
| OriginalHireDate | Date | |
| LastDayWorked | Date | |
| *EffDt | Date | |
| *Reason | String | |
| Address1 | String | |
| Address2 | String | |
| City | String | |
| Province | String | |
| PostalCode | String | |
| Phone | String | |
| *AppointmentStatus | String | |
| *Position | String | |
| *Age | String | |
| *LeaveDate | Date | |
| *Service | String | |
| *JobCode | String | |
| *BackDated | String | |
| *ExitCount | String | |
| *AgeGroup2 | String | |
| *ClassificationGroup | String | |
| *ServiceGroupBCStats | String | |
| *LocationGroup | String | |
| GovernmentEmail | String | |
| *MinType | String | |
| ... | ... | [More fields to come] |
| CurrentStatus | Enum | The employee status (see `EmployeeStatusEnumeration`) |
| CreateTs | Datetime | Date employee was created in this table |
| LastUpdateTs | Datetime | Date employee was last updated |


# EmployeeStatusEnumeration

| Code | State | Description |
| :-- | :-- | :-- |
| New | Initial | Newly-added. No email sent yet. The initial state for all employees. |
| WelcomeEmailSent | InProgress | First email sent. |
| Reminder1Sent | InProgress | First reminder sent. |
| Reminder2Sent | InProgress | Second reminder sent. |
| SurveyComplete | Final | Survey has been finished. |
| SnailMailSent | Final | Snail mail has been sent. |
| NotExiting | Final | This employee is not actually exiting. |
| IneligibleOther | Final | Other ineligibility reason. |
| Declined | Final | The employee has asked not to complete the survey. |

[Any others?]



# EmployeeTimelineEntry

### Motivation

A record of all the actions that have occurred to an employee.

### Notes

* We might want to keep track of the individual fields that were updated, as well as their old and new values. If we do, we probably want to use a separate attribute table to do so. However, this might not be in scope.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 Id | Long | Primary key for the entry |
| 🔗 EmployeeId | String | FK to the [`Employee`](#employee) table |
| ActionType | Enum | The type of action that occurred (see `EmployeeActionTypeEnumeration`) |
| Comment | String | The comment associated with the action (system-generated in most cases) |
| CreateTs | Datetime | |


# EmployeeActionTypeEnumeration

| Code | Description |
| :-- | :-- |
| CreateFromCSV | The employee has been created by the CSV import task. |
| CreateFromDataTransfer | The employee has been created via transfer from the old system. |
| UpdateByAdmin | The employee has had one or more fields updated by an admin user. |
| UpdateByTask | The employee has had one or more fields updated by the CSV import task. |
| StatusChange | The employee has had their status changed (see `StatusEnumeration`). |
| EmailSent | An email was sent. This will normally be immediately followed by a `StatusChange` entry. |
| SurveyRetrieved | The survey value was retrieved. This will normally be immediately followed by a `StatusChange` entry. |


# TaskLogEntry

### Motivation

The status of a particular run of a scheduled task.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 Id | Long | Primary key for the entry |
| TaskType | Enum | The type of task that occurred (see `TaskTypeEnumeration`) |
| TaskOutcome | Enum | Whether the task was successful or not see `TaskOutcomeEnumeration` |
| Comment | String | The comment associated with the action (system-generated); possibly any debugging information |
| CreateTs | Datetime | |

# TaskTypeEnumeration

| Code | Description |
| :-- | :-- |
| ReconcileCSV | The task to reconcile the new CSV with the existing database. |
| EmailUsers | The task to email employees. |
| RetrieveSurveyStatus| The task to retrieve the survey completion statuses from CallWeb. |

# TaskOutcomeEnumeration

| Code | Description |
| :-- | :-- |
| Success | The task was successful, with no warnings. |
| Warn | The task was successful, but there were some warning messages. |
| Fail| The task failed before completing entirely. It may have been partially successful, but must be re-run to ensure a valid outcome. |


# EmailTemplate

### Motivation

The template that is used for emailing users.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 Id | Long | Primary key for the entry |
| Name | String | The name of the email, e.g. 'Initial' |
| Text | Long string / text | The contents of the email |