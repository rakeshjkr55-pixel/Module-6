# 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes, `Beans` and `Mango`, and then create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()`. This works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 PROGRAM

```python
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


# Generic function that works with any object
def func(obj):
    obj.type()
    obj.color()


# Create objects
obj_beans = Beans()
obj_mango = Mango()

# Pass objects to the generic function
func(obj_beans)
func(obj_mango)
```

---

## 📤 OUTPUT

```
Vegetable
Green
Fruit
Yellow
```

---

## ✅ RESULT

The classes `Beans` and `Mango` were created, each with its own `type()` and `color()` methods. The generic function `func()` accepted both objects and called the same methods on each, producing `Vegetable / Green` for `Beans` and `Fruit / Yellow` for `Mango`. This demonstrates **polymorphism** in Python, where one function works with objects of different classes as long as they provide the same methods.
