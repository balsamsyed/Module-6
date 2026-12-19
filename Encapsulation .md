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

## 💻 Program
```
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)
        print("Area:", self.__length * self.__breadth)

l = int(input("Enter length: "))
b = int(input("Enter breadth: "))

r = Rectangle(l, b)
r.display()
```

## Output
```
Enter length: 10
Enter breadth: 5
Length: 10
Breadth: 5
Area: 50
```

## Result
Thus, the Python program to implement Encapsulation using private member variables was executed successfully.
