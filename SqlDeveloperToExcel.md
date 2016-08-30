# SQL Developer to Excel

Once you have data in a grid on SQL Developer you may want to bring the data into Excel. 

If you select the data and copy it into Excel, you will get the data itself but not the column headers.

The "process" is to export it. You right-click somewhere in the results and select export. Then follow options to complete export. 

With export you can do the obvious and create the Excel spreadsheet on a directory and open it. BUT if you want to do cut-and-paste as you would form SQL Enterprise Manager, do this

* Select "Format" as "Text" (not "Excel")
* Select "Save As" as "Clipboard"
* Click Next and Finish
* Now go to your excel sheet and paste