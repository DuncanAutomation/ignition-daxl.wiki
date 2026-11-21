# system.daxl.sheet.duplicateRows
 
$\color{Orange}\Large{\textbf{Description}}$
 
Duplicates a block of rows, including row heights, cell styles and cell contents. The copies are inserted directly below the source block and the rows below move down to make room. Use numCopies to make more than one copy.
 
Formulas are copied as written, so relative references are not adjusted for the new rows. Merged regions, hyperlinks and comments are not copied. Rows in the block that do not exist stay absent in the copy.
 
The block must be within the existing rows, and numRows and numCopies must each be at least 1, otherwise an error is raised.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.duplicateRows(workbook, sheetIndex, startRow, [numRows], [numCopies])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | startRow    | The index of the first row to duplicate. The first row is index of 0. |
| Integer  | numRows     | (Optional) Default = 1. The number of rows in the block to duplicate. Must be at least 1. |
| Integer  | numCopies   | (Optional) Default = 1. The number of copies to make. Must be at least 1. |
 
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
 
	#Duplicate the second row of the first sheet
	uploadedWorkbook = system.daxl.sheet.duplicateRows(uploadedWorkbook, 0, 1)
 
	#Duplicate three rows starting at the second row of the first sheet
	uploadedWorkbook = system.daxl.sheet.duplicateRows(uploadedWorkbook, 0, 1, 3)
 
	#Make three copies of the first row of the first sheet
	uploadedWorkbook = system.daxl.sheet.duplicateRows(uploadedWorkbook, 0, 0, 1, 3)
```
 