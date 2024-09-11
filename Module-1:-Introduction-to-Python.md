## Table of Contents

- [The Urgency of Python Programming Language](#the-urgency-of-python-programming-language)
- [Installation on Windows](#installation-on-windows)
- [Basic Python Rules](#basic-python-rules)
    + [Statement Writing](#statement-writing)
    + [String Writing](#string-writing)
    + [Case Writing](#case-writing)
    + [Program Block Writing](#program-block-writing)
    + [How to Write Comments](#how-to-write-comments)
- [Variables and Data Types](#variables-and-data-types)
    + [Variable Writing Format](#variable-writing-format)
    + [Variable Writing Rules](#variable-writing-rules)
    + [Deleting Variables](#deleting-variables)
    + [Data Types](#data-types)
    + [Types of Data Types](#types-of-data-types)
    + [Data Type Conversion](#data-type-conversion)
- [Input and Output](#input-and-output)
- [Operator](#operator)
    + [Arithmetic Operators](#arithmetic-operators)
    + [Assignment Operators](#assignment-operators)
    + [Comparison Operators](#comparison-operators)
    + [Logical Operators](#logical-operators)
    + [Bitwise Operators](#bitwise-operators)
    + [Ternary Operators](#ternary-operators)

## The Urgency of Python Programming Language

### What is Python?
Python is a popular programming language. This language was created by Guido van Rossum, and released in 1991.

This language is used for:
- web development (server side),
- software development,
- mathematics,
- system scripting.

### What can Python do?
- Python can be used on the server to create web applications.
- Python can be used with software to create workflows.
- Python can connect to database systems. Python can also read and modify files.
- Python can be used to handle large data and perform complex mathematics.
- Python can be used for rapid prototyping, or for developing production-ready software.

### Why Python?
- Python can be used on multiple platforms (Windows, Mac, Linux, Raspberry Pi, etc.).
- Python has a simple syntax that is similar to English.
- Python has a syntax that allows developers to write programs with fewer lines than some other programming languages.
- Python runs on an interpreter system, which means that code can be executed as soon as it is written. This means that prototyping can be done very quickly.
- Python can be treated as procedural, object-oriented, or functional.

### Things to know
- Python is designed to be easy to read and has some similarities to English with mathematical influences.
- Python uses new lines to complete a command, unlike other programming languages ​​that often use semicolons or brackets.
- Python relies on indentation, using spaces, to define scope; such as the scope of loops, functions, and classes. Other programming languages ​​often use curly brackets for this purpose.

## Basic Python Rules
Before we start coding there are some rules in the Python programming language that we need to pay attention to.

### Writing Statements
A statement is an instruction or command sentence that the computer will execute.

example:
```python
print("Hello World")
day = "Tuesday"
```

Writing one statement does not end with a semicolon.
But if we want to write multiple statements we must end them with a semicolon.

example:
```python
print("Hello"); print("World")
day = "Monday"; year = 2024
```
However, writing more than one statement in one line is not recommended, because it will be difficult to read.

### Writing Strings
A string is a text or a collection of characters.
Strings in programming are usually written wrapped in quotation marks.
Can use single or double quotation marks.

example:
```python
title = "Learn Python Programming"
month = 'February'
```

or we can also use triple quotation marks
example:
```python
title = """Learn Python Programming""
month = '''February'''
```

### Writing Case
Case is a way of writing uppercase and lowercase letters in identifiers such as variables, functions, or file names.

Writing syntax in Python is case-sensitive, meaning that uppercase and lowercase letters are considered different.
example:
```python
title = "Learn Python Basics"
Title = 'Learn to Create Python Programs'
```
in the example above `title` is considered different from `Title`

### Writing Program Blocks
A program block is a collection of several statements combined in one block.
Writing program blocks must be indented (2x/4x spaces or tabs).

wrong example:
```python
## if branching block
if username == 'CSSMoRa':
print("Welcome Admin")

## for branching block
for i in range(10):
print i
```

correct example:
```python
## if branching block
if username == 'CSSMoRa':
print("Welcome Admin")

## for branching block
for i in range(10):
print i
```
there are several types of blocks in Python, namely
* Branching Block
* Loop Block
* Function Block
* Class Block
* Exception Block
* With Block

### How to Write Comments
A comment is a line of code that will not be executed. Comments are used to provide additional information and to disable code. There are several ways to write comments in Python programming.

1. Using the Hashtag (#)
example:
```python
# this is a comment
# using the hashtag
```
2. Using quotation marks
In addition to enclosing text (strings), quotation marks can also be used to create comments.
example:
```python
" this comment uses double quotes"
' this one uses single quotes'
```
Writing comments using quotation marks is not recommended, usually people prefer to use the hashtag
3. Using Triple Quotations
While triple quotation marks are usually used to write documentation.
example:
```python
class Fence:
    """fence class is used to create fence objects. Created just as an example"""
    def __init__(self, color, height, material):
        self.color = color
        self.height = height
        self.material = material

## Accessing class documentation
print Fence.__doc__
input('\npress [enter] to see class help (documentation): ')
help(Fence) # to see class documentation
```
## Variables and Data Types
A variable is a place to store data, while a data type is the type of data stored in a variable.

Variables are mutable, meaning their values ​​can change.

![example_of_variables_and_data_types](https://github.com/Sirund/materi_python/assets/120204570/3a2bf2e6-eb3c-4759-b56a-9ea25cc3ea1f)

### Variable Writing Format
The variable writing format is like this
```python
variable_name = [value]
```

example:
```python
day = "Tuesday"
date = 19
```
We can see the contents of a variable by using the `print()` function.

### Variable Writing Rules
1. Variable names may begin with a letter or underscore (_), for example: name, _name, myname, variable_name.
2. The next character can be a letter, underscore (_) or number, for example: __name, n2, value1.
3. Characters in variable names are case-sensitive. This means that upper and lower case letters are distinguished. For example, My_variable and my_variable, both are different variables.
4. Variable names may not use keywords that already exist in python such as if, while, for, etc.

### Deleting Variables
When a variable is no longer needed, we can delete it with the `del()` function.

example:
```python
name = "CSSMoRa"
print(name)
del(name)
print(name)
```
### Data type
How to fill in the variable value is determined by the data type, for example for text data type (string) it must be enclosed in quotation marks ("..."). While for numbers (integers) and booleans do not need to be enclosed in quotation marks.

example:
```python
name = "CSSMoRa ITS"
year = 2024
distance = 108.23
```
Later Python will automatically recognize what type of data is stored in a variable.

To check the data type of a variable, we can use the `type()` function.

### Types of Data Types
In general, primitive data types in python are divided into three types:

1. Number data types
2. Text data types
3. Boolean data types

- Number Data Types
Number data types are divided into several types:

    + int (Integer): whole numbers, for example 32, 22, 12, 10, etc.
    + float: fractional numbers, for example 1.3, 4.2, 22.3, etc.

- Text Data Types
Text data types are divided into two types:

    + Char: Characters, for example 'R'.
    + String: Collection of characters, for example "I'm eating".

Writing text data types must be enclosed in quotation marks. Can use single quotes ('...'), double ("..."), and triple quotes ('''...''' or """...""").

- Boolean data type
Boolean data type is a data type that only has two values, namely `True` and `False` or `0` and `1`.

Writing `True` and `False`, the first letter must be capitalized and without quotation marks.

example:
```pyhton
belajar = True
malas = 0 # actually the type is int, but it can also be considered bool, namely false
```

here is a simple example of creating a program using variables and data types.

```python
name = "Hartono"
address = 'Mataram'
age = 19
height = 170.5
married = False
# print the contents of the variable
print "Name: ", name
print "Address: ", address
print "Age: ", age
print "Height: ", height
```

### Data Type Conversion
Although Python has automatically detected the data type stored in a variable, there are times when we need to convert the data type.

For example, in the following example:
```python
a = 10
b = 3
c = a / b
print(c)
```
The result will be 3, why?

Because the data type is still an integer, where in integers the numbers behind the comma will not be considered

In order to produce a comma, we must change the type of variables a and b to fractional numbers(float) first, then divide it.
```python
a = 10
b = 3
c = float(a) / float(b)
print(c)
```
The `float()` function will change the value of a to 10.0 and b to 3.0.

Functions to change data types:

1. `int()` to change to integer;
2. `long()` to change to long integer;
3. `float()` to change to float;
4. `bool()` to change to boolean;
5. `chr()` to change to character;
6. `str()` to change to string.
7. `bin()` to change to Binary number.
8. `hex()` to change to Hexadecimal number.
9. `oct()` to change to octal number.

## Input and Output
Input comes from the words in and put where we put something in or we can call it entering. Input is tasked with entering data where the data will be processed by the program.

Input in python also differs depending on the data type and also the version of python itself if in python 2 then for the integer data type or commonly referred to as numbers then we can use input
```python
angka1 = int(input("Enter the first number "))
angka2 = int(input("Enter the second number "))
```

if we enter a number
```
1
2
```
then the results that are issued are
```
1 2
```
but if the data type is String or commonly called a sentence then it must use raw_input to retrieve the data.

```python
nama = raw_input("What is your name: ")
```
It's different if we use python version 3 then we can input data only with the input command.

```python
name = input("What is your name?")
```

if we enter a name
```
vernon
```
then the result will be the name we wrote.

```
vernon
```
For output, we usually call it output. Output is tasked with displaying the results of the process run in the program. For output, there is no difference in python versions 2 and 3.
```python
number1 = int(input("Enter the first number "))
number2 = int(input("Enter the second number "))

result = number1 + number2

print ("The result of adding the two numbers is ", result)
```
if we enter a number
```
1
2
```
then the output is
```
The result of adding the two numbers is 3
```

## Operator
Operators are symbols used to express an operation or data manipulation. There are 6 operators in python.

### Arithmetic operators

These operators are most often used in programming to perform basic operations or commonly called arithmetic operations.

| Operator       | Symbol |
|----------------|--------|
| Addition       |    +   |
| Subtraction    |    -   |
| Multiplication |    *   |
| Division       |    /   |
| Remainder      |    %   |
| Exponentiation |   **   |

```python
number1 = int(input("Enter the first number "))
number2 = int(input("Enter the second number "))

result = number1 + number2

print ("The result of adding the two numbers is ", result)

result = number1 - number2

print ("The result of subtracting the two numbers is ", result)

result = number1 * number2

print ("The result of multiplying the two numbers is ", result)

result = number1 / number2

print ("The result of dividing the two numbers is ", result)

result = number1 % number2

print ("The result of the remainder of the two numbers ", result)

result = number1 ** number2

print ("The result of multiplying the two numbers by the power is ", result)

```
if we do input

```
100
5
```
then the result of the output is

```
The result of adding the two numbers is 105
The result of subtracting the two numbers is 95
The result of multiplying the two numbers is 500
The result of dividing the two numbers is 20.0
The result of the remainder of the two numbers is 0
The result of multiplying the two numbers by the power is 10000000000
```

### Assignment Operators

This operator is used to store or assign operations.

| Operators      | Symbols |
|----------------|---------|
| Filling        |    =    |
| Addition       |    +=   |
| Subtraction    |    -=   |
| Multiplication |    *=   |
| Division       |    /=   |
| Remainder      |    %=   |
| Exponentiation |    **=  |

example of the application of the above operator is

```python
number1 = int(input("Enter the first number "))
number1 += 5
print (number1)
```
if we do input

```
10
```
then the output result is

```
15
```
the operator can be interpreted as

```
number1 = number1 + 5
```
which means the operator changes the initial value of number1

### Comparison Operators

This operator is used to compare data by producing a value of `TRUE` or `FALSE`

| Operator         | Symbol |
|------------------|--------|
| Greater than     |   >    |
| Less than        |   <    |
| Equal            |   ==   |
| Not Equal        |   !=   |
| Greater Equal    |   >=   |
| Less Than Equals |   <=   |

Example of using comparison operators

```python
number1 = int(input("Enter the first number "))
number2 = int(input("Enter the second number "))result = number1 > number2
print ("Is the first number greater than the second number? \n %r" % (result))

result = number1 < number2
print ("Is the first number greater than the second number? \n %r" % (result))

result = number1 != number2
print ("Is the first number greater than the second number? \n %r" % (result))
```
Input

```
10
2
```

Output

```
Is the first number greater than the second number?
True
Is the first number greater than the second number?
False
Is the first number greater than the second number?
True
```

### Logical Operators

| Operators        | Symbols |
|------------------|---------|
| Logical AND      |   and   |
| Logical OR       |    or   |
| Negation/Reverse |   not   |

Example of using Logical Operators

```python
logic1 = True
logic2 = False

result = logic1 and logic2
print("What is the result of True AND False \n %r" % (result))

result = logic1 or logic2
print("What is the result of True OR False \n %r" % (result))

result = not logic2
print("What is the result of True NOT False \n %r" % (result))
```

Output

```
What is the result of True AND False?
False
What is the result of True OR False?
True
What is the result of NOT False?
True
```

### Bitwise Operators

This operator is used to perform operations based on binary numbers.

| Operator         | Symbol |
|------------------|--------|
| AND              |   &    |
| OR               |   |    |
| XOR              |   ^    |
| Negation/reverse |   ~    |
| Left Shift       |   <<   |
| Right Shift      |   >>   |

Example of Using Operators in Code

```python
number1 = int(input("Enter the first number "))
number2 = int(input("Enter the second number "))

hasil = number1 & number2
print("The result of the AND operation is %s" % (hasil))

hasil = number1 | number2
print("The result of the OR operation is %s" % (result))

hasil = number1 ^ number2
print("The result of the XOR operation is %s" % (result))

hasil = ~ number2
print("The result of the Negation operation angka2 is %s" % (result))

hasil = number1 << number2
print("The result of the Left Shift operation is %s" % (result))

hasil = number1 >> number2
print("The result of the Right Shift operation is %s" % (result))
```
if we input numbers

```
70
52
```

Output of the code above

```
The result of the AND operation is 4
The result of the OR operation is 118
The result of the XOR operation is 114
The result of the Negation operation angka2 is -53
The result of the Left Shift operation is 315251973915934720
The result of the Right Shift operation is 0
```

### Ternary Operator

This operator is commonly used like a branch, the way to use it in other programming languages ​​is by using the question mark `?` and the colon `:`. While Python does not have a ternary operator, therefore we can use IF/ELSE