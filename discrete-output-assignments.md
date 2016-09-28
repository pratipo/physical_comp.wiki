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

Generate a drawing of the circuit (you can use [Fritzing](https://www.google.es/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjoqqq9oLLPAhXOzRoKHTB6D8gQFggcMAA&url=http%3A%2F%2Ffritzing.org%2F&usg=AFQjCNEtgG3nzu9SAOi4CgaEvIzHLvO7MQ&sig2=1-L8tP5WniGnN7hmjOu0IQ&bvm=bv.134052249,d.d2s))