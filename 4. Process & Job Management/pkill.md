# PKILL — Exhaustive Command & Flags Reference

Complete flags, examples, and short explanations for **pkill** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `pkill` — Description

`pkill` is used to send signals to processes based on their name, user, group, terminal, or other attributes. It is commonly used to terminate or control processes without needing their PID.

---

## 2) Global Flags Examples & Explanation

* `-e` : Display the process name that matched

```bash
pkill -e firefox
# Shows 'firefox' for each process killed
```

* `-i` : Case-insensitive matching

```bash
pkill -i Firefox
# Matches 'firefox', 'FIREFOX', etc.
```

* `-n` : Kill the newest matching process

```bash
pkill -n firefox
# Kills the most recently started 'firefox' process
```

* `-o` : Kill the oldest matching process

```bash
pkill -o firefox
# Kills the earliest started 'firefox' process
```

* `-u <user>` : Match processes of a specific user

```bash
pkill -u gecko firefox
# Kills 'firefox' processes belonging to user 'gecko'
```

* `-t <terminal>` : Match processes on a specific terminal

```bash
pkill -t pts/2 bash
# Kills 'bash' processes running on terminal pts/2
```

* `-P <ppid>` : Match child processes of a parent PID

```bash
pkill -P 1234
# Kills all processes whose parent PID is 1234
```

* `-f` : Match against full command line, not just process name

```bash
pkill -f "python3 myscript.py"
# Kills processes where the command line contains 'python3 myscript.py'
```

* `-signal` : Specify signal to send (default is SIGTERM)

```bash
pkill -9 firefox
# Sends SIGKILL to all 'firefox' processes
```

* `-c` : Count matching processes instead of killing

```bash
pkill -c firefox
# Outputs number of matching 'firefox' processes
```

* `-l` : List signal names

```bash
pkill -l
# Shows all signal names
```

---

## 3) Examples & Explanation

### Basic Usage

```bash
pkill firefox
# Terminates all processes named 'firefox' with SIGTERM
```

### Case-Insensitive Kill

```bash
pkill -i Chrome
# Terminates all 'chrome' processes ignoring case
```

### Kill with Specific Signal

```bash
pkill -9 myapp
# Forcefully kills 'myapp' processes with SIGKILL
```

### Kill Processes of Specific User

```bash
pkill -u gecko gedit
# Kills all 'gedit' processes belonging to user 'gecko'
```

### Kill Child Processes of a PID

```bash
pkill -P 4321
# Kills all child processes of PID 4321
```

### Kill by Full Command Line

```bash
pkill -f "python3 server.py"
# Kills processes whose command line contains 'python3 server.py'
```

### Kill Newest or Oldest Matching Process

```bash
pkill -n firefox
# Kills the most recently started 'firefox' process

pkill -o firefox
# Kills the oldest 'firefox' process
```

### Count Matching Processes

```bash
pkill -c firefox
# Outputs the number of 'firefox' processes
```

---

## Notes & Best Practices

* Default signal is `SIGTERM`. Use `-9` (SIGKILL) only if necessary.
* Use `-f` carefully; it can match more than expected.
* Combine `-u` to restrict scope to a particular user.
* Test with `-c` before killing to avoid accidental termination.
* Avoid running `pkill` as root unless intended.
* Prefer `pkill -e` to confirm which processes are being affected.

---

## Sources & Verification

Derived from `pkill --help` and `man pkill` on Ubuntu 22.04.
