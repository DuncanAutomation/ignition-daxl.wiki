# system.daxl.workbook.openWorkbook

$\color{Orange}\Large{\textbf{Description}}$

Opens a workbook from a file, typically on the Gateway or a location accessible from the Gateway. This is a Gateway scoped function, thus the file should be located and accessible on the Gateway to use this method. Most useful for loading a pre-populated spreadsheet for loading of additional data.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.openWorkbook(filePath)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type     |Parameter    |Description                                                                 |
| ------- | ----------- | ---------------------------------------------------------------------------|
| String  | filePath    | A filepath that represents a .xlsx workbook file.

***

$\color{Orange}\Large{\textbf{Returns}}$

**XSSFWorkbook** - High level representation of a .xlsx workbook. This is the first object most users will construct whether they are reading or writing a workbook. It is also the top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
#Open the file
filePath = C:/temp/template.xlsx
myWorkbook = system.daxl.workbook.openWorkbook(filePath)

#Do something with it like add sheets and data
myWorkbook = doSomething(myWorkbook)

#Download the file to the Perspective client
byteArrayInputStream = system.daxl.workbook.downloadWorkbook(myWorkbook)
filename = 'reportFromTemplate' + str(system.date.format(system.date.now(),"yyyyMMddHHmmss")) + '.xlsx'
system.perspective.download(filename,byteArrayInputStream)