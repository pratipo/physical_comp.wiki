Input? we use this word to refer to those ports where the voltage can be measured by our program. Arduino has two “kinds” of inputs. Although both types do the same, read the voltage (according to the arduino ground) between 0V and 5V, one is binary while the other is analog.

So, the same concept as for outputs. The atmega microcontroller in the core of arduino has 20 pins interfaced for easy use. Actually all the pins can be used as input. But only 6 have an adc attached: their are easy to find because are all grouped under the “analog in” layer.

For binary input we use the function digitalRead(), while for analog we use analogRead(). Remember first thing we need to do when we want to use a pin is to set its function: number of pin and OUTPUT or INPUT using the pinMode() function. For example for pin 10 as an input: pinMode(10, INPUT); that's it!!!
Ok! but… what is a sensor? We call sensors to those components which transform a energy-state from the environment into a potential difference (aka voltage). So actualy what sensors are useful is at measuring a variable source of energy, because this variation will transform into different voltages that later we can use to “decide uppon”.

The universe is matter and energy, so it's quite easy to grasp energy and transform it into electricity (at least non efficiently). Whenever that is not possible it's common to release some energy and measure how much is returned.

For instance: how to measure distance? distance is not energy or matter but can be related to speed, which is something very related to magnetic fields (like light or radio waves). This is the principle behind ultrasound distance sensors or TOF cameras.