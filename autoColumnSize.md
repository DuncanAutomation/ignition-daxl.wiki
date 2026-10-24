# system.daxl.sheet.autoColumnSize
 
$\color{Orange}\Large{\textbf{Description}}$
 
Automatically sizes a column to fit its contents. If no column is specified, every column that contains data is sized. Call this function after the data has been added to the sheet.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.autoColumnSize(workbook, [sheetIndex], [column])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | column      | (Optional) Default = All columns with data detected. The index of the column to size. The first column is index of 0. |
 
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
 
	#Auto size every column on the first sheet
	myWorkbook = system.daxl.sheet.autoColumnSize(myWorkbook, 0)
 
	#Auto size only the third column
	myWorkbook = system.daxl.sheet.autoColumnSize(myWorkbook, 0, 2)
```
 