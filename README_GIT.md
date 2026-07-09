# 📚 Git & GitHub Complete Notes

> A complete beginner-to-advanced guide for Git and GitHub commands with Markdown syntax.

---

## 📑 Table of Contents

- [🚀 What is GitHub?](#-what-is-github)
- [⭐ GitHub Features (2026)](#-github-features-2026)
  - 🤖 GitHub Copilot
  - ⚙️ GitHub Actions
  - 🔒 Security Scan
  - 🧠 AI Code Review
- [💻 What is Git?](#-what-is-git)
- [📂 What is Version Control?](#-what-is-version-control)
- [⚡ Git Commands Sheet](#-git-commands-sheet)
- [👨‍💻 Author](#-author)

---

# 🚀 What is GitHub?

GitHub is a cloud-based platform for hosting Git repositories.

It allows developers to:

- Store code online
- Collaborate with developers
- Track issues
- Review code
- Manage project versions
- Automate software development workflows

### 📅 First Release

- **2008**

---

# ⭐ GitHub Features (2026)

### 🤖 1. GitHub Copilot

AI-powered coding assistant.

- Writes code
- Suggests code
- Explains code
- Generates functions

---

### ⚙️ 2. GitHub Actions

Automates:

- Build
- Test
- Deploy
- CI/CD workflows

---

### 🔒 3. Security Scan

Detects:

- Passwords
- API Keys
- Secrets
- Vulnerabilities

---

### 🧠 4. AI Code Review

Provides suggestions such as:

- This code may contain a bug.
- Variable name can be improved.
- This loop can be optimized.
- Unused variable detected.

---

# 💻 What is Git?

Git is a **Distributed Version Control System (DVCS)**.

Git helps developers:

- Track source code changes
- Save project history
- Collaborate with teams
- Restore previous versions
- Create and manage branches

---

# 📂 What is Version Control?

Version Control is a system that records every change made to a project over time.

### Benefits

- Recover deleted code
- Compare versions
- Collaborate safely
- Undo mistakes

---
# 📚 Git Commands Sheet

| Git Command | Explanation |
|-------------|-------------|
| `git --version` | Check the installed Git version. |
| `git config --global user.name "Kanchan Gupta"` | Set the global Git username. |
| `git config --global user.email "abc@gmail.com"` | Set the global Git email address. |
| `git config user.name` | Display the configured username. |
| `git config --list` | View all Git configuration settings. |
| `git init` | Initialize a new Git repository. |
| `git clone <repository-url>` | Clone an existing repository from GitHub or another remote source. |
| `git status` | Show the current status of the working directory and staging area. |
| `git add <filename>` | Stage a specific file for commit. |
| `git add file1 file2` | Stage multiple specified files. |
| `git add .` | Stage all modified and new files in the current directory. |
| `git add -A` | Stage all new, modified, and deleted files. |
| `git commit -m "message"` | Save the staged changes with a commit message. |
| `git commit --amend` | Modify the most recent commit or its message. |
| `git reset <commit-id>` | Reset the repository to a specific commit. |
| `git log` | Display the complete commit history. |
| `git log --oneline` | Display commit history in a compact one-line format. |
| `git log --graph --oneline --all` | Show a graphical view of branches and commit history. |
| `git branch <branch-name>` | Create a new branch. |
| `git branch` | List all local branches. |
| `git branch --show-current` | Display the currently active branch. |
| `git branch -a` | Show all local and remote branches. |
| `git switch <branch-name>` | Switch to an existing branch (recommended command). |
| `git checkout <branch-name>` | Switch to another branch (older command). |
| `git switch -c <branch-name>` | Create a new branch and switch to it. |
| `git branch -m <new-name>` | Rename the current branch. |
| `git branch -m <old-name> <new-name>` | Rename a specified branch. |
| `git branch -d <branch-name>` | Delete a merged branch. |
| `git branch -D <branch-name>` | Force delete a branch, even if it is not merged. |
| `git merge <branch-name>` | Merge another branch into the current branch. |
| `git merge --abort` | Cancel an ongoing merge if conflicts occur. |
| `git remote -v` | Display the configured remote repositories. |
| `git remote add origin <repository-url>` | Connect the local repository to a remote GitHub repository. |
| `git remote remove origin` | Remove the configured remote repository. |
| `git push -u origin <branch-name>` | Push a branch to GitHub for the first time and set the upstream branch. |
| `git push` | Upload committed changes to the remote repository. |
| `git pull` | Download and merge the latest changes from the remote repository. |
| `git pull origin <branch-name>` | Pull the latest changes from a specific branch. |
| `git fetch` | Download updates from the remote repository without merging them. |
| `git diff` | Compare the working directory with the last committed version. |
| `git diff --staged` | Compare staged changes with the last commit. |
| `git diff <branch1> <branch2>` | Compare differences between two branches. |
| `git restore <filename>` | Discard changes made to a file in the working directory. |
| `git restore --staged <filename>` | Remove a file from the staging area without deleting changes. |
| `git reset --soft HEAD~1` | Undo the last commit while keeping changes staged. |
| `git reset --hard HEAD~1` | Undo the last commit and permanently discard all changes. |
| `git stash` | Temporarily save uncommitted changes. |
| `git stash list` | Display all saved stashes. |
| `git stash pop` | Restore and remove the latest stash. |
| `git rm <filename>` | Remove a file from Git and the working directory. |
| `git rm --cached <filename>` | Remove a file from Git tracking while keeping it on your local system. |

