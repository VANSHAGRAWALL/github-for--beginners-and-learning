# Exercise 2: Branches and Merging

Goal: work on a branch and merge it back.

## Tasks
1. In your practice repo, run git branch to see the current branch
2. Create and switch to a new branch: git switch -c add-notes
3. Create notes.txt, add some text, and commit it
4. Switch back with git switch main and check that notes.txt is missing
5. Merge the branch: git merge add-notes
6. Check that notes.txt now exists on main
7. Delete the branch with git branch -d add-notes

## Check yourself
- Why was notes.txt missing on main before the merge?
- Was this a fast-forward merge? How can you tell?

## Bonus
Make a second branch, commit on both it and main, merge, and run git log --oneline to see the merge commit.