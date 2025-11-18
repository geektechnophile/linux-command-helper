# SETFACL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **setfacl** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `setfacl` — Description

`setfacl` is used to set Access Control Lists (ACLs) on files and directories in Linux. ACLs provide more fine-grained permissions than standard Unix permissions, allowing specific users or groups to have customized access.

---

## 2) Global Flags Examples & Explanation

* `-b` : Remove all extended ACL entries

```bash
setfacl -b file.txt
# Removes all ACLs, leaving only base permissions
```

* `-k` : Remove default ACL entries

```bash
setfacl -k /home/user/docs
# Deletes default ACLs from directory
```

* `-m` : Modify ACL by adding entries

```bash
setfacl -m u:john:rwx file.txt
# Grants user 'john' read, write, execute permissions
```

* `-x` : Remove ACL entries

```bash
setfacl -x g:staff file.txt
# Removes ACL for group 'staff'
```

* `-R` : Recursive operation

```bash
setfacl -R -m u:john:rw /home/user/docs
# Applies ACL recursively to all files in directory
```

* `-n` : Do not recalculate mask

```bash
setfacl -m u:john:rwx -n file.txt
# Adds ACL without updating mask
```

* `-d` : Set default ACL for directories

```bash
setfacl -d -m u:john:rwx /home/user/docs
# Sets default ACL for newly created files in directory
```

* `--mask` : Set mask for ACL entries

```bash
setfacl --mask=rw file.txt
# Adjusts the maximum allowed permissions for named users/groups
```

* `-v` : Verbose output

```bash
setfacl -v -m u:john:r file.txt
# Displays detailed action taken
```

---

## 3) Subcommands Examples & Explanation

### Modifying ACLs

* Add user permission

```bash
setfacl -m u:alice:rw file.txt
# Grants read and write permission to user 'alice'
```

* Add group permission

```bash
setfacl -m g:developers:rx project/
# Grants read and execute permission to group 'developers' on directory
```

* Remove user permission

```bash
setfacl -x u:alice file.txt
# Removes ACL entry for user 'alice'
```

* Remove group permission

```bash
setfacl -x g:developers project/
# Deletes ACL entry for group 'developers'
```

### Setting Default ACLs

* Set default user ACL

```bash
setfacl -d -m u:alice:rw /home/user/docs
# Ensures new files inherit ACL for 'alice'
```

* Set default group ACL

```bash
setfacl -d -m g:staff:rx /home/user/docs
# Ensures new files inherit ACL for 'staff' group
```

### Removing ACLs

* Remove all ACLs from file

```bash
setfacl -b file.txt
# Resets file to base permissions only
```

* Remove default ACLs from directory

```bash
setfacl -k /home/user/docs
# Deletes only default ACLs
```

### Recursive ACL operations

* Apply ACL recursively to directory

```bash
setfacl -R -m u:alice:rw /home/user/docs
# Grants user 'alice' read/write recursively
```

* Remove ACL recursively

```bash
setfacl -R -b /home/user/docs
# Removes all ACLs recursively
```

---

## Notes & Best Practices

* Use `getfacl` to verify ACLs before and after changes.
* Default ACLs (`-d`) only apply to newly created files in directories.
* Be careful with recursive operations (`-R`) to avoid unintentional permission changes.
* Always check mask (`--mask`) when adding ACLs to ensure proper permission limits.
* Combine `-v` for verbose feedback when modifying important files.
* ACLs complement standard Unix permissions; they do not replace them.

---

## Sources & Verification

Derived from `setfacl --help` and `man setfacl` on Ubuntu 22.04.
