# TAIL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **tail** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tail` — Description

The `tail` command outputs the last part of files. By default, it displays the last 10 lines of each file. It is commonly used to monitor log files, view recent file content, or follow updates in real-time.

---

## 2) Global Flags Examples & Explanation

* `-n, --lines` : Output the last N lines

```bash
tail -n 20 /var/log/syslog
# Shows last 20 lines of syslog
```

* `-f, --follow` : Follow the file as it grows

```bash
tail -f /var/log/syslog
# Continuously displays new lines appended to the file
```

* `-F` : Follow the file and retry if it is rotated

```bash
tail -F /var/log/syslog
# Handles log rotation while following
```

* `-c, --bytes` : Output the last N bytes

```bash
tail -c 100 /var/log/syslog
# Displays last 100 bytes of syslog
```

* `--pid=PID` : With `-f`, terminate after process PID dies

```bash
tail -f --pid=1234 /var/log/syslog
# Stops following when process 1234 exits
```

* `-q, --quiet, --silent` : Suppress headers when multiple files are being read

```bash
tail -q -n 5 file1 file2
# Shows last 5 lines of each file without headers
```

* `-v, --verbose` : Always output headers with filenames

```bash
tail -v -n 5 file1 file2
# Shows last 5 lines with filenames as headers
```

---

## 3) Usage Examples & Explanation

### Basic Usage

* Display last 10 lines (default)

```bash
tail /var/log/syslog
# Shows last 10 lines
```

* Display last 50 lines

```bash
tail -n 50 /var/log/syslog
# Shows last 50 lines
```

* Display last 200 bytes

```bash
tail -c 200 /var/log/syslog
# Shows last 200 bytes
```

### Following Files

* Follow a log file in real-time

```bash
tail -f /var/log/syslog
# Continuously updates display with new lines
```

* Follow with process termination

```bash
tail -f --pid=1234 /var/log/syslog
# Stops following when process 1234 exits
```

* Handle log rotation

```bash
tail -F /var/log/syslog
# Automatically reopens file after rotation
```

### Multiple Files

* Display last 5 lines of multiple files with headers

```bash
tail -v -n 5 file1 file2
# Shows last 5 lines of each file with filenames
```

* Display last 5 lines of multiple files without headers

```bash
tail -q -n 5 file1 file2
# Shows last 5 lines without filenames
```

### Combining Options

* Follow multiple files in real-time

```bash
tail -f file1 file2
# Follows updates in both files simultaneously
```

* Display last 20 lines and follow

```bash
tail -n 20 -f /var/log/syslog
# Shows last 20 lines and keeps monitoring new lines
```

---

## Notes & Best Practices

* Use `-f` to monitor live logs.
* Combine `-n` with `-f` to limit initial output while following.
* Use `-F` instead of `-f` for log files that rotate.
* Use `--pid` to avoid leaving background `tail -f` processes running.
* For byte-specific output, prefer `-c` over `-n` when dealing with binary files.
* Suppress headers with `-q` when reading multiple files in scripts.
* Use `-v` for clarity when debugging multiple files.

---

## Sources & Verification

Derived from `tail --help` and `man tail` on Ubuntu 22.04.
