### Claimer Attack
Field | Value | Comment
------------ | ------------- | -------------
function | `attackController` | used to reserve or claim a controller (place where spawn should be automatically built as soon as room is claimed)
spawn | [spawn ID] | ID of the spawn expected to construct the bigClaimer
claim | `0` / `1` | `0`: Reserve controller only / `1`: controller will be claimed if possible
supply | [RoomName] | Room name where supply creeps should be ordered until spawn is up and ready, e.g. `W17S44`. **Leave the claiming flag up until the new room has its own spawn.**

### Claimer
Field | Value | Comment
------------ | ------------- | -------------
function | `remoteController` | used to reserve or claim a controller (place where spawn should be automatically built as soon as room is claimed)
spawn | [spawn ID] | ID of the spawn expected to construct the claimer
claim | `0` / `1` | `0`: Reserve controller only / `1`: controller will be claimed if possible
supply | [RoomName] | Room name where supply creeps should be ordered until spawn is up and ready, e.g. `W17S44`. **Leave the claiming flag up until the new room has its own spawn.**

### Demolisher
Field | Value | Comment
------------ | ------------- | -------------
function | `demolish `| used to dismantle all object of the room or the object the flag is placed on
spawn | [spawn ID] | ID of the spawn used to construct the demolisher
target | `object` / `room` | Either demolish object at flag position or all objects in the room
volume | #demolishers  | number of demolishers planned
dropEnergy | [true/false]  | true = energy is not returned to home room but dropped

### Group Unit Flag
Field | Value | Comment
------------ | ------------- | -------------
function | `unitGroup` | The placement of the flag depends on the [strategy](Group-Units-&-Strategies#strategies) chosen.
spawn | [spawn ID] | ID of the spawn expected to construct all unit of this group
strategy | [strategy] | String indicating strategy to be executed
attacker | [#] | Number of attackers in this group
einarr | [#] | Number of einarrs in this group
healer | [#] | Number of healers in this group

### Panic Flag (automatically set)
This flag is automatically set by remote Harvesters if attacked in a remote room and automatically removed as soon as the danger is over. It triggers the spawning of a protector and consequently the defense of the room.

Field | Value | Comment
------------ | ------------- | -------------
function | `protector` | used to spawn and send a protector creep to the greater area the marked position
spawn | [spawn ID] | ID of the spawn used to construct the protector
volume | [#protectors] | number of protectors planned for this flag

### Protector
Field | Value | Comment
------------ | ------------- | -------------
function | `protector `| used to spawn and send a protector creep to the greater area the marked position
spawn | [spawn ID] | ID of the spawn used to construct the protector
volume | [#protectors] | number of protectors planned for this flag
   
### Remote Harvester
Field | Value | Comment
------------ | ------------- | -------------
function | `remoteSource `| used to mark the room for the remote harvester.
spawn | [spawn ID] | ID of the spawn used to construct the remote harvester
volume | [#harvesters] | number of remote harvesters planned for this flag

### Remote Stationary Harvester
Field | Value | Comment
------------ | ------------- | -------------
function | `haulEnergy`| used to mark the room for the remote stationary harvester.
spawn | [spawn ID] | ID of the spawn used to construct the stationary remote harvester and the energyHaulers
volume | [#harvesters] | number of creeps assigned to this flag (remoteStationaryHarvester + energyHaulers)

### Source Keeper Room Harvester
Field | Value | Comment
------------ | ------------- | -------------
function | `SKHarvest`| used to mark the room for the remote harvester.
spawn | [spawn ID] | ID of the spawn used to construct the remote harvester
volume | [#harvesters] | number of creeps assigned to this flag (SKHarvesters + SKHaulers)

### Stationary Harvester
Field | Value | Comment
------------ | ------------- | -------------
function | `narrowSource `| used to mark the position for the stationary harvester. Place between source of energy and container able to hold energy
spawn | [spawn ID] | ID of the spawn used to construct the stationary harvester
volume | [#harvesters] | number of stationary harvesters planned for this flag (in almost all cases that is 1).
