# GZIP — Exhaustive Command & Flags Reference

Complete flags, options, and examples for **gzip** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `gzip` — Description

`gzip` is a command-line utility for file compression and decompression. It reduces file size using the DEFLATE algorithm, creating `.gz` files. It supports single and multiple files, streaming, and integration with other commands.

---

## 2) Global Flags Examples & Explanation

* `-c`, `--stdout`, `--to-stdout` : Write output to standard output

```bash
gzip -c file.txt > file.txt.gz
# Compress file.txt and write output to stdout
```

* `-d`, `--decompress`, `--uncompress` : Decompress file

```bash
gzip -d file.txt.gz
# Decompress file.txt.gz to file.txt
```

* `-f`, `--force` : Force overwrite of existing files

```bash
gzip -f file.txt
# Compress file.txt even if file.txt.gz exists
```

* `-k`, `--keep` : Keep original file

```bash
gzip -k file.txt
# Compress file.txt but keep original
```

* `-l`, `--list` : List compressed file details

```bash
gzip -l file.txt.gz
# Shows compression ratio and size
```

* `-q`, `--quiet` : Suppress warnings

```bash
gzip -q file.txt
# Compress quietly without messages
```

* `-r`, `--recursive` : Compress directories recursively

```bash
gzip -r myfolder
# Compress all files inside myfolder
```

* `-t`, `--test` : Test integrity of compressed file

```bash
gzip -t file.txt.gz
# Checks if file.txt.gz is valid
```

* `-v`, `--verbose` : Display compression info

```bash
gzip -v file.txt
# Shows compression ratio and progress
```

* `-1` to `-9` : Set compression level (1 fastest, 9 best)

```bash
gzip -9 file.txt
# Compress file.txt with maximum compression
```

---

## 3) Subcommands Examples & Explanation

### Compressing Files

* Basic compression

```bash
gzip file.txt
# Compress file.txt to file.txt.gz
```

* Compress multiple files

```bash
gzip file1.txt file2.txt
# Creates file1.txt.gz and file2.txt.gz
```

* Compress and write to stdout

```bash
gzip -c file.txt > archive.gz
# Allows piping or redirection
```

### Decompressing Files

* Decompress to original file

```bash
gzip -d file.txt.gz
# Restores original file.txt
```

* Decompress to stdout

```bash
gzip -dc file.txt.gz > file.txt
# Decompress without removing .gz
```

* Using gunzip (alias)

```bash
gunzip file.txt.gz
# Equivalent to gzip -d file.txt.gz
```

### Listing & Testing

* List file info

```bash
gzip -l file.txt.gz
# Displays original size, compressed size, ratio
```

* Test compressed file integrity

```bash
gzip -t file.txt.gz
# Returns 0 if valid, non-zero if corrupted
```

### Recursive Operations

* Compress directory recursively

```bash
gzip -r myfolder/
# Compress all files inside myfolder
```

* Decompress recursively

```bash
gzip -dr myfolder/
# Decompress all .gz files in directory
```

---

## Notes & Best Practices

* Use `-k` to preserve original files when needed.
* Combine `-v` with compression to monitor progress.
* Use `-9` only for maximum compression; it is slower.
* Use `-c` for pipelines or when output redirection is needed.
* Recursive compression is useful for backups but can overwrite files.
* Always test compressed archives with `-t` before distribution.
* `gunzip` is a convenient alias for decompression.

---

## Sources & Verification

Derived from `gzip --help`, `man gzip` on Ubuntu 22.04, and official GNU gzip documentation.
