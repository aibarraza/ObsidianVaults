# Introduction to Git for Python Development

## What is Git?
Git is a version control system that helps you:
- Track changes in your code over time
- Collaborate with others
- Maintain different versions of your code
- Back up your work
- Experiment with new features safely

Think of Git like a time machine for your code - you can save snapshots (commits) and return to them at any time.

## Why You Need Git
For your scripts (`mov_movie.py` and `dailyBackup.py`), Git will help you:
1. Track all changes you make
2. Experiment with new features without breaking working code
3. Back up your scripts to GitHub (cloud)
4. Easily share code with others
5. Maintain documentation

## Getting Started

### 1. Initial Setup
First, let's set up Git on your Mac:

```bash
# Install Git (if not already installed)
brew install git

# Configure your identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 2. Create a New Repository
Let's create a repository for your Python scripts:

```bash
# Create a new directory for your scripts
mkdir ~/code
cd ~/code

# Initialize git repository
git init

# Create a basic structure
mkdir scripts
mkdir docs
```

### 3. Add Your Files
```bash
# Copy your existing scripts
cp ~/bin/mov_movie.py scripts/
cp ~/bin/dailyBackup.py scripts/

# Create a README file
echo "# Python Utility Scripts" > README.md
echo -e "\nCollection of personal Python utility scripts for file management and backups." >> README.md
```

### 4. First Commit
```bash
# See what files Git notices
git status

# Add files to Git's staging area
git add scripts/mov_movie.py
git add scripts/dailyBackup.py
git add README.md

# Create your first commit
git commit -m "Initial commit: Add movie listing and backup scripts"
```

## Basic Git Workflow

### 1. Making Changes
Let's say you want to update `mov_movie.py`:

```bash
# Edit the file
vim scripts/mov_movie.py

# Check what changed
git status
git diff scripts/mov_movie.py

# Stage and commit changes
git add scripts/mov_movie.py
git commit -m "Update mov_movie.py: Add better error handling"
```

### 2. Viewing History
```bash
# View commit history
git log

# View specific commit details
git show <commit-hash>

# View file history
git log --follow scripts/mov_movie.py
```

## Real-World Examples

### Example 1: Adding a New Feature
Let's say you want to add email notifications to `dailyBackup.py`:

```bash
# Create a new branch for the feature
git checkout -b add-email-notifications

# Make your changes to dailyBackup.py
# Test the changes

# Commit the changes
git add scripts/dailyBackup.py
git commit -m "Add email notifications for backup status"

# If it works, merge back to main
git checkout main
git merge add-email-notifications
```

### Example 2: Fixing a Bug
If you find a bug in `mov_movie.py`:

```bash
# Create a bug fix branch
git checkout -b fix-movie-scanner

# Fix the bug
# Test the fix

# Commit the fix
git add scripts/mov_movie.py
git commit -m "Fix: Movie scanner now properly handles spaces in filenames"

# Merge the fix
git checkout main
git merge fix-movie-scanner
```

## GitHub Integration

### 1. Setting Up GitHub
```bash
# Create a GitHub account at github.com

# Create a new repository on GitHub
# Then connect your local repo:
git remote add origin https://github.com/yourusername/code.git
git branch -M main
git push -u origin main
```

### 2. Regular Backup to GitHub
```bash
# After making changes locally
git push origin main
```

## Best Practices

### 1. Commit Messages
Write clear, descriptive commit messages:
```bash
# Good commit messages
git commit -m "Add configuration file support to mov_movie.py"
git commit -m "Fix: Handle missing directories in dailyBackup.py"
```

### 2. Branching Strategy
- `main` - Stable, working code
- Feature branches - New features
- Bug fix branches - Fixing issues

### 3. Documentation
Keep a good README.md:
```markdown
# Python Utility Scripts

Collection of personal Python utility scripts.

## Scripts

### mov_movie.py
- Movie and TV show file listing generator
- Generates organized listings for Plex
- [Usage instructions]

### dailyBackup.py
- Daily backup script
- Handles incremental backups
- [Usage instructions]
```

## Common Git Commands Cheat Sheet

```bash
# Status and Information
git status              # Check repository status
git log                 # View commit history
git diff                # View changes

# Basic Operations
git add <file>         # Stage file
git commit -m "msg"    # Commit changes
git push               # Upload to GitHub
git pull               # Download from GitHub

# Branching
git branch             # List branches
git checkout -b name   # Create new branch
git merge branch       # Merge branch

# Undo/Recovery
git checkout -- file   # Discard changes
git reset HEAD file    # Unstage file
git revert commit      # Undo commit
```

## Benefits for Your Development

1. **Safety Net**
   - Experiment without fear
   - Always have working code to fall back to
   - Never lose your work

2. **Code Organization**
   - Keep track of features and fixes
   - Maintain clean, documented history
   - Easier to manage multiple versions

3. **Backup**
   - Automatic cloud backup with GitHub
   - Access your code from anywhere
   - Share with others easily

4. **Learning and Growth**
   - Track your progress
   - Document your learning
   - Professional development practice

Would you like me to explain any of these concepts in more detail or provide more specific examples for your scripts?



I'll explain both approaches and help you choose the best one for your situation.

# Running Scripts from Git Repository vs ~/bin

## Option 1: Running from ~/bin (Recommended for System Scripts)

This is the traditional approach for personal utility scripts, where `~/bin` is in your `$PATH`. There are two ways to handle this:

### 1A. Symbolic Links (Best Practice)
```bash
# Keep scripts in git repo but link to ~/bin
cd ~/bin
ln -s ~/python-scripts/scripts/mov_movie.py mov_movie.py
ln -s ~/python-scripts/scripts/dailyBackup.py dailyBackup.py

# Make scripts executable
chmod +x ~/python-scripts/scripts/*.py
```

Benefits:
- Scripts remain in git repository
- Changes tracked by git
- Available in `$PATH` via `~/bin`
- Single source of truth

### 1B. Copy Scripts (Not Recommended)
```bash
# Copy scripts to ~/bin
cp ~/python-scripts/scripts/*.py ~/bin/
```

Drawbacks:
- Must remember to copy after changes
- Multiple copies can get out of sync
- Easy to forget version control

## Option 2: Adding Git Directory to $PATH

You could add your git repository's scripts directory to your `$PATH`:

```bash
# Add to ~/.zshrc (since you're using zsh)
echo 'export PATH="$HOME/python-scripts/scripts:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Drawbacks:
- Less conventional
- May complicate git operations
- Could cause confusion with other projects

## Recommended Setup (Best of Both Worlds)

1. **Keep Scripts in Git Repository**
```bash
# Create repository if not done
mkdir -p ~/python-scripts/scripts
cd ~/python-scripts
git init
```

2. **Create Symbolic Links**
```bash
# Create symbolic links in ~/bin
cd ~/bin
ln -s ~/python-scripts/scripts/mov_movie.py mov_movie.py
ln -s ~/python-scripts/scripts/dailyBackup.py dailyBackup.py

# Make scripts executable
chmod +x ~/python-scripts/scripts/*.py
```

3. **Update Scripts**
```bash
# Edit in git repository
cd ~/python-scripts/scripts
vim mov_movie.py

# Changes are immediately available in ~/bin via symlink
# Commit changes
git add mov_movie.py
git commit -m "Update movie script"
```

4. **Verify Setup**
```bash
# Check symlinks
ls -l ~/bin/mov_movie.py
ls -l ~/bin/dailyBackup.py

# Test running scripts
which mov_movie.py
which dailyBackup.py
```

## Why This is the Best Approach

1. **Version Control Benefits**
   - All changes tracked in git
   - Easy branching and experimentation
   - Backup via GitHub

2. **System Integration**
   - Scripts available in `$PATH`
   - Traditional Unix-like organization
   - No path complications

3. **Single Source of Truth**
   - One copy of each script
   - No synchronization needed
   - Changes immediately available

4. **Easy Maintenance**
   - Update in git repository
   - Commit changes
   - No need to copy files

5. **Professional Practice**
   - Follows DevOps principles
   - Clean separation of concerns
   - Easy to share and collaborate

## Example Workflow

```bash
# Edit script in git repository
cd ~/python-scripts/scripts
vim mov_movie.py

# Test changes
./mov_movie.py scan --debug

# Commit changes
git add mov_movie.py
git commit -m "Update scanning logic"
git push

# Script is immediately available in ~/bin
mov_movie.py scan
```

The symbolic link approach gives you the best of both worlds: proper version control with git and convenient system-wide access via `~/bin`. This is the standard practice in professional environments and will serve you well as you develop more scripts.

Would you like me to help you set this up with your existing scripts?