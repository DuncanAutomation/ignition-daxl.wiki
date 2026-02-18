The Sheet is a child object of the Workbook consisting of numerically indexed tabs.The DAXL Sheet Tools are used to create new sheet tabs, modify existing sheet tabs, and gather information about the sheets.

The following is a list of functions available in the system.daxl.workbook script tool:

### [getSheetCount](./getSheetCount)

Gets a count of sheets from a workbook. Returns INT.

### getSheetNames

Gets a list of sheet names from a workbook. Returns a LIST of STRING.

### appendSheet

Appends a sheet to the end of a workbook. Returns WORKBOOK.

### insertSheet

Inserts a sheet to a specific location in the workbook with name. Returns WORKBOOK.

### moveSheet

Moves a sheet to a specific location in the workbook. Returns WORKBOOK.

### renameSheet

Renames a sheet in the workbook. Returns WORKBOOK.

### copySheet

Copies a sheet in the workbook to a new sheet in a specified position. Returns WORKBOOK.

### deleteSheet

Removes a sheet from the workbook. Returns WORKBOOK.