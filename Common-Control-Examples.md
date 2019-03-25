In this page, we will list several commonly used control. It is highly suggested that you will follow the examples as best practice

# Area
area will be a [[Dropdown List|dropdownList]] contains either all areas or areas meets certain criteria
## Dropdown list - all areas
```
<select class="form-control" id="editInventoryModalAreaName" data-variable="area"></select>
```

# Location
Location can be a [[Lookup|Lookup]] or [[Auto Complete|Auto Complete]] or. Due to the limit of the bootstrap, it is not easy to add a [[Lookup|Lookup]] controller in a bootstrap modal. Hence if you need a location controller in the popup modal form, always use [[Auto Complete|Auto Complete]]
## Lookup
TO-DO

## Auto Complete
It is always true that the warehouse may have hundreds of thousands of location and it is very time consuming to load all the possible value. Hence we suggest that whenever you want to add a location control in the web page, always have a area control and filter the location by area
```html
<input type="text" class="form-control" id="xxxxxx" data-autocomplete=true
    data-variable="location" data-filter-variable="area-control-id" required>
```
The area control need to have a name = 'area_id'
```html
<select class="form-control" id="editInventoryModalAreaName" 
    name="area_id" data-variable="area"></select>
```
# Item
Item is suggested to be a look up as there may be hundreds of thousands items in the system. Auto complete may still work but may cause performance issue.
## Lookup
```html
<input type="text" class="form-control" id="itemName" name="name"  data-controltype='lookup' data-variable='item'>
```