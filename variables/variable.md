# 🐍 How Python Code Executes

## 1. Introduction

Python is a high-level, interpreted programming language. It uses a combination of compilation and interpretation to execute code.

Python source code (`.py`) is converted into **bytecode**, which is executed by the Python Virtual Machine (PVM).

## 2. Python Execution Flow

```text
Python Source Code (.py)
          |
          v
      Lexical Analysis
          |
          v
       Parsing
          |
          v
      AST Generation
          |
          v
    Bytecode Compilation
          |
          v
   Python Virtual Machine
          |
          v
       Execution
          |
          v
         Output
```

## 3. Step-by-Step Explanation

### Step 1: Write Python Code

We write Python source code in a `.py` file.

```python
a = 10
b = 20
print(a + b)
```

### Step 2: Compilation

Python compiles the source code into an intermediate representation called **bytecode**.

Bytecode is not machine code. It is designed for execution by the Python Virtual Machine.

### Step 3: Bytecode

Bytecode consists of low-level instructions that represent the operations in your Python program.

You can inspect bytecode using Python's `dis` module.

```python
import dis

def add():
    a = 10
    b = 20
    return a + b

dis.dis(add)
```

### Step 4: Python Virtual Machine (PVM)

The PVM executes the bytecode instructions.

It is the runtime engine responsible for executing Python bytecode.

### Step 5: Output

The program produces the expected result.

```text
30
```

## 4. What is Python Bytecode?

- Bytecode is an intermediate representation of Python code.
- It is lower-level than Python source code.
- It is executed by the Python Virtual Machine.
- CPython can cache compiled bytecode in `__pycache__` as `.pyc` files.

## 5. What is CPython?

CPython is the standard and most widely used implementation of Python.

It is written primarily in C and includes:
- Python compiler
- Python Virtual Machine
- Memory management
- Garbage collection mechanisms

## 6. What is GIL?

GIL stands for Global Interpreter Lock.

In traditional GIL-enabled CPython:
- Only one thread can hold the GIL at a time.
- It limits simultaneous execution of Python bytecode by multiple threads.
- It can limit CPU-bound multithreading performance.

For CPU-bound workloads, multiprocessing can provide parallel execution.

Note: CPython also offers optional free-threaded builds without the GIL.

## 7. Important Python Execution Terms

| Term | Meaning |
|---|---|
| Source Code | Human-readable Python code |
| Compiler | Converts source code into bytecode |
| Bytecode | Intermediate instructions |
| PVM | Executes Python bytecode |
| CPython | Standard Python implementation |
| GIL | Global Interpreter Lock |
| `.pyc` | Cached compiled bytecode file |
| `__pycache__` | Directory containing cached bytecode |

## 8. Interview Questions

**Q1. Is Python compiled or interpreted?**

Python uses both compilation and interpretation. In CPython, source code is compiled into bytecode, which is then executed by the PVM.

**Q2. What is PVM?**

PVM stands for Python Virtual Machine. It executes Python bytecode.

**Q3. What is bytecode?**

Bytecode is an intermediate representation generated from Python source code.

**Q4. What is CPython?**

CPython is the standard implementation of Python, written primarily in C.

**Q5. What is the purpose of `__pycache__`?**

It stores cached bytecode files to help speed up subsequent program loading.

---

## 9. Quick Revision

Remember this execution flow:

**Source Code → Compilation → Bytecode → PVM → Output**

## 10. Practical Learning

Try these commands:

```bash
python --version
python app.py
python -m dis app.py
```

**Learning Goal:** Understand how Python converts human-readable source code into executable instructions.
