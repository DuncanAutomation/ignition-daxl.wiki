# system.daxl.sheet.insertRow
 
$\color{Orange}\Large{\textbf{Description}}$
 
Inserts an empty row at a specific index. The existing row at that index and all rows below it move down by one.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.insertRow(workbook, [sheetIndex], rowIndex)```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The index where the new row will be inserted. The first row is index of 0. |
 
***
 
$\color{Orange}\Large{\textbf{Returns}}$
 
**ROW** - The newly created row object.
 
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
 
	#Insert a blank row above the current second row on the first sheet
	row = system.daxl.sheet.insertRow(uploadedWorkbook, 0, 1)
 
	#Write a title into the new row
	row.createCell(0).setCellValue("Inserted Row")
```
 