# Git Visual Guide

Learn **Git and GitHub one command at a time**. Each lesson takes about 5 minutes and has an animation you can step through.

👉 **Live site:** `https://<your-username>.github.io/git-visual-guide/` (after you turn on GitHub Pages; see below)

## How each lesson is structured (5 minutes)

| Part | Time | What's in it |
|---|---|---|
| 1. The big idea | ~1 min | A plain-language explanation with an everyday analogy |
| 2. Watch it happen | ~2 min | A step-by-step animation with a live terminal beside it |
| 3. Try it yourself | ~1 min | Commands to copy and run, plus a cheat sheet |
| 4. Quick check | ~1 min | 3 multiple-choice questions |

## Project structure

```
git-visual-guide/
├── index.html                    # Home page: list of all lessons
├── lessons/
│   ├── 01-git-init.html
│   ├── 02-git-config.html
│   ├── 03-git-status.html
│   ├── 04-git-add-commit.html    # Sample lesson (use it as the template)
│   ├── 04a-signed-commits.html
│   ├── 05-git-log.html
│   ├── 06-git-diff.html
│   ├── 07-gitignore.html
│   ├── 08-git-branch.html
│   ├── 09-git-switch.html
│   ├── 10-git-merge.html
│   ├── 11-merge-conflicts.html
│   ├── 12-git-rebase.html
│   ├── 13-git-rebase-interactive.html
│   ├── 14-git-restore.html
│   ├── 15-git-reset.html
│   ├── 16-git-revert.html
│   ├── 17-git-stash.html
│   ├── 18-git-reflog.html
│   ├── 19-git-clone.html
│   ├── 20-git-remote.html
│   ├── 21-git-push.html
│   ├── 22-git-fetch-pull.html
│   ├── 23-tracking-branches.html
│   ├── 24-git-cherry-pick.html
│   ├── 25-git-tag.html
│   ├── 26-git-bisect.html
│   ├── 27-git-blame.html
│   ├── 28-fork-pull-request.html
│   ├── 29-gh-auth-repo.html
│   ├── 30-gh-pr.html
│   ├── 31-issues-projects.html
│   ├── 32-github-actions.html
│   └── 33-github-pages.html
├── CURRICULUM.md                 # Full lesson plan
└── .github/workflows/pages.yml   # Auto-deploy to GitHub Pages
```

Every lesson is **one self-contained HTML file** with no build step and no dependencies. Open it in a browser and it works.

## Adding a new lesson

1. Copy `lessons/04-git-add-commit.html` to `lessons/NN-command-name.html`.
2. Edit the 4 sections. For the animation, change the `steps` array: each step has a `cmd`, terminal `out`put, explanation `text`, and a `run()` function that moves files between the zones.
3. In `index.html`, add the file path as the 4th item of that lesson's entry.
4. Commit and push. The site updates automatically.

## Publish to GitHub

```bash
cd git-visual-guide
gh repo create git-visual-guide --public --source=. --push
# or, without the gh CLI: create an empty repo on github.com, then
git remote add origin https://github.com/<your-username>/git-visual-guide.git
git push -u origin main
```

Then on GitHub, go to **Settings → Pages → Source: GitHub Actions**. The workflow deploys the site on every push to `main`.

## License

Content: CC BY 4.0 · Code: MIT
