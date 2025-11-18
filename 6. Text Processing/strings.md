# **STRINGS — Exhaustive Command & Flags Reference**

Complete subcommands, flags, examples, and short explanations for **strings** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## **1) `strings` — Description**

`strings` is a GNU binary-utilities tool used to extract **readable text strings** from binary files.
It scans files for printable character sequences and outputs them, useful for reverse engineering, debugging, and inspecting executable content.

---

## **2) Global Flags Examples & Explanation**

### **Basic Options**

* `-n <length>`, `--bytes=<length>` : Minimum string length to display

```bash
strings -n 8 a.out
# Show only strings at least 8 characters long
```

* `-t <format>` : Print offset before each string
  Formats: `d` (decimal), `o` (octal), `x` (hex), `d` (decimal)

```bash
strings -t x malware.bin
# Show offsets in hexadecimal
```

* `-e <encoding>` : Scan for specific character encoding
  Encodings: `s` (single-byte, default), `S` (16-bit), `b` (big-endian), `l` (little-endian)

```bash
strings -e S dump.bin
# Extract UTF-16 encoded strings
```

* `-f`, `--print-file-name` : Print filename before each string

```bash
strings -f *.so
# Useful when scanning multiple files
```

* `--help` : Display help

```bash
strings --help
```

* `--version` : Show version information

```bash
strings --version
```

---

## **3) Subcommands Examples & Explanation**

### **Binary File Analysis**

* Extract readable strings from a binary

```bash
strings a.out
# Lists printable ASCII strings found inside the binary
```

* Extract strings from multiple files

```bash
strings file1 file2 file3
# Prints detected strings for all files
```

### **Offset Reporting**

* Show offsets in decimal

```bash
strings -t d program.bin
# Displays decimal byte offsets of strings
```

* Show offsets in hex

```bash
strings -t x malware.exe
# Helps reverse-engineers map strings to memory locations
```

### **Encoding Selection**

* Extract UTF-16 strings (common in Windows executables)

```bash
strings -e l windows.dll
# Extract little-endian UTF-16 strings
```

### **File Name Printing**

* Scan entire directory of binaries

```bash
strings -f /usr/bin/*
# Prints filename prefix for each result
```

### **Define Minimum Length**

* Show only long strings

```bash
strings -n 12 custom_firmware.bin
# Useful for configuration or password extraction from embedded firmware
```

---

## **4) Advanced Usage Examples**

### **Search inside strings output**

* Pipe through grep to find keywords

```bash
strings server.bin | grep -i "api"
# Finds API keys or URLs embedded in binary
```

### **Extract strings from ELF sections**

* Works via piping through `objdump`

```bash
objdump -s -j .rodata app.elf | strings
# Focus on read-only data section
```

### **Analyze packed or obfuscated binaries**

```bash
strings -n 4 -t x packed.bin | grep -E "http|\.com"
# Reveals hidden URLs, C2 servers in malware
```

---

## **Notes & Best Practices**

* Increase minimum length (`-n`) to reduce noise.
* Use encoding options when analyzing Windows or mobile binaries.
* Pipe output to `grep`, `sed`, or `awk` for filtering.
* Combine offsets with hex format (`-t x`) for reverse engineering.
* Useful for spotting embedded config, API keys, URLs, hidden messages.
* Not reliable for heavily obfuscated or encrypted binaries—use in combination with `objdump`, `radare2`, or `ghidra`.

---

## **Sources & Verification**

Derived from `strings --help` and `man strings` on Ubuntu 22.04.
