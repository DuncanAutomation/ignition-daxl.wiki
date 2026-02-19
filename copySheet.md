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
#Create a new workbook
myWorkbook = system.daxl.workbook.newWorkbook()

#Do something with it like add sheets and data
myWorkbook = doSomething(myWorkbook)

#Convert the workbook to byteArray.
byteArrayInputStream = system.daxl.workbook.downloadWorkbook(myWorkbook)

#Download the file to the Perspective client
if byteArrayInputStream != None:
	filename = 'newDoSomthingDownload_' + str(system.date.format(system.date.now(),"yyyyMMddHHmmss")) + '.xlsx'
	system.perspective.download(filename,byteArrayInputStream)