# getRoomMineralLimit
This function is used to display a room's mineral limit. The mineral limit determines how much of the mineral available at the room's extractor must be stored in storage before the mining operation is paused.  
`getRoomMineralLimit (roomName)`  

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room, e.g. "W18S44"|

# setRoomMineralLimit
This function is used to set a room's mineral limit. The mineral limit determines how much of the mineral available at the room's extractor must be stored in storage before the mining operation is paused.  
`setRoomMineralLimit (roomName, limit)` 

| Variables | Usage |
|-----------|-------|
|`roomName`|String designating the room, e.g. "W18S44"|
|`limit`|integer of the mineral cap, e.g. 250000|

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