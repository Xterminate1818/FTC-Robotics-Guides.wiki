In the very early days of programming, variables and functions were all that existed. This form of programming is referred to as Procedural. If FTC Robotics existed in the 1960's, we would set the power of a motor using a function that looked something like:
```
setPower([motor], [power]);
```
The first argument would specify which motor were referring to, and the second refers to the power we want to apply. However, this kind of programming is not very human readable for one crucial reason: **Grammar**.

Think about it like this: when I form a sentence, I typically structure it *noun, verb, adjective*. For example, "Sam kicked the ball 100 feet." The action comes after the actor that performed it. In Procedural programming this is reversed. We are essentially saying "Kicked Sam ball 100 feet." The function (*verb*) comes first, followed by the arguments (*noun and adjectives*.)

In modern Object Oriented programming, the grammar is much more similar to English. Setting the power for a motor is done by writing:
```
[motor].setPower([power]);
```
Language designers introduced the dot `.` symbol to refer to ownership. Variables can now own certain variables and functions so that they are specific to that particular variable. The `setPower` function belonging to one motor will only effect that specific motor. 