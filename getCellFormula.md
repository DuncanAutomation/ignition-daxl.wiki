# system.daxl.cell.getCellFormula
 
$\color{Orange}\Large{\textbf{Description}}$
 
Gets the formula text of a cell, without the leading equals sign. Returns None if the cell is blank, does not exist, or does not contain a formula.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.getCellFormula(workbook, [sheetIndex], rowIndex, colIndex)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
 
***
 
$\color{Orange}\Large{\textbf{Returns}}$
 
**STRING** - The formula text, or None if the cell does not contain a formula.
 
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
 
	#Read the formula in cell B11 of the first sheet
	formula = system.daxl.cell.getCellFormula(uploadedWorkbook, 0, 10, 1)
	system.perspective.print(str(formula))
```
 