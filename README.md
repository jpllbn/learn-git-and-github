# learn-git-and-github

## Git & GitHub Roadmap

---

## Stage 1 — How Git Actually Works

Before commands, understand the model. Git is a content-addressable storage system that tracks snapshots, not diffs. Every commit is a snapshot of the entire working tree at a point in time. If you skip this and go straight to memorizing commands, you'll be confused every time something unexpected happens.

**The three areas every Git operation moves files between:**

- **Working directory** — files on disk, possibly modified
- **Staging area (index)** — what will go into the next commit
- **Repository (.git)** — the permanent record of commits

Get that mental model solid. Everything else is operations on those three areas.

---

## Stage 2 — Core Git (Local Only)

Start here. No GitHub yet. Just you and a local repo.

### Setup

- [ ] Install Git, configure `user.name` and `user.email`
- [ ] Understand `~/.gitconfig` — global vs. local config
- [ ] `git init` — what `.git/` actually contains

### The Basics

- [ ] `git status` — read it carefully every time
- [ ] `git add` — staging specific files vs. `git add .`
- [ ] `git commit -m` — write messages that say *why*, not *what*
- [ ] `git log` — `--oneline`, `--graph`, `--all`
- [ ] `git diff` — working directory vs. staged vs. committed

### Undoing Things

- [ ] `git restore` — discard working directory changes
- [ ] `git restore --staged` — unstage without losing changes
- [ ] `git commit --amend` — fix the last commit (before pushing)
- [ ] `git revert` — undo a commit by creating a new one (safe)
- [ ] `git reset` — `--soft`, `--mixed`, `--hard` and when each is appropriate
- [ ] Understand that `reset --hard` loses work permanently

### Branching

- [ ] `git branch` — create, list, delete
- [ ] `git switch` — move between branches (prefer over `git checkout`)
- [ ] `git merge` — fast-forward vs. three-way merge
- [ ] Merge conflicts — reading them, resolving them, completing the merge
- [ ] `git stash` — saving work without committing

### Checkpoint ✓

> Create a local project, make 10 meaningful commits across two branches, merge them, resolve a conflict intentionally, and undo a mistake using `reset`. Do all of this without touching GitHub.

---

## Stage 3 — Rewriting History

Used properly, these are professional tools. Used carelessly, they cause real damage.

- [ ] `git rebase` — moving commits onto a new base; the difference from merge
- [ ] Interactive rebase — `git rebase -i`
  - [ ] `pick`, `squash`, `fixup`, `reword`, `drop`, `edit`
  - [ ] Cleaning up a messy branch before a PR
- [ ] `git cherry-pick` — applying a specific commit to another branch
- [ ] `git bisect` — binary search through commits to find where a bug was introduced
- [ ] The golden rule: **never rewrite history that's already been pushed and shared**

---

## Stage 4 — GitHub (Remote Collaboration)

Now add the remote layer.

### Remotes

- [ ] `git remote add origin` — what a remote actually is
- [ ] `git push`, `git pull`, `git fetch` — and the difference between pull and fetch
- [ ] `git push -u origin main` — setting upstream tracking
- [ ] `origin/main` vs. `main` — understanding remote-tracking branches

### GitHub Workflow

- [ ] Forking vs. cloning — when each applies
- [ ] Pull Requests — opening, reviewing, requesting changes, merging
- [ ] PR merge strategies — merge commit, squash, rebase — and when each makes sense
- [ ] Code review — leaving useful comments, not just approval clicks
- [ ] Issues — linking PRs to issues (`closes #42`)
- [ ] Draft PRs — signaling work in progress

### Branch Strategies

- [ ] GitHub Flow — one main branch, feature branches, PRs
- [ ] Git Flow — `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` — and when it's worth the overhead
- [ ] Trunk-based development — short-lived branches, frequent integration

### Checkpoint ✓

> Fork an open-source repo, make a real improvement (even a docs fix), and open a proper PR. Read the contributor guidelines first. Get it reviewed.

---

## Stage 5 — GitHub Features Worth Knowing

### GitHub Actions (CI/CD)

- [ ] What a workflow file is — `.github/workflows/`
- [ ] Triggers — `push`, `pull_request`, `schedule`
- [ ] Jobs and steps
- [ ] Running tests automatically on every PR
- [ ] Deploying on merge to main
- [ ] Secrets management — never hardcode credentials

### Repository Management

- [ ] Branch protection rules — require PR reviews, passing CI before merge
- [ ] `CODEOWNERS` — auto-assigning reviewers
- [ ] `.gitignore` — what belongs and what doesn't; `gitignore.io`
- [ ] `README.md` — what a good one contains
- [ ] `CONTRIBUTING.md` — setting expectations for contributors
- [ ] Releases and tags — `git tag`, semantic versioning (`v1.2.3`)

### GitHub CLI

- [ ] `gh pr create`, `gh pr checkout`, `gh pr merge`
- [ ] `gh issue create`, `gh issue list`
- [ ] Faster than the browser for most PR workflow tasks

---

## Stage 6 — Team Practices

The technical commands are the easy part. Working well with other people on a shared codebase is the actual skill.

- [ ] Writing commit messages that will make sense in six months — subject line under 50 chars, body explains *why*
- [ ] Keeping PRs small — a PR that changes 20 lines gets reviewed; one that changes 2000 lines gets rubber-stamped
- [ ] Rebasing your branch before opening a PR — clean history, no unnecessary merge commits
- [ ] Resolving conflicts without destroying someone else's work
- [ ] `git blame` — understanding who changed what and when (not for blame, for context)
- [ ] `git log --follow` — tracing a file's history through renames

---

## What to Actually Build

Reading about Git does almost nothing. You learn it by doing.

- [ ] **Solo practice** — Take any project you're already building and use Git properly from day one. Every logical change gets a commit. Branches for every feature. Squash before merging.
- [ ] **Collaborative practice** — Find an open-source project accepting beginner contributions. Even documentation improvements count. The experience of navigating someone else's Git history, following their contribution process, and getting a PR merged is irreplaceable.
- [ ] **Simulate a team** — Create two GitHub accounts, make two local clones, and practice the full PR review cycle with yourself. Sounds silly. Works well.

---

## Reference: Commands You'll Use Daily

```bash
git status
git add -p                # stage hunks interactively, not whole files
git commit -m ""
git switch -c feature/x   # create and switch in one step
git push -u origin HEAD   # push current branch, set upstream
git fetch --prune         # fetch + clean up deleted remote branches
git log --oneline --graph --all
git rebase -i HEAD~3      # interactive rebase on last 3 commits
git stash pop
git diff main...HEAD      # what changed on this branch vs. main
```

---

## Books & Resources (Sequenced)

| When | Resource |
|------|----------|
| Stage 1–2 | *Pro Git* (Scott Chacon) — free at git-scm.com; chapters 1–3 |
| Stage 3 | *Pro Git* chapters 7–8 |
| Stage 4–5 | GitHub's own docs — thorough and kept current |
| Stage 6 | *A successful Git branching model* (nvie.com) — the original Git Flow post |

---

*The measure of knowing Git isn't reciting commands. It's staying calm when something goes wrong — because you understand what the repository actually contains and how to get it back to a known good state.*
