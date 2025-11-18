# DNF — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **dnf** command on **Fedora/RHEL 9** with **Linux kernel 6.8** environments.

---

## 1) `dnf` — Description

DNF (Dandified Yum) is a package manager for RPM-based distributions. It installs, updates, removes, and manages software packages and repositories.

---

## 2) Global Flags Examples & Explanation

* `-y`, `--assumeyes` : Automatically answer yes to prompts

```bash
sudo dnf -y update
# Updates all packages without prompting
```

* `-q`, `--quiet` : Minimal output

```bash
sudo dnf -q info vim
# Shows package info quietly
```

* `-v`, `--verbose` : Verbose output

```bash
sudo dnf -v list installed
# Lists installed packages with detailed info
```

* `--refresh` : Force metadata refresh

```bash
sudo dnf --refresh upgrade
# Refreshes repo metadata before upgrading
```

* `--enablerepo=<repo>` : Enable a specific repository

```bash
sudo dnf --enablerepo=epel install htop
# Installs htop from EPEL repository
```

* `--disablerepo=<repo>` : Disable a specific repository

```bash
sudo dnf --disablerepo=fedora install nano
# Installs package ignoring fedora repo
```

* `--setopt=key=value` : Override config option

```bash
sudo dnf --setopt=install_weak_deps=False install git
# Installs git without weak dependencies
```

---

## 3) Subcommands Examples & Explanation

### Package Installation & Removal

* `dnf install`

```bash
sudo dnf install vim
# Installs vim package
```

* `dnf remove`

```bash
sudo dnf remove nano
# Removes nano package
```

* `dnf update`

```bash
sudo dnf update
# Updates all installed packages
```

* `dnf upgrade`

```bash
sudo dnf upgrade
# Upgrades packages and dependencies
```

### Package Information

* `dnf info`

```bash
dnf info python3
# Displays detailed info about python3 package
```

* `dnf list installed`

```bash
dnf list installed
# Lists all installed packages
```

* `dnf list available`

```bash
dnf list available
# Lists packages available in enabled repos
```

* `dnf provides <file>` / `dnf whatprovides <file>`

```bash
dnf provides /usr/bin/wget
# Shows which package provides /usr/bin/wget
```

### Repository Management

* `dnf repolist`

```bash
dnf repolist
# Lists all enabled repositories
```

* `dnf repolist all`

```bash
dnf repolist all
# Lists all repositories (enabled & disabled)
```

* `dnf config-manager --add-repo=<url>`

```bash
sudo dnf config-manager --add-repo=https://dl.fedoraproject.org/pub/epel/epel.repo
# Adds a new repository
```

* `dnf config-manager --disable <repo>`

```bash
sudo dnf config-manager --disable fedora
# Disables specified repository
```

### Cleanup & Maintenance

* `dnf clean all`

```bash
sudo dnf clean all
# Cleans all cached metadata and packages
```

* `dnf autoremove`

```bash
sudo dnf autoremove
# Removes unused dependencies
```

* `dnf history`

```bash
dnf history
# Shows transaction history
```

* `dnf history undo <ID>`

```bash
sudo dnf history undo 10
# Reverts transaction with ID 10
```

* `dnf check-update`

```bash
dnf check-update
# Checks for package updates
```

---

## Notes & Best Practices

* Always run `dnf check-update` before upgrading packages.
* Use `--assumeyes` with caution for unattended operations.
* Clean metadata and cache periodically with `dnf clean all`.
* Prefer `dnf autoremove` to keep the system clean of unused dependencies.
* Combine repository options (`--enablerepo`, `--disablerepo`) to manage software sources precisely.
* Use `dnf history` to track and rollback changes if needed.

---

## Sources & Verification

Derived from `dnf --help`, `man dnf`, and official Fedora/RHEL documentation.
