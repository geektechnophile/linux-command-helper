# RGRP — Exhaustive Command & Flags Reference

Complete flags, options, examples, and short explanations for **rgrep** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `rgrep` — Description

`rgrep` (recursive grep) searches for a specified pattern in files recursively within directories. It is essentially a shorthand for `grep -r`. It supports standard grep options like case-insensitive search, line numbers, and context lines.

---

## 2) Global Flags & Explanation

* `-i` : Ignore case distinctions in the pattern

```bash
rgrep -i "error" /var/log
# Searches for 'error', 'ERROR', 'Error', etc.
```

* `-v` : Invert match (show lines that **do not** match)

```bash
rgrep -v "DEBUG" /var/log
# Shows all lines except those containing 'DEBUG'
```

* `-c` : Count matching lines per file

```bash
rgrep -c "fail" /var/log
# Shows number of lines with 'fail' in each file
```

* `-l` : List file names with matches

```bash
rgrep -l "password" /etc
# Lists all files containing 'password'
```

* `-L` : List file names without matches

```bash
rgrep -L "password" /etc
# Lists files that do not contain 'password'
```

* `-n` : Show line numbers of matches

```bash
rgrep -n "network" /etc
# Displays line number along with matched lines
```

* `-H` : Show filename with matches (default for multiple files)

```bash
rgrep -H "timeout" /var/log/*
# Prints filename before matching lines
```

* `-R`, `--recursive` : Search directories recursively (default for rgrep)

```bash
rgrep -R "kernel" /usr/src
# Searches all files under /usr/src recursively
```

* `--include=PATTERN` : Search only files matching pattern

```bash
rgrep --include="*.conf" "Listen" /etc/apache2
# Searches only .conf files
```

* `--exclude=PATTERN` : Skip files matching pattern

```bash
rgrep --exclude="*.log" "error" /var/log
# Ignores .log files
```

* `--color=auto` : Highlight matched patterns

```bash
rgrep --color=auto "fail" /var/log
# Highlights the word 'fail' in output
```

---

## 3) Usage Examples & Explanation

### Basic Recursive Search

```bash
rgrep "TODO" ~/projects
# Searches all files under ~/projects recursively for 'TODO'
```

### Case-Insensitive Search

```bash
rgrep -i "license" ~/projects
# Matches 'LICENSE', 'License', etc.
```

### Count Matches per File

```bash
rgrep -c "ERROR" /var/log
# Shows number of lines containing 'ERROR' per file
```

### Show Line Numbers

```bash
rgrep -n "main()" src/
# Prints matching lines with line numbers
```

### Filter by File Type

```bash
rgrep --include="*.py" "import" src/
# Searches only Python files for 'import'
```

### Exclude Certain Files

```bash
rgrep --exclude="*.tmp" "config" /etc
# Ignores temporary files
```

### Invert Match

```bash
rgrep -v "DEBUG" /var/log
# Shows all lines that do not contain 'DEBUG'
```

### Combine Multiple Options

```bash
rgrep -in --color=auto "critical" /var/log
# Case-insensitive, show line numbers, highlight matches
```

---

## Notes & Best Practices

* `rgrep` is equivalent to `grep -r` and can accept most grep options.
* Use `--include` and `--exclude` to focus searches on specific file types.
* Combining `-i`, `-n`, and `--color=auto` improves readability.
* For large directories, use `--exclude-dir=DIR` to skip heavy or irrelevant directories.
* Always quote search patterns containing special characters.

---

## Sources & Verification

Derived from `rgrep --help` and `man rgrep` on Ubuntu 22.04.
