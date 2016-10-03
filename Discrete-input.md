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

http://arduino.cc/en/tutorial/button

### input_pullup
An easier way to use digitalRead is building a simpler circuit. We can use the pull-up resistor arduino is using internally, and therefore we only need to connect the button to ground and the reading pin. Since we are using a pull-up resistor, if we are using a normally-open button we  will read LOW when we press it and HIGH when we release it. The opposite with a normally-open button.
To use this feature we need to enable the pull-up  and to do so we will change pinMode from INPUT to INPUT_PULLUP.

You can check this example to experiment with it. 