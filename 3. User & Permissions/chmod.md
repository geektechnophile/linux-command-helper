# CHMOD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **chmod** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `chmod` — Description

`chmod` (change mode) is used to change the file system modes/permissions of files and directories. It allows modifying **read (r), write (w), and execute (x)** permissions for **owner, group, and others**.

---

## 2) Global Flags Examples & Explanation

* `-R`, `--recursive` : Change permissions recursively for directories and their contents

```bash
chmod -R 755 /home/user/scripts
# Sets rwxr-xr-x for all files and folders inside /home/user/scripts
```

* `--reference=RFILE` : Apply permissions from another file

```bash
chmod --reference=file1.txt file2.txt
# Makes file2.txt permissions same as file1.txt
```

* `-c`, `--changes` : Report only when changes are made

```bash
chmod -c 644 file.txt
# Displays a message if permissions were changed
```

* `-v`, `--verbose` : Output a diagnostic for every file processed

```bash
chmod -v 600 file.txt
# Shows confirmation of permission change
```

* `--no-preserve-root` : Allows recursive change even on `/` (use with caution)

```bash
chmod -R --no-preserve-root 755 /
# Forcefully changes permissions on root filesystem
```

---

## 3) Subcommands Examples & Explanation

### Numeric Mode

* `chmod 644 file.txt`

```bash
chmod 644 file.txt
# Sets rw-r--r-- : owner can read/write, group and others can read
```

* `chmod 755 script.sh`

```bash
chmod 755 script.sh
# Sets rwxr-xr-x : owner can read/write/execute, group and others can read/execute
```

* `chmod 700 private.sh`

```bash
chmod 700 private.sh
# Sets rwx------ : only owner can read/write/execute
```

### Symbolic Mode

* `chmod u+x file.sh`

```bash
chmod u+x file.sh
# Adds execute permission to owner
```

* `chmod g-w file.txt`

```bash
chmod g-w file.txt
# Removes write permission from group
```

* `chmod o=r file.txt`

```bash
chmod o=r file.txt
# Sets others permission to read only
```

* `chmod a+x script.sh`

```bash
chmod a+x script.sh
# Adds execute permission for owner, group, and others
```

### Recursive Usage

* `chmod -R 755 /var/www/html`

```bash
chmod -R 755 /var/www/html
# Applies rwxr-xr-x recursively to all files and directories
```

* `chmod -R u+rwX,go-rwx /data/projects`

```bash
chmod -R u+rwX,go-rwx /data/projects
# Owner gets read/write/execute, group and others lose all permissions
```

---

## Notes & Best Practices

* Use numeric mode for scripting or batch changes; symbolic mode for fine-grained control.
* Be careful with `chmod -R 777` on directories—it allows all users full access.
* Use `--reference` for consistency across multiple files.
* Always check permissions with `ls -l` after modification.
* Avoid changing root `/` permissions recursively unless absolutely necessary.
* `X` in symbolic mode applies execute only to directories or files that already have execute for someone.

---

## Sources & Verification

Derived from `chmod --help` and `man chmod` on Ubuntu 22.04.
