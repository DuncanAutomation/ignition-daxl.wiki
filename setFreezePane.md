# system.daxl.sheet.setFreezePane
 
$\color{Orange}\Large{\textbf{Description}}$
 
Freezes rows and columns so they stay visible while scrolling. The split values are the number of columns on the left and the number of rows on the top to keep fixed. For example, a colSplit of 0 and a rowSplit of 1 freezes the top row.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.setFreezePane(workbook, [sheetIndex], [colSplit], [rowSplit])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | colSplit    | (Optional) Default = 0. The number of columns on the left to freeze. |
| Integer  | rowSplit    | (Optional) Default = 0. The number of rows on the top to freeze. |
 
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
 
	#Freeze the header row of the first sheet
	myWorkbook = system.daxl.sheet.setFreezePane(myWorkbook, 0, colSplit=0, rowSplit=1)
 
	#Freeze the first column and the top two rows instead
	myWorkbook = system.daxl.sheet.setFreezePane(myWorkbook, 0, 1, 2)
```
 