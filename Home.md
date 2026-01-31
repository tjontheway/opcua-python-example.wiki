Get Started with python opcua:

### 1 Install VSC "https://code.visualstudio.com/"

### 2 install Python "https://www.python.org/"
* To check Version enter in console "python --version"

### 3 Get Stated with Python Development
* Welcome screen in VSC
* Open Folder (Project Folder)
* Create a Python environment (.venv)
* Choose interpreter (Python 3.1x.x)

### 4 Create a script.py File in .venv
    print('Hello Python')
    Hello Python

***
## ---Install opcua and prepare your .venv---
What is .venv? venv = virtual environment

The venv is a virtual environment that contains all relevant Files you need for your code.

.venv/ 

├─ Scripts/ 

│        └─ activate.ps1 

├─ python.exe 

│ 

├─ pip.exe 

│ 

├─ Lib/ 

│ 

└─ site-packages/

### 1. Open Windows PowerShell change directory to your Project e.g.:
    cd  D:\___Projects\python_project

### 2. Enter ".venv\Scripts\Activate.ps1" in PowerShell

If an Error occured that you cant run scripts, run:
 
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

repeat Step 2.

### 3. Install opcua (or other plugins)

Enter in PowerShell:

    pip install opcua

and/or other plugins as:

    pip install cryptography





