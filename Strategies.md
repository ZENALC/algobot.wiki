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

Let's create a sample strategy so we can get up-and-running.

This is going to be an extremely simple example that leverages Bollinger Bands and two moving averages.

Let's starting thinking about our strategy. So, since we are employing Bollinger Bands, we will need inputs for the following:

* Moving Average Periods
* Moving Average Type
* BB Coefficient
* Volatility Type
* Volatility Look Back Periods

Next, since we are using moving averages as well, we'll need:

* Moving Average Type
* Moving Average Parameter
* Moving Average 1st Bound
* Moving Average 2nd Bound

Let's for the sake of this example assume, our strategy is as follows:

If the opening price is less than the lower band, then our trend is BULLISH.
If the opening price is higher than the upper band, then our is trend is BEARISH.

Next, we are leveraging moving averages too, so for that, if the 1st moving average is higher than the first one, we are bullish, and vice-versa.

Makes sense? Sweet, let's start.

So, we have 9 inputs in total, so our inputs list must be 9 in size. An easy trick we can use is (None,) * 9

```
class SampleStrategy(Strategy):
    def __init__(self, parent=None, inputs: list = (None,) * 9, precision: int = 2):
        super().__init__(name='Sample Example', parent=parent, precision=precision)
        self.description = "This is a sample strategy with Bollinger Bands."
        self.moving_average_periods = inputs[0]
        self.moving_average_type = inputs[1]
        self.bb_coefficient = inputs[2]
        self.volatility_type = inputs[3]
        self.volatility_look_back_periods = inputs[4]
        self.ma_moving_average_type = inputs[5]
        self.ma_moving_average_parameter = inputs[6]
        self.ma_moving_average_1 = inputs[7]
        self.ma_moving_average_2 = inputs[8]

```

We've defined the __init__ method here, and we now successfully consumed the inputs. Next, let's give it access to things we want to plot in the graph. For the example, we want to plot the moving averages and the Bollinger bands. To do so, let's augment the __init__ method with this:

```
def __init__:
        ....
        ma1 = f'{self.ma_moving_average_type}({self.ma_moving_average_1}) - {self.ma_moving_average_parameter}'
        ma2 = f'{self.ma_moving_average_type}({self.ma_moving_average_2}) - {self.ma_moving_average_parameter}'

        self.plotDict[ma1] = [0, '00ff00']
        self.plotDict[ma2] = [0, 'FF0000']

        self.plotDict['Upper Band'] = [0, get_random_color()]
        self.plotDict['Middle Band'] = [0, get_random_color()]
        self.plotDict['Lower Band'] = [0, get_random_color()]
```

Basically, we have added keys to our plot dictionary. The key is the legend, and the value is a list. In that list, the first item is the value followed by the color. In this example, we defined random colors and one green and red color, but if you'd like to have a specific color, you can provide the hex value. For instance, if you wanted green, you would input '00ff00' (as we did for the first moving average).

Excellent, we have added support for plotting. Now, let's augment our statistics window. To do so, let's add the following also in the __init__ method.

```
def __init__():
        ...
        self.strategyDict['general'] = {
            'Moving Average Periods BB': self.moving_average_periods,
            'Moving Average Type BB': self.moving_average_type,
            'BB Coefficient': self.bb_coefficient,
            'Volatility Type': self.volatility_type,
            'Volatility Look Back Periods': self.volatility_look_back_periods,
            'Moving Average Type MA': self.ma_moving_average_type,
            'Moving Average Parameter MA': self.ma_moving_average_parameter,
        }
```

This will show our inputs in the statistics window. Note that these are all 'static' values, meaning that they are not bound to change. This is intentional, as these are just for verification and aesthetic purposes. We'll set the actual dynamic values later in this tutorial.

Great, now we should be done with the __init__ function. All in all, it should like something like:

```
class SampleStrategy(Strategy):
    def __init__(self, parent=None, inputs: list = (None,) * 9, precision: int = 2):
        super().__init__(name='Sample Example', parent=parent, precision=precision)
        self.description = "This is a sample strategy with Bollinger Bands."
        self.moving_average_periods = inputs[0]
        self.moving_average_type = inputs[1]
        self.bb_coefficient = inputs[2]
        self.volatility_type = inputs[3]
        self.volatility_look_back_periods = inputs[4]
        self.ma_moving_average_type = inputs[5]
        self.ma_moving_average_parameter = inputs[6]
        self.ma_moving_average_1 = inputs[7]
        self.ma_moving_average_2 = inputs[8]

        ma1 = f'{self.ma_moving_average_type}({self.ma_moving_average_1}) - {self.ma_moving_average_parameter}'
        ma2 = f'{self.ma_moving_average_type}({self.ma_moving_average_2}) - {self.ma_moving_average_parameter}'

        self.plotDict[ma1] = [0, '00ff00']
        self.plotDict[ma2] = [0, 'FF0000']

        self.plotDict['Upper Band'] = [0, get_random_color()]
        self.plotDict['Middle Band'] = [0, get_random_color()]
        self.plotDict['Lower Band'] = [0, get_random_color()]

        self.strategyDict['general'] = {
            'Moving Average Periods BB': self.moving_average_periods,
            'Moving Average Type BB': self.moving_average_type,
            'BB Coefficient': self.bb_coefficient,
            'Volatility Type': self.volatility_type,
            'Volatility Look Back Periods': self.volatility_look_back_periods,
            'Moving Average Type MA': self.ma_moving_average_type,
            'Moving Average Parameter MA': self.ma_moving_average_parameter,
        }
```

Now, let's move forward to the next required functions.

We will need to override the set_inputs() function. It's basically the same as the one from the __init__. Take a look:
```
    def set_inputs(self, inputs: list):
        self.moving_average_periods = inputs[0]
        self.moving_average_type = inputs[1]
        self.bb_coefficient = inputs[2]
        self.volatility_type = inputs[3]
        self.volatility_look_back_periods = inputs[4]
        self.ma_moving_average_type = inputs[5]
        self.ma_moving_average_parameter = inputs[6]
        self.ma_moving_average_1 = inputs[7]
        self.ma_moving_average_2 = inputs[8]
```
Optimizers use this to reset values, so it's imperative that we define this.

Next, we need to override the get_params() functions. All this is doing is returning our parameters in a list.

    def get_params(self):
        return [
            self.moving_average_periods,
            self.moving_average_type,
            self.bb_coefficient,
            self.volatility_type,
            self.volatility_look_back_periods,
            self.ma_moving_average_type,
            self.ma_moving_average_parameter,
            self.ma_moving_average_1,
            self.ma_moving_average_2
        ]

