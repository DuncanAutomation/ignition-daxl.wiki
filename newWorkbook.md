# system.daxl.workbook.newWorkbook

$\color{Orange}\Large{\textbf{Description}}$

Creates a new, empty workbook, typically to be downloaded to a Perspective client or save to the Gateway when workbook creation is complete.

***

$\color{Orange}\Large{\textbf{Syntax}}$

```system.daxl.workbook.newWorkbook([numSheets])```

***

$\color{Orange}\Large{\textbf{Parameters}}$

|Type     |Parameter    |Description                                                                 |
| ------- | ----------- | ---------------------------------------------------------------------------|
| Int     | numSheets   | Optional. Number of sheets to be added on creation. Default is 0.

***

$\color{Orange}\Large{\textbf{Returns}}$

**XSSFWorkbook** - High level representation of a .xlsx workbook. This is the first object most users will construct whether they are reading or writing a workbook. It is also the top level object for creating new sheets/etc.

***

$\color{Orange}\Large{\textbf{Scope}}$

Gateway, Perspective Session

***

$\color{Orange}\Large{\textbf{Code Examples}}$

		#Create a new workbook
		myWorkbook = system.daxl.workbook.newWorkbook()
		#Do something with it, get a downlaodable file back
		#dataset = self.view.getChild("root").custom.dataset_1
		dataset = self.view.getChild("root").custom.uploadDataset
		byteArrayInputStream = daxlDemoScript.doSomethingWithNewWorkbook(myWorkbook,dataset,True)
		if byteArrayInputStream != None:
			#Download the file to the Perspective cloent
			filename = 'newDoSomthingDownload_' + str(system.date.format(system.date.now(),"yyyyMMddHHmmss")) + '.xlsx'
			system.perspective.download(filename,byteArrayInputStream)