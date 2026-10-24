# system.daxl.sheet.setZoom
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the zoom level of a sheet as a percentage. Valid values are 10 to 400. A value outside this range raises an error.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.setZoom(workbook, [sheetIndex], zoom)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | zoom        | The zoom percentage, from 10 to 400. |
 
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
 
	#Open the first sheet at 125 percent zoom
	myWorkbook = system.daxl.sheet.setZoom(myWorkbook, 0, 125)
```
 