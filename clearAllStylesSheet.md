# system.daxl.style.clearAllStylesSheet
 
$\color{Orange}\Large{\textbf{Description}}$
 
Removes all cell styling from every cell on a sheet (font, border, fill, alignment and number format) and returns the cells to the workbook default style. Row styles are reset as well. Cell values are not changed. Set keepNumberFormat to True to keep number and date formats, otherwise date cells will display as numbers.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.clearAllStylesSheet(workbook, [sheetIndex], [keepNumberFormat])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Boolean  | keepNumberFormat | (Optional) Default = False. True: Keeps the number and date format of each cell. |
 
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
	#Upload a workbook with the OnFileRecieved event of the Perspective Upload component
	bytes = event.file.getBytes()
	uploadedWorkbook = system.daxl.workbook.uploadWorkbook(bytes)
 
	#Remove all styling from the first sheet
	uploadedWorkbook = system.daxl.style.clearAllStylesSheet(uploadedWorkbook, 0)
 
	#Remove all styling but keep the date and number formats
	uploadedWorkbook = system.daxl.style.clearAllStylesSheet(uploadedWorkbook, 0, keepNumberFormat=True)
```
 