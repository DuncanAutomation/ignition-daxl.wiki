# system.daxl.sheet.deleteSheet

$\color{Orange}\Large{\textbf{Description}}$

Removes a sheet from the workbook.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.sheet.deleteSheet(workbook, index)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type       |Parameter      |Description                                                                 |
| --------- | ------------- | ---------------------------------------------------------------------------|
| Workbook  | workbook      | The workbook object to delete the sheet. |
| Int       | index | The index location of the sheet tab to be deleted. First sheet is index of 0.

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