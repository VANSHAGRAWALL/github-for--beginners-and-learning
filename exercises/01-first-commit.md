# Exercise 1: First Commit

Goal: create a repo, make commits, and look at the history.

## Tasks
1. Make a new folder called `practice` and open it in PowerShell
2. Run git init
3. Create a file named hello.txt with the text: Hello Git
4. Run git status and note what it says
5. Stage the file with git add hello.txt, then run git status again
6. Commit it with the message "add hello.txt"
7. Edit hello.txt, add a second line, and commit again
8. Run git log --oneline and check that you see two commits

## Check yourself
- What changed in git status after git add?
- Why did you need two commits?

## Bonus
Create a .gitignore that ignores *.log, then create a test.log file and confirm git status does not show it.