# Python OOP & Advanced Concepts: From Basics to Mastery

## Table of Contents
1.  [Object-Oriented Programming (OOP) Fundamentals](#1-object-oriented-programming-oop-fundamentals)
2.  [Inheritance and Polymorphism](#2-inheritance-and-polymorphism)
3.  [Encapsulation and Abstraction](#3-encapsulation-and-abstraction)
4.  [Advanced OOP: Magic Methods](#4-advanced-oop-magic-methods)
5.  [Advanced OOP: MRO and Multiple Inheritance](#5-advanced-oop-mro-and-multiple-inheritance)
6.  [Metaclasses](#6-metaclasses)
7.  [Decorators and Closures Deep Dive](#7-decorators-and-closures-deep-dive)
8.  [Generators and Iterators](#8-generators-and-iterators)
9.  [Context Managers](#9-context-managers)

---

## 1. Object-Oriented Programming (OOP) Fundamentals

### The Concept of Classes and Objects
*   **Class**: A blueprint or template for creating objects. It defines properties (attributes) and behaviors (methods).
*   **Object**: An instance of a class. It contains real data based on the blueprint.

### Creating a Basic Class
```python
class Car:
    # Class Attribute: Shared by ALL instances
    wheels = 4

    def __init__(self, make, model, color):
        # Instance Attributes: Unique to EACH instance
        self.make = make
        self.model = model
        self.color = color
        self.speed = 0

    # Instance Method: Actions the object can perform
    def accelerate(self, amount):
        self.speed += amount
        print(f"The {self.color} {self.make} is now going {self.speed} mph.")

# Instantiation
my_car = Car("Toyota", "Camry", "Red")
your_car = Car("Honda", "Civic", "Blue")

# Accessing Attributes
print(my_car.make) # Toyota
print(Car.wheels)  # 4

# Calling Methods
my_car.accelerate(30)
```

### `self`: The Instance Reference
*   `self` represents the specific instance calling the method.
*   It must be the first parameter of any instance method.
*   Python passes it automatically. `my_car.accelerate(30)` becomes `Car.accelerate(my_car, 30)`.

---

## 2. Inheritance and Polymorphism

### Inheritance
Allows a class (Child) to derive attributes and methods from another class (Parent). Promotes code reuse.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError("Subclass must implement abstract method")

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

d = Dog("Buddy")
print(d.speak()) # Woof!
```

### Polymorphism
The ability to treat objects of different classes in a unified way.
*   **Method Overriding**: Child class provides a specific implementation of a method defined in the Parent class.

```python
animals = [Dog("Buddy"), Cat("Whiskers")]

for animal in animals:
    # We don't need to know if it's a dog or cat, just that it speaks.
    print(f"{animal.name} says {animal.speak()}")
```

---

## 3. Encapsulation and Abstraction

### Access Modifiers (Convention)
Python does not have strict `private` or `protected` keywords like Java, but uses naming conventions:
1.  **Public** (`name`): Accessible from anywhere.
2.  **Protected** (`_name`): Should only be accessed within the class and subclasses.
3.  **Private** (`__name`): Name mangled to `_ClassName__name` to prevent accidental access.

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance # Private

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def get_balance(self):
        return self.__balance

account = BankAccount(100)
# account.__balance # AttributeError
print(account.get_balance()) # 100
```

### Properties (`@property`)
Getters and setters the Pythonic way.

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value < 0:
            raise ValueError("Radius cannot be negative")
        self._radius = value

c = Circle(5)
c.radius = 10 # Calls setter
print(c.radius) # Calls getter
```

---

## 4. Advanced OOP: Magic Methods

Magic methods (dunder methods) allow you to define how objects behave with built-in operations.

*   `__init__`: Constructor.
*   `__str__`: User-friendly string representation (`print(obj)`).
*   `__repr__`: Developer-friendly string representation (debugging).
*   `__add__`: Defines behavior for `+` operator.
*   `__len__`: Defines behavior for `len()`.

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(2, 4)
v2 = Vector(1, 1)
v3 = v1 + v2 # Calls __add__
print(v3)    # Vector(3, 5)
```

---

## 5. Advanced OOP: MRO and Multiple Inheritance

### Method Resolution Order (MRO)
When a class inherits from multiple parents, Python uses the **C3 Linearization Algorithm** to determine the order in which to search for methods.

```python
class A:
    def process(self):
        print("A process")

class B(A):
    def process(self):
        print("B process")
        super().process()

class C(A):
    def process(self):
        print("C process")
        super().process()

class D(B, C):
    def process(self):
        print("D process")
        super().process()

d = D()
d.process()
# Output: D -> B -> C -> A
print(D.mro())
```

---

## 6. Metaclasses

A metaclass is a "class of a class". Just as an object is an instance of a class, a class is an instance of a metaclass.
*   Default metaclass is `type`.
*   Used for: Framework creation, enforcing coding standards, automatic API registration.

```python
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self):
        print("Loading database...")

db1 = Database()
db2 = Database()
print(db1 is db2) # True
```

---

## 7. Decorators and Closures Deep Dive

### Function Decorators
Wrappers that modify function behavior.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f}s")
        return result
    return wrapper

@timer
def heavy_computation():
    sum([i**2 for i in range(100000)])

heavy_computation()
```

### Class Decorators
Decorators applied to classes.

```python
def add_id(cls):
    cls.class_id = 12345
    return cls

@add_id
class MyClass:
    pass

print(MyClass.class_id) # 12345
```

---

## 8. Generators and Iterators

### Generators
Functions that use `yield` instead of `return`. They produce items one at a time and maintain state, saving memory.

```python
def infinite_sequence():
    num = 0
    while True:
        yield num
        num += 1

gen = infinite_sequence()
print(next(gen)) # 0
print(next(gen)) # 1
```

### Generator Expressions
Like list comprehensions, but lazy.

```python
# List Comprehension (Memory intensive)
squares_list = [x**2 for x in range(1000000)]

# Generator Expression (Memory efficient)
squares_gen = (x**2 for x in range(1000000))
```

---

## 9. Context Managers

Objects that define runtime context using `with` statement. They handle setup and teardown (e.g., opening/closing files, acquiring/releasing locks).

### The `__enter__` and `__exit__` methods

```python
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None

    def __enter__(self):
        self.file = open(self.filename, self.mode)
        return self.file

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()

with FileManager('test.txt', 'w') as f:
    f.write('Custom Context Manager')
```

### `contextlib` Decorator
Easier way to create context managers using generators.

```python
from contextlib import contextmanager

@contextmanager
def open_file(name):
    f = open(name, 'w')
    try:
        yield f
    finally:
        f.close()

with open_file('test2.txt') as f:
    f.write('Hello via contextlib')
```
