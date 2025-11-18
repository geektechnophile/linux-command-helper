# HEAD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **head** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `head` — Description

`head` is a Linux command-line utility used to display the first part of files, usually the first 10 lines by default. It supports options to control the number of lines or bytes shown.

---

## 2) Global Flags Examples & Explanation

* `-n`, `--lines` : Print the first N lines

```bash
head -n 5 file.txt
# Shows the first 5 lines of file.txt
```

* `-c`, `--bytes` : Print the first N bytes

```bash
head -c 20 file.txt
# Shows the first 20 bytes of file.txt
```

* `-q`, `--quiet`, `--silent` : Never print headers with filenames

```bash
head -q file1.txt file2.txt
# Shows content without filename headers
```

* `-v`, `--verbose` : Always print headers with filenames

```bash
head -v file1.txt file2.txt
# Shows content with filename headers
```

* `-z`, `--zero-terminated` : Line delimiter is NUL, not newline

```bash
head -z file.txt
# Treats NUL as line separator
```

---

## 3) Subcommands Examples & Explanation

### Basic Usage

* Display first 10 lines (default)

```bash
head file.txt
# Shows first 10 lines of file.txt
```

* Display first N lines

```bash
head -n 15 file.txt
# Shows first 15 lines
```

* Display first N bytes

```bash
head -c 50 file.txt
# Shows first 50 bytes
```

### Multiple Files

* Display first lines of multiple files

```bash
head -n 5 file1.txt file2.txt
# Shows first 5 lines of each file with headers
```

* Suppress headers for multiple files

```bash
head -q -n 5 file1.txt file2.txt
# Shows first 5 lines of each file without headers
```

### Combining Options

* Display first N lines and bytes (last option takes effect)

```bash
head -n 10 -c 50 file.txt
# Shows first 50 bytes; -c overrides -n
```

* Verbose output for multiple files

```bash
head -v -n 3 file1.txt file2.txt
# Always prints filenames before content
```

---

## Notes & Best Practices

* Default behavior is first 10 lines.
* Use `-n` to control lines; use `-c` for bytes.
* For scripts, `head -n` is more portable than `head -c`.
* When processing multiple files, `-q` suppresses headers and `-v` forces them.
* Can be combined with other commands using pipes:

```bash
cat file.txt | head -n 20
# Shows first 20 lines from piped content
```

---

## Sources & Verification

Derived from `head --help` and `man head` on Ubuntu 22.04.
