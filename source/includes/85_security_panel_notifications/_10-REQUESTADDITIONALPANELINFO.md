## REQUEST\_ADDITIONAL\_PANEL\_INFO

**The Control4 apps don't support this notification.** No keypad appears in the iOS or Android app when a driver sends it. To ask the user for information, send [REQUEST\_ADDITIONAL\_INFO][2] to a security partition instead. The user's entry is returned to the driver in the partition's [ADDITIONAL\_INFO][3] command.

This notification asks for information at the panel level. A reply is returned to the driver in the [ADDITIONAL\_PANEL\_INFO][1] command.


| Parameter | Description |
| --- | --- |
| str | PROMPT: The prompt string that is shown to the user. |
| str | INFO\_STRING: This is a string that will not be shown to the user, but will be returned with the ADDITIONAL\_PANEL\_INFO command.  It is a way that information can be built up through multiple iterations of calls to REQUEST\_ADDITIONAL\_PANEL\_INFO |
| str | FUNCTION\_NAME: This will not be shown to the user but will also be returned with the ADDITIONAL\_PANEL\_INFO command. It is the function name of the handler in the driver code that should be called when the new information arrives. |
| bool | MASK\_DATA: "true" if the information being entered on the screen (such as a user code) should not be readable. Defaults to false if it is not sent, so always send true when you ask for a user code or other private information. |
| str | INTERFACE\_ID: Unique identification string for one of the UIs that the prompt will appear on. |


### Example

```lua
C4:SendToProxy(TargetBindingID, "REQUEST_ADDITIONAL_PANEL_INFO", { PROMPT =
promptstring, INFO_STRING = infostring, FUNCTION_NAME = functionstring, MASK_DATA = true, INTERFACE_ID = interfaceid }, "NOTIFY")
```


[1]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-security/#security-panel-commands-additional_panel_info
[2]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-security/#security-partition-notifications-request_additional_info
[3]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-security/#security-partition-commands-additional_info
