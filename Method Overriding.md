# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
# Parent Class

class Fish:

    def type(self):
    
        print("fish")

# Child Class

class Shark(Fish):

    def type(self):
    
        print("shark")

# Main Program

obj_goldfish = Fish()

obj_hammerhead = Shark()

for x in (obj_goldfish, obj_hammerhead):

    x.type()

## OUTPUT
<img width="242" height="92" alt="737365480-c9b1cbc6-f807-478c-b2e6-f406c60e1a32" src="https://github.com/user-attachments/assets/903fec7a-c743-4403-b38b-97488343720e" />


## RESULT
Thus, the Python program demonstrating class inheritance and method overriding using the Fish and Shark classes was successfully implemented.
