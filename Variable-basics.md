## Variable Types
Java uses **variables** to keep track of information in code. Variables are useful to track things like a Robot's position, orientation, and speed. Variables are divided up into different **types**, each designed for a different kind of information.
### Most useful types:
* **int**     - Any whole number, positive or negative. (1, 3, -2, 99999)
* **double**  - Any floating point number, positive or negative. Must contain a decimal point. (1.0, -2.5, 4.1212121)
* **boolean** - Either true or false, represented by 1 and 0 respectively.

Every type has limitations in the size or precision of the numbers they store. To account for this, Java has types with different sizes. We will almost never use these types, but it is important to learn what they are in case you see them in someone else's code.
### Alternate precision types:
* **float**   - Same as double, but less precise. Must end with the letter 'f'. (1.5f, -2.61F, 3.f)
* **byte**    - Any whole number between -128 and 127.
* **short**   - Any whole number between -32,768 and 32,767.
* **long**    - Much larger alternative to int, can store extremely large whole numbers. Must end with L (4L, 15L, 99999999999L)
## Creating Variables
### Declaration
Variables must be declared before they are used. Variable declarations follow the format `variable_type variable_name`, for example: `double ex` creates a variable with type "double" and with the name "ex".
### Assignment
Once a variable has been declared, we can assign it a value. Variable assignment follow the format `variable_name = value`, for example `ex = 2.5` assigns the value 2.5 to the variable "ex". This will only work if we have already declared a variable named "ex" with the type "double". 

Variable declaration can be done all at once, for example `double ex = 2.5;` would have the same effect as `double ex; ex = 2.5;`
In Java, "=" means the value before the equals sign is set equal to the value after it. This means `ex = 2.5;` is valid, but `2.5 = ex;` is not.

Boolean types can be assigned to either true or false, for example: `boolean t = true; boolean f = false;`. A boolean can also be assigned to a truth statement. `boolean b = 5 > x;` assigns b to true if the variable `x` is less than five, otherwise b is false. Truth statements can take many different forms, and will be covered in the next lesson.
## Working with variables
We can do math using variables just like any other number. Java will substitute the variable for its value when the code is run. Consider this example:

    int a = 5 + 5;
    int b = 30 - 10;
    int c = a - b;

The variable c is equal to -10 because a (10) - b (20) = -10.

Almost any operation that can be done on a calculator will work in Java. Addition and subtraction use + and - respectively. The symbol for multiplication is *, and division uses /. Java uses the correct order of operations, and will accept parentheses. To illustrate:

    double a = 1.5 * (2.0 + 4.0); // 9.0 
    double b = 3.0 + 16.0 / 4.0; // 7.0

Mixing and matching data types is usually allowed, but keep in mind a few quirks of Java:
* Assigning a decimal value to a whole number type **always rounds down**. `int round = 1.5` will set "round" to the value 1.
* Dividing a whole number by another whole number will round the result down, even when assigning to a floating point type. `double round = 3 / 2;` will set "round" equal to 1.0
* If either number in an operation contains a decimal, the result will as well.

    