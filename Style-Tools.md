The Style is a child object of the Workbook that controls how cells look. The DAXL Style Tools are used to set fonts, borders and background colors on cells and ranges of cells, and to clear existing styling.
 
Colors are given as a hex code such as #FFCC00 or a color name such as red, blue, yellow, lightgray.
 
The following is a list of functions available in the system.daxl.style script tool:
 
### [clearAllStylesSheet](./clearAllStylesSheet)
 
Removes all styling from every cell on a sheet. Returns WORKBOOK.
 
### [clearAllStylesRange](./clearAllStylesRange)
 
Removes all styling from a range of cells. Returns WORKBOOK.
 
### [clearAllStylesCell](./clearAllStylesCell)
 
Removes all styling from a single cell. Returns WORKBOOK.
 
### [setCellFont](./setCellFont)
 
Sets the font name, size, weight, style and color of a single cell. Returns WORKBOOK.
 
### [setCellBorder](./setCellBorder)
 
Sets the border style, color and sides of a single cell. Returns WORKBOOK.
 
### [setCellBackgroundColor](./setCellBackgroundColor)
 
Sets the background color of a single cell. Returns WORKBOOK.
 
### [setRangeFont](./setRangeFont)
 
Sets the font name, size, weight, style and color of a range of cells. Returns WORKBOOK.
 
### [setRangeBorder](./setRangeBorder)
 
Sets the border style, color and sides of a range of cells, including outline and inside lines. Returns WORKBOOK.
 
### [setRangeBackgroundColor](./setRangeBackgroundColor)
 
Sets the background color of a range of cells. Returns WORKBOOK.
 