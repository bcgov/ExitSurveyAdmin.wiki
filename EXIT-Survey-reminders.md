Otherwise known as the ExitUsersNotComplete_yyyy-mm.csv report.
also known as Exit Survey non-respondents

Columns returned - just the ones listed in the current participant SELECT statement below filtered to only include those rows where the TELKEY is found in the 'callweb' SELECT results.


Everyone who has not completed the survey

````SQL
    SELECT _telkey AS TELKEY
      FROM callweb
     WHERE QCOMP != '1'
    ORDER BY _telkey
````

Everyone who is a current participant in the Exit survey

````SQL
    SELECT TELKEY
          ,DB_EMPLID
          ,TO_CHAR(DB_EFFDT, 'YYYY-MM-DD') AS DB_EFFDT
          ,DB_MINISTRY
          ,DB_LAST_NAME
          ,DB_FIRST_NAME
          ,DB_ADDRESS1
          ,DB_ADDRESS2
          ,DB_CITY
          ,DB_PROV
          ,DB_POST_CODE
      FROM EXIT_USERS
     WHERE FF_SCOPE IS NULL  AND
           DB_EFFDT BETWEEN TO_DATE (:s, 'yyyy/mm/dd')
                        AND TO_DATE (:e, 'yyyy/mm/dd')
````
