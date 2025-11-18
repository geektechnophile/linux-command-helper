# WATCH — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **watch** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `watch` — Description

`watch` runs a command repeatedly, displaying its output and updating the display at a fixed interval. It is useful for monitoring changes in command output over time, such as system stats or log files.

---

## 2) Global Flags Examples & Explanation

* `-n, --interval <seconds>` : Specify update interval in seconds (default 2s)

```bash
watch -n 5 df -h
# Updates disk usage every 5 seconds
```

* `-d, --differences[=permanent]` : Highlight changes between updates

```bash
watch -d free -h
# Highlights memory changes
```

* `-t, --no-title` : Turn off the header showing interval, command, and time

```bash
watch -t date
# Displays only date without header
```

* `-g, --chgexit` : Exit when output changes

```bash
watch -g ls /tmp
# Exits watch when directory contents change
```

* `-b, --beep` : Beep when command has a non-zero exit

```bash
watch -b ping -c1 google.com
# Alerts if ping fails
```

* `--color` : Interpret ANSI color codes in output

```bash
watch --color ls --color=auto
# Preserves colors in output
```

---

## 3) Usage Examples & Explanation

### System Monitoring

* Monitor memory usage:

```bash
watch -n 3 free -h
# Shows memory usage updated every 3 seconds
```

* Monitor disk usage:

```bash
watch -d df -h
# Highlights changes in disk space
```

* Monitor CPU and process stats:

```bash
watch -n 2 "ps aux --sort=-%cpu | head -n 10"
# Shows top 10 CPU-consuming processes every 2 seconds
```

### Directory / File Changes

* Watch directory contents:

```bash
watch -g ls -l /var/log
# Exits when contents of /var/log change
```

* Track a log file:

```bash
watch tail -n 10 /var/log/syslog
# Shows last 10 lines of syslog, updated every 2 seconds
```

### Custom Command Execution

* Show network interfaces:

```bash
watch -n 5 ip a
# Updates network interface details every 5 seconds
```

* Ping host continuously with alert on failure:

```bash
watch -b ping -c1 8.8.8.8
# Beeps if ping fails
```

---

## Notes & Best Practices

* Use `-n` to adjust interval based on command cost; frequent updates for lightweight commands, longer intervals for heavy commands.
* Combine `-d` to quickly spot changes.
* Use quotes around complex commands or pipelines.
* `watch` can be terminated anytime with `Ctrl+C`.
* `watch` is ideal for real-time monitoring without installing additional tools.
* Use `--color` for commands that produce colorized output like `ls --color=auto`.

---

## Sources & Verification

Derived from `watch --help` and `man watch` on Ubuntu 22.04.
