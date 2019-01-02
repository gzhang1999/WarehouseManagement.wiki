# Configuration
1. se.gzhang.scm.wms.reporting.service.ReportService.REPORT_TEMPLATE_DIRECTORY = "static/reports": Directory of the report template
2. se.gzhang.scm.wms.reporting.service.ReportService.REPORT_ARCHIVE_DIRECTORY = "D:\\tmp\\reporting\\archive": Directory of the report archive file. 


Follow the steps to develop a jasper report and print from web app

# Step 1: Create a report template
Create a report template either by iReport or by Jasper Report Studio. Compile it to get the *.jasper file and place *.jasper file to _**ReportService.REPORT_TEMPLATE_DIRECTORY**_

# Step 2: Setup the report
Setup the report in table _**report**_

|report_id|archive_folder|description|layout_file|name|report_type|save_days|
|---|---|---|---|---|---|---|
|999999|Current Not Used|Report Description|YYYYYY.jasper|Your Report Name| 0: PDF, 1: HTML| How many days we can save this report in disk before we remove it|

# Step 2: Setup report trigger point
Setup a report trigger point at table _**report_trigger_point**_

|report_trigger_point_id|name|description|report_id|
|---|---|---|---|
|999999|XXXXXX|Descriptions|YYYYYY|


# Step 3