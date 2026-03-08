# system.daxl.dataset.appendDataset

$\color{Orange}\Large{\textbf{Description}}$

Copies data from a sheet in a workbook and stores it in a predefined dataset template, such as a dataset tag or dataset session prop. Number of columns and column datatypes are determined by the supplied template, which results in a more predictable outcome as opposed to relying on the spreadsheet datatypes and column count.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.dataset.appendDataset(workbook, inDataset, sheetIndex, startRow, endRow, startCol)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type           |Parameter          |Description                                                                 |
| ------------- | ----------------- | ---------------------------------------------------------------------------|
| Int       | numSheets     | Optional. Number of sheets to be added on creation. Default is 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**Workbook** - High level representation of a workbook. The top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
