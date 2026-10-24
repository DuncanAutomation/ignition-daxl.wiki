# system.daxl.sheet.setColumnSize
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the width of a column. The width is specified in characters, roughly the number of '0' digits that fit in the column. The maximum width is 255.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.setColumnSize(workbook, [sheetIndex], column, width)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | column      | The index of the column to size. The first column is index of 0. |
| Double   | width       | The column width in characters. Maximum is 255. Decimal values are allowed. |
 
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
 
	#Set the first column to 30 characters wide and the second to 12.5
	myWorkbook = system.daxl.sheet.setColumnSize(myWorkbook, 0, 0, 30)
	myWorkbook = system.daxl.sheet.setColumnSize(myWorkbook, 0, 1, 12.5)
 
	#Download the workbook to the Perspective client
	inputStream = system.daxl.workbook.downloadWorkbook(myWorkbook)
	system.perspective.download("report.xlsx", inputStream)
```
 