# EXPAND — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **expand** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `expand` — Description

`expand` converts **tabs** in files or input streams into **spaces**. It is commonly used to align text for readability in code or tables. By default, tabs are converted to **8 spaces**, but this can be customized.

---

## 2) Global Flags Examples & Explanation

* `-t`, `--tabs=N` : Specify tab stop width or multiple tab stops

```bash
expand -t 4 file.txt
# Converts tabs to 4 spaces per tab
```

```bash
expand -t 4,8,12 file.txt
# Converts tabs using tab stops at columns 4, 8, 12, etc.
```

* `--help` : Display help information

```bash
expand --help
# Shows usage and available options
```

* `--version` : Show version of expand

```bash
expand --version
# Displays version of coreutils providing expand
```

---

## 3) Usage Examples & Explanation

### Basic File Conversion

```bash
expand file.txt
# Converts all tabs in file.txt to 8 spaces and outputs to stdout
```

### Redirect Output to Another File

```bash
expand file.txt > file_spaces.txt
# Converts tabs to spaces and saves to file_spaces.txt
```

### Standard Input

```bash
echo -e "a\tb\tc" | expand -t 4
# Converts tabs to 4 spaces in piped input
```

### Using Multiple Tab Stops

```bash
expand -t 2,6,10 myfile.txt
# Tabs are replaced according to specified tab stops (2, 6, 10)
```

---

## Notes & Best Practices

* Default tab width is **8 spaces** if `-t` is not specified.
* Can be combined with `unexpand` to reverse operation (convert spaces back to tabs).
* Use redirection `>` or `-i` in scripts to modify files safely.
* Ideal for formatting code or aligning columns in text files.
* Works line by line; large files may be redirected to new files to preserve original content.

---

## Sources & Verification

Derived from `man expand` and `expand --help` on Ubuntu 22.04.
