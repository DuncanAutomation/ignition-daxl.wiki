# system.daxl.style.setCellBackgroundColor
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the background (fill) color of a single cell. The row and cell are created if they do not exist. The color is a hex code such as #FFCC00 or a name such as yellow or lightgray. Use NONE to remove the fill.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setCellBackgroundColor(workbook, [sheetIndex], rowIndex, colIndex, color)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| String   | color       | The background color as a hex code or color name, or NONE to remove the fill. |
 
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
 
	#Light gray background on A1
	myWorkbook = system.daxl.style.setCellBackgroundColor(myWorkbook, 0, 0, 0, 'lightgray')
 
	#Orange background on B2 using a hex code
	myWorkbook = system.daxl.style.setCellBackgroundColor(myWorkbook, 0, 1, 1, '#FFA500')
 
	#Remove the background from A1
	myWorkbook = system.daxl.style.setCellBackgroundColor(myWorkbook, 0, 0, 0, 'NONE')
```
 