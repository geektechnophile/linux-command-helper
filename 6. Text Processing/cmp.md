# CMP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **cmp** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cmp` — Description

`cmp` (compare) is a command-line utility used to compare two files byte by byte. It reports the first difference found between files and can also suppress output to simply indicate whether files differ.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--print-bytes` : Print differing bytes

```bash
cmp -b file1.txt file2.txt
# Shows differing bytes with their positions
```

* `-i SKIP`, `--ignore-initial=SKIP` : Skip initial bytes in both files

```bash
cmp -i 5 file1.txt file2.txt
# Compares files starting from byte 6
```

* `-l`, `--verbose` : Print all differing bytes

```bash
cmp -l file1.txt file2.txt
# Lists all byte differences
```

* `-n LIMIT`, `--bytes=LIMIT` : Compare only first LIMIT bytes

```bash
cmp -n 100 file1.txt file2.txt
# Compares only first 100 bytes
```

* `-s`, `--quiet`, `--silent` : Suppress output; exit code indicates result

```bash
cmp -s file1.txt file2.txt
# No output; exit 0 if identical, 1 if different
```

* `--help` : Display help information

```bash
cmp --help
# Shows usage and flags
```

* `--version` : Show version information

```bash
cmp --version
# Displays cmp version
```

---

## 3) Usage Examples & Explanation

### Basic Comparison

```bash
cmp file1.txt file2.txt
# Reports first difference with byte and line number
```

### Compare with Byte Output

```bash
cmp -b file1.txt file2.txt
# Shows differing bytes in octal with position
```

### Compare Specific Range

```bash
cmp -n 50 file1.txt file2.txt
# Compares only first 50 bytes
```

### Skip Initial Bytes

```bash
cmp -i 10 file1.txt file2.txt
# Ignores first 10 bytes, then compares
```

### Silent Comparison (Exit Status Only)

```bash
cmp -s file1.txt file2.txt
# Exit code 0 = identical, 1 = different
```

### Comparing Binary Files

```bash
cmp image1.png image2.png
# Useful for binary or non-text files
```

---

## Notes & Best Practices

* Use `-s` when using `cmp` in scripts to check for file equality.
* `cmp` is more efficient than `diff` for large files when only the first difference matters.
* For detailed byte-by-byte analysis, combine `-l` or `-b`.
* Binary files comparison is safe; `cmp` does not require text encoding.

---

## Sources & Verification

Derived from `cmp --help` and `man cmp` on Ubuntu 22.04.
