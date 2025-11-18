# GETFACL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **getfacl** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `getfacl` — Description

`getfacl` is used to display the Access Control Lists (ACLs) of files and directories on Linux. ACLs provide a finer-grained permission mechanism than the standard Unix permissions.

---

## 2) Global Flags Examples & Explanation

* `-a`, `--absolute-names` : Show absolute path names

```bash
getfacl -a /home/user/file.txt
# Displays ACLs with absolute path
```

* `-c`, `--omit-header` : Omit the header information

```bash
getfacl -c file.txt
# Shows ACL entries only, no header
```

* `-d`, `--default` : Display default ACLs (for directories)

```bash
getfacl -d /home/user/docs
# Shows default ACLs applied to new files in directory
```

* `-e`, `--omit-base` : Output in a parseable format (no comments)

```bash
getfacl -e file.txt
# Provides machine-readable ACL format
```

* `-n`, `--numeric` : Show numeric user and group IDs

```bash
getfacl -n file.txt
# Displays UID and GID instead of names
```

* `-R`, `--recursive` : Recurse into subdirectories

```bash
getfacl -R /home/user/docs
# Shows ACLs for all files and subdirectories
```

* `-v`, `--version` : Show version info

```bash
getfacl --version
# Displays version of getfacl
```

* `-h`, `--help` : Display help message

```bash
getfacl --help
# Shows usage and available options
```

---

## 3) Subcommands / Examples & Explanation

### Basic File ACL

* Display ACL of a single file:

```bash
getfacl file.txt
# Shows ACL entries of file.txt
```

* Display ACL of multiple files:

```bash
getfacl file1.txt file2.txt
# Lists ACLs for multiple files
```

### Directory ACLs

* Show ACLs for a directory:

```bash
getfacl /home/user/docs
# Displays ACLs for directory
```

* Show default ACLs for a directory:

```bash
getfacl -d /home/user/docs
# Shows ACLs applied by default to new files in directory
```

### Recursive ACL Listing

* List ACLs recursively for a directory tree:

```bash
getfacl -R /home/user/docs
# Includes all files and subdirectories
```

### Numeric & Script-Friendly Output

* Show numeric IDs instead of names:

```bash
getfacl -n file.txt
# Useful for scripting or when users/groups may not exist
```

* Generate machine-parseable output:

```bash
getfacl -e file.txt > acl.txt
# Can be used for backup or programmatic parsing
```

---

## Notes & Best Practices

* Use `-R` with caution on large directories to avoid overwhelming output.
* Default ACLs (`-d`) only apply to directories, not files.
* Use numeric output (`-n`) in scripts to avoid dependency on user/group names.
* Combine `getfacl` with `setfacl` to modify ACLs.
* ACLs are an advanced mechanism; standard Unix permissions are always evaluated first.

---

## Sources & Verification

Derived from `getfacl --help` and `man getfacl` on Ubuntu 22.04.
