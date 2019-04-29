### Relational Operators
Used to compare numbers to determine relative order

|Operators |Meaning |
|----------|--------|
|> |Greater than |
|< |Less than |
|>= |Greater than or equal to |
|<= |Less than or equal to |
|== |Equal to |
|!= |Not equal to |

### The `if` Statement
Allows statements to be conditionally executed or skipped over.
Models the way we mentally evaluate situations:
>“If it is raining, take an umbrella”

>“If it is cold outside, wear a coat.”

General Format:
```
if (expression)
   Statement;
```

To evaluate:
- if the *expression* is true, then *statement* is executed
- if the *expression* is false, then *statement* is skipped

if statement notes
- Do not place ; after (expression)
- Place statement; on a seperate line after (expression), indented:

        
        if (score > 90)
          grade = ‘A’;
        
- Be careful testing floats and doubles for equality 
- 0 is false; any other value is true

### Expanding the if statement
To execute more than one statement as part of an if statement, enclose them in {}:
```
if (score > 90)
{
   grade = ‘A’;
   cout << “Good Job!\n”;
}
```
- {  } creates a __block__ of code

### 4.4 the if/else statement
- Provides 2 possible paths of execution
- Performs one statement or block if the expression is true, otherwise performs another statement or block

General format:
```
if (expression)
	Statement1; // or block
else
	Statement2; // or block
```

### 4.5 Nested if statements
- An if statement that is nested inside another if statement
- Nested if statements can be used to test more than one condition

### 4.6 The if/else if statement
- tests a series of conditions until one is found to be true
- often simpler than using nested if/else statements
- can be used to model thought processes

if/else if Format:
```
if (expression)
	Statement1; //or block
else if (expression)
	Statement2; //or block
	.
	. // other else ifs
	.
else if (expression)
	Statementn; //or block
```

### 4.8 Logical Operators
- Used to create relational expressions from other relational expressions

|Operators |Meaning |Explanation |
|----------|--------|------------|
|&& |	AND		|new relational expression is true if both expressions are true |
| \| \| |	OR		|New relational expression is true if either expression is true |
|! |	NOT		|Reverses the value of an expression- true expression becomes false, and false becomes true |

 - ! has highest precedence, followed by &&, then ||

### 4.14 The switch statement
- Used to select among statements from several alternatives
- In some cases, can be used instead of if/else if statements

Switch statement format:

```
switch (expression)  //integer
{
	Case exp1: statement1;
	Case exp2: statement2;
	.
        .
        .
	Case expn: statementn;
	Default:   statementn+1;
}
```
- Switch statement requirements
  1) Expression must be an integer variable or an expression that evaluates to an integer value
  2) Exp1 through expn must be constant integer expressions or literals, and must be unique in the switch statement
  3) Default is optional but recommended
- Break statement
  - Used to exit a switch statement
  - If it is left out, the program “falls through” the remaining statements in the switch statement


