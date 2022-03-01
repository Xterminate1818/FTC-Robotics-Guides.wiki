Java, just like any real world language, has grammar. Some grammar rules are set in stone, and must be followed in order for a program to be valid. Others are not technically required, but it is considered poor form not to follow them.

### Semicolons
The first grammar rule to remember is that all instructions must end with a semicolon `;`. Java uses the semicolon in a similar way to how English speakers use the period at the end of our sentences. Here are a few examples of the semicolon in action:
* `int num = 0;`
* `num = 2 * 2;`
* `doSomething();`

Semicolons are the only indication Java has that one instruction is ending and another is beginning. While it is good practice to put each instruction on its own line, Java does not care if multiple instructions are on the same line (`int num; num = 0;` is valid.)

Not everything in java ends with a semicolon. The three exceptions are `if()`, and `while()`, and `for()`. These keywords modify the instruction that comes after them. 
* `if()` takes a conditional value inside of the parentheses. If the conditional is true, the next instruction is run. Otherwise it is skipped.
* `while()` also takes a conditional value inside of the parentheses. The next instruction will be repeated so long as the conditional is true. 
* `for()` is more complicated and less useful for Robotics. It will be covered in its own lesson.
* Function and Class definitions also do not end with a semicolon. They will be covered in their own lessons.

### Brackets
Sometimes it is necessary to group together several instructions. Maybe we want multiple instructions to run using a single `if()` or `while()` statement. This is done using curly brackets `{}`. For example:
```
int x = 0;
if (5 == 5) 
    x = 5;
if (x == 5) {
    x = 10;
    x = x * 5;
}
```
The first if statement will only run the instruction `x = 5;` while the second will run both `x = 10` and `x = x * 5;` because they are wrapped in curly brackets. 

### Coding Style
Java is very lenient with spacing and line breaks. So long as we have at least one space between keywords,the program is still technically valid. This is **NOT AN EXCUSE** to put spaces and line breaks wherever you please. This will lead to code that is extremely hard to read. The following is identical to the previous code written in a way that is intentionally hard to understand:
```
int 
x= 0;
if(
5==5) x = 5;
if(x ==5
) 

{
 x = 10;
    x = x * 5;}
```
While they may seem different to us, Java cannot distinguish between this program and the one before it. The only difference between the two are the spaces and newlines. Even if it doesn't effect the performance of your program, it is important to write code in a consistent and easily understandable way. Here are a few rules of thumb to keep in mind:
* Avoid multiple instructions on a single line (if there's more than one semicolon on one line, that's a problem)
* Put a single space between keywords, symbols, and variable names. (`int x = 0;` instead of `int x=0;`.)
* Every `if`, `while`, and `for` statement should use brackets, even if they only contain a single instruction.
* Opening brackets `{` should on the same line as the statement that is using it. Closing brackets `}` should be on their own line.
    ```
    if (1 + 2 == 3) {
        doSomething();
    }
    ```
* Code should be indented to indicate which set of brackets it is inside. Indent by one tab when inside of one set of brackets, two tabs when inside of two sets of brackets, etc..
    ```
    {
        int x = 0;
        {
            x = 2;
        }
        x = x + 5
    }
    ```
* Even if you ignore all of the above, **BE CONSISTENT.** Poor but consistent formatting is better than good but inconsistent formatting. 