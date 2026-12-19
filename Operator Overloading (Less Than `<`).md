# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
# Operator Overloading Example

class A:
    def __init__(self, a):
    
        self.a = a

    # Overloading < operator
    
    def __lt__(self, o):
    
        if self.a < o.a:
        
            return "ob1 is less than ob2"
            
        else:
        
            return "ob2 is less than ob1"

# Main Program
ob1 = A(10)

ob2 = A(20)

print(ob1 < ob2)

## Output
<img width="347" height="75" alt="737367414-16de1f3e-59e0-4219-a20f-3e4d894a837d" src="https://github.com/user-attachments/assets/68dee2c0-6185-4529-9dd5-04fc85d372ef" />


## Result
Thus, the Python program demonstrating operator overloading by overloading the less than (<) operator using the lt() method was successfully implemented.
