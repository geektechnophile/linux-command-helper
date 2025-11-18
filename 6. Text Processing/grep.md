# GREP — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **grep** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `grep` — Description

`grep` searches for patterns in files or input streams and prints matching lines. It supports regular expressions, recursive search, and color highlighting.

---

## 2) Global Flags Examples & Explanation

* `-i` : Ignore case distinctions

```bash
grep -i "error" logfile.txt
# Matches "error", "Error", "ERROR", etc.
```

* `-v` : Invert match (select non-matching lines)

```bash
grep -v "INFO" logfile.txt
# Prints lines that do NOT contain "INFO"
```

* `-r`, `-R` : Recursive search in directories

```bash
grep -r "TODO" ./src
# Searches for "TODO" in all files under ./src
```

* `-w` : Match whole words only

```bash
grep -w "int" code.c
# Matches "int" but not "integer"
```

* `-c` : Count matching lines

```bash
grep -c "ERROR" logfile.txt
# Shows the number of lines containing "ERROR"
```

* `-n` : Show line numbers of matches

```bash
grep -n "main" code.c
# Shows line numbers along with matching lines
```

* `--color=auto` : Highlight matched strings

```bash
grep --color=auto "TODO" *.txt
# Highlights matching text in color
```

* `-A NUM` : Show NUM lines **after** match

```bash
grep -A 3 "ERROR" logfile.txt
# Displays matching line plus 3 lines after
```

* `-B NUM` : Show NUM lines **before** match

```bash
grep -B 2 "ERROR" logfile.txt
# Displays matching line plus 2 lines before
```

* `-C NUM` : Show NUM lines **around** match (context)

```bash
grep -C 2 "ERROR" logfile.txt
# Shows 2 lines before and after each match
```

* `-E` : Use extended regular expressions (equivalent to `egrep`)

```bash
grep -E "error|warning" logfile.txt
# Matches either "error" or "warning"
```

* `-F` : Fixed string matching (faster, no regex)

```bash
grep -F "user@example.com" logfile.txt
# Matches exact string only
```

* `-l` : List filenames with matches

```bash
grep -l "TODO" *.c
# Lists files containing "TODO"
```

* `-L` : List filenames **without** matches

```bash
grep -L "TODO" *.c
# Lists files that do not contain "TODO"
```

---

## 3) Subcommands / Usage Examples & Explanation

### Basic Search

```bash
grep "main" code.c
# Prints lines in code.c containing "main"
```

### Recursive Search

```bash
grep -r "TODO" ./project
# Recursively searches for "TODO" in ./project
```

### Invert Match

```bash
grep -v "DEBUG" logfile.txt
# Prints all lines except those containing "DEBUG"
```

### Count Matches

```bash
grep -c "ERROR" logfile.txt
# Shows number of lines containing "ERROR"
```

### Show Line Numbers

```bash
grep -n "main" code.c
# Prints line numbers for matches
```

### Multiple Patterns

```bash
grep -E "error|warning" logfile.txt
# Matches either "error" or "warning"
```

### Context Lines

```bash
grep -C 2 "ERROR" logfile.txt
# Shows 2 lines before and after match
```

### List Matching Files

```bash
grep -l "TODO" *.c
# Lists files containing the pattern
```

### Highlight Matches

```bash
grep --color=auto "TODO" *.txt
# Highlights the matching pattern in output
```

---

## Notes & Best Practices

* Use `-i` for case-insensitive searches in logs.
* Combine `-r` with `-l` to quickly locate files containing a pattern recursively.
* Use `-E` for complex regex patterns instead of chaining multiple `grep`.
* `grep -C NUM` is useful for debugging by showing surrounding context.
* Avoid `grep` on huge binary files; use `strings` first if needed.
* For speed on large files, prefer `-F` when regex is not required.
* Pipe with `less` for paginated viewing: `grep "ERROR" logfile.txt | less`.

---

## Sources & Verification

Derived from `grep --help`, `man grep`, and Ubuntu 22.04 official documentation.
