Global variables can be accessible from any webpage.

Available variable

* warehouse_id: Current login warehouse's ID
* warehouse_name: Current login warehouse's name
* [[current login user|Get current login user]]

# Server Implementation
All global variables will be saved in session so they are use user specific.

# Server Implementation
You can always get / set the global variable by
* request.getSession().setAttribute("variableName", "variableValue");
* request.getSession().getAttribute("variableName");

# Client Implementation
You can always use thymeleaf th:text="${session.variableName}" to get the String representation of the variable.

# Variables
## Warehouse ID and Name
In single warehouse environment, the warehouse id is already set to the only one warehouse. In multiple warehouses environment, the user has to choose the warehouse during login. 
Once login, the warehouse id can be accessible from any web page and will be kept the same until the user logoff

### Client Implementation
<div th:text="${session.warehouse_id}" ></div>
<div th:text="${session.warehouse_name}" ></div>