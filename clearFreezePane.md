# system.daxl.sheet.clearFreezePane
 
$\color{Orange}\Large{\textbf{Description}}$
 
Removes any freeze pane from a sheet.
 
***
 
$\color{Orange}\Large{\textbf{Syntax}}$
 
```system.daxl.sheet.clearFreezePane(workbook, [sheetIndex])```
 
***
 
$\color{Orange}\Large{\textbf{Parameters}}$
 
|Type     |Parameter    |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook object that contains the sheet. |
| Integer  | sheetIndex  | (Optional) Default = 0. The index location of the sheet tab. The first sheet is index of 0. |
 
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
 
	#Remove the freeze pane from the first sheet
	uploadedWorkbook = system.daxl.sheet.clearFreezePane(uploadedWorkbook, 0)
```
 