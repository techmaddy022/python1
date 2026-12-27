
# 🐍 Python Fundamentals: Code Execution & Variables

<p align="center">
  <b>Understanding How Python Runs Code and Handles Data</b>
</p>

---

## 📌 Table of Contents

1. [Introduction](#-introduction)
2. [How to Run Python Code](#-how-to-run-python-code)
3. [Interactive Mode vs Script Mode](#-interactive-mode-vs-script-mode)
4. [What Are Variables?](#-what-are-variables)
5. [Variable Naming Rules](#-variable-naming-rules)
6. [Python Data Types](#-python-data-types)
7. [Multiple Variable Assignment](#-multiple-variable-assignment)
8. [Type Conversion](#-type-conversion)
9. [Taking User Input](#-taking-user-input)
10. [Practical DevOps Example](#-practical-devops-example)
11. [Interview Questions](#-interview-questions)
12. [Practice Tasks](#-practice-tasks)

---

## 🎯 Introduction

Python is a high-level, general-purpose programming language widely used in:

- Automation
- DevOps Engineering
- Cloud Computing
- Data Science
- Web Development
- Cybersecurity

Before writing automation scripts, we need to understand how Python executes code and how variables store data.

---

## 💻 How to Run Python Code

First, check whether Python is installed on your system.

**Check Python version:**

```bash
python3 --version
```

**Expected output:**

```text
Python 3.x.x
```

### Method 1: Interactive Mode

Interactive mode allows us to execute Python statements directly inside the terminal.

Start Python:

```bash
python3
```

Example:

```python
>>> print("Hello, World!")
Hello, World!

>>> 10 + 20
30
```

Exit Python:

```python
exit()
```

### Method 2: Script Mode

In script mode, we write Python code inside a `.py` file and execute it.

**Step 1: Create a Python file**

```bash
touch hello.py
```

**Step 2: Write code**

```python
print("Hello, DevOps!")
print("Learning Python")
print("Automating Tasks")
```

**Step 3: Execute the file**

```bash
python3 hello.py
```

**Output:**

```text
Hello, DevOps!
Learning Python
Automating Tasks
```

---

## ⚖️ Interactive Mode vs Script Mode

| Interactive Mode | Script Mode |
|---|---|
| Executes code directly | Executes code from a file |
| Useful for quick testing | Useful for larger programs |
| No file required | Requires `.py` file |
| Runs one statement at a time | Runs the saved script |

> 💡 **DevOps Tip:** Most automation scripts are written in `.py` files and executed using commands such as `python3 script.py`.

---

## 📦 What Are Variables?

A variable is a name that refers to a value stored in memory.

Think of a variable as a container that holds information.

**Example:**

```python
name = "Prateek"
age = 21
salary = 50000

print(name)
print(age)
print(salary)
```

**Output:**

```text
Prateek
21
50000
```

### How Variables Work

```python
server_name = "web-server"
port = 8080
is_running = True
```

| Variable | Value | Data Type |
|---|---|---|
| `server_name` | `"web-server"` | String |
| `port` | `8080` | Integer |
| `is_running` | `True` | Boolean |

> 💡 Python is dynamically typed. You don't need to declare a variable's data type explicitly.

---

## 📝 Variable Naming Rules

Python has some rules for naming variables.

### ✅ Valid Variable Names

```python
name = "Prateek"
server_name = "AWS"
age2 = 21
_private = "test"
```

### ❌ Invalid Variable Names

```python
2name = "Prateek"       # Cannot start with a number
server-name = "AWS"     # Hyphen is not allowed
class = "Python"        # Reserved keyword
```

### Important Rules

1. Variable names cannot start with a number.
2. Spaces are not allowed.
3. Underscores are allowed.
4. Variable names are case-sensitive.
5. Python reserved keywords cannot be used.

**Example of case sensitivity:**

```python
name = "Prateek"
Name = "Rahul"

print(name)
print(Name)
```

These are two different variables.

---

## 🔠 Python Data Types

Python provides different data types to store different kinds of values.

| Data Type | Example | Description |
|---|---|---|
| `int` | `age = 21` | Integer numbers |
| `float` | `price = 99.5` | Decimal numbers |
| `str` | `name = "Prateek"` | Text |
| `bool` | `status = True` | True or False |
| `list` | `[1, 2, 3]` | Ordered, mutable collection |
| `tuple` | `(1, 2, 3)` | Ordered, immutable collection |
| `set` | `{1, 2, 3}` | Collection of unique elements |
| `dict` | `{"name": "Prateek"}` | Key-value pairs |
| `NoneType` | `value = None` | Represents no value |

### Check Data Types Using `type()`

```python
name = "Prateek"
age = 21
salary = 50000.5
is_working = True

print(type(name))
print(type(age))
print(type(salary))
print(type(is_working))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

---

## 🔄 Multiple Variable Assignment

Python allows us to assign values to multiple variables in a single line.

### Assign Different Values

```python
name, age, city = "Prateek", 21, "India"

print(name)
print(age)
print(city)
```

### Assign the Same Value

```python
a = b = c = 100

print(a, b, c)
```

**Output:**

```text
100 100 100
```

---

## 🔁 Type Conversion

Type conversion means converting one data type into another.

Example:

```python
age = "21"

age = int(age)

print(age)
print(type(age))
```

**Output:**

```text
21
<class 'int'>
```

### Common Type Conversion Functions

| Function | Purpose |
|---|---|
| `int()` | Converts to integer |
| `float()` | Converts to decimal |
| `str()` | Converts to string |
| `bool()` | Converts to boolean |
| `list()` | Converts to list |

**Practical Example:**

```python
number = 100

text = str(number)

print(text)
print(type(text))
```

---

## ⌨️ Taking User Input

The `input()` function allows users to enter information while a program is running.

### Example 1: String Input

```python
name = input("Enter your name: ")

print("Welcome", name)
```

### Example 2: Integer Input

```python
age = int(input("Enter your age: "))

print("Your age is:", age)
```

> ⚠️ **Important:** The `input()` function returns a string by default. Use `int()` or `float()` when you need numeric input.

---

## ☁️ Practical DevOps Example

Variables are extremely useful in DevOps automation.

For example, we can store server configuration details in Python variables.

### Server Configuration Script

```python
server_name = "production-server"
server_ip = "192.168.1.100"
port = 8080
environment = "production"
server_status = True

print("Server Name:", server_name)
print("Server IP:", server_ip)
print("Port:", port)
print("Environment:", environment)
print("Server Status:", server_status)
```

**Real-world DevOps applications:**

- Storing server IP addresses.
- Managing AWS regions.
- Defining EC2 instance configurations.
- Storing file paths.
- Managing application ports.
- Handling environment configurations.

---

## 🎤 Important Interview Questions

**Q1. What is a variable in Python?**

A variable is a name that refers to a value in memory.

**Q2. What is dynamic typing?**

Python determines the type of a variable at runtime. We don't need to declare its type explicitly.

**Q3. What is the difference between `=` and `==`?**

- `=` is an assignment operator.
- `==` is a comparison operator.

**Q4. What is the use of `type()`?**

It returns the data type of an object.

**Q5. What does `input()` return?**

It returns a string by default.

**Q6. What is the difference between interactive mode and script mode?**

Interactive mode executes statements directly in the Python shell, whereas script mode executes code saved in a `.py` file.

**Q7. Is Python case-sensitive?**

Yes. For example, `name` and `Name` are different variables.

---

## 🧠 Practice Tasks

Try solving these without looking at the examples.

- [ ] Print your name, age and college.
- [ ] Create variables for AWS region and EC2 instance type.
- [ ] Check the data types of five variables.
- [ ] Take two numbers as input and calculate their sum.
- [ ] Convert a string into an integer.
- [ ] Assign three different values in one line.
- [ ] Create a simple server configuration script.
- [ ] Print the server details using variables.

---

## 📚 Quick Revision

| Concept | Remember |
|---|---|
| `.py` | Python file extension |
| `python3` | Starts Python interpreter |
| `print()` | Displays output |
| `input()` | Accepts user input |
| `type()` | Checks data type |
| `int()` | Converts to integer |
| `str()` | Converts to string |
| `=` | Assigns a value |
| `==` | Compares values |

---

## 🚀 What's Next?

**Next Topic: Python Operators and Expressions**

Keep learning, keep practicing, and build your own automation scripts.

<p align="center">
  <b>Learn → Practice → Automate → Build 🚀</b>
</p>

