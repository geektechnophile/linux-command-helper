# ID — Exhaustive Command & Flags Reference

Complete options, examples, and short explanations for **id** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `id` — Description

The `id` command prints user and group information for the specified username or the current user. It shows:

* User ID (UID)
* Primary group ID (GID)
* Supplementary groups
* Group names associated with IDs

---

## 2) Global Options Examples & Explanation

* `-u` : Print only the effective user ID

```bash
id -u
# Outputs current user's UID
```

* `-g` : Print only the effective group ID

```bash
id -g
# Outputs current user's primary GID
```

* `-G` : Print all group IDs

```bash
id -G
# Outputs all groups the user belongs to
```

* `-n` : Print the name instead of numeric ID (can be combined with -u, -g, -G)

```bash
id -un
# Outputs username instead of UID
id -gn
# Outputs primary group name instead of GID
id -Gn
# Outputs all group names
```

* `-r` : Print real ID instead of effective ID (can combine with -u, -g, -G)

```bash
id -ur
# Outputs real UID
id -gr
# Outputs real GID
```

* `username` : Specify user to display info for

```bash
id gecko
# Displays UID, GID, and groups for user 'gecko'
```

---

## 3) Usage Examples & Explanation

* Display all info for current user:

```bash
id
# uid=1000(gecko) gid=1000(gecko) groups=1000(gecko),27(sudo)
```

* Display UID only:

```bash
id -u
# 1000
```

* Display GID only:

```bash
id -g
# 1000
```

* Display all group IDs:

```bash
id -G
# 1000 27
```

* Display username only:

```bash
id -un
# gecko
```

* Display primary group name:

```bash
id -gn
# gecko
```

* Display all group names:

```bash
id -Gn
# gecko sudo
```

* Display info for a different user:

```bash
id root
# uid=0(root) gid=0(root) groups=0(root)
```

---

## Notes & Best Practices

* Combine `-n` with `-u`, `-g`, or `-G` to see names instead of numeric IDs.
* Combine `-r` with `-u`, `-g`, or `-G` to see real IDs.
* Useful in scripts to check user permissions or group memberships.
* Always validate username exists before using `id username` in automation.

---

## Sources & Verification

Derived from `id --help` and `man id` on Ubuntu 22.04.
