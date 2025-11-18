# CHGRP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **chgrp** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `chgrp` — Description

`chgrp` is a Linux command used to change the **group ownership** of files and directories. It modifies which group owns the specified file(s) or directory(ies), allowing group-based access control.

---

## 2) Global Flags Examples & Explanation

* `-c, --changes` : Report only when a change is made

```bash
chgrp -c developers file.txt
# Shows output only if group ownership was changed
```

* `-f, --silent, --quiet` : Suppress most error messages

```bash
chgrp -f developers file.txt
# Changes group silently without showing errors
```

* `-v, --verbose` : Report each change

```bash
chgrp -v developers file.txt
# Displays detailed info about group changes
```

* `-R, --recursive` : Recursively change group ownership

```bash
chgrp -R developers /home/projects
# Changes group for all files and subdirectories
```

* `--reference=RFILE` : Use group of reference file

```bash
chgrp --reference=template.txt file.txt
# Sets file.txt group to match template.txt
```

---

## 3) Subcommands Examples & Explanation

### Basic Usage

* Change group of a single file

```bash
chgrp developers file.txt
# Changes group ownership to 'developers'
```

* Change group of multiple files

```bash
chgrp developers file1.txt file2.txt file3.txt
# Changes group ownership for all specified files
```

### Recursive Usage

* Change group of a directory and all its contents

```bash
chgrp -R staff /var/www/html
# Recursively sets group ownership to 'staff'
```

### Using Reference File

* Set group based on another file

```bash
chgrp --reference=existing.txt newfile.txt
# Matches the group of existing.txt
```

### Verbose and Silent Modes

* Verbose output

```bash
chgrp -v admins script.sh
# Prints confirmation of group change
```

* Silent mode

```bash
chgrp -f admins script.sh
# Changes group without printing messages
```

---

## Notes & Best Practices

* Only **root** or the **file owner** can change the group to a group of which they are a member.
* Use `-R` carefully; recursive changes affect all nested files.
* Combine `-v` and `-R` to monitor recursive group changes.
* Use `--reference` to maintain consistent group ownership across files.
* Always verify permissions with `ls -l` after `chgrp`.

---

## Sources & Verification

Derived from `chgrp --help` and `man chgrp` on Ubuntu 22.04.
