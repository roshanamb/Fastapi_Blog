## Create Virtual environment for Python

**Run these commands (PowerShell) for Package installation :**

```powershell
1. cd "C:\RK\repos\FASTAPI_Blog"
2. python -m venv .venv
3. .\.venv\Scripts\Activate    # PowerShell: source the activation script
4. python -m pip install --upgrade pip
5. pip install -r .\requirements.txt
6. pip freeze > .\requirements.txt    [It will generate requirement.txt file for you with all package and version details in virtual environment]
```

**Run project :**

```sh
1. fast dev main.py
```

**Packages Installed :**

```sh
1. pip install fastapi[standard]
2. pip install jinja2  # Templates
```
