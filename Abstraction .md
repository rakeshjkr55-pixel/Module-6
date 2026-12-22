# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.
   - Import `math` to use the value of π.

2. **Create Abstract Class `Shape`**:
   - Inherit from `ABC`.
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth` in the constructor.
   - Override `calculate_area()` to return `length × breadth`.

4. **Create Subclass `Circle`**:
   - Set a default value for `radius` in the constructor.
   - Override `calculate_area()` to return `π × radius²`.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods and print the results.

---

## 💻 PROGRAM

```python
from abc import ABC, abstractmethod
import math


# Abstract class
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


# Subclass 1: Rectangle
class Rectangle(Shape):
    def __init__(self, length=5, breadth=3):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


# Subclass 2: Circle
class Circle(Shape):
    def __init__(self, radius=4):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


# Create objects and call methods
rect = Rectangle()
circle = Circle()

print("Area of Rectangle:", rect.calculate_area())
print("Area of Circle:", round(circle.calculate_area(), 2))
```

---

## 📤 OUTPUT

```
Area of Rectangle: 15
Area of Circle: 50.27
```

---

## ✅ RESULT

The abstract class `Shape` with the abstract method `calculate_area()` was created successfully. The subclasses `Rectangle` and `Circle` overrode the method and calculated their areas:

- Rectangle area = 5 × 3 = **15**
- Circle area = π × 4² = **50.27**

This demonstrates **abstraction** and **method overriding** in Python. Since `Shape` contains an abstract method, it cannot be instantiated directly (`Shape()` raises a `TypeError`), and every subclass must implement `calculate_area()`.
