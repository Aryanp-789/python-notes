# python-notes

# Python Notes (Complete Quick Revision)

# 1. Introduction to Python

* Python is a high-level, interpreted, and object-oriented programming language.
* Created by Guido van Rossum.
* Simple syntax and easy to learn.
* Used in Web Development, AI, Data Science, Automation, Cybersecurity, and Software Development.

## Features of Python

* Easy to read and write
* Portable language
* Open source
* Large library support
* Dynamically typed
* Interpreted language
* Supports Object-Oriented Programming

---

# 2. Tokens in Python

Tokens are the smallest units in a program.

## Types of Tokens

1. Keywords
2. Identifiers
3. Literals
4. Operators
5. Delimiters

## Keywords

Reserved words with special meaning.
Examples:
`if, else, while, for, break, continue, class, def, return`

## Identifiers

Names given to variables, functions, classes.
Rules:

* Cannot start with number
* No special symbols except _
* Case sensitive

---

# 3. Variables and Data Types

## Variable

A variable stores data.
Example:

```python
x = 10
name = "Aryan"
```

## Data Types

| Data Type | Example |
| --------- | ------- |
| int       | 10      |
| float     | 10.5    |
| str       | "Hello" |
| bool      | True    |
| list      | [1,2,3] |
| tuple     | (1,2,3) |
| set       | {1,2,3} |
| dict      | {"a":1} |

---

# 4. Input and Output

## Output

```python
print("Hello")
```

## Input

```python
name = input("Enter Name: ")
```

## Type Casting

```python
x = int(input("Enter Number: "))
```

---

# 5. Operators in Python

## Arithmetic Operators

`+, -, *, /, %, //, **`

## Relational Operators

`==, !=, >, <, >=, <=`

## Logical Operators

`and, or, not`

## Assignment Operators

`=, +=, -=, *=`

## Membership Operators

`in, not in`

---

# 6. Decision Making Statements

## if Statement

```python
if x > 0:
    print("Positive")
```

## if-else

```python
if x%2==0:
    print("Even")
else:
    print("Odd")
```

## if-elif-else

```python
if marks>=75:
    print("Distinction")
elif marks>=60:
    print("First Class")
else:
    print("Pass")
```

---

# 7. Looping Statements

## for Loop

```python
for i in range(5):
    print(i)
```

## while Loop

```python
i = 1
while i<=5:
    print(i)
    i += 1
```

## break and continue

* break → stops loop
* continue → skips current iteration

---

# 8. Strings

## String Creation

```python
s = "Python"
```

## String Operations

```python
len(s)
s.upper()
s.lower()
s.replace()
```

## String Slicing

```python
s[0:3]
```

---

# 9. Lists

* Ordered and mutable collection.

## Example

```python
nums = [1,2,3]
```

## List Methods

```python
append()
insert()
remove()
pop()
sort()
reverse()
```

---

# 10. Tuples

* Ordered and immutable collection.

```python
t = (1,2,3)
```

Difference:

* List → mutable
* Tuple → immutable

---

# 11. Sets

* Unordered collection.
* No duplicate values.

```python
s = {1,2,3}
```

## Set Methods

```python
add()
remove()
union()
intersection()
```

---

# 12. Dictionary

* Stores data in key:value pair.

```python
student = {
    "name":"Aryan",
    "marks":90
}
```

## Dictionary Methods

```python
keys()
values()
items()
update()
```

---

# 13. Functions

Function is a block of reusable code.

## Syntax

```python
def add(a,b):
    return a+b
```

## Function Types

* Built-in functions
* User-defined functions
* Recursive functions
* Lambda functions

## Lambda Function

```python
square = lambda x:x*x
```

---

# 14. Modules and Packages

## Module

A file containing Python code.

```python
import math
print(math.sqrt(25))
```

## Common Modules

* math
* random
* os
* datetime

---

# 15. Exception Handling

Used to handle runtime errors.

## Syntax

```python
try:
    x = 10/0
except ZeroDivisionError:
    print("Error")
finally:
    print("Done")
```

Keywords:

* try
* except
* finally
* raise

---

# 16. File Handling

## Open File

```python
f = open("data.txt","r")
```

## Modes

| Mode | Meaning     |
| ---- | ----------- |
| r    | Read        |
| w    | Write       |
| a    | Append      |
| rb   | Read Binary |

## Read and Write

```python
f.read()
f.write("Hello")
f.close()
```

---

# 17. Object Oriented Programming (OOP)

## Class and Object

```python
class Student:
    def __init__(self,name):
        self.name = name
```

## Concepts of OOP

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

## Inheritance Example

```python
class A:
    pass

class B(A):
    pass
```

---

# 18. Python Libraries

## Popular Libraries

* NumPy → Numerical operations
* Pandas → Data analysis
* Matplotlib → Graphs and charts
* TensorFlow → AI and Deep Learning
* OpenCV → Image processing

---

# 19. Advantages of Python

* Simple syntax
* Less code
* Huge community support
* Fast development
* Cross-platform support

# 20. Limitations of Python

* Slower than C/C++
* High memory usage
* Not preferred for mobile apps

---

# 21. Important Short Notes

## Python Comments

```python
# Single line comment
```

## Indentation

Python uses indentation instead of braces.

## range()

```python
range(start, stop, step)
```

## len()

Returns length of string/list.

## type()

Returns datatype.

---

# 22. Difference Between List, Tuple, Set, Dictionary

| Feature           | List | Tuple | Set | Dictionary  |
| ----------------- | ---- | ----- | --- | ----------- |
| Ordered           | Yes  | Yes   | No  | Yes         |
| Mutable           | Yes  | No    | Yes | Yes         |
| Duplicate Allowed | Yes  | Yes   | No  | Keys No     |
| Syntax            | []   | ()    | {}  | {key:value} |

---

# 23. Frequently Asked Interview/Exam Questions

1. What is Python?
2. Explain features of Python.
3. Difference between list and tuple.
4. Explain OOP concepts.
5. What is exception handling?
6. Difference between compiler and interpreter.
7. Explain file handling.
8. What are modules?
9. Explain loops in Python.
10. Difference between append() and extend().

---

# 24. Simple Python Programs

## Program to Add Two Numbers

```python
a = 10
b = 20
print(a+b)
```

## Program to Check Even or Odd

```python
n = int(input())
if n%2==0:
    print("Even")
else:
    print("Odd")
```

## Factorial Program

```python
n = 5
fact = 1
for i in range(1,n+1):
    fact *= i
print(fact)
```

## Fibonacci Series

```python
a,b = 0,1
for i in range(5):
    print(a)
    a,b = b,a+b
```

---

