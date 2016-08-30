# Al's oracleinfo Wiki

In moving from SQL Server to Oracle there are several translation (and unlearning) steps. These sound worth documenting both for personal reference and for sharing if useful.

Note: There's a wealth of stuff that Oracle has that have no SQL Server counterpart. Not mentioning here just because this is more geared to make the move from SQL Server to Oracle easier. The other may be part of a future wiki ;-)

### Special Subjects

[[Clients|clients]]  
[[SQL Developer to Excel|SqlDeveloperToExcel]]

### Order by/ Select

In Oracle you cannot Order By on a data item that is not in the select list.

### Result Sets (refcursor)

Oracle stored procedure do not return result sets. Ever. See [[Result Sets/Ref Cursors|refcursor]].

### Length of Identifiers

In SQL Server the identifier length (table names and column names) is 128 which feels limitless because it's almost never hit. In Oracle the identifier length is 32. This is not really so restrictive, but just be aware I found myself hitting it a time or two when I was trying hard to follow self-imposed naming conventions for items.

### INFORMATION_SCHEMA

Oracle does in fact have the [ANSI standard INFORMATION_SCHEMA tables](https://en.wikipedia.org/wiki/Information_schema)){:target="_blank"}. But in contrast with SQL server they are not installed by default. So it is much more likely that you will find database without the tables. Oracle naturally does have as rich a set of [object description tables](https://www.techonthenet.com/oracle/sys_tables/) as SQL server.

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

### Packages

Coming soon
- ==> Package vs Package Body

### IDs/Sequences

Coming soon
- ==> Sequences can be used for other purposes

### ??? (template)

Coming soon

