# KILLALL — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **killall** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `killall` — Description

`killall` is a command-line utility used to terminate processes by name instead of PID. Unlike `kill`, which requires process IDs, `killall` allows targeting processes directly with their executable name.

---

## 2) Global Flags Examples & Explanation

* `-i`, `--interactive` : Ask for confirmation before killing each process

```bash
killall -i firefox
# Prompts before killing each firefox process
```

* `-v`, `--verbose` : Display which processes are killed

```bash
killall -v apache2
# Prints message for each killed process
```

* `-q`, `--quiet` : Suppress output messages

```bash
killall -q apache2
# Kills without printing messages
```

* `-e`, `--exact` : Match exact process names

```bash
killall -e python
# Kills only processes named exactly 'python'
```

* `-I`, `--ignore-case` : Ignore case when matching process names

```bash
killall -I nginx
# Kills 'nginx', 'NGINX', etc.
```

* `-s SIGNAL`, `--signal SIGNAL` : Specify which signal to send (default: SIGTERM)

```bash
killall -s SIGKILL firefox
# Forcefully kills all firefox processes
```

* `-u USER`, `--user USER` : Kill processes owned by specific user

```bash
killall -u gecko firefox
# Kills firefox processes owned by user 'gecko'
```

* `-w`, `--wait` : Wait for all killed processes to exit

```bash
killall -w apache2
# Waits until all apache2 processes are terminated
```

---

## 3) Common Usage Examples & Explanation

### Killing by Process Name

```bash
killall firefox
# Sends SIGTERM to all firefox processes
```

```bash
killall -s SIGKILL firefox
# Forcefully terminates firefox processes
```

### Killing by User

```bash
killall -u gecko chrome
# Kills all chrome processes owned by 'gecko'
```

### Interactive Kill

```bash
killall -i python
# Asks before killing each python process
```

### Case-Insensitive Kill

```bash
killall -I nginx
# Kills nginx processes regardless of case
```

### Wait for Process Termination

```bash
killall -w apache2
# Waits until all apache2 processes exit
```

---

## Notes & Best Practices

* Always double-check process names to avoid killing unintended processes.
* Use `-i` for critical system processes to prevent accidental termination.
* Combine `-s SIGKILL` only if processes do not respond to default SIGTERM.
* `killall` is more convenient than `kill` for multiple processes with the same name.
* Avoid using `killall` on root-owned system processes without care; it may destabilize the system.

---

## Sources & Verification

Derived from `killall --help` and `man killall` on Ubuntu 22.04.
