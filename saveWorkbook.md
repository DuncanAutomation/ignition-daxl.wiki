# system.daxl.workbook.saveWorkbook

$\color{Orange}\Large{\textbf{Description}}$

Creates a new, empty workbook, typically to be downloaded to a Perspective client or save to the Gateway when workbook creation is complete.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.saveWorkbook(workbook,filePath)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type     |Parameter    |Description                                                                 |
| ------- | ----------- | ---------------------------------------------------------------------------|
| Int     | numSheets   | Optional. Number of sheets to be added on creation. Default is 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**XSSFWorkbook** - High level representation of a .xlsx workbook. This is the first object most users will construct whether they are reading or writing a workbook. It is also the top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$