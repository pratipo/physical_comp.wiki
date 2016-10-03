Serial is the name given to a data transfer protocol. This is a bidirectional protocol that just using two wires can achieve pretty high transmission speeds (measured in bauds, such measure is called _baudrate_).

The arduino IDE ships with a serial monitor that allows us to communicate directly to a serial device on a chosen port. In this case we can set arduino to receive or transmit serial data and then use the console to read or send data the other way.

The serial communication can be used to keep track of the deployment of the code, its real-time working during runtime:
* variable value
* concretely, loop current iteration
* execution stage: whether a function is being executed, exited, etc

Before using the serial communication we need to initialize it. This is done, in the set-up -most of the time-, using the following code.

```c
Serial.begin(9600);  // prepare serial communication at 9600 bauds, transmission speed
```

To open the console click on the lens icon.
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/arduino_console.png "click to open the console!")

... and then set the baudrate to match your code (we set it to 9600, enough for printing some checkpoints...).
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/baudrate.png "click to open the console!")


## Serial output
Either in the set-up or loop functions, you can use the following code to send data to the console through the sub-serial port/cable.

```c
Serial.print("hello!");  // send some data (in this case some text, as indicated by the " & " symbols)
Serial.println("world!"); // send some data, and return (jump to next line)
```

The argument can also be a variable!

```c
int r = random(0,10);
Serial.println(r); // send some data, and return (jump to next line)
```


