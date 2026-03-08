# system.daxl.dataset.datasetFromSheet

$\color{Orange}\Large{\textbf{Description}}$

Copies data from a sheet in a workbook and stores it in a dataset. Makes an attempt to determine the column datatype from the individual cells in the sheet.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.dataset.datasetFromSheet(workbook, sheetIndex, headerRow, startRow, endRow, startCol, endCol)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type           |Parameter          |Description                                                                 |
| ------------- | ----------------- | ---------------------------------------------------------------------------|
| Workbook | workbook | The workbook that contains the data. |
| int | sheetIndex | Optional. The index of the sheet that contains the data. Default is 0. |
| int | headerRow | Optional. The row that contains the header data. Default is no header, column names will be auto-generated. |
| int | startRow | Optional. The first row of data. Default is 0 if no header row, 1 if header row is specified. |
| int | endRow | Optional. The last row of data. Default is all rows where data is detected. |
| int | startCol | Optional. The first column of data. Default is 0. |
| int | endCol | Optional. The last column of data. Default is all columns where data is detected. |

***

$\color{Orange}\Large{\textbf{Returns}}$

**Dataset** - An Ignition Object that is a multidimensional collection of values, stored in a manner similar to how values on a spreadsheet appear.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
#Upload a workbook with the OnFileRecieved event of the Perspective Upload component
bytes = event.file.getBytes()
uploadedWorkbook = system.daxl.workbook.uploadWorkbook(bytes)

#Get the sheet names and store in a custom property in the view.
sheetNames = system.daxl.sheet.getSheetNames(uploadedWorkbook)
self.view.getChild("root").custom.sheetNames = sheetNames

#Get the sheet count
sheetCount = system.daxl.sheet.getSheetCount(uploadedWorkbook)

#Use the sheet count it iterate through the individual sheets and store in an array of datasets in the custom properties of the view
for sheet in range(sheetCount):
	system.perspective.print(str(sheet))
	tempDataset = system.daxl.dataset.datasetFromSheet(uploadedWorkbook, sheetIndex=sheet, headerRow = 0)
	self.view.getChild("root").custom.datasetArray.append(tempDataset)