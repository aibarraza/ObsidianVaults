Absolutely! Here's a **detailed, example-based guide** to using GitHub with your `code` repo — tailored for your learning journey.

---

## 🧭 GITHUB: STEP-BY-STEP USAGE GUIDE

Let’s imagine you’re working on a **Python calculator** in your `code` repo. Here’s how you would go from creating it to pushing it live on GitHub.

---

## ✅ STEP 1: Create a New Branch for Your Work

Why?  
We don’t want to mess up the main (stable) version. We create a _feature branch_ to work safely.

```bash
cd ~/code
git checkout -b feature/python-calculator
```

🧠 This creates a new branch called `feature/python-calculator` and switches you into it.

---

## ✅ STEP 2: Create Project Folders and Files

```bash
mkdir -p python/beginner-projects/calculator
cd python/beginner-projects/calculator
```

Then create files:

```bash
touch calculator.py README.md
```

Edit `README.md` to say:

```markdown
# Python Calculator

Basic calculator to add, subtract, multiply, and divide numbers.
```

Edit `calculator.py` to say:

```python
def add(a, b):
    return a + b

print("2 + 3 =", add(2, 3))
```

---

## ✅ STEP 3: See Your Changes

```bash
git status
```

👀 This shows what files were added or changed.

---

## ✅ STEP 4: Stage and Commit

**Stage** (prepare) the changes:

```bash
git add .
```

**Commit** (save) them locally:

```bash
git commit -m "Add basic calculator with add function"
```

🧠 A commit is like a save point. You can always go back.

---

## ✅ STEP 5: Push to GitHub

```bash
git push --set-upstream origin feature/python-calculator
```

This uploads your branch to GitHub for the first time.

Now visit:  
👉 `https://github.com/aibarraza/code`  
You’ll see a **“Compare & Pull Request”** button. Click it to open a Pull Request (PR) — a way to propose your change to the `main` branch.

---

## ✅ STEP 6: Merge to Main (on GitHub)

- Review your code in the PR.
    
- Click **Merge pull request**.
    
- Delete the branch afterward if prompted.
    

---

## ✅ STEP 7: Pull the Latest Main Locally

After merging:

```bash
git checkout main
git pull
```

This updates your local `main` branch with what’s now on GitHub.

---

## 🔄 DAILY WORKFLOW EXAMPLE

Here’s a simple daily checklist:

```bash
cd ~/code
git pull                             # Get latest changes

# Work on a new file
nano docs/learning-notes.md

git add docs/learning-notes.md
git commit -m "Update learning notes for week 1"
git push                             # Push to GitHub
```

---

## 🧠 EXTRA TIPS

- Always `git pull` before you start your day.
    
- Use branches for projects (`feature/js-todo-list`, etc.)
    
- Keep commit messages simple:
    
    - `Add calculator app`
        
    - `Fix divide by zero bug`
        
    - `Update README instructions`
        

---

## ✅ YOU NOW KNOW:

- How to create branches safely
    
- How to write, save, and push your work
    
- How to use GitHub to review and merge
    



---

## 🧳 Current Setup: **Monorepo for Learning Projects**

Right now your repo `code` contains:

- Python experiments
    
- JavaScript mini apps
    
- Swift iOS samples
    
- Shell scripts
    
- Learning notes
    

This is called a **monorepo** — a _single_ GitHub repository that contains **many unrelated small projects**.

### ✅ When is this good?

- You're **learning**, not building for production
    
- You want **everything in one place**
    
- Your projects are **small, modular**, and not shared with others
    
- You benefit from **shared documentation and logs**
    

---

## 🧱 When to Create a **New, Separate Repository**

Let’s say you start working on a bigger project, like:

- A full React app with backend and auth
    
- An iOS app you want to publish
    
- A portfolio website
    
- A CLI tool you want to distribute
    

Then yes — you would create a **dedicated repo** just for that project.

### ✅ Benefits of a separate repo:

- It has **its own README, issues, and branches**
    
- Easy to share (`github.com/you/project-name`)
    
- Doesn’t clutter your learning repo
    
- Clear separation of concerns
    

---

## 🚦How to Decide?

|Project Type|Where to Put It|
|---|---|
|Small experiments, toy projects|Keep in `code`|
|Multi-file apps or libraries|Create a new repository|
|Anything you want to deploy/share|Create a new repository|
|Personal learning & notes|Keep in `code`|

---

## 🧭 Example Workflow

1. **In `code` repo**:
    
    ```
    code/
    ├── python/
    ├── javascript/
    └── docs/
    ```
    
2. **New repo for bigger app**:
    
    - Go to GitHub → New repo → `weather-api-server`
        
    - Clone it separately:
        
        ```bash
        cd ~/code
        git clone git@github.com:aibarraza/weather-api-server.git
        cd weather-api-server
        ```
        
3. Work in that directory like any normal Git repo.
    

---

## 🔁 It's Flexible

- You can start a project in `code/`, and _move it to its own repo later_
    
- GitHub lets you easily clone, split, or restructure
    

---

Awesome. Here's **how to split a project** from your monorepo (`code/`) into its own standalone GitHub repository, step-by-step:

---

## 🎯 Goal:

You have this inside your `code` repo:

```
code/
├── python/
│   └── beginner-projects/
│       └── calculator/        👈 You want to split *this*
```

You want to move `calculator/` into a new repo called `python-calculator`.

---

## 🧱 STEP 1: Navigate to Your Main Repo

```bash
cd ~/code
```

---

## 🧬 STEP 2: Use Git Subdirectory Filter to Split It

We’ll use a tool called `git subtree` or `filter-repo` to keep the history only for the folder you're splitting.

Here’s a clean method using `git subtree`:

```bash
git subtree split --prefix=python/beginner-projects/calculator -b split-calculator
```

This creates a **new branch** called `split-calculator` that contains only the folder and its full history.

---

## 🚀 STEP 3: Create the New Repo on GitHub

1. Go to: [https://github.com/new](https://github.com/new)
    
2. Name it: `python-calculator`
    
3. Leave “Initialize with README” unchecked
    
4. Click **Create repository**
    

---

## 🔗 STEP 4: Push the New Branch to the New Repo

```bash
git clone git@github.com:aibarraza/code.git temp-calculator
cd temp-calculator
git remote add calculator git@github.com:aibarraza/python-calculator.git
git push calculator split-calculator:main
```

That command pushes the new branch as the `main` branch to your new repo.

---

## 🧹 STEP 5: Clean Up (Optional)

```bash
cd ..
rm -rf temp-calculator
```

---

## ✅ You Now Have:

- Your learning repo (`code/`)
    
- A new standalone repo: [github.com/aibarraza/python-calculator](https://github.com/aibarraza/python-calculator)  
    → With its full commit history, clean and self-contained.
    

---
Here is your ready-to-use automation script:

📦 [Download split_to_repo.sh](sandbox:/mnt/data/split_to_repo.sh)

---

## 🧪 How to Use:

```bash
chmod +x split_to_repo.sh
./split_to_repo.sh python/beginner-projects/calculator python-calculator aibarraza
```

This will:

1. Extract only the `calculator` project from your `code` repo
    
2. Push it to a new GitHub repo at `github.com/aibarraza/python-calculator`
    

```bash
#!/bin/bash

# Usage: ./split_to_repo.sh folder_path new_repo_name github_username

if [ "$#" -ne 3 ]; then
    echo "Usage: $0 folder_path new_repo_name github_username"
    exit 1
fi

FOLDER_PATH=$1
NEW_REPO_NAME=$2
GITHUB_USER=$3

BRANCH_NAME="split-${NEW_REPO_NAME}"
TEMP_DIR="temp-${NEW_REPO_NAME}"

echo "Creating split branch from ${FOLDER_PATH}..."
git subtree split --prefix=${FOLDER_PATH} -b ${BRANCH_NAME}

echo "Cloning original repo to temp dir..."
git clone . ${TEMP_DIR}
cd ${TEMP_DIR}

echo "Adding new remote repo and pushing..."
git remote add ${NEW_REPO_NAME} git@github.com:${GITHUB_USER}/${NEW_REPO_NAME}.git
git push ${NEW_REPO_NAME} ${BRANCH_NAME}:main

echo "Cleaning up..."
cd ..
rm -rf ${TEMP_DIR}

echo "✅ Successfully pushed ${FOLDER_PATH} to ${NEW_REPO_NAME} on GitHub."

```


Great catch — let’s explain what I meant by **"create the GitHub repo automatically via API."**

---

## 🔍 What You’re Doing Now (Manually)

Currently, you:

1. Go to GitHub in your browser
    
2. Click “New Repository”
    
3. Type a name like `python-calculator`
    
4. Click “Create Repository”
    

Then you go back to terminal and run:

```bash
git remote add origin git@github.com:aibarraza/python-calculator.git
```

That’s **manual creation**.

---

## 🔁 What I Meant by "Automatically via API"

GitHub provides an **API** — a way for your terminal (or scripts) to _talk to GitHub_ programmatically.

So instead of opening a browser, your script could do this:

```bash
curl -u aibarraza \
  -H "Accept: application/vnd.github+json" \
  -d '{"name":"python-calculator", "private":false}' \
  https://api.github.com/user/repos
```

That command says:  
🗣️ "Hey GitHub, create a new public repo called `python-calculator` for user `aibarraza`."

---

## ✅ Why Automate It?

- **Saves time**: no clicking around
    
- **Repeatable**: ideal if you’re splitting multiple projects
    
- **Part of the script**: you only run one command and _everything happens_
    

---

## 🔐 What’s Required

To use the GitHub API, you must:

- Have a **GitHub Personal Access Token (PAT)**  
    (It replaces your password in scripts)
    
- Keep that token **safe and secret**
    

---

## 💡 Summary

**“Create the GitHub repo automatically via API”** means:


---

## 🚀 GitHub Repo Split + Auto Creation Script

Save this as `split_to_repo_auto.sh`:

```bash
#!/bin/bash

# Usage: ./split_to_repo_auto.sh folder_path new_repo_name github_username github_token

if [ "$#" -ne 4 ]; then
    echo "Usage: $0 folder_path new_repo_name github_username github_token"
    exit 1
fi

FOLDER_PATH=$1
NEW_REPO_NAME=$2
GITHUB_USER=$3
GITHUB_TOKEN=$4

BRANCH_NAME="split-${NEW_REPO_NAME}"
TEMP_DIR="temp-${NEW_REPO_NAME}"

echo "📡 Creating GitHub repo '${NEW_REPO_NAME}'..."
curl -u ${GITHUB_USER}:${GITHUB_TOKEN} https://api.github.com/user/repos -d '{"name":"'"${NEW_REPO_NAME}"'", "private":false}'

echo "🌿 Creating a branch containing only '${FOLDER_PATH}'..."
git subtree split --prefix=${FOLDER_PATH} -b ${BRANCH_NAME}

echo "🧪 Cloning the current repo to '${TEMP_DIR}'..."
git clone . ${TEMP_DIR}
cd ${TEMP_DIR}

echo "🔗 Adding remote to new GitHub repo..."
git remote add ${NEW_REPO_NAME} git@github.com:${GITHUB_USER}/${NEW_REPO_NAME}.git

echo "🚀 Pushing extracted project to new repo..."
git push ${NEW_REPO_NAME} ${BRANCH_NAME}:main

echo "🧹 Cleaning up temporary directory..."
cd ..
rm -rf ${TEMP_DIR}

echo "✅ Done! '${FOLDER_PATH}' is now its own GitHub repo at https://github.com/${GITHUB_USER}/${NEW_REPO_NAME}"
```

---

## 🧪 How to Use It

1. Make the script executable:
    
    ```bash
    chmod +x split_to_repo_auto.sh
    ```
    
2. Run it:
    
    ```bash
    ./split_to_repo_auto.sh python/beginner-projects/calculator python-calculator aibarraza YOUR_GITHUB_TOKEN
    ```
    

> Replace `YOUR_GITHUB_TOKEN` with a [GitHub personal access token](https://github.com/settings/tokens) that has `repo` access.

---

Let me know if you want to:

- Make the repo private
    
- Add default files like `.gitignore` or `README.md`
    
- Automate multiple folders in a batch run