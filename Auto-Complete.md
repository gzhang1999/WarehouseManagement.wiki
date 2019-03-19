Auto Complete is a feature that works with textbox. When user type in portion of the whole string, a dropdown list of possible match will be displayed to let the user choose the matched values. It works in the similar way as google search box.


# Server Side Configuration
The server side configuration is exactly the same as the [[Dropdown List|dropdownList]]. Please refer to [[Dropdown List|dropdownList]] for details

# Client Side Configuration
* The controller needs to be an input text box
* The controller needs to have _**data-autocomplete=true**_
* The controller needs to have _**data-variable='Your-Variable-Name'**_
* * The server code will use the 'variable' to find the configuration that will list all the possible matches based on the user input
* The controller can have _**data-filter-variable='List-Of-Filter-Variable-Name'**_. It is a list of filter of variables names that used to filter the result of the auto complete. Each variable needs to exist in current web page and separated by comma. The controller then will send those filter to server to filter the result for the auto complete
* *  The local cache is also in the format of AUTO-COMPLETE-VARIABLE#FILTER-1=XXXX&FILTER-2=YYYY&FILTER3=ZZZZ

# Server Side Implementation

# Client Side Implementation

