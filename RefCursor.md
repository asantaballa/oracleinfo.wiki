# Result Sets / Ref Cursors

When a stored procedure is returning a set of data what it actually does is open a cursor with a select. Then it returns that cursor back to the caller who can then used the cursor to get the actual results.

You can "[print](http://stackoverflow.com/questions/8610495/how-to-see-refcursor-result-output-in-oracle-sql-developer)" the results, but this depends on [[client|clients]]. For SQL Developer...

    var r refcursor;  
    exec myPackage.mySPTest(P_NOTIFICATION_ID => 1975357, P_CURSOR => :r);  
    print r;  

- ==> Fat bar concatenation printing
- ==> ADO net dataset fill handles magically

