# CP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **cp** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cp` — Description

`cp` (copy) is used to copy files and directories in Linux. It supports recursive copy, preserving attributes, interactive mode, and verbose output.

---

## 2) Global Flags Examples & Explanation

* `-a`, `--archive` : Copy directories recursively and preserve attributes

```bash
cp -a /source/dir /destination/dir
# Copies directory preserving structure, permissions, timestamps
```

* `-r`, `-R`, `--recursive` : Copy directories recursively

```bash
cp -r /source/dir /destination/dir
# Copies directory and all contents
```

* `-i`, `--interactive` : Prompt before overwrite

```bash
cp -i file.txt /destination/
# Asks before overwriting existing file
```

* `-u`, `--update` : Copy only when source is newer

```bash
cp -u file.txt /destination/
# Copies only if source is newer than destination
```

* `-v`, `--verbose` : Show files being copied

```bash
cp -v file.txt /destination/
# Prints each file copied
```

* `-f`, `--force` : Force overwrite without prompt

```bash
cp -f file.txt /destination/
# Overwrites destination without asking
```

* `--preserve` : Preserve specified attributes (mode, ownership, timestamps)

```bash
cp --preserve=mode,ownership file.txt /destination/
# Keeps file permissions and owner
```

* `--no-clobber`, `-n` : Do not overwrite existing files

```bash
cp -n file.txt /destination/
# Skips copying if file exists
```

---

## 3) Subcommands / Options Examples & Explanation

### Basic File Copy

* Copy a single file

```bash
cp file.txt /destination/
# Copies file.txt to /destination/
```

* Copy multiple files

```bash
cp file1.txt file2.txt /destination/
# Copies file1.txt and file2.txt to /destination/
```

### Directory Copy

* Recursive copy

```bash
cp -r /source/dir /destination/
# Copies directory and all contents
```

* Archive mode (preserve attributes)

```bash
cp -a /source/dir /destination/
# Preserves timestamps, permissions, symbolic links
```

### Interactive & Conditional Copy

* Prompt before overwrite

```bash
cp -i file.txt /destination/
# Confirms before overwriting
```

* Copy only if source is newer

```bash
cp -u file.txt /destination/
# Updates destination only if source is newer
```

* Skip existing files

```bash
cp -n file.txt /destination/
# Does not overwrite existing files
```

### Verbose & Forced Copy

* Show progress

```bash
cp -v file.txt /destination/
# Prints copied file names
```

* Force overwrite

```bash
cp -f file.txt /destination/
# Overwrites without asking
```

### Special Cases

* Copy preserving specific attributes

```bash
cp --preserve=mode,ownership,timestamps file.txt /destination/
# Maintains file permissions, ownership, and timestamps
```

* Copy symbolic links as links

```bash
cp -aL /source/dir /destination/
# Follows and copies symlinked files
```

---

## Notes & Best Practices

* Use `-i` when copying over important files to avoid accidental overwrites.
* Use `-a` for backups or cloning directories to preserve metadata.
* Combine `-v` with `-r` or `-a` to monitor large copies.
* Use `-u` to maintain updated backups efficiently.
* Avoid using `cp` with root permissions unless necessary to prevent accidental system changes.

---

## Sources & Verification

Derived from `cp --help` and `man cp` on Ubuntu 22.04.
