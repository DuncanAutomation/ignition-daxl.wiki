# system.daxl.workbook.downloadWorkbook

$\color{Orange}\Large{\textbf{Description}}$

Converts a workbook to a ByteArrayInputStream for use with system.perspective.download for saving to a Perspective client. Typically used after the creation of a new workbook, this conversion is required before calling system.perspective.download() function.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.downloadWorkbook(workbook)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type       |Parameter    |Description                                                                 |
| --------- | ----------- | ---------------------------------------------------------------------------|
| Workbook  | workbook    | The workbook to be converted to a ByteArrayInputStream

***

$\color{Orange}\Large{\textbf{Returns}}$

**Workbook** - High level representation of a workbook. This is the first object most users will construct whether they are reading or writing a workbook. It is also the top level object for creating new sheets/etc.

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