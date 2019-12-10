Mapping the data from the [[existing database|EXIT_Users DDL]] to the [[new one|Data model]].

### Fields from the CSV

| Existing Database Field | Type | New Field | Comments |
| :-- | :-- | :-- | :-- | 
| `DB_EMPLID` | VARCHAR2(10) | EmployeeId | |
| `DB_EMPL_RCD` | VARCHAR2(10) | ??? | What is this? |
| `DB_LAST_NAME` | VARCHAR2(50) | LastName | |
| `DB_FIRST_NAME` | VARCHAR2(50) | FirstName | |
| `DB_BIRTHDATE` | DATE | BirthDate | |
| `DB_GENDER` | VARCHAR2(2) | Gender | |
| `DB_CLASSIFICATION` | VARCHAR2(50) | Classification | |
| `DB_MINISTRY` | VARCHAR2(99) | Ministry | |
| `DB_DEPTID_DESC` | VARCHAR2(20) | ??? | What is this? |
| `DB_JOB_FUNCTION` | VARCHAR2(50) | JobFunction | |
| `DB_LOCATION_CITY` | VARCHAR2(50) | LocationCity | |
| `DB_ORIG_HIRE_DATE` | DATE | OriginalHireDate | Does this reset upon being re-hired? |
| `DB_LAST_DAY_WORKED` | DATE | LastDayWorked | |
| `DB_EFFDT` | DATE | ??? | What is this? |
| `DB_REASON` | VARCHAR2(99) | Reason | |
| `DB_ADDRESS1` | VARCHAR2(99) | Address1 | |
| `DB_ADDRESS2` | VARCHAR2(99) | Address2 | |
| `DB_CITY` | VARCHAR2(99) | City | |
| `DB_PROV` | VARCHAR2(50) | Province | |
| `DB_POST_CODE` | VARCHAR2(12) | PostalCode | |
| `DB_PHONE` | VARCHAR2(21) | Phone | |
| `DB_APPOINTMENT_STATUS` | VARCHAR2(99) | ??? | What is this? |
| `DB_POSITION` | VARCHAR2(20) | ??? | What is this? Job title? |
| `DB_AGE` | VARCHAR2(8) | ??? | As of what date? Redundant with DB_BIRTHDATE? Why varchar instead of int? |
| `DB_LEAVE_DATE` | DATE | ??? | How is this different from DB_LAST_DAY_WORKED? |
| `DB_SERVICE` | VARCHAR2(5) | ??? | What is this? |
| `DB_JOB_CODE` | VARCHAR2(8) | ??? | What is this? |
| `DB_BACK_DATED` | VARCHAR2(6) | ??? | What is this? |
| `DB_EXIT_COUNT` | VARCHAR2(6) | ??? | What is this? Why varchar instead of int? |
| `DB_AGE_GROUP_2` | VARCHAR2(9) | ??? | What is this? |
| `DB_CLASSIFICATION_GROUP` | VARCHAR2(99) | ??? | What is this? How does it differ from DB_CLASSIFICATION? |
| `DB_SERVICE_GROUP_BCSTATS` | VARCHAR2(20) | ??? | What is this? |
| `DB_LOCATION_GROUP` | VARCHAR2(99) | ??? | What is this? |
| `DB_GOVEMAIL` | VARCHAR2(99) | GovernmentEmail | |
| `DB_MIN_TYPE` | VARCHAR2(20) | ??? | What is this? |

### Fields from the existing ESA database

Note that in most of these cases, the flag + date will be moved into a single entry in the EmployeeTimelineEntry table. TelKey (last line of the table) will be moved to the Employee table, retaining it as a primary key.

| Existing Database Field | Type | New Field | Comments |
| :-- | :-- | :-- | :-- |
| `FL_EMAIL` | VARCHAR2(3) | ??? | Initial email sent? |
| `DT_EMAIL` | DATE | ??? | |
| `FL_SMAIL` | VARCHAR2(3) | ??? | "Snail mail" sent? |
| `DT_SMAIL` | DATE | ??? | |
| `FL_LATER` | VARCHAR2(3) | ??? | Send later? When? |
| `DT_LATER` | DATE | ??? | |
| `FL_INACTIVE` | VARCHAR2(3) | ??? | Inactive? |
| `DT_INACTIVE` | DATE | ??? | |
| `FL_UPDATED` | VARCHAR2(3) | ??? | Updated to what? |
| `DT_UPDATED` | DATE | ??? | |
| `DT_REMINDER` | DATE | ??? | No flag associated with this? |
| `FF_SCOPE` | VARCHAR2(3) | ??? | What is this? Marking someone out of scope? |
| `FF_SCOPE_REASON` | VARCHAR2(200) | ??? | Freeform reason for scope |
| `FF_REFUSAL` | VARCHAR2(3) | ??? | Refused participation? |
| `FF_RET_TO_SENDER` | VARCHAR2(99) | ??? | Email bounced? |
| `FF_SUBMITTED` | VARCHAR2(3) | ??? | What is this? |
| `DT_SUBMITDATE` | DATE | ??? | |
| `FF_SUB_TYPE` | VARCHAR2(9) | ??? | All nulls... no longer needed? |
| `FF_FIELD_STATUS` | VARCHAR2(9) | ??? | All nulls... no longer needed? |
| `FF_NOTES` | VARCHAR2(200) | ??? | All nulls... no longer needed? |
| `RC_ENTERED_ON` | DATE | ??? | What is this? |
| `RC_REPORTED_ON` | DATE | ??? | What is this? |
| `DT_SMAIL_REMINDER` | DATE | ??? | Column not referenced in code |
| `FL_SMAIL_STATUS` | VARCHAR2(4) | ??? | Column not referenced in code  |
| `DT_SMAIL_SENT` | DATE | ??? | Column not referenced in code |
| `FF_DATE_SUBMITTED` | DATE | ??? | Column not referenced in code, but not all null |
| `FL_PM1SENT` | VARCHAR2(3) | ??? | Column not referenced in code, but not all null |
| `DT_PM1SENT` | DATE | ??? | |
| `FL_PM2SENT` | VARCHAR2(3) | ??? | |
| `DT_PM2SENT` | DATE | ??? | |
| `FF_ADDR_INCOMPLETE` | VARCHAR2(3) | ??? | Address incomplete? |
| `FL_REM1` | VARCHAR2(3) | ??? | Reminder 1 sent? |
| `DT_REM1` | DATE | ??? | |
| `FL_REM2` | VARCHAR2(3) | ??? | Reminder 2 sent? |
| `DT_REM2` | DATE | ??? | |
| `TELKEY` | VARCHAR2(255) | TelKey | Mapped to the Employee table |