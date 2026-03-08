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
#This example queries a US Census database and populates individual sheets by state and county
#Create a new workbook
myWorkbook = system.daxl.workbook.newWorkbook()

#Create a base query gets a list of states and counties in our database.
#The results of this query will become the list of sheets
query = '''
	SELECT state, county 
	FROM census2020.vtd 
	GROUP BY state, county 
	ORDER BY state, county
	'''
sheetlist = system.db.runPrepQuery(query)


for row in sheetlist:
	#For every row in the list of sheets
	#run a nested query to get the district data for each county
	#append a new sheet, and add the data
	state = row[0]
	county = row[1]
	args = [state, county]
	query = '''
		SELECT state as "State"
			, county as "County"
			, geoid20 as "District ID"
			, pop as "Total Population"
			, pop_white as "White"
			, pop_black  as "Black"
			, pop_aian as "American Indian"
			, pop_asian as "Asian"
			, pop_hisp as "Hispanic"
			, pop_nhpi as "Native Hawaiian or Pacific Islander" 
			, pop_two as "Two or More Races" 
			, pop_other as "Other" 
		FROM census2020.vtd 
		WHERE state = ?
			AND county = ?
		ORDER BY pop DESC
	'''
	sheetData = system.db.runPrepQuery(query,args)
	
	#Append the sheet and write the data
	sheetName = state + " - " + county
	myWorkbook = system.daxl.sheet.appendSheet(myWorkbook,sheetName)
	sheetIndex = system.daxl.sheet.getSheetCount(myWorkbook) - 1
	myWorkbook = system.daxl.dataset.datasetToSheet(myWorkbook, sheetData, sheetIndex)

#Finished building the workbook
#Convert the workbook to byteArray to download to the client
byteArrayInputStream = system.daxl.workbook.downloadWorkbook(myWorkbook)

#Download the file to the Perspective client
if byteArrayInputStream != None:
	filename = 'populations by county.xlsx'
	system.perspective.download(filename,byteArrayInputStream)
```