# EGREP — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **egrep** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `egrep` — Description

`egrep` is an extended version of `grep` that supports **extended regular expressions (ERE)**, allowing more complex pattern matching. It searches files or input for lines matching a given pattern.

---

## 2) Global Flags Examples & Explanation

* `-i`, `--ignore-case` : Ignore case distinctions

```bash
egrep -i "error" logfile.txt
# Matches "error", "ERROR", "Error", etc.
```

* `-v`, `--invert-match` : Select non-matching lines

```bash
egrep -v "debug" logfile.txt
# Prints lines that do NOT contain "debug"
```

* `-c`, `--count` : Count matching lines

```bash
egrep -c "failed" logfile.txt
# Outputs number of lines containing "failed"
```

* `-n`, `--line-number` : Show line numbers with output

```bash
egrep -n "timeout" logfile.txt
# Prints matching lines with their line numbers
```

* `-l`, `--files-with-matches` : List filenames with matches

```bash
egrep -l "password" *.txt
# Lists files containing the pattern
```

* `-r`, `--recursive` : Search directories recursively

```bash
egrep -r "TODO" /home/user/projects
# Searches all files in directory tree for "TODO"
```

* `-E` : Enable extended regular expressions (default for egrep)

```bash
egrep -E "error|fail" logfile.txt
# Matches either "error" or "fail"
```

* `--color=auto` : Highlight matched strings

```bash
egrep --color=auto "warning" logfile.txt
# Highlights matching words in output
```

---

## 3) Common Use Cases & Examples

### Simple Pattern Match

```bash
egrep "network" file.txt
# Searches for lines containing "network"
```

### Match Multiple Patterns

```bash
egrep "error|fail|critical" file.txt
# Matches any of the three patterns
```

### Recursive Search in Directory

```bash
egrep -r "FIXME" /home/user/code
# Searches for "FIXME" in all files under /home/user/code
```

### Count Matches

```bash
egrep -c "login failed" /var/log/auth.log
# Counts lines with "login failed"
```

### Ignore Case

```bash
egrep -i "warning" /var/log/syslog
# Matches "warning", "WARNING", etc.
```

### Show Line Numbers

```bash
egrep -n "segfault" /var/log/syslog
# Displays line numbers where "segfault" appears
```

### Invert Match

```bash
egrep -v "INFO" /var/log/syslog
# Shows all lines NOT containing "INFO"
```

### List Matching Files Only

```bash
egrep -l "password" *.txt
# Lists files containing the word "password"
```

### Highlight Matches

```bash
egrep --color=auto "critical" /var/log/syslog
# Highlights "critical" in the output
```

---

## Notes & Best Practices

* Prefer `egrep` (or `grep -E`) for complex regex patterns.
* Use `-r` carefully on large directories to avoid slow performance.
* Combine flags for powerful searches, e.g., `egrep -rin "TODO" /path`.
* Highlight matches for easier readability with `--color=auto`.
* Use quotes around patterns to prevent shell interpretation of special characters.

---

## Sources & Verification

Derived from `egrep --help`, `man egrep`, and official Ubuntu documentation on 22.04.
