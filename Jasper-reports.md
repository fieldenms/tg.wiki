Here you will learn how to create Jasper report, include it into TG based application, produce PDF file, presented it for printing or email it as attachment.

# Development of Jasper reports
## Tools

To develop Jasper report for TG based projects **Jaspersoft iReport Designer 4.7.1** should be used.

## Templates

There are two types of reports: 
* simple report (all data is gathered from one or few entities and is simply presented)
* more complex report; such report will contain one or more subreports (in this case data usually is presented as lines, with header and grid on the background)

Usually some sort of logo is presented in the report.

For example for TGPSA project Fielden's logo is stored at the following place:
C:\work\tgpsa\tgpsa\tgpsa-web-server\src\main\resources\report_templates\images\logo.png

Two templates were created for TGPSA project: SimpleReportWithLogo.jrxml and ReportWithSubreport.jrxml to simplify process of developing reports. This templates are located at C:\work\tgpsa\tgpsa\tgpsa-web-server\src\main\resources\report_templates\.

### Report Styles
Three report styles [1] are introduced: reportStyle, reportBoldStyle and reportStyleArialBlack, which and used in both report and subreport.

Style reportStyleArialBlack is used for Report Title only.

Style reportBoldStyle is used for labeling of data. Word **Description** in report or column headers: **Item No**, **Description**, **Amount** in the subreport are using this style.

Style reportStyle is used for data fields.

[[jasper_images/SimpleReportWithLogo.png]]

### Images

To include logo into the report the **report parameter imagePath** [2] is introduced to provide location for all images. This parameter is used in the **Image Expression** of the image object to specify what picture would be shown.

### Representing of data
To represent data in the report new **Fields** [3] should be added, same is applicable to the subreports. 
Field should be of String type as all formatting would be done in TG. Names are case sensitive! 
Better to use same rules as in TG when naming variables here and make sure when you provide real data in TG you are using correct names.

**Page Footer** [4] contains some useful examples which are some times necessary when designing report: today's date/time and page numbering.

### Development of subreport 
Subreport usually contains two sections: **Column Header** and **Details**. 

[[jasper_images/SimpleSubreport.png]]

It should contain same **Styles** [1] for consistency with a main report.
Please specify meaningful name into the **Report name** [2] and **Page size** [3] should be size of the area used in the report by subreport, this is especially important when you have few subreports! Job Pack for TG GAMS is good example when 5 subreports are presented one after another.

**Subreport has to be compiled** and as result the SimpleSubreport.jasper will be created. This jasper file has to be committed and released to the client. TG based application will be looking for this jasper file for subreport as only main report could be compiled in the run time.   

To generate jasper file simply press **Preview** option in the design.

### Including subreport into the main report

Two additional parameters are introduced: **subreport** and **subreportData** [1].

[[jasper_images/ReportWithSubreport.png]]

Object **Subreport** [2] is added into the **Details** section, also some rectangles to represent grid on the background.

Some properties of subreport object are very important. 

For example **Width** and **Height** [2] should correspond to Page size of the subreport.
**Subreport Expression** and **Data Source Expression** [2] should point to our additional parameters subreport and subreportData.     

# How to include jasper report into TG based application
Lets use **Tax Invoice** report from the TGPSA project as example. 

InvoiceReport.jrxml was designed (it contains subreport InvoiceLinesSubreport.jrxml) by taking templates described above as base during development. 

[[jasper_images/InvoiceLinesSubreport.png]]
[[jasper_images/InvoiceReport.png]]


Next step is to create java class that will collect all necessary data, provide it to the jasper report and compile it into PDF file.

[[jasper_images/InvoiceReportJavaClass.png]]

`InvoiceReport.java` was created in `tgpsa-pojo-bl\src\main\java\fielden\project\reports\`.

This class has a `public method reportAsPdf(final InvoiceHeader invoiceHeader, final IInvoiceLine coInvoiceLine)`, which does all necessary steps.

```Java
    public byte[] reportAsPdf(final InvoiceHeader invoiceHeader, final IInvoiceLine coInvoiceLine) throws JRException {
        // retrieve all necessary data using provided invoiceHeader
        final List<Map<String, ?>> data = new ArrayList<>();
        data.add(createInvoiceHeader(invoiceHeader));

        // creating data source for lines sub report
        final List<EntityAggregates> lines = aggregateLines(invoiceHeader, coInvoiceLine);
        final JRRewindableDataSource jrsLines = new EntityAggregatesReportSource(lines.toArray(new EntityAggregates[] {}), subreportProps);

        final JasperReport report = JasperCompileManager.compileReport(reportTemplatePath);
        addPdfFontsToStyles(report.getStyles());

        // filling report template with data and parameters
        final JRMapCollectionDataSource dataSource = new JRMapCollectionDataSource(data);

        final Map<String, Object> params = new HashMap<>();
        params.put("imagePath", reportImagePath);
        params.put("subReport", subreportTemplatePath);
        params.put("subReportData", jrsLines);

        final JasperPrint print = JasperFillManager.fillReport(report, params, dataSource);

        // exporting to PDF file as byte array
        final JRPdfExporter exporter = new JRPdfExporter();
        exporter.setParameter(JRExporterParameter.CHARACTER_ENCODING, "UTF-8");

        final ByteArrayOutputStream outputStream = new ByteArrayOutputStream();
        exporter.setParameter(JRExporterParameter.JASPER_PRINT, print);
        exporter.setParameter(JRExporterParameter.OUTPUT_STREAM, outputStream);
        // will automatically also show "Print" dialog upon opening
        exporter.setParameter(JRPdfExporterParameter.PDF_JAVASCRIPT, "this.print();");
        exporter.exportReport();

        return outputStream.toByteArray();
    }
 ```
Method `createInvoiceHeader(invoiceHeader)` retrieves all necessary data for main report using provided `invoiceHeader`.

Method `aggregateLines(invoiceHeader, coInvoiceLine)` retrieves all necessary data for subreport,  produces `List<EntityAggregates>` that is transformed into the `JRRewindableDataSource`.

After that main report is compiled, three report styles are included, data is provided for additional parameters:  
imagePath, subReport and subReportData.

JasperFillManager and JRPdfExporter taking care of the rest functionality:  filling report and producing output as PDF file.

# How to produce PDF file and presented it for printing

Usually action has to be created to trigger report creation and printing process.
 
In this particular case already existing `InvoiceApprovalAction` was used and extended with printing functionality (as invoice approval triggers Tax Invoice print out by design). 

Three additional properties `mime`, `fileName` and `data` were added to the `InvoiceApprovalAction` entity.

```public class InvoiceApprovalAction extends AbstractFunctionalEntityWithCentreContext<String>

    // the following 3 properties pertain to the creation of the PDF representation of the invoice
    @IsProperty
    @Readonly
    @Title(value = "MIME", desc = "File MIME Type.")
    private String mime; // application/pdf, application/vnd.ms-excel, text/plain, text/html

    @IsProperty
    @Title(value = "File Name", desc = "The name of file that Invoice report will produce. For eg. InvoiceNo_002161.pdf.")
    private String fileName;

    @IsProperty
    @Title(value = "Data", desc = "Raw binary data that was produced by Jasper report and needs to be persisted.")
    private byte[] data;
```

Value for mine property is provided in the `new_()` method.

```
@Override
    public InvoiceApprovalAction new_() {
        return super.new_().setMime("PDF");
    }
```

Value for fileName property is provided in the producer.

```
            final String fileName = "InvoiceNo_" + invoiceHeader.getKey() + ".pdf";

            entity.beginInitialising();
            entity.setFileName(fileName);
            entity.endInitialising();
```

While property data will contain outcome from Jasper report generation, which is done in the `save()` method.

```
        // lets generate report as PDF file with fileName
        try {
            final byte[] reportOutputStream = new InvoiceReport().reportAsPdf(invoiceHeader, co(InvoiceLine.class));
            entity.setData(reportOutputStream);
        } catch (final JRException e) {
            throw Result.asRuntime(e);
        }

```

Now to present this generated PDF file to the user for review and printing the post action for this `InvoiceApprovalAction` should be modified and new FileSaverPostAction() used.

```
        final EntityActionConfig approvalAction = action(InvoiceApprovalAction.class)
                .withContext(context().withSelectionCrit().withSelectedEntities().build())
                .postActionSuccess(new FileSaverPostAction())
                .icon("icons:check-circle")
                .withStyle(CUSTOM_ACTION_COLOUR)
                .shortDesc("Approve selected Invoice")
                .longDesc("Approve selected Invoice")
                .build();
```


Jasper related dependencies have to be included into pom files.

All fonts used during report development should be included in the tgpsa-dao\pom.xml for testing purposes and tgpsa\tgpsa-web-server\pom.xml for production release.

```<dependency>
			<groupId>fielden</groupId>
			<artifactId>jasper-fonts</artifactId>
			<classifier>ariblk</classifier>
			<version>1.0</version>
		</dependency>
		<dependency>
			<groupId>fielden</groupId>
			<artifactId>jasper-fonts</artifactId>
			<classifier>calibri</classifier>
			<version>1.0</version>
		</dependency>
		<dependency>
			<groupId>fielden</groupId>
			<artifactId>jasper-fonts</artifactId>
			<classifier>times</classifier>
			<version>1.0</version>
		</dependency>
		<dependency>
			<groupId>fielden</groupId>
			<artifactId>jasper-fonts</artifactId>
			<classifier>wingding</classifier>
			<version>1.0</version>
		</dependency>

```
tgpsa\tgpsa-web-server\pom.xml should also contain instructions on coping of jasper reports.

```
<execution>
                        <id>copy-jasper-reports</id>
                        <phase>package</phase>
                        <goals>
                            <goal>copy-resources</goal>
                        </goals>
                        <configuration>
                            <encoding>UTF-8</encoding>
                            <outputDirectory>${staging.dir}/deployment/report_templates</outputDirectory>
                            <resources>
                                <resource>
                                    <directory>${project.build.directory}/report_templates</directory>
                                    <includes>
                                       <include>**/*</include>
                                    </includes>
                                </resource>
                            </resources>
                        </configuration>
                    </execution>
```

Sometimes SVG pictures have to be used and rendered (see ElectricalSafetyCertificate.jrxml from TTGAMS project as example). In this case Batik bridge is required to render SVG in JasperReports and should be introduced as dependency in the tgpsa-pojo-bl\pom.xml.

```
<dependency>
			<groupId>org.apache.xmlgraphics</groupId>
			<artifactId>batik-bridge</artifactId>
			<version>1.7</version>
		</dependency>
```






