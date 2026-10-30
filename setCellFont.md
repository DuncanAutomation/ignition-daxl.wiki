# system.daxl.style.setCellFont
 
$\color{Orange}\Large{\textbf{Description}}$
 
Sets the font of a single cell. The row and cell are created if they do not exist. Only the attributes that are supplied are changed, the rest of the existing font and the rest of the cell style are kept. Colors are a hex code such as #FF0000 or a name such as red, blue or lightgray.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.setCellFont(workbook, [sheetIndex], rowIndex, colIndex, [fontName], [fontSize], [bold], [italic], [underline], [strikeout], [color])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index of the cell row. The first row is index of 0. |
| Integer  | colIndex    | The index of the cell column. The first column is index of 0. |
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
 
	#Make A1 a bold, white, 14 point Arial title
	myWorkbook = system.daxl.style.setCellFont(myWorkbook, 0, 0, 0, fontName='Arial', fontSize=14, bold=True, color='white')
 
	#Make B2 italic and red, keeping its existing font name and size
	myWorkbook = system.daxl.style.setCellFont(myWorkbook, 0, 1, 1, italic=True, color='#FF0000')
```
 