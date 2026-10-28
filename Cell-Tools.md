The Cell is a child object of the Sheet, located by a row index and a column index. The DAXL Cell Tools are used to read and write individual cell values, formulas, formats, merge regions, and images.
 
The following is a list of functions available in the system.daxl.cell script tool:
 
### [getCellValue](./getCellValue)
 
Gets the value of a single cell. Returns the cell value (FLOAT, DATE, STRING, or BOOLEAN), or None if the cell is blank.
 
### [setCellValue](./setCellValue)
 
Sets the value of a single cell. Returns WORKBOOK.
 
### [setCellType](./setCellType)
 
Converts an existing cell to a different type. Returns WORKBOOK.
 
### [setMergeRegion](./setMergeRegion)
 
Merges a rectangular range of cells into one. Returns WORKBOOK.
 
### [clearMergeRegion](./clearMergeRegion)
 
Removes the merge region that contains a cell. Returns WORKBOOK.
 
### [setCellFormula](./setCellFormula)
 
Sets a formula in a cell. Returns WORKBOOK.
 
### [getCellFormula](./getCellFormula)
 
Gets the formula text of a cell. Returns STRING, or None if the cell does not contain a formula.
 
### [setDateFormat](./setDateFormat)
 
Applies a date format to a cell. Returns WORKBOOK.
 
### [insertImage](./insertImage)
 
Inserts a PNG or JPEG image anchored at a cell. Returns WORKBOOK.