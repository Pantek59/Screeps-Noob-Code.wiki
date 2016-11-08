#Group Unit Roles
Group units are organized in units following one [Group Unit Flag](Flags#group-unit-flag). This flag contains the roles needed in this unit and the current strategy to be executed. If no strategy flag is set, the standard strategy is executed.   

##Attacker
The attacker is the general assault unit, able to deal out damage and sustain some, but unable to heal itself or others.
##Einarr
The einarr is a mix between an attacker and a healer. He is able to heal himself and other, while still having the possibility to deal damage.
##Healer
The healer is the general medic unit, healing nearby friendly creeps and itself.
***
#Strategies
##Strategy `remoteDrain`
Place the group unit flag at the top, bottom, left or right edge (x = 5 or 45 / y = 5 or 45) of the neighboring room near the exit to the room you want to drain of energy.
###Attacker
The attacker will wait near the group unit flag, attack any hostile creeps and wait until full health, then enter the room to be drained. There it makes one step into the room and waits until health is below 30%. Then it leaves the room and returns to group unit flag.
###Einarr
The einarr behaves like an attacker, however it tries to heal itself (and only itself) when damaged.
###Healer
The healer will remain outside the room and heal all friendly creeps within range 10 of the group unit flag.
***
##Strategy `destroy`
Place the group unit flag on the structure you want to be attacked and destroyed.
###Attacker
An attacker approaches the structure and attacks it until it is destroyed. If hostile creeps show up within 3 range of the flag, they are attacked.
###Einarr
The einarr behaves like an attacker, however it tries to heal itself and others when damaged.
###Healer
A healer approaches the flag until range 5. Then it starts to heal any damaged friendly creep within range 5 of the flag.
***
##Strategy `skr`
Use for keeping the source keeper room safe during harvesting. The flag can be positioned wherever in the room.
***
##Standard strategy
All creeps remains within 5 range of the flag. They attack all enemy creeps and heal all friendly ones.