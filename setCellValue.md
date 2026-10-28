# system.daxl.cell.setCellValue
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the value of a single cell. The row and cell are created if they do not exist. Numbers, booleans, dates, and strings are stored as their matching spreadsheet type. Dates are given a default format of m/d/yy h:mm:ss if the cell has no date format; use setDateFormat to change it. A value of None clears the cell.
 
If the cell contains a formula, the formula is removed and replaced by the new value. The existing cell style (font, fill, borders, number format) is kept.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.setCellValue(workbook, [sheetIndex], rowIndex, colIndex, value)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| Object   | value       | The value to store. Number, boolean, date, or string. None clears the cell. |
 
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
 
	#Write a string, a number, a date, and a boolean into the first row
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 0, "Temperature")
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 1, 98.6)
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 2, system.date.now())
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 3, True)
 
	#Clear the first cell
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 0, None)
```
 