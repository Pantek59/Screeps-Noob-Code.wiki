# listProductionLimits
The function lists the production limits of all resources across all rooms. As soon as a resource's level in a room's storage is below its production limits, the room will try to manufacture more of the resource. If it is higher, the production is stopped. This limit does not affect RESOURCE_ENERGIE, as energy is always produced.  
`listProductionLimit ()`  

# listMarketLimits
The function lists the market limits of all resources across all rooms. As soon as a resource's level in a room's storage is beyond its market limits, the surplus minerals are automatically sold on the market, if a reasonable offer is found.   
`listMarketLimit ()`  

# listStorageLimits
The function lists the storagelimits of all resources across all rooms. When a resource is over the storage limit, it will be send off to other rooms, where the resource is below the storage limit.   
`listStorageLimit ()`  

# listStorages
The function lists the content off all storages in the player's room. If no resource is indicated, all available resources are listed. If a resource is given as an argument, only this resource will be listed.   
`listStorages (displayResource)`

| Variables | Usage |
|-----------|-------|
|`displayResource`|String designating the resource to list, e.g. "O"|

# listTerminalLimits
The function lists the terminal limits of all resources across all rooms. The terminal limit indicates how much of a resource should be permanently stored in a room's terminal.   
`listTerminalLimit ()`  

# setLimit
The function is used to set different kinds of limits for all rooms. --> see [listProductionLimits](Global-Functions#listproductionlimits), [listMarketLimits](Global-Functions#listmarketlimits), [listStorageLimits](Global-Functions#liststoragelimits), [listTerminalLimits](Global-Functions#listterminallimits)     
`setLimit (roomName, limitType, resource, limit)`      


| Variables | Usage |
|-----------|-------|
|`roomName`|Name of the room the limit is intended for, e.g. "W13S47"|
|`limitType`|Type of limit to be set. Valid choises are: "storage", "market", "production", "terminal"|
|`resource`|Resource string of the resource to be limited, e.g. "W18S44"|
|`limit`|The numerical limit to be set, e.g. 3500|

# terminalTransfer
This function is used to transfer an amount of a resource to a specific room (owned or not). The cheapest combination of terminal transfers is used and the necessary terminal transfer orders for the affected rooms are automatically created. The `transferFlag` determines whether the transfer is actually triggered or not.  

`terminalTransfer (transferResource, transferAmount, targetRoom, transferFlag)`

| Variables | Usage |
|-----------|-------|
|`transferResource`|String designating the resource to transfer, e.g. "O"|
|`transferAmount`|Amount of resource to transfer, e.g. 500|
|`targetRoom`|Target room of terminal transfer, e.g. "W18S44"|
|`transferFlag`|`false` = calculate, display but don't transfer<br>`true` = calculate, display and transfer<br>`"cost"` = return energy costs|

# terminalTransferX
This function is used to transfer an amount of a resource from a specific room to a specific room (owned or not). The `transferFlagX` determines whether the transfer is actually triggered or not.  
`terminalTransferX (transferResource, transferAmount, sourceRoom, targetRoom, transferFlag)`

| Variables | Usage |
|-----------|-------|
|`transferResource`|String designating the resource to transfer, e.g. "O"|
|`transferAmount`|Amount of resource to transfer, e.g. 500|
|`sourceRoom`|Source room of terminal transfer, e.g. "W18S44"|
|`targetRoom`|Target room of terminal transfer, e.g. "W18S44"|
|`transferFlag`|`false` = calculate, display but don't transfer<br>`true` = calculate, display and transfer<br>`"cost"` = return energy costs|