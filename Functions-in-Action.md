Previously we described three hypothetical functions, one two spin the motors at a given power, one to track the distance the robot has traveled, and one that makes use of the previous two to travel forwards 2 inches. In this lesson, we will go through how we might implement these functions in real code.

We will assume that we already have two motors declared elsewhere in code, `backRightMotor` and `backLeftMotor`. 

### Driving Function
Here is one way we could define the function to drive at a given power:
```
void setMotorPower(double power) {
    backRightMotor.setPower(power);
    backLeftMotor.setPower(power);
}
```
Lets analyze this piece by piece...
* The first word, `void`, refers to what the function returns. In this case we aren't returning anything, so we use the keyword `void` to indicate that
* Next is the name we give the function, `setMotorPower`. This can by any word, but it must not contain spaces, special characters, or begin with a number.
* You may remember that function arguments are in parentheses after the function name. 