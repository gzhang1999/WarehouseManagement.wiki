Error will be implemented by error code

# Server
## se.gzhang.scm.wms.exception.GenericException
This is a base class for exception. 
```java
    throw new GenericException(code, message);
```
while code is a integer identical for each exception. message stands for the error message
```java
    try {
        // any statement
        return new WebServiceResponseWrapper<Pick>(0, "", pick);
    }
    catch (GenericException ex) {
        return WebServiceResponseWrapper.raiseError(ex.getCode(), ex.getMessage());
    }
```
# Client
```javascript
$.ajax({url : url})
 .done(function(res) {
      if (res.status == 0) {
          // Do something usefull
      }
      else {
          // res.code: the error code
          // res.message: the error message
          // displayFailMessage will display the error message in the 'fail' format
          // the client framework will try to get "message." + res.code to get the localized
          // message. If there's no such message by i18n framework, the client will display 
          // res.message, which normally in English
          displayFailMessage(res.message, res.code);
      }
 });
```

# Error Code
[[Error Code|Error Code]]