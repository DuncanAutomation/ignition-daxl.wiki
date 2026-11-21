The Sheet is a child object of the Workbook consisting of numerically indexed tabs.The DAXL Sheet Tools are used to create new sheet tabs, modify existing sheet tabs, and gather information about the sheets.
 
The following is a list of functions available in the system.daxl.sheet script tool:
 
### [getSheetCount](./getSheetCount)
 
Gets a count of sheets from a workbook. Returns INT.
 
### [getSheetNames](./getSheetNames)
 
Gets a list of sheet names from a workbook. Returns a LIST of STRING.
 
### [appendSheet](./appendSheet)
 
Appends a sheet to the end of a workbook. Returns WORKBOOK.
 
### [insertSheet](./insertSheet)
 
Inserts a sheet to a specific location in the workbook with name. Returns WORKBOOK.
 
### [moveSheet](./moveSheet)
 
Moves a sheet to a specific location in the workbook. Returns WORKBOOK.
 
### [renameSheet](./renameSheet)
 
Renames a sheet in the workbook. Returns WORKBOOK.
 
### [copySheet](./copySheet)
 
Copies a sheet in the workbook to a new sheet in a specified position. Returns WORKBOOK.
 
### [deleteSheet](./deleteSheet)
 
Removes a sheet from the workbook. Returns WORKBOOK.
 
### [getRow](./getRow)
 
Gets a row from a sheet, optionally creating it if it does not exist. Returns ROW, or None if the row does not exist.
 
### [insertRows](./insertRows)
 
Inserts one or more empty rows at a specific index and moves the rows below them down. Returns WORKBOOK.
 
### [deleteRows](./deleteRows)
 
Deletes one or more rows at a specific index and moves the rows below them up. Returns WORKBOOK.
 
### [moveRows](./moveRows)
 
Moves a block of rows to a new position on the sheet. Returns WORKBOOK.
 
### [duplicateRows](./duplicateRows)
 
Duplicates a block of rows, inserting the copies directly below the source block. Returns WORKBOOK.
 
### [getRowCount](./getRowCount)
 
Gets the number of rows on a sheet, counted through the last row that exists. Returns INT.
 
### [setColumnSize](./setColumnSize)
 
Sets the width of a column in characters. Returns WORKBOOK.
 
### [autoColumnSize](./autoColumnSize)
 
Automatically sizes one column, or all columns with data, to fit their contents. Returns WORKBOOK.
 
### [setRowSize](./setRowSize)
 
Sets the height of a row in points. Returns WORKBOOK.
 
### [autoRowSize](./autoRowSize)
 
Resets one row, or all rows, to automatic height. Returns WORKBOOK.
 
### [setZoom](./setZoom)
 
Sets the zoom level of a sheet as a percentage, from 10 to 400. Returns WORKBOOK.
 
### [setFreezePane](./setFreezePane)
 
Freezes rows and columns so they stay visible while scrolling. Returns WORKBOOK.
 
### [clearFreezePane](./clearFreezePane)
 
Removes any freeze pane from a sheet. Returns WORKBOOK.
 