# system.daxl.cell.setCellFormula
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets a formula in a cell. The row and cell are created if they do not exist. The formula may be written with or without the leading equals sign. The workbook is flagged so the spreadsheet application calculates all formulas when the file is opened.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.setCellFormula(workbook, [sheetIndex], rowIndex, colIndex, formula)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| String   | formula     | The formula text, for example SUM(B2:B10). A leading equals sign is optional. |
 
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
	dataset = self.view.getChild("root").custom.dataset
	myWorkbook = system.daxl.workbook.newWorkbook(1)
	myWorkbook = system.daxl.dataset.datasetToSheet(myWorkbook, dataset)
 
	#Total column B (rows 2 through 10) in cell B11
	myWorkbook = system.daxl.cell.setCellFormula(myWorkbook, 0, 10, 1, "SUM(B2:B10)")
```