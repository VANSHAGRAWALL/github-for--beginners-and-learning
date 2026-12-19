# Lesson 9: Merging

## What is merging?
Merging combines the changes from one branch into another. Usually you merge your feature branch into `main` when the work is finished.

## How to merge
1. Switch to the branch you want to merge **into**:

git switch main

2. Merge the other branch into it:

git merge my-feature

3. Delete the branch if you don't need it anymore:

git branch -d my-feature

## Two kinds of merge

**Fast-forward**
`main` has no new commits since you branched off. Git just moves `main` forward to your branch's latest commit. No extra merge commit is made.

**Normal merge (merge commit)**
Both branches have new commits. Git combines them and creates a new merge commit.

## Example flow
1. `git switch -c add-lesson-9`
2. Make a change and commit it
3. `git switch main`
4. `git merge add-lesson-9`
5. `git push`

## If something goes wrong
If both branches changed the same lines, Git stops with a **merge conflict**. We fix that in Lesson 10.

To cancel a merge that is in progress:

git merge --abort

## Check yourself
- Which branch must you be on before running `git merge`?
- What is the difference between a fast-forward and a normal merge?

## Next
Lesson 10: Merge conflicts