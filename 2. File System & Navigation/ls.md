# LS — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **ls** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `ls` — Description

`ls` lists information about files and directories in Linux. It supports sorting, filtering, formatting, and recursive viewing.

---

## 2) Global Flags Examples & Explanation

* `-a`, `--all` : Show all files including hidden (`.`) files

```bash
ls -a
# Lists all files including hidden files
```

* `-l` : Long listing format with permissions, owner, size, date

```bash
ls -l
# Detailed view of files and directories
```

* `-h`, `--human-readable` : With `-l`, shows sizes in KB, MB, etc.

```bash
ls -lh
# Long format with human-readable sizes
```

* `-R`, `--recursive` : List subdirectories recursively

```bash
ls -R
# Lists all directories and their contents recursively
```

* `-t` : Sort by modification time (newest first)

```bash
ls -lt
# Lists files sorted by time
```

* `-S` : Sort by file size (largest first)

```bash
ls -lS
# Lists files sorted by size
```

* `-r`, `--reverse` : Reverse the sort order

```bash
ls -lr
# Lists files in reverse order
```

* `-d` : List directories themselves, not their contents

```bash
ls -ld /home/user
# Shows details of the directory itself
```

* `-i` : Show inode number of files

```bash
ls -i
# Displays inode numbers alongside file names
```

* `--color=auto` : Colorize output based on file type

```bash
ls --color=auto
# Highlights directories, executables, etc.
```

---

## 3) Examples & Explanation

### Basic Usage

* List files in current directory

```bash
ls
# Simple list of files
```

* List all files including hidden

```bash
ls -a
# Includes .hidden files
```

* Detailed list with human-readable sizes

```bash
ls -lh
# Shows permissions, size, owner, date
```

### Sorting & Filtering

* Sort by modification time

```bash
ls -lt
# Newest files first
```

* Sort by size

```bash
ls -lS
# Largest files first
```

* Reverse order

```bash
ls -lr
# Reverse alphabetical listing
```

* List only directories

```bash
ls -d */
# Displays only directories
```

### Recursive Listing

* List all files recursively

```bash
ls -R
# Lists all subdirectories and their files
```

* Combine recursive with long format

```bash
ls -lR
# Detailed recursive listing
```

### Special Attributes

* Show inode numbers

```bash
ls -li
# Displays inode numbers
```

* Color-coded output

```bash
ls --color=auto
# Highlights file types
```

* Combine multiple flags

```bash
ls -alhR --color=auto
# Full detailed, human-readable, recursive, colorized listing
```

---

## Notes & Best Practices

* Use `-h` with `-l` for human-readable sizes.
* Combine flags for tailored output (`ls -alh` is common).
* Use `-R` cautiously in directories with many files to avoid overwhelming output.
* `--color=auto` is useful for distinguishing directories, executables, and symlinks.
* `-d` is handy for scripting when you want directory info, not contents.

---

## Sources & Verification

Derived from `ls --help`, `man ls`, and GNU Coreutils documentation on Ubuntu 22.04.
