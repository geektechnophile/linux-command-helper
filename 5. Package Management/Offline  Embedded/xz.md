# XZ — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **xz** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `xz` — Description

`xz` is a general-purpose data compression tool using the LZMA2 compression algorithm. It compresses or decompresses files efficiently, supports multithreading, and is often used for packaging and distribution.

---

## 2) Global Flags Examples & Explanation

* `-z`, `--compress` : Compress files

```bash
xz -z file.txt
# Compresses file.txt to file.txt.xz
```

* `-d`, `--decompress`, `--uncompress` : Decompress files

```bash
xz -d file.txt.xz
# Decompresses file.txt.xz back to file.txt
```

* `-k`, `--keep` : Keep original files

```bash
xz -k file.txt
# Compresses file.txt to file.txt.xz but keeps file.txt
```

* `-f`, `--force` : Force overwrite of output files

```bash
xz -f file.txt
# Compresses even if file.txt.xz exists
```

* `-t`, `--test` : Test integrity of compressed files

```bash
xz -t file.txt.xz
# Checks if file.txt.xz is valid
```

* `-v`, `--verbose` : Display progress

```bash
xz -v file.txt
# Shows compression progress
```

* `-q`, `--quiet` : Suppress messages

```bash
xz -q file.txt
# Compresses quietly
```

* `-C`, `--check=TYPE` : Specify integrity check (crc32, crc64, sha256)

```bash
xz -C crc64 file.txt
# Uses CRC64 integrity check
```

* `--threads=N` : Use N threads for compression

```bash
xz --threads=4 file.txt
# Compresses using 4 CPU threads
```

---

## 3) Subcommands / Mode Examples & Explanation

### Compression

* `xz -z file.txt`

```bash
xz -z file.txt
# Compresses file.txt to file.txt.xz using default compression
```

* `xz -9 file.txt`

```bash
xz -9 file.txt
# Maximum compression level
```

* `xz -1 file.txt`

```bash
xz -1 file.txt
# Fastest compression, lower ratio
```

* `xz -T0 file.txt`

```bash
xz -T0 file.txt
# Auto-detect threads for compression
```

### Decompression

* `xz -d file.txt.xz`

```bash
xz -d file.txt.xz
# Decompress to original file
```

* `unxz file.txt.xz`

```bash
unxz file.txt.xz
# Alternative command to decompress
```

### Testing

* `xz -t file.txt.xz`

```bash
xz -t file.txt.xz
# Verifies integrity of compressed file
```

### Listing Contents

* `xz -l file.txt.xz`

```bash
xz -l file.txt.xz
# Lists compressed file info (size, ratio, method)
```

### Standard I/O

* `xz -c file.txt > file.txt.xz`

```bash
xz -c file.txt > file.txt.xz
# Compress and write to stdout
```

* `xz -d -c file.txt.xz > file.txt`

```bash
xz -d -c file.txt.xz > file.txt
# Decompress to stdout
```

---

## Notes & Best Practices

* Use `-k` to avoid overwriting original files.
* `xz -9` gives better compression but is slower.
* Multithreading speeds up large file compression (`--threads` or `-T`).
* Use `xz -t` before distribution to ensure integrity.
* Combine with `tar` for archiving multiple files: `tar cf - folder | xz -z > folder.tar.xz`.
* Keep backups when compressing critical files.

---

## Sources & Verification

Derived from `xz --help` and `man xz` on Ubuntu 22.04.
