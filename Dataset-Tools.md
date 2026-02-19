The DAXL Dataset tools are used for bulk movement of data in any direction utilizing the Ignition DATASET object.

The following is a list of functions available in the system.daxl.dataset script tool:

### [datasetToSheet](./datasetToSheet)

Copies a dataset to a sheet in the workbook. Returns WORKBOOK.

### [datasetFromSheet](./datasetFromSheet)

Copies data from a sheet in a workbook and stores it in a dataset. Makes an attempt to determine the column datatype from the individual cells in the sheet. Returns DATASET.

### [appendDataset](./appendDataset)

Copies data from a sheet in a workbook and stores it in a predefined dataset template, such as a dataset tag or dataset session prop. Number of columns and column datatypes are determined by the supplied template, which results in a more predictable outcome as opposed to relying on the spreadsheet datatypes and column count. Returns DATASET.