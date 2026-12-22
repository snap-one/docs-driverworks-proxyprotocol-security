## REQUEST\_ADDITIONAL\_PANEL\_INFO

This is a notification that can allow two-way communication with the keypad.  This command will cause Navigator to bring up the keypad screen with the prompt string.  After the user types in something on the keypad, it will be returned to our driver through the ADDITIONAL\_PANEL\_INFO command.


| Parameter | Description |
| --- | --- |
| str | PROMPT: The prompt string that will show up above the keypad on the Navigator screen. |
| str | INFO\_STRING: This is a string that will not be shown to the user, but will be returned with the [ADDITIONAL\_INFO][1] command.  It is a way that information can be built up through multiple iterations of calls to REQUEST\_ADDITIONAL\_PANEL\_INFO |
| str | FUNCTION\_NAME: This will not be shown to the user but will also be returned with the ADDITIONAL\_INFO command. It is the function name of the handler in the driver code that should be called when the new information arrives. |
| bool | MASK\_DATA: "true" if the information being entered on the screen (such as a user code) should not be readable. If the flag is true, then each character will show up on the Navigator screen as a dot. Defaults to false if it is not sent, so always send true when you ask for a user code or other private information. See the note below. |
| str | INTERFACE\_ID: Unique identification string for one of the UIs that the prompt will appear on. |


Note: MASK\_DATA = false is not currently supported by the Control4 apps. The iOS and Android apps always mask keypad entries for this notification, whatever MASK\_DATA is set to. Continue to send MASK\_DATA with the value you want, so that your driver works as intended when the apps add support.


### Example

```lua
C4:SendToProxy(TargetBindingID, "REQUEST_ADDITIONAL_PANEL_INFO", { PROMPT =
promptstring, INFO_STRING = infostring, FUNCTION_NAME = functionstring, MASK_DATA = true, INTERFACE_ID = interfaceid }, "NOTIFY")
```


[1]:	https://snap-one.github.io/docs-driverworks-proxyprotocol/#security-panel-notifications-request_additional_panel_info