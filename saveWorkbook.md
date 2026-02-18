# system.daxl.workbook.saveWorkbook

$\color{Orange}\Large{\textbf{Description}}$

Saves a workbook to file, typically on the Gateway or a location accessible from the Gateway. This is a Gateway scoped function, thus the file location should be accessible on the Gateway to use this method. Use system.daxl.workbook.downloadWorkbook for downloading to a Perspective client.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.saveWorkbook(workbook,filePath)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type     |Parameter     |Description                                                                 |
| -------- | ----------- | ---------------------------------------------------------------------------|
| Workbook | workbook    | The workbook to save to file.                                              |
| String   | filePath    | A filepath string of a location accessible from the Gateway

***

$\color{Orange}\Large{\textbf{Returns}}$

None

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway

***

$\color{Orange}\Large{\textbf{Code Examples}}$