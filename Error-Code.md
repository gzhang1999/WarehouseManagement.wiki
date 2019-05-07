To support error message displayed in localization language, we will use the concept of error code, so that the error message can be defined in a separate file for every language. 

For example, for Chinese error message, the display message will be defined in /js/control/message_CN.json, with key = "message.code"(for example, "message.10000":"这里是错误描述")

# Error Code
We will always start with sd, stands for StandProduct, then following by a meaningful message. Current(5/7/2019) we don't support parameter in the message; 

[[Error Code - Chinese|Error Code - Chinese]]

| Error Code  | Message |
| ------------- | ------------- |
| sd.PickException.NotValidStateForCancel  | Can't cancel the pick, as the pick is not in the right state |