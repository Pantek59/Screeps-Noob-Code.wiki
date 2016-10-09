# Buying Resources
If you want to purchase resources, you can either use an existing sell order in the market or create a buy order yourself.
## Using existing sell order
Use the global function `buy(orderID, amount)` to make use of an existing sell order. The nearest room to the selling terminal will keep buying until the indicated amount is reached.  

## Create a buying order
So far, buying orders have to be manually created, using Game.market.createOrder().

# Selling Resources  
Resources are sold whenever their storage goes beyong the market limit of the respective room. If, however, you want to sell some resources on the spot, you can use existing buying orders or create a sell order yourself.  

## Using existing buy order  
Use the global function `sell(orderID, amount, roomName)` to make use of an existing buy order. The indicated room will keep selling until the indicated amount is reached. 

## Create a sell order
Sell order can be created using the global function `sellOrder(amount, resource, roomName, price)`. The indicated room will keep up to 10'000 units of the resource ready in the terminal in order to keep the sell order active.