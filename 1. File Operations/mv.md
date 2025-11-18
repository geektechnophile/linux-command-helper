# MV — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **mv** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `mv` — Description

`mv` is a command-line utility to move or rename files and directories in Linux. It can overwrite existing files, preserve attributes, and handle interactive operations.

---

## 2) Global Flags Examples & Explanation

* `-i`, `--interactive` : Prompt before overwrite

```bash
mv -i file1.txt /tmp/
# Asks before overwriting if file exists at destination
```

* `-f`, `--force` : Do not prompt before overwriting

```bash
mv -f file1.txt /tmp/
# Overwrites without confirmation
```

* `-n`, `--no-clobber` : Do not overwrite existing files

```bash
mv -n file1.txt /tmp/
# Skips moving if destination file exists
```

* `-u`, `--update` : Move only when source is newer than destination or destination is missing

```bash
mv -u file1.txt /tmp/
# Updates destination only if source is newer
```

* `-v`, `--verbose` : Show what is being done

```bash
mv -v file1.txt /tmp/
# Outputs the action performed
```

* `--backup[=CONTROL]` : Make a backup before overwriting

```bash
mv --backup=numbered file1.txt /tmp/
# Creates numbered backup of destination file
```

* `-b` : Like --backup but default method

```bash
mv -b file1.txt /tmp/
# Creates simple backup before overwriting
```

---

## 3) Subcommands / Usage Examples & Explanation

### Basic File Move

```bash
mv file1.txt /home/user/Documents/
# Moves file1.txt to Documents directory
```

### Rename File

```bash
mv oldname.txt newname.txt
# Renames oldname.txt to newname.txt
```

### Move Multiple Files

```bash
mv file1.txt file2.txt /home/user/Documents/
# Moves multiple files to a directory
```

### Move Directory

```bash
mv myfolder /home/user/Backup/
# Moves the directory and its contents
```

### Interactive Overwrite

```bash
mv -i file1.txt /tmp/file1.txt
# Prompts before overwriting existing file
```

### Verbose Output

```bash
mv -v file1.txt /tmp/
# Shows the exact move operation
```

### Backup Before Overwrite

```bash
mv --backup=numbered file1.txt /tmp/
# Creates backup of existing destination file before moving
```

### Conditional Update Move

```bash
mv -u file1.txt /tmp/
# Moves only if source is newer than destination
```

---

## Notes & Best Practices

* Always verify destination paths before moving files.
* Use `-i` when working with critical data to prevent accidental overwrites.
* Combine `-v` with other flags for clear logging of operations.
* `mv` can rename directories as well as files.
* Avoid moving files across different filesystems if preserving hard links is required; use `cp -a` followed by `rm` instead.

---

## Sources & Verification

Derived from `mv --help` and `man mv` on Ubuntu 22.04.
