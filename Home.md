
<h2 class="wsite-content-title" style="text-align:center;"><strong><font size="5">DAXL: The <u>D</u>uncan <u>A</u>utomation <u>XL</u>&nbsp;Spreadsheet Tool</font></strong><br /><font size="6"><span>&#65279;</span><span>&#65279;</span></font><br></h2>

<div><div style="height: 40px; overflow: hidden; width: 100%;"></div>
<hr class="styled-hr" style="width:100%;"></hr>
<div style="height: 40px; overflow: hidden; width: 100%;"></div></div>

<div class="paragraph"><strong><font size="4">Professional Spreadsheet Integration for Ignition by Inductive Automation</font></strong><br /><br /><font size="4">Bridging the gap between the plant floor and the front office shouldn't mean wrestling with complex Java libraries. <strong>DAXL (Duncan Automation XL Spreadsheet Tool)</strong> is a purpose-built module for Ignition that brings robust Excel and CSV manipulation into the Jython scripting environment.</font><br /><br /><font size="4">Built on the industry-standard <strong>Apache POI</strong> framework, DAXL provides a reliable, structured way to integrate spreadsheet data into your SCADA projects without the boilerplate overhead of manual library management.</font><br /><br /></div>

<div><div style="height: 20px; overflow: hidden; width: 100%;"></div>
<hr class="styled-hr" style="width:100%;"></hr>
<div style="height: 20px; overflow: hidden; width: 100%;"></div></div>

<div class="paragraph"><strong><font size="4">Built for the Ignition Developer</font></strong><br /><br /><font size="4">Integrating spreadsheets into a live industrial environment requires more than just a "save" button. DAXL provides the granular control needed for production-grade scripts:</font><br /><br /><ul><li><font size="4"><strong>Native Apache POI Support:</strong> Fully compatible with .xlsx and .xls formats. If Apache POI can build it, DAXL can handle it&mdash;from multi-sheet workbooks to specific cell formatting.</font><br></li><li><font size="4"><strong>Structured Jython Toolset:</strong> DAXL adds a dedicated suite of functions to the system.dast scope, making your scripts more readable, maintainable, and easier for other integrators to follow.</font><br></li><li><font size="4"><strong>Bidirectional Data Translation:</strong></font><ul><li><font size="4"><strong>From Spreadsheet to SCADA:</strong> Efficiently parse complex workbooks and map data directly into Ignition Datasets for use in Perspective, Vision, or SQL updates.</font></li><li><font size="4"><strong>From SCADA to Spreadsheet:</strong> Extract data from your tags, databases, or UI components and compile them into professional-grade spreadsheets for external stakeholders.</font></li></ul></li><li><font size="4"><strong>Environment Compatibility:</strong> Designed to function seamlessly across the Gateway, Designer, and Client scopes, ensuring your reporting and data-entry logic works exactly where you need it.</font><br /><br /></li></ul></div>

<div class="wsite-spacer" style="height:14px;"></div>

<div><div class="wsite-multicol"><div class="wsite-multicol-table-wrap" style="margin:0 -15px;">
	<table class="wsite-multicol-table">
		<tbody class="wsite-multicol-tbody">
			<tr class="wsite-multicol-tr">
				<td class="wsite-multicol-col" style="width:50%; padding:0 15px;">
					
						

<h2 class="wsite-content-title" style="text-align:left;"><font size="4" style="font-weight:normal">Workbook Tools</font></h2>

<div class="paragraph" style="text-align:left;"><ul><li>system.daxl.workbook.uploadWorkbook<br></li><li>system.daxl.workbook.downloadWorkbook<br></li><li>system.daxl.workbook.openWorkbook<br></li><li>system.daxl.workbook.saveWorkbook<br></li><li>system.daxl.workbook.newWorkbook<br></li></ul></div>

<div class="wsite-spacer" style="height:22px;"></div>

<h2 class="wsite-content-title" style="text-align:left;"><font size="4">Sheet Tools</font><br></h2>

<div class="paragraph" style="text-align:left;"><ul><li>system.daxl.sheet.getSheetCount<br></li><li>system.daxl.sheet.getSheetNames<br></li><li>system.daxl.sheet.appendSheet<br></li><li>system.daxl.sheet.insertSheet<br></li><li>system.daxl.sheet.copySheet<br></li><li>system.daxl.sheet.moveSheet<br></li><li>system.daxl.sheet.renameSheet<br></li><li>system.daxl.sheet.deleteSheet<br></li></ul></div>

<div class="wsite-spacer" style="height:50px;"></div>


					
				</td>				<td class="wsite-multicol-col" style="width:50%; padding:0 15px;">
					
						

<h2 class="wsite-content-title" style="text-align:left;"><font size="4">Dataset Tools</font><br></h2>

<div class="paragraph" style="text-align:left;"><ul><li>system.daxl.dataset.datasetToSheet<br></li><li>system.daxl.dataset.datasetFromSheet<br></li><li>system.daxl.dataset.datasetAppendFromSheet</li></ul></div>

<div class="wsite-spacer" style="height:52px;"></div>

<h2 class="wsite-content-title" style="text-align:left;"><span style="font-weight:normal"><font size="4">Content Tools</font></span></h2>

<div class="paragraph" style="text-align:left;"><ul><li>system.daxl.content.appendRow</li><li>system.daxl.content.insertRow</li><li>system.daxl.content.getCell</li><li>system.daxl.content.setCell</li><li>system.daxl.content.*</li></ul></div>


					
				</td>			</tr>
		</tbody>
	</table>
</div></div></div>


					
				</td>				<td class="wsite-multicol-col" style="width:9.1936312275295%; padding:0 10px;">
					
						

<div class="wsite-spacer" style="height:50px;"></div>


					
				</td>			</tr>
		</tbody>
	</table>
</div></div></div>

<div><div class="wsite-multicol"><div class="wsite-multicol-table-wrap" style="margin:0 -10px;">
	<table class="wsite-multicol-table">
		<tbody class="wsite-multicol-tbody">
			<tr class="wsite-multicol-tr">
				<td class="wsite-multicol-col" style="width:9.5952262874328%; padding:0 10px;">
					
						

<div class="wsite-spacer" style="height:26px;"></div>


					
				</td>				<td class="wsite-multicol-col" style="width:80.801905578382%; padding:0 10px;">
					
						

<div class="wsite-spacer" style="height:27px;"></div>

<div class="paragraph" style="text-align:left;"><font size="4"><strong>Engineered for Reliability</strong></font><br /><br /><font size="4">Don't waste billable hours debugging raw Java file streams or managing external .jar files. DAXL provides a stable, supported framework that lets you focus on the logic of your application rather than the mechanics of the file format.</font><br /><br /></div>

