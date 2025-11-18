# DPKG — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **dpkg** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `dpkg` — Description

`dpkg` is the low-level package manager for Debian-based systems. It is used to install, remove, configure, and query `.deb` packages.

---

## 2) Global Flags Examples & Explanation

* `-i`, `--install` : Install a package

```bash
sudo dpkg -i package.deb
# Installs the specified .deb package
```

* `-r`, `--remove` : Remove a package but keep config files

```bash
sudo dpkg -r package_name
# Removes package but retains configuration files
```

* `-P`, `--purge` : Remove a package completely including config

```bash
sudo dpkg -P package_name
# Fully removes package and its configuration
```

* `-l`, `--list` : List installed packages

```bash
dpkg -l
# Lists all installed packages
```

* `-s`, `--status` : Show package status

```bash
dpkg -s package_name
# Displays detailed info of the package
```

* `-L`, `--listfiles` : List files installed by package

```bash
dpkg -L package_name
# Shows files installed by a package
```

* `-S`, `--search` : Search which package owns a file

```bash
dpkg -S /usr/bin/ls
# Displays package that provides the file
```

* `--configure` : Reconfigure an unpacked package

```bash
sudo dpkg --configure package_name
# Configures a package after unpacking
```

* `--audit` : Check for partially installed packages

```bash
dpkg --audit
# Lists packages with errors or partial installation
```

* `--force` : Override certain errors (used cautiously)

```bash
sudo dpkg -i --force-overwrite package.deb
# Forces installation even if files conflict
```

---

## 3) Subcommands Examples & Explanation

### Package Installation & Removal

* Install a `.deb` package:

```bash
sudo dpkg -i example.deb
# Installs the package
```

* Remove package but keep config:

```bash
sudo dpkg -r example
# Removes package
```

* Purge package completely:

```bash
sudo dpkg -P example
# Removes package and configs
```

* Reconfigure a package:

```bash
sudo dpkg --configure example
# Re-applies configuration
```

### Querying Packages

* List all installed packages:

```bash
dpkg -l
# Shows installed packages
```

* Check package status:

```bash
dpkg -s example
# Shows detailed package info
```

* List files installed by a package:

```bash
dpkg -L example
# Displays all installed files
```

* Search for package owning a file:

```bash
dpkg -S /usr/bin/example
# Finds which package provides the file
```

### Advanced / Maintenance

* Check for broken packages:

```bash
dpkg --audit
# Lists packages that are only partially installed
```

* Force package installation (override conflicts):

```bash
sudo dpkg -i --force-overwrite example.deb
# Forces install even if conflicts exist
```

* Unpack package without configuring:

```bash
sudo dpkg -b package_directory package.deb
# Builds a .deb from directory
```

---

## Notes & Best Practices

* Always run `sudo apt-get install -f` after `dpkg -i` to fix missing dependencies.
* Use `dpkg --audit` to detect broken or partially installed packages.
* Avoid using `--force` unless necessary; it can break package database.
* Prefer `apt` for dependency handling; `dpkg` is low-level and does not resolve dependencies.
* Use `dpkg -L` and `dpkg -S` for debugging file issues.

---

## Sources & Verification

Derived from `dpkg --help` and `man dpkg` on Ubuntu 22.04.
