# TIMEOUT — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **timeout** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `timeout` — Description

`timeout` runs a command and imposes a time limit. If the command runs longer than the specified duration, it is terminated. Useful for scripting, automation, and preventing long-running processes from hanging.

---

## 2) Global Flags Examples & Explanation

* `-s, --signal SIGNAL` : Specify signal to send on timeout

```bash
timeout -s SIGKILL 5s sleep 10
# Sends SIGKILL after 5 seconds if sleep hasn't finished
```

* `-k, --kill-after DURATION` : Force kill if command doesn’t exit after initial signal

```bash
timeout -k 2s 5s sleep 10
# Sends default SIGTERM after 5s, then SIGKILL 2s later if still running
```

* `--preserve-status` : Return command’s exit status if it finishes before timeout

```bash
timeout --preserve-status 3s true
# Exits with 0 instead of timeout exit code
```

* `--foreground` : Run command in foreground (required for interactive commands)

```bash
timeout --foreground 10s top
# Allows interactive top session terminated after 10 seconds
```

* `-v, --verbose` : Print diagnostic messages when command times out

```bash
timeout -v 2s sleep 5
# Prints timeout notification when 2s reached
```

---

## 3) Command Usage Examples & Explanation

### Basic Usage

```bash
timeout 5s sleep 10
# Terminates sleep after 5 seconds
```

```bash
timeout 1m ping google.com
# Stops ping after 1 minute
```

### Using Signals

```bash
timeout -s SIGINT 10s long_running_task.sh
# Sends SIGINT to task after 10 seconds
```

### Force Kill After Grace Period

```bash
timeout -k 5s 10s myscript.sh
# Sends SIGTERM after 10s, SIGKILL 5s later if still running
```

### Preserve Exit Status

```bash
timeout --preserve-status 3s bash -c "exit 7"
# Exits with 7 (command exit) instead of 124 (timeout exit)
```

### Foreground Interactive Command

```bash
timeout --foreground 15s vim myfile.txt
# Allows editing for 15s then terminates vim
```

---

## Notes & Best Practices

* Default signal is `SIGTERM` if not specified with `-s`.
* Timeout duration can be specified in `s` (seconds), `m` (minutes), `h` (hours), or `d` (days).
* Return code `124` indicates command was terminated by timeout.
* Combining `-k` with `-s` ensures processes that ignore signals are forcefully terminated.
* Use `--foreground` for interactive programs like editors or shells.

---

## Sources & Verification

Derived from `timeout --help` and `man timeout` on Ubuntu 22.04.
