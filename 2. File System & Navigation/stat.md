# STAT — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **stat** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `stat` — Description

The `stat` command displays detailed information about files and file systems, including size, permissions, timestamps, and inode information.

---

## 2) Global Flags Examples & Explanation

* `-c, --format=FORMAT` : Use a custom output format

```bash
stat -c "%n %s %y" myfile.txt
# Displays filename, size, and modification date
```

* `-f, --file-system` : Display file system status instead of file status

```bash
stat -f myfile.txt
# Shows information about the file system containing myfile.txt
```

* `-L, --dereference` : Follow symbolic links

```bash
stat -L symlink.txt
# Shows information about the target of the symlink
```

* `--printf=FORMAT` : Similar to -c but supports printf-style formatting

```bash
stat --printf="%n %s bytes\n" myfile.txt
# Custom printf-style output
```

* `-t` : Compact, terse output

```bash
stat -t myfile.txt
# Outputs info in a short, machine-readable form
```

* `-h, --help` : Show help information

```bash
stat -h
# Displays help message
```

* `-V, --version` : Show version information

```bash
stat -V
# Prints version of the stat command
```

---

## 3) Usage Examples & Explanation

### Basic File Information

* Display full status of a file:

```bash
stat myfile.txt
# Shows size, blocks, permissions, owner, timestamps, and inode
```

* Display only file size:

```bash
stat -c "%s" myfile.txt
# Outputs size in bytes
```

* Display only last modification time:

```bash
stat -c "%y" myfile.txt
# Shows modification date and time
```

### Symbolic Links

* Follow a symbolic link to get target info:

```bash
stat -L symlink.txt
# Displays information about the file the symlink points to
```

* Show info about the symlink itself:

```bash
stat symlink.txt
# Displays info about the symlink, not the target
```

### File System Information

* Show file system details:

```bash
stat -f myfile.txt
# Outputs block size, free blocks, filesystem type, etc.
```

### Custom Formatting

* Print name and permissions:

```bash
stat -c "File: %n, Permissions: %A" myfile.txt
# Custom formatted output
```

* Print inode and device info:

```bash
stat --printf="Inode: %i, Device: %d\n" myfile.txt
# Prints inode number and device number
```

---

## Notes & Best Practices

* Use `-L` carefully; following symlinks may reveal unintended file info.
* Custom formatting (`-c` / `--printf`) is useful in scripts for automation.
* For scripts parsing multiple files, use `-t` or `%` formatting to simplify output.
* `stat` can display both file and filesystem information (`-f`) depending on needs.
* Timestamps include access, modification, and change times (`%x`, `%y`, `%z`).

---

## Sources & Verification

Derived from `stat --help`, `man stat` on Ubuntu 22.04, and GNU coreutils documentation.
