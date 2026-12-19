# Lesson 10: Merge Conflicts

## What is a merge conflict?
A conflict happens when two branches change the same lines of the same file, and Git can't decide which version to keep. Git stops the merge and asks you to choose.

## Make a conflict on purpose
1. Create a file on `main` and commit it:

echo "Hello" > test.txt
git add .
git commit -m "add test.txt"

2. Create a branch and change the line:

git switch -c branch-a
echo "Hello from A" > test.txt
git add .
git commit -m "change from A"

3. Go back to `main` and change the same line:

git switch main
echo "Hello from main" > test.txt
git add .
git commit -m "change from main"

4. Merge the branch:

git merge branch-a

Git says: CONFLICT (content): Merge conflict in test.txt

## What a conflict looks like
Open the file. Git adds markers:

<<<<<<< HEAD
Hello from main
=======
Hello from A
>>>>>>> branch-a

- Between `<<<<<<< HEAD` and `=======` is your current branch
- Between `=======` and `>>>>>>> branch-a` is the incoming branch

## How to fix it
1. Open the file and decide what the final text should be: keep one, or combine both
2. Delete the three marker lines (`<<<<<<<`, `=======`, `>>>>>>>`)
3. Save the file
4. Finish the merge:

git add test.txt
git commit -m "resolve merge conflict"

## Cancel instead
git merge --abort

## Tips
- Run `git status` to see which files have conflicts
- VS Code shows buttons like "Accept Current" and "Accept Incoming"
- Pull often, and keep branches short, to have fewer conflicts

## Check yourself
- Why did the conflict happen?
- What do the markers mean?
- Can you resolve one and finish the merge?

## Next
Lesson 11: Undoing mistakes