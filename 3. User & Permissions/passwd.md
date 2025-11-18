# PASSWD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **passwd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `passwd` — Description

The `passwd` command is used to update a user's authentication tokens (passwords) in Linux. It can change the password for the current user or other users (with root privileges), manage password expiration, and lock or unlock accounts.

---

## 2) Global Flags Examples & Explanation

* `-d, --delete` : Delete a user's password (account becomes passwordless)

```bash
sudo passwd -d username
# Deletes password for 'username'
```

* `-e, --expire` : Expire user’s password immediately (forces password change on next login)

```bash
sudo passwd -e username
# Forces 'username' to change password at next login
```

* `-i, --inactive <days>` : Set inactive days after password expiration before account is disabled

```bash
sudo passwd -i 7 username
# Account disabled 7 days after password expiry
```

* `-l, --lock` : Lock user account (prevents login)

```bash
sudo passwd -l username
# Locks 'username' account
```

* `-u, --unlock` : Unlock user account

```bash
sudo passwd -u username
# Unlocks 'username' account
```

* `-n, --mindays <days>` : Minimum number of days between password changes

```bash
sudo passwd -n 2 username
# User must wait at least 2 days before changing password again
```

* `-x, --maxdays <days>` : Maximum number of days a password is valid

```bash
sudo passwd -x 90 username
# Password expires after 90 days
```

* `-w, --warndays <days>` : Number of days before password expires to warn user

```bash
sudo passwd -w 7 username
# Warns user 7 days before password expiration
```

* `-S, --status` : Display account status information

```bash
passwd -S username
# Shows password status (locked, expired, etc.)
```

---

## 3) Subcommands Examples & Explanation

### User Password Management

* Change current user password

```bash
passwd
# Prompts current user to enter old password and new password
```

* Change another user’s password (requires root)

```bash
sudo passwd username
# Sets a new password for 'username'
```

* Force password change on next login

```bash
sudo passwd -e username
# Forces 'username' to change password at next login
```

* Lock a user account

```bash
sudo passwd -l username
# Disables login for 'username'
```

* Unlock a user account

```bash
sudo passwd -u username
# Re-enables login for 'username'
```

* Delete user password

```bash
sudo passwd -d username
# Removes the password; user can login without password if allowed
```

### Password Aging Controls

* Set maximum password validity

```bash
sudo passwd -x 60 username
# Password expires after 60 days
```

* Set minimum days before next password change

```bash
sudo passwd -n 5 username
# User must wait at least 5 days before changing password
```

* Set warning days before password expiry

```bash
sudo passwd -w 10 username
# Warn user 10 days before password expiration
```

* Set inactivity period after password expiry

```bash
sudo passwd -i 15 username
# Account disabled 15 days after password expires
```

* Check password status

```bash
passwd -S username
# Shows status like locked, last password change, min/max days, etc.
```

---

## Notes & Best Practices

* Use `sudo` when modifying other users' passwords.
* Lock accounts for inactive users with `-l` to improve security.
* Regularly enforce password expiration (`-x`) and warnings (`-w`) for compliance.
* Combine `-n`, `-x`, `-w`, `-i` for fine-grained password aging policies.
* `passwd -S` is useful to audit password status without changing anything.
* Avoid using empty passwords for security reasons, even temporarily.

---

## Sources & Verification

Derived from `passwd --help` and `man passwd` on Ubuntu 22.04.
