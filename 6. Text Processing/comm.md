# COMM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **comm** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `comm` — Description

`comm` is a Unix command used to compare two **sorted files line by line**. It outputs three columns:

1. Lines unique to the first file
2. Lines unique to the second file
3. Lines common to both files

Files must be sorted; otherwise, the output may be incorrect.

---

## 2) Global Flags Examples & Explanation

* `-1` : Suppress column 1 (lines unique to first file)

```bash
comm -1 file1.txt file2.txt
# Shows only lines unique to second file and common lines
```

* `-2` : Suppress column 2 (lines unique to second file)

```bash
comm -2 file1.txt file2.txt
# Shows only lines unique to first file and common lines
```

* `-3` : Suppress column 3 (lines common to both files)

```bash
comm -3 file1.txt file2.txt
# Shows only lines unique to first and second files
```

* `--check-order` : Check if files are sorted; print warning if not

```bash
comm --check-order file1.txt file2.txt
# Verifies if files are sorted
```

* `-i` : Ignore case differences (if supported)

```bash
comm -i file1.txt file2.txt
# Compares ignoring letter case
```

---

## 3) Examples & Explanation

### Basic Comparison

```bash
comm file1.txt file2.txt
# Output three columns: unique to file1, unique to file2, common lines
```

### Suppress Column Output

```bash
comm -12 file1.txt file2.txt
# Shows only lines common to both files (suppress columns 1 & 2)
```

```bash
comm -23 file1.txt file2.txt
# Shows only lines unique to file2
```

### Piping with Other Commands

```bash
sort file1.txt > file1_sorted.txt
sort file2.txt > file2_sorted.txt
comm file1_sorted.txt file2_sorted.txt
# Always sort files before using comm
```

```bash
comm -13 <(sort file1.txt) <(sort file2.txt)
# Shows lines unique to file2 using process substitution
```

---

## Notes & Best Practices

* Always **sort files** before using `comm` to ensure accurate results.
* Use column suppression (`-1`, `-2`, `-3`) to filter desired output.
* Can be combined with `grep`, `awk`, or `sort` for advanced filtering.
* Useful for detecting duplicates, differences, or intersections between datasets.
* Supports both text and numerical files as long as they are sorted consistently.

---

## Sources & Verification

Derived from `comm --help` and `man comm` on Ubuntu 22.04.
