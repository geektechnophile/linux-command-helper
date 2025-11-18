# ATOP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **atop** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `atop` — Description

`atop` is an advanced system and process monitoring tool that provides detailed real-time and historical information about CPU, memory, disk, and network usage on Linux systems. Unlike `top`, it can log system activity over time for later analysis.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help and usage

```bash
atop -h
# Displays help with all options
```

* `-V`, `--version` : Show version information

```bash
atop -V
# Displays atop version
```

* `-r <file>` : Read previously logged atop data

```bash
atop -r /var/log/atop/atop_20251119
# Reads historical atop log file
```

* `-w <file>` : Write output to a file for later analysis

```bash
atop -w /var/log/atop/atop_20251119
# Writes monitoring data to file
```

* `-b <time>` : Begin logging at a specific time

```bash
atop -b 12:00 -w /var/log/atop/atop_noon
# Starts logging from 12:00
```

* `-e <time>` : End logging at a specific time

```bash
atop -b 12:00 -e 14:00 -w /var/log/atop/atop_noon
# Logs data between 12:00 and 14:00
```

* `-P` : Display per-process statistics only

```bash
atop -P
# Shows process-level resource usage
```

* `-M` : Display memory statistics only

```bash
atop -M
# Focuses on memory usage
```

* `-d` : Display disk I/O statistics only

```bash
atop -d
# Shows disk I/O information
```

* `-n` : Display network statistics only

```bash
atop -n
# Shows network usage per interface
```

* `-c` : Display CPU statistics only

```bash
atop -c
# Shows CPU usage
```

---

## 3) Subcommands Examples & Explanation

### Real-Time Monitoring

* Launch atop with default view:

```bash
sudo atop
# Displays system and process statistics in real-time
```

* Show only processes consuming CPU:

```bash
sudo atop -c
# Displays only CPU stats
```

* Show only memory usage:

```bash
sudo atop -M
# Displays memory stats
```

* Show only disk I/O:

```bash
sudo atop -d
# Displays disk read/write statistics
```

* Show only network usage:

```bash
sudo atop -n
# Displays network stats per interface
```

### Logging System Activity

* Start logging system metrics to a file every 10 seconds:

```bash
sudo atop -w /var/log/atop/atop.log 10
# Writes log file for later analysis
```

* Stop logging at a specific time:

```bash
sudo atop -b 12:00 -e 14:00 -w /var/log/atop/atop.log
# Logs system activity between 12:00 and 14:00
```

### Reading Historical Data

* Read and navigate a previously logged file:

```bash
sudo atop -r /var/log/atop/atop.log
# Opens recorded system activity for review
```

* Navigate forward/backward in log:

```
t  # Next timestamp
T  # Previous timestamp
```

* Filter by process ID or command name:

```bash
sudo atop -r /var/log/atop/atop.log -P
# Shows process-level details from log
```

---

## Notes & Best Practices

* `atop` requires root privileges for detailed monitoring (`sudo` recommended).
* Combine `-b` and `-e` for scheduled logging.
* Use `-w` to store logs for later forensic or performance analysis.
* Navigate logs interactively using `t` (forward) and `T` (backward).
* Use filtering options (`-P`, `-M`, `-d`, `-n`, `-c`) to focus on specific metrics and reduce clutter.
* `atop` logs are binary; use `-r` to read them.

---

## Sources & Verification

Derived from `atop --help` and `man atop` on Ubuntu 22.04.
