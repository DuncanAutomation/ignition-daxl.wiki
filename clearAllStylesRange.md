# system.daxl.style.clearAllStylesRange
 
$\color{Orange}\Large{\textbf{Description}}$
 
Removes all cell styling from a rectangular range of cells and returns them to the workbook default style. Both ends of the range are inclusive. Cells that do not exist are ignored. Cell values are not changed. Set keepNumberFormat to True to keep number and date formats.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.style.clearAllStylesRange(workbook, [sheetIndex], firstRow, lastRow, firstCol, lastCol, [keepNumberFormat])```
 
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
 
	#Clear the styling of A1 through D10 on the first sheet
	uploadedWorkbook = system.daxl.style.clearAllStylesRange(uploadedWorkbook, 0, 0, 9, 0, 3)
 
	#Clear the styling of B2 through C5 but keep date and number formats
	uploadedWorkbook = system.daxl.style.clearAllStylesRange(uploadedWorkbook, 0, 1, 4, 1, 2, keepNumberFormat=True)
```
 