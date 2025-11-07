# Git (Short Notes)

## What is Git?
Git is a **Distributed Version Control System (DVCS)**.  
It tracks changes in source code and helps teams collaborate safely.  
Every developer has a full copy of the project history.

Git works **offline**, fast, and keeps a complete record of changes.

---

## What is SCM?
SCM (Source Code Management) manages changes to source code over time.

### Types of SCM
- **Local SCM**: Code stored on one machine (e.g., RCS)
- **Remote SCM**: Central server model (e.g., SVN)
- **Distributed SCM**: Full copy for every user (Git)

Git is distributed, so each clone is a backup.

---

## Git vs GitHub
- **Git**: Tool for version control (runs locally)
- **GitHub**: Remote platform to host Git repositories and collaborate

---

## Installing Git

### On Linux
```bash
apt update
apt install git
# or
yum update
yum install git
```

Verify:

```bash
git --version
```

---

## Configuring Git

Set your identity for commits.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --global core.editor "vim"
```

Check config:

```bash
git config --list
```

---

## SSH Setup (for GitHub)

Used for secure authentication without passwords.

```bash
ssh-keygen -t rsa -b 4096 -C "email"
```

Add the public key to GitHub → Settings → SSH keys.

---

## Creating a Repository

### Local Repo

```bash
mkdir demo
cd demo
git init
```

This creates a hidden `.git` directory.

---

## The Four Areas of Git

1. **Working Tree**  
   Files you edit locally.

2. **Staging Area (Index)**  
   Files prepared for commit.

3. **Local Repository**  
   Commits stored inside `.git`.

4. **Remote Repository**  
   Hosted copy on GitHub (origin).

---

## Basic Workflow

Working Tree → `git add` → Staging Area → `git commit` → Local Repo → `git push` → Remote Repo

---

## Tracking Files

```bash
git status
git add file.txt
git commit -m "message"
```

- `git status` shows file state
- `git add` moves files to staging
- `git commit` saves a snapshot

---

## Connecting to GitHub

```bash
git remote add origin git@github.com:user/repo.git
git push origin main
```

Internet is only required for push/pull.

---

## Viewing Changes

- `git diff` → unstaged changes
- `git diff --staged` → staged changes
- `git status` → overall state

---

## Logs & History

- `git log` → commit history
- `git log --oneline` → short history
- `git show <commit>` → commit details
- `git blame file.txt` → who changed what

---

## Cloning a Repository

```bash
git clone <repo-url>
```

Creates a full local copy with history.

---

## Help Commands

- `man git` → detailed manual
- `git add -h` → short help

---

## Staging & Committing

- `git add file.txt` → stage file
- `git add .` → stage all
- `git restore --staged file.txt` → unstage
- `git commit --amend` → edit last commit

---

## Branching Basics

- `git branch` → list branches
- `git branch feature/x` → create branch
- `git switch feature/x` → switch branch
- `git switch -c feature/y` → create + switch
- `git merge feature/x` → merge branch

---

## Remote Operations

- `git fetch` → download changes
- `git pull` → fetch + merge
- `git push` → upload commits
- `git push -u origin branch` → set upstream

---

## Tags

Used for releases.

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "release"
git push --tags
```

---

## Stashing

Temporarily save uncommitted work.

```bash
git stash
git stash list
git stash apply
git stash pop
```

---

## Undoing Changes (Careful)

- `git revert <commit>` → safe undo
- `git reset --soft HEAD~1`
- `git reset --hard HEAD~1` (destructive)
- `git reflog` → recover lost commits

---

## .gitignore

Used to ignore files.

```
node_modules/
*.log
```

Check ignored files:

```bash
git status --ignored
```

---

## Key Takeaways

- Git tracks history and enables collaboration
- Commits are snapshots
- Git works offline; GitHub is for sharing
- Staging area controls what gets committed
- Branches enable safe parallel work

## Connecting to GitHub

```bash
git remote add origin git@github.com:user/repo.git
git push origin main
```

Internet is only required for push/pull.
### Viewing Changes
-git diff → unstaged changes
-git diff --staged → staged changes
-git status → overall state

Logs & History
-git log → commit history
-git log --oneline → short history
-git show <commit> → commit details
-git blame file.txt → who changed what

### Cloning a Repository
```bash
git clone <repo-url>
```

Creates a full local copy with history.

### Help Commands
-man git → detailed manual
-git add -h → short help

### Staging & Committing
-git add file.txt → stage file
-git add . → stage all
-git restore --staged file.txt → unstage
-git commit --amend → edit last commit

### Branching Basics
-git branch → list branches
-git branch feature/x → create branch
-git switch feature/x → switch branch
-git switch -c feature/y → create + switch
-git merge feature/x → merge branch

Remote Operations

- `git fetch` → download changes
- `git pull` → fetch + merge
- `git push` → upload commits
- `git push -u origin branch` → set upstream

---

## Tags

Used for releases.

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "release"
git push --tags
```

---

## Stashing

Temporarily save uncommitted work.

```bash
git stash
git stash list
git stash apply
git stash pop
```

---

## Undoing Changes (Careful)

- `git revert <commit>` → safe undo
- `git reset --soft HEAD~1`
- `git reset --hard HEAD~1` (destructive)
- `git reflog` → recover lost commits

---

## .gitignore

Used to ignore files.

```
node_modules/
*.log
```

Check ignored files:

```bash
git status --ignored
```

---

## Key Takeaways

- Git tracks history and enables collaboration
- Commits are snapshots
- Git works offline; GitHub is for sharing
- Staging area controls what gets committed
- Branches enable safe parallel work