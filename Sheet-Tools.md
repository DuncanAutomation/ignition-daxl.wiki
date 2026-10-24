The Sheet is a child object of the Workbook consisting of numerically indexed tabs.The DAXL Sheet Tools are used to create new sheet tabs, modify existing sheet tabs, and gather information about the sheets.

The following is a list of functions available in the system.daxl.sheet script tool:

### [[getSheetCount](https://claude.ai/chat/getSheetCount)](./getSheetCount)

Gets a count of sheets from a workbook. Returns INT.

### [[getSheetNames](https://claude.ai/chat/getSheetNames)](./getSheetNames)

Gets a list of sheet names from a workbook. Returns a LIST of STRING.

### [[appendSheet](https://claude.ai/chat/appendSheet)](./appendSheet)

Appends a sheet to the end of a workbook. Returns WORKBOOK.

### [[insertSheet](https://claude.ai/chat/insertSheet)](./insertSheet)

Inserts a sheet to a specific location in the workbook with name. Returns WORKBOOK.

### [[moveSheet](https://claude.ai/chat/moveSheet)](./moveSheet)

Moves a sheet to a specific location in the workbook. Returns WORKBOOK.

### [[renameSheet](https://claude.ai/chat/renameSheet)](./renameSheet)

Renames a sheet in the workbook. Returns WORKBOOK.

### [[copySheet](https://claude.ai/chat/copySheet)](./copySheet)

Copies a sheet in the workbook to a new sheet in a specified position. Returns WORKBOOK.

### [[deleteSheet](https://claude.ai/chat/deleteSheet)](./deleteSheet)

Removes a sheet from the workbook. Returns WORKBOOK.

### [[getRow](https://claude.ai/chat/getRow)](./getRow)

Gets a row from a sheet, optionally creating it if it does not exist. Returns ROW, or None if the row does not exist.

### [[insertRow](https://claude.ai/chat/insertRow)](./insertRow)

Inserts an empty row at a specific index and moves the rows below it down. Returns ROW.

### [[setColumnSize](https://claude.ai/chat/setColumnSize)](./setColumnSize)

Sets the width of a column in characters. Returns WORKBOOK.

### [[autoColumnSize](https://claude.ai/chat/autoColumnSize)](./autoColumnSize)

Automatically sizes one column, or all columns with data, to fit their contents. Returns WORKBOOK.

### [[setRowSize](https://claude.ai/chat/setRowSize)](./setRowSize)

Sets the height of a row in points. Returns WORKBOOK.

### [[autoRowSize](https://claude.ai/chat/autoRowSize)](./autoRowSize)

Resets one row, or all rows, to automatic height. Returns WORKBOOK.

### [[shiftRows](https://claude.ai/chat/shiftRows)](./shiftRows)

Shifts a range of rows up or down. Returns WORKBOOK.

### [[setZoom](https://claude.ai/chat/setZoom)](./setZoom)

Sets the zoom level of a sheet as a percentage, from 10 to 400. Returns WORKBOOK.

### [[setFreezePane](https://claude.ai/chat/setFreezePane)](./setFreezePane)

Freezes rows and columns so they stay visible while scrolling. Returns WORKBOOK.

### [[clearFreezePane](https://claude.ai/chat/clearFreezePane)](./clearFreezePane)

Removes any freeze pane from a sheet. Returns WORKBOOK.