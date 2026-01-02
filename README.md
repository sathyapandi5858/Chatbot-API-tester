# Python environment setup

This project uses a virtual environment named `.venv` in the project root.

Quick setup (PowerShell):

```powershell
Push-Location 'C:\Users\admin\OneDrive\Documents\project'
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Pop-Location
```

- Edit `requirements.txt` to add dependencies.
- To run a script with the venv's Python, use `.venv\Scripts\python.exe script.py`.
