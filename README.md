# Python Object-Oriented Programming (OOP) Concepts

This notebook provides a comprehensive overview and practical examples of core Object-Oriented Programming (OOP) concepts in Python. It covers fundamental principles, various types of inheritance, encapsulation, polymorphism, and more.

## Table of Contents
1.  [Introduction to OOP](#introduction-to-oop)
2.  [Classes and Objects](#classes-and-objects)
3.  [Constructors](#constructors)
4.  [The `self` Variable](#the-self-variable)
5.  [Accessing Class Members & Built-in Functions](#accessing-class-members--built-in-functions)
6.  [Instance, Class, and Static Variables/Methods](#instance-class-and-static-variablesmethods)
7.  [Setter and Getter Methods](#setter-and-getter-methods)
8.  [Inheritance](#inheritance)
9.  [Encapsulation](#encapsulation)
10. [Polymorphism](#polymorphism)
11. [Inner/Nested Classes](#innernested-classes)
12. [Destructors](#destructors)
13. [Abstraction](#abstraction)

## 1. Introduction to OOP
Python offers various programming paradigms:
*   **Procedural Oriented Programming**: Focuses on procedures or routines. Reusability is a concern.
*   **Functional Oriented Programming**: Uses functions to promote reusability.
*   **Object-Oriented Programming (OOP)**: Designed to solve real-world problems by representing objects with attributes (data) and behaviors (actions). Emphasizes data over logic and provides features like Inheritance, Encapsulation, Abstraction, and Polymorphism.

## 2. Classes and Objects
*   **Class**: A blueprint or structure that defines attributes and methods for objects.
*   **Object**: An instance of a class. The process of creating an object is called instantiation.
*   **Method**: A function defined within a class.

```python
class Employee:
  pass
e1 = Employee()
print(type(Employee))
```

## 3. Constructors
Constructors (`__init__` method) are special methods automatically called when an object is created, used for initializing object attributes.
*   **Non-parameterized**: No arguments besides `self`.
*   **Parameterized**: Accepts arguments for initialization.
*   **Default**: Python provides a default constructor if none is explicitly defined.

```python
class Student:
  def __init__(self): # Non-parameterized constructor
    self.name = "Antik"
    self.Age = 22
s1= Student()
print(s1.__dict__)
```

## 4. The `self` Variable
`self` refers to the instance of the object itself. It holds the memory location of the current object and is implicitly passed as the first argument to instance methods.

## 5. Accessing Class Members & Built-in Functions
*   **Attributes**: `object_name.variable_name`
*   **Methods**: `object_name.method_name()`

Python provides built-in functions for object manipulation:
*   `getattr(object, attribute_name)`: Fetches the value of an attribute.
*   `setattr(object, attribute_name, new_value)`: Sets a new value for an attribute.
*   `delattr(object, attribute_name)`: Deletes an attribute.
*   `hasattr(object, attribute_name)`: Checks if an attribute exists (returns `True`/`False`).

Also, special class attributes like `__dict__`, `__doc__`, `__name__`, `__module__`, and `isinstance()` are discussed.

```python
class Employee:
  ''' These are all employee details '''
  def __init__(self, name, salary):
    self.salary = salary
    self.name = name
e1 = Employee("Antik", 12344)
print(getattr(e1,"name"))
print(Employee.__doc__)
print(isinstance(e1,Employee))
```

## 6. Instance, Class, and Static Variables/Methods
*   **Instance Variable**: Associated with an object; each object has its own copy. Modifications affect only that instance.
    *   **Instance Method**: Operates on instance variables.

```python
class Student:
  def __init__(self, name, age):
    self.name = name #instance variable
    self.age = age
  def instance_method(self):
    print(f"Name is {self.name}")
s1 = Student ("Antik",22)
s1.instance_method()
```

*   **Class Variable**: Shared by all objects of the class; only one copy exists. Modifications affect all objects.
    *   **Class Method**: Operates on class variables. Decorated with `@classmethod`, takes `cls` as its first argument.

```python
class Student:
  department = "EE"
  @classmethod
  def get_department(cls):
    cls.department = "CSE"
    print(f"Department is {cls.department}")
Student.get_department()
```

*   **Static Method**: Performs operations on external data (data not associated with a class or object). Does not require `self` or `cls`. Decorated with `@staticmethod`.

```python
class Bank:
  ROI = 0.02
  @staticmethod
  def simple_interest(prin,n):
    si = prin*n*Bank.ROI
    print("The interest is",si)
Bank.simple_interest(67678,9)
```

## 7. Setter and Getter Methods
*   **Setter (Mutator) Method**: Used to modify instance variables.
*   **Getter (Accessor) Method**: Used to fetch the values of instance variables without modification.

```python
class Employee:
  def setName(self,name):
    self.name = name
  def getName(self):
    print("The name is:", self.name)
e1 = Employee()
e1.setName("Antik")
e1.getName()
```

## 8. Inheritance
Allows a new class (child/derived) to inherit attributes and methods from an existing class (parent/base).

*   **Constructor Overriding**: A child class's constructor can override the parent's. `super()` is used to call the parent's constructor/methods from the child class.

Types of Inheritance:
*   **Single Inheritance**: One child class inherits from one parent class.
*   **Multi-level Inheritance**: A chain of inheritance (e.g., Grandparent -> Parent -> Child).
*   **Hierarchical Inheritance**: One parent class with multiple child classes.
*   **Multiple Inheritance**: A child class inherits from two or more parent classes. Python resolves method conflicts using **Method Resolution Order (MRO)**, which follows a Depth-First, Left-to-Right approach.
*   **Hybrid Inheritance**: A mixture of different inheritance types.
*   **Cyclic Inheritance**: A class inheriting from itself (not practically used).

```python
# Multi-level Inheritance Example
class Grand:
  def __init__(self):
    self.eyes = "blue"
class Child(Grand):
  def __init__(self):
    super().__init__()
    self.height = "Tall"
class Grand_child(Child):
  def __init__(self):
    super().__init__()
    print(f"My eyes are {self.eyes}, my height is {self.height}")
gc1 = Grand_child()
```

```python
# Multiple Inheritance Example with MRO
class Country:
  def __init__(self):
    self.office = "Delhi"
class State():
  def __init__(self):
    super().__init__()
    self.office = "Mumbai"
class District(State, Country):
  def __init__(self):
    super().__init__()
    self.office = "Pune"
d1 = District()
print(d1.office)
print(District.mro())
```

## 9. Encapsulation
Bundling data and the methods that operate on the data within a single unit (class). It primarily involves restricting direct access to some of the object's components (data hiding).

**Access Specifiers in Python:**
*   **Public**: Accessible from anywhere.
*   **Private**: Accessible only within the class (prefixed with `__`, e.g., `__total_revenue`).
*   **Protected**: Accessible within the class and its subclasses (prefixed with `_`, e.g., `_total_revenue`).

Python achieves data hiding by name mangling for private members, but complete encapsulation (like in C++ or Java) is not strictly enforced.

```python
# Example of private attribute
class Finance:
  def __init__(self):
    self.__total_revenue  = 12345
  def show_details(self):
    print (f"total revenue is {self.__total_revenue}")

f1 = Finance()
f1.show_details() # Access via method
# print(f1.__total_revenue) # This would raise an AttributeError
```

## 10. Polymorphism
The ability of an object to take on many forms. It allows methods to do different things based on the object it is acting upon.

*   **Operator Overloading**: Giving new meanings to existing operators (e.g., `+` for addition or string concatenation).
*   **Method Overloading**: While Python doesn't support true method overloading (multiple methods with the same name and different parameters), it can be simulated using default arguments or `*args`/`**kwargs`.
*   **Method Overriding**: A method in a child class having the same name as a method in its parent class (as seen in inheritance examples with `max_speed`).

```python
# Operator Overloading Example
class Book:
  def __init__(self, title, pages):
    self.title = title
    self.pages = pages

  def __add__(self,other):
    total = self.pages + other.pages
    return Book('All books',total)
  def __str__(self): # Overriding __str__ for print readability
    return str(self.pages)

b1 = Book('The Storm',340)
b2 = Book('The wind',200)
print("total pages are", b1+b2)
```

```python
# Simulated Method Overloading Example
class Calci:
  def add(self,num1=None,num2=None,num3= None):
    if num1 != None and num2!=None and num3!=None:
      print("Sum is:",num1+num2+num3)
    elif num1!= None and num2 != None and num3 == None:
      print("Sum is:", num1+num2)
    else:
      print("Invalid Input")
c1 = Calci()
c1.add(1,2)
c1.add(1,2,3)
```

## 11. Inner/Nested Classes
A class defined inside another class, typically used when the inner class cannot exist meaningfully without an instance of the outer class (e.g., a `Battery` class inside a `Clock` class).

```python
class Clock:
  def __init__(self):
    print("I am a clock and I need batteries")
  class Batteries:
    def __init__(self):
      print("I am a battery")
    def display(self):
      print("Clock uses me, I am a Li battery")
c1 = Clock()
b1 = c1.Batteries()
b1.display()
```

## 12. Destructors
Special methods (`__del__`) called automatically when an object is about to be destroyed or deleted, releasing resources tied to the object. They are invoked when an object's reference count reaches zero or when it goes out of scope.

```python
import time
class Student:
  def __init__(self,name,roll):
    self.name = name
    self.roll = roll
  def __del__(self):
    print("Destructor called for", self.name)

s1 = Student("Antik", 234)
del s1
time.sleep(1) # Give time for destructor to execute
```

## 13. Abstraction
The process of hiding complex implementation details and showing only essential features of an object. In Python, the `abc` module (Abstract Base Classes) is used to create abstract classes and methods.

*   **Abstract Method**: A method declared in an abstract class without an implementation (uses `@abstractmethod`).
*   **Concrete Method**: A regular method with an implementation.

Abstract classes cannot be instantiated directly and must have at least one abstract method. Subclasses must provide implementations for all abstract methods inherited from the abstract base class.

```python
from abc import ABC,abstractmethod
class Car(ABC):
  @abstractmethod
  def mileage(self):
    pass
  def color(self):
    print("The color is white")

class Maruti(Car):
  def mileage(self):
    print("Mileage is : 30kmpl")

m1 = Maruti()
m1.mileage()
m1.color()
```

## Usage
To explore these concepts, clone this repository and run the Jupyter notebook in a Python environment.
