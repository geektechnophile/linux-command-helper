# XXD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **xxd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `xxd` — Description

`xxd` is a utility to create a **hex dump** from a binary file or standard input. It can also **reverse** a hex dump back into the original binary format. Commonly used for debugging, reverse engineering, binary inspection, and patching.

---

## 2) Global Flags Examples & Explanation

* `-ps`, `-psu` : Output in plain continuous hex style

```bash
xxd -ps file.bin
# Prints hex bytes continuously without ASCII column
```

* `-r` : Reverse hex dump to binary

```bash
xxd -r dump.hex out.bin
# Converts hex dump back to binary file
```

* `-c <cols>` : Number of octets per line (default: 16)

```bash
xxd -c 32 file.bin
# Prints 32 bytes per dump line
```

* `-g <n>` : Group bytes by n bytes

```bash
xxd -g 2 file.bin
# Prints hex grouped in 2-byte pairs
```

* `-l <len>` : Limit output length

```bash
xxd -l 100 file.bin
# Show only first 100 bytes
```

* `-s <offset>` : Skip bytes before dumping

```bash
xxd -s 0x100 file.bin
# Start dump from offset 0x100
```

* `-u` : Uppercase hex output

```bash
xxd -u file.bin
# Hex values printed in uppercase
```

* `-i` : Output in C include format (C array)

```bash
xxd -i image.png
# Prints a C-style unsigned char array declaration
```

---

## 3) Subcommands Examples & Explanation

### Hex Dump Generation

* Basic dump

```bash
xxd file.bin
# Generates classic hex dump with ASCII preview
```

* Dump from stdin

```bash
echo "hello" | xxd
# Creates hex dump from piped input
```

* Dump with custom columns

```bash
xxd -c 8 file.bin
# Each line shows 8 bytes
```

* Dump range

```bash
xxd -s 512 -l 128 file.bin
# Dump 128 bytes starting from byte 512
```

* Grouping bytes

```bash
xxd -g 4 file.bin
# Group by 4 bytes per hex cluster
```

---

### Reversing (Hex → Binary)

* Reverse hex dump to binary

```bash
xxd -r dump.hex output.bin
# Restores original binary
```

* Reverse plain-style hex

```bash
xxd -r -ps hex.txt out.bin
# Reverse from plain hex stream
```

---

### C-Style Array Export

* Convert binary to C include file

```bash
xxd -i logo.bin > logo.h
# Output C array for embed in C code
```

---

### Special Formats

* PostScript style (`-ps`)

```bash
xxd -ps file.bin
# Prints hex in continuous stream
```

* Sparse hexdump (`-E`)

```bash
xxd -E file.bin
# Shows only non-zero lines (sparse mode)
```

---

## Notes & Best Practices

* Use `xxd -r -ps` for clean binary patching pipelines.
* Combine `-s` and `-l` to inspect specific binary regions.
* Use uppercase output (`-u`) when working with firmware patching tools requiring uppercase hex.
* Always verify reversed binary integrity using checksums (e.g., `sha256sum`).
* `-i` is useful for embedding resources in C programs.
* Grouping with `-g` improves readability for structured binary formats.

---

## Sources & Verification

Derived from `xxd --help` and `man xxd` on Ubuntu 22.04.
