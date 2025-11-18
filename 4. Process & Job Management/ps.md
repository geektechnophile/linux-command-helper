# PS — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **ps** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `ps` — Description

`ps` (process status) displays information about active processes on the system. It provides details such as PID, CPU usage, memory usage, and process owner. It's widely used for process monitoring and management.

---

## 2) Global Flags Examples & Explanation

* `-A`, `--all` : Show all processes

```bash
ps -A
# Lists all processes on the system
```

* `-e` : Same as `-A`

```bash
ps -e
# Lists all processes
```

* `-f` : Full-format listing

```bash
ps -ef
# Displays UID, PID, PPID, C, STIME, TTY, TIME, CMD
```

* `-u <user>` : Show processes for a specific user

```bash
ps -u root
# Lists processes owned by root
```

* `-U <user>` : Show processes by real user ID

```bash
ps -U gecko
# Lists processes by real user gecko
```

* `-o <format>` : Custom output format

```bash
ps -eo pid,ppid,cmd,%mem,%cpu
# Shows only selected columns
```

* `-p <pid>` : Select by PID

```bash
ps -p 1234
# Shows details for process ID 1234
```

* `--sort` : Sort output

```bash
ps aux --sort=-%mem
# Sorts processes by memory usage descending
```

* `x` : Show processes without controlling terminal

```bash
ps aux
# Lists all processes including daemons
```

---

## 3) Subcommands / Options Examples & Explanation

### User-Oriented Commands

* `ps u`

```bash
ps u
# Displays processes with user-oriented format (USER, PID, %CPU, %MEM, COMMAND)
```

* `ps U <user>`

```bash
ps U gecko
# Shows processes by real user gecko
```

### Standard Syntax

* `ps -ef`

```bash
ps -ef
# Full-format listing of all processes
```

* `ps -eF`

```bash
ps -eF
# Extra full-format listing with additional fields
```

### BSD Syntax

* `ps aux`

```bash
ps aux
# Shows all processes with detailed info
```

* `ps axu --sort=-%cpu`

```bash
ps axu --sort=-%cpu
# Sorts all processes by CPU usage descending
```

### Filtering & Selection

* `ps -p <pid> -o pid,cmd,%cpu,%mem`

```bash
ps -p 1234 -o pid,cmd,%cpu,%mem
# Displays only selected fields for PID 1234
```

* `ps -C <command>`

```bash
ps -C sshd
# Shows all processes with command name sshd
```

* `ps --ppid <pid>`

```bash
ps --ppid 1
# Shows all child processes of PID 1
```

---

## Notes & Best Practices

* Combine `-ef` or `aux` for comprehensive process listings.
* Use `-o` to display only required columns for readability.
* Use `--sort` to find top CPU or memory consumers.
* `ps` captures a snapshot of processes at the moment; for continuous monitoring, use `top` or `htop`.
* Combine `ps` with `grep` to search for specific processes:

```bash
ps aux | grep nginx
# Finds nginx processes
```

---

## Sources & Verification

Derived from `ps --help` and `man ps` on Ubuntu 22.04.
