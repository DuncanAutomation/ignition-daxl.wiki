# system.daxl.sheet.getRowCount
 
$\color{Orange}\Large{\textbf{Description}}$
 
Gets the number of rows on a sheet, counted through the last row that exists. Empty rows between data rows are included, and an empty sheet returns 0. The result is the index where the next row can be added.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.getRowCount(workbook, [sheetIndex])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
 
***
 
$\color{Orange}\Large{\textbf{Returns}}$
 
**INT** - The number of rows on the sheet.
 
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
 
	#Get the number of rows on the first sheet
	rowCount = system.daxl.sheet.getRowCount(uploadedWorkbook, 0)
	system.perspective.print("Rows: " + str(rowCount))
 
	#Append a row after the last one and write a value into the first cell
	row = system.daxl.sheet.getRow(uploadedWorkbook, 0, rowCount, create=True)
	row.createCell(0).setCellValue("Appended Row")
```