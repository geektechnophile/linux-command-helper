# UPTIME — Exhaustive Command & Flags Reference

Complete options, examples, and short explanations for **uptime** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `uptime` — Description

The `uptime` command shows how long the system has been running, the number of users currently logged in, and the system load averages for the past 1, 5, and 15 minutes.

---

## 2) Global Flags Examples & Explanation

* `-p`, `--pretty` : Show uptime in a human-readable format

```bash
uptime -p
# up 3 hours, 15 minutes
```

* `-s`, `--since` : Show the system boot time

```bash
uptime -s
# 2025-11-19 01:02:45
```

* `-V`, `--version` : Display version information

```bash
uptime -V
# uptime from procps-ng 3.3.17
```

* `-h`, `--help` : Show help message

```bash
uptime -h
# Displays usage and options
```

---

## 3) Usage Examples & Explanation

* Basic uptime display

```bash
uptime
#  02:15:30 up 3 days,  4:12,  2 users,  load average: 0.12, 0.15, 0.10
```

* Human-readable uptime

```bash
uptime -p
# up 3 days, 4 hours, 12 minutes
```

* Show system boot time

```bash
uptime -s
# 2025-11-16 22:03:10
```

* Combine with other commands (example: show only load average)

```bash
uptime | awk -F'load average:' '{ print $2 }'
# 0.12, 0.15, 0.10
```

---

## Notes & Best Practices

* Use `uptime -p` for readability in scripts or reports.
* `uptime -s` is useful for logging or monitoring system start times.
* Combine `uptime` with `awk` or `cut` to extract load averages for automated monitoring.
* Works on any Linux system with procps-ng installed.

---

## Sources & Verification

Derived from `man uptime` and `uptime --help` on Ubuntu 22.04.
