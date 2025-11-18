# NICE — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **nice** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `nice` — Description

The `nice` command is used to start a process with a modified scheduling priority. It allows you to influence the CPU time allocation for a command. Lower priority processes consume CPU when higher priority processes are idle.

---

## 2) Global Flags Examples & Explanation

* `-n`, `--adjustment=N` : Set the nice value adjustment (from -20 to 19)

```bash
nice -n 10 command
# Starts 'command' with a niceness of 10 (lower priority)
```

* `--version` : Display version information

```bash
nice --version
# Shows version of the nice utility
```

* `--help` : Show help message

```bash
nice --help
# Displays usage instructions
```

---

## 3) Usage Examples & Explanation

### Start Command with Default Niceness

```bash
nice command
# Starts 'command' with default niceness 10 (depends on system)
```

### Start Command with Specific Niceness

```bash
nice -n 5 command
# Starts 'command' with niceness of 5 (slightly lower priority than default)
```

### Run Command with Lower Priority (Higher Niceness)

```bash
nice -n 15 long_running_task.sh
# Runs task with lower CPU priority
```

### Run Command with Higher Priority (Requires Root)

```bash
sudo nice -n -10 critical_task.sh
# Runs task with higher priority (requires superuser)
```

### Check Current Niceness of a Running Process

```bash
ps -o pid,ni,cmd -p <PID>
# Shows process ID, nice value, and command
```

---

## Notes & Best Practices

* Niceness values range from **-20 (highest priority)** to **19 (lowest priority)**.
* Only the superuser can decrease the nice value (increase priority).
* Combining `nice` with `nohup` or `&` allows long-running tasks to run in the background without terminal interruption.
* Useful for balancing CPU usage between interactive and batch processes.
* `top` or `htop` can be used to monitor process priorities in real time.

---

## Sources & Verification

Derived from `nice --help`, `man nice`, and Ubuntu 22.04 system documentation.
