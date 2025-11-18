# UNEXPAND — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **unexpand** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `unexpand` — Description

`unexpand` converts spaces in a file or input stream into **tab characters**, based on standard or custom tab stops.
It is the inverse operation of `expand`.

---

## 2) Global Flags, Examples & Explanation

* `-a`, `--all` : Convert **all** spaces to tabs, not just leading spaces

```bash
unexpand -a file.txt
# Converts every possible group of spaces into tabs
```

* `-t`, `--tabs=LIST` : Specify tab stops (single number or comma-separated list)

```bash
unexpand -t 4 file.txt
# Converts spaces using tab stop every 4 columns

unexpand -t 2,4,8 file.txt
# Uses custom tab stop positions: column 2, 4, 8
```

* `--first-only` : Convert **only leading** spaces (default behavior)

```bash
unexpand --first-only file.txt
# Converts only initial indentation spaces to tabs
```

---

## 3) Usage Examples & Explanation

### Basic Conversion

* Convert leading spaces into tabs

```bash
unexpand file.txt
# Default: converts only leading spaces at start of line
```

* Convert and write to new file

```bash
unexpand file.txt > output.txt
# Saves result to output file
```

### Convert All Spaces

* Replace every possible space group inside line

```bash
unexpand -a report.txt
# Converts spaces throughout entire line
```

### Custom Tab Width

* Convert based on tab stop every 8 columns

```bash
unexpand -t 8 code.py
# Converts spaces into tabs according to width of 8
```

### Multiple Tab Stops

```bash
unexpand -t 4,10,20 sample.txt
# Spaces convert to tabs based on custom tab stop positions
```

### From Standard Input

```bash
cat file.txt | unexpand -a
# Reads from stdin and converts spaces to tabs
```

---

## Notes & Best Practices

* Default behavior affects **only leading** spaces.
* Use `-a` when converting entire file formatting.
* Use custom tab stops for aligning code visually.
* Use redirection (`>`) to save processed output.
* Useful for cleaning indentation in source code files.
* Can be used together with `expand` to normalize indentation.
* Ideal for terminal-based editors that recognize tabs.

---

## Sources & Verification

Derived from `unexpand --help` and `man unexpand` on Ubuntu 22.04.
