# WC — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **wc** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `wc` — Description

`wc` (word count) is a standard Unix utility used to count **lines**, **words**, **bytes**, and **characters** in files or input streams. It is commonly used in shell pipelines for quick text statistics.

---

## 2) Global Flags Examples & Explanation

* `-l`, `--lines` : Count lines

```bash
wc -l file.txt
# Prints number of lines in file.txt
```

* `-w`, `--words` : Count words

```bash
wc -w file.txt
# Prints number of words in file.txt
```

* `-c`, `--bytes` : Count bytes

```bash
wc -c file.txt
# Prints file size in bytes
```

* `-m`, `--chars` : Count characters

```bash
wc -m file.txt
# Prints number of characters
```

* `-L`, `--max-line-length` : Display length of longest line

```bash
wc -L file.txt
# Shows longest line length in file.txt
```

* Multiple flags together

```bash
wc -lwc file.txt
# Shows lines, words, and bytes for file.txt
```

---

## 3) Subcommands Examples & Explanation

### Count Lines

* `wc -l`

```bash
wc -l logs.txt
# Outputs number of lines in logs.txt
```

### Count Words

* `wc -w`

```bash
wc -w report.md
# Outputs word count of report.md
```

### Count Characters

* `wc -m`

```bash
wc -m notes.txt
# Shows character count
```

### Count Bytes

* `wc -c`

```bash
wc -c image.png
# Displays file size in bytes
```

### Longest Line Length

* `wc -L`

```bash
wc -L paragraph.txt
# Prints length of longest line
```

### Using Standard Input

* Pipe into wc

```bash
echo "hello world" | wc -w
# Outputs: 2
```

### Count For Multiple Files

```bash
wc -l file1.txt file2.txt
# Counts lines in each file and prints a total
```

### Combined Counts

```bash
wc -lwm data.txt
# Lines + words + characters count together
```

---

## Notes & Best Practices

* Use `wc -l` in scripts to get line counts for logs or configuration files.
* When piped input is used, `wc` will not show filenames—only counts.
* Use `wc -L` for formatting validation when ensuring max line length.
* Prefer `wc -c` for exact byte size while `wc -m` for character count in UTF-8 text.
* Combine multiple flags to get compact multi-stat output.
* Works efficiently even with large files or streaming data.

---

## Sources & Verification

Derived from `wc --help` and `man wc` on Ubuntu 22.04.
