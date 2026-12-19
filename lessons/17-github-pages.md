# Lesson 17: GitHub Pages

## What is GitHub Pages?
GitHub Pages is a free service that turns a repo into a website. You push HTML (or Markdown) files, and GitHub hosts them online at a public link.

## What you need
- A public repo (free accounts)
- An `index.html` file in the top folder. This is the home page

## Steps

1. Create `index.html` in your repo with a simple page:

<!DOCTYPE html>
<html>
  <head>
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, GitHub Pages!</h1>
    <p>This site is hosted for free on GitHub.</p>
  </body>
</html>

2. Commit and push:

git add .
git commit -m "add index.html"
git push

3. On GitHub open your repo, then go to **Settings → Pages**
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**
5. Choose branch **main** and folder **/ (root)**, then click **Save**
6. Wait 1 to 2 minutes and refresh the Pages settings. A link appears:

https://your-username.github.io/repo-name/

## Update the site
Edit files, then commit and push. The site updates by itself after a minute or two.

## Special repo: your personal site
A repo named `your-username.github.io` is served at `https://your-username.github.io`. Use it for a portfolio.

## Tips
- Only put public content in a Pages site, since anyone can see it
- If you see a 404, check that the file is named `index.html` (lowercase) and that Pages is enabled
- Clear your browser cache if changes don't show

## Check yourself
- Can you open your site using the link?
- Does it change after you edit and push?

## Next
Lesson 18: Cheat sheet