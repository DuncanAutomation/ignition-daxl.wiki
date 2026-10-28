# system.daxl.cell.clearMergeRegion
 
$\color{Orange}\Large{\textbf{Description}}$
 
Removes the merge region that contains the specified cell. The cell can be any cell inside the merged range. If the cell is not part of a merge region, nothing happens.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.clearMergeRegion(workbook, [sheetIndex], rowIndex, colIndex)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The row index of any cell inside the merge region. The first row is index of 0. |
| Integer  | colIndex    | The column index of any cell inside the merge region. The first column is index of 0. |
 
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
 
	#Unmerge the region that contains cell B1 on the first sheet
	uploadedWorkbook = system.daxl.cell.clearMergeRegion(uploadedWorkbook, 0, 0, 1)
```
 