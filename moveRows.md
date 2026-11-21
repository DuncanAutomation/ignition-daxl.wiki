# system.daxl.sheet.moveRows
 
$\color{Orange}\Large{\textbf{Description}}$
 
Moves a block of rows, starting at startRow, so that the first row of the block ends up at destRow. The rows the block passes over shift to fill the gap it leaves.
 
The block must stay within the existing rows, so destRow can be at most the last row index minus numRows plus 1, which places the block at the end of the sheet. Nothing changes if destRow is the same as startRow. An error is raised if any index is out of range, if numRows is less than 1, or if the block extends past the last row.
 
Row heights, cell styles and cell contents move with their rows. Formulas are copied as written, so relative references are not adjusted, and merged regions, hyperlinks and comments are not moved.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.moveRows(workbook, sheetIndex, startRow, destRow, [numRows])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | startRow    | The index of the first row of the block to move. The first row is index of 0. |
| Integer  | destRow     | The index where the first row of the block will be after the move. |
| Integer  | numRows     | (Optional) Default = 1. The number of rows in the block to move. Must be at least 1. |
 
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
 
	#Move the fifth row of the first sheet up to the second row
	uploadedWorkbook = system.daxl.sheet.moveRows(uploadedWorkbook, 0, 4, 1)
 
	#Move three rows starting at the second row down so they start at the eighth row
	uploadedWorkbook = system.daxl.sheet.moveRows(uploadedWorkbook, 0, 1, 7, 3)
 
	#Move the first row to the end of the sheet
	lastRow = system.daxl.sheet.getRowCount(uploadedWorkbook, 0) - 1
	uploadedWorkbook = system.daxl.sheet.moveRows(uploadedWorkbook, 0, 0, lastRow)
```
 