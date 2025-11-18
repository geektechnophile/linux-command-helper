# TAC — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **tac** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tac` — Description

`tac` is a command-line utility that concatenates and prints files in **reverse**, i.e., from **last line to first line**. It is the opposite of `cat`.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--before` : Attach the separator **before** each line instead of after.

```bash
tac -b file.txt
# Prints file.txt in reverse line order with separator before lines
```

* `-r`, `--regex` : Treat the separator as a **regular expression**.

```bash
tac -r -s '[:;]' file.txt
# Splits lines using regex separators and prints in reverse
```

* `-s`, `--separator` : Specify a **string separator** instead of newline.

```bash
tac -s ' ' file.txt
# Reverses text segments separated by space
```

* `--help` : Show help message.

```bash
tac --help
# Displays usage information and options
```

* `--version` : Show version information.

```bash
tac --version
# Displays tac version
```

---

## 3) Usage Examples & Explanation

### Basic Reverse

```bash
tac file.txt
# Prints all lines of file.txt from last to first
```

### Using Custom Separator

```bash
tac -s ',' file.csv
# Treats comma as separator and prints segments in reverse
```

### Using Regex Separator

```bash
tac -r -s '[.!?]' file.txt
# Splits text by punctuation marks and reverses
```

### Combining Flags

```bash
tac -b -s ':' file.txt
# Reverses lines and prints separator before lines
```

### Multiple Files

```bash
tac file1.txt file2.txt
# Reverses lines for each file individually and outputs combined
```

---

## Notes & Best Practices

* `tac` is line-oriented; large files are handled efficiently.
* Use `-s` to define custom segment separators beyond newline.
* Combine `-b` with `-s` for precise separator placement.
* Unlike `tail -r`, `tac` preserves line integrity with separators.
* Can be piped into other commands like `grep` or `head` for filtered reversed output.

---

## Sources & Verification

Derived from `tac --help` and `man tac` on Ubuntu 22.04.
