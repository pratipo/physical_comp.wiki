## Software
In order to install the IDE, the software that will allow us to control the Arduino board you can following your specific os instructions found in installing Arduino.
You will probably need to install some drivers in order to get the board recognized as such by the computer.
In order to be able to upload a program to Arduino you need to select in the IDE...

...the right board
![alt text](https://github.com/adam-p/48.png "select the board model")

...the right port
![alt text](https://github.com/adam-p/48.png "select the serial port")

In windows you can check the COM... port under "device manager" (administrador de dispositivos).
In osx the port should be called tty.usb...

## Hardware
Arduino takes shape in many different boards, oriented to different purposes, costs, projects, easy-of-use, etc
the Lilypad board for example is used for wearables/e-textiles.

Arduino clones are exact replicas or derivatives with different names… …like paper duino(external link) this is possible because Arduino is open hardware and open software, which means its design and sources are free for reproduction, modification, use, and so on.

A micro-controller is a sort of computer: it has some memory and can run a program (do basic operations like comparing and addition)
The Arduino board is a sort of an interface to its micro-controller (the chip in the middle of the board) pins (programmable physical connectors)

Each board has some tech specs hardware electronic specs.

## Pins
A pin is a conductive connector. These are the in-out ports of the Arduino.

Some pins are fixed voltage connectors used to build circuits, mainly:
* GND, which is ground (tierra) or reference voltage
* 5v

Other pins voltage (in relation to ground, or GND) can be set or read in time. To do so we use a c program.

