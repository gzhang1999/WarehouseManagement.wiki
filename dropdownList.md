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

# Client Side Configuration

# Server Side Implementation

# Client Side Implementation

