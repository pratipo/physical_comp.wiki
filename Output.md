We use the word **output** to refer to those ports where the voltage can be set by the user. Arduino has two “kinds” of outputs. Although both types do the same, set the voltage (according to the Arduino ground) between 0V and 5V, one is discrete binary while the other is a pseudo-analog continuous. Binary meaning only to states can be set up: either 0V or 5V. Continuous meaning there are many intermediate values between 0V and 5V.

The Atmega micro-controller in the core of Arduino has 20 pins interfaced for easy use. Actually all the pins can be used as output. But only 6 pins can simulate the analog type mentioned above. The pins are numbered and those which support analog output feature a symbol next to their number: **~**.

For binary output we use the function **digitalWrite()**, while for analog we use **analogWrite()**.

But first thing we need to do when we want to use a pin is to set its function: number of pin and OUTPUT or INPUT using the pinMode() function. For example for pin 10 as an output:

```c
pinMode(10, OUTPUT);
```

We call **actuators** to the those components which produce an effect on the environment, they release some energy in a specific way:
* light (light bulbs, leds, etc)
* movement (motors, alloys, relays, servo motors, etc )
* heat (light bulbs, resistances, etc)
* ...

Therefore we can control anything that is directly powered with electricity or can be driven with it… (so, almost everything!!!)