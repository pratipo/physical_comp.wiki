These are some light patterns that you can try to program. You can try **first without loops** and **then refactor the code: make it more efficient and maintainable by using loops**.

Read the patterns as...
* ```x```led is on
* ```.```led is off
* ```each row```the sequential state (give it a 1000 milliseconds delay)

#### Patterns
* “rolling led” (4 leds, 4 states)
```
x...
.x..
..x.
...x
```

* “bouncing led” (4 leds, 6 states)
```
x...
.x..
..x.
...x
..x.
.x..
```

* “negative rolling led” (4 leds, 4 states)
```
.xxx
x.xx
x..x
xxx.
```

* “vu meter” (4 leds, 4 states)
```
x...
xx..
xxx.
xxxx
```

* "v" (6 leds, 4 states)
```
......
x....x
.x..x.
..xx..
```

* "negative v" (6 leds, 4 states)
```
xxxxx
xx.xx
x...x
.....
```

* “random led”: turn one of the leds on [randomly](https://www.arduino.cc/en/Reference/Random), turn it off, start again (5 leds, random sequence)

_Remember to [comment](http://arduino.cc/en/Reference/Comments) the code_.

Generate a drawing of the circuit (you can use [Fritzing](http://fritzing.org))