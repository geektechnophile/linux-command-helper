# RPM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **rpm** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments (used for managing `.rpm` packages on RPM-based systems or via `rpm` installed manually on Ubuntu).

---

## 1) `rpm` — Description

`rpm` (Red Hat Package Manager) is a low-level package management tool used to install, query, verify, update, and remove `.rpm` packages. It provides detailed control over package operations but does not automatically resolve dependencies.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--hash` : Show hash marks during package install

```bash
rpm -ihv package.rpm
# Displays progress as hash marks
```

* `-v`, `--verbose` : Enable verbose output

```bash
rpm -ivh package.rpm
# Shows detailed installation steps
```

* `-q`, `--query` : Query package info

```bash
rpm -q package_name
# Checks if a package is installed
```

* `--nosignature` : Ignore package signature

```bash
rpm -ivh --nosignature package.rpm
# Installs ignoring signature verification
```

* `--nodeps` : Ignore dependencies

```bash
rpm -ivh --nodeps package.rpm
# Installs package without checking dependencies
```

* `--root <path>` : Operate on alternative root filesystem

```bash
rpm --root /mnt/sysroot -ivh package.rpm
# Installs package in alternate root
```

* `--quiet` : Suppress output

```bash
rpm -q --quiet package_name
# Checks package silently
```

---

## 3) Subcommands Examples & Explanation

### Installation

* `rpm -i` : Install a package

```bash
rpm -ivh package.rpm
# Installs package with verbose and hash progress
```

* `rpm -U` : Upgrade or install a package

```bash
rpm -Uvh package.rpm
# Installs or upgrades package
```

* `rpm -F` : Freshen installed package

```bash
rpm -Fvh package.rpm
# Upgrades only if package already exists
```

### Removal

* `rpm -e` : Erase/uninstall package

```bash
rpm -e package_name
# Removes installed package
```

### Querying

* `rpm -qa` : List all installed packages

```bash
rpm -qa
# Shows all installed packages
```

* `rpm -qi` : Show package info

```bash
rpm -qi package_name
# Detailed info about installed package
```

* `rpm -ql` : List package files

```bash
rpm -ql package_name
# Lists files installed by the package
```

* `rpm -qc` : List configuration files

```bash
rpm -qc package_name
# Shows config files of the package
```

* `rpm -qf` : Find which package owns a file

```bash
rpm -qf /usr/bin/bash
# Shows package providing the file
```

* `rpm -q --changelog` : Show package changelog

```bash
rpm -q --changelog package_name
# Displays changelog of the package
```

### Verification

* `rpm -V` : Verify package integrity

```bash
rpm -V package_name
# Checks files against RPM database
```

* `rpm -Va` : Verify all installed packages

```bash
rpm -Va
# Verifies all installed packages
```

### Miscellaneous

* `rpm --import <key>` : Import GPG key for package verification

```bash
rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY
# Imports GPG key
```

* `rpm -K` : Check package signature

```bash
rpm -K package.rpm
# Verifies package signature
```

---

## Notes & Best Practices

* Use `rpm` only when you need precise control; for dependency resolution, consider `yum` or `dnf`.
* Always verify packages with `-K` or `--nosignature` when trusting sources.
* Use `--nodeps` cautiously to avoid broken installations.
* Combine `-ivh` for install with progress feedback.
* Query installed files and owners before removing packages to avoid accidental deletion.
* `rpm -qa | grep <package>` is useful to check if a specific package is installed.

---

## Sources & Verification

Derived from `rpm --help` and `man rpm` on RPM-based Linux distributions.
