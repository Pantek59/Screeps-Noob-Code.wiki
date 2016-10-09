Group units are organized in units following one Group Unit Flag. This flag contains the roles needed in this unit and the current strategy to be executed.   
##Group Unit Roles
###Attacker
The attacker is the general assault unit, able to deal out damage and sustain some, but unable to heal itself or others.
###Einarr
The einarr is a mix between an attacker and a healer. He is able to heal himself and other, while still having the possibility to deal damage.
###Healer
The healer is the general medic unit, healing nearby friendly creeps and itself.
   
#Strategies
##remoteDrain
Place the group unit flag at the top, bottom, left or right edge (x = 5 or 45 / y = 5 or 45) of the neighboring room near the exit to the room you want to drain of energy.

###Healer
The healer will remain outside the room and heal all friendly creeps within range 10 of the group unit flag.
###Attacker
The attacker will wait near the group unit flag, attack any hostile creeps and wait until full health, then enter the room to be drained. There it makes one step into the room and waits until health is below 30%. Then it leaves the room and returns to group unit flag.
##Einarr behaves like an attacker, however it tries to heal itself (and only itself) when damaged.