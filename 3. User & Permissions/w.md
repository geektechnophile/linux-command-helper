# W — Exhaustive Command & Flags Reference

Complete usage, flags, examples, and short explanations for **w** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `w` — Description

The `w` command displays information about currently logged-in users and their processes, along with system uptime, load averages, and idle times.

---

## 2) Global Flags Examples & Explanation

* `-h` : Suppress header line

```bash
w -h
# Shows logged-in users without printing the header
```

* `-u` : Ignore username when determining idle time

```bash
w -u
# Displays user info ignoring idle time calculations
```

* `-s` : Short format (no login time, JCPU, PCPU)

```bash
w -s
# Provides concise output of users and processes
```

* `-f` : Toggle printing of remote host (from where user is logged in)

```bash
w -f
# Includes the remote host in output
```

* `-i` : Display IP address instead of hostname

```bash
w -i
# Shows user IP addresses instead of hostnames
```

* `-V` : Show version information

```bash
w -V
# Displays w command version
```

---

## 3) Usage Examples & Explanation

### Basic Usage

```bash
w
# Shows system uptime, load averages, and logged-in users with their activity
```

**Sample Output:**

```
 10:25:12 up 5 days,  2:01,  3 users,  load average: 0.12, 0.08, 0.05
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
alice    pts/0    192.168.1.5      09:15    3:21   0.12s  0.04s bash
bob      pts/1    192.168.1.6      09:45    1:05   0.25s  0.10s vim
charlie  pts/2    192.168.1.7      10:05    0.00s  0.20s  0.20s top
```

### Show Users Without Header

```bash
w -h
# Only lists user sessions without the column header
```

### Short Output

```bash
w -s
# Displays a compact view: USER, TTY, FROM, IDLE, WHAT
```

### Show Remote Host

```bash
w -f
# Includes the remote host from where user logged in
```

### Display IP Address

```bash
w -i
# Replaces hostname with IP address
```

---

## Notes & Best Practices

* `w` is useful for monitoring system usage in real-time.
* Combine `-h` and `-s` for minimal output suitable for scripts.
* Load averages indicate CPU demand over 1, 5, and 15 minutes.
* `IDLE` time shows inactivity per user session.
* `WHAT` column reflects the currently running command for each user.

---

## Sources & Verification

Derived from `w --help` and `man w` on Ubuntu 22.04.
