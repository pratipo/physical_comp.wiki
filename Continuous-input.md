### ADC
What if we want to read the amount of light in a room or the acceleration of our Arduino when being thrown with a slingshot?

The Atmega micro-controller features an ADC (analog to digital conversion) to fulfill this task!

### Software
As you can see in the reference for [analogRead()](http://arduino.cc/en/Reference/analogRead) this function takes one argument: 
* the pin where we are reading or sensing the value.

As in _digitalRead()_, the function returns:
* a value that we can capture using a variable, for example. This time Arduino will transform any voltages between 0V to 5V in a number in the (10 bit) 0-1023 range.

### Hardware & Pins!!!
Again the voltages should range from 0V to 5V. Not above 5V because the Arduino would get damaged!  So, 0V is mapped to 0, 5V to 1023, 2.5V to 512 and so on and so forth. This feature of the Atmega micro-controller is **only available at some pins**! Only the pins called **A0, A1, A2, A3,...** can be used to read a continuous voltage (between 0V-5V and with a 10bit resolution).

### Sensors
The most common of passive sensors used with this feature are **variable resistors**. Their resistance varies according to some (more or less) isolated environment variable: for example temperature. Examples include:
* Thermistors, for reading the temperature
* Ldr, for reading light intensity
* Potentiometers, for reading an angular position
* Bending sensors, for reading an amount of pressure or movement

### Analog Eletronics
Therefore, regardless of their characteristic variable, all these are used in the same way. But there is a problem! We don't measure resistance but voltage… Luckily there is a law that relates them called Ohm's law:
```
V = I * R
````

We can uses it to build a topology called _**voltage divider**_ that will map a change of resistance to a change of voltage:

![alt text](http://web.mit.edu/rec/www/workshop/voltage-divider.gif)

Setting Vin and Z1 and using a variable resistor in Z2 we will get proportional voltages in Vout.

Using a _pot_, for example, is done in the exact same way. Here the pot integrates the two resistors inside so when the pot shaft is moved both resistors change in opposite directions, their added resistance always being constant.

![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pot_diagram.png "a potentiometer inside!")
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pot_schematic.jpg "a variable resistor/potentiometer")

[AnalogInput Tutorial](http://arduino.cc/en/Tutorial/AnalogInput)

If you understand the inner logics of the pot you could, for example, built this [diy pot using wearable materials](http://www.kobakant.at/DIY/?p=178), like the Kobakant team did.