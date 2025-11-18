# AWK — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **awk** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `awk` — Description

`awk` is a versatile text-processing tool used for pattern scanning, data extraction, and reporting. It reads input line by line, splits it into fields, and allows manipulation with built-in or user-defined operations.

---

## 2) Global Flags Examples & Explanation

* `-F fs` : Specify field separator

```bash
awk -F":" '{print $1}' /etc/passwd
# Uses ':' as delimiter and prints first field
```

* `-v var=value` : Assign variable before execution

```bash
awk -v threshold=100 '$3 > threshold {print $1, $3}' file.txt
# Uses variable 'threshold' in condition
```

* `-f file` : Execute awk program from file

```bash
awk -f script.awk data.txt
# Runs awk commands from script.awk on data.txt
```

* `--version` : Show awk version

```bash
awk --version
# Displays version of awk
```

* `-W compat` : Compatibility mode

```bash
awk -W compat '{print $1}' file.txt
# Enables POSIX compatibility
```

---

## 3) Subcommands / Usage Examples & Explanation

### Basic Text Processing

* Print specific field

```bash
awk '{print $2}' file.txt
# Prints second field of each line
```

* Print lines matching a pattern

```bash
awk '/error/ {print $0}' logfile.txt
# Prints lines containing 'error'
```

* Field-based condition

```bash
awk '$3 > 50 {print $1, $3}' scores.txt
# Prints first and third field if third field > 50
```

### BEGIN / END Blocks

* `BEGIN` block executes before input

```bash
awk 'BEGIN {print "Start Processing"} {print $1} END {print "Done"}' file.txt
# Prints messages before and after processing lines
```

* `END` block executes after input

```bash
awk '{sum+=$2} END {print sum}' file.txt
# Sums second field across all lines
```

### Field Separator & Output

* Using custom input separator

```bash
awk -F"," '{print $1, $3}' data.csv
# Comma-separated fields: prints 1st and 3rd field
```

* Using custom output separator

```bash
awk 'BEGIN {OFS="-"} {print $1,$2}' file.txt
# Output fields separated by '-'
```

### Arithmetic & String Operations

* Perform calculations

```bash
awk '{total=$2+$3; print $1, total}' data.txt
# Adds 2nd and 3rd fields, prints with 1st field
```

* String concatenation

```bash
awk '{print $1 $2}' file.txt
# Concatenates first and second field
```

### Built-in Functions

* Length function

```bash
awk '{print length($0)}' file.txt
# Prints length of each line
```

* Substring extraction

```bash
awk '{print substr($1,1,3)}' file.txt
# Prints first 3 characters of first field
```

* Pattern matching

```bash
awk '$1 ~ /^user/' file.txt
# Lines where first field starts with 'user'
```

---

## Notes & Best Practices

* Use `-F` for correct field separation.
* Combine `BEGIN` and `END` for setup and summary tasks.
* Use variables via `-v` to keep scripts dynamic.
* Regular expressions allow flexible pattern matching.
* Always test scripts on sample input before processing large files.
* Use `{print $0}` to output entire line when needed.
* Modularize awk commands into scripts (`-f`) for reusability.

---

## Sources & Verification

Derived from `awk --help`, `man awk`, and GNU Awk User Guide on Ubuntu 22.04.
