# Configuration
1. se.gzhang.scm.wms.reporting.service.ReportService.REPORT_TEMPLATE_DIRECTORY = "static/reports": Directory of the report template
2. se.gzhang.scm.wms.reporting.service.ReportService.REPORT_ARCHIVE_DIRECTORY = "D:\\tmp\\reporting\\archive": Directory of the report archive file. 


Follow the steps to develop a jasper report and print from web app

# Step 1: Create a report template
Create a report template either by iReport or by Jasper Report Studio. Compile it to get the *.jasper file and place *.jasper file to _**ReportService.REPORT_TEMPLATE_DIRECTORY**_

# Step 2: Setup the report
Setup the report in table _**report**_

* report_id: System generated ID
* archive_folder:Current Not Used
* description: Your report description
* layout_file: *.jasper file generate in Step 1
* name: Your report name
* report_type: 0 for PDF, 1 for HTML
* save_days: How many days we can save this report in disk before we remove it from the disk.

# Step 3: Setup report trigger point
Setup a report trigger point at table _**report_trigger_point**_

* report_trigger_point_id: System generated ID
* name: Trigger point name. You can print report by call the trigger point(see step 4)
* description: Trigger point description
* report_id: report that will be printed in the trigger point



# Step 4: Print report
use ReportService.printReport(String triggerPointName, Map<String, Object> reprotParameters) to print all the reports that associated with the trigger point. 

Map<String, Object> reprotParameters needs to have the required parameters that defined in the *.jasper report template. It can have values for key: key1 ~ key5. The values will be saved in the report archive table so that we can know the business values associated with this report

example(receiving document for trailer):
```java

    public List<ReportArchive> printReceivingDocument(Trailer trailer)
            throws IOException, SQLException, JRException {
        Map<String, Object> reportParameters = new HashMap<>();
        reportParameters.put("trailerID", trailer.getId());
        reportParameters.put("key1", trailer.getId());
        reportParameters.put("key2", trailer.getTrailerNumber());
        reportParameters.put("key3", trailer.getLicensePlate());
        reportParameters.put("key4", trailer.getDriver());
        reportParameters.put("key5", (trailer.getCarrier() != null ? trailer.getCarrier().getName() : ""));
        return reportService.printReport("RECEIVING_TRAILER_DOCUMENT", reportParameters);
    }
```