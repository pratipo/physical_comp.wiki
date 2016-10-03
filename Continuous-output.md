What if we want to make a led fade in and out?

There is a widely known trick in electronics: it's called _pulse width modulation_ (pwm). We will still work with binary states (0-5V) but changing them so fast that our perception will interpret the ouput as an intermediate state, rather than a fast frequency signal (a signal -light i.e.- that changes very very quickly).

![alt text](https://raw.githubusercontent.com/pratipo/physical_comp/master/contents_resources/pwm.png "0% 25% 50% 75% and 100% duty cicles pwm signals")

We don't need to worry about how it works… it's all done in the Arduino library. 
```c
analogWrite()
```
It also takes two arguments:
* again the **pin** where we are adjusting the output voltage
* this time the **value** must _range from 0 to 255_ ... that is 256 or 2⁸ values… because the Arduino uses 8 bits (1 byte) to encode the _duty cycle_ (the time rate of ON and OFF).

Fading a led is the typical example to introduce this feature.
Interestingly the Arduino website hosts two very similar examples: check carefully the _differences_. While programming there is never a single way to do things, and there is space for creativity in efficiency.
* [Fade](http://arduino.cc/en/Tutorial/Fade)
* [Fading](http://arduino.cc/en/Tutorial/Fading)