This data review is limited to just the additional columns in the [[EXIT_Users DDL]] not found in the imported CSV.

A note about the ( FL_* , DT_* ) pairs - it appears that when ever a DT_* value is not null the corresponding FL_* is "YES".  The value of the 'flag' column is dubious as the same information is produced with a 'DT_* IS NOT NULL'.

````
DB_GOVEMAIL        13,833 unique out of 14,176 non null rows

DB_MIN_TYPE        Social, Resource, Service, Economic, null

FL_EMAIL           yes, null
DT_EMAIL           min 2009-10-13    max 2019-12-05

FL_SMAIL           yes, no, null
DT_SMAIL           min 2016-05-24    max 2019-01-10

FL_LATER           yes, null
DT_LATER           min 2009-10-13    max 2019-01-10

FL_INACTIVE        yes, null
DT_INACTIVE        min 2015-09-03    max 2019-01-10

FL_UPDATED         yes, null

DT_UPDATED         min 2009-10-13    max 2016-08-17

DT_REMINDER        min 2009-10-13    max 2013-06-07

FF_SCOPE           1(30), 'i '(1), '1 '(1), Y(11), Yes(1), null(18200)  18244 total
FF_SCOPE_REASON    "DEAD", "Died"
                   "Mat Leave"
                   "moving from a co-op into a TA position"
                   "Not leaving", "not leaving", "not leaving ", "Not leaving, just switching ministries"
                   "requested removal (see email May 12 2017)"
                   "rescinded intent to retire"
                   "took other job within BCPS"
                   "Transfer", "transfer", "Transferring to MOE"
                   "undelivered mail", "undelivered mail ", "undelivered mail  "
                   "won job but didn't accept, not an exit"
                   null

FF_REFUSAL         yes, null

FF_RET_TO_SENDER   null

FF_SUBMITTED       yes, null
DT_SUBMITDATE      min 2008-02-13    max 2019-01-09

FF_SUB_TYPE        null
FF_FIELD_STATUS    null
FF_NOTES           null

RC_ENTERED_ON      min 2009-10-13    max 2019-01-10

RC_REPORTED_ON     null
DT_SMAIL_REMINDER  null  **
FL_SMAIL_STATUS    null  **
DT_SMAIL_SENT      null  **

FF_DATE_SUBMITTED  2011-02-22, 2012-06-14, 2011-06-09, 2011-02-23  **

FL_PM1SENT         yes, null  **
DT_PM1SENT         2011-05-25, null, 2011-06-03, 2011-05-10  **

FL_PM2SENT         yes, null  **
DT_PM2SENT         2011-06-09, 2011-05-10, null  **

FF_ADDR_INCOMPLETE yes, null  **

FL_REM1            yes, null
DT_REM1            min 2013-06-18    max 2019-01-10

FL_REM2            yes, null
DT_REM2            min 2013-06-18    max 2019-01-10

TELKEY             min 10001143      max 9999505
````

** Columns not referenced in the legacy code
