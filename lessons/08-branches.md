# Lesson 8: Branches

## What is a branch?
A branch is a separate line of work in your repo. You can try changes on a branch without touching the main code. The default branch is called `main`.

## Why use branches?
- Try new ideas safely
- Work on different features at the same time
- Keep `main` clean and working
- Needed for pull requests (Lesson 12)

## Commands

See your branches (the current one has a *):

git branch

Create a new branch:

git branch my-feature

Switch to it:

git switch my-feature

Create and switch in one step:

git switch -c my-feature

Delete a branch you no longer need:

git branch -d my-feature

## Example flow
1. `git switch -c add-lesson-9`
2. Edit files, then `git add .` and `git commit -m "start lesson 9"`
3. `git switch main`: your new changes are not here yet
4. They join `main` after a merge (Lesson 9)

## Push a branch to GitHub

git push -u origin my-feature

## Check yourself
- Can you create a branch and switch to it?
- After switching back to `main`, do you see why your changes are missing?

## Next
Lesson 9: Merging