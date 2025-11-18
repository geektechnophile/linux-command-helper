# GROUPS — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **groups** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `groups` — Description

The `groups` command displays the groups a user belongs to. By default, it shows the groups of the current user. You can also query groups for a specific user.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Display help message

```bash
groups --help
# Shows help information for the groups command
```

* `-V`, `--version` : Show version information

```bash
groups --version
# Displays version of the groups utility
```

---

## 3) Subcommands Examples & Explanation

### Display Current User Groups

```bash
groups
# Outputs the groups of the current user
# Example output: gecko sudo docker
```

### Display Groups of a Specific User

```bash
groups username
# Shows the groups that 'username' belongs to
# Example: groups root
# Output: root adm sudo
```

### Integration with Other Commands

* Using `id` for extended info

```bash
id -nG username
# Outputs group names of the user similar to groups
```

* Using in scripts

```bash
if groups gecko | grep -q 'sudo'; then
    echo "User gecko has sudo privileges"
fi
# Checks if user is part of sudo group
```

---

## Notes & Best Practices

* `groups` only lists group **names**, not GIDs.
* To see **group IDs**, use `id -G` or `id username`.
* Useful for permission checking and user management scripts.
* Combine with `grep` or `awk` to parse group membership programmatically.

---

## Sources & Verification

Derived from `man groups` and `groups --help` on Ubuntu 22.04.
