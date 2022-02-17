Often when programming we want to check if a certain statement is true or false. For example, it would be useful to know if the 'A' button on the controller is pressed, or if the left joystick has moved. To achieve this we use conditionals.
### Equality:
In math, the equals sign is used to indicate that two values are equal. In Java, we use the `=` symbol to assign a value to a variable. In order to compare a variables value rather than change it, we must use the `==` or double-equals statement. Put simply:
* `=` **TELLS** the computer that a variable is equal to another value.
* `==` **ASKS** the computer if a variable is equal to another value.

### Comparison:
The double-equals statement is not the only way to create a conditional. The following is a complete list of all comparisons that can be made in Java:

* A is equal to B: `A == B`
* A is not equal to B: `A != B`
* A is greater/less that B: `A > B` or `A < B`
* A is greater/less than or equal to B: `A >= B` or `A <= B`

Some conditionals compare the values of two booleans:
* A and B are true: `A && B`
* A or B is true: `A || B`
* A or B is true **BUT NOT BOTH**: `A ^ B`

### Inverse:

Putting an exclamation mark before a true or false value flips it. 

* `!true;` is equal to `false` (The inverse of true is false.)
* `!(52 < 25)` is equal to `true` (`52 < 25` is false, the inverse of false is true.)
* `!52 < 25` will give an error (52 is not a boolean, it does not have an inverse.)

### Order of Operations:

Conditionals have their own order of operations just like math operations (+ - * /). Conditionals are evaluated after the typical PEMDAS order. Conditionals are checked in the following order:
1. Relational (`>`, `<`, `>=`, `<=`)
2. Equality (`==`, `!=`)
3. XOR (`^`)
4. Logical AND (`&&`)
5. Logical OR (`||`)
