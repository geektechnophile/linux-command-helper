# HTOP — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **htop** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `htop` — Description

`htop` is an interactive process viewer and system monitor for Unix-like systems. It allows users to view, filter, and manage processes in real-time with a color-coded, scrollable interface. Unlike `top`, it supports mouse operation, horizontal scrolling, and tree view for process hierarchy.

---

## 2) Global Flags Examples & Explanation

* `-d`, `--delay=DELAY` : Set delay between updates (in tenths of a second)

```bash
htop -d 10
# Updates every 1 second
```

* `-u`, `--user=USER` : Show only processes of a specific user

```bash
htop -u gecko
# Filters processes to only user "gecko"
```

* `-p`, `--pid=PID[,PID...]` : Show only specified PIDs

```bash
htop -p 1234,5678
# Displays only processes 1234 and 5678
```

* `-C`, `--no-color` : Disable color output

```bash
htop -C
# Displays interface without colors
```

* `-s`, `--sort-key=COLUMN` : Sort by specified column at start

```bash
htop -s PERCENT_MEM
# Sorts processes by memory usage
```

* `-v`, `--version` : Show version information

```bash
htop -v
# Displays htop version
```

* `--help` : Show help with all options

```bash
htop --help
# Displays usage info
```

---

## 3) Interactive Keys & Functionality

### Process Management

* `F2` — Setup: Configure htop options, meters, and colors.
* `F3` — Search: Filter processes by name.
* `F4` — Filter: Show only processes matching a substring.
* `F5` — Tree view: Toggle process hierarchy view.
* `F6` — Sort by: Change the column for sorting processes.
* `F7` — Nice - : Decrease process priority.
* `F8` — Nice + : Increase process priority.
* `F9` — Kill: Send signal to selected process.
* `F10` — Quit: Exit htop.

### Mouse & Navigation

* Use arrow keys or mouse to scroll through processes.
* Click on column headers to sort.
* Horizontal scrolling supported with arrow keys or Shift+Arrow.

### Meters & System Info

* CPU meters: Shows usage per core.
* Memory & Swap meters: Visual usage graphs.
* Load average & uptime displayed at the top.
* Optional battery, network, or temperature meters.

---

## 4) Example Usage

* Run htop with default interface:

```bash
htop
# Opens interactive system monitor
```

* Monitor processes of a specific user:

```bash
htop -u root
# Shows only root's processes
```

* Sort processes by memory usage:

```bash
htop -s PERCENT_MEM
# Processes displayed in descending memory usage
```

* Focus on specific processes:

```bash
htop -p 1234,5678
# Only process IDs 1234 and 5678 are shown
```

* Run htop in monochrome (no colors):

```bash
htop -C
# Color output disabled
```

---

## Notes & Best Practices

* Use `F5` to view process tree for dependencies and parent-child relationships.
* Use `F9` carefully to avoid killing critical system processes.
* Filter (`F4`) and search (`F3`) can help identify resource-intensive processes quickly.
* Adjust update delay (`-d`) to balance responsiveness with CPU overhead.
* Combine user filter (`-u`) and PID filter (`-p`) to monitor specific workloads.

---

## Sources & Verification

Derived from `htop --help`, `man htop`, and Ubuntu 22.04 documentation.
