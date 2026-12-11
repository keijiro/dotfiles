---
name: keijiro-git-workflow
description: Use when committing in a git worktree, or when merging all worktrees back into the main branch and cleaning them up.
allowed-tools:
  - Bash
---

# Keijiro's git workflow

## Committing in a worktree

Never commit on a detached HEAD. Create a local branch first:

```bash
git switch -c <name>
```

Keep the name short (e.g. `fog`, `fix-input`). It gets renamed if pushed.

## Merging all worktrees

From the main worktree, merge every other worktree's branch into main, then
remove those worktrees and branches:

```bash
git worktree list
git merge <branch>          # for each branch
git worktree remove <path>  # after all merges succeed
git branch -d <branch>
```

Stop and ask if a worktree has uncommitted changes or a conflict is unclear.
Do not use `--force` or `-D`. Do not push.
