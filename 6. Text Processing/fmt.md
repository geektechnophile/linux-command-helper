# FMT — Exhaustive Command & Flags Reference

Complete options, examples, and short explanations for **fmt** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `fmt` — Description

`fmt` is a simple text formatting command used to reformat paragraph text to a specified width. It is commonly used to make text more readable by wrapping lines uniformly.

---

## 2) Global Options & Explanation

* `-c` : Do not break lines in the middle of words

```bash
fmt -c file.txt
# Wraps text but avoids breaking words across lines
```

* `-s` : Split long lines

```bash
fmt -s file.txt
# Ensures long lines are split into multiple lines
```

* `-u` : Uniform spacing between words

```bash
fmt -u file.txt
# Removes extra spaces between words
```

* `-w N` : Set maximum line width

```bash
fmt -w 50 file.txt
# Wraps text to 50 characters per line
```

* `--help` : Display help

```bash
fmt --help
# Shows fmt usage information
```

* `--version` : Show version

```bash
fmt --version
# Displays fmt version
```

---

## 3) Examples & Explanation

### Basic Usage

* Reformat a text file with default width (usually 75)

```bash
fmt file.txt
# Reformats text to default width
```

* Reformat text to a custom width

```bash
fmt -w 40 file.txt
# Wraps text at 40 characters per line
```

* Combine options for better control

```bash
fmt -w 50 -s -c file.txt
# Wraps text at 50 chars, splits long lines, avoids breaking words
```

* Reading from standard input

```bash
cat file.txt | fmt -w 60
# Formats piped input to 60 characters width
```

* Uniform spacing

```bash
fmt -u file.txt
# Reduces multiple spaces between words to single space
```

---

## Notes & Best Practices

* `fmt` is intended for simple plain-text formatting; it is not a full-fledged text processor.
* Avoid using `fmt` on code files; it may break code readability.
* Combine `-w`, `-s`, and `-c` to get precise line wrapping behavior.
* Can be used in pipelines to format text on-the-fly.

---

## Sources & Verification

Derived from `man fmt` and `fmt --help` on Ubuntu 22.04.
