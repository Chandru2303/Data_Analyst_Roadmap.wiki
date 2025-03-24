# Python Basics

## Data Types

Python has several built-in data types that are used to store and manipulate data. The basic data types in Python are:

1. **Integers (`int`)**: Whole numbers, both positive and negative.
    ```python
    x = 10  # An integer
    ```
   
2. **Floating-point numbers (`float`)**: Numbers that have a decimal point.
    ```python
    y = 10.5  # A floating-point number
    ```
   
3. **Strings (`str`)**: A sequence of characters enclosed in quotes.
    ```python
    name = "John Doe"  # A string
    ```
   
4. **Booleans (`bool`)**: Represents truth values: `True` or `False`.
    ```python
    is_active = True  # A boolean
    ```

5. **Lists (`list`)**: Ordered collection of items, which can be of any type.
    ```python
    fruits = ["apple", "banana", "cherry"]  # A list of strings
    ```

6. **Tuples (`tuple`)**: Similar to lists, but immutable.
    ```python
    coordinates = (10.0, 20.0)  # A tuple
    ```

7. **Sets (`set`)**: An unordered collection of unique items.
    ```python
    colors = {"red", "green", "blue"}  # A set
    ```

8. **Dictionaries (`dict`)**: A collection of key-value pairs.
    ```python
    person = {"name": "John", "age": 30}  # A dictionary
    ```

---

## Variables

Variables in Python are used to store data values. A variable is created when you assign a value to it:

```python
x = 10
name = "Alice"
```

Python is dynamically typed, meaning you don’t need to declare the type of a variable explicitly. The type is inferred at runtime.

---

## Basic Operators

Python supports the following basic operators:

1. **Arithmetic Operators**: Used for mathematical calculations.
    ```python
    a = 10
    b = 5
    sum = a + b    # Addition
    diff = a - b   # Subtraction
    prod = a * b   # Multiplication
    quotient = a / b  # Division
    ```
   
2. **Comparison Operators**: Used to compare two values.
    ```python
    a = 5
    b = 10
    result = a == b  # Equality
    result = a != b  # Not equal
    result = a > b   # Greater than
    ```
   
3. **Logical Operators**: Used to combine conditional statements.
    ```python
    x = True
    y = False
    result = x and y   # Logical AND
    result = x or y    # Logical OR
    result = not x     # Logical NOT
    ```

---

## Control Flow

Control flow statements allow the execution of code based on conditions.

1. **If Statements**:
    ```python
    age = 20
    if age >= 18:
        print("You are an adult.")
    ```

2. **If-Else Statements**:
    ```python
    age = 15
    if age >= 18:
        print("You are an adult.")
    else:
        print("You are a minor.")
    ```

3. **Elif Statements**:
    ```python
    age = 20
    if age < 18:
        print("You are a minor.")
    elif age < 21:
        print("You are a young adult.")
    else:
        print("You are an adult.")
    ```

4. **Loops**:
    - **For Loop**: Used for iterating over a sequence (like a list or range).
        ```python
        for i in range(5):
            print(i)
        ```

    - **While Loop**: Repeats as long as a condition is `True`.
        ```python
        count = 0
        while count < 5:
            print(count)
            count += 1
        ```

---

## Functions

Functions are reusable blocks of code that perform a specific task. They are defined using the `def` keyword.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")  # Output: Hello, Alice!
```

- **Parameters**: Variables passed into the function.
- **Return Statement**: Functions can return a value using the `return` keyword.
    ```python
    def add(x, y):
        return x + y

    result = add(5, 3)  # Output: 8
    ```

---

## Lists

Lists are ordered collections that can store a variety of data types. Lists are mutable, meaning their elements can be changed after the list is created.

```python
fruits = ["apple", "banana", "cherry"]
fruits[0] = "orange"  # Modify an element
```

Some common list methods:
- `append()`: Adds an element to the end of the list.
    ```python
    fruits.append("grape")
    ```
- `remove()`: Removes the first occurrence of a value.
    ```python
    fruits.remove("banana")
    ```
- `len()`: Returns the number of items in the list.
    ```python
    length = len(fruits)
    ```

---

## Dictionaries

Dictionaries are unordered collections of key-value pairs. Keys are unique, and each key is associated with a value.

```python
person = {"name": "Alice", "age": 25}
```

You can access values using keys:
```python
name = person["name"]  # Access value by key
```

Common dictionary methods:
- `get()`: Returns the value for the specified key.
    ```python
    name = person.get("name")
    ```
- `keys()`: Returns a list of all keys.
    ```python
    keys = person.keys()
    ```
- `values()`: Returns a list of all values.
    ```python
    values = person.values()
    ```

---

## Error Handling

Error handling in Python is done using `try`, `except`, and `finally` blocks to handle exceptions (runtime errors).

1. **Basic Exception Handling**:
    ```python
    try:
        x = 5 / 0  # This will raise a ZeroDivisionError
    except ZeroDivisionError:
        print("You can't divide by zero!")
    ```

2. **Finally Block**: Executes code regardless of whether an exception was raised.
    ```python
    try:
        f = open("file.txt", "r")
    except FileNotFoundError:
        print("File not found!")
    finally:
        print("This will always run.")
    ```

3. **Raising Exceptions**:
    ```python
    def divide(a, b):
        if b == 0:
            raise ValueError("Cannot divide by zero!")
        return a / b

    divide(10, 0)  # Raises ValueError
    ```

