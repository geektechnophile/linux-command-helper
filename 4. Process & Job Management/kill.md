# KILL — Exhaustive Command & Flags Reference

Complete options, signals, examples, and short explanations for **kill** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `kill` — Description

The `kill` command is used to send signals to processes by their PID (Process ID). Although commonly used to terminate processes, it can send any signal supported by the system.

---

## 2) Global Options Examples & Explanation

* `-s SIGNAL`, `--signal SIGNAL` : Specify the signal to send

```bash
kill -s SIGTERM 1234
# Sends SIGTERM to process 1234
```

* `-l`, `--list` : List all available signals

```bash
kill -l
# Displays all signal names with numbers
```

* `-L` : Same as -l (POSIX compatibility)

```bash
kill -L
# Lists all signals
```

* `-q SIGNAL` : (bash built-in) send signal quietly (some shells)

* `-p` : Show PID of process without sending signal

```bash
kill -p 1234
# Displays PID 1234 without sending signal
```

* `-0` : Check if process exists without sending a signal

```bash
kill -0 1234
# Returns success if process exists, does not terminate
```

---

## 3) Signals & Common Usage Examples

### Termination Signals

* `SIGTERM (15)` : Graceful termination (default)

```bash
kill 1234
# Sends SIGTERM to PID 1234
```

* `SIGKILL (9)` : Forceful termination, cannot be ignored

```bash
kill -9 1234
# Immediately terminates process 1234
```

* `SIGHUP (1)` : Hangup, often used to reload config

```bash
kill -HUP 1234
# Sends SIGHUP to reload process 1234
```

* `SIGINT (2)` : Interrupt, same as Ctrl+C

```bash
kill -INT 1234
# Sends interrupt signal
```

* `SIGSTOP` : Stop (pause) process

```bash
kill -STOP 1234
# Suspends the process
```

* `SIGCONT` : Resume a stopped process

```bash
kill -CONT 1234
# Resumes process after STOP
```

---

### Kill Multiple Processes

```bash
kill 1234 5678 9012
# Sends SIGTERM to all listed PIDs
```

### Using `pgrep` or `pidof` with `kill`

```bash
kill $(pgrep nginx)
# Terminates all processes matching 'nginx'
```

```bash
kill $(pidof firefox)
# Kills all firefox instances
```

---

## Notes & Best Practices

* Always try `SIGTERM` before `SIGKILL` to allow graceful shutdown.
* Use `kill -0 <PID>` to verify if a process exists before attempting termination.
* Combine `pgrep` or `pidof` to target processes by name instead of manually finding PIDs.
* Be cautious when sending `SIGKILL` to system processes; it can cause instability.
* Avoid sending signals to multiple unrelated PIDs at once without verification.
* Use `kill -l` to check correct signal names and numbers.

---

## Sources & Verification

Derived from `kill --help` and `man kill` on Ubuntu 22.04.
