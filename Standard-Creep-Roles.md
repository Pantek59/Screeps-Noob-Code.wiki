# Builder
A builder creep is spawned if there are unfinished construction sites in a room and used to build those structures. Extensions are given first priority. A builder creep harvests energy on its own or collects it from nearby containers, links, or storages.  

| `Basic Parts: CARRY (50), MOVE (50), WORK (100)` | `Basic Size: 200 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 9`|`Max Size : 1800`|  


# Big Claimer
Creep used to reserve or claim controllers in remote rooms. Contrary to the claimer creep, the bigClaimer is able to attack controllers, see [Claimer Attack Flag](Flags#claimer-attack).

| `Basic Parts: 5x CLAIM (600), 5x MOVE (50)` | `Basic Size: 3250 (RCL 7)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 3250`|  

# Claimer
Creep used to reserve or claim controllers in remote rooms, see [Claimer Flag](Flags#claimer).

| `Basic Parts: 2x CLAIM (600), 2x MOVE (50)` | `Basic Size: 1300 (RCL 4)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 1300`|  

# Demolisher
Demolisher creeps are spawned when a [Demolisher Flag](Flags#demolisher) has been set. It dismantles the appointed target(s) and returns the gained energy to its home room.

| `Basic Parts: 2x WORK (100), CARRY (50), 3x MOVE (50)` | `Basic Size: 400 (RCL 2)` |  
|-----------|-------|
|`Size Limit : 4`|`Max Size : 1600`|  

# Distributor
A distributor creep is spawned if there is a room storage and if an active terminal transfer requires minerals or energy to be moved (see entry `terminalTransfer` in [Room Memory Entries](Memory-Entries#room)).  
A distributor is also spawned if there is no active terminal transfer but energy or minerals are present in the terminal (e.g. from incoming transfers). In this case, the creep empties the terminal into the room storage.  
In any case the distributor is only spawned if the amount of resources to move is higher than 3000. In all other cases, the [Energy-Transporter](Creep-Roles#energy-transporter) is used to move the materials.

| `Basic Parts: 2x CARRY (50), MOVE (50)` | `Basic Size: 150 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 5`|`Max Size : 750`|  

# Energy Haulers
Energy haulers transport the energy harvested by remote stationary harvesters back to the spawn room (see [Stationary Remote Harvester Flag](Flags#remote-stationary-harvester)). They repair the road outside owned rooms and support the remote stationary harvester when there is not enough energy to be transported back to the room, yet.

| `Basic Parts: WORK (50), 16x CARRY (50), 9x MOVE (50)` | `Basic Size: 1350 (RCL 5)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 1350`|  
# Harvester
* The harvester is responsible to collect energy from sources and all kinds of containers (containers, storage, links, etc.) in order to fill up the extensions and spawns of the room. Energy in a terminal is only withdrawn if no current terminal transfer is in progress.
* If all extensions and spawns are full and a storage exists, energy is still collected from sources, links and containers and stored in the room storage.
* If all extensions and spawn are full and no room storage exists, all available containers are used to store the energy. When the containers are full, the harvesters pause.

The harvester creep exists in three variants:  
### Mini-Harvester
If the spawn does not have enough energy capacity to spawn a normal harvester or if no harvesters are present in a room, a miniature variant of a harvester is spawned.  

| `Basic Parts: WORK (100), CARRY (50), MOVE (50)` | `Basic Size: 200 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 200`|  
### Harvester
The normal harvester creep you know and love.  

| `Basic Parts: 2x WORK (100), CARRY (50), 2x MOVE (50)` | `Basic Size: 350 (RCL 2)` |  
|-----------|-------|
|`Size Limit : 6`|`Max Size : 2100`|  
### Energy-Transporter
For every stationary harvester active in a room, a harvester is replace by a creep with more carry volume and no work parts: the energy transporter. This creep is also used as a surrogate distributor, when the amount of resources to move to/from the terminal is less than 3000.

| `Basic Parts: 2x CARRY (50), MOVE (50)` | `Basic Size: 150 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 6`|`Max Size : 900`|  

# Miner
The miner creep mines the mineral source of a room as soon as there is an extractor and as long as the room mineral limit has not been reached (see entry `roomMineralLimit` in [Room Memory Entries](Memory-Entries#room)).

| `Basic Parts: WORK (100), 2x CARRY (50), 2x MOVE (50)` | `Basic Size: 300 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 4`|`Max Size : 1200`|  

# Protector
The protector creep is spawned to protect an owned room against present hostile creeps. Protectors are also spawned for protection if a [Panic Flag](Flags#panic-flag-automatically-set) is set by a remote harvester in a remote room.

| `Basic Parts: 2x ATTACK (80), 2x MOVE (50)` | `Basic Size: 260 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 7`|`Max Size : 1820`|  

# Remote Harvester
Creep used to harvester energy sources in remote rooms (see [Remote Harvester Flag](Flags#remote-harvester)). If there are no reachable active sources in the room, remote harvesters will gather at the [Remote Harvester Flag](Flags#remote-harvester) and wait. After returning to home room, the remote harvester drops the energy in the nearest link, container or storage. Remote harvester are not as efficient as a remote stationary harvester but they are easier to build on lower room levels and well fit for very short distances.

| `Basic Parts: WORK (100), CARRY (50), MOVE (50)` | `Basic Size: 200 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 10`|`Max Size : 2000`|  

# Remote Stationary Harvester
Creep used to harvester energy sources in remote rooms (see [Remote Stationary Harvester Flag](Flags#remote-stationary-harvester)). The remote stationary harvester needs a container in range of its designed position. If no container can be found, a new container will be automatically built. Energy is harvested into the container for the energyHaulers to pick it up.

| `Basic Parts: 5x WORK (100), CARRY (50), 3x MOVE (50)` | `Basic Size: 700 (RCL 3)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 700`|  


# Repairer
This creep looks for damaged roads or structures (except ramparts and walls) in a room and repairs them. It harvests energy on its own or collects it from nearby containers, links, or storages.  

| `Basic Parts: WORK (100), CARRY (50), MOVE (50)` | `Basic Size: 200 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 8`|`Max Size : 1600`|  
# Stationary Harvester
At RCL 3 and above a stationary harvester is spawned to harvest an energy source and drop the energy in an adjacent container or link. see [Stationary Harvester Flag](Flags#stationary-harvester)

| `Basic Parts: 5x WORK (100), CARRY (50), 3x MOVE (50)` | `Basic Size: 700 (RCL 3)` |  
|-----------|-------|
|`Size Limit : 1`|`Max Size : 700`|  
# Upgrader
Creep spawned to upgrade a room's controller. It harvests energy on its own or collects it from nearby containers, links, or storages.

| `Basic Parts: WORK (100), 2x CARRY (50), 2x MOVE (50)` | `Basic Size: 300 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 6`|`Max Size : 1800`|  

# Wall Repairer
This creep looks for ramparts and walls and repairs them up to 5'000'000 hits. If a room has no walls or ramparts below 5'000'000 hits or not walls and ramparts at all, no wall repairer is spawned.  

| `Basic Parts: WORK (100), 2x CARRY (50), MOVE (50)` | `Basic Size: 250 (RCL 1)` |  
|-----------|-------|
|`Size Limit : 6`|`Max Size : 1500`|  