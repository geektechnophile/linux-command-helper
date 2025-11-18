# **SORT — Exhaustive Command & Flags Reference**

Complete subcommands, flags, examples, and short explanations for **sort** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `sort` — Description

`sort` is a GNU coreutils command used to sort lines of text files or input streams. It supports sorting numerically, alphabetically, by field, randomly, in reverse, and more. It can output to files, handle huge datasets with temporary files, and perform locale-aware or byte-wise sorting.

---

## 2) Global Flags Examples & Explanation

* `-r`, `--reverse` : Reverse the sorting order

```bash
sort -r names.txt
# Sorts lines in descending order
```

* `-n`, `--numeric-sort` : Sort numerically

```bash
sort -n scores.txt
# Sorts based on numeric values, not lexicographically
```

* `-k`, `--key` : Sort by specific field

```bash
sort -k2,2 employees.txt
# Sorts using only the second column as key
```

* `-t`, `--field-separator` : Define custom delimiter

```bash
sort -t ',' -k3,3 data.csv
# Sorts CSV file on column 3
```

* `-h`, `--human-numeric-sort` : Sort human-readable sizes (1K 2M 3G)

```bash
sort -h sizes.txt
# Accurate sorting of human-readable file sizes
```

* `-f`, `--ignore-case` : Case-insensitive sort

```bash
sort -f names.txt
# 'Apple' and 'apple' treated equally
```

* `-u`, `--unique` : Output only unique lines

```bash
sort -u words.txt
# Removes duplicates while sorting
```

* `-o`, `--output` : Write output to file

```bash
sort -o sorted.txt unsorted.txt
# Saves result directly to sorted.txt
```

* `-V`, `--version-sort` : Natural version sorting

```bash
sort -V versions.txt
# Correctly sorts version numbers like 1.2.9 < 1.10.2
```

* `-b`, `--ignore-leading-blanks` : Ignore leading spaces

```bash
sort -b data.txt
# Sorting unaffected by leading whitespace
```

* `--random-sort`, `-R` : Randomize output lines

```bash
sort -R list.txt
# Random order output
```

* `--parallel=N` : Set number of parallel sorting threads

```bash
sort --parallel=4 bigfile.txt
# Multi-threaded sorting
```

* `--temporary-directory=DIR` : Use custom temp folder

```bash
sort --temporary-directory=/tmp/sorttmp largefile.txt
# Helps when sorting very large data
```

---

## 3) Subcommands Examples & Explanation

*(Note: `sort` is a standalone command and does not have subcommands like Docker does.
Below are categorized usage patterns.)*

### Basic Sorting

* Sort alphabetically

```bash
sort file.txt
# Default lexicographical sort
```

* Sort in reverse

```bash
sort -r file.txt
# Descending order
```

### Numeric Sorting

* Basic numeric sort

```bash
sort -n numbers.txt
# 2 < 10 < 100
```

* Numeric descending

```bash
sort -nr numbers.txt
# 100 > 10 > 2
```

### Field-Based Sorting

* Sort by second column (space-separated)

```bash
sort -k2,2 persons.txt
# Uses second field only
```

* Using custom delimiter

```bash
sort -t ':' -k1,1 passwdfile
# Sorts by first field in colon-separated file
```

* Multiple keys

```bash
sort -k3,3 -k2,2 file.txt
# Primary: field3; Secondary: field2
```

### Unique & Duplicate Handling

* Unique sorted output

```bash
sort -u file.txt
# Removes duplicate lines
```

* Show only duplicates

```bash
sort file.txt | uniq -d
# Prints repeated lines
```

### Human & Version Sort

* Human sort

```bash
sort -h disk_usage.txt
# Correctly sorts 10K < 2M < 1G
```

* Version sort

```bash
sort -V app_versions.txt
# Correct ordering for semantic versions
```

### Random & Stable Sorting

* Randomize output

```bash
sort -R list.txt
# Produces randomized ordering
```

* Stable sort (preserves order of equal keys)

```bash
sort --stable file.txt
# Useful for multi-key sorts
```

---

## Notes & Best Practices

* Use `-k start,end` for precise field sorting.
* Use `-t` to handle CSV, TSV, or custom separators.
* `-h` is best for human-readable disk size lists.
* For performance on huge files:

  * Use `--parallel`
  * Use `--temporary-directory`
* Use pipelines for filtering:

```bash
grep "error" logs.txt | sort -u
```

* Version sorting (`-V`) is crucial for package lists.
* Use `sort -u` instead of `sort | uniq` for faster performance.

---

## Sources & Verification

Derived from `sort --help`, `man sort` on Ubuntu 22.04, and GNU coreutils documentation.
