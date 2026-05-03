# 🚀 Git & GitHub — Complete Setup & Command Guide

> A practical reference for setting up Git on a new machine, uploading projects to GitHub, cloning repos, and mastering everyday commands — written for CMD on Windows.

---

## 📋 Table of Contents

1. [First-Time Setup (New Computer)](#1-first-time-setup-new-computer)
2. [Upload a Project Folder to GitHub](#2-upload-a-project-folder-to-github)
3. [Clone (Copy) a Repo from GitHub](#3-clone-copy-a-repo-from-github)
4. [Everyday Workflow Commands](#4-everyday-workflow-commands)
5. [Branching & Merging](#5-branching--merging)
6. [Undoing Mistakes](#6-undoing-mistakes)
7. [Viewing History & Differences](#7-viewing-history--differences)
8. [Remote Repository Commands](#8-remote-repository-commands)
9. [Quick Cheat Sheet](#9-quick-cheat-sheet)
10. [Pro Tips & .gitignore Templates](#10-pro-tips--gitignore-templates)

---

## 1. First-Time Setup (New Computer)

> Do this **once** on every new machine. These settings are saved globally so you don't have to repeat them per project.

### Step 1 — Install Git
Download from [https://git-scm.com](https://git-scm.com) and install with default settings.

### Step 2 — Verify installation
```cmd
git --version
```
> ✅ If you see `git version 2.x.x`, Git is ready. If not, restart CMD after installing.

### Step 3 — Set your identity
Every commit you make will carry this name and email. Use the same email as your GitHub account.
```cmd
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

### Step 4 — Set default branch name to `main`
```cmd
git config --global init.defaultBranch main
```

### Step 5 — Verify your config
```cmd
git config --list
```
> Shows all your saved settings. Look for `user.name` and `user.email` to confirm they're correct.

### Step 6 — Authenticate with GitHub
When you push for the first time, a browser window will open asking you to sign in to GitHub. This sets up your credentials automatically. You can also set up a Personal Access Token (PAT) if you prefer — generate one at **GitHub → Settings → Developer Settings → Personal Access Tokens**.

---

## 2. Upload a Project Folder to GitHub

> Use this when you have a project folder on your PC and want to put it on GitHub for the first time.

### Step 1 — Create a new repository on GitHub
Go to [github.com](https://github.com) → click **New** → give it a name → **do NOT** add a README (leave it empty) → click **Create repository**.

### Step 2 — Open CMD and navigate to your project folder
```cmd
cd C:\Users\YourName\Projects\MyApp
```
> `cd` stands for **Change Directory**. Replace the path with your actual folder location.

### Step 3 — Initialise Git in the folder
```cmd
git init
```
> Creates a hidden `.git` folder inside your project. This is what makes it a Git repository. Run this only once per project.

### Step 4 — Stage all files for the first commit
```cmd
git add .
```
> The dot (`.`) means "add everything in this folder and all subfolders." Git now knows which files to include in the next save (commit).

### Step 5 — Create your first commit (save point)
```cmd
git commit -m "Initial commit"
```
> A commit is a permanent snapshot of your files. The `-m` flag lets you write a message describing what changed. Keep messages short and meaningful.

### Step 6 — Link your local folder to the GitHub repo
Copy the repository URL from GitHub (looks like `https://github.com/username/repo-name.git`) then run:
```cmd
git remote add origin https://github.com/username/repo-name.git
```
> `origin` is just a nickname for your GitHub URL. You only do this once per project.

### Step 7 — Set branch to `main` and push
```cmd
git branch -M main
git push -u origin main
```
> `-M` renames the branch to `main`. The `-u` flag links your local `main` to GitHub's `main` so future pushes only need `git push`.

### ✅ After the first push, uploading new changes is just:
```cmd
git add .
git commit -m "Describe what you changed"
git push
```

---

## 3. Clone (Copy) a Repo from GitHub

> Use this when you want to download an existing GitHub repository onto your machine — either your own or someone else's.

### Basic clone
```cmd
git clone https://github.com/username/repo-name.git
```
> Downloads the entire repo into a new folder named after the repo, in whatever directory CMD is currently in.

### Clone into a specific folder name
```cmd
git clone https://github.com/username/repo-name.git MyCustomFolderName
```
> Same as above but saves it into `MyCustomFolderName` instead.

### Clone a specific branch only
```cmd
git clone --branch develop https://github.com/username/repo-name.git
```
> Useful when the main version isn't what you need.

### After cloning — enter the folder
```cmd
cd repo-name
```
> You must `cd` into the cloned folder before running any other Git commands.

---

## 4. Everyday Workflow Commands

These are the commands you'll type almost every single session.

| Command | What it does |
|---|---|
| `git status` | Shows which files are **modified**, **staged** (ready to commit), or **untracked** (new files Git doesn't know about yet). Run this before anything else. |
| `git add .` | Stages **all** changed and new files in the current folder for the next commit. |
| `git add filename.dart` | Stages **one specific file** only — useful when you only want to commit part of your changes. |
| `git add src/` | Stages everything inside the `src/` folder. |
| `git commit -m "Your message"` | Creates a commit (save point) with all staged files. The message should describe what you changed, e.g. `"Fix crash on startup"`. |
| `git push` | Uploads your commits to GitHub. Works without extra flags after the first push with `-u`. |
| `git pull` | Downloads and merges the latest changes from GitHub into your local copy. Always pull before you start working. |
| `git pull origin main` | Explicitly pulls from the `main` branch of `origin` (GitHub). Use this if plain `git pull` doesn't work. |

---

## 5. Branching & Merging

> Branches let you work on a new feature or fix without touching your working main code.

| Command | What it does |
|---|---|
| `git branch` | Lists all local branches. The one with `*` is your current branch. |
| `git branch feature-login` | Creates a new branch called `feature-login`. You stay on the current branch. |
| `git checkout feature-login` | Switches to the `feature-login` branch. |
| `git checkout -b feature-login` | Creates **and** switches to `feature-login` in one step. |
| `git merge feature-login` | While on `main`, merges `feature-login` into `main`. |
| `git branch -d feature-login` | Deletes the branch after it's been merged (safe delete). |
| `git push origin feature-login` | Pushes a branch to GitHub so others can see or review it. |

### Typical branch workflow:
```cmd
git checkout -b feature-new-ui       ← create & switch to branch
git add .
git commit -m "Add new UI design"
git push origin feature-new-ui       ← push branch to GitHub
git checkout main                    ← switch back to main
git merge feature-new-ui             ← merge the work in
git push                             ← push merged main to GitHub
```

---

## 6. Undoing Mistakes

> Git makes it safe to experiment — you can always go back.

| Command | What it does |
|---|---|
| `git checkout -- filename.dart` | Discards **unsaved changes** to a specific file and restores it to the last commit. ⚠️ Cannot be undone. |
| `git restore filename.dart` | Modern version of the above (Git 2.23+). Same effect. |
| `git reset HEAD filename.dart` | **Unstages** a file (removes it from the next commit) without changing its contents. |
| `git reset --soft HEAD~1` | Undoes the **last commit** but keeps all your file changes staged. Useful if you made a typo in the commit message. |
| `git reset --hard HEAD~1` | Undoes the last commit **and** deletes the file changes permanently. ⚠️ Destructive — use with care. |
| `git revert abc1234` | Creates a **new commit** that undoes a specific old commit (safe for shared repos). Replace `abc1234` with the commit ID from `git log`. |
| `git stash` | Temporarily saves your uncommitted changes and clears your working directory. Useful when you need to switch branches urgently. |
| `git stash pop` | Restores the changes you stashed earlier. |

---

## 7. Viewing History & Differences

> Inspect what happened, when, and by whom.

| Command | What it does |
|---|---|
| `git log` | Shows the full commit history — author, date, message, and commit ID (hash). |
| `git log --oneline` | Compact one-line view of history. Great for a quick overview. |
| `git log --oneline --graph` | Visual branch tree in the terminal showing merges and branches. |
| `git log --author="Your Name"` | Filters history to only show your commits. |
| `git diff` | Shows exactly what **lines changed** in unstaged files compared to the last commit. |
| `git diff --staged` | Shows what's changed in **staged** files (what will go into the next commit). |
| `git show abc1234` | Shows all changes made in a specific commit. Replace `abc1234` with a commit hash. |

---

## 8. Remote Repository Commands

> Manage the connection between your local machine and GitHub.

| Command | What it does |
|---|---|
| `git remote -v` | Lists all linked remotes (usually just `origin`) and their URLs. Useful to verify you're connected to the right repo. |
| `git remote add origin <url>` | Links your local repo to a GitHub repo for the first time. |
| `git remote set-url origin <new-url>` | Changes the GitHub URL for `origin`. Useful if you renamed or moved the repo. |
| `git remote remove origin` | Removes the remote link entirely. |
| `git fetch origin` | Downloads changes from GitHub **without** merging them. Lets you inspect before you merge. |
| `git push origin main` | Pushes your local `main` to GitHub explicitly. |
| `git push --force` | ⚠️ Force-pushes — overwrites GitHub history. Only use on your own private branch, never on shared `main`. |

---

## 9. Quick Cheat Sheet

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  GIT CHEAT SHEET
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  SETUP (once per machine)
  git config --global user.name "Name"
  git config --global user.email "email"

  START A PROJECT
  git init                    ← new repo from folder
  git clone <url>             ← copy repo from GitHub

  DAILY WORKFLOW
  git status                  ← check what changed
  git add .                   ← stage everything
  git add <file>              ← stage one file
  git commit -m "message"     ← save a snapshot
  git push                    ← upload to GitHub
  git pull                    ← download from GitHub

  BRANCHES
  git branch                  ← list branches
  git checkout -b <name>      ← create + switch
  git checkout main           ← switch to main
  git merge <branch>          ← merge into current

  UNDO
  git restore <file>          ← discard file changes
  git reset --soft HEAD~1     ← undo last commit (keep changes)
  git stash                   ← save changes temporarily
  git stash pop               ← restore stashed changes

  HISTORY
  git log --oneline           ← compact history
  git diff                    ← see line changes
  git show <hash>             ← inspect a commit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 10. Pro Tips & .gitignore Templates

### What is `.gitignore`?
A file named `.gitignore` in your project root tells Git which files and folders to **completely ignore**. Build outputs, IDE settings, and compiled binaries should never be committed — they're large, machine-specific, and regenerated automatically.

Create the file:
```cmd
echo. > .gitignore
```
Then open it in Notepad and paste the relevant template below.

---

### Flutter / Dart `.gitignore`
```gitignore
# Flutter build outputs
build/
.dart_tool/
.flutter-plugins
.flutter-plugins-dependencies
.packages
*.iml

# IDE
.idea/
.vscode/
*.suo
*.user

# macOS
.DS_Store

# Generated files
*.g.dart
*.freezed.dart
```

---

### C++ / STM32 / Embedded `.gitignore`
```gitignore
# Build outputs
Debug/
Release/
*.o
*.obj
*.elf
*.hex
*.bin
*.map
*.lst

# Visual Studio
.vs/
*.sln.docstates
*.suo
*.user
*.userosscache
*.ncb
*.opendb
*.sdf
ipch/

# IAR / Keil / STM32CubeIDE
*.dep
*.uvgui.*
*.uvopt
*.uvoptx
*.bak
*.orig
```

---

### General Tips

- **Commit often, push daily.** Small commits with clear messages are far easier to debug than one massive commit at the end of the week.
- **Pull before you push.** Always run `git pull` before starting work to avoid conflicts.
- **Write meaningful commit messages.** `"Fix null pointer crash in sensor init"` is infinitely better than `"fixed stuff"`.
- **Never commit secrets.** API keys, passwords, or tokens should go in a `.env` file which is listed in `.gitignore`.
- **Use branches for features.** Keep `main` clean and always working. Do all experiments on a separate branch.

---

*Generated for developers working with CMD on Windows — compatible with Git 2.30+*
