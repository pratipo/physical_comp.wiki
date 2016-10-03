```c
digitalRead(pin)
```
As you can see in the reference this function takes one argument: 
* the **pin** where we are reading or sensing the value.

Since the output of the function is binary the return will be 0/1, or LOW/HIGH... but the actual voltages should range from 0V to 5V. Not above 5V because the arduino would get damaged. Ideally not in-between… but that's it's almost impossible due to environmental noise and so on.

So arduino will transform any voltages between 0-2V into 0 (false) and any between 3-5V into 1 (true).

The kind of sensors used with this feature are those which map a variable that can have only two states. Some eamples:
* push button
* switch
* tilt sensor

For this kind of sensors we will create a circuit loop which for one of the states will attach GND or 5V to the reading pin. While the circuit is open we need a pull-up or pull-down resistor in order to remove the environmental electro-magentic noise.

![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pull_resistors.png "pull up and pull down")
http://arduino.cc/en/tutorial/button

### INPUT_PULLUP
An easier way to use _digitalRead_ is building a simpler circuit. We can use the pull-up resistor arduino is using internally, and therefore we only need to connect the button to ground and the reading pin. Since we are using a _pull-up resistor_, if we are using a normally-open button we  will read LOW when we press it and HIGH when we release it. The opposite with a normally-open button.
To use this feature we need to enable the _pull-up_  and to do so we will change _pinMode_ from _INPUT_ to _INPUT_PULLUP_.

You can check this [experiment](https://www.arduino.cc/en/Tutorial/InputPullupSerial) to experiment with it. 