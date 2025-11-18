# GIT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **git** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `git` — Description

Git is a distributed version control system used to track changes in source code, collaborate across teams, and maintain code history efficiently. Git supports branching, merging, remote synchronization, and staging workflows.

---

## 2) Global Flags Examples & Explanation

* `--version` : Show Git version

```bash
git --version
# Displays installed git version
```

* `--help` : Show help for any command

```bash
git --help
# Displays general git help
```

```bash
git commit --help
# Shows help for commit subcommand
```

* `-C <path>` : Run Git in specified directory

```bash
git -C /projects/myrepo status
# Executes git status inside /projects/myrepo
```

* `-c <name>=<value>` : Override config value

```bash
git -c user.name="Khadar" commit -m "Test commit"
# Temporarily overrides git config for this command
```

* `--exec-path` : Show or set path to Git executables

```bash
git --exec-path
# Prints Git exec path
```

* `--no-pager` : Disable pager for output

```bash
git --no-pager log
# Shows output without paging
```

---

## 3) Subcommands Examples & Explanation

### Repository Operations

* `git init`

```bash
git init
# Initializes a new empty Git repository
```

* `git clone`

```bash
git clone https://github.com/user/repo.git
# Clones a remote repository locally
```

* `git config`

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
# Sets global user identity
```

---

### Working Directory & Staging

* `git status`

```bash
git status
# Shows changes in working directory and staging area
```

* `git add`

```bash
git add file.txt
# Stages file for commit
```

```bash
git add .
# Stages all changes
```

* `git restore`

```bash
git restore file.txt
# Restores file to last committed version
```

* `git restore --staged`

```bash
git restore --staged file.txt
# Unstages a file
```

---

### Commit Operations

* `git commit`

```bash
git commit -m "Initial commit"
# Creates a commit with message
```

* `git commit -a -m`

```bash
git commit -a -m "Quick commit"
# Automatically stages tracked files and commits
```

---

### Branching & Merging

* `git branch`

```bash
git branch
# Lists branches
```

```bash
git branch feature/login
# Creates a new branch
```

* `git checkout`

```bash
git checkout feature/login
# Switch to branch feature/login
```

* `git switch` (recommended over checkout)

```bash
git switch feature/login
# Switches branch safely
```

* `git merge`

```bash
git merge feature/login
# Merges branch into current branch
```

* `git rebase`

```bash
git rebase main
# Re-applies commits on top of main branch
```

---

### Remote Repositories

* `git remote`

```bash
git remote -v
# Lists remote repositories
```

* `git remote add`

```bash
git remote add origin https://github.com/user/repo.git
# Adds remote named origin
```

* `git push`

```bash
git push origin main
# Pushes commits to remote branch
```

* `git pull`

```bash
git pull origin main
# Fetches and merges from remote
```

* `git fetch`

```bash
git fetch origin
# Downloads commits without merging
```

---

### Logs & History

* `git log`

```bash
git log --oneline
# Shows commit history in short format
```

* `git diff`

```bash
git diff
# Shows unstaged changes
```

* `git diff --staged`

```bash
git diff --staged
# Shows staged changes
```

* `git blame`

```bash
git blame file.txt
# Shows who changed each line last
```

---

### Tags

* `git tag`

```bash
git tag
# Lists tags
```

* `git tag -a`

```bash
git tag -a v1.0 -m "Version 1.0 release"
# Annotated tag
```

* `git push --tags`

```bash
git push --tags
# Push all tags to remote
```

---

### Stashing

* `git stash`

```bash
git stash
# Saves uncommitted changes temporarily
```

* `git stash pop`

```bash
git stash pop
# Restores last stash and removes it
```

---

### Cleaning

* `git clean`

```bash
git clean -fd
# Force remove untracked files and directories
```

---

### Advanced Operations

* `git cherry-pick`

```bash
git cherry-pick <commit_hash>
# Apply a specific commit from another branch
```

* `git revert`

```bash
git revert <commit_hash>
# Creates a commit that reverses the changes
```

* `git reset`

```bash
git reset --hard HEAD~1
# Discards last commit permanently
```

---

## Notes & Best Practices

* Commit frequently with meaningful messages.
* Use branches for feature isolation.
* Use `git pull --rebase` to avoid unnecessary merge commits.
* Never rebase public branches.
* Always check branch with `git status` before committing.
* Use tags for stable release versions.
* Use stashing to save temporary work.
* Avoid `git reset --hard` unless you understand consequences.

---

## Sources & Verification

Derived from `git --help`, `man git`, and official Git documentation on Ubuntu 22.04.
