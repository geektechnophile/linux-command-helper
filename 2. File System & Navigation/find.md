# FIND — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **find** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `find` — Description

The `find` command is used to search for files and directories in a directory hierarchy based on various criteria such as name, type, size, permissions, timestamps, ownership, and more. It is highly flexible and widely used for system administration and scripting.

---

## 2) Global Flags Examples & Explanation

`find` does not have "global flags" in the same sense as Docker, but these are commonly used general options:

* `-L` : Follow symbolic links

```bash
find -L /home/user -name "*.txt"
# Searches for .txt files, following symlinks
```

* `-P` : Never follow symbolic links (default)

```bash
find -P /home/user -type f
# Finds all regular files, ignoring symlinks
```

* `-H` : Follow symlinks specified on the command line, not in hierarchy

```bash
find -H /home/user/link -type f
# Follows symlink only if it's in command line arguments
```

---

## 3) Subcommands / Expressions Examples & Explanation

### File Name & Type

* `-name` : Search by file name (case-sensitive)

```bash
find /var/log -name "syslog"
# Finds files named 'syslog'
```

* `-iname` : Search by name, case-insensitive

```bash
find /var/log -iname "SysLog"
# Finds 'SysLog', 'syslog', etc.
```

* `-type` : Search by file type (`f`=file, `d`=directory, `l`=symlink, `c`=char dev, `b`=block dev)

```bash
find /home/user -type d
# Finds all directories
```

### Size & Time

* `-size` : Search by size (e.g., `+100M` = larger than 100MB)

```bash
find /var/log -size +100M
# Finds files larger than 100MB
```

* `-mtime` : Modified time in days

```bash
find /home/user -mtime -7
# Finds files modified in last 7 days
```

* `-atime` : Access time in days

```bash
find /home/user -atime +30
# Finds files not accessed in last 30 days
```

* `-ctime` : Change time of file metadata

```bash
find /home/user -ctime 0
# Files whose metadata changed today
```

### Permissions & Ownership

* `-perm` : Match file permissions

```bash
find /var/www -perm 644
# Files with exact 644 permissions
```

* `-user` : Find files by owner

```bash
find /home/user -user john
# Finds files owned by user 'john'
```

* `-group` : Find files by group

```bash
find /home/user -group devs
# Files owned by group 'devs'
```

### Combining Conditions

* `-and`, `-or`, `!` : Logical operators

```bash
find /home/user -type f -name "*.log" -or -name "*.txt"
# Finds .log or .txt files
```

* `()` : Group conditions

```bash
find /home/user \( -name "*.log" -or -name "*.txt" \) -mtime -7
# Finds .log or .txt files modified in last 7 days
```

### Actions

* `-print` : Default action, prints matching files

```bash
find /tmp -name "*.tmp" -print
# Prints matching .tmp files
```

* `-exec` : Execute command on matching files

```bash
find /tmp -name "*.tmp" -exec rm -f {} \;
# Deletes all .tmp files
```

* `-delete` : Directly delete found files (use with caution)

```bash
find /tmp -name "*.bak" -delete
# Deletes all .bak files
```

* `-ls` : List details like `ls -l`

```bash
find /var/log -name "*.log" -ls
# Lists details of matching log files
```

---

## Notes & Best Practices

* Always quote filenames with wildcards: `-name "*.txt"` to avoid shell expansion.
* Use `-type` to avoid acting on directories when only files are needed.
* Combine `-mtime`, `-size`, `-user`, etc., for precise searches.
* Test `find` commands without `-exec` or `-delete` first to avoid accidental data loss.
* Use `+` in `-exec` to run command on multiple files at once for efficiency:

```bash
find /tmp -name "*.log" -exec rm -f {} +
```

* Prefer `-delete` over `-exec rm` for efficiency, but only on safe paths.
* Use parentheses `()` with escaped backslashes `\(` and `\)` when grouping conditions.

---

## Sources & Verification

Derived from `man find`, `info find`, and `find --help` on Ubuntu 22.04.
