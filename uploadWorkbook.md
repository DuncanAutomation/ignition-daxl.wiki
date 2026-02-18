$\color{Orange}\Large{\textbf{Description}}$

# system.daxl.workbook.uploadWorkbook

Opens a workbook from a byte array, usually provided from the Perspective File Upload component, typically by utilizing the event.file.getBytes() method in the onActionPerformed event. Most useful in converting spreadsheet cell data to datasets utilizing system.daxl.dataset.* functions.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.uploadWorkbook(bytes)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type                  |Parameter    |Description                                                                         |
| -------------------- | ----------- | -----------------------------------------------------------------------------------|
| ByteArrayInputStream | bytes       | A byte array input stream, typically provided by the Perspective Upload component.

***

$\color{Orange}\Large{\textbf{Returns}}$

**XSSFWorkbook** - High level representation of a .xlsx workbook. This is the first object most users will construct whether they are reading or writing a workbook. It is also the top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
def runAction(self, event):
     #OnFileRecieved event of the Perspective Upload component
     bytes = event.file.getBytes()
     myWorkbook = system.daxl.workbook.uploadWorkbook(bytes)
     #Retrieve data from the workbook and store in an Ignition compatible dataset.
     myDataset = system.daxl.dataset.datasetFromSheet(workbook, sheetIndex=0, headerRow=0, startCol = 1, endCol = 3, endRow=22)