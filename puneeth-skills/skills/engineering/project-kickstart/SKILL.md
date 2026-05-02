---
name: project-kickstart
description: Set up any new Python project from scratch using uv — init, dependencies, folder structure, Jupyter notebook with project kernel, git init, and initial commit. Use when starting a new project, creating a new repo, or setting up a fresh Python workspace.
---

# Project Kickstart

Tell me the project name and what it does in one sentence. I'll handle the rest.

## What I'll set up

### 1. Initialize with uv
```
uv init project-name
cd project-name
```

### 2. Add core dependencies
```
uv add python-dotenv ipykernel jupyter
```
Then add whatever your project needs (e.g. `uv add langchain fastapi torch pandas`).

### 3. Register the project kernel for Jupyter
So your notebooks use the project's environment, not system Python:
```
uv run python -m ipykernel install --user --name project-name --display-name "project-name"
```

### 4. Folder structure
```
project-name/
├── src/              # main source code
├── data/             # raw and processed data
├── notebooks/        # Jupyter notebooks for experimentation
│   └── explore.ipynb # starter notebook, kernel set to project
├── tests/            # test files
├── .env              # your actual secrets (never committed)
├── .env.example      # template for others
└── README.md         # placeholder
```

### 5. Git setup
```
git init
git add .
git commit -m "feat: initial project setup"
```
`.gitignore` will include `.env`, `__pycache__`, `.venv`, `.ipynb_checkpoints`.

## Before you run any code

`uv` manages its own environment — never use bare `python script.py` or it'll silently use your system Python and ignore your dependencies.

**Always run code one of these two ways:**

Option A — prefix every command with `uv run`:
```
uv run python script.py
uv run pytest
uv run jupyter notebook
```

Option B — activate the environment first, then use `python` normally:
```
source .venv/bin/activate      # Mac/Linux
.venv\Scripts\activate         # Windows

python script.py               # now uses the project env
```

**Verify you're using the right interpreter:**
```
uv run python -c "import sys; print(sys.executable)"
```
It should print a path inside your project folder, not `/usr/bin/python` or similar.

**In Cursor** — open the command palette, search "Python: Select Interpreter", and pick the one inside `.venv` in your project folder.

## After setup

Run `/write-spec` before writing any code — document what you're building, why, and how before touching the keyboard. That's what keeps you focused and on track.
