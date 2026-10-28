# system.daxl.cell.setMergeRegion
 
$\color{Orange}\Large{\textbf{Description}}$
 
Merges a rectangular range of cells into one. Both ends of the range are inclusive. The range must span at least two cells and must not overlap an existing merge region. The spreadsheet application keeps only the top left cell value, so set the value of that cell.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.setMergeRegion(workbook, [sheetIndex], firstRow, lastRow, firstCol, lastCol)```
 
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
	myWorkbook = system.daxl.workbook.newWorkbook(1)
 
	#Write a report title and merge A1 through D1 so it spans the table
	myWorkbook = system.daxl.cell.setCellValue(myWorkbook, 0, 0, 0, "Machine Status Report")
	myWorkbook = system.daxl.cell.setMergeRegion(myWorkbook, 0, 0, 0, 0, 3)
```
 