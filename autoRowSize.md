# system.daxl.sheet.autoRowSize
 
$\color{Orange}\Large{\textbf{Description}}$
 
Resets the height of a row to automatic, so the spreadsheet application fits the row to its contents (for example wrapped text) when the file is opened. If no row is specified, every row on the sheet is reset. Rows that do not exist are ignored.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.autoRowSize(workbook, [sheetIndex], [rowIndex])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | (Optional) Default = All rows. The index of the row to reset. The first row is index of 0. |
 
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
 
	#Reset every row on the first sheet to automatic height
	uploadedWorkbook = system.daxl.sheet.autoRowSize(uploadedWorkbook, 0)
 
	#Reset only the second row
	uploadedWorkbook = system.daxl.sheet.autoRowSize(uploadedWorkbook, 0, 1)
```
 