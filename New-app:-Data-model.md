**Notes**

In-progress data model for the new system.

* 🔑 indicates the primary key for a table  
* 🔗 indicates a foreign key to another table
* `Ts` indicates a timestamp


# User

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
| 🔑 EmployeeId | String | 6-digit employee Id |
| Email | String | |
| Name | String | |
| ... | ... | [More fields to come] |
| Status | Enum | The employee status [enumeration to come] |
| CreateTs | Datetime | Date employee was created in this table |
| LastUpdateTs | Datetime | Date employee was last updated |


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
| ActionType | Enum | The type of action that occurred [enumeration to come] |
| Comment | String | The comment associated with the action (system-generated in most cases) |
| CreateTs | Datetime | |


# TaskLogEntry

### Motivation

The status of a particular run of a scheduled task.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 Id | Long | Primary key for the entry |
| TaskType | Enum | The type of task that occurred [enumeration to come] |
| TaskOutcome | Enum | Whether the task was successful or not [enumeration to come] |
| Comment | String | The comment associated with the action (system-generated); possibly any debugging information |
| CreateTs | Datetime | |


# EmailTemplate

### Motivation

The template that is used for emailing users.

### Fields

| Field | Type | Comments |
| :-- | :-- | :-- |
| 🔑 Id | Long | Primary key for the entry |
| Name | String | The name of the email, e.g. 'Initial' |
| Text | Long string / text | The contents of the email |