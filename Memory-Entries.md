### Room
Field | Value | Comment
------------ | ------------- | -------------
_hostiles_ | READ ONLY | # of hostiles units in room (already checked against allies array)
_linksEmpty_ | [LINK ID] | An array of IDs of links which should be kept empty. The links referenced here will try to get rid of all of their energy and will not be filled by other links. The array is automatically created and pre-filled with a dummy ID.
_roomArrayConstructionSites_ | READ ONLY | array with IDs of construction sites in the room
_roomArrayContainers_ | READ ONLY | array with IDs of containers in the room
_roomArrayExtensions_ | READ ONLY | array with IDs of extensions in the room
_roomArrayExtractors_ | READ ONLY | array with IDs of extractors in the room
_roomArrayLabs_ | READ ONLY | array with IDs of labs in the room
_roomArrayLinks_ | READ ONLY | array with IDs of links in the room
_roomArrayMinerals_ | READ ONLY | array with IDs of mineral sources in the room
_roomArrayRamparts_ | READ ONLY | array with IDs of ramparts in the room
_roomArraySources_ | READ ONLY | array with IDs of energy sources in the room
_roomArraySpawns_ | READ ONLY | array with IDs of energy sources in the room
_roomArrayTowers_ | READ ONLY | array with IDs of energy sources in the room
_roomMineralLimit_ | # of units | # of mineral units that must be stored in storage before mining is stopped
_terminalEnergyCost_ | READ ONLY | # of energy necessary for pending terminal transfer
_terminalTransfer_ | [Terminal Transfer Order] | Format: `ROOM:AMOUNT:RESOURCE:COMMENT e.g.: W21S38:100:Z:TestTransfer` (use 'energy' for RESOURCE_ENERGY)
_roomSecure_ | READ ONLY | Flag indicates that walls and ramparts are considered high enough for this room and no wallRepairer will be spawned until that changes.

### Spawn
Field | Value | Comment
------------ | ------------- | -------------
_lastSpawn_ | READ ONLY | Indicates which role the spawn is spawning has spawned last
_lastSpawnAttempt_ | READ ONLY | Indicates which role the spawn last tried to spawn
_numberOfSources_ | READ ONLY | Contains the number of energy sources in this spawn's room (SHOULD BE MOVED TO ROOM)
_roomMineralType_ | READ ONLY | If extractor built: contains the mineral type of this spawn's room (SHOULD BE MOVED TO ROOM)
spawnRole | [1 / x] | 1 = primary spawn in room / x = deactivated spawn / empty = slave spawn or single spawn in room
spawn2 | [Spawn ID] | ID of 2nd spawn in room (in master spawn memory only)
spawn3 | [Spawn ID] | ID of 3rd spawn in room (in master spawn memory only)