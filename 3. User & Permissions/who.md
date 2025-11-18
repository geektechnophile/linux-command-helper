# WHO — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **who** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `who` — Description

The `who` command displays information about users currently logged into the system. It shows username, terminal, login time, and originating host.

---

## 2) Global Flags Examples & Explanation

* `-a`, `--all` : Show all available information

```bash
who -a
# Displays all information including dead processes, runlevel, and logins
```

* `-b`, `--boot` : Show last system boot time

```bash
who -b
# Displays the time when the system was last booted
```

* `-d`, `--dead` : Show dead processes

```bash
who -d
# Lists terminated processes associated with terminals
```

* `-H`, `--heading` : Show column headers

```bash
who -H
# Displays headers for USER, TTY, DATE, TIME, and COMMENT
```

* `-m` : Show only current terminal

```bash
who -m
# Displays information for the current terminal only
```

* `-q`, `--count` : Show login names and total count

```bash
who -q
# Prints usernames and total number of logged-in users
```

* `-r`, `--runlevel` : Show current runlevel

```bash
who -r
# Displays current system runlevel
```

* `-T`, `--mesg` : Show whether terminals allow messages

```bash
who -T
# Displays '+' if writable, '-' if not, '?' if unknown
```

* `-u`, `--users` : Show idle time

```bash
who -u
# Lists users along with idle time and PID
```

---

## 3) Usage Examples & Explanation

* Basic usage

```bash
who
# Displays users currently logged in
```

* Show all information

```bash
who -a
# Combines multiple options to display detailed system info
```

* Show last boot time

```bash
who -b
# Useful to check uptime since last boot
```

* Count logged-in users

```bash
who -q
# Quick overview of who is logged in and total count
```

* Show current runlevel

```bash
who -r
# Displays system runlevel for administrative purposes
```

* Show users with idle times

```bash
who -u
# Useful for monitoring user activity
```

* Show terminals and message permission

```bash
who -T
# Shows '+' if you can write to the terminal, '-' if not
```

---

## Notes & Best Practices

* Combine flags to get richer output, e.g., `who -aH`.
* Use `who -b` or `who -r` for system administrative checks.
* The command is useful for monitoring multiple sessions on servers.
* For scripting, `who -q` is convenient to get user counts.
* Combine with `grep` to search specific users:

```bash
who | grep username
# Checks if a specific user is logged in
```

---

## Sources & Verification

Derived from `who --help` and `man who` on Ubuntu 22.04.
