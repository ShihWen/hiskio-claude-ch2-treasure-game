---
description: Check prerequisites, push this project to GitHub, deploy it to GitHub Pages, and return the live URL
argument-hint: "[repo-name]"
disable-model-invocation: true
---

Deploy this project to GitHub Pages and give the user a working public URL.

Requested repository name (may be empty): $ARGUMENTS

The source code goes on the current branch (normally `main`). The built site goes on a separate `gh-pages` branch, which GitHub Pages serves.

The user may be a beginner: explain each problem in plain words and give the exact command that fixes it. Shell variables do not persist between commands, so substitute real values for the `<PLACEHOLDERS>` below.

## Step 1: Check prerequisites

Run all the checks, then show a short checklist of what is ready and what is missing.

| Check | Command | If it fails |
|---|---|---|
| Node and npm | `node -v && npm -v` | Ask the user to install Node.js from https://nodejs.org |
| Git | `git --version` | Ask the user to run `xcode-select --install` (macOS) |
| GitHub CLI | `gh --version` | Offer to run `brew install gh`. Without Homebrew, point to https://cli.github.com |
| GitHub login | `gh auth status` | See below |
| Dependencies | `node_modules` exists | Run `npm ci` |

**GitHub login:** this is interactive, so the user must do it. Ask them to run this in a separate terminal window, then tell you when it is done:

```bash
gh auth login --hostname github.com --git-protocol https --web
```

Never ask for a password or token in the chat. After login, run `gh auth setup-git` so that git can push.

Do not continue until every check passes.

## Step 2: Build

Build before publishing anything:

```bash
npm run build -- --base=./
```

`--base=./` is required: the site is served from `/<REPO>/`, so absolute asset paths would give a blank page. The output goes to `build/`, not `dist/`. If the build fails, stop and fix it with the user.

## Step 3: Prepare the local git repository

1. Run `git rev-parse --show-toplevel`. If there is no repository, run `git init -b main`. If the root is a parent folder, stop and ask the user, because pushing would include files outside this project.
2. Get the user's private GitHub commit address, so that their real email is not published:
   ```bash
   gh api user --jq '"\(.id)+\(.login)@users.noreply.github.com"'
   ```
   Set it for this repository only, with `git config user.email "<NOREPLY_EMAIL>"`. If `git config user.name` is empty, set it to their GitHub username, also for this repository only.
3. Confirm that `.gitignore` covers `node_modules/`, `build/`, `.env` and `.DS_Store`. Add any that are missing.
4. Run `git status --short` and check the files to be committed for secrets (API keys, tokens, `.env` files, private keys). If you find any, stop and tell the user.

## Step 4: Create or reuse the GitHub repository

If `origin` already exists, reuse it: show the user which repository it is and skip creation. If it is not a GitHub repository they can push to, stop and ask.

Otherwise:

1. Use the requested name. If it is empty, suggest a short lowercase name with hyphens, based on the project.
2. Check whether the name is taken with `gh repo view <OWNER>/<REPO>`. If it exists, ask whether to use it or choose another name. Never overwrite its contents.
3. **Ask the user to confirm** the name, and tell them that the repository and website will be public. GitHub Pages needs a public repository on the free plan.
4. After they confirm, commit (Step 5), then run:
   ```bash
   gh repo create <REPO> --public --source=. --remote=origin
   ```

## Step 5: Commit and push the source

1. If there are changes, tell the user what will be committed, then stage and commit them with a clear message.
2. Run `git push -u origin HEAD`. If it is rejected, explain why. Never force-push the source branch.

## Step 6: Publish the site

If a `gh-pages` branch already exists on `origin` and its latest commit message does not start with `Deploy site`, ask before replacing it.

Run this as a single command from the project root. It uses a temporary folder, so the project's own git history is not touched. The force-push is only for `gh-pages`, which holds generated files.

```bash
set -e
REMOTE="$(git remote get-url origin)"
NAME="$(git config user.name)"
EMAIL="$(git config user.email)"
SITE="$(mktemp -d)"
cp -R build/. "$SITE"
touch "$SITE/.nojekyll"
git -C "$SITE" init -q -b gh-pages
git -C "$SITE" add -A
git -C "$SITE" -c user.name="$NAME" -c user.email="$EMAIL" commit -q -m "Deploy site"
git -C "$SITE" push --force "$REMOTE" gh-pages
```

Then check whether Pages is enabled with `gh api repos/<OWNER>/<REPO>/pages`:

- **404:** enable it:
  ```bash
  gh api -X POST repos/<OWNER>/<REPO>/pages -f "source[branch]=gh-pages" -f "source[path]=/"
  ```
- **Enabled with a different source:** ask the user, then make the same call with `-X PUT`.
- **Already using `gh-pages`:** nothing to do.

## Step 7: Verify the live site

1. Get the address: `gh api repos/<OWNER>/<REPO>/pages --jq .html_url`
2. Find the current script name (`assets/index-*.js`) in `build/index.html`.
3. Check every 15 seconds, for up to 5 minutes, until the live page contains that script name. This proves that the new version is live, not an old one. Add `?v=<TIMESTAMP>` to the address to avoid cached copies.
4. Confirm that the script and CSS files also return HTTP 200.

If it is not live after 5 minutes, check `gh api repos/<OWNER>/<REPO>/pages/builds/latest` and report the actual status. Never say that the site is live unless this check passed.

## Step 8: Report

Finish with:

- **Live site:** the URL
- **Repository:** `https://github.com/<OWNER>/<REPO>`
- **To update it later:** run `/deploy_github_page` again
