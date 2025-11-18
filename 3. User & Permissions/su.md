# SU — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **su** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `su` — Description

The `su` command (substitute user) is used to switch to another user account in the system. By default, it switches to the root user. It can also be used to run commands as another user without logging out.

---

## 2) Global Flags Examples & Explanation

* `-` or `-l`, `--login` : Start a login shell as the target user

```bash
su - username
# Switches to 'username' and loads login environment
```

* `-c`, `--command` : Execute a single command as the target user

```bash
su -c "ls /root" root
# Runs 'ls /root' as root user
```

* `-s`, `--shell` : Specify shell to use

```bash
su -s /bin/bash username
# Switches to 'username' using /bin/bash shell
```

* `-m`, `-p`, `--preserve-environment` : Preserve the current environment

```bash
su -m username
# Keeps environment variables unchanged
```

* `-` with user : Switch to root login shell

```bash
su -
# Switches to root user with login shell
```

---

## 3) Usage Examples & Explanation

### Switch User

* Basic root switch

```bash
su
# Prompts for root password and switches to root
```

* Switch to another user

```bash
su john
# Prompts for 'john' password and switches to user 'john'
```

* Switch user with login environment

```bash
su - john
# Loads 'john' login environment
```

### Run Commands as Another User

* Run single command as root

```bash
su -c "apt update" root
# Executes 'apt update' as root
```

* Run command as another user without full login

```bash
su -s /bin/bash john -c "echo $HOME"
# Runs command using /bin/bash shell for 'john'
```

### Preserve Environment

* Keep environment variables while switching

```bash
su -m john
# Switch to 'john' but preserve current env variables
```

---

## Notes & Best Practices

* Always use `su -` for full login environment to ensure proper path and environment variables.
* Use `su -c` for one-off commands without switching interactive shell.
* Avoid running GUI applications with `su` — prefer `sudo` for safer privilege escalation.
* Keep root password secure; prefer `sudo` for administrative tasks when possible.
* Use `exit` or `Ctrl+D` to return to previous user session.

---

## Sources & Verification

Derived from `man su` and `su --help` on Ubuntu 22.04.
