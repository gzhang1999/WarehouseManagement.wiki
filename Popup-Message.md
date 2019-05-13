Use the following javascript function to show popup message as long as state message to inform the end user

# Popup message
```javascript
    promptSuccessMessage(message);
    promptFailMessage(message, 2000);
    promptWarningMessage(message);
    promptInfoMessage(message);
```javascript

different type message will be displayed in different background color. All of them can accept 2 parameters. The first one is the message to be displayed. The second one is optional, it is the milliseconds that the popup form will be displayed before it is disappeared automatically.

# State message
state message will be displayed at the bottom of the page
```javascript
    displayStateMessageAtBottom(message);
```javascript

The state message will be always 'on' until the next state message override the previous one

# display both(with I18N translator)

```javascript
displaySuccessMessage(message, messageID);
displayFailMessage(message, messageID);
displayWarningMessage(message, messageID);
displayInfoMessage(message, messageID);
```javascript

All of them will try to find the i18n translation by messageID, from /js/control/message_XX.json, by key:message.messageID(For example, if the messageID is A.B.C, then the key is message.A.B.C). If no such entry exists, then it will display the message. Parameter messageID is optional.
