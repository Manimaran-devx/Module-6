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
    def __init__(self):
        self.__length = 10
        self.__breadth = 5

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

r = Rectangle()
r.display()

```
## Output
<img width="1398" height="631" alt="image" src="https://github.com/user-attachments/assets/7607aea6-060e-4344-bbdf-06b48a93e173" />

## Result
Thus, the Python program to implement encapsulation using private member variables __length and __breadth was executed successfully.
