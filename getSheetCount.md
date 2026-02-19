# system.daxl.sheet.getSheetCount

$\color{Orange}\Large{\textbf{Description}}$

Gets a count of sheets from a workbook.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.sheet.getSheetCount(workbook)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object.

***

$\color{Orange}\Large{\textbf{Returns}}$

**INT** - A count of sheets in the workbook.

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
	
	#Get a sheet count
	sheetCount = system.daxl.sheet.getSheetCount(uploadedWorkbook)
	system.perspective.print(str(sheetCount))
	
	#Get the sheet names and store in a custom property in the view
        #Use the sheet names to populate a dropdown selector
	sheetNames = system.daxl.sheet.getSheetNames(uploadedWorkbook)
	system.perspective.print(sheetNames)
	self.view.getChild("root").custom.sheetNames = sheetNames
	
	#Use the sheet count it iterate through the individual sheets
        #Store each sheets data in a dataset array in the custom properties of the view
	for sheet in range(sheetCount):
		tempDataset = system.daxl.dataset.datasetFromSheet(uploadedWorkbook, sheetIndex=sheet, headerRow = 0)
		self.view.getChild("root").custom.datasetArray.append(tempDataset)