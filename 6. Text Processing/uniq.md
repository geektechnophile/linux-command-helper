# UNIQ — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **uniq** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `uniq` — Description

`uniq` filters out adjacent duplicate lines from input. It is commonly used with `sort` to remove all duplicates, count occurrences, or extract unique/non-unique lines.

---

## 2) Global Flags, Examples & Explanation

### *Basic Syntax*

```
uniq [OPTION]... [INPUT] [OUTPUT]
```

### Flags

* `-c`, `--count` : Prefix lines by the number of occurrences

```bash
uniq -c names.txt
# Shows each line with its count
```

* `-d`, `--repeated` : Print only duplicate lines

```bash
uniq -d names.txt
# Displays only repeated lines (once per group)
```

* `-u`, `--unique` : Print only unique (non-repeated) lines

```bash
uniq -u names.txt
# Shows lines that appear exactly once
```

* `-f N`, `--skip-fields=N` : Skip first N fields before comparing

```bash
uniq -f 1 data.txt
# Ignores first field for duplicate comparison
```

* `-s N`, `--skip-chars=N` : Skip first N characters before comparing

```bash
uniq -s 3 words.txt
# Ignores first 3 characters when checking duplicates
```

* `-w N`, `--check-chars=N` : Compare only first N characters

```bash
uniq -w 5 data.txt
# Compares only first 5 characters
```

* `-i`, `--ignore-case` : Ignore case differences

```bash
uniq -i input.txt
# Treats "Hello" and "hello" as duplicates
```

* `--zero-terminated` : Use NUL terminator instead of newline

```bash
uniq --zero-terminated input.txt
# Useful when processing filenames with newline characters
```

---

## 3) Subcommands Examples & Explanation

### Filtering Adjacent Duplicates

*Remove duplicates from a sorted file*

```bash
sort names.txt | uniq
# Removes repeated adjacent lines
```

### Full Duplicate Removal

```bash
sort names.txt | uniq > unique.txt
# Produces completely unique list
```

### Count Duplicate Occurrences

```bash
sort names.txt | uniq -c | sort -nr
# Counts, then sorts by highest count
```

### Show Only Duplicated Lines

```bash
uniq -d sorted.txt
# Prints only lines that appear more than once
```

### Show Only Unique Lines (Non-Repeating)

```bash
uniq -u sorted.txt
# Shows lines occurring only once
```

### Skip Fields and Characters

```bash
uniq -f 2 -s 1 data.txt
# Skips first 2 fields + 1 char when comparing
```

### Compare Only Limited Characters

```bash
uniq -w 4 list.txt
# Compares only first 4 characters
```

### Case-Insensitive Duplicate Removal

```bash
sort input.txt | uniq -i
# Ignores case while comparing
```

---

## Notes & Best Practices

* `uniq` works only on **adjacent** duplicate lines. Use `sort` before `uniq` for global duplicate removal.
* `uniq -c` is helpful for analytics and frequency counting.
* Use `uniq -d` carefully — it prints each duplicated sequence once, not all occurrences.
* Field and character skipping is useful in logs, CSVs, timestamped outputs.
* Avoid using uniq on unsorted data if you want complete duplicate elimination.

---

## Sources & Verification

Derived from `uniq --help` and `man uniq` on Ubuntu 22.04.
