Deploy this project to GitHub automatically by following these steps:

## Step 1: Check git status
Run `git status` to see the current state of the repository.

If git is not initialized (error like "not a git repository"), run:
```
git init
git branch -M main
```

## Step 2: Check for remote origin
Run `git remote -v` to check if a remote is configured.

If no remote is set, ask the user: "No GitHub remote found. Please provide your GitHub repository URL (e.g. https://github.com/username/repo.git):"
Then set it with: `git remote add origin <url-provided>`

If a remote already exists, confirm the URL with the user before proceeding.

## Step 3: Stage all changes
Run `git add .` to stage all changes.

Then run `git status` to show the user what will be committed.

## Step 4: Commit
Ask the user: "Enter a commit message (or press Enter to use 'Deploy: update project'):"

If the user provides a message, use it. Otherwise default to: `Deploy: update project`

Run: `git commit -m "<message>"`

If there is nothing to commit (clean working tree), skip this step and notify the user.

## Step 5: Push to GitHub
Run `git push -u origin main`

If the push fails due to diverged histories, ask the user before running any force push — do NOT force push without explicit confirmation.

If authentication fails, tell the user to set up a GitHub personal access token or SSH key.

## Step 6: GitHub Pages (optional)
If the project contains an `index.html` at the root and the user hasn't mentioned GitHub Pages before, ask: "Would you like to enable GitHub Pages for this project? (yes/no)"

If yes, instruct the user to:
1. Go to their GitHub repo → Settings → Pages
2. Set Source to "Deploy from a branch" → `main` → `/ (root)`
3. Save — the site will be live at `https://<username>.github.io/<repo>/`

## Step 7: Confirm success
After a successful push, print the remote URL and confirm the deployment is complete.
