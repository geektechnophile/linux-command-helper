# CUT — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **cut** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cut` — Description

`cut` is a command-line utility to extract sections from each line of input files or streams. It can operate on **bytes**, **characters**, or **fields** separated by delimiters.

---

## 2) Global Flags Examples & Explanation

* `-b, --bytes` : Select only these bytes

```bash
echo "hello" | cut -b 1-3
# Output: hel
```

* `-c, --characters` : Select only these characters

```bash
echo "world" | cut -c 2-4
# Output: orl
```

* `-d, --delimiter` : Use DELIM instead of tab for field separation

```bash
echo "a:b:c" | cut -d ":" -f 2
# Output: b
```

* `-f, --fields` : Select only these fields; requires -d

```bash
echo "1,2,3" | cut -d "," -f 1,3
# Output: 1,3
```

* `--complement` : Complement the selection

```bash
echo "abcdef" | cut -c 2-4 --complement
# Output: af
```

* `--output-delimiter` : Use STRING as output delimiter instead of input delimiter

```bash
echo "a:b:c" | cut -d ":" -f 1,3 --output-delimiter=";"
# Output: a;c
```

* `--help` : Display help information

```bash
cut --help
# Shows usage and options
```

* `--version` : Show version information

```bash
cut --version
# Shows cut version
```

---

## 3) Examples & Explanation

### Extracting by Bytes

```bash
echo "abcdef" | cut -b 2-4
# Output: bcd
```

### Extracting by Characters

```bash
echo "abcdef" | cut -c 3-5
# Output: cde
```

### Extracting by Fields

```bash
echo "apple,banana,cherry" | cut -d "," -f 2
# Output: banana
```

### Multiple Fields

```bash
echo "apple,banana,cherry" | cut -d "," -f 1,3
# Output: apple,cherry
```

### Complement Fields or Characters

```bash
echo "abcdef" | cut -c 2-4 --complement
# Output: af
```

```bash
echo "apple,banana,cherry" | cut -d "," -f 2 --complement
# Output: apple,cherry
```

### Changing Output Delimiter

```bash
echo "one:two:three" | cut -d ":" -f 1,3 --output-delimiter=";"
# Output: one;three
```

### Using `cut` with Files

```bash
cut -d "," -f 1 data.csv
# Extracts first column from CSV file
```

```bash
cut -c 1-5 filename.txt
# Extracts first 5 characters from each line
```

---

## Notes & Best Practices

* Use `-d` with `-f` for field extraction; default delimiter is tab.
* Use `--complement` to invert selection.
* Be careful with multibyte characters; `-b` may split them incorrectly.
* For CSV files, ensure correct delimiter is specified (`-d ","`).
* `cut` is line-oriented; does not handle multiline fields.
* Combine `cut` with `sort`, `uniq`, or `awk` for complex text processing.

---

## Sources & Verification

Derived from `cut --help` and `man cut` on Ubuntu 22.04.
