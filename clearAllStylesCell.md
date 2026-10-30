# system.daxl.style.clearAllStylesCell
 
$\color{Orange}\Large{\textbf{Description}}$
 
Removes all styling from a single cell and returns it to the workbook default style. If the cell does not exist nothing happens. The cell value is not changed. Set keepNumberFormat to True to keep the number or date format.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.clearAllStylesCell(workbook, [sheetIndex], rowIndex, colIndex, [keepNumberFormat])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| Boolean  | keepNumberFormat | (Optional) Default = False. True: Keeps the number and date format of the cell. |
 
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
 
	#Clear the styling of B3 (row index 2, column index 1) on the first sheet
	uploadedWorkbook = system.daxl.style.clearAllStylesCell(uploadedWorkbook, 0, 2, 1)
 
	#Clear the styling of A1 but keep its date or number format
	uploadedWorkbook = system.daxl.style.clearAllStylesCell(uploadedWorkbook, 0, 0, 0, keepNumberFormat=True)
```
 