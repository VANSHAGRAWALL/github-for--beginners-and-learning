# Lesson 6: Viewing History

## Why look at history?
Every commit is saved, so you can see what changed, when, and why.

## git log
Shows all commits, newest first.

git log

A shorter, one-line view:

git log --oneline

To exit the log view, press `q`.

## git diff
Shows changes you haven't staged yet.

git diff

Shows changes that are staged (after `git add`):

git diff --staged

## git show
Shows the details of one commit.

git show <commit-id>

The commit id is the short code at the start of each line in `git log --oneline`.

## git status
Shows which files are changed, staged, or untracked.

git status

## Good commit messages
- Short and clear, about 50 characters
- Start with a verb: "add", "fix", "remove", "update"
- Good: "add lesson 6"
- Bad: "changes", "asdf", "final final"

## Check yourself
- Can you see your last 5 commits with `git log --oneline`?
- Can you see what you changed using `git diff`?
- Can you open one commit with `git show`?

## Next
Lesson 7: .gitignore