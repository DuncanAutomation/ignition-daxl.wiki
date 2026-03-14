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
| Workbook | workbook | The workbook that contains the data. |
| Dataset | inDataset | The dataset to append. This will be used as a template for the data types of each column.
| int | sheetIndex | Optional. The index of the sheet that contains the data. Default is 0. |
| int | startRow | Optional. The first row of data. Default is 1 (A header row is assumed present). |
| int | endRow | Optional. The last row of data. Default is all rows where data is detected. |
| int | startCol | Optional. The first column of data. Default is 0. endCol is derived from the number of columns found in the template dataset |
| bool | clearOriginal | Optional. Clears all original data (if any) from the input dataset. Otherwise appends new data to the original data. Default is false. |
| bool | abortOnError | Optional. True: Aborts on data type error and logs row and column location to the Gateway log. False: Inserts null value (or False if type BOOLEAN column) on data type error.  Default is false. |
| bool | abortOnNull | Optional. Aborts on null value error and logs row and column location to the Gateway log. Default is false. |

***

$\color{Orange}\Large{\textbf{Returns}}$

**Dataset** - An Ignition Object that is a multidimensional collection of values, stored in a manner similar to how values on a spreadsheet appear.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
