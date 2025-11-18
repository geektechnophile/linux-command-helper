# UMASK — Exhaustive Command & Flags Reference

Complete usage, examples, and short explanations for **umask** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `umask` — Description

`umask` (user file creation mask) controls the default permissions assigned to newly created files and directories. It determines which permission bits will **not** be set when creating files or directories.

---

## 2) Global Flags & Explanation

* `-S` : Display symbolic representation of the current umask

```bash
umask -S
# Outputs: u=rwx,g=rx,o=rx (example)
```

* `-p` : Display default mask for shell (bash built-in)

```bash
umask -p
# Shows umask setting in a form that can be reused
```

* `--help` : Show help information

```bash
umask --help
# Displays usage instructions
```

* `--version` : Show version info (if shell supports)

```bash
umask --version
# Shows version
```

---

## 3) Usage Examples & Explanation

### Display Current Mask

```bash
umask
# Outputs numeric mask, e.g., 0022
```

```bash
umask -S
# Outputs symbolic form, e.g., u=rwx,g=rx,o=rx
```

### Set Numeric Mask

```bash
umask 027
# Sets default permissions so new files: 640, new dirs: 750
```

```bash
umask 002
# Sets default permissions so new files: 664, new dirs: 775
```

### Set Symbolic Mask

```bash
umask u=rwx,g=rx,o=
# Sets user full, group read+execute, others none
```

```bash
umask g-w,o-rwx
# Removes write from group, all permissions from others
```

### Persistent Umask in Shell

* Bash profile:

```bash
echo "umask 027" >> ~/.bashrc
source ~/.bashrc
# Ensures umask is set for every shell session
```

* System-wide (all users):

```bash
echo "umask 022" >> /etc/profile
# Sets default umask globally
```

---

## Notes & Best Practices

* `umask` is **subtracted** from default permissions:

  * Default file: 666
  * Default directory: 777
* Common default: `0022` → files 644, dirs 755.
* For secure environments (servers), consider `0077` → files 600, dirs 700.
* Setting umask too permissive (e.g., 000) can expose sensitive files.
* Combine symbolic and numeric forms depending on readability and scripting.

---

## Sources & Verification

Derived from `man umask`, `help umask` (bash built-in), and Ubuntu 22.04 documentation.
