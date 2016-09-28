To produce discrete output (either 0 or 5 volts) on any programmable pin of the Arduino we use the function **digitalWrite()**. As you can see in the [arduino reference](https://www.arduino.cc/en/Reference/DigitalWrite) syntax this function takes two arguments (kinds of options or parameters):

```c
digitalWrite(pin, value)
```

* the **pin** where we are adjusting the voltage
* the **value**, which is binary as we have discussed above. It can be LOW or HIGH, which basically are equivalents for 0 and 1, or FALSE and TRUE. 

The most basic example is the [blink](https://www.arduino.cc/en/Tutorial/Blink) program.