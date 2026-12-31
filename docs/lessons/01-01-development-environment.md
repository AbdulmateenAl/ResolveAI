# Lesson 1.1 — Development environment

Estimated time: 60–90 minutes.

## Learning objectives

By the end of this lesson you will be able to identify your Python interpreter, isolate a project's dependencies, use basic shell commands, and create a Git commit. You will also be able to explain why these steps matter when collaborating on an ML project.

## 1. Identify your tools

Open PowerShell in the project directory and run the commands one at a time.

```powershell
Get-Location
Get-ChildItem -Force
python --version
py -0p
git --version
```

`python` runs the interpreter selected by the shell. `py` is a Windows Python launcher that can select one of several installed interpreters. Different interpreters can have different packages installed.

During initial inspection, this computer reported Python 3.14 through `python` and Python 3.13 through the launcher. We will use Python 3.13 for the introductory work and evaluate ML library compatibility before beginning model training.

**Exercise:** Use the command below with `python` and again with `py -3.13`. Explain their output.

```powershell
python -c "import sys; print(sys.executable)"
py -3.13 -c "import sys; print(sys.executable)"
```

## 2. Create a virtual environment

A virtual environment gives this project its own Python executable and package directory. This helps prevent two projects' dependencies from interfering with each other.

Create an environment in the current directory.

```powershell
py -3.13 -m venv .venv
```

Activate it in PowerShell.

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use the environment directly without changing your execution policy.

```powershell
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
```

When activation works, the following should identify the virtual environment's interpreter and `pip` location.

```powershell
python -c "import sys; print(sys.executable)"
python -m pip --version
```

**Exercise:** Explain why running `python -m pip` helps you install packages into the currently selected Python interpreter. Verify that both the interpreter and `pip` paths include `.venv`.

## 3. Shell practice

Practise the following operations using PowerShell.

| PowerShell command | Linux equivalent | Purpose |
|---|---|---|
| `Get-Location` | `pwd` | Print the current directory |
| `Get-ChildItem` | `ls` | List directory contents |
| `Set-Location docs` | `cd docs` | Enter the documentation folder |
| `Set-Location ..` | `cd ..` | Move to the parent directory |
| `New-Item -ItemType Directory exercises` | `mkdir exercises` | Create a directory |

Return to the repository root after practising. Linux hands-on work will continue when we establish the project's Linux environment.

## 4. Write your first program

Create a directory named `exercises` at the repository root and a file named `hello_resolveai.py` inside it.

Your program should:

1. Print the name of our project.
2. Store a customer complaint in a variable.
3. Print the complaint.
4. Print the number of characters in the complaint using Python's `len()` function.

Run your program.

```powershell
python exercises/hello_resolveai.py
```

You may also run it directly with `.venv\Scripts\python.exe` if you did not activate the environment.

For a challenge, print the number of words using `split()` and `len()` together. Think about what might happen with multiple spaces and punctuation.

## 5. Initialise Git

From the project root:

```powershell
git init
git status
git check-ignore .venv/ .env
```

Examine `.gitignore` and explain why confidential environment variables, dependency environments and generated artifacts should be excluded from Git.

Stage your changes individually and inspect the staged list before committing.

```powershell
git add README.md .gitignore docs exercises/hello_resolveai.py
git diff --cached --stat
git commit -m "Set up ResolveAI learning project"
git status
```

If Git reports that author identity is missing, configure the name and email you intend to use for this repository, then retry the commit. Use your actual preferred identity.

## 6. Your checkpoint

Before moving on, answer these questions in your journal:

1. What is the difference between a Python interpreter and a virtual environment?
2. How do you verify that a package is installed into the project's environment?
3. What is the purpose of `.gitignore`?
4. What is the difference between `git add` and `git commit`?
5. What information did your first Python program produce from the customer complaint?

### Submit for review

- Your `exercises/hello_resolveai.py` implementation.
- The output of your program.
- The interpreter path and `git status` output.
- Your answers to the five checkpoint questions.

Your tutor will review your work, ask any follow-up questions and introduce Lesson 1.2 — Practical Python.
