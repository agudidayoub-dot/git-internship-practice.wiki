# Git Workflow Notes

This wiki explains the Git workflow used in my internship practice project.

## Repository states

| Location | Purpose | Useful command |
| --- | --- | --- |
| Working tree | Files currently being edited | git diff |
| Staging area | Content selected for the next commit | git diff --cached |
| Repository | Recorded commit history | git log --oneline |

## Basic workflow

1. Edit a source file.
2. Inspect the difference.
3. Stage the intended change.
4. Inspect the staged difference.
5. Commit with a descriptive message.

```bash
git status
git diff
git add hello.c
git diff --cached
git commit -m "Describe the change"
```

## Practical checklist

- [x] Compile and run the C program
- [x] Record changes using commits
- [x] Clone and synchronize repositories
- [x] Create and merge a README pull request

## Project

[Open the practice repository](https://github.com/agudidayoub-dot/git-internship-practice)

## Important distinction

Unstaging a change preserves the working file.
Restoring a working file can discard its uncommitted changes.