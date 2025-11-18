# LSATTR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **lsattr** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `lsattr` — Description

`lsattr` lists the file attributes on a Linux filesystem (ext2, ext3, ext4). It shows which attributes are set on files or directories, such as immutable, append-only, or no-dump.

---

## 2) Global Flags Examples & Explanation

* `-R` : Recursively list attributes of directories

```bash
lsattr -R /home/user
# Lists attributes for all files in /home/user and subdirectories
```

* `-a` : List all files including hidden files

```bash
lsattr -a /home/user
# Includes hidden files (starting with .)
```

* `-d` : List directories themselves, not their contents

```bash
lsattr -d /home/user
# Shows attributes of /home/user directory only
```

* `-V` : Show version information

```bash
lsattr -V
# Displays lsattr version
```

* `-l` : List in long format (shows attributes in extended format)

```bash
lsattr -l /home/user/file.txt
# Shows detailed attribute information
```

* `--help` : Display help information

```bash
lsattr --help
# Shows usage and available options
```

---

## 3) Subcommands Examples & Explanation

`lsattr` does not have subcommands like Docker, but it is often combined with shell commands for enhanced functionality:

### Listing File Attributes

* Basic listing

```bash
lsattr file.txt
# Shows attributes of file.txt
```

* Listing multiple files

```bash
lsattr file1.txt file2.txt
# Shows attributes of multiple files
```

* Listing all files in directory

```bash
lsattr /home/user/*
# Displays attributes of all files in the directory
```

### Recursive Listing

* Recursively list attributes

```bash
lsattr -R /var/log
# Shows attributes for all files in /var/log and subdirectories
```

### Hidden Files

* Include hidden files in listing

```bash
lsattr -a /home/user
# Includes files starting with . (hidden files)
```

### Directory Attributes

* Show directory itself

```bash
lsattr -d /home/user
# Attributes of the directory, not contents
```

---

## Notes & Best Practices

* Common attributes you may see:

| Attribute | Meaning                                   |
| --------- | ----------------------------------------- |
| `i`       | Immutable — cannot be modified or deleted |
| `a`       | Append-only — can only append data        |
| `A`       | No atime update                           |
| `d`       | No dump for backup                        |
| `e`       | Extents format (for ext4 filesystems)     |
| `j`       | Data journaling enabled                   |

* To modify attributes, use `chattr` (requires root for certain flags).
* Combine with `sudo` for system files:

```bash
sudo lsattr /etc/shadow
```

* Use `lsattr -R` carefully on large directories to avoid long outputs.

---

## Sources & Verification

Derived from `lsattr --help` and `man lsattr` on Ubuntu 22.04.
