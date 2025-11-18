# BZIP2 — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **bzip2** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `bzip2` — Description

`bzip2` is a high-quality data compression program using the Burrows–Wheeler algorithm. It compresses files efficiently and produces `.bz2` files. It is commonly used for archival and backup purposes.

---

## 2) Global Flags Examples & Explanation

* `-d`, `--decompress` : Decompress a `.bz2` file

```bash
bzip2 -d file.bz2
# Decompresses file.bz2 to file
```

* `-k`, `--keep` : Keep original file after compression or decompression

```bash
bzip2 -k file.txt
# Creates file.txt.bz2 but keeps file.txt
```

* `-f`, `--force` : Force overwrite of output files

```bash
bzip2 -f file.txt
# Overwrites file.txt.bz2 if it exists
```

* `-z`, `--compress` : Compress the file (default behavior)

```bash
bzip2 -z file.txt
# Compresses file.txt to file.txt.bz2
```

* `-q`, `--quiet` : Suppress warnings

```bash
bzip2 -q file.txt
# Compresses quietly without messages
```

* `-v`, `--verbose` : Verbose output

```bash
bzip2 -v file.txt
# Shows compression ratio and details
```

* `-t`, `--test` : Test the integrity of a `.bz2` file

```bash
bzip2 -t file.txt.bz2
# Checks if file is valid
```

* `-1` to `-9` : Compression level (fastest to best compression)

```bash
bzip2 -9 file.txt
# Compresses with maximum compression
```

---

## 3) Subcommands Examples & Explanation

### File Compression

* Compress a file

```bash
bzip2 file.txt
# Compresses file.txt to file.txt.bz2 and removes original
```

* Compress with keeping original

```bash
bzip2 -k file.txt
# Keeps file.txt and creates file.txt.bz2
```

* Compress multiple files

```bash
bzip2 file1.txt file2.txt
# Compresses file1.txt and file2.txt individually
```

### File Decompression

* Decompress a file

```bash
bzip2 -d file.txt.bz2
# Decompresses to file.txt
```

* Decompress with keeping original

```bash
bzip2 -dk file.txt.bz2
# Keeps file.txt.bz2 and decompresses to file.txt
```

* Using `bunzip2` alias

```bash
bunzip2 file.txt.bz2
# Same as bzip2 -d
```

### Testing & Listing

* Test a `.bz2` file

```bash
bzip2 -t file.txt.bz2
# Verifies integrity of file
```

* Verbose compression info

```bash
bzip2 -v file.txt
# Shows compression ratio and statistics
```

---

## Notes & Best Practices

* Always verify compressed files with `-t` before deleting originals.
* Use `-k` if you want to retain the original uncompressed files.
* For large files, consider higher compression levels (`-9`) for smaller size.
* Combine with `tar` for archiving multiple files:

```bash
tar cf - folder/ | bzip2 > folder.tar.bz2
# Creates compressed tar archive
```

* Use `bunzip2` as a convenient alias for decompression.
* Avoid compressing already compressed files (like `.zip` or `.gz`) as it may increase size.

---

## Sources & Verification

Derived from `bzip2 --help` and `man bzip2` on Ubuntu 22.04.
