# DMESG — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **dmesg** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `dmesg` — Description

`dmesg` (diagnostic message) prints the kernel ring buffer messages, which include system startup logs, driver initialization, hardware events, and kernel warnings/errors. It's commonly used for debugging hardware and kernel issues.

---

## 2) Global Flags Examples & Explanation

* `-C`, `--clear` : Clear the kernel ring buffer

```bash
sudo dmesg -C
# Clears all current kernel messages
```

* `-c`, `--read-clear` : Read and then clear buffer

```bash
sudo dmesg -c
# Prints messages and clears buffer
```

* `-T`, `--ctime` : Show human-readable timestamps

```bash
dmesg -T
# Converts timestamps to readable format
```

* `-H`, `--human` : Colorized, human-readable output (similar to journalctl)

```bash
dmesg -H
# Displays messages with highlighting
```

* `-f`, `--facility` : Filter by kernel message facility (e.g., kern, auth)

```bash
dmesg -f kern
# Shows only kernel messages
```

* `-l`, `--level` : Filter by log level (emerg, alert, crit, err, warn, notice, info, debug)

```bash
dmesg -l err,warn
# Displays only error and warning messages
```

* `-n`, `--console-level` : Set the level of messages printed to console

```bash
sudo dmesg -n 3
# Only prints messages of level 3 (err) or higher to console
```

* `--kernel` : Show kernel messages only (default behavior)

```bash
dmesg --kernel
# Explicitly shows kernel messages
```

* `--userspace` : Show userspace messages (if supported)

```bash
dmesg --userspace
# Filters userspace generated messages
```

* `--color=always|never|auto` : Control colored output

```bash
dmesg --color=always
# Forces color output
```

---

## 3) Subcommands / Common Usage Examples & Explanation

### Viewing Kernel Messages

* Basic output

```bash
dmesg
# Prints all kernel ring buffer messages
```

* Human-readable timestamps

```bash
dmesg -T
# Shows messages with readable date/time
```

* Follow new messages in real-time

```bash
dmesg -w
# Watches and prints new kernel messages as they arrive
```

* Filter messages by level

```bash
dmesg -l err
# Shows only error messages
```

* Filter messages by facility

```bash
dmesg -f auth
# Shows authentication-related kernel messages
```

### Debugging Hardware

* Check PCI devices

```bash
dmesg | grep -i pci
# Filters kernel messages containing "pci"
```

* Check USB devices

```bash
dmesg | grep -i usb
# Filters USB-related kernel messages
```

* Check disk or storage issues

```bash
dmesg | grep -i sd
# Shows messages related to SCSI/SATA drives
```

### Buffer Management

* Clear the buffer

```bash
sudo dmesg -C
# Clears kernel ring buffer
```

* Read and clear

```bash
sudo dmesg -c
# Prints messages and clears buffer
```

---

## Notes & Best Practices

* Use `sudo` for full access to kernel messages.
* `dmesg -T` is helpful to correlate messages with real-time events.
* Use filtering (`grep`, `-f`, `-l`) to focus on relevant logs.
* Combine `-w` with `-T` for live monitoring with readable timestamps.
* Clearing the buffer (`-C`) can help during debugging sessions to isolate new events.
* Check hardware issues immediately after plugging devices to catch early messages.
* Colorized output (`-H` or `--color`) improves readability for large logs.

---

## Sources & Verification

Derived from `dmesg --help`, `man dmesg`, and Ubuntu 22.04 kernel documentation.
