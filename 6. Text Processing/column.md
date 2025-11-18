# COLUMN — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **column** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `column` — Description

The `column` command formats its input into multiple columns. It reads input from standard input or files, aligns text in columns, and can produce pretty, tabular output.

---

## 2) Global Flags Examples & Explanation

* `-c, --columns <number>` : Specify output width (number of characters)

```bash
column -c 50 file.txt
# Formats columns to fit within 50 characters width
```

* `-t` : Create a table by determining the number of columns automatically

```bash
column -t file.txt
# Aligns columns and adds spacing to form a table
```

* `-s, --separator <string>` : Use a custom column delimiter

```bash
column -s, -t data.csv
# Splits data on ',' and aligns into a table
```

* `-x` : Fill columns before filling rows

```bash
column -x file.txt
# Fills output column-wise instead of row-wise
```

* `-o, --output-separator <string>` : Use a custom output separator

```bash
column -o "|" -t data.txt
# Aligns columns and uses '|' between columns
```

---

## 3) Examples & Explanation

### Basic Formatting

```bash
cat file.txt | column
# Formats text into columns using default spacing
```

### Table Creation

```bash
column -t file.txt
# Auto-formats whitespace-separated data into aligned columns
```

### CSV or Custom Separator

```bash
column -s "," -t data.csv
# Uses ',' as input separator and outputs a formatted table
```

### Custom Output Separator

```bash
column -t -o " | " data.txt
# Aligns columns with ' | ' as separator
```

### Column-wise Filling

```bash
column -x file.txt
# Fills output in columns first before moving to the next row
```

### Combining Options

```bash
column -s ":" -t -o " | " data.txt
# Splits on ':', formats as table, outputs ' | ' as separator
```

---

## Notes & Best Practices

* Use `-t` for quick table formatting.
* For CSV or custom-delimited files, always use `-s` with the delimiter.
* Use `-o` to change output separators for better readability.
* Combine `-x` when column-wise filling is needed instead of row-wise.
* `column` is best for simple columnar alignment; for complex tables, consider `awk` or `printf`.

---

## Sources & Verification

Derived from `column --help` and `man column` on Ubuntu 22.04.
