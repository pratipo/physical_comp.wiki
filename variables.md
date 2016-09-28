These are one of the most basic construction bricks that almost any programming language consist of.
Variables are handy to optimize code, and sometimes essential.

For example in the following example we can use a variable to retain the port number where we connect the blink led. If we need to change it, we will have a centralized place where the value is defined.

```c
int led;
void setup() {
  led = 13;
  pinMode(led, OUTPUT);
}
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

Another use of variables is as a parameter that can change value dynamically on the run-time! This is something can not be programmed without the use of variables. 

```c
int current = 0;
void setup() {
  Serial.begin(9600);
}
void loop() {
  current = current + 1;
  Serial.print(current);
  delay(1000);
}
```

Before using a variable we need to create it, to indicate we are going to use it. This is called "declaration", and the syntax is very simple:
We need to write the type of the variable followed by the name given to it (which must start by a non-numeric character).

types:
* integer
* float
* boolean
* ...

Examples of variable declarations:

int numberOfLeds;
float amount;
int numLeds = 5; // declaration & value assignment (initialization)


Specifically related to variables there are the so called operations, arithmetic actions we can use to abstract specific situations in nature, logic, etc

Operations
* +
* -
* *
* /
* = (assignment)


Examples of operations in use:

```c
void setup() {
  Serial.begin(9600);
}
void loop() {
  Serial.print(1+1);
  delay(1000);
}
```
```c
void setup() {
  Serial.begin(9600);
}
void loop() {
  int a = 3;
  int b = 4;
  Serial.print( a*b+b/(a+b) );
  delay(1000);
}
```
```c
void setup() {
  Serial.begin(9600);
}
void loop() {
  int a = 3;
  int b = a*a;
  Serial.print( b );
  delay(1000);
}
```
