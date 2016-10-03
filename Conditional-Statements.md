Conditionals allow to choose on run-time whether a code is executed or not.

We use the if, else and else if statements for such purpose. Such statements require a first if statement. So you can not have a lonely else or else if. The if statement contains a condition which needs to be evaluated to True or False. If the condition evaluates to true the code in the scope is executed.
```c
if (condition) {
  // this is the if scope. the code in here is executed if the condition evaluates to true
}
```
Not only True evaluates to true but also HIGH or 1.

Equally False, LOW or 0 evaluate to false.

If you have some code that needs to be run when some other doesn't, and opposite you can sue the else statement. It doesn't have conditions since it will run whenever the if condition evaluates to false.

```c
if (condition) {
  // this is the if scope. the code in here is executed if the condition evaluates to true
}
else {
  // this is the else scope. the code in here is executed if the condition evaluates to false
}
```