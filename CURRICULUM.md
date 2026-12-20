# Curriculum (33 lessons × ~5 min)

Status: ✅ done · 🟡 in progress · ⬜ to do

## Module 1 · Basics
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 01 | `git init` | An empty folder gets a hidden `.git` "brain" | ✅ |
| 02 | `git config` | Global and repository settings stack; the closest one wins | ✅ |
| 03 | `git status` | Files light up red / orange / green by state | ✅ |
| 04 | `git add` & `git commit` | Files flow from working dir → staging → repo | ✅ |
| 04A | Signed commits (advanced) | A key stamps a seal on a commit; the seal is checked and marked Verified | ✅ |
| 05 | `git log` | A commit chain grows; HEAD moves along it | ✅ |
| 06 | `git diff` | Two file versions side by side, with lines highlighted | ✅ |
| 07 | `.gitignore` | Files bounce off a "filter" before reaching staging | ✅ |

## Module 2 · Branching
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 08 | `git branch` | A label is added to a commit (branches are just pointers) | ✅ |
| 09 | `git switch` / `checkout` | HEAD jumps between labels; the working dir changes | ✅ |
| 10 | `git merge` | Fast-forward slide vs. a new merge commit | ✅ |
| 11 | Merge conflicts | Two edits collide on the same line; resolve step by step | ✅ |
| 12 | `git rebase` | Commits are lifted and replayed onto a new base; when to merge instead. One-line rule: only rebase commits nobody else has | ✅ |
| 13 | `git rebase -i` | A to-do list of commits is squashed, reworded and reordered | ✅ |

## Module 3 · Undoing things
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 14 | `git restore` | A change is pulled back from staging / working dir | ✅ |
| 15 | `git reset` | soft / mixed / hard shown as 3 side-by-side lanes | ✅ |
| 16 | `git revert` | A new "opposite" commit is added | ✅ |
| 17 | `git stash` | Changes go into a drawer, then come back out | ✅ |
| 18 | `git reflog` | "Deleted" commits reappear from the log of HEAD moves | ✅ |

## Module 4 · Remotes
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 19 | `git clone` | The whole repo copies from the cloud to your laptop. Starts with local vs. remote repositories, and names hosts (GitHub, GitLab, Bitbucket, Azure DevOps) | ✅ |
| 20 | `git remote` | A named link `origin` connects the two | ✅ |
| 21 | `git push` | Commits travel up; origin/main moves | ✅ |
| 22 | `git fetch` vs `git pull` | Fetch = download only; pull = fetch + merge. Also why not to rebase pushed commits, and `git pull --rebase` | ✅ |
| 23 | Tracking branches | main vs. origin/main "ahead 2, behind 1" | ✅ |

## Module 5 · Power tools
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 24 | `git cherry-pick` | One commit is copied across branches | ⬜ |
| 25 | `git tag` | A fixed flag (v1.0) is pinned to a commit | ⬜ |
| 26 | `git bisect` | Binary search halves the commit range | ⬜ |
| 27 | `git blame` | Each line shows its author and commit | ⬜ |

## Module 6 · GitHub
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 28 | Fork & pull request | Your copy → PR → review → merge into the original | ⬜ |
| 29 | `gh auth` & `gh repo` | Terminal ↔ GitHub login and repo creation | ⬜ |
| 30 | `gh pr create` / `review` | A PR card moves through open → approved → merged | ⬜ |
| 31 | Issues & Projects | Cards move across a board | ⬜ |
| 32 | GitHub Actions | A push triggers a pipeline: build → test → deploy | ⬜ |
| 33 | GitHub Pages | A repo turns into a live website | ⬜ |
