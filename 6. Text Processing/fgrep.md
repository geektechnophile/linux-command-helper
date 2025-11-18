# FGREP — Exhaustive Command & Flags Reference

Complete flags, options, examples, and short explanations for **fgrep** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `fgrep` — Description

`fgrep` is a variant of `grep` that searches files for fixed strings rather than regular expressions. It is faster for literal string searches because it does not interpret regular expressions.

> **Note:** `fgrep` is equivalent to `grep -F`.

---

## 2) Global Flags Examples & Explanation

* `-v` : Invert match — select non-matching lines

```bash
fgrep -v "error" logfile.txt
# Shows all lines NOT containing "error"
```

* `-c` : Count matching lines

```bash
fgrep -c "TODO" source.c
# Prints number of lines containing "TODO"
```

* `-i` : Ignore case

```bash
fgrep -i "warning" log.txt
# Matches "Warning", "WARNING", "warning", etc.
```

* `-l` : List file names containing match

```bash
fgrep -l "main" *.c
# Lists all .c files containing "main"
```

* `-L` : List file names NOT containing match

```bash
fgrep -L "printf" *.c
# Lists all .c files without "printf"
```

* `-n` : Show line numbers with matches

```bash
fgrep -n "TODO" source.c
# Prints line numbers where "TODO" occurs
```

* `-r` / `-R` : Recursive search

```bash
fgrep -r "FIXME" ./project
# Searches "FIXME" in all files under ./project recursively
```

* `-f FILE` : Take patterns from file

```bash
fgrep -f patterns.txt logfile.txt
# Searches for all patterns listed in patterns.txt
```

* `-q` : Quiet mode, suppress output

```bash
fgrep -q "CRITICAL" server.log
# Returns exit code 0 if found, 1 if not, no output
```

* `--help` : Show help message

```bash
fgrep --help
# Displays usage info
```

* `--version` : Show version info

```bash
fgrep --version
# Displays fgrep version
```

---

## 3) Common Examples & Explanation

### Basic String Search

```bash
fgrep "ERROR" logfile.txt
# Prints all lines containing "ERROR"
```

### Case-Insensitive Search

```bash
fgrep -i "warning" logfile.txt
# Matches lines containing "warning" ignoring case
```

### Search in Multiple Files

```bash
fgrep "main" *.c
# Searches "main" in all C source files
```

### Count Matches

```bash
fgrep -c "TODO" source.c
# Prints the number of lines containing "TODO"
```

### Invert Match

```bash
fgrep -v "DEBUG" logfile.txt
# Prints lines not containing "DEBUG"
```

### Recursive Search

```bash
fgrep -r "FIXME" ./src
# Searches all files under ./src recursively
```

### Using Patterns File

```bash
fgrep -f keywords.txt logfile.txt
# Searches logfile.txt for all patterns listed in keywords.txt
```

### List Files with Matches

```bash
fgrep -l "main" *.c
# Lists filenames containing "main"
```

### List Files Without Matches

```bash
fgrep -L "main" *.c
# Lists filenames that do not contain "main"
```

### Show Line Numbers

```bash
fgrep -n "TODO" source.c
# Displays line numbers where "TODO" occurs
```

---

## Notes & Best Practices

* Use `fgrep` for literal string searches; it is faster than `grep` with `-F`.
* For complex patterns, use `grep` instead of `fgrep`.
* Combine flags for powerful searches: `fgrep -rin "pattern" ./dir`.
* Use `-f` to manage multiple search patterns efficiently.
* Always check exit codes for scripts: 0 = found, 1 = not found, 2 = errors.

---

## Sources & Verification

Derived from `fgrep --help`, `man fgrep`, and `grep -F` documentation on Ubuntu 22.04.
