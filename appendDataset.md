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

Example #1 - Simple Append to an Existing Dataset Tag
'''

'''

Example #2 - Read Multiple Sheets to Define a Project Configuration
```
#This example reads a project configuration spreadsheet and 
#inserts the data into a project configuration tag folder
#using pre-configured dataset template tags to clearly define the datatsets

#Upload a workbook with the OnFileRecieved event of the Perspective Upload component
bytes = event.file.getBytes()
uploadedWorkbook = system.daxl.workbook.uploadWorkbook(bytes)

#Copy the device configuration template to the project configuration
#List of template datasets to copy to the project folder
templateTagList = ["[default]templates/Devices","[default]templates/Users","[default]templates/Settings"]
#Create the project folder
project = 'DA260309'
destinationFolder = "[default]" + project

#Copy the template datasets to the new project folder
system.tag.copy(templateTagList, destinationFolder, 'o')
#Read the project dataset tags. These will be used to name and strongly define the datatype for each column
inDatasets = system.tag.readBlocking(templateTagList, 1000)

#Get the sheet names
sheetNames = system.daxl.sheet.getSheetNames(uploadedWorkbook)

#Iterate through the datasets sheet by sheet
for i in range(len(templateTagList)):
	#destinationTag = templateTagList[i]
	destinationName = templateTagList[i].rpartition('/')[-1]
	destinationTag = destinationFolder + '/' + destinationName
	for j in range(len(templateTagList)):
		#Find the matching sheet, get the data, write to the tag
		if sheetNames[j] == destinationName:
			outDataset =  system.daxl.dataset.appendDataset(uploadedWorkbook, inDatasets[j].value, sheetIndex = j, clearOriginal = True)
			system.perspective.print('Writing ' + str(outDataset.getRowCount()) + ' rows to ' + destinationTag)
			system.tag.writeBlocking(destinationTag, outDataset, 1000)