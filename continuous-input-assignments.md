Build and program the following systems
* Read a pot, thermistor or ldr (both are available at the lab). Spit out its (changing) value using Serial.
* ... and use its value to control the rate (speed) of a blinking led, in straight and inverse ways. Check the use of _map()_ function (in the arduino reference).
* ... and set a threshold value to control whether a led turns on or off.
* Use two analog sensors (variable resistors) and assign them a threshold value to control a led. For example: use to pots and only turn the led on when both are above 75% (of their turning range).
* Adjusting the output to a specific range of values: (Serial)Print the voltage that you get in your analog pin to the serial. You should get numbers from 0 to 1023. Now, print this value in the 0 to 5 range to see the voltage that you are getting in the pin. Use the _map()_ function (in the arduino reference).
* Control the number of leds that are ON using a thermistor/ldr/pot: build a vue-meter.
* ... and use a push button to reverse its direction.
* ... add other features.

_Remember to [comment](http://arduino.cc/en/Reference/Comments) the code_.

Generate a drawing of the circuit (you can use [Fritzing](http://fritzing.org))

Upload your codes to github -using github desktop- and send me the link if you want me to have a look/you have questions. You can use the wiki, but keep it tight.