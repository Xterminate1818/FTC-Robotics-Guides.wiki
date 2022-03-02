The code we write can be divided into *variables* and *functions*. In the lesson [[Variable Basics]] we discussed how data can be stored and manipulated. In this lesson, we will discuss what functions are, where they are useful, and how to write our own.

So what exactly are functions?

If we were to compare Java to a real language, functions would be similar to verbs. They represent what we want our program to do. In order to use a function, we first must define what the function does. We might imagine a function that moves the robot forward 4 inches would be:
* Spin the drive motors at full power
* Wait until the robot has moved 4 inches
* Stop the drive motors

It is easy for a human to read these instructions and figure out exactly what it is the robot ought to do. This is because we already have an idea of which motors are "drive motors", how to measure distance in inches, and so on. In order for a computer to follow these instructions, we have to "teach" it how to do these things. This means defining even more functions!

To start, we could write a function to make the drive motors go forward:
* Spin the back left motor at power 1 (full power forward
* Spin the back right motor at power -1 (full power backwards because the motors are mirrored.)

Next, we could write a function to stop the drive motors:
* Spin the back left motor at power 0
* Spin the back left motor at power 0

However, what if we later decided we only wanted to spin the motors at half power? or 1/4th power? It is unrealistic to write a new function for every possible power we could apply to our motor. This is where function **arguments** come in.

We could instead write a single function like so:
* Spin the back left motor at power *n*
* Spin the back right motor at power *-n*

In this case, we are using a variable *n* that could be any number that we provide the function. The function spins the left motor at the power given by *n*, and the right motor by negative *n*. This single function can be used to spin the drive motors at any power, and even stop them if *n* is equal to 0. Function arguments are put in parentheses `()` after the name of the function. If the function does not take any arguments, we simply leave an empty set of parentheses.

Finally, some functions `return` values. In this example, we need a function that calculates the distance the robot has traveled and gives us back this number. The `return` keyword immediately exits the function and gives back a value. Therefore, our function to find the distance would look like:
* Ask the motor encoders how many rotations they have made
* Convert the motor rotations to inches traveled
* **Return** the inches traveled

Now that we have defined functions that can move and stop the robot, as well as track its position. We can use these functions to complete the original goal of traveling forward 4 inches. Even better, we can use the functions we already have to travel any distance we want, forward or backwards. When a function can be used in many different ways, it is known as *polymorphic*. In other words, its very useful! We should always aim to make functions that are *polymorphic* rather than designed for a single purpose.

So far we have described how functions work. In [[Functions in Action]] we will go over specific examples written in Java.