# calculator
simple calcularor in Python
my first project


---

x = float(input("Enter first number: "))
operator = input("Enter operator (+, -, *, /): ")
y = float(input("Enter second number: "))

if operator == "+":
    result = x + y
elif operator == "-":
    result = x - y
elif operator == "*":
    result = x * y
elif operator == "/":
    if num2 == 0:
        result = "Error: cannot divide by zero"
    else:
        result = x / y
else:
    result = "Error: invalid operator"

print("Result:", result)

---
