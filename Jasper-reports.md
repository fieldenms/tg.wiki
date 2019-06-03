Here you will learn how to create Jasper report.

### Tools

To develop Jasper report for TG based projects **Jaspersoft iReport Designer 4.7.1** should be used.

### Templates

There are two types of reports: 
* simple report (all data is gathered from one or few entities and is simply presented)
* more complex report; such report will contain one or more subreports (in this case data usually is presented as lines, with header and grid on the background)

Usually some sort of logo is presented in the report.

For example for TGPSA project Fielden's logo is stored at the following place:
C:\work\tgpsa\tgpsa\tgpsa-web-server\src\main\resources\report_templates\images\logo.png

Two templates were created for TGPSA project: SimpleReportWithLogo.jrxml and ReportWithSubreport.jrxml to simplify the report development.

[[jasper_images/SimpleReportWithLogo.png]]

Three report styles [1] are introduced: reportStyle, reportBoldStyle and reportStyleArialBlack and used in both report and subreport.

Style reportStyleArialBlack is used for Report Title only.

Style reportBoldStyle is used for labeling of data. Word **Description** in report or column headers: **Item No**, **Description**, **Amount** in the subreport are using this style.

Style reportStyle is used for data fields.

To include logo into the report parameter imagePath [2] is introduced to provide its location. This parameter is used in the Image Expression of image object.


[[jasper_images/SimpleSubreport.png]]

[[jasper_images/ReportWithSubreport.png]]



