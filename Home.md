Get Started with python opcua:

### 1 Install VSC "https://code.visualstudio.com/"

### 2 install Python "https://www.python.org/"
* To check Version enter in console "python --version"

### 3 Get Stated with Python Development
1. Welcome screen in VSC
2. Open Folder (Project Folder)
3. Create a Python environment (.venv)
4. Choose interpreter (Python 3.1x.x)

### 4 Create a script.py File in .venv
    print('Hello Python')

run code:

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

**1. Open Windows PowerShell change directory to your Project e.g.:**
    
    cd  D:\___Projects\python_project

**2. Enter ".venv\Scripts\Activate.ps1" in PowerShell**

_If an Error occured that you cant run scripts, run:_
 
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

_repeat Step 2._

**3. Install opcua (or other plugins)**

Enter in PowerShell:

    pip install opcua

and/or other plugins as:

    pip install cryptography





