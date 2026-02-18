# system.daxl.sheet.insertSheet

$\color{Orange}\Large{\textbf{Description}}$

Inserts a sheet to a specific location in the workbook with name.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.sheet.insertSheet(workbook, name, index)```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type       |Parameter      |Description                                                                 |
| --------- | ------------- | ---------------------------------------------------------------------------|
| Workbook  | workbook      | The workbook object to insert the sheet.                                   |
| String    | name          | The name of the sheet to be inserted.                                      |
| Int       | index         | The index location of the sheet tab. First sheet is index of 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**Workbook** - High level representation of a workbook. The top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$
```
