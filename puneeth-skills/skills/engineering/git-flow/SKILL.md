---
name: git-flow
description: Handle the full Git workflow — resolve conflicts, create feature branches, commit with auto-generated messages, push, open a PR to master, and confirm before deleting the branch. Use when the user wants to commit, push, create a branch, open a PR, or says "save my changes to GitHub".
---

# Git Flow

Tell me what you built or changed — one sentence is enough. I'll handle the rest.

## Full workflow

### 1. Sync master first
Before creating any branch, make sure master is clean and up to date:
```
git checkout master
git pull origin master
```
If there are conflicts, resolve them here before branching. Never start a feature branch on a stale master.

### 2. Create a feature branch
I'll auto-generate the branch name from what you're building:
- New feature → `feat/short-description`
- Bug fix → `fix/short-description`
- Docs → `docs/short-description`

I'll show you the name before creating it — you confirm or rename.

### 3. Stage & commit
I'll run `git status`, stage relevant files (never blindly `git add .`), and generate a conventional commit message:
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation
- `refactor:` code change, no behavior change
- `chore:` setup, config, dependencies

```
type: short description (max 72 chars)

Optional: one line explaining why, not what
```

I'll show the staged files and message before committing — you confirm first.

### 4. Push to feature branch
```
git push origin feat/your-branch-name
```

### 5. Open a PR to master
PR description will include:
- **What you built** — one paragraph
- **Why** — the reason or problem it solves
- **How to test it** — steps to verify it works

### 6. After merge — cleanup
Once the PR is merged, I'll ask for confirmation before deleting the feature branch:
> "PR is merged. Delete `feat/your-branch-name` locally and remotely?"

You confirm, then I clean up.

## Rules

- Never force push unless you explicitly ask
- Never commit `.env` files or secrets
- Never skip pre-commit hooks
- Always confirm staged files and commit message before committing
- Always confirm before deleting a branch
