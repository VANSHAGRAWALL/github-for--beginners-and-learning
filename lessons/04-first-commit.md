# Lesson 4: Your First Commit

## What is a commit?
A commit is a saved snapshot of your project at one moment. Each commit has a message that says what changed.

## The three areas
1. **Working directory**: where you edit your files
2. **Staging area**: where you pick which changes go into the next commit
3. **Repository**: where committed snapshots are stored

Flow: edit → `git add` → `git commit`

## Steps
1. Create or edit a file, for example `hello.txt`
2. Check what changed:

git status

3. Add the file to the staging area:

git add hello.txt

(use `git add .` to add everything)

4. Save the snapshot:

git commit -m "add hello.txt"

## Writing good commit messages
- Keep it short and clear
- Say what you did: "add lesson 4", not "changes" or "stuff"

## Check yourself
- What does `git status` show before and after `git add`?
- Can you make a commit with a clear message?

## Next
Lesson 5: Pushing to GitHub