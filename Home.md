# Al's oracleinfo Wiki

In moving from SQL Server to Oracle there are several translation (and unlearning) steps. These sound worth documenting both for personal reference and for sharing if useful.

[[Clients|clients]]

### Order by/ Select

In Oracle you cannot Order By on a data time that is not in the select list.

### Result Sets (refcursor)

Oracle stored procedure do not return result sets. Ever.

[[Result Sets/Ref Cursors|refcursor]]

When a stored procedure is returning a set of data what it actually does is open a cursor with a select. Then it returns that cursor back to the caller who can then used the cursor to get the actual results.

You can "[print](http://stackoverflow.com/questions/8610495/how-to-see-refcursor-result-output-in-oracle-sql-developer)" the results, but this depends on [[client|clients]]. For SQL Developer...

    var r refcursor;  
    exec myPackage.mySPTest(P_NOTIFICATION_ID => 1975357, P_CURSOR => :r);  
    print r;  

- ==> Fat bar concatenation printing
- ==> ADO net dataset fill handles magically

### Length of Identifiers

Coming soon

### INFORMATION_SCHEMA

Coming soon
- ==> Not installed by default

### TNSNames

Coming soon

### User/Schemas

Coming soon

### Numeric Formats

Coming soon
- ==> No ints

### Varchar/Varchar2

Coming soon

### Dates and Date Formats

Coming soon
- ==> TO_CHAR/TO_DATE
- ==> No "guessing" format. Specific default. Can can changes with functions.

### Upper/Mixed Case

Coming soon

### ??? (template)

Coming soon

### Packages

Coming soon
- ==> Package vs Package Body
