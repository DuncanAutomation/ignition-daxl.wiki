# system.daxl.sheet.getRow
 
$\color{Orange}\Large{\textbf{Description}}$
 
Gets a row from a sheet. Optionally creates the row if it does not exist.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.getRow(workbook, [sheetIndex], rowIndex, [create])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the row to get. The first row is index of 0. |
| Boolean  | create      | (Optional) Default = False. True: Creates the row if it does not exist. |
 
***
 
$\color{Orange}\Large{\textbf{Returns}}$
 
**ROW** - The row object, or None if the row does not exist and create is False.
 
***
 
$\color{Orange}\Large{\textbf{Scope}}$
 
Gateway, Perspective Session
 
***
 
$\color{Orange}\Large{\textbf{Code Examples}}$
```
def runAction(self, event):
	myWorkbook = system.daxl.workbook.newWorkbook(1)
 
	#Returns None because row 5 does not exist yet
	row = system.daxl.sheet.getRow(myWorkbook, 0, 5)
	system.perspective.print(str(row))
 
	#Creates the row if it does not exist, then writes a value into the first cell
	row = system.daxl.sheet.getRow(myWorkbook, 0, 5, create=True)
	row.createCell(0).setCellValue("Hello")
```