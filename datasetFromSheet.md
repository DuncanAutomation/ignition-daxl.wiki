# system.daxl.dataset.datasetFromSheet

$\color{Orange}\Large{\textbf{Description}}$

Copies data from a sheet in a workbook and stores it in a dataset. Makes an attempt to determine the column datatype from the individual cells in the sheet.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.dataset.datasetFromSheet(workbook, sheetIndex, headerRow, startRow, endRow, startCol, endCol)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type           |Parameter          |Description                                                                 |
| ------------- | ----------------- | ---------------------------------------------------------------------------|
| Workbook | workbook | The workbook that contains the data. |
| int | sheetIndex | Optional. The index of the sheet that contains the data. Default is 0. |
| int | headerRow | Optional. The row that contains the header data. Default is no header, column names will be auto-generated. |
| int | startRow | Optional. The first row of data. Default is 0 if no header row, 1 if header row is specified. |
| int | endRow | Optional. The last row of data. Default is all rows where data is detected. |
| int | startCol | Optional. The first column of data. Default is 0. |
| int | endRow | Optional. The last row of data. Default is all columns where data is detected. |

***

$\color{Orange}\Large{\textbf{Returns}}$

**Dataset** - An Ignition Object that is a multidimensional collection of values, stored in a manner similar to how values on a spreadsheet appear.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
