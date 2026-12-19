# Lesson 18: Git and GitHub Cheat Sheet

A one-page summary of all the commands from this course.

## Setup
| Command | What it does |
|---------|--------------|
| `git --version` | Check Git is installed |
| `git config --global user.name "Name"` | Set your name |
| `git config --global user.email "you@example.com"` | Set your email |
| `git config --list` | Show your settings |

## Start a repo
| Command | What it does |
|---------|--------------|
| `git init` | Start a new repo in the current folder |
| `git clone <url>` | Copy a repo from GitHub |

## Daily workflow
| Command | What it does |
|---------|--------------|
| `git status` | See what changed |
| `git add <file>` | Stage one file |
| `git add .` | Stage everything |
| `git commit -m "message"` | Save a snapshot |
| `git push` | Send commits to GitHub |
| `git pull` | Get changes from GitHub |

## History
| Command | What it does |
|---------|--------------|
| `git log --oneline` | Short list of commits |
| `git diff` | Unstaged changes |
| `git diff --staged` | Staged changes |
| `git show <id>` | Details of one commit |

## Branches and merging
| Command | What it does |
|---------|--------------|
| `git branch` | List branches |
| `git switch <name>` | Move to a branch |
| `git switch -c <name>` | Create and move to a new branch |
| `git merge <name>` | Merge a branch into the current one |
| `git branch -d <name>` | Delete a branch |
| `git merge --abort` | Cancel a merge |

## Remotes
| Command | What it does |
|---------|--------------|
| `git remote -v` | Show linked remotes |
| `git remote add origin <url>` | Link a GitHub repo |
| `git push -u origin <branch>` | Push a new branch |
| `git fetch upstream` | Download changes from the original repo |

## Undo
| Command | What it does |
|---------|--------------|
| `git restore <file>` | Discard changes in a file |
| `git restore --staged <file>` | Unstage a file |
| `git commit --amend -m "new"` | Change the last commit message |
| `git revert <id>` | Undo a commit safely |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit and delete changes (dangerous) |
| `git stash` / `git stash pop` | Save work aside / bring it back |
| `git rm <file>` | Delete a file and stage the deletion |
| `git rm --cached <file>` | Stop tracking a file, keep it on disk |

## Pull request flow (open source)
1. Fork the repo on GitHub
2. `git clone` your fork
3. `git switch -c my-change`
4. Edit, `git add .`, `git commit -m "..."`
5. `git push -u origin my-change`
6. Open a pull request on GitHub

## PowerShell tips
| Command | What it does |
|---------|--------------|
| `pwd` | Show the current folder |
| `ls` | List files |
| `cd <folder>` | Go into a folder |
| `cd ..` | Go up one folder |
| `New-Item <name>` | Create a file |
| `Remove-Item <name> -Recurse -Force` | Delete a file or folder |

## Remember
- Never commit passwords, keys or `.env` files
- Commit small and often, with clear messages
- `git pull` before you start working
- Use `git status` whenever you are unsure