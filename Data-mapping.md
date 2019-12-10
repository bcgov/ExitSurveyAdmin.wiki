Mapping the data from the [[existing database|EXIT_Users DDL]] to the [[new one|Data model]].

### Fields from the CSV

| Existing Database Field | Type | New Table | New Field | Comments |
| :-- | :-- | :-- | :-- | :-- |
| DB_EMPLID | VARCHAR2(10) | Employee | EmployeeId | |
| DB_EMPL_RCD | VARCHAR2(10) | Employee | ??? | What is this? |
| DB_LAST_NAME | VARCHAR2(50) | Employee | LastName | |
| DB_FIRST_NAME | VARCHAR2(50) | Employee | FirstName | |
| DB_BIRTHDATE | DATE | Employee | BirthDate | |
| DB_GENDER | VARCHAR2(2) | Employee | Gender | |
| DB_CLASSIFICATION | VARCHAR2(50) | Employee | Classification | |
| DB_MINISTRY | VARCHAR2(99) | Employee | Ministry | |
| DB_DEPTID_DESC | VARCHAR2(20) | Employee | ??? | What is this? |
| DB_JOB_FUNCTION | VARCHAR2(50) | Employee | JobFunction | |
| DB_LOCATION_CITY | VARCHAR2(50) | Employee | LocationCity | |
| DB_ORIG_HIRE_DATE | DATE | Employee | OriginalHireDate | Does this reset upon being re-hired? |
| DB_LAST_DAY_WORKED | DATE | Employee | LastDayWorked | |
| DB_EFFDT | DATE | Employee | ??? | What is this? |
| DB_REASON | VARCHAR2(99) | Employee | Reason | |
| DB_ADDRESS1 | VARCHAR2(99) | Employee | Address1 | |
| DB_ADDRESS2 | VARCHAR2(99) | Employee | Address2 | |
| DB_CITY | VARCHAR2(99) | Employee | City | |
| DB_PROV | VARCHAR2(50) | Employee | Province | |
| DB_POST_CODE | VARCHAR2(12) | Employee | PostalCode | |
| DB_PHONE | VARCHAR2(21) | Employee | Phone | |
| DB_APPOINTMENT_STATUS | VARCHAR2(99) | Employee | ??? | What is this? |
| DB_POSITION | VARCHAR2(20) | Employee | ??? | What is this? Job title? |
| DB_AGE | VARCHAR2(8) | Employee | ??? | As of what date? Redundant with DB_BIRTHDATE? Why varchar instead of int? |
| DB_LEAVE_DATE | DATE | Employee | ??? | How is this different from DB_LAST_DAY_WORKED? |
| DB_SERVICE | VARCHAR2(5) | Employee | ??? | What is this? |
| DB_JOB_CODE | VARCHAR2(8) | Employee | ??? | What is this? |
| DB_BACK_DATED | VARCHAR2(6) | Employee | ??? | What is this? |
| DB_EXIT_COUNT | VARCHAR2(6) | Employee | ??? | What is this? Why varchar instead of int? |
| DB_AGE_GROUP_2 | VARCHAR2(9) | Employee | ??? | What is this? |
| DB_CLASSIFICATION_GROUP | VARCHAR2(99) | Employee | ??? | What is this? How does it differ from DB_CLASSIFICATION? |
| DB_SERVICE_GROUP_BCSTATS | VARCHAR2(20) | Employee | ??? | What is this? |
| DB_LOCATION_GROUP | VARCHAR2(99) | Employee | ??? | What is this? |
| DB_GOVEMAIL | VARCHAR2(99) | Employee | GovernmentEmail | |
| DB_MIN_TYPE | VARCHAR2(20) | Employee | ??? | What is this? |

### Fields from the existing ESA database

Note that in many (not all!) of these cases, the flag + date will be moved into a single entry in the EmployeeTimelineEntry table.

| Existing Database Field | Type | New Table | New Field | Comments |
| :-- | :-- | :-- | :-- | :-- |
| FL_EMAIL | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Initial email sent? |
| DT_EMAIL | DATE | EmployeeTimelineEntry | ??? | |
| FL_SMAIL | VARCHAR2(3) | EmployeeTimelineEntry | ??? | "Snail mail" sent? |
| DT_SMAIL | DATE | EmployeeTimelineEntry | ??? | |
| FL_LATER | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Send later? When? |
| DT_LATER | DATE | EmployeeTimelineEntry | ??? | |
| FL_INACTIVE | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Inactive? |
| DT_INACTIVE | DATE | EmployeeTimelineEntry | ??? | |
| FL_UPDATED | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Updated to what? |
| DT_UPDATED | DATE | EmployeeTimelineEntry | ??? | |
| DT_REMINDER | DATE | EmployeeTimelineEntry | ??? | No flag associated with this? |
| FF_SCOPE | VARCHAR2(3) | EmployeeTimelineEntry | ??? | What is this? Marking someone out of scope? |
| FF_SCOPE_REASON | VARCHAR2(200) | EmployeeTimelineEntry | ??? | Freeform reason for scope |
| FF_REFUSAL | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Refused participation? |
| FF_RET_TO_SENDER | VARCHAR2(99) | EmployeeTimelineEntry | ??? | Email bounced? |
| FF_SUBMITTED | VARCHAR2(3) | EmployeeTimelineEntry | ??? | What is this? |
| DT_SUBMITDATE | DATE | EmployeeTimelineEntry | ??? | |
| FF_SUB_TYPE | VARCHAR2(9) | EmployeeTimelineEntry | ??? | All nulls... no longer needed? |
| FF_FIELD_STATUS | VARCHAR2(9) | EmployeeTimelineEntry | ??? | All nulls... no longer needed? |
| FF_NOTES | VARCHAR2(200) | EmployeeTimelineEntry | ??? | All nulls... no longer needed? |
| RC_ENTERED_ON | DATE | EmployeeTimelineEntry | ??? | What is this? |
| RC_REPORTED_ON | DATE | EmployeeTimelineEntry | ??? | What is this? |
| DT_SMAIL_REMINDER | DATE | EmployeeTimelineEntry | ??? | Column not referenced in code |
| FL_SMAIL_STATUS | VARCHAR2(4) | EmployeeTimelineEntry | ??? | Column not referenced in code  |
| DT_SMAIL_SENT | DATE | EmployeeTimelineEntry | ??? | Column not referenced in code |
| FF_DATE_SUBMITTED | DATE | EmployeeTimelineEntry | ??? | Column not referenced in code, but not all null |
| FL_PM1SENT | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Column not referenced in code, but not all null |
| DT_PM1SENT | DATE | EmployeeTimelineEntry | ??? | |
| FL_PM2SENT | VARCHAR2(3) | EmployeeTimelineEntry | ??? | |
| DT_PM2SENT | DATE | EmployeeTimelineEntry | ??? | |
| FF_ADDR_INCOMPLETE | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Address incomplete? |
| FL_REM1 | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Reminder 1 sent? |
| DT_REM1 | DATE | EmployeeTimelineEntry | ??? | |
| FL_REM2 | VARCHAR2(3) | EmployeeTimelineEntry | ??? | Reminder 2 sent? |
| DT_REM2 | DATE | EmployeeTimelineEntry | ??? | |
| TELKEY | VARCHAR2(255) | Employee | TelKey | Primary key in Employee table currently |