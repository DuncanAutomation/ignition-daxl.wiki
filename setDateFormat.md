# system.daxl.cell.setDateFormat
 
$\color{Orange}\Large{\textbf{Description}}$
 
Applies a date format to a cell. The row and cell are created if they do not exist. The rest of the cell style (font, fill, borders) is preserved. The format uses spreadsheet format codes such as yyyy-mm-dd hh:mm:ss.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.setDateFormat(workbook, [sheetIndex], rowIndex, colIndex, format)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| String   | format      | The spreadsheet date format code, for example m/d/yy h:mm:ss or yyyy-mm-dd. |
 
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
 
	#Write the current time into A1 and display it as a 24 hour timestamp
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 0, system.date.now())
	myWorkbook = system.daxl.cell.setDateFormat(myWorkbook, 0, 0, 0, "yyyy-mm-dd hh:mm:ss")
```
 