# Exercise 3: Merge Conflict

Goal: create a conflict and fix it.

## Tasks
1. On main, create colors.txt with one line: My favorite color is blue. Commit it.
2. Create a branch: git switch -c change-color
3. Change the line to: My favorite color is green. Commit it.
4. Switch back to main and change the same line to: My favorite color is red. Commit it.
5. Run git merge change-color and read the conflict message
6. Open colors.txt and find the markers (<<<<<<<, =======, >>>>>>>)
7. Decide on the final text, delete the marker lines, and save
8. Run git add colors.txt and git commit to finish the merge
9. Check with git log --oneline

## Check yourself
- Why did Git ask you to decide?
- What do the three marker lines mean?

## Bonus
Create another conflict, then cancel it with git merge --abort.