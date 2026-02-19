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
     myWorkbook = system.daxl.workbook.uploadWorkbook(bytes)

     #Get a sheet count
     sheetCount = system.daxl.sheet.getSheetCount(myWorkbook)

     #Use the sheet count it iterate through the individual sheets and store in a dataset array in the custom properties of the view
     for sheet in range(sheetCount):
          myDataset = system.daxl.dataset.datasetFromSheet(workbook, sheetIndex=0, headerRow=0, startCol = 1, endCol = 3, endRow=22)