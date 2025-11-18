# DIFF — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **diff** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `diff` — Description

`diff` is a command-line utility that compares files line by line. It outputs the differences between two files or directories, which is useful for patch creation, version control, and debugging.

---

## 2) Global Flags Examples & Explanation

* `-u`, `--unified` : Show differences in unified format

```bash
diff -u file1.txt file2.txt
# Displays differences with context lines
```

* `-c`, `--context` : Show differences with context

```bash
diff -c file1.txt file2.txt
# Shows differences with surrounding lines
```

* `-i`, `--ignore-case` : Ignore case differences

```bash
diff -i file1.txt file2.txt
# Treats uppercase and lowercase as equal
```

* `-w`, `--ignore-all-space` : Ignore all whitespace

```bash
diff -w file1.txt file2.txt
# Ignores spaces and tabs differences
```

* `-b`, `--ignore-space-change` : Ignore changes in amount of whitespace

```bash
diff -b file1.txt file2.txt
# Treats multiple spaces as equal to single space
```

* `-B`, `--ignore-blank-lines` : Ignore blank lines

```bash
diff -B file1.txt file2.txt
# Skips empty lines during comparison
```

* `--brief` : Only report if files differ

```bash
diff --brief file1.txt file2.txt
# Outputs only if files are different
```

* `--report-identical-files` : Report when files are identical

```bash
diff --report-identical-files file1.txt file2.txt
# Prints message if files are identical
```

* `-r`, `--recursive` : Recursively compare directories

```bash
diff -r dir1 dir2
# Compares files in directories recursively
```

* `--side-by-side` : Show differences in two columns

```bash
diff --side-by-side file1.txt file2.txt
# Displays files side by side for easy comparison
```

---

## 3) Subcommands Examples & Explanation

### File Comparison

* Basic diff

```bash
diff file1.txt file2.txt
# Compares two files and outputs line differences
```

* Ignore whitespace

```bash
diff -w file1.txt file2.txt
# Compares files ignoring all whitespace differences
```

* Unified format (recommended for patches)

```bash
diff -u file1.txt file2.txt > changes.patch
# Creates patch file with unified diff format
```

* Context format

```bash
diff -c file1.txt file2.txt
# Shows differences with context lines around changes
```

* Case-insensitive comparison

```bash
diff -i file1.txt file2.txt
# Ignores case differences between files
```

### Directory Comparison

* Recursive comparison

```bash
diff -r dir1 dir2
# Compares all files within two directories recursively
```

* Only report differences

```bash
diff -rq dir1 dir2
# Reports files that differ or exist only in one directory
```

### Side-by-Side Comparison

```bash
diff --side-by-side file1.txt file2.txt
# Displays files in two columns for easier visual comparison
```

* With width limit

```bash
diff --side-by-side --width=80 file1.txt file2.txt
# Limits output width to 80 characters per line
```

---

## Notes & Best Practices

* Use `-u` for patch creation; it’s widely used in version control systems.
* Combine `-r` with `-q` to quickly identify differing files in directories.
* Use `--side-by-side` for visual inspection of small files.
* Use `diff -i` or `diff -w` when formatting differences are irrelevant.
* Redirect output to a file when generating patches: `diff -u old new > patch.diff`.
* For binary files, consider `cmp` instead of `diff`.

---

## Sources & Verification

Derived from `diff --help`, `man diff`, and Ubuntu 22.04 official documentation.
