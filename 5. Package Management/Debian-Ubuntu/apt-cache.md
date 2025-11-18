# APT-CACHE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt-cache** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt-cache` — Description

`apt-cache` is a command-line tool to query the APT package cache. It allows searching for packages, viewing package details, dependencies, and versions without installing them.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help for apt-cache

```bash
apt-cache -h
# Displays usage and global options
```

* `-v`, `--version` : Show version info

```bash
apt-cache --version
# Displays apt-cache version
```

* `-q`, `--quiet` : Reduce output verbosity

```bash
apt-cache -q search nginx
# Shows minimal output
```

* `-o KEY=VALUE` : Override configuration option

```bash
apt-cache -o Dir::Cache="/home/user/apt-cache" search vim
# Uses alternative cache directory
```

---

## 3) Subcommands Examples & Explanation

### Search Packages

* `apt-cache search`

```bash
apt-cache search nginx
# Lists packages whose names or descriptions match "nginx"
```

* `apt-cache pkgnames`

```bash
apt-cache pkgnames vim
# Lists package names starting with "vim"
```

### Show Package Details

* `apt-cache show`

```bash
apt-cache show nginx
# Displays package metadata: version, dependencies, description
```

* `apt-cache showpkg`

```bash
apt-cache showpkg nginx
# Shows package version, reverse dependencies, and available binaries
```

### Dependency Analysis

* `apt-cache depends`

```bash
apt-cache depends nginx
# Lists dependencies of the package
```

* `apt-cache rdepends`

```bash
apt-cache rdepends nginx
# Lists packages that depend on the given package
```

### Version Information

* `apt-cache policy`

```bash
apt-cache policy nginx
# Shows installed and candidate versions
```

* `apt-cache madison`

```bash
apt-cache madison nginx
# Lists available versions and repositories
```

### Statistics

* `apt-cache stats`

```bash
apt-cache stats
# Displays cache statistics
```

* `apt-cache dumpavail`

```bash
apt-cache dumpavail
# Dumps all available package info from cache
```

---

## Notes & Best Practices

* Use `search` before installing to verify package names.
* `show` and `showpkg` are helpful for understanding package metadata.
* `depends` and `rdepends` help prevent broken installations.
* `policy` is useful for checking version candidates before `apt install`.
* Combine flags like `-q` and `-o` to control output and environment.

---

## Sources & Verification

Derived from `apt-cache --help` and `man apt-cache` on Ubuntu 22.04.
