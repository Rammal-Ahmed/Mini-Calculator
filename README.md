# 🧮 Mini Calculator

A small command-line calculator written in Python. It takes two numbers and an operator, does the math, and handles mistakes gracefully instead of crashing.

I built this while practising exception handling (`try`, `except`, `else`, `finally`) as part of my Python and data analytics learning.

---

## What it does

- Supports addition, subtraction, multiplication and division
- Accepts decimal numbers
- Catches invalid numbers and invalid operators
- Blocks division by zero with a clear message
- Lets you run as many calculations as you like in one session
- Shows results rounded to 3 decimal places

---

## How to run

Make sure Python 3 is installed, then:

```bash
git clone https://github.com/Rammal-Ahmed/mini-calculator-python.git
cd mini-calculator-python
python mini_calculator.py
```

---

## Sample output

```
========================================
            MINI CALCULATOR
========================================

Enter 1st number: 12
Choose an operation (+ , - , * , /): /
Enter 2nd number: 5

Output: 12 / 5 = 2.400
----------------------------------------
Do you want to calculate again? (y/n): n

========================================
     Thanks for using Mini Calculator
========================================
      See you in the next repository!
```

Division by zero:

```
Enter 1st number: 8
Choose an operation (+ , - , * , /): /
Enter 2nd number: 0

Error: Division by zero is not allowed.
```

---

## Concepts practised

- User input and type conversion
- Functions
- `if` / `elif` / `else`
- `try` / `except` / `else` / `finally`
- `while` loops
- Formatted strings (f-strings)

---

## Ideas for later

- Add modulus and power operations
- Keep a history of calculations
- Build a simple GUI version

---

## About me

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)

<div align="center">

If you found this useful, consider giving it a star ⭐

**I truly value your feedback and welcome any suggestions for improvement**

**Always open to fresh perspectives, constructive feedback, and new ideas**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details

---

*Developed as part of my Python programming practice*

---

**Project Status:** Completed

</div>
