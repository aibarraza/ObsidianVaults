## What is a Virtual Environment?
A virtual environment is an isolated Python environment that allows you to install packages and dependencies specific to a project without affecting your system's Python installation or other projects.

## Basic Commands

### 1. Creating a Virtual Environment
```bash
# Basic syntax
python3 -m venv <environment_name>

# Common examples
python3 -m venv .venv        # Hidden directory (common for projects)
python3 -m venv venv        # Visible directory
python3 -m venv env         # Another common name
```

### 2. Activating a Virtual Environment
```bash
# On macOS and Linux
source <environment_name>/bin/activate

# Examples
source .venv/bin/activate   # For .venv directory
source venv/bin/activate    # For venv directory
```

When activated, you'll see the environment name in your prompt:
```bash
(.venv) username@computer ~/project %
```

### 3. Deactivating a Virtual Environment
```bash
deactivate
```

## Working with Dependencies

### 1. Installing Packages
```bash
# Make sure your virtual environment is activated first!
pip install <package_name>           # Install a single package
pip install -r requirements.txt      # Install from requirements file
```

### 2. Viewing Installed Packages
```bash
pip list                            # List all installed packages
pip freeze                          # List packages in requirements format
pip freeze > requirements.txt       # Save package list to file
```

## Practical Example (Your Backup Script)

### First Time Setup
```bash
# 1. Create the virtual environment
cd ~/bin                            # Go to project directory
python3 -m venv .venv              # Create environment

# 2. Activate it
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run your script
python dailyBackup.py
```

### Regular Usage
```bash
# 1. Navigate to project
cd ~/bin

# 2. Activate environment
source .venv/bin/activate

# 3. Run script
python dailyBackup.py

# 4. When finished
deactivate
```

## Best Practices

1. **One Environment Per Project**
   - Keep each project isolated with its own virtual environment
   - Name environments consistently (`.venv` or `venv` are common)

2. **Requirements File**
   - Keep a `requirements.txt` file in your project
   - Update it when adding new dependencies:
     ```bash
     pip freeze > requirements.txt
     ```

3. **Activation Check**
   - Always check if you're in the right environment before installing packages
   - Look for the `(.venv)` prefix in your prompt

4. **.gitignore**
   - If using git, add your virtual environment directory to `.gitignore`:
     ```
     .venv/
     venv/
     env/
     ```

## Common Issues and Solutions

1. **"Command not found: activate"**
   - Make sure you're using `source` before the activate script
   - Check that you're in the right directory

2. **"externally-managed-environment" Error**
   - This means you're trying to install packages globally
   - Make sure your virtual environment is activated first

3. **Wrong Python Version**
   - Check Python version in your environment:
     ```bash
     python --version
     ```
   - Create a new environment with specific Python version:
     ```bash
     python3.9 -m venv .venv
     ```

## Quick Reference for Your Backup Script

```bash
# Daily usage (one-liner):
cd ~/bin && source .venv/bin/activate && python dailyBackup.py

# When finished:
deactivate
```

Remember: The virtual environment only needs to be created once, but it needs to be activated each time you open a new terminal and want to run the script.
