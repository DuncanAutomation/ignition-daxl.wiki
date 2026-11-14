# system.daxl.sheet.shiftRows
 
$\color{Orange}\Large{\textbf{Description}}$
 
Shifts a range of rows up or down. A positive number of rows moves the range down, a negative number moves it up. Rows that are overwritten by the shift are lost.

Positive values in numRows will insert an empty rows above the shift range, negative values in numRows will overwrite the existing rows above the shift range. To avoid overwrites on a negative shift insert empty rows first by shifting down, then shift the lower rows into the newly created empty rows.

Use with caution when shifting rows in a negative direction.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.shiftRows(workbook, sheetIndex, startRow, endRow, numRows)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | startRow    | The first row of the range to shift. The first row is index of 0. |
| Integer  | endRow      | The last row of the range to shift. Use a value of -1 to shift all rows below the start row.|
| Integer  | numRows     | The number of rows to shift. Positive moves down, negative moves up.|
 
***
 
$\color{Orange}\Large{\textbf{Returns}}$
 
**WORKBOOK** - The workbook object.
 
***
 
$\color{Orange}\Large{\textbf{Scope}}$
 
Gateway, Perspective Session
 
***
 
$\color{Orange}\Large{\textbf{Code Examples}}$
```
def runAction(self, event):
	#Upload a workbook with the OnFileRecieved event of the Perspective Upload component
	bytes = event.file.getBytes()
	uploadedWorkbook = system.daxl.workbook.uploadWorkbook(bytes)
 
	#Move row 5 through the end of the sheet down by 2 rows
	uploadedWorkbook = system.daxl.sheet.shiftRows(uploadedWorkbook, 0, 5, numRows=2)
 
	#Move rows 5 through 10 up by 1 row. Row 4 will be overwritten.
	uploadedWorkbook = system.daxl.sheet.shiftRows(uploadedWorkbook, 0, 5, 10, -1)

	#Set endRow = -1 to shift all rows down by one row, leaving row 0 empty
	uploadedWorkbook = system.daxl.sheet.shiftRows(myWorkbook, 0, 0, -1, 1)
	#Get row count to find the last row
	rowCount = system.daxl.sheet.getRowCount(workbook,0)
	#Move the last row to the first row
	myWorkbook = system.daxl.sheet.shiftRows(myWorkbook, sheetIndex, rowCount-1 ,rowCount-1,(rowCount-1)*-1)
```
 