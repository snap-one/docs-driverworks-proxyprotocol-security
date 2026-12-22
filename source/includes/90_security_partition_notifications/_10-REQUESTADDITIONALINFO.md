## REQUEST\_ADDITIONAL\_INFO

This notification allows two-way communication with the keypad.  This command will cause Navigator to bring up the keypad screen with the prompt string.  After the user types in something on the keypad, it will be returned to the driver through the ADDITIONAL\_INFO command.


| Parameter      | Type | Description |
| -------------- | ---- | ----------- |
| PROMPT         | STR  | The prompt string that will show up above the keypad on the Navigator screen. |
| INFO\_STRING   | STR  | This is a string that will not be shown to the user, but will be returned with the ADDITIONAL\_INFO command.  It provides a way for information to be built up through multiple iterations of calls to `REQUEST_ADDITIONAL_INFO`. |
| FUNCTION\_NAME | STR  | This will not be shown to the user but will also be returned with the ADDITIONAL\_INFO command. It is the function name of the handler in the driver code that should be called when the new information arrives. |
| MASK\_DATA     | BOOL | "true" if the information being entered on the screen (such as a user code) should not be readable. If the flag is true, then each character will show up on the Navigator screen as a dot. Defaults to false if it is not sent, so always send true when you ask for a user code or other private information. See the note below. |
| INTERFACE\_ID  | STR  | Commands received from Director will have an interface\_id string sent as one of the parameters.  This is a unique string that identifies where the command originated. When a response such as a failure is sent, it should only display on the UI that originated the command.  To support this, the INTERFACE\_ID string is sent back with the notification. Only the original UI will show the results of this notification. |

Note: MASK\_DATA = false is not currently supported by the Control4 apps. The iOS and Android apps always mask keypad entries for this notification, whatever MASK\_DATA is set to. Continue to send MASK\_DATA with the value you want, so that your driver works as intended when the apps add support.


### Example

```lua
C4:SendToProxy(TargetBindingID, "REQUEST_ADDITIONAL_INFO", { PROMPT =
promptstring, INFO_STRING = infostring, FUNCTION_NAME = functionstring, MASK_DATA = true, INTERFACE_ID = interfaceid }, "NOTIFY")
```
