# DIFFSTAT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **diffstat** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `diffstat` — Description

`diffstat` reads the output of `diff` and generates a histogram-like summary of changes in each file, showing the number of insertions, deletions, and modifications.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Display help message

```bash
diffstat --help
# Shows usage and available options
```

* `-V`, `--version` : Show version information

```bash
diffstat --version
# Displays diffstat version
```

* `-s`, `--summary` : Display summary only

```bash
diffstat -s diff.txt
# Shows only total insertions and deletions
```

* `-c`, `--compact-summary` : Compact summary format

```bash
diffstat -c diff.txt
# Provides concise summary of changes
```

* `-t`, `--total` : Show total number of changed files

```bash
diffstat -t diff.txt
# Displays count of files changed
```

* `-w`, `--width=N` : Set output width

```bash
diffstat -w 80 diff.txt
# Limits output width to 80 columns
```

* `-m`, `--merge` : Show merged output for multiple diffs

```bash
diffstat -m diff1.txt diff2.txt
# Merges multiple diff outputs
```

---

## 3) Subcommands Examples & Explanation

`diffstat` primarily works with diff output; subcommands are implemented via options/flags.

### Basic Usage

```bash
diff file1.txt file2.txt | diffstat
# Shows a histogram of changes between file1.txt and file2.txt
```

### With File Output

```bash
diff file1.txt file2.txt | diffstat > diff_summary.txt
# Saves summary into a file
```

### Compact Summary

```bash
diff file1.txt file2.txt | diffstat -c
# Shows concise change statistics
```

### Show Total Changes Only

```bash
diff file1.txt file2.txt | diffstat -t
# Outputs only total files changed
```

### Custom Width Display

```bash
diff file1.txt file2.txt | diffstat -w 100
# Adjusts histogram width to 100 columns
```

### Merge Multiple Diff Outputs

```bash
diff file1.txt file2.txt > diff1.txt
diff file3.txt file4.txt > diff2.txt
diffstat -m diff1.txt diff2.txt
# Combines multiple diffs into a single summary
```

---

## Notes & Best Practices

* Pipe `diff` output directly into `diffstat`.
* Use `-w` to adjust for terminal width or file formatting needs.
* `-c` and `-s` are useful for automated reporting.
* For large projects, consider merging multiple diff outputs before summarizing.
* Works with unified (`diff -u`) or normal diff formats.
* Best for quickly visualizing file changes in patches, commits, or releases.

---

## Sources & Verification

Derived from `diffstat --help` and `man diffstat` on Ubuntu 22.04.
