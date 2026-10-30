# system.daxl.style.setRangeBorder
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets borders on a rectangular range of cells. Rows and cells that do not exist are created. Both ends of the range are inclusive. Border styles are the same as setCellBorder, use NONE to remove borders. Sides is a comma separated list of:
 
* ALL - every side of every cell (a full grid)
* OUTLINE - the outer edge of the whole range
* INSIDE - the lines between cells inside the range
* TOP, BOTTOM, LEFT, RIGHT - only that outer edge of the whole range
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setRangeBorder(workbook, [sheetIndex], firstRow, lastRow, firstCol, lastCol, [style], [color], [sides])```
 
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
| String   | style       | (Optional) Default = THIN. The border style. |
| String   | color       | (Optional) Default = Unchanged (automatic black). The border color as a hex code or color name. |
| String   | sides       | (Optional) Default = ALL. Comma separated list of ALL, OUTLINE, INSIDE, TOP, BOTTOM, LEFT, RIGHT. |
 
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
 
	#Full thin grid on A1 through D10
	myWorkbook = system.daxl.style.setRangeBorder(myWorkbook, 0, 0, 9, 0, 3)
 
	#Hairlines inside the table with a medium outline around it
	myWorkbook = system.daxl.style.setRangeBorder(myWorkbook, 0, 0, 9, 0, 3, style='HAIR', sides='INSIDE')
	myWorkbook = system.daxl.style.setRangeBorder(myWorkbook, 0, 0, 9, 0, 3, style='MEDIUM', sides='OUTLINE')
 
	#Thick blue line under the header row only
	myWorkbook = system.daxl.style.setRangeBorder(myWorkbook, 0, 0, 0, 0, 3, style='THICK', color='blue', sides='BOTTOM')
```
