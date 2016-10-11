What if we want to read the amount of light in a room or the acceleration of our Arduino when being thrown with a slingshot?

This time there is no low-level trick, but again we don't have to worry much: the Atmega micro-controller features an ADC (analog to digital conversion) to fulfill this task!

As you can see in the reference for [analogRead()](http://arduino.cc/en/Reference/analogRead) this function takes one argument: the pin where we are reading or sensing the value.

Again the voltages should range from 0V to 5V. Not above 5V because the Arduino would get damaged. This time Arduino will transform any voltages between 0V to 5V in a number in the (10 bit) 0-1023 range. So, 0V is mapped to 0, 5V to 1023, and 2.5V to 512 i.e.

The most common of passive sensors used with this feature are **variable resistors**. Their resistance varies according to some (more or less) isolated environment variable: for example temperature. Examples include:

* Thermistors, for reading the temperature
* Ldr, for reading light intensity
* Potentiometers, for reading an angular position
* Bending sensors, for reading an amount of pressure or movement
* Therefore, regardless of their characteristic variable, all these are used in the same way. But there is a * * Problem! We don't measure resistance but voltage… Luckily there is a law that relates them called Ohm's law:

```
V = I * R
````

We can uses it to build a topology called “voltage divider” that will map a change of resistance to a change of voltage:

![alt text](http://web.mit.edu/rec/www/workshop/voltage-divider.gif)

Setting Vin and Z1 and using a variable resistor in Z2 we will get proportional voltages in Vout.

Using a pot, for example, is done in the exact same way. Here the pot integrates the two resistors inside so when the pot shaft is moved both resistors change in opposite directions, their added resistance always being constant.

![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pot_diagram.png "a potentiometer inside!")
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pot_schematic.jpg "a variable resistor/potentiometer")

[AnalogInput Turorial](http://arduino.cc/en/Tutorial/AnalogInput)

This is an example of a [diy pot using wearable materials](http://www.kobakant.at/DIY/?p=178), by the Kobakant team.