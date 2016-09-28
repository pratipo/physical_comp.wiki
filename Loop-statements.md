Loop structures are very useful to optimize certain codes or parts of code. Therefore a program can avoid using loop structures only requiring more lines of code... and thus more time and resources to be maintained, modified, etc.
The syntax of a for loop is explained in the Arduino pages: [for loop structure](https://www.arduino.cc/en/Reference/For)

The structure is flexible and can be quite different from the typical one:

```c
for(int i=0 ; i<3; i++) { // print warning 3 times
  Serial.println(i);
}
```

For example:
```c
int i = 0;
int j = 0;
for( ; i<3; i++, j++) { // print warning 3 times
  Serial.print(i); Serial.println(j);
}
```

Several examples of for loops in action, according to different use scenarios:

* repetition
```c
for(int i=0; i<3; i++) { // print warning 3 times
  Serial.println("WARNING");
}
```
* counting
```c
for(int i=0 ; i<10; i++) { 
  Serial.print("this is iteration number "); Serial.println(i);
}
```
* incr/decr
```c
for(int i=0 ; i<10; i = i +5) { 
   Serial.println(i);
}
```
* exponential
```c
for(int i=0 ; i<100; i = i *2) {
  Serial.println(i);
}
```
* nested loops
```c
for(int i=0 ; i<10; i ++) {
  Serial.println(i);
  for(int j=0; j<10; j++){
    Serial.print("  "); Serial.println(j);
  }
}
```
