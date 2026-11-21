# system.daxl.sheet.deleteRows
 
$\color{Orange}\Large{\textbf{Description}}$
 
Deletes rows starting at a specific index. The rows below the deleted range move up to close the gap. Rows past the last row on the sheet are ignored, so nothing happens if startRow is past the last row, and a numRows that runs off the end only deletes through the last row.
 
An error is raised if startRow is less than 0 or numRows is less than 1.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.deleteRows(workbook, sheetIndex, startRow, [numRows])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | startRow    | The index of the first row to delete. The first row is index of 0. |
| Integer  | numRows     | (Optional) Default = 1. The number of rows to delete. Must be at least 1. |
 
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
 
	#Delete the second row of the first sheet
	uploadedWorkbook = system.daxl.sheet.deleteRows(uploadedWorkbook, 0, 1)
 
	#Delete three rows starting at the fifth row of the first sheet
	uploadedWorkbook = system.daxl.sheet.deleteRows(uploadedWorkbook, 0, 4, 3)
```
 