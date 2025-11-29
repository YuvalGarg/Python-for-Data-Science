# Python Core: The Comprehensive Textbook

## Table of Contents
1.  [Introduction and Philosophy](#1-introduction-and-philosophy)
2.  [The Python Interpreter and Execution Model](#2-the-python-interpreter-and-execution-model)
3.  [Variables, References, and Memory Management](#3-variables-references-and-memory-management)
4.  [Fundamental Data Types](#4-fundamental-data-types)
5.  [Advanced Control Flow](#5-advanced-control-flow)
6.  [Deep Dive into Data Structures](#6-deep-dive-into-data-structures)
7.  [Functions and Functional Programming](#7-functions-and-functional-programming)
8.  [Error Handling and Exceptions](#8-error-handling-and-exceptions)
9.  [Modules, Packages, and Imports](#9-modules-packages-and-imports)

---

## 1. Introduction and Philosophy

Python is a high-level, interpreted, general-purpose programming language. Its design philosophy emphasizes code readability with the use of significant indentation.

### The Zen of Python
Python follows a set of guiding principles known as "The Zen of Python". You can see them by running `import this`.

> *   Beautiful is better than ugly.
> *   Explicit is better than implicit.
> *   Simple is better than complex.
> *   Complex is better than complicated.
> *   Readability counts.

---

## 2. The Python Interpreter and Execution Model

Understanding how Python runs your code is crucial for optimization and debugging.

### Compilation to Bytecode
Python is **not** purely interpreted. It is compiled to **bytecode**, which is a low-level, platform-independent set of instructions.
1.  **Source Code (`.py`)**: Your human-readable code.
2.  **Compiler**: Translates source code into bytecode (`.pyc` files in `__pycache__`).
3.  **Python Virtual Machine (PVM)**: The runtime engine that executes the bytecode.

### The Global Interpreter Lock (GIL)
CPython (the standard implementation) has a GIL, which prevents multiple native threads from executing Python bytecodes at once. This means Python threads are not suitable for CPU-bound tasks (use `multiprocessing` instead), but they are fine for I/O-bound tasks.

---

## 3. Variables, References, and Memory Management

In Python, **everything is an object**. Variables are not boxes that hold data; they are **labels** (references) attached to objects in memory.

### Object Identity and Type
Every object has:
1.  **Identity**: A unique address in memory (check with `id(obj)`).
2.  **Type**: The class of the object (check with `type(obj)`).
3.  **Value**: The data it holds.

```python
a = [1, 2, 3]
b = a  # b points to the SAME object as a
c = [1, 2, 3] # c points to a NEW object with the same value

print(a is b) # True (Same identity)
print(a is c) # False (Different identity)
print(a == c) # True (Same value)
```

### Mutability vs Immutability
*   **Immutable**: Value cannot change after creation.
    *   *Examples*: `int`, `float`, `str`, `tuple`, `bool`, `frozenset`.
    *   *Behavior*: Modifying an immutable variable actually creates a *new* object.
*   **Mutable**: Value can change in place.
    *   *Examples*: `list`, `dict`, `set`, `bytearray`.
    *   *Behavior*: Changes affect all references to that object.

```python
# Immutable Example
x = 10
print(id(x))
x = x + 1 # Creates a NEW integer object 11
print(id(x)) # Different ID

# Mutable Example
lst = [1, 2]
print(id(lst))
lst.append(3) # Modifies the EXISTING object
print(id(lst)) # Same ID
```

### Garbage Collection (GC)
Python uses **Reference Counting** as its primary memory management mechanism.
*   Each object tracks how many references point to it.
*   When the count drops to 0, the memory is immediately freed.
*   A **Cyclic Garbage Collector** runs periodically to clean up circular references (e.g., object A points to B, and B points to A, but nothing else points to them).

---

## 4. Fundamental Data Types

### Integers (`int`)
*   **Arbitrary Precision**: Python integers can be as large as memory allows. You don't need to worry about overflow (like `int64` in C/Java).
*   **Interning**: Small integers (typically -5 to 256) are cached (interned) by CPython. `a = 1; b = 1; a is b` is True.

### Floating Point Numbers (`float`)
*   Implemented using C `double` (64-bit).
*   **Precision Issues**: Be aware of IEEE 754 limitations. `0.1 + 0.2 != 0.3`.
*   **Solution**: Use `decimal.Decimal` for exact financial calculations.

### Strings (`str`)
*   Immutable sequences of Unicode characters.
*   **Encoding**: Python 3 uses Unicode (UTF-8) by default.
*   **String Formatting**:
    1.  **f-strings** (Python 3.6+): `f"Val: {x}"` (Fastest and most readable).
    2.  `.format()`: `"Val: {}".format(x)`.
    3.  `%` operator: `"Val: %s" % x` (Legacy).

```python
name = "Python"
# Slicing: [start:stop:step]
print(name[::-1]) # "nohtyP" (Reverse string)

# Methods
text = "  hello world  "
print(text.strip().title()) # "Hello World"
print(text.find("world"))   # 8
```

---

## 5. Advanced Control Flow

### The `else` Clause in Loops
Uniquely, Python `for` and `while` loops can have an `else` block. It executes **only if the loop completes normally** (i.e., did NOT hit a `break` statement).

```python
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            print(f"{n} equals {x} * {n//x}")
            break
    else:
        # Executed if the loop finished WITHOUT breaking
        print(f"{n} is a prime number")
```

### Iterables and Iterators
*   **Iterable**: An object capable of returning its members one at a time (has `__iter__`). Examples: `list`, `str`, `range`.
*   **Iterator**: An object representing a stream of data (has `__next__`).

```python
nums = [1, 2, 3]
it = iter(nums) # Get iterator
print(next(it)) # 1
print(next(it)) # 2
```

---

## 6. Deep Dive into Data Structures

### Lists (`list`)
*   **Implementation**: Dynamic arrays (pointers to objects).
*   **Time Complexity**:
    *   Access (`lst[i]`): O(1)
    *   Append (`lst.append(x)`): O(1) amortized
    *   Insert/Delete at start (`lst.pop(0)`): O(n) - **Expensive!**
    *   Search (`x in lst`): O(n)

### Dictionaries (`dict`)
*   **Implementation**: Hash Tables.
*   **Keys**: Must be **hashable** (immutable). Lists cannot be keys.
*   **Time Complexity**: Average O(1) for lookup, insert, and delete.
*   **Internal Mechanics**:
    *   Python calculates `hash(key)`.
    *   Uses the hash to find a slot in the memory array.
    *   Handles **collisions** using open addressing (probing).
*   **Dictionary Views**: `.keys()`, `.values()`, `.items()` return dynamic view objects, not lists. They reflect changes to the dict instantly.

```python
d = {'a': 1}
keys = d.keys()
d['b'] = 2
print(keys) # dict_keys(['a', 'b']) - Updated automatically!
```

### Sets (`set`)
*   Unordered collection of unique elements.
*   Implemented as a dictionary with dummy values.
*   Great for membership testing (`x in s`) and mathematical operations (union, intersection).

---

## 7. Functions and Functional Programming

### Scope (LEGB Rule)
When resolving a name, Python searches scopes in this order:
1.  **L**ocal (Inside function)
2.  **E**nclosing (Enclosing function, for nested functions)
3.  **G**lobal (Module level)
4.  **B**uilt-in (`len`, `print`, etc.)

### Closures
A closure is a function object that remembers values in enclosing scopes even if they are not present in memory.

```python
def outer(msg):
    def inner():
        print(msg) # 'msg' is captured from outer scope
    return inner

my_func = outer("Hello")
my_func() # Prints "Hello"
```

### Decorators
Decorators are a design pattern that allows you to modify the behavior of a function or class. They are syntactic sugar for `func = decorator(func)`.

```python
import functools

def debug(func):
    @functools.wraps(func) # Preserves metadata (name, docstring)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"Returned {result}")
        return result
    return wrapper

@debug
def add(x, y):
    return x + y

add(5, 7)
```

### Lambda Functions
Small, anonymous functions restricted to a single expression.
`lambda arguments: expression`

---

## 8. Error Handling and Exceptions

### The Exception Hierarchy
All exceptions inherit from `BaseException`.
*   `BaseException`
    *   `SystemExit`
    *   `KeyboardInterrupt`
    *   `Exception` (User-defined exceptions should inherit from here)
        *   `ArithmeticError`
        *   `LookupError` (`IndexError`, `KeyError`)
        *   `ValueError`
        *   `TypeError`

### Try / Except / Else / Finally
*   `try`: Code that might raise an exception.
*   `except`: Handle the exception.
*   `else`: Run if **no exception** occurred.
*   `finally`: **Always** run (cleanup code, closing files).

```python
try:
    f = open("file.txt")
    data = f.read()
except FileNotFoundError:
    print("File not found!")
else:
    print("Read successful.")
finally:
    if 'f' in locals():
        f.close()
```

---

## 9. Modules, Packages, and Imports

### The Import System
When you `import module`:
1.  Python checks `sys.modules` (cache).
2.  If not found, it searches directories in `sys.path`.
3.  It executes the module's code and creates a module object.

### `__name__ == "__main__"`
This check allows a script to be run directly or imported as a module without executing the main logic.

```python
def main():
    print("Running script...")

if __name__ == "__main__":
    main()
```

### Packages
A directory containing an `__init__.py` file is treated as a package.
*   `__init__.py` can be empty or execute initialization code for the package.
