Lookup is a control that has a litter magnifier next to it. Click the magnifier will prompt an modal(bootstrap modal) that shows all the available values along with necessary attributes belong to the value(for example, in order for the user to choose a location,  the lookup modal will show the location id, name, area, size information, or any other information if necessary)
Example:

# Server Side Configuration
* Add record in table **_lookup_textbox_**
* * command: The SQL command that will return all the values. All columns will be displayed at the client
* * enum_class: Not Supported at this moment
* * return_column: When the user chooses any record, the value from the return column will be returned and displayed in the controller that invoke this lookup configuration
* * variable: business ID for this lookup configuration. The client will use the same value to find this configuration.

# Client Side Configuration
* The controller needs to be an input text box
* The controller needs to have _**data-controltype='lookup'**_
* The controller needs to hava _**data-variable='Your-Variable-Name'**_
* * The server code will use the 'variable' to find the configuration that will list all the possible values
* For any other controller that related to this control, you can setup the following configuration so that when the user select one value in the lookup, this controller will be filled with related value as well
* * _**data-lookup='The lookup controller ID'**_
* * _**data-variable="Another_Variable_Name"**_ a variable that exists in the return result of the lookup variable. The value from the result set will be filled into this controller

# Server Side Implementation

# Client Side Implementation


# Note:
* You may need to use a inline form(<form class="form-inline">) instead of a normal bootstrap form to hold the input textbox. Otherwise, you may have layout issue as the magnifier may be in the different row than the textbox, not next to it.
