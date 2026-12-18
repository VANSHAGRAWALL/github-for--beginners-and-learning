# Lesson 3: Your First Repository

## What is a repository?
A repository (repo) is a project folder that Git tracks. It stores your files and their full history.

## Way 1: Start on your computer (git init)
mkdir my-project
cd my-project
git init

This creates a hidden `.git` folder. That's where Git stores the history.

## Way 2: Start on GitHub, then clone
1. On GitHub click **+** → **New repository**
2. Give it a name and click **Create repository**
3. Copy the repo URL
4. Run:

git clone https://github.com/username/repo-name.git

This downloads the repo to your computer.

## init vs clone
- `git init` starts a new repo from scratch.
- `git clone` copies an existing repo from GitHub.

## Check yourself
- Can you create a repo with `git init`?
- Can you clone a repo from GitHub?
- Do you see a `.git` folder? (use `ls -Force` in PowerShell)

## Next
Lesson 4: Your first commit