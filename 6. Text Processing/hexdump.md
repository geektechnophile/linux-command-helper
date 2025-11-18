# HEXDUMP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **hexdump** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `hexdump` — Description

`hexdump` is a command-line utility to display file contents in hexadecimal, decimal, octal, or character formats. It is useful for debugging binary files, inspecting memory dumps, or analyzing raw data.

---

## 2) Global Flags Examples & Explanation

* `-C` : Canonical hex+ASCII display

```bash
hexdump -C file.bin
# Displays hex bytes alongside ASCII characters
```

* `-c` : Character display

```bash
hexdump -c file.bin
# Prints bytes as printable characters or escape sequences
```

* `-b` : Byte (octal) display

```bash
hexdump -b file.bin
# Shows bytes in octal format
```

* `-e` : Format string

```bash
hexdump -e '16/1 "%02X " "\n"' file.bin
# Custom output: 16 bytes per line in hex
```

* `-n` : Limit number of bytes

```bash
hexdump -n 32 -C file.bin
# Displays first 32 bytes only
```

* `-s` : Skip bytes

```bash
hexdump -s 16 -C file.bin
# Skips first 16 bytes before displaying
```

* `-v` : Disable repetition suppression

```bash
hexdump -v -C file.bin
# Shows all lines even if repeated
```

* `--help` : Display help

```bash
hexdump --help
# Shows available options and usage
```

* `--version` : Show version

```bash
hexdump --version
# Displays hexdump version
```

---

## 3) Subcommands / Usage Examples & Explanation

### Basic Hex Display

```bash
hexdump file.bin
# Default hex and offset output
```

### Canonical Display (Hex + ASCII)

```bash
hexdump -C file.bin
# Shows offset, hex bytes, and ASCII characters
```

### Display Only Characters

```bash
hexdump -c file.bin
# Shows printable characters and escape sequences
```

### Custom Format Output

```bash
hexdump -e '8/1 "%02X " "\n"' file.bin
# Prints 8 bytes per line in two-digit hex
```

### Skip Bytes and Limit Output

```bash
hexdump -s 16 -n 64 -C file.bin
# Skips 16 bytes, then shows next 64 bytes
```

### Viewing Binary File Repeated Patterns

```bash
hexdump -v -C file.bin
# Shows all lines including repeated ones
```

### Pipelines / Integration

```bash
cat file.bin | hexdump -C
# View file content in hex without writing to disk
```

```bash
dd if=/dev/sda bs=512 count=1 | hexdump -C
# Show first sector of a disk in hex
```

---

## Notes & Best Practices

* Use `-C` for combined hex+ASCII readability.
* Use `-e` for precise formatting when analyzing binary protocols or memory dumps.
* Combine `-s` and `-n` to inspect specific regions of large files.
* `-v` ensures no repeated lines are skipped.
* Can be used with `dd`, `cat`, or `ssh` to analyze remote or raw binary data.
* Always check file permissions when reading devices or system binaries.

---

## Sources & Verification

Derived from `hexdump --help`, `man hexdump`, and Ubuntu 22.04 system documentation.
