# TOP — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **top** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `top` — Description

`top` is a real-time task monitoring tool in Linux that provides a dynamic view of running processes, system resource usage (CPU, memory, swap), and process statistics. It is commonly used for system performance analysis and process management.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--batch` : Batch mode for scripting (non-interactive)

```bash
top -b -n 1
# Outputs process info once for scripting or logging
```

* `-d SECONDS`, `--delay=SECONDS` : Set delay between updates

```bash
top -d 5
# Refreshes process list every 5 seconds
```

* `-n ITERATIONS`, `--iterations=ITERATIONS` : Number of iterations before exit

```bash
top -b -n 3
# Runs top in batch mode for 3 iterations
```

* `-p PID`, `--pid=PID` : Monitor specific process ID(s)

```bash
top -p 1234,5678
# Shows only processes with PIDs 1234 and 5678
```

* `-u USER`, `--user=USER` : Show processes for a specific user

```bash
top -u gecko
# Displays processes owned by user gecko
```

* `-o FIELD`, `--sort=FIELD` : Sort output by a specific field

```bash
top -o %MEM
# Sorts processes by memory usage
```

* `-i`, `--idle` : Ignore idle processes

```bash
top -i
# Displays only active processes
```

* `-H`, `--threads` : Show threads

```bash
top -H
# Displays threads in addition to processes
```

* `-c`, `--command` : Show full command line

```bash
top -c
# Displays complete command instead of just the program name
```

---

## 3) Interactive Commands While Running `top`

### Process Navigation & Control

* `k` : Kill a process by PID

```text
k
# Prompts for PID to terminate
```

* `r` : Renice a process by PID

```text
r
# Change priority of a process
```

* `s` : Change update interval

```text
s
# Enter new delay in seconds
```

* `u` : Filter by user

```text
u
# Enter username to show only their processes
```

* `f` : Add/Remove fields

```text
f
# Customize displayed columns
```

* `o` : Change sort order

```text
o
# Sort by specific column interactively
```

* `h` or `?` : Show help

```text
h
# Displays help screen for top commands
```

* `q` : Quit top

```text
q
# Exit the top program
```

---

### Example Usages

```bash
top
# Launch interactive top with default settings

top -b -n 1
# Output current process snapshot once (suitable for logging)

top -u root
# Show processes owned by root

top -p 1234 -d 2
# Monitor process with PID 1234, refreshing every 2 seconds

top -o %CPU
# Sort processes by CPU usage
```

---

## Notes & Best Practices

* Use batch mode `-b -n` for logging or scripting.
* Combine `-u` and `-o` to monitor specific user processes by resource usage.
* Use `-p` to track critical processes.
* Use interactive commands for on-the-fly process management without restarting `top`.
* Prefer sorting by `%CPU` or `%MEM` to quickly identify resource-intensive processes.

---

## Sources & Verification

Derived from `top --help`, `man top`, and Ubuntu 22.04 official documentation.
