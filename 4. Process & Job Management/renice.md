# RENICE — Exhaustive Command & Flags Reference

Complete options, examples, and short explanations for **renice** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `renice` — Description

`renice` is used to alter the scheduling priority (niceness) of running processes. It adjusts CPU scheduling priority without stopping the process.

* Niceness ranges from **-20** (highest priority) to **19** (lowest priority).
* Can target processes by **PID**, **user**, **group**, or **terminal (TTY)**.

---

## 2) Global Options & Explanation

* `-n, --increment` : Specify the new niceness value

```bash
renice -n 5 -p 1234
# Sets process 1234 niceness to 5
```

* `-p, --pid` : Target process by PID (default if no other option given)

```bash
renice -n 10 -p 4321
# Changes niceness of PID 4321 to 10
```

* `-g, --groupp` : Target processes by group ID

```bash
renice -n -5 -g 1000
# Raises priority (negative niceness) of all processes in group 1000
```

* `-u, --user` : Target all processes of a specific user

```bash
renice -n 8 -u alice
# Sets niceness of all alice’s processes to 8
```

* `-t, --tty` : Target all processes attached to a terminal

```bash
renice -n 3 -t pts/1
# Adjust niceness of all processes on terminal pts/1
```

* `-h, --help` : Display help

```bash
renice --help
# Shows usage information
```

* `--version` : Display version

```bash
renice --version
# Shows renice version
```

---

## 3) Examples & Explanation

### By Process ID (PID)

```bash
renice -n 10 -p 1234
# Sets niceness of PID 1234 to 10
```

### By User

```bash
renice -n 5 -u bob
# Changes all bob’s processes to niceness 5
```

### By Group

```bash
renice -n -5 -g 2000
# Raises priority of all processes in group 2000
```

### By Terminal (TTY)

```bash
renice -n 3 -t pts/2
# Adjusts priority of all processes running on pts/2
```

### Multiple Targets

```bash
renice -n 7 -p 1111 2222 3333
# Sets niceness of multiple PIDs simultaneously
```

### Using Default Option (PID)

```bash
renice 8 1234
# Equivalent to: renice -n 8 -p 1234
```

---

## Notes & Best Practices

* Only root can increase process priority (negative niceness).
* Normal users can only lower priority (increase niceness).
* Niceness affects CPU scheduling, not I/O priority.
* Use `ps -o pid,user,ni,cmd` to check current niceness values.
* Combining with `top` or `htop` helps visualize priority impact.

---

## Sources & Verification

Derived from `man renice` and `renice --help` on Ubuntu 22.04.
