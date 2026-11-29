# Curriculum (31 lessons × ~5 min)

Status: ✅ done · 🟡 in progress · ⬜ to do

## Module 1 · Basics
| # | Topic | Animation idea | Status |
|---|---|---|---|
| 01 | `git init` | An empty folder gets a hidden `.git` "brain" | ⬜ |
| 02 | `git status` | Files light up red / orange / green by state | ⬜ |
| 03 | `git add` & `git commit` | Files flow from working dir → staging → repo | ✅ |
| 04 | `git log` | A commit chain grows; HEAD moves along it | ⬜ |
| 05 | `git diff` | Two file versions side by side, with lines highlighted | ⬜ |
| 06 | `.gitignore` | Files bounce off a "filter" before reaching staging | ⬜ |

## Module 2 · Branching
| 07 | `git branch` | A label is added to a commit (branches are just pointers) | ⬜ |
| 08 | `git switch` / `checkout` | HEAD jumps between labels; the working dir changes | ⬜ |
| 09 | `git merge` | Fast-forward slide vs. a new merge commit | ⬜ |
| 10 | Merge conflicts | Two edits collide on the same line; resolve step by step | ⬜ |
| 11 | `git rebase` | Commits are lifted and replayed onto a new base | ⬜ |

## Module 3 · Undoing things
| 12 | `git restore` | A change is pulled back from staging / working dir | ⬜ |
| 13 | `git reset` | soft / mixed / hard shown as 3 side-by-side lanes | ⬜ |
| 14 | `git revert` | A new "opposite" commit is added | ⬜ |
| 15 | `git stash` | Changes go into a drawer, then come back out | ⬜ |
| 16 | `git reflog` | "Deleted" commits reappear from the log of HEAD moves | ⬜ |

## Module 4 · Remotes
| 17 | `git clone` | The whole repo copies from the cloud to your laptop | ⬜ |
| 18 | `git remote` | A named link `origin` connects the two | ⬜ |
| 19 | `git push` | Commits travel up; origin/main moves | ⬜ |
| 20 | `git fetch` vs `git pull` | Fetch = download only; pull = fetch + merge | ⬜ |
| 21 | Tracking branches | main vs. origin/main "ahead 2, behind 1" | ⬜ |

## Module 5 · Power tools
| 22 | `git cherry-pick` | One commit is copied across branches | ⬜ |
| 23 | `git tag` | A fixed flag (v1.0) is pinned to a commit | ⬜ |
| 24 | `git bisect` | Binary search halves the commit range | ⬜ |
| 25 | `git blame` | Each line shows its author and commit | ⬜ |

## Module 6 · GitHub
| 26 | Fork & pull request | Your copy → PR → review → merge into the original | ⬜ |
| 27 | `gh auth` & `gh repo` | Terminal ↔ GitHub login and repo creation | ⬜ |
| 28 | `gh pr create` / `review` | A PR card moves through open → approved → merged | ⬜ |
| 29 | Issues & Projects | Cards move across a board | ⬜ |
| 30 | GitHub Actions | A push triggers a pipeline: build → test → deploy | ⬜ |
| 31 | GitHub Pages | A repo turns into a live website | ⬜ |
