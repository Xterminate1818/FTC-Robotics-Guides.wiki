Often when programming we want to check if a certain statement is true or false. For example, it would be useful to know if the 'A' button on the controller is pressed, or if the left joystick has moved. To achieve this we use truth statements, otherwise known as conditionals.

In math, the equals sign is used to indicate that two values are equal. In Java, we use the `=` symbol to assign a value to a variable. In order to compare a variables value rather than change it, we must use the `==` or double-equals statement. Put simply:
* `=` **TELLS** the computer that a variable is equal to another value.
* `==` **ASKS** the computer if a variable is equal to another value.

The double-equals statement is not the only way to create a truth statement. The following is a complete list of all comparisons that can be made in Java:

* A is equal to B: `A == B`
* A is not equal to B: `A != B`
* A is greater/less that B: `A > B` or `A < B`
* A is greater/less than or equal to B: `A >= B` or `A <= B`

Some truth statements compare the values of two other truth statements:
* A and B are true: `A & B`
* A or B is true: `A | B`
* A or B is true **BUT NOT BOTH**: `A ^ B`

Putting an exclamation mark before a true or false value flips it. The expression `true == !false` is true, because the opposite of false is true.

Comparisons can be combined with math operations. Comparisons are made after math operations are complete. The expression `5 <= 4 + 9` is true because 4 + 9 (13) is greater than 5.
