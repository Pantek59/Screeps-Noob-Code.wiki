# terminalTransfer
`terminalTransfer (transferResource, transferAmount, targetRoom, transferFlag)`

| Variables | Usage |
|-----------|-------|
|`transferResource`|String designating the resource to transfer, e.g. "O"|
|`transferAmount`|Amount of resource to transfer|
|`targetRoom`|Target room of terminal transfer|
|`transferFlag`|`false` = calculate, display but don't transfer<br>`true` = calculate, display and transfer|
This function is used to transfer an amount of a resource to a specific room. The cheapest combination of terminal transfer is used and the terminal transfer orders for the affected rooms are automatically created.