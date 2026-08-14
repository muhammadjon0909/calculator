# calculator
simple calcularor in Python


---

num1 = float(input("Enter first number: "))
operator = input("Enter operator (+, -, *, /): ")
num2 = float(input("Enter second number: "))

if operator == "+":
    result = num1 + num2
elif operator == "-":
    result = num1 - num2
elif operator == "*":
    result = num1 * num2
elif operator == "/":
    if num2 == 0:
        result = "Error: cannot divide by zero"
    else:
        result = num1 / num2
else:
    result = "Error: invalid operator"

print("Result:", result)

---
