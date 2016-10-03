Conditionals allow to choose on run-time whether a code is executed or not.

We use the _if_, _else_ and _else if_ statements for such purpose. Such statements require a first _if_ statement. So you can not have a lonely _else_ or _else if_. The _if_ statement contains a condition which needs to be evaluated to _True_ or _False_. If the condition evaluates to true the code in the scope is executed.

```c
if (condition) {
  // this is the if scope. the code in here is executed if the condition evaluates to true
}
```

Not only True evaluates to true but also HIGH or 1.

Equally False, LOW or 0 evaluate to false.

If you have some code that needs to be run when some other doesn't, and opposite you can sue the _else_ statement. It doesn't have conditions since it will run whenever the _if_ condition evaluates to false.

```c
if (condition) {
  // this is the if scope. the code in here is executed if the condition evaluates to true
}
else {
  // this is the else scope. the code in here is executed if the condition evaluates to false
}
```