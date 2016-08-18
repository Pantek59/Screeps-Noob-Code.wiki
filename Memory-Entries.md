### Room
Field | Value | Comment
------------ | ------------- | -------------
hostiles | READ ONLY | # of hostiles units in room (already checked against allies array)
_roomArrayContainers_ | READ ONLY | array with IDs of containers in the room
_roomArrayMinerals_ | READ ONLY | array with IDs of mineral sources in the room
_roomArraySources_ | READ ONLY | array with IDs of energy sources in the room
_roomArraySpawns_ | READ ONLY | array with IDs of energy sources in the room
_terminalEnergyCost_ | READ ONLY | # of energy necessary for pending terminal transfer
terminalTransfer | [Terminal Transfer Order] | Format: `ROOM:AMOUNT:RESOURCE:COMMENT e.g.: W21S38:100:Z:TestTransfer`

### Spawn
Field | Value | Comment
------------ | ------------- | -------------
lastSpawnAttempt | READ ONLY | Indicates which role the spawner is spawning or will spawn next
numberOfSources | READ ONLY | Contains the number of energy sources in this spawner's room  (SHOULD BE MOVED TO ROOM)
roomMineralType | READ ONLY | If extractor built: contains the mineral type of this spawner's room  (SHOULD BE MOVED TO ROOM)
roomMineralLimit | # of units | # of mineral units that must be stored in storage before mining is stopped
spawnRole | [0 / 1 / x] | 0 = secondary spawner in room / 1 = primary spawner in room / x = deactivate spawner