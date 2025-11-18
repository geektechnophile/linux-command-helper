# TOUCH — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **touch** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `touch` — Description

The `touch` command is used to create empty files or update the access and modification timestamps of existing files. It does not modify file content.

---

## 2) Global Flags Examples & Explanation

* `-a` : Change only the access time

```bash
touch -a file.txt
# Updates access time, leaves modification time unchanged
```

* `-m` : Change only the modification time

```bash
touch -m file.txt
# Updates modification time only
```

* `-c` or `--no-create` : Do not create any files

```bash
touch -c file.txt
# If file doesn't exist, do nothing
```

* `-d` : Use specified date/time instead of current time

```bash
touch -d "2025-11-19 12:00" file.txt
# Sets file timestamp to given date and time
```

* `-t` : Use a specific timestamp ([[CC]YY]MMDDhhmm[.ss])

```bash
touch -t 202511191200.30 file.txt
# Sets timestamp to Nov 19 2025, 12:00:30
```

* `-r` or `--reference` : Use reference file timestamps

```bash
touch -r reference.txt target.txt
# Sets target.txt timestamps to match reference.txt
```

* `--help` : Show help message

```bash
touch --help
# Displays usage info
```

* `--version` : Show version info

```bash
touch --version
# Displays coreutils version
```

---

## 3) Subcommands Examples & Explanation

`touch` does not have subcommands like Docker, but it supports combining multiple flags:

* Create multiple empty files

```bash
touch file1.txt file2.txt file3.txt
# Creates three empty files
```

* Update access time only without creating new file

```bash
touch -a -c file.txt
# Updates access time if file exists, does not create otherwise
```

* Update modification time to a specific timestamp

```bash
touch -m -t 202511191530 file.txt
# Sets modification time to Nov 19 2025 15:30
```

* Set timestamps of one file based on another

```bash
touch -r reference.txt target.txt
# target.txt timestamp matches reference.txt
```

* Combine access and modification time update to specific datetime

```bash
touch -a -m -d "2025-11-19 18:45" file.txt
# Updates both access and modification time to given datetime
```

---

## Notes & Best Practices

* Use `touch` to quickly create empty files for scripts or placeholders.
* Combine flags carefully when updating timestamps (`-a`, `-m`, `-d`, `-t`).
* Using `-c` prevents accidental file creation.
* Reference timestamps (`-r`) are useful for synchronization.
* Always verify file existence if `-c` is used, as no new file will be created.

---

## Sources & Verification

Derived from `touch --help` and `man touch` on Ubuntu 22.04.
