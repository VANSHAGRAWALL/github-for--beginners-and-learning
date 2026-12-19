# Lesson 13: Fork and Contribute

## What is a fork?
A fork is your own copy of someone else's repo, stored in your GitHub account. You can change it freely without affecting the original. This is how you contribute to projects you don't own.

## The open-source flow
fork → clone → branch → commit → push → pull request

## Steps

1. **Fork:** open the repo on GitHub and click **Fork** (top right), then **Create fork**.

2. **Clone your fork** (use your own username in the URL):

git clone https://github.com/your-username/repo-name.git
cd repo-name

3. **Create a branch:**

git switch -c add-my-name

4. **Make your change** and commit it:

git add .
git commit -m "add my name to contributors"

5. **Push to your fork:**

git push -u origin add-my-name

6. **Open a pull request:** on your fork's page, click **Compare & pull request**. The PR goes to the original repo. Write a clear title and description, then click **Create pull request**.

7. **Wait for review.** The owner may comment or ask for changes. Push more commits to the same branch and the PR updates automatically.

## Keep your fork up to date
Add the original repo as `upstream` (one time):

git remote add upstream https://github.com/original-owner/repo-name.git

Then, whenever you want the latest changes:

git switch main
git fetch upstream
git merge upstream/main
git push

## Before you contribute
- Read the project's `README.md` and `CONTRIBUTING.md`
- Look for issues labeled `good first issue`
- Keep your PR small and focused

## Practice here
Fork this repo, add your name to `contributors.md`, and open a pull request.

## Check yourself
- What is the difference between a fork and a clone?
- Where does your pull request go: your fork or the original repo?

## Next
Lesson 14: Issues and labels