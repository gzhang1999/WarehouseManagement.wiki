When display a code/value type of field in client side, the server normally return the code but it may be better to display the value(or description) in the client. We will use the similar idea of [[Dropdown List|dropdownList]] to get the display of the code from server.

# Server Side Configuration
See [[Dropdown List|dropdownList]]. The client will use the same URL to get the code / description combination.

# Client Side Configuration
The client side configuration is implemented in js/miscellaneous.js, function escapeDisplay. 
```javascription
var escapeDisplay = function(id, variable, code)
```
This function will get the list of possible values from the variable. It them get the description according to the code. Since this is a AJAX call to get the possible values, we will need the id of the control so that we can display the description in the control by the id.

HTML Example:
```html

<td id='shipment-line-state-xxxx'> 
    escapeDisplay("shipment-line-state-xxxx", "shipmentLineState", shipmentLine.state)
</td>
```
