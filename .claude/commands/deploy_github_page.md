Deploy this Vite + React project to GitHub Pages. Follow every step in order and stop immediately if any step fails, showing the error to the user.

## Step 1 — Verify prerequisites

Run these checks:
- `git --version` — confirm git is installed
- `gh auth status` — confirm GitHub CLI is authenticated; if not, tell the user to run `gh auth login` first and stop

## Step 2 — Get GitHub username

Run `gh api user --jq .login` and store the result as GITHUB_USER.

## Step 3 — Choose a repo name

Use the repo name `claude-code-treasure-game`. Store as REPO_NAME.

## Step 4 — Initialize git (if needed)

Check if `.git` exists in the project root. If not:
```
git init
git branch -M main
```

## Step 5 — Create .gitignore (if missing)

If `.gitignore` does not exist, create one with at minimum:
```
node_modules/
build/
dist/
.env
```

## Step 6 — Create GitHub repo (if it doesn't exist yet)

Run:
```
gh repo view $GITHUB_USER/$REPO_NAME 2>/dev/null || gh repo create $REPO_NAME --public --source=. --remote=origin
```

If the repo already exists but no remote is set, add it:
```
git remote get-url origin 2>/dev/null || git remote add origin https://github.com/$GITHUB_USER/$REPO_NAME.git
```

## Step 7 — Set Vite base path for GitHub Pages

Open `vite.config.ts`. The `base` option must equal `"/$REPO_NAME/"` (e.g. `"/claude-code-treasure-game/"`). 

- If a `base` field already exists inside `defineConfig({...})`, update it to the correct value.
- If it does not exist, add `base: "/claude-code-treasure-game/",` as the first property inside `defineConfig({...})`.

## Step 8 — Install gh-pages (if not in package.json)

Check `package.json` devDependencies. If `gh-pages` is not listed, run:
```
npm install --save-dev gh-pages
```

## Step 9 — Add deploy scripts to package.json

Open `package.json`. In the `"scripts"` object add or update:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

## Step 10 — Commit all changes to main

```
git add .
git commit -m "Configure Vite base path and gh-pages deploy"
git push -u origin main
```

If there is nothing to commit (clean tree), skip the commit but still push.

## Step 11 — Deploy to GitHub Pages

```
npm run deploy
```

This runs the build then pushes the `build/` folder to the `gh-pages` branch.

## Step 12 — Enable GitHub Pages (if first deploy)

Run:
```
gh api repos/$GITHUB_USER/$REPO_NAME/pages \
  --method POST \
  -f source='{"branch":"gh-pages","path":"/"}' \
  2>/dev/null || true
```

(The call is harmless if Pages is already enabled.)

## Step 13 — Report the live URL

Print the URL to the user:
```
https://$GITHUB_USER.github.io/$REPO_NAME/
```

Tell the user that GitHub Pages can take 1–2 minutes to go live after the first deploy, and to refresh if they see a 404 right away.
