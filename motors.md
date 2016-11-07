Electric motors can be classified according to the kind of current they are designed for. We will only cover DC motors.

###Brushed motors
An internal commutation mechanism ensures polarity switching in the coil and thus perpetual rebellion: movement. 

![motor](https://upload.wikimedia.org/wikipedia/commons/7/73/Ejs_Open_Source_Direct_Current_Electrical_Motor_Model_Java_Applet_%28_DC_Motor_%29_80_degree_split_ring.gif)

This motors are designed for a specific max voltage and current rate. They generate a specific torque. Normally the torque is quite small and the speed is very high.

The brushes wear out with time and need replacement. For higher speeds/less maintenance application brush-less motors can be used.

####Drivers
Due to the back emf a driver is of some kind is required. If no direction control is required a simple commuter/amplifier in parallel with a protection diode is sufficient. Lots of commercial chips can be used to substitute this. 
If direction switching is needed an h-bridge configuration is a common solution.

![h-bridge](http://blog.solutions-cubed.com/wp-content/uploads/2012/06/h-bridge_thumb.png)

Probably the most popular h-bridge chip is the [L293](https://cdn-shop.adafruit.com/datasheets/l293d.pdf).

![L293](http://1.bp.blogspot.com/-8CcHWDFdjGA/Vrth86HIT7I/AAAAAAAABzY/GHh4INCmycU/s1600/P3.png)
 

###Servomotors
Thesemotors consist of a closed loop system with some reduction, all paired to a dc motor. Normally servos only cover a rotation range (180 degrees), but the closed loop allows for a fine positioning. Reduction gears give the motor a lot of torque (rotation force), since most of the times very high speeds are not necessary.

![servo tear down](http://www.mrrobot.com/images/ms455dgm.gif)

#### Driverless
Servos don't need to be driven. Connect them to power (normally small servos are 5V) and data (a pwm signal).

###Stepper motors
The stepper motor is known by its property to **convert a train of input pulses (typically square wave pulses) into a precisely defined increment in the shaft position**. **Each pulse moves the shaft through a fixed angle**.

Stepper motors effectively have multiple "toothed" electromagnets arranged around a central gear-shaped piece of iron. The electromagnets are energized by an external driver circuit or a micro controller. To make the motor shaft turn, first, one electromagnet is given power, which magnetically attracts the gear's teeth. When the gear's teeth are aligned to the first electromagnet, they are slightly offset from the next electromagnet. This means that when the next electromagnet is turned on and the first is turned off, the gear rotates slightly to align with the next one. From there the process is repeated. Each of those rotations is called a "step", with an integer number of steps making a full rotation. In that way, the motor can be turned by a precise ang

There are lots of types of steppers but the most popular are the bipolar. These motors have a single winding per phase. The current needs to be reversed to change the winding polarity and thus driving these (compared to unipolar stepper, for example) is more complex. Nevertheless the abundance of drivers with increasing features and decreasing cost makes the bipolars a very efficient option.

![stepper diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/6/67/StepperMotor.gif/200px-StepperMotor.gif)

![stepper windings](http://www.phidgets.com/wiki/images/c/c8/Stepper_back_web.jpg)

####Drivers
Stepper motors can be driven with simple h-bridges, but often a dedicated stepper driver is used. These drivers feature, among others, microstepping, in order to increase the "resolution" of the motor while reducing the resonance/noise of it while spinning.

![A4988](https://a.pololu-files.com/picture/0J3360.600.png?d94ef1356fab28463db67ff0619afadf)
