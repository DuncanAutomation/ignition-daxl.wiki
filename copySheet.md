# system.daxl.sheet.copySheet

$\color{Orange}\Large{\textbf{Description}}$

Copies a sheet in the workbook to a new sheet in a specified position. 

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.sheet.copySheet(workbook, name, copyFromIndex, copyToIndex)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type       |Parameter      |Description                                                                 |
| --------- | ------------- | ---------------------------------------------------------------------------|
| Workbook  | workbook      | The workbook object to copy the sheet.                                     |
| String    | name          | The name of the new sheet tab.                                             |
| Int       | copyFromIndex | The index location of the original sheet tab. First sheet is index of 0.   |
| Int       | copyToIndex   | The index location of the new sheet tab. First sheet is index of 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**Workbook** - High level representation of a workbook. The top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
def runAction(self, event):
	#Create a new workbook
	myWorkbook = system.daxl.workbook.newWorkbook()
	
	#Append a new sheet for each of the 10 machines on the plant floor
	for machine in range(1,11):
		myWorkbook = system.daxl.sheet.appendSheet(myWorkbook, "Machine " + str(machine))
		
	#Rename machine 5 to 5A and machine 10 to 5B
	myWorkbook = system.daxl.sheet.renameSheet(myWorkbook, "Machine 5A", 4)
	myWorkbook = system.daxl.sheet.renameSheet(myWorkbook, "Machine 5B", 9)
	
	#Move the tab for machine 5B after machine 5B
	myWorkbook = system.daxl.sheet.moveSheet(myWorkbook, "Machine 5B", 5)
	
	#Insert a new machine "7B" after Machine 7
	sheetNames = system.daxl.sheet.getSheetNames(myWorkbook)
	machineIndex = sheetNames.index("Machine 7")
	myWorkbook = system.daxl.sheet.insertSheet(myWorkbook, "Machine 7B", machineIndex + 1)
	
	#Copy machine 2 to machine 21 and rename
	sheetNames = system.daxl.sheet.getSheetNames(myWorkbook)
	machineIndex = sheetNames.index("Machine 2")
	sheetCount = system.daxl.sheet.getSheetCount(myWorkbook)
	myWorkbook = system.daxl.sheet.copySheet(myWorkbook, "Machine 21", machineIndex, sheetCount)
	
	#Convert the workbook to byteArray.
	byteArrayInputStream = system.daxl.workbook.downloadWorkbook(myWorkbook)
	
	#Download the file to the Perspective client
	if byteArrayInputStream != None:
		filename = 'machine_template.xlsx'
		system.perspective.download(filename,byteArrayInputStream)