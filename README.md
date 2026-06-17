🧮 Simple Calculator using Python

🎯 Objective
       The objective of this project is to build a simple command-line calculator using Python that performs basic arithmetic operations like addition, subtraction, multiplication, and division. This project helps improve understanding of Python fundamentals such as input handling, conditional statements, and operators.
       
💡 About the Project

   This calculator takes two numbers from the user and allows them to choose an operation. Based on the selected option, it performs the calculation and displays the result. It is a beginner-friendly project developed as part of the CodSoft Python Programming Internship.
   
🚀 Features

  Addition of two numbers
  Subtraction of two numbers
  Multiplication of two numbers
  Division with zero-check handling
  
code 

a = int(input("Enter number 1: "))
b = int(input("Enter number 2: "))

print("1.Add")
print("2.Sub")
print("3.Mul")
print("4.Div")

op = input("Choose option: ")

if op == "1":
    print("Result =", a + b)

elif op == "2":
    print("Result =", a - b)

elif op == "3":
    print("Result =", a * b)

elif op == "4":
    print("Result =", a / b)

else:
    print("Wrong choice")
    
🧠 Key Learnings

Input and output handling in Python
Conditional statements (if-elif-else)
Arithmetic operations
Logical thinking and problem solving

🔗 Project Info

Internship: CodSoft
Project Type: Python Beginner Project

