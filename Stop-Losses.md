# What type of stop loss types are supported?

Algobot currently supports trailing and limit stop losses. 

# What is a safety stop loss timer?

A safety stop loss timer halts the bot and waits the specified amount of seconds (the stop loss timer) to see if there's a true stop loss trend. This is to avoid unnecessary transaction fees.

# What's a smart stop loss counter?

If the market is truly volatile, and there's a reverse trend after a stop loss is triggered, if this counter is enabled, the bot will reenter its previous position.