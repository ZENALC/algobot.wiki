## How do I create a strategy?

To create a strategy, visit the algobot/strategies directory then create a subclass of the Strategy class in the same directory. 

## What are strategies in Algobot?

Strategies are basically what you need to determine whether there's a bullish or a bearish trend. They help the bot determine when to enter and exit a position.

## How do I load the strategy?

Algobot will load all strategies dynamically. Just make sure to have your strategy file in the algobot/strategies directory.

## How do I implement it?

You'll need to implement a few functions for the strategy to work in conjunction with Algobot.

* The constructor will initialize the strategy itself. It requires a parent argument which is the trader object that will call this strategy. 
* The get_trend() function will return the trend of your strategy. This function should return either the enum BULLISH, BEARISH, or None depending on how your strategy is set up.
* The get_params() function will return the parameters of your strategy for the bot to initialize itself with. For instance, if I am using a custom strategy and I want the custom strategy to have the inputs 1, 2, and 3, this function should return the tuple (1, 2, 3).
* The get_param_types() function is needed for the GUI to initialize itself. Depending on what is provided, the GUI will create and populate comboboxes, spinboxes, or other forms of input.
* The set_inputs() function for the optimizer to change inputs as needed when iterating through all possible combinations.

The base Strategy class has other functions as well, but the functions above are all you'll need for a bare-bones custom strategy. You can also feel free to add as many helper functions as you'd like.

## Dynamic strategies

If your strategy has the ability to be more extensible, make it dynamic by setting the class's dynamic boolean to true.

## Sample strategy

Check out a tutorial on how to create a sample strategy [here](https://github.com/ZENALC/algobot/wiki/Sample-Strategy).