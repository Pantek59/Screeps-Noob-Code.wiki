# terminalTransfer
This function is used to transfer an amount of a resource to a specific room (owned or not). The cheapest combination of terminal transfers is used and the necessary terminal transfer orders for the affected rooms are automatically created. The `transferFlag` determines whether the transfer is actually triggered or not.  

`terminalTransfer (transferResource, transferAmount, targetRoom, transferFlag)`

| Variables | Usage |
|-----------|-------|
|`transferResource`|String designating the resource to transfer, e.g. "O"|
|`transferAmount`|Amount of resource to transfer, e.g. 500|
|`targetRoom`|Target room of terminal transfer, e.g. "W18S44"|
|`transferFlag`|`false` = calculate, display but don't transfer<br>`true` = calculate, display and transfer<br>`"cost"` = return energy costs|
