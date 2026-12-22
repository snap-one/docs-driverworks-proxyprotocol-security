## ADDITIONAL\_PANEL\_INFO

**The Control4 apps don't support this command.** They don't respond to [REQUEST\_ADDITIONAL\_PANEL\_INFO][1], so they never send it. To ask the user for information, send [REQUEST\_ADDITIONAL\_INFO][2] to a security partition instead.

This command is the reply to a REQUEST\_ADDITIONAL\_PANEL\_INFO notification from the protocol driver. It has no return values.


| Parameter    | Type | Description                                                                                                                                                                                        |
| ------------ | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| INFO\_STRING | STR  | A copy of the `info_string` parameter that was passed with the `REQUEST_ADDITIONAL_PANEL_INFO` request. The protocol driver will need this to know what actions to return to when it gets the new info.  |
| FUNCTION\_NAME | STR  | A copy of the `function_name` parameter that was passed with the `REQUEST_ADDITIONAL_PANEL_INFO` request. The protocol driver may need this to know what actions to return to when it gets the new info. |
| NEW\_INFO | STR  | The new info provided by the UI in response to the `REQUEST_ADDITIONAL_PANEL_INFO` request.                                                                                                              |
| INTERFACE\_ID | STR  | A unique (str) to identify which interface is sending this command.                                                                                                                                |


### Returns

`None`


[1]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-security/#security-panel-notifications-request_additional_panel_info
[2]:	https://snap-one.github.io/docs-driverworks-proxyprotocol-security/#security-partition-notifications-request_additional_info
