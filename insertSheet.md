# system.daxl.sheet.insertSheet

$\color{Orange}\Large{\textbf{Description}}$

Inserts a sheet to a specific location in the workbook with name.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.sheet.insertSheet(workbook, name, index)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type       |Parameter      |Description                                                                 |
| --------- | ------------- | ---------------------------------------------------------------------------|
| Workbook  | workbook      | The workbook object to insert the sheet.                                   |
| String    | name          | The name of the sheet to be inserted.                                      |
| Int       | index         | The index location of the sheet tab. First sheet is index of 0.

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