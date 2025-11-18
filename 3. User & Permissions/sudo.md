# SUDO — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **sudo** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `sudo` — Description

`sudo` (superuser do) allows a permitted user to execute a command as the superuser or another user, as specified by the security policy in `/etc/sudoers`.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Display help message

```bash
sudo -h
# Shows usage information for sudo
```

* `-V`, `--version` : Show version information

```bash
sudo -V
# Displays sudo version and build info
```

* `-l`, `--list` : List allowed or forbidden commands

```bash
sudo -l
# Lists commands current user can run with sudo
```

* `-v`, `--validate` : Update user’s cached credentials

```bash
sudo -v
# Refreshes sudo timestamp without running a command
```

* `-k`, `--reset-timestamp` : Invalidate cached credentials

```bash
sudo -k
# Forces password prompt on next sudo usage
```

* `-b`, `--background` : Run command in background

```bash
sudo -b sleep 60
# Executes command in background with elevated privileges
```

* `-i`, `--login` : Run shell as login shell

```bash
sudo -i
# Starts root login shell with environment setup
```

* `-s`, `--shell` : Run shell as root

```bash
sudo -s
# Runs root shell with current environment
```

* `-u <user>`, `--user=<user>` : Run command as specified user

```bash
sudo -u www-data whoami
# Executes command as www-data user
```

* `-E`, `--preserve-env` : Preserve user environment

```bash
sudo -E printenv
# Runs command keeping user environment variables
```

---

## 3) Subcommands Examples & Explanation

`sudo` does not have subcommands in the traditional sense like `docker`. Instead, it wraps other commands with elevated privileges.

### Examples

* Running administrative commands

```bash
sudo apt update
# Updates package lists as root
```

```bash
sudo systemctl restart nginx
# Restarts nginx service
```

* Running a command as another user

```bash
sudo -u postgres psql
# Opens PostgreSQL shell as postgres user
```

* Running a background command

```bash
sudo -b tar -czf backup.tar.gz /home/user/data
# Compresses files in background with root privileges
```

* Preserving environment variables

```bash
sudo -E env
# Shows environment while preserving user variables
```

* Login shell

```bash
sudo -i
# Switches to root with full login environment
```

---

## Notes & Best Practices

* Always use `sudo` for administrative tasks instead of logging in as root.
* Use `-u` to run commands as different users safely.
* Combine `-i` or `-s` for interactive root shells when necessary.
* Use `-k` to force password re-prompt for sensitive operations.
* Avoid running scripts with `sudo` unless required.
* Check allowed commands with `sudo -l` to prevent accidental privilege escalation.

---

## Sources & Verification

Derived from `sudo --help`, `man sudo`, and Ubuntu 22.04 official documentation.
