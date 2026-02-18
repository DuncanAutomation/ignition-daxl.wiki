The Workbook is the core object of any spreadsheet function. The daxl workbook tools are used for creating new workbooks, opening and saving workbooks, and uploading and downloading workbooks from a Perspective Web Client.

The following is a list of functions available in the system.daxl.workbook script tool:

### [newWorkbook](./newWorkbook)

Creates a new, empty workbook, typically to be downloaded to a Perspective client or save to the Gateway when workbook creation is complete. Returns XSSFWORKBOOK.

### [uploadWorkbook](./uploadWorkbook)

Opens a workbook from a byte array, usually provided from the Perspective File Upload component, typically by utilizing the event.file.getBytes() method in the onActionPerformed event. Most useful in converting spreadsheet cell data to datasets utilizing system.daxl.dataset.* functions. Returns XSSFWORKBOOK.

### [openWorkbook](./openWorkbook)

Opens a workbook from a file, typically on the Gateway or a location accessible from the Gateway. This is a Gateway scoped function, thus the file should be located and accessible on the Gateway to use this method. Most useful for loading a pre-populated spreadsheet for loading of additional data. Returns XSSFWORKBOOK.

The openWorkbook function must be utilized to open, edit, and save existing workbooks. Utilize the event.file.copyTo(filePath) from the Perspective File Upload component to copy the file to the gateway, then open the file with this function.

### [downloadWorkbook](./downloadWorkbook)

Converts a workbook to a ByteArrayInputStream for use with system.perspective.download for saving to a Perspective client. Typically used after the creation of a new workbook, this conversion is required before calling system.perspective.download() function. Returns ByteArrayInputStream.

### [saveWorkbook](./saveWorkbook)

Saves a workbook to file, typically on the Gateway or a location accessible from the Gateway. This is a Gateway scoped function, thus the file location should be accessible on the Gateway to use this method. Use system.daxl.workbook.downloadWorkbook for downloading to a Perspective client. 