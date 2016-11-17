# activeLabs
This function lists all active labs across all rooms and their current activity.  
`activeLabs ()`  

# activeTerminals
This function lists all active terminals across all rooms and their current activity.  
`activeTerminals ()`  

# addBoost
The function adds a boost job to a room. The indicated volume of creeps will be boosted with the indicated mineral. Make sure there is a boostLab defined for the room in question.
`addBoost (roomName, role, mineralType, volume)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room |
|`role`|String designating type of creep to be boosted |
|`mineralType`|String designating resource that should be use to boost creeps |
|`volume`|int designating number of creeps to be boosted|


# addBoostLab
The function marks an exisiting lab in a room as boost lab. It will not me used for reaction anymore, but will instead be filled with energy and used to boost creeps.  
`addBoostLab (roomName, labID)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room |
|`labID`|String designating the id of the affected lab |


# delBoost
The function removes a boost from a room's boost list.  
`delBoostLab (roomName, entryNr)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room |
|`entryNr`|int designating the lab affected. Use `listBoost()` to receive a list of entries. |  


# delBoostLab
The function removes a lab from the list of boost labs. The energy will be removed and it will be used for reactions again.  
`delBoostLab (roomName, entryNr)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room |
|`entryNr`|int designating the lab affected. Use `listBoostLabs()` to receive a list of entries. |

# listBoost
This function lists all boost entries of the room indicated.
`listBoost (roomName)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room. Use `"*"` to list all rooms with a boost list|

# listBoostLabs
This function lists all boost labs across all rooms.  
`listBoostLabs ()`  


# listLimits
The function lists the indicated limit of all resources across all rooms.  
`listLimits (limitType)`  


| Variables | Usage |
|-----------|-------|
|`limitType`|String designating the limit type. Valid strings are `production`, `market`, `storage`, and `terminal`.|

# listStorages
The function lists the content off all storages in the player's room. If no resource is indicated, all available resources are listed. If a resource is given as an argument, only this resource will be listed.   
`listStorages (displayResource)`

| Variables | Usage |
|-----------|-------|
|`displayResource`|String designating the resource to list, e.g. "O"|

# produce
The function is used to start a lab production process in a room. Make sure all necessary components are present in room storage. It is not necessary to have the two components needed to create your target mineral in storage. Enough of lower-tier necessary to produce the components in a first step suffices to start a successful production process. This function sets room.memory.labTarget, which denn uses room.memory.labOrder for the single steps to the final prduct.
`produce (roomName, amount, resource)`      

| Variables | Usage |
|-----------|-------|
|`roomName`|Name of the room where production should be started, e.g. "W13S47" or "*"|
|`amount`|The target amount of the production|
|`resource`|Resource string of the resource to be produced, e.g. "H"|

# setLimit
The function is used to set different kinds of limits for all rooms. The wildcard "*" can be used to set several rooms or resources at once.
`setLimit (roomName, limitType, resource, limit)`      

| Variables | Usage |
|-----------|-------|
|`roomName`|Name of the room the limit is intended for, e.g. "W13S47" or "*"|
|`limitType`|Type of limit to be set. Valid choises are: "storage", "market", "production", "terminal"|
|`resource`|Resource string of the resource to be limited, e.g. "H" or "*"|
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