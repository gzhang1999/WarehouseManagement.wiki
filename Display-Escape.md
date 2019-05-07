When display a code/value type of field in client side, the server normally return the code but it may be better to display the value(or description) in the client. We will use the similar idea of [[Dropdown List|dropdownList]] to get the display of the code from server.

# Server Side Configuration
See [[Dropdown List|dropdownList]]. The client will use the same URL to get the code / description combination.

# Client Side Configuration
The client side configuration is implemented in js/miscellaneous.js, function escapeDisplay. 
```javascription
var escapeDisplays = function()
```

This function will loop all the controls that have **_data-escapedisplay=true_** and get all the possible data list(key value pair list) by the 
_**data-variable='shipmentLineState'**_ . Then comparing with the actual value of the control(get by control.html()). If the value matches with one key, display the value.

HTML Example:
```html

<td id='shipment-line-state-xxxx' data-escapedisplay=true data-variable='shipmentLineState'> 
</td>
```
