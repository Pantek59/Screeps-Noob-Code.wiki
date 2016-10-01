# Resource Balancing System (RBS)
The RBS consists of 4 limits that can be defined for each room and each resource, using the global function [setLimit](Global-Functions#setlimit):  
## Terminal Limit  
The terminal limit defines how much of a resource should be permanently stored in a room's terminal. Only when the terminal limit is met, the resource will begin to stack in storage.  

## Production Limit  
The production limit defines up tp which amount in storage the production of this resource should be continued. When the threshold is met, the production of the resource is stopped. As energy is always harvested, this limit does not affect RESOURCE_ENERGY.  

## Storage Limit  
The storage limit defines how much of a resource should be permanently stored in a room's storage. When a resource is over the storage limit, it will be send off to other rooms, where the resource is below the local storage limit.  

## Market Limit  
The market limits defines the lower threshold for the resource to be sold on the market. As soon as a resource's level in a room's storage is beyond its market limits, the surplus minerals are automatically sold on the market, if a reasonable offer is found.  


# Lab Building
The source code running the scientist creep and the labs themselves requires labs to be built in a certain pattern and two so-called inner labs (marked in red below) have to be defined using a global function which still is to be written. :)

## Lab Pattern RCL 6
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab6b.png)

## Lab Pattern RCL 7
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab7.png)

## Lab Pattern RCL 8
![Lab Pattern RCL 6](http://www.pantek.org/ScreepsLab8.png)