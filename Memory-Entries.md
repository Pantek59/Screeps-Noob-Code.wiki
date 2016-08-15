### Spawn
Field | Value | Comment
------------ | ------------- | -------------
lastSpawnAttempt | READ ONLY | Indicates which role the spawner is spawning or will spawn next
numberOfSources | READ ONLY | Contains the number of energy sources in this spawner's room  (SHOULD BE MOVED TO ROOM)
roomMineralType | READ ONLY | Contains the mineral type of this spawner's room  (SHOULD BE MOVED TO ROOM)
roomMineralLimit | # of units | # of mineral units that must be stored in storage before stopping mining
spawnRole | [0 / 1 / x] | 0 = secondary spawner in room / 1 = primary spawner in room / x = deactivate spawner