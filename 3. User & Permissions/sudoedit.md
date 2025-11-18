# SUDOEDIT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **sudoedit** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `sudoedit` — Description

`sudoedit` allows a permitted user to edit files as another user (typically root) while minimizing the risk of executing arbitrary commands with elevated privileges. It copies the file to a temporary location, opens it in the user’s preferred editor, and saves changes back to the original location after editing.

---

## 2) Global Flags Examples & Explanation

* `-A` : Use askpass helper

```bash
sudoedit -A /etc/hosts
# Prompts for password using SSH_ASKPASS helper if terminal input not available
```

* `-n` : Non-interactive mode

```bash
sudoedit -n /etc/hosts
# Fails immediately if password is required
```

* `-u USER` : Edit file as specified user

```bash
sudoedit -u www-data /var/www/html/index.html
# Edits the file as user www-data
```

* `-s` : Run shell (less common with sudoedit)

```bash
sudoedit -s
# Starts a shell with editing privileges
```

* `-h` : Display help

```bash
sudoedit -h
# Shows usage and flags
```

* `-V` : Show version information

```bash
sudoedit -V
# Displays sudo version
```

---

## 3) Subcommands Examples & Explanation

`sudoedit` does not have traditional subcommands like Docker; instead, it focuses on editing files with elevated privileges.

### File Editing

* Edit a system file with default editor

```bash
sudoedit /etc/hosts
# Opens /etc/hosts in the editor defined by $EDITOR
```

* Edit multiple files

```bash
sudoedit /etc/hosts /etc/fstab
# Opens both files in the editor sequentially
```

* Specify editor explicitly

```bash
EDITOR=nano sudoedit /etc/hosts
# Uses nano instead of default editor
```

* Edit file as another user

```bash
sudoedit -u www-data /var/www/html/config.php
# Edits file with permissions of www-data user
```

* Combine non-interactive with user specification

```bash
sudoedit -n -u postgres /etc/postgresql/pg_hba.conf
# Attempts non-interactive edit as user postgres
```

---

## Notes & Best Practices

* Always use `$EDITOR` or `$VISUAL` to control which editor is invoked.
* Avoid using `sudo nano` or `sudo vi` directly; `sudoedit` is safer as it avoids running the editor as root.
* Verify file permissions after editing; `sudoedit` preserves ownership and permissions.
* Can be integrated into scripts for safe temporary file editing.
* Works well for shared environments to minimize accidental privilege escalation.

---

## Sources & Verification

Derived from `sudoedit --help`, `man sudoedit`, and Ubuntu 22.04 documentation.
