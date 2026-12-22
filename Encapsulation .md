# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 PROGRAM

```python
class Rectangle:
    def __init__(self):
        self.__length = 10
        self.__breadth = 5
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


# Create an object to trigger the constructor
rect = Rectangle()
```

---

## 📤 OUTPUT

```
Length: 10
Breadth: 5
```

---

## ✅ RESULT

The class `Rectangle` was created with the private variables `__length` and `__breadth`. They were initialized in the constructor and printed from inside the class, so access worked correctly. This demonstrates **encapsulation** in Python.

