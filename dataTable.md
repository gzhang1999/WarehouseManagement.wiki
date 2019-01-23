Data Table is a place to display information in a table(or grid) format. We adopt DataTables([DataTables](https://datatables.net/)) to create the table

In this project, we allow the client to create a dropdown list with options generated from server side repository(defined by database)

# Server Side Configuration
No specific configuration needs to be done in the server side

# Client Side Configuration
In the client, you just need to create a normal table with certain class

Sample Code

```html
<table id="xxxx" class="table table-striped table-bordered display nowrap" style="width:100%" data-tabletype="datatable" data-init="true" data-scrollx="true">
    <thead>
        <!-- Setup the header -->
        <tr>
            <td>...</td>
            <td>...</td>
            <td>...</td>
            <td>...</td>
        </tr>
    </thead>
    <tbody>
        <!-- Fill in the content -->
        <tr>
            <td>...</td>
            <td>...</td>
            <td>...</td>
            <td>...</td>
        </tr>
        <tr>
            <td>...</td>
            <td>...</td>
            <td>...</td>
            <td>...</td>
        </tr>
    </tbody>
</table>

```

Customized data attribute

* data-tabletype="datatable": fixed value, must setup to use the 3rd party datatables for this table
* data-init="true": whether to initialize this datatable when the page is loaded. Normally this is setup to true
* data-scrollX="true": whether to add an horizontal scroll bar when the total width exceed the screen 

# Server Side Implementation
N/A

# Client Side Implementation
The tables are initialized in /js/control/webpage_controller_init.js / initDataTable() function. It will read the custmoized data attribute and initialize the table accordingly.

# Known Issues
Please refer to [[DataTable Known Issues|DataTable Known Issues]] to learn all the known issues when using datatable in this project and how to fix them


