# APT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt` — Description

`apt` is a command-line interface for managing packages in Debian-based Linux distributions. It provides commands to install, remove, update, and query software packages.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help message

```bash
apt -h
# Displays help for apt command
```

* `-v`, `--version` : Show version info

```bash
apt -v
# Shows apt version
```

* `-q`, `-qq` : Control output verbosity

```bash
apt update -q
# Minimal output
apt update -qq
# Quiet mode, only errors shown
```

* `-y` : Assume yes to prompts

```bash
apt upgrade -y
# Automatically answer yes to all prompts
```

* `--no-install-recommends` : Install only essential dependencies

```bash
apt install --no-install-recommends vim
# Installs vim without recommended packages
```

* `-o KEY=VALUE` : Pass arbitrary configuration options

```bash
apt -o Dir::Cache=/home/user/apt-cache update
# Changes cache directory
```

* `--allow-downgrades` : Allow package downgrades

```bash
apt install --allow-downgrades package=1.0
# Installs an older version if needed
```

---

## 3) Subcommands Examples & Explanation

### Update & Upgrade

* `apt update`

```bash
apt update
# Updates package lists from repositories
```

* `apt upgrade`

```bash
apt upgrade
# Upgrades all upgradable packages
```

* `apt full-upgrade`

```bash
apt full-upgrade
# Upgrades packages, may remove obsolete packages
```

* `apt list --upgradable`

```bash
apt list --upgradable
# Lists packages that can be upgraded
```

### Package Installation & Removal

* `apt install`

```bash
apt install git
# Installs git package
```

* `apt remove`

```bash
apt remove vim
# Removes package but keeps config files
```

* `apt purge`

```bash
apt purge vim
# Removes package and config files
```

* `apt autoremove`

```bash
apt autoremove
# Removes automatically installed unused packages
```

### Searching & Querying Packages

* `apt search`

```bash
apt search nginx
# Searches package names and descriptions
```

* `apt show`

```bash
apt show curl
# Displays detailed info about the package
```

* `apt policy`

```bash
apt policy python3
# Shows installed version and available versions
```

### Package Hold & Mark

* `apt-mark hold`

```bash
apt-mark hold firefox
# Prevents firefox from being upgraded
```

* `apt-mark unhold`

```bash
apt-mark unhold firefox
# Allows firefox to be upgraded
```

* `apt-mark showhold`

```bash
apt-mark showhold
# Lists packages on hold
```

---

## Notes & Best Practices

* Always run `apt update` before installing or upgrading packages.
* Use `-y` for automation, but carefully to avoid unintended changes.
* Use `--no-install-recommends` to reduce bloat.
* Prefer `full-upgrade` for major upgrades but review changes first.
* Use `apt-mark hold` to protect critical packages from unintended upgrades.
* Clean cache regularly with `apt clean` to free disk space.
* Combine `apt list --upgradable` with `apt upgrade -y` for safe automated upgrades.

---

## Sources & Verification

Derived from `apt --help`, `man apt`, and Ubuntu 22.04 official documentation.
