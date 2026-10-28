
Setcelltype · MD
# system.daxl.cell.setCellType
 
$\color{Orange}\Large{\textbf{Description}}$
 
Converts an existing cell to a different type, keeping its value where possible. Valid types are NUMERIC, STRING, BOOLEAN, and BLANK. Converting a formula cell replaces the formula with its last calculated value. Converting text that is not a valid number or boolean raises an error. Use setCellFormula to create a formula cell.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.setCellType(workbook, [sheetIndex], rowIndex, colIndex, type)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| String   | type        | The new cell type: NUMERIC, STRING, BOOLEAN, or BLANK. Not case sensitive. |
 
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
	myWorkbook = system.daxl.workbook.newWorkbook(1)
 
	#Store text, then convert it to a number
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 0, "42.5")
	myWorkbook = system.daxl.cell.setCellType(myWorkbook, 0, 0, 0, "NUMERIC")
 
	#Convert the number back to text
	myWorkbook = system.daxl.cell.setCellType(myWorkbook, 0, 0, 0, "STRING")
```
 