# Lesson 5: Pushing to GitHub

## What is a remote?
A remote is a copy of your repo stored online (on GitHub). By default it is called `origin`.

## Connect a local repo to GitHub
If you started with `git init`, link it to a GitHub repo:

git remote add origin https://github.com/username/repo-name.git

Check it worked:

git remote -v

(If you used `git clone`, this is already done for you.)

## Push: send your commits to GitHub
git push

The first time on a new branch, use:

git push -u origin main

After that, plain `git push` is enough.

## Pull: get changes from GitHub
git pull

Use it when the repo changed on GitHub (or on another computer) and you want those changes locally.

## Daily workflow
1. `git pull`: get the latest
2. Edit your files
3. `git add .`
4. `git commit -m "message"`
5. `git push`

## Common problem
If `git push` is rejected, GitHub has changes you don't have. Run `git pull` first, then push again.

## Check yourself
- Does `git remote -v` show your GitHub URL?
- Can you push a commit and see it on GitHub?
- Can you explain push vs pull?

## Next
Lesson 6: Viewing history