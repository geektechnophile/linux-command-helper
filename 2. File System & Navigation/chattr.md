# CHATTR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **chattr** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `chattr` — Description

`chattr` (change attributes) is a Linux command used to change file attributes on a **ext2/ext3/ext4** file system. It allows setting attributes that control immutability, append-only status, and more, affecting how files can be modified or deleted.

---

## 2) Global Flags Examples & Explanation

* `-R` : Recursively change attributes for directories and their contents

```bash
sudo chattr -R +i /home/user/important
# Makes all files and directories inside immutable
```

* `-V` : Verbose output showing changes made

```bash
sudo chattr -v +a /var/log/mylog.log
# Shows verbose output for append-only attribute
```

* `-f` : Suppress most error messages

```bash
sudo chattr -f +i /home/user/secret.txt
# Ignores errors for files that cannot be changed
```

---

## 3) Attributes Examples & Explanation

### Immutable & Append-only

* `+i` : Immutable, cannot be modified, deleted, or renamed

```bash
sudo chattr +i /home/user/important.txt
# File becomes immutable
```

* `-i` : Remove immutable attribute

```bash
sudo chattr -i /home/user/important.txt
# File can now be modified or deleted
```

* `+a` : Append-only, can only append data, cannot delete or overwrite existing content

```bash
sudo chattr +a /var/log/app.log
# File can only be appended
```

* `-a` : Remove append-only attribute

```bash
sudo chattr -a /var/log/app.log
# File can now be modified or deleted
```

### Other Attributes

* `+c` : Auto-compress file on disk

```bash
sudo chattr +c /home/user/data.txt
# File will be compressed automatically (if supported)
```

* `+d` : Do not dump file in backups with dump(8)

```bash
sudo chattr +d /home/user/tempfile
# File skipped by dump backup
```

* `+e` : Indicates extent format (informational, cannot be set)

* `+j` : Enable journaling for file (ext3/ext4 only)

```bash
sudo chattr +j /home/user/journaled_file
# File changes journaled for integrity
```

* `+s` : Secure deletion (zero blocks on deletion)

```bash
sudo chattr +s /home/user/secret.txt
# File will be zeroed on deletion
```

* `+t` : No tail-merging for files (performance tuning)

* `+u` : Undeletable — retains contents even after deletion

```bash
sudo chattr +u /home/user/important.txt
# File can be restored after deletion
```

---

## 4) Common Usage Examples

* Make a file immutable:

```bash
sudo chattr +i /etc/passwd
```

* Allow modification again:

```bash
sudo chattr -i /etc/passwd
```

* Make a log append-only:

```bash
sudo chattr +a /var/log/syslog
```

* Recursively make all files in a folder immutable:

```bash
sudo chattr -R +i /home/user/backup
```

* Remove append-only recursively:

```bash
sudo chattr -R -a /home/user/logs
```

---

## Notes & Best Practices

* Use `lsattr` to check file attributes:

```bash
lsattr /home/user/important.txt
```

* Only root can change immutable or append-only attributes.
* Be cautious: immutable files cannot be deleted or modified until attribute is removed.
* Use append-only for logs to prevent accidental truncation.
* Combine `-R` with care — it changes attributes for entire directory trees.

---

## Sources & Verification

Derived from `chattr --help` and `man chattr` on Ubuntu 22.04.
