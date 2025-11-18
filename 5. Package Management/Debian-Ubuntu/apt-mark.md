# APT-MARK — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt-mark** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt-mark` — Description

`apt-mark` is used to change or view the installation state of packages. It allows marking packages as **manual** or **auto**, or **hold** them to prevent upgrades.

---

## 2) Global Flags Examples & Explanation

* `showmanual` : List packages marked as manually installed

```bash
apt-mark showmanual
# Shows all packages explicitly installed by the user
```

* `showauto` : List packages installed automatically

```bash
apt-mark showauto
# Displays packages installed as dependencies
```

* `showhold` : List packages on hold

```bash
apt-mark showhold
# Lists packages which will not be upgraded
```

* `help` : Show help information

```bash
apt-mark help
# Displays command usage and options
```

---

## 3) Subcommands Examples & Explanation

### Marking Packages

* `apt-mark manual <package>`

```bash
sudo apt-mark manual vim
# Marks vim as manually installed
```

* `apt-mark auto <package>`

```bash
sudo apt-mark auto vim
# Marks vim as automatically installed (dependency)
```

* `apt-mark hold <package>`

```bash
sudo apt-mark hold firefox
# Prevents firefox from being upgraded
```

* `apt-mark unhold <package>`

```bash
sudo apt-mark unhold firefox
# Allows firefox to be upgraded again
```

### Querying Packages

* `apt-mark showmanual`

```bash
apt-mark showmanual | grep vim
# Checks if vim is manually installed
```

* `apt-mark showauto`

```bash
apt-mark showauto | grep curl
# Checks if curl is auto-installed
```

* `apt-mark showhold`

```bash
apt-mark showhold
# Lists all packages currently on hold
```

---

## Notes & Best Practices

* Use `manual` for packages you want to keep even if no other package depends on them.
* Use `auto` for dependencies that can be safely removed when no longer needed.
* Use `hold` for critical packages to prevent unintended upgrades.
* Combine `apt-mark` with `apt-get autoremove` for clean system maintenance.
* Always verify package state before changing it to avoid accidental removals.

---

## Sources & Verification

Derived from `apt-mark --help` and `man apt-mark` on Ubuntu 22.04.
