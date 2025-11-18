# PWD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **pwd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `pwd` — Description

`pwd` (print working directory) prints the full absolute path of the current working directory in the terminal session. It is commonly used to verify your current location in the filesystem.

---

## 2) Global Flags Examples & Explanation

* `-L` : Print the logical path (with symbolic links)

```bash
pwd -L
# Prints current directory path following symbolic links
```

* `-P` : Print the physical path (resolves symbolic links)

```bash
pwd -P
# Prints actual directory path, resolving all symlinks
```

* `--help` : Display help information

```bash
pwd --help
# Shows usage and options
```

* `--version` : Show version info

```bash
pwd --version
# Displays version of coreutils providing pwd
```

---

## 3) Usage Examples & Explanation

* Basic usage

```bash
pwd
# /home/user
# Prints the absolute path of current working directory
```

* With logical path option

```bash
cd /tmp
ln -s /var/log mylog
cd mylog
pwd -L
# /tmp/mylog
# Shows the logical path including symlink
```

* With physical path option

```bash
pwd -P
# /var/log
# Shows the actual path by resolving symlink
```

---

## Notes & Best Practices

* Use `pwd` to confirm directory before running scripts or commands that modify files.
* Use `-P` if you need the real filesystem path to avoid confusion with symbolic links.
* Often combined with other commands:

```bash
ls $(pwd)
# Lists contents of current directory
```

---

## Sources & Verification

Derived from `pwd --help`, `man pwd`, and GNU Coreutils documentation on Ubuntu 22.04.
