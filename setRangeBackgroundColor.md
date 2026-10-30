# system.daxl.style.setRangeBackgroundColor
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the background (fill) color of every cell in a rectangular range. Rows and cells that do not exist are created. Both ends of the range are inclusive. The color is a hex code such as #FFCC00 or a name such as yellow or lightgray. Use NONE to remove the fill.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setRangeBackgroundColor(workbook, [sheetIndex], firstRow, lastRow, firstCol, lastCol, color)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | firstRow    | The index of the first row in the range. The first row is index of 0. |
| Integer  | lastRow     | The index of the last row in the range (inclusive). |
| Integer  | firstCol    | The index of the first column in the range. The first column is index of 0. |
| Integer  | lastCol     | The index of the last column in the range (inclusive). |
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
 
	#Yellow header row A1 through D1
	myWorkbook = system.daxl.style.setRangeBackgroundColor(myWorkbook, 0, 0, 0, 0, 3, '#FFFF00')
 
	#Light gray background on the data rows A2 through D20
	myWorkbook = system.daxl.style.setRangeBackgroundColor(myWorkbook, 0, 1, 19, 0, 3, 'lightgray')
 
	#Remove the background from the data rows
	myWorkbook = system.daxl.style.setRangeBackgroundColor(myWorkbook, 0, 1, 19, 0, 3, 'NONE')
```
 