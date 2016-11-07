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
These consist of a closed loop system with some reduction. Normally they will only cover a rotation range, but the closed loop allows for a fine positioning. Reduction gears give the motor a lot of torque, since often very high speeds are not necessary.

#### Driverless

###Stepper motors
blab blab

####Drivers