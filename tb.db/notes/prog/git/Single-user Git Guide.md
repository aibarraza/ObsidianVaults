
---

# The Solo Developer's Guide to Git and GitHub

This guide is a comprehensive reference for using Git and GitHub as a single developer. It focuses on a simple, efficient workflow while also covering key concepts and advanced techniques for managing your project's history. Once you understand the workflow, move on to [[#Git Key Terms and Definitions]], [[#Creating a New Git Repository]] and [[#Move Your Existing Git Repo to Lovable]].

---

## Part 1: Core Git Concepts

Before diving into commands, it's essential to understand a few key terms.

- **`HEAD`**: Your bookmark in the project's history. It's a pointer to the commit you are currently on. `HEAD` usually points to the name of a branch (like `main`), which in turn points to the latest commit on that branch.
    
- **Working Directory**: The files and folders you see and edit on your computer.
    
- **Staging Area (or Index)**: A temporary holding space where you collect all the changes you want to include in your next commit.
    
- **Repository**: A project's complete history, including all commits, branches, and other metadata.
    
    - **Local Repository**: The repository stored on your computer.
        
    - **Remote Repository**: The repository stored on a service like GitHub.
        

---

## Part 2: Starting a New Project

This phase sets up your local and remote repositories for the first time.

### 1. Initialize the Repository

Navigate to your project's folder in your terminal and run the following command. The `-b main` flag creates your first branch and names it `main`.

```
git init -b main
```

### 2. Make Your First Commit

Create your initial project files (e.g., a `README.md` or `index.html`). Then, stage all your changes and commit them.

```
# Stage all new and modified files in the current directory
git add .

# Commit the staged changes with a descriptive message
git commit -m "Initial commit"
```

### 3. Link to a Remote Repository (e.g., GitHub)

After creating an empty repository on GitHub, link your local repository to it. The `origin` remote is the standard name for the primary remote repository.

```
# Link your local repo to the remote repo's URL
git remote add origin https://github.com/your-username/your-repo-name.git

# Push your local 'main' branch to the remote 'origin'
# The '-u' flag links your local branch to the remote one for easy syncing
git push -u origin main
```

The `-u` flag is important here; it tells Git to remember that your local `main` branch should track the remote `main` branch. After this, you can simply use `git push` and `git pull`.

---

## Part 3: The Day-to-Day Workflow Loop

This is the core of your workflow for personal projects. You will repeat these steps for every new feature, bug fix, or set of changes.

1. **Make Changes:** Write your code, create new files, delete old ones, or make any edits. This work happens in your **working directory**.
    
2. **Commit All Changes:** When you are ready to save all your work as a single, coherent snapshot, use the following commands.
    
    - `git add .`: This command stages all new, modified, and deleted files in your current directory. It's a simple, fast way to prepare all your changes for the next commit.
        
    - `git commit -m "A clear message describing what you did"`: This command permanently records the staged changes as a new commit in your local repository.
        
    
    ```
    git add .
    git commit -m "Add new feature to calculate totals"
    ```
    
3. **Push Your Commits:** Send your local commits to your remote repository on GitHub.
    
    - `git push`: This command sends your new commits to the remote branch you set up earlier. Your work is now backed up and accessible from anywhere.
        

---

## Part 4: Handling Mistakes

Even with a simple workflow, mistakes happen. As a single user, you have several safe ways to "undo" things.

### Scenario A: Amending the Last Commit (Before Pushing)

You just committed, but you realize you forgot a file or made a typo in the commit message. Since this commit is still only on your computer, it's safe to change it.

- To change the commit message:
    
    ```
    git commit --amend -m "The new, correct commit message"
    ```
    
- To add files to the last commit:
    
    
    ```
    git add .
    git commit --amend --no-edit
    ```
    

### Scenario B: Throwing Away Uncommitted Local Changes (DANGEROUS)

You've made some changes but haven't committed them. Now you want to completely discard them and revert to the state of your last commit.

- **WARNING: This is a destructive action and will permanently delete your uncommitted work.**
    
    
    ```
    git reset --hard
    ```
    

### Scenario C: Undoing a Pushed Commit (The Safe Way)

You've already pushed a bad commit to GitHub. **Never use `git reset --hard` on a pushed commit.** The safest way to handle this is with `git revert`.

- `git revert <commit-hash>`: This command creates a **new commit** that undoes the changes of a previous commit. This keeps your project's history intact and is the safest way to undo a public commit.
    

---

## Part 5: The Power of Branching (The Advanced Solo Workflow)

As a single developer, branching is not about collaboration; it's about **risk management and organization.** It allows you to work on a new feature in an isolated "sandbox" without affecting your stable `main` branch.

### The Branching Workflow

1. **Start Your Work in a New Branch:**
    
    
    ```
    # Creates a new branch and switches to it in one step
    git switch -c new-feature-name
    ```
    
2. Develop and Back Up Your Work:
    
    Repeat your day-to-day workflow loop (commit, push) on this new branch. Pushing your feature branch ensures your work is backed up and accessible from other machines.
    
    
    ```
    git add .
    git commit -m "Add part of new feature"
    git push -u origin new-feature-name
    ```
    
3. Finalize and Merge Your Feature:
    
    When the feature is complete and working, you can safely integrate it into main.
    
    - **Switch back to the `main` branch:**
        
        
        ```
        git switch main
        ```
        
    - **(Important) Pull any recent updates to `main`:** This ensures your local `main` branch is fully synchronized with the remote, preventing small divergences in your history. This is only necessary if you have made any changes to `main` that are not included in your new feature branch.
        
        
        ```
        git pull
        ```
        
    - **Merge your feature branch into `main`:**
        
        
        ```
        git merge new-feature-name
        ```
        
    - **Push the new, merged `main` branch to GitHub:**
        
        
        ```
        git push
        ```
        
4. (Optional) Delete the now-obsolete branch:
    
    Once your feature is merged and pushed, you can delete both the local and remote branches to keep your repository clean.
    
    
    ```
    git branch -d new-feature-name          # Delete the local branch
    git push origin --delete new-feature-name  # Delete the remote branch
    ```
    

---

## Part 6: Navigating and Restoring History

### 1. Viewing Your Commit History

The `git log` command is your primary tool for exploring your project's history.

- `git log`: Shows a detailed list of every commit's hash, author, date, and message.
    
- `git log --oneline`: Provides a much cleaner, single-line summary for each commit. This is the recommended way to quickly find a specific commit's hash.
    
    
    ```
    git log --oneline
    ```
    
    _Example Output:_
    
    ```
    a1b2c3d (HEAD -> main) Add new feature
    e4f5g6h Fix typo in README.md
    123abc4 Initial commit
    ```
    

### 2. Restoring an Old Commit

Sometimes you need to go back to a previous state of your code. The safest method is to use `git revert`.

- **`git revert <commit-hash>`**: This command creates a new commit that undoes the changes introduced by the specified commit. This preserves your project's history and is safe to use even on commits that have been pushed to GitHub.
    
    
    ```
    # Revert the "Add new feature" commit
    git revert a1b2c3d
    git push
    ```
    
    This leaves the "Add new feature" commit in your history but adds a new "Revert 'Add new feature'" commit that removes its changes.
    

---

This guide provides a complete, easy-to-follow workflow for managing your personal projects with Git and GitHub. Following these steps will help you work efficiently while keeping your codebase clean, organized, and well-documented.

### Git Key Terms and Definitions

Here is a list of the key terms we've discussed, along with a concise definition for each.

- **Git**: A powerful, open-source **version control system** that tracks changes to files over time. It allows you to save snapshots of your work, revert to old versions, and collaborate with others.
    
- **GitHub**: A popular web-based platform that provides **remote hosting for Git repositories**. It's a central location for storing your projects, sharing them with others, and collaborating.
    
- **Working Directory**: The files and folders on your local computer that you are currently working on. It's the "live" version of your project.
    
- **Staging Area (or Index)**: A temporary holding space where you collect and review all the changes you want to include in your next commit. You add files to this area with `git add`.
    
- **Local Repository**: The complete history of your project, including all commits and branches, stored on your computer.
    
- **Remote Repository**: A copy of your project's history stored on an external server, such as GitHub. It serves as a backup and a central point for collaboration.
    
- **Commit**: A snapshot of your project at a specific point in time. A commit is a permanent record of changes and includes a unique identifier (a hash), an author, a timestamp, and a commit message.
    
- **Branch**: An independent line of development within a repository. Branches allow you to work on new features or experiments without affecting the main codebase.
    
- **`main`**: The conventional name for the primary, default branch in a Git repository. This branch typically contains the stable, production-ready version of the code.
    
- **`HEAD`**: A pointer that indicates the commit you are currently on. It's like a bookmark for your current location in the project's history. Most of the time, `HEAD` points to the name of your current branch.
    
- **`origin`**: The conventional name for the primary **remote repository** (e.g., your project on GitHub). It's the default alias that Git uses to refer to the remote location you're syncing with.

### Creating a New Git Repository

This guide will walk you through the essential steps to get a new project started with Git and connect it to a GitHub repository. You don't have to use this guide if you begin your project in Lovable. However, if you did begin your project elsewhere and would like to continue in Lovable, the steps are after this guide.

---

### Prerequisites

- **Git:** Make sure you have Git installed on your computer. You can download it from [git-scm.com](https://git-scm.com/).
    
- **GitHub Account:** You'll need a free GitHub account to create the remote repository.
    

---

### Step 1: Create a New Repository on GitHub (The Remote)

First, we need to create an empty home for your project on GitHub.

1. Go to [github.com/new](https://github.com/new).
    
2. Give your repository a descriptive name (e.g., `My-New-Project`).
    
3. Choose whether the repository should be **Public** or **Private**.
    
4. **Important:** Do not check any boxes to add a README, `.gitignore`, or license. This will ensure the repository is completely empty, which is what we need to avoid any conflicts with your local files.
    
5. Click the **"Create repository"** button.
    

GitHub will display a page with instructions. Leave this page open, as we'll need a command from it in a later step.

---

### Step 2: Initialize Git in Your Local Folder (The Local)

Next, you'll go to your project folder on your computer and turn it into a Git repository.

1. Open your terminal or command prompt.
    
2. Navigate to your project's root folder using the `cd` command. For example:
    
    Bash
    
    ```
    cd /Users/YourName/Documents/My-New-Project
    ```
    
3. Initialize a new Git repository in this folder:
    
    Bash
    
    ```
    git init
    ```
    
    This command creates a hidden `.git` folder, which is where all of Git's version history and settings are stored locally.
    

---

### Step 3: Stage and Commit Your Files (The Snapshot)

This is a crucial two-part step. It's how you save a permanent snapshot of your work on your local machine.

1. **Stage your files:** Use the `git add .` command to tell Git which files you want to include in your next snapshot. The `.` tells Git to stage all the files in the current directory.
    
    Bash
    
    ```
    git add .
    ```
    
2. **Commit your changes:** Use `git commit -m "Your message"` to save the files you staged into a permanent snapshot (a "commit") in your local repository. The message should be a short, clear description of the changes you made.
    
    Bash
    
    ```
    git commit -m "Initial project commit"
    ```
    

This commit now exists as a permanent record, but only on your computer.

---

### Step 4: Connect Your Local and Remote Repositories (The Address)

Now you need to tell your local repository where to find its new home on GitHub. This is a one-time setup step.

1. Go back to the GitHub page from Step 1.
    
2. Find the command that looks like this:
    
    Bash
    
    ```
    git remote add origin https://github.com/yourusername/My-New-Project.git
    ```
    
3. Copy and paste this command into your terminal and run it.
    

This command creates a link between your local repository and the empty one on GitHub.

---

### Step 5: Push Your Files to GitHub (The Sync)

This is the final step to upload all your committed changes to GitHub.

1. Run the following command in your terminal:
    
    Bash
    
    ```
    git push -u origin main
    ```
    
    - **`git push`** is the command to upload your commits.
        
    - **`-u origin main`** tells Git to push your local `main` branch to the remote repository named `origin` and sets it as the default upstream branch. This means in the future, you can simply use `git push` without all the extra options.
        

After this command completes, your local commits will be copied to your GitHub repository. The commits on your local machine and the ones on GitHub are now **identical**. Refresh your GitHub page, and you'll see all your project's files online.

### Your Ongoing Workflow

From now on, whenever you make changes to your project, you'll follow a simple three-step process to save and sync your work:

1. **`git add .`** (Stage your changes)
    
2. **`git commit -m "A short message"`** (Save your local snapshot)
    
3. **`git push`** (Upload to GitHub)
---
---
---
### Move Your Existing Git Repo to Lovable

#### Available Options:

1. **Create new project + manual transfer**: 
   - Create a new Lovable project
   - Connect it to GitHub (this creates a new repo)
   - Manually copy your existing code from your old repo to the new one

2. **Copy code snippets**: 
   - For smaller projects, you can copy code snippets directly into Lovable

#### How GitHub Integration Works:

Lovable has bidirectional sync with GitHub, but it's designed to:
- Create new repositories from Lovable projects
- Sync changes both ways once connected
- Allow parallel development (you can code locally and push to GitHub, changes sync to Lovable)

#### Recommendation:

If you have an existing repo you want to work with in Lovable, the most practical approach is to create a new Lovable project, connect it to GitHub, then transfer your existing code. This way you'll get the full benefit of Lovable's real-time sync and development features.

