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

To include logo into the **report parameter imagePath** [2] is introduced to provide location for all images. This parameter is used in the **Image Expression** of the image object to specify what picture would be shown.

### Representing of data
To represent data in the report new **Fields** [3] should be added, same is applicable to the subreports. 
Field should be of String type as all formatting would be done in TG. Names are case sensitive! 
Better to use same rules as in TG when naming variables here and make sure when you provide real data in TG you are using correct names.

**Page Footer** [4] contains some useful examples that some times are necessary when designing report: todays date/time and page numbering.

### Development of sub report 

[[jasper_images/SimpleSubreport.png]]

[[jasper_images/ReportWithSubreport.png]]



