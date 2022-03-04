Previously we described three hypothetical functions, one two spin the motors at a given power, one to track the distance the robot has traveled, and one that makes use of the previous two to travel forwards 2 inches. In this lesson, we will go through how we might implement these functions in real code.

We will assume that we already have two motors declared elsewhere in code, `backRightMotor` and `backLeftMotor`. 

### Driving Function
Here is one way we could define the function to drive at a given power:
```
void setMotorPower(double power) {
    backRightMotor.setPower(power);
    backLeftMotor.setPower(-power);
}
```
Lets analyze this piece by piece...
* The first keyword is the type of the variable that is returned. The type `void` is one that we have not covered, but we can think of it as essentially meaning "nothing." This function returns nothing, so its type is `void`
* Next is the name of the function: `setMotorPower`. This can be anything, but it should be descriptive of what the function does.
* After the functions name comes its arguments inside parentheses. Function arguments are similar to regular variable declarations except that they do not end with a semicolon. Functions with multiple arguments separate them with commas.
* Finally we have the body of the function wrapped in curly brackets `{}`. This is the code that is run when the function is used. We can use the arguments we defined above just like regular variables. Here we use the `power` argument of type `double` to set the power of our two motors.
### Calling Functions
Defining a function does not actually do anything on its own. We have to use the function somewhere in our code in order for it to take effect. This is called "calling" a function. We do this by typing the name of the function followed by the functions arguments inside parentheses. For example:
```
setMotorPower(0.5);
```
will execute the function we just wrote using the value `0.5` as an argument. If the function has no arguments, we still have to provide an empty set of parentheses.

### Functions are EVERYWHERE
Java has hundreds of pre-written functions. In addition to these, FTC provides many more functions specific to controlling our robot. Any time you see a set of parentheses after a word, you can usually assume that word refers to a function. 