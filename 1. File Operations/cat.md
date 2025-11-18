# CAT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **cat** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cat` — Description

`cat` (short for **concatenate**) is a standard Linux command used to read, display, and combine text files. It can also create new files and append content.

---

## 2) Global Flags Examples & Explanation

* `-A`, `--show-all` : Show all characters, including non-printing

```bash
cat -A file.txt
# Displays file with non-printing characters visible
```

* `-b`, `--number-nonblank` : Number non-empty lines

```bash
cat -b file.txt
# Adds line numbers only to non-blank lines
```

* `-E`, `--show-ends` : Display `$` at end of each line

```bash
cat -E file.txt
# Marks line endings with $
```

* `-n`, `--number` : Number all lines

```bash
cat -n file.txt
# Adds line numbers to all lines
```

* `-s`, `--squeeze-blank` : Squeeze multiple blank lines

```bash
cat -s file.txt
# Replaces consecutive blank lines with single blank line
```

* `-T`, `--show-tabs` : Display tabs as `^I`

```bash
cat -T file.txt
# Shows tab characters explicitly
```

* `-v`, `--show-nonprinting` : Show non-printing characters

```bash
cat -v file.txt
# Makes non-printing characters visible
```

---

## 3) Subcommands / Use Cases Examples & Explanation

### Display File Content

* Simple file display

```bash
cat file.txt
# Outputs content of file.txt to terminal
```

* Display multiple files

```bash
cat file1.txt file2.txt
# Concatenates file1.txt and file2.txt and displays combined content
```

### File Creation & Appending

* Create a new file

```bash
cat > newfile.txt
# Accepts input from terminal and saves to newfile.txt (Ctrl+D to exit)
```

* Append to an existing file

```bash
cat >> existingfile.txt
# Adds input to existingfile.txt without overwriting
```

### Combine Files

* Concatenate multiple files into one

```bash
cat file1.txt file2.txt > combined.txt
# Combines file1.txt and file2.txt into combined.txt
```

* Append multiple files to existing file

```bash
cat file3.txt >> combined.txt
# Appends file3.txt content to combined.txt
```

### Display with Line Numbers / Formatting

* Show all lines with numbers

```bash
cat -n file.txt
# Numbers every line
```

* Show non-empty lines with numbers

```bash
cat -b file.txt
# Numbers only non-blank lines
```

* Show line endings

```bash
cat -E file.txt
# Adds $ at end of each line
```

* Squeeze multiple blank lines

```bash
cat -s file.txt
# Collapses consecutive blank lines into one
```

---

## Notes & Best Practices

* Use `cat` to quickly view small to medium-sized files; use `less` or `more` for very large files.
* Combine `cat` with redirection operators (`>`, `>>`) to create or append files.
* For debugging non-printing characters, combine `-vET` flags: `cat -vET file.txt`.
* Avoid using `cat` in pipelines unnecessarily; `grep file.txt` can often read files directly.

---

## Sources & Verification

Derived from `cat --help` and `man cat` on Ubuntu 22.04.
