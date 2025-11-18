# PR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **pr** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `pr` — Description

The `pr` command is used to format text files for printing. It can paginate files, add headers, line numbers, columns, and control page width and length. It is commonly used to prepare text for printed output or standardized reports.

---

## 2) Global Flags Examples & Explanation

* `-h, --header=HEADER` : Set a custom header for each page

```bash
pr -h "Monthly Report" report.txt
# Adds "Monthly Report" at the top of each page
```

* `-d, --double-space` : Double space the output

```bash
pr -d report.txt
# Prints text with double spacing
```

* `-l, --length=N` : Set page length (default 66 lines)

```bash
pr -l 50 report.txt
# Limits each page to 50 lines
```

* `-w, --width=N` : Set page width (default 72 columns)

```bash
pr -w 100 report.txt
# Sets page width to 100 characters
```

* `-n, --number-lines` : Number lines on each page

```bash
pr -n report.txt
# Adds line numbers to output
```

* `-t, --omit-header` : Do not print headers and footers

```bash
pr -t report.txt
# Outputs text without headers
```

* `-o, --indent=N` : Indent text by N spaces

```bash
pr -o 5 report.txt
# Indents text 5 spaces from left margin
```

* `-m, --merge` : Merge multiple files side by side

```bash
pr -m file1.txt file2.txt
# Prints files in parallel columns
```

* `-s, --separator=CHAR` : Specify column separator when merging files

```bash
pr -m -s":" file1.txt file2.txt
# Uses ":" as separator between columns
```

---

## 3) Subcommands / Usage Examples & Explanation

### Basic Pagination

```bash
pr report.txt
# Default output: single column, 72 chars wide, 66 lines per page, header shows date and filename
```

### Custom Header and Line Numbers

```bash
pr -h "Weekly Status" -n report.txt
# Prints report with custom header and numbered lines
```

### Double Spacing and Page Length

```bash
pr -d -l 40 report.txt
# Outputs double-spaced text, 40 lines per page
```

### Multi-column Merge

```bash
pr -m file1.txt file2.txt file3.txt
# Prints three files side by side in columns
```

### Column Separator in Merged Output

```bash
pr -m -s" | " file1.txt file2.txt
# Prints two files side by side separated by " | "
```

### Suppress Headers

```bash
pr -t report.txt
# Prints text without headers and footers
```

---

## Notes & Best Practices

* Use `pr` when preparing plain text files for printing or reports.
* Combine `-h`, `-l`, `-w` to customize headers, page length, and width.
* Use `-m` with `-s` for aligned multi-column printing.
* For scripts, `pr` output can be piped to `lpr` for sending to a printer:

```bash
pr report.txt | lpr
```

* Avoid merging very wide files unless using `-w` to adjust page width.

---

## Sources & Verification

Derived from `pr --help` and `man pr` on Ubuntu 22.04.
