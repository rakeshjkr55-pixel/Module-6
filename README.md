## Krishna Prasath P (26017238)

# 1. Abstract Class and Abstract Method in Python

## 🎯 Aim
To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

## 🧠 Algorithm
1. Import `ABC` and `abstractmethod` from the `abc` module, and import `math`.
2. Create an abstract class `Shape` with an abstract method `calculate_area()`.
3. Create a subclass `Rectangle` with default `length` and `breadth`, and override `calculate_area()` to return `length * breadth`.
4. Create a subclass `Circle` with a default `radius`, and override `calculate_area()` to return `π * radius²`.
5. Create objects of `Rectangle` and `Circle`, call `calculate_area()` and print the results.

## 💻 Program
```py
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=4):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


rect = Rectangle()
circle = Circle()

print("Area of Rectangle:", rect.calculate_area())
print("Area of Circle:", round(circle.calculate_area(), 2))
```

## Output
```
Area of Rectangle: 15
Area of Circle: 50.27
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully created an abstract class `Shape` with an abstract method `calculate_area()` and implemented it in the subclasses `Rectangle` and `Circle`.


# 2. Encapsulation with Private Members in Python

## 🎯 Aim
To implement **encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

## 🧠 Algorithm
1. Define a class `Rectangle` with two private attributes `__length` and `__breadth`.
2. Initialize the private variables inside the `__init__()` constructor.
3. Print the private variables from within the class.
4. Create an object of the `Rectangle` class to trigger the constructor.

## 💻 Program
```py
class Rectangle:
    def __init__(self):
        self.__length = 10
        self.__breadth = 5
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rect = Rectangle()
```

## Output
```
Length: 10
Breadth: 5
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully implemented encapsulation using the private variables `__length` and `__breadth` in the `Rectangle` class.


# 3. Method Overriding: Fish and Shark Class Inheritance in Python

## 🎯 Aim
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 🧠 Algorithm
1. Define the `Fish` class with a method `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish` and override `type()` to print `"shark"`.
3. Create an instance of `Fish` named `obj_goldfish`.
4. Create an instance of `Shark` named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Call the `type()` method on each object inside the loop.

## 🧾 Program
```py
class Fish:
    def type(self):
        print("fish")


class Shark(Fish):
    def type(self):
        print("shark")


obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

## Output
```
fish
shark
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully demonstrated method overriding, where the `Shark` class overrides the `type()` method of the `Fish` class.


# 4. Operator Overloading (Less Than `<`) in Python

## 🎯 Aim
To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

## 🧠 Algorithm
1. Create a class `A` and initialize it with a value `a` using `__init__()`.
2. Overload the `<` operator by defining `__lt__()`.
   - If `self.a < o.a`, return `"ob1 is less than ob2"`.
   - Else, return `"ob2 is less than ob1"`.
3. Create two objects `ob1` and `ob2` with values.
4. Print `ob1 < ob2` to trigger the overloaded behavior.

## 💻 Program
```py
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


ob1 = A(2)
ob2 = A(3)

print(ob1 < ob2)
```

## Output
```
ob1 is less than ob2
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully overloaded the `<` operator using the `__lt__()` method in class `A`.


# 5. Polymorphism with Classes in Python

## 🎯 Aim
To create two classes, `Beans` and `Mango`, and a **generic function** that accepts any object and displays its **type** (Fruit or Vegetable) and **color**, using polymorphism.

## 🧠 Algorithm
1. Create a class `Beans` with `type()` printing `"Vegetable"` and `color()` printing `"Green"`.
2. Create a class `Mango` with `type()` printing `"Fruit"` and `color()` printing `"Yellow"`.
3. Define a generic function `func(obj)` that calls `obj.type()` and `obj.color()`.
4. Create objects of `Beans` and `Mango` and pass each one to `func()`.

## 💻 Program
```py
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")


class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")


def func(obj):
    obj.type()
    obj.color()


obj_beans = Beans()
obj_mango = Mango()

func(obj_beans)
func(obj_mango)
```

## Output
```
Vegetable
Green
Fruit
Yellow
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully demonstrated polymorphism, where one generic function works with objects of different classes.
