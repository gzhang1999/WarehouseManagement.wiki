Auto Complete is a feature that works with textbox. When user type in portion of the whole string, a dropdown list of possible match will be displayed to let the user choose the matched values. It works in the similar way as google search box.


# Server Side Configuration
The server side configuration is exactly the same as the [[Dropdown List|dropdownList]]. Please refer to [[Dropdown List|dropdownList]] for details

# Client Side Configuration
* The controller needs to be an input text box
* The controller needs to have _**data-autocomplete=true**_
* The controller needs to hava _**data-variable='Your-Variable-Name'**_
* * The server code will use the 'variable' to find the configuration that will list all the possible matches based on the user input

# Server Side Implementation

# Client Side Implementation

