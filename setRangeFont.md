# system.daxl.style.setRangeFont
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the font of every cell in a rectangular range. Rows and cells that do not exist are created. Both ends of the range are inclusive. Only the attributes that are supplied are changed, the rest of the existing font and the rest of each cell style are kept. Colors are a hex code such as #FF0000 or a name such as red, blue or lightgray.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setRangeFont(workbook, [sheetIndex], firstRow, lastRow, firstCol, lastCol, [fontName], [fontSize], [bold], [italic], [underline], [strikeout], [color])```
 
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
| String   | fontName    | (Optional) Default = Unchanged. The font name, for example Arial. |
| Double   | fontSize    | (Optional) Default = Unchanged. The font size in points. Decimal values are allowed. |
| Boolean  | bold        | (Optional) Default = Unchanged. True or False. |
| Boolean  | italic      | (Optional) Default = Unchanged. True or False. |
| Boolean  | underline   | (Optional) Default = Unchanged. True: single underline. False: no underline. |
| Boolean  | strikeout   | (Optional) Default = Unchanged. True or False. |
| String   | color       | (Optional) Default = Unchanged. The font color as a hex code or color name. |
 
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
 
	#Make the header row (A1 through D1) bold and 12 points
	myWorkbook = system.daxl.style.setRangeFont(myWorkbook, 0, 0, 0, 0, 3, fontSize=12, bold=True)
 
	#Make the data rows (A2 through D20) dark gray Arial
	myWorkbook = system.daxl.style.setRangeFont(myWorkbook, 0, 1, 19, 0, 3, fontName='Arial', color='darkgray')
```
 