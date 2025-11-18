# DPKG-DEB — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **dpkg-deb** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `dpkg-deb` — Description

`dpkg-deb` is a Debian package utility used to create, manipulate, and extract `.deb` package files. It is part of the `dpkg` package management system.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--build` : Build a Debian package from a directory

```bash
dpkg-deb -b mypackage_1.0/ mypackage_1.0.deb
# Creates a .deb package from folder
```

* `-x`, `--extract` : Extract package contents to a directory

```bash
dpkg-deb -x mypackage_1.0.deb /tmp/extract_dir
# Extracts package files without unpack scripts
```

* `-e`, `--control` : Extract control information

```bash
dpkg-deb -e mypackage_1.0.deb /tmp/control_dir
# Extracts control files (control, postinst, prerm, etc.)
```

* `-c`, `--contents` : List package contents

```bash
dpkg-deb -c mypackage_1.0.deb
# Shows file list inside the package
```

* `-I`, `--info` : Display package information

```bash
dpkg-deb -I mypackage_1.0.deb
# Displays package metadata and description
```

* `--showformat=FMT` : Custom format for package info

```bash
dpkg-deb --showformat='${Package} ${Version}\n' -I mypackage_1.0.deb
# Prints package name and version only
```

* `--help` : Show help and usage

```bash
dpkg-deb --help
# Lists all options and flags
```

---

## 3) Subcommands Examples & Explanation

### Package Creation

* `dpkg-deb -b`

```bash
dpkg-deb -b ./mypackage mypackage_1.0.deb
# Builds Debian package from directory
```

### Extracting Package

* `dpkg-deb -x`

```bash
dpkg-deb -x mypackage_1.0.deb /tmp/mypackage
# Extracts package contents to target directory
```

* `dpkg-deb -e`

```bash
dpkg-deb -e mypackage_1.0.deb /tmp/mypackage_control
# Extracts control scripts only
```

### Listing & Inspecting

* `dpkg-deb -c`

```bash
dpkg-deb -c mypackage_1.0.deb
# Lists all files inside the package
```

* `dpkg-deb -I`

```bash
dpkg-deb -I mypackage_1.0.deb
# Shows package info: version, dependencies, architecture
```

* `dpkg-deb --showformat`

```bash
dpkg-deb --showformat='${Package} ${Version} ${Architecture}\n' -I mypackage_1.0.deb
# Custom output of package metadata
```

### Verifying Package

* `dpkg-deb --info` with verbose

```bash
dpkg-deb -I mypackage_1.0.deb
# Useful for checking integrity and metadata
```

---

## Notes & Best Practices

* Use `-b` for creating `.deb` packages from prepared directories.
* Always verify control files (`control`, `postinst`, `prerm`) before packaging.
* Extract package contents with `-x` for inspection or modification.
* Use `-c` to check files before installation.
* Combine `-e` and `-x` to separately handle control files and data.
* For automation, scripts can use `--showformat` for structured output.

---

## Sources & Verification

Derived from `dpkg-deb --help` and `man dpkg-deb` on Ubuntu 22.04.
