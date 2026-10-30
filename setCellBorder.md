# system.daxl.style.setCellBorder
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the border of a single cell. The row and cell are created if they do not exist. Border styles are NONE, THIN, MEDIUM, THICK, DASHED, DOTTED, DOUBLE, HAIR, MEDIUM_DASHED, DASH_DOT, MEDIUM_DASH_DOT, DASH_DOT_DOT, MEDIUM_DASH_DOT_DOT and SLANTED_DASH_DOT. Use NONE to remove a border. Sides is a comma separated list of TOP, BOTTOM, LEFT, RIGHT, or ALL for all four sides.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setCellBorder(workbook, [sheetIndex], rowIndex, colIndex, [style], [color], [sides])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
| String   | style       | (Optional) Default = THIN. The border style. |
| String   | color       | (Optional) Default = Unchanged (automatic black). The border color as a hex code or color name. |
| String   | sides       | (Optional) Default = ALL. Comma separated list of TOP, BOTTOM, LEFT, RIGHT, or ALL. |
 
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
 
	#Thin box around B2
	myWorkbook = system.daxl.style.setCellBorder(myWorkbook, 0, 1, 1)
 
	#Thick red line under A1 only
	myWorkbook = system.daxl.style.setCellBorder(myWorkbook, 0, 0, 0, style='THICK', color='red', sides='BOTTOM')
 
	#Remove the left and right borders of C3
	myWorkbook = system.daxl.style.setCellBorder(myWorkbook, 0, 2, 2, style='NONE', sides='LEFT,RIGHT')
```
 