
# Git Concepts — A Smooth, Visual Guide

Welcome — this guide walks you through essential Git concepts with clear explanations and accompanying images from the repository. Use the images to visualize each concept as you follow along.

---

## Table of contents
- [What is Git?](#what-is-git)
- [Centralized vs Distributed](#centralized-vs-distributed)
- [Initializing and Cloning a Repo](#initializing-and-cloning-a-repo)
- [Staging, Committing, and History](#staging-committing-and-history)
- [Branches, Checkout & Workflow](#branches-checkout--workflow)
- [Merging, Fast-Forward & Conflicts](#merging-fast-forward--conflicts)
- [Remote, Pull & Push](#remote-pull--push)
- [Tags and Cleanup](#tags-and-cleanup)
- [Ignoring files and Best Practices](#ignoring-files-and-best-practices)
- [Quick Command Summary](#quick-command-summary)
- [Assets (click to open)](#assets-click-to-open)

---

## What is Git?
Git is a distributed version control system that tracks changes to your files and enables collaboration.

![Git logo](assests/Git.png)

See: [assests/Git.png](assests/Git.png)

---

## Centralized vs Distributed

Centralized model (single server) vs Distributed model (each clone is a full repo).

![Centralized](assests/Centralized.png) ![Distributed](assests/Distributed.png)

- Centralized: [assests/Centralized.png](assests/Centralized.png)  
- Distributed: [assests/Distributed.png](assests/Distributed.png)

---

## Initializing and Cloning a Repo

- Initialize a new repo:
  - `git init` — creates a .git directory and starts tracking.
  - Visuals: [assests/gitinit.png](assests/gitinit.png), [assests/gitinitilaze.png](assests/gitinitilaze.png), [assests/gitinitshortcut.png](assests/gitinitshortcut.png)

![gitinit](assests/gitinit.png) ![gitinitilaze](assests/gitinitilaze.png)

- Clone an existing repo:
  - `git clone <url>`
  - Visual: [assests/gitclone.png](assests/gitclone.png)

![gitclone](assests/gitclone.png)

---

## Staging, Committing, and History

- Staging: `git add <file>` moves changes to the index (staged).
  - Visual: [assests/gitadd.png](assests/gitadd.png), [assests/gitstaged.png](assests/gitstaged.png)
- Commit: `git commit -m "message"` records staged changes.
  - Visual: [assests/gitcommit.png](assests/gitcommit.png)
- View history: `git log`, graphical logs show branches and commits.
  - Visuals: [assests/gitlog.png](assests/gitlog.png), [assests/gitlogonlineandgraph.png](assests/gitlogonlineandgraph.png)

![gitadd](assests/gitadd.png) ![gitcommit](assests/gitcommit.png)

---

## Branches, Checkout & Workflow

- Branches let you develop features in isolation.
  - Create branch: `git branch <name>` / `git checkout -b <name>`
  - Switch branch: `git checkout <branch>` or `git switch <branch>`
  - Visuals: [assests/gitbranchconsepts.png](assests/gitbranchconsepts.png), [assests/gotobranch.png](assests/gotobranch.png), [assests/createandgotobranch.png](assests/createandgotobranch.png)

![branch concepts](assests/gitbranchconsepts.png)

- Stages vs Working Directory vs HEAD:
  - Visual: [assests/Gitstages.png](assests/Gitstages.png), [assests/gitstaged.png](assests/gitstaged.png)

---

## Merging, Fast-Forward & Conflicts

- Merge branches: `git merge <branch>`
  - Fast-forward merge: when history is linear; a simple pointer move.
    - Visuals: [assests/Fast-Forward.png](assests/Fast-Forward.png), [assests/fastforwardmerge.png](assests/fastforwardmerge.png)
  - Merge conflicts: when changes overlap and Git can't reconcile automatically.
    - Visual: [assests/ConFlict.png](assests/ConFlict.png)

![fast-forward](assests/Fast-Forward.png) ![conflict](assests/ConFlict.png)

---

## Remote, Pull & Push

- Configure remote: `git remote add origin <url>`
  - Visual: [assests/gitremote.png](assests/gitremote.png)
- Push commits: `git push origin <branch>`
  - Visual: [assests/gitpush.png](assests/gitpush.png)
- Pull changes: `git pull` (fetch + merge)
  - Visual: [assests/gitpull.png](assests/gitpull.png)

![gitremote](assests/gitremote.png)

---

## Tags and Cleanup

- Create a tag: `git tag v1.0` and push with `git push origin --tags`
  - Visual: [assests/createTag.png](assests/createTag.png)
- Delete tags or branches:
  - Delete branch locally: `git branch -d <branch>` / force: `-D`
    - Visual: [assests/deletebranch.png](assests/deletebranch.png)
  - Delete tag: `git tag -d <tag>` and `git push origin :refs/tags/<tag>`
    - Visual: [assests/deleteTags.png](assests/deleteTags.png)

---

## Ignoring files and Best Practices

- Use `.gitignore` to exclude build artifacts and secrets.
  - Visual: [assests/gitignore.png](assests/gitignore.png)

Best practices:
- Commit small, focused changes.
- Write clear commit messages (subject + optional body).
- Pull before pushing to minimize conflicts.
- Use branches for features and code reviews.

![gitignore](assests/gitignore.png)

---

## Quick Command Summary

- Start: `git init`, `git clone <url>`
- Save changes: `git add .`, `git commit -m "msg"`
- Branching: `git branch`, `git checkout -b feature`
- Sync: `git push`, `git pull`
- Inspect: `git status`, `git log`
- Tags: `git tag`, `git push --tags`

---