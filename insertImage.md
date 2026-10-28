# system.daxl.cell.insertImage
 
$\color{Orange}\Large{\textbf{Description}}$
 
Inserts a PNG or JPEG image with its top left corner anchored at the specified cell. By default the image is shown at its natural size. If colSpan or rowSpan is supplied, the image is stretched over that many columns and rows. A span that is not supplied counts as 1.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.cell.insertImage(workbook, [sheetIndex], rowIndex, colIndex, imageBytes, [colSpan], [rowSpan])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
| Integer  | rowIndex    | The row index of the cell for the top left corner of the image. The first row is index of 0. |
| Integer  | colIndex    | The column index of the cell for the top left corner of the image. The first column is index of 0. |
| Byte[]   | imageBytes  | The image file as a byte array. PNG and JPEG are supported. |
| Integer  | colSpan     | (Optional) Default = natural image size. The number of columns the image is stretched across. |
| Integer  | rowSpan     | (Optional) Default = natural image size. The number of rows the image is stretched across. |
 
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
	#Upload an image with the OnFileRecieved event of the Perspective Upload component
	imageBytes = event.file.getBytes()
	myWorkbook = system.daxl.workbook.newWorkbook(1)
 
	#Place the image at B2 at its natural size
	myWorkbook = system.daxl.cell.insertImage(myWorkbook, 0, 1, 1, imageBytes)
 
	#Place a second copy at B10, stretched over 3 columns and 4 rows
	myWorkbook = system.daxl.cell.insertImage(myWorkbook, 0, 9, 1, imageBytes, colSpan=3, rowSpan=4)
```
 