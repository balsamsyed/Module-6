# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
class Beans:
    def type(self):
        print("Type: Vegetable")

    def color(self):
        print("Color: Green")


class Mango:
    def type(self):
        print("Type: Fruit")

    def color(self):
        print("Color: Yellow")


def display(obj):
    obj.type()
    obj.color()


b = Beans()
m = Mango()

print("Beans Details:")
display(b)

print("\nMango Details:")
display(m)
```

## Output
```
Beans Details:
Type: Vegetable
Color: Green

Mango Details:
Type: Fruit
Color: Yellow
```

## Result
Thus, the Python program was successfully executed to demonstrate polymorphism using the Beans and Mango classes.
