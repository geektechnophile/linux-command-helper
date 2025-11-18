# APT-GET — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt-get** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt-get` — Description

`apt-get` is a command-line tool for handling packages in Debian-based Linux distributions. It allows you to install, upgrade, remove, and manage `.deb` packages and repositories.

---

## 2) Global Flags Examples & Explanation

* `-y`, `--yes`, `--assume-yes` : Automatic yes to prompts

```bash
sudo apt-get -y update
# Updates package list without asking for confirmation
```

* `-q`, `-qq` : Quiet mode / Very quiet mode

```bash
sudo apt-get -qq upgrade
# Upgrades packages with minimal output
```

* `-d`, `--download-only` : Download packages without installing

```bash
sudo apt-get -d install vim
# Downloads vim package only
```

* `--no-install-recommends` : Skip recommended packages

```bash
sudo apt-get install --no-install-recommends build-essential
# Installs only essential dependencies
```

* `-f`, `--fix-broken` : Fix broken dependencies

```bash
sudo apt-get -f install
# Attempts to fix missing dependencies
```

* `-o` : Set configuration options

```bash
sudo apt-get -o Dir::Cache=/home/user/offline-cache update
# Uses alternate cache directory
```

* `--allow-unauthenticated` : Install unsigned packages

```bash
sudo apt-get --allow-unauthenticated install package.deb
# Installs package without verifying signatures
```

---

## 3) Subcommands Examples & Explanation

### Package Installation

* `apt-get install`

```bash
sudo apt-get install curl
# Installs curl and dependencies
```

* `apt-get remove`

```bash
sudo apt-get remove vim
# Removes vim but keeps config files
```

* `apt-get purge`

```bash
sudo apt-get purge vim
# Removes vim and configuration files
```

* `apt-get upgrade`

```bash
sudo apt-get upgrade
# Upgrades installed packages to latest version
```

* `apt-get dist-upgrade`

```bash
sudo apt-get dist-upgrade
# Upgrades packages intelligently, resolving dependencies
```

### Package Management

* `apt-get autoremove`

```bash
sudo apt-get autoremove
# Removes unused packages
```

* `apt-get autoclean`

```bash
sudo apt-get autoclean
# Cleans obsolete package files
```

* `apt-get clean`

```bash
sudo apt-get clean
# Removes all cached package files
```

* `apt-get check`

```bash
sudo apt-get check
# Checks package database for issues
```

### Repository & Cache

* `apt-get update`

```bash
sudo apt-get update
# Updates package lists from repositories
```

* `apt-get build-dep`

```bash
sudo apt-get build-dep python3
# Installs dependencies required to build python3
```

* `apt-get source`

```bash
apt-get source vim
# Downloads source package of vim
```

---

## Notes & Best Practices

* Use `--no-install-recommends` to minimize unnecessary packages.
* Run `update` before `install` to ensure latest versions.
* Use `-y` carefully in production to avoid accidental upgrades.
* Clean cache periodically using `apt-get clean` to save space.
* Use `build-dep` for compiling packages from source.
* For offline installation, use `-d` to download packages to a local repo.

---

## Sources & Verification

Derived from `apt-get --help`, `man apt-get`, and official Ubuntu documentation for 22.04.
