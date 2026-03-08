# system.daxl.dataset.datasetToSheet

$\color{Orange}\Large{\textbf{Description}}$

Copies a dataset to a sheet in the workbook.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.dataset.datasetToSheet```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type           |Parameter          |Description                                                                 |
| ------------- | ----------------- | ---------------------------------------------------------------------------|
| Workbook       | workbook     | The workbook to add the dataset.
| Dataset | dataset | The dataset to copy to the workbook.
|int | sheetIndex | Optional. The index of the sheet to insert the dataset. Default is 0.
| int | startRow | Optional. The sheet row that contains the first row of the dataset. Default is 0.
| int       | startCol     | Optional. The sheet column that contains the first column of the dataset. Default is 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**Workbook** - High level representation of a workbook. The top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
