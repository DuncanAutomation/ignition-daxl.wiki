# system.daxl.cell.getCellValue
 
$\color{Orange}\Large{\textbf{Description}}$
 
Gets the value of a single cell. Numeric cells return a float, date-formatted cells return a date, text cells return a string, and boolean cells return a boolean. Formula cells return their last calculated value. Blank or non-existent cells return None.
 
A formula written with setCellFormula has no calculated value until the file has been opened and saved in a spreadsheet application.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.getCellValue(workbook, [sheetIndex], rowIndex, colIndex)```
 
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
 
**OBJECT** - The cell value (float, date, string, or boolean), or None if the cell is blank or does not exist.
 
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
 
	#Read cell B3 (row index 2, column index 1) from the first sheet
	value = system.daxl.cell.getCellValue(uploadedWorkbook, 0, 2, 1)
	system.perspective.print(str(value))
```