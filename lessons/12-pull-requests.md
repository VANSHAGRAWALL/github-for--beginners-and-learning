# Lesson 12: Pull Requests

## What is a pull request (PR)?
A pull request is a request to merge your branch into another branch (usually `main`). It lets others review your changes, comment, and approve before anything is merged.

## Why use PRs?
- Get feedback before changes reach `main`
- See exactly what changed
- Keep a record of why a change was made
- It is how open-source contributions work

## Steps to make a PR

1. Create a branch and make your changes:

git switch -c add-lesson-13
(edit files)
git add .
git commit -m "add lesson 13"

2. Push the branch to GitHub:

git push -u origin add-lesson-13

3. On GitHub, open your repo. A yellow banner appears: **Compare & pull request**. Click it.
4. Write a clear title and a short description of what you changed and why.
5. Click **Create pull request**.

## Reviewing and merging
1. Open the PR and click the **Files changed** tab to see the changes
2. Add comments on specific lines if something needs fixing
3. When it looks good, click **Merge pull request** → **Confirm merge**
4. Click **Delete branch** to clean up

## After merging
Update your laptop:

git switch main
git pull

## Good PR habits
- Keep each PR small and focused on one thing
- Write a clear title, e.g. "Add lesson 13"
- Explain what and why in the description

## Check yourself
- Can you create a branch, push it, and open a PR?
- Can you merge it on GitHub and then pull the result?

## Next
Lesson 13: Fork and contribute