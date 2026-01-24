Get Started with python opcua:

1 Install VSC "https://code.visualstudio.com/"
2 install Python "https://www.python.org/"
 To check Version enter in console "python --version"
3 Get Stated with Python Development
  Welcome screen in VSC
   Open Folder (Project Folder)
    Create a Python environment (.venv)
     Choose interpreter (Python 3.1x.x)
4 Create a script.py File in .venv
 print('Hello Python')

PS D:___Projects> & D:/___Projects/.venv/Scripts/python.exe d:/___Projects/.venv/script.py
Hello Python
PS D:___Projects>
What is .venv? venv = virtual environment


Install opcua and prepare your .venv Activate .venv 1 "Activate.ps1" cd D:___Projects\opcua ..venv\Scripts\Activate.ps1 In an Error occured that you cant run scripts, run: Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass Run ..venv\Scripts\Activate.ps1 again 2 install OPC UA Plugin pip install opcua

venv is a virtual environment that contains all relevant Files you need for your code.

.venv/ ├─ Scripts/ │ ├─ python.exe │ ├─ pip.exe │ └─ activate.ps1 ├─ Lib/ │ └─ site-packages/