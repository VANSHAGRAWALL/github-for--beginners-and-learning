# Lesson 7: .gitignore

## What is .gitignore?
A file that tells Git which files and folders to skip. Ignored files are never tracked, committed or pushed.

## Why use it?
- Keep secrets safe (passwords, API keys, `.env` files)
- Skip junk files (`.DS_Store`, `Thumbs.db`, logs)
- Skip big generated folders (`node_modules/`, `__pycache__/`)

## How to create it
Create a file named exactly `.gitignore` in the top folder of your repo. There is no name before the dot and no `.txt` at the end.

## Example

.env
*.log
node_modules/
__pycache__/
.DS_Store

## Rules
- One pattern per line
- `*.log` ignores every file ending in `.log`
- `folder/` ignores a whole folder
- Lines starting with `#` are comments

## Important
.gitignore only affects files Git is not tracking yet. If you already committed a file, ignoring it later won't remove it. Stop tracking it with:

git rm --cached filename

If a secret was already pushed, change or revoke it right away, because it stays in the history.

## Templates
GitHub has ready-made .gitignore templates for most languages: https://github.com/github/gitignore

## Check yourself
- Can you create a .gitignore with the name spelled correctly?
- Does `git status` stop showing an ignored file?

## Next
Lesson 8: Branches