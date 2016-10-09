# Resource Balancing System (RBS)
The RBS consists of 4 limits that can be defined for each room and each resource, using the global function [setLimit](Global-Functions#setlimit):  
## Terminal Limit  
The terminal limit defines how much of a resource should be permanently stored in a room's terminal. Only when the terminal limit is met, the resource will begin to stack in storage.  

## Production Limit  
The production limit defines up tp which amount in storage the production of this resource should be continued. When the threshold is met, the production of the resource is stopped. Producing means mining for tier 0 resources and lab production for the rest. As energy is always harvested, this limit does not affect RESOURCE_ENERGY. If all ingredients for a resource with a production limit are found in a room, the lab reaction is automatically started.  
If you want to manually start a production process, you can use the global function [`produce(roomName, amount, resource)`](Global-Functions/_edit#produce).

## Storage Limit  
The storage limit defines how much of a resource should be permanently stored in a room's storage. When a resource is over the storage limit, it will be send off to other rooms, where the resource is below the local storage limit.  

## Market Limit  
The market limits defines the lower threshold for the resource to be sold on the market. As soon as a resource's level in a room's storage is beyond its market limits, the surplus minerals are automatically sold on the market, if a reasonable offer is found.  

## Example
1. In this example, the resource will first be stored in terminal, until the **terminal contains 5'000 units**.
2. The production of the unit (either by harvesting a mineral or by lab reaction) goes on until **100'000 units** are stored in the rooms **storage**.
3. From this point on, the room stops to produce the mineral. If other rooms have more of the mineral than their storage limit permits, the resource is transferred here until the **storage contains 120'000 units**. Were the storage limit below the production limit, the room would never stop production but would transfer the surplus materials to other rooms.
4. If the room's storage goes **past 135'000** (because all other rooms are past their storage limit and keep transferring in minerals) it starts to look for **offers in the market**. Were the market limit below the storage limit, the mineral would be constantly sold.  
  
![](http://www.pantek.org/ResourceLimits.png)

# Lab Building
The source code running the scientist creep and the labs themselves requires labs to be built in a certain pattern and two so-called inner labs (marked in red below) have to be defined using a global function which still is to be written. :)

## Lab Pattern RCL 6
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab6b.png)

## Lab Pattern RCL 7
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab7.png)

## Lab Pattern RCL 8
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab8.png)