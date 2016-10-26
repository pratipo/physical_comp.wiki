Another way of programming a cyclic counter is using the [modulo](https://www.arduino.cc/en/Reference/Modulo) operator.

```c
...
if (millis()%1000 == 0){
 // this will execute every 1000 milliseconds... (when the modulo outcome is 0)
 // be carefull not to use (long) delays... or you will skip some of the "ticks"
}
...
```