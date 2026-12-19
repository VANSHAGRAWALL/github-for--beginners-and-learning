# Lesson 11: Undoing Mistakes

Which command to use depends on how far the change has gone.

## 1. Discard changes in a file (not committed yet)

git restore filename

Warning: this permanently throws away your unsaved changes in that file.

## 2. Unstage a file (after `git add`, before commit)

git restore --staged filename

The file stays changed, but it is no longer in the next commit.

## 3. Fix the last commit message (not pushed)

git commit --amend -m "new message"

## 4. Undo a commit safely: revert
Creates a new commit that cancels an old one. History is kept, so it is safe even after pushing.

git revert <commit-id>

## 5. Move back: reset
Moves your branch back to an earlier commit.

git reset --soft HEAD~1

Undo the last commit, keep changes staged.

git reset --mixed HEAD~1

Undo the last commit, keep changes but unstaged (default).

git reset --hard HEAD~1

Undo the last commit and delete the changes. Dangerous.

Avoid `reset` on commits you already pushed. Use `revert` instead.

## 6. Save work for later: stash
Put your unfinished changes aside, then bring them back.

git stash
git stash list
git stash pop

## Quick guide
- Changed a file by mistake → `git restore`
- Staged by mistake → `git restore --staged`
- Wrong commit message → `git commit --amend`
- Bad commit already pushed → `git revert`
- Bad local commit, not pushed → `git reset`
- Need to switch tasks → `git stash`

## Check yourself
- What is the difference between `revert` and `reset`?
- Why is `reset --hard` risky?

## Next
Lesson 12: Pull requests