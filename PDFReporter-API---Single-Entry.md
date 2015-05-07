# Desktop & Android API
The single point of entry into the PDFReporter library for desktop and Android is the class 

    org.oss.pdfreporter.PdfReporter

## Usage scenarios 

### JSON

    getExporter(DESIGN_REPORT_JSON_CUSTOMERS, "jsondatasource","extra-fonts")
        	    .addSubreport("JsonOrdersReport", "JsonOrdersReport.jasper")
        	    .addJSONParams("yyyy-MM-dd", "#,##0.##", Locale.ENGLISH, Locale.US)
        	    .exportPdf();

### SQL

    getExporter(DESIGN_REPORT_HORIZONTALLIST, "list", "extra-fonts")
		    .setSqlSource(testProvider.databasePath(), SQL_USERNAME, SQL_PASSWORD)
		    .exportPdf();

### XML

    getExporter(DESIGN_REPORT_CDBOOCKLET, "cdbooklet","extra-fonts")
			.setXmlSource(XML_DATA_CDBOOKLET, XPATH_DATA_CDBOOKLET)
			.exportPdf();


### Multilanguage

    getExporter(DESIGN_REPORT_I18N, "i18n")
               .addFillParameter("number", new Double(1234567 + Math.random()))
               .newResourceBundle("test.org.oss.pdfreporter.resourcebundle.i18n", locale)
               .exportPdf();

### Encryption

    getExporter(DESIGN_REPORT_PDFCRYPT, "misc", null)
	.addEncryption(true, "pdfreporter", "reports", IDocument.PERMISSION_COPY | IDocument.PERMISSION_PRINT)
	.exportPdf();

### Resource handling
 
    PdfReporter getExporter(String jrxml, String reportFolder, String extraFolder) {
	RepositoryManager repo = RepositoryManager.getInstance();
	repo.setDefaultResourceFolder(inputPath(JRXML_RESOURCE_FOLDER));
	repo.setDefaulReportFolder(
              inputPath(JRXML_REPORT_FOLDER + RepositoryManager.PATH_DELIMITER + reportFolder));
	if (null != extraFolder) {
	    repo.addExtraReportFolder(
                 inputPath(JRXML_REPORT_FOLDER + RepositoryManager.PATH_DELIMITER + extraFolder));
	}
	repo.addExtraReportFolder(inputPath(XML_DATASOURCE_FOLDER));
	return new PdfReporter(jrxml, outputPath(PDF_OUTPUT_FOLDER), getFilenameFromJrxml(jrxml));
	}


# iOS API (coming soon)