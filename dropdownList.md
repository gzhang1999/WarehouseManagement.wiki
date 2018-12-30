In this project, we allow the client to create a dropdown list with options generated from server side repository(defined by database)

# Server Side Configuration
* Define the meta data in table _**dropdown_list**_
* * allow_blank: whether we will add a blank option as the first option
* * command: command to retrieve data for the options. it needs to have following columns
* * * id: normally the client sort the options based on the sequence of id
* * * value: option's value
* * * text: option's display
* * * dropdownlist_id: Not used at this moment
* * variable: client's variable which will use this dropdown list configuration
* * * We will define the dropdown list controller as <select class="form-control"  id="XXXX" name="XXXX" _**data-variable="variable"**_></select>
* * enum_class: Works in similar way as the 'command' column. We can get the options either from a SQL command, or a Enum. If the options are from enum, then all possible values of the enum will be returned. 
* * * In order to make a enum class as a source of dropdown list, the enum needs to implements EnumWithDescription<String>. Then we can define the enum with an description and get the description by ENUM_NAME.getDescription()
* * * The enum value will come the option's value and the description will become the option's display
* * * Example: 
```java
    public enum TrailerState implements EnumWithDescription<String>{
        EXPECTED("Expected"),    // State before the trailer arrive
        CHECKED_IN("Checked In"),  // State when the trailer arrived, before start loading / unloadind
        PROCESSING("Processing"),  // loading / unloading the trailer
        CLOSED("Closed"),      // close the trailer to move to the yard or dispatch to the destination
        DISPATCHED("Dispatched"),  // Dispatched to the destination
        VOID("Void");         // Trailer is not valid any more

        private String description;

        private TrailerState(String description) {
            this.description = description;
        }

        @Override
        public String getDescription(){
            return description;
        }
    }

```
* Define the options in table _**dropdown_options**_
** For some dropdown list that not suitable for SQL command nor enum class(like inventory status), we can leave the _command _and _enum _fields in table _**dropdown_list**_ empty. Instead, we can define all the possible options in table _**dropdown_options**_ with _value _and _text_. Dropdownlist_id field is a foreign key to _**dropdown_list**_

# Client Side Configuration
Once you have setup the data source in the server side, you can setup the dropdown list in the client side as simple as one line code
<select class="form-control"  id="XXXX" name="XXXX" **data-variable**="VARIABLE" **data-selected-option**="SELECTED-VALUE"></select>
* data-variable: used to retrieve the data from server. Should be same as _**dropdown_list**_.variable
* data-selected-option: Selected option when initial the dropdown list. Optional. If this attribute is empty, then the first option(may be an blank option) will be selected.

# Server Side Implementation
Refer to se.gzhang.scm.wms.framework.controls.service.DropdownListService

# Client Side Implementation
Refer to /js/control/webpage_controller_init.js, loadDropdownList() function

# Internationalisation
It will use the client size i18n solution to load the localized message. The key in the json file is "dropdown.variableName.value". If it can't find the entry, it will use the text without any localization
