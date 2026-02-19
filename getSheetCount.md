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