# system.daxl.sheet.setRowSize
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the height of a row in points. The row is created if it does not exist.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.setRowSize(workbook, [sheetIndex], rowIndex, height)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the row to size. The first row is index of 0. |
| Double   | height      | The row height in points. Decimal values are allowed. |
 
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
 
	#Make the header row on the first sheet 30 points tall
	myWorkbook = system.daxl.sheet.setRowSize(myWorkbook, 0, 0, 30)
```
 