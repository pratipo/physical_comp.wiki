## Software
In order to install the IDE, the software that will allow us to control the Arduino board you can following your specific os instructions found in installing Arduino.
You will probably need to install some drivers in order to get the board recognized as such by the computer.
In order to be able to upload a program to Arduino you need to select in the IDE...

...the right board
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/selectboard.png "select the board model")

...the right port
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/selectport.png "select the serial port")

In windows you can check the COM... port under "device manager" (administrador de dispositivos).
In osx the port should be called tty.usb...

## Hardware
Arduino takes shape in many different boards, oriented to different purposes, costs, projects, easy-of-use, etc
the Lilypad board for example is used for wearables/e-textiles.

Arduino clones are exact replicas or derivatives with different names… …like paper-duino(external link) this is possible because Arduino is open hardware and open software, which means its design and sources are free for reproduction, modification, use, and so on.

A micro-controller is a sort of computer: it has some memory and can run a program (do basic operations like comparing and addition)
The Arduino board is a sort of an interface to its micro-controller (the chip in the middle of the board) pins (programmable physical connectors)

Each board has some tech specs hardware electronic specs.

### Pins
A pin is a conductive connector. These are the in-out ports of the Arduino.

Some pins are fixed voltage connectors used to build circuits, mainly:
* GND, which is ground (tierra) or reference voltage
* 5v

Other pins voltage (in relation to ground, or GND) can be set or read in time. To do so we use a c program.

### Circuits
The whole point of Arduino is to build reactive/interactive circuits around the micro-controller we have an IDE that allow us easily program it, and a board to interface easily its pins.

But we will most often need some support to build our prototype circuits.
We will use Fritzing for design and documentation.

And also we'll use a **protoboard** for real development.
The pins of a protoboard are connected in a very peculiar way to let the prototyping work be very quick and easy.
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/proto.gif "select the serial port")

Hey! a tupperware is very convenient for transporting prototype circuits :)

## Testing the ecosystem: hw+sw

Being introduced to Arduino generally consists in a real demonstration: the blink.
Blink is, of course, part software and part hardware, you can find the source in the Arduino website blink.
The code is also included in the examples.
![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/loadingblink.png "select the serial port").

the ecosystem

Arduino is part opensource sw, part opensource hw but specially is a community of people, mostly working under the opensource politics.

This means there is an incredible ammount out in the internet ready and happy to help you with your projects. You can for example find them in the arduino forum. As in any forum make sure to read the use instructions (read before you write, etc). the community is so big that you will rarely have to post questions since most of the time such questions will have been posted beforehand.
Don't miss the [docu](https://vimeo.com/18539129)!

## Reference
In the arduino website besides examples and tutorials you can find the [Language Reference](https://www.arduino.cc/en/Reference/HomePage), where most used expressions used in the arduino language are explained. This is a very important source and you should visit it whenever you have a doubt. Read carefully, this is a space with little literature but lots of information!
[check as an example the delay() function!](https://www.arduino.cc/en/Reference/Delay)

### Books
There are lots of books that Adress working with arduino: from Getting started with Arduino to Arduino Cookbook



