# STRACE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **strace** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `strace` — Description

`strace` is a diagnostic, debugging, and instructional tool for Linux. It intercepts and records system calls, signals, and process interactions made by a program, helping developers understand program behavior and troubleshoot errors.

---

## 2) Global Flags Examples & Explanation

* `-p PID` : Attach to an existing process

```bash
strace -p 12345
# Attaches strace to process with PID 12345
```

* `-o FILE` : Write output to a file

```bash
strace -o trace.log ls
# Saves strace output of ls command to trace.log
```

* `-e trace=SYSCALLS` : Trace specific system calls

```bash
strace -e trace=open,read,write cat file.txt
# Only traces open, read, write system calls
```

* `-f` : Trace child processes

```bash
strace -f ./myapp
# Follows and traces child processes spawned by myapp
```

* `-c` : Count system calls and report summary

```bash
strace -c ls
# Provides statistics of system calls made by ls
```

* `-t` : Prefix each line with time of the call

```bash
strace -t ls
# Shows timestamp for each system call
```

* `-T` : Show time spent in each call

```bash
strace -T ls
# Displays duration of each system call
```

* `-s SIZE` : Specify maximum string size to print

```bash
strace -s 100 cat file.txt
# Prints up to 100 characters of each string argument
```

* `-v` : Print all data, including non-printable characters

```bash
strace -v ls
# Prints full details of system call arguments
```

---

## 3) Subcommands / Use Cases Examples & Explanation

### Basic Program Tracing

```bash
strace ls
# Traces all system calls executed by ls command
```

### Attaching to Running Process

```bash
strace -p 5678
# Attaches to process PID 5678 and monitors system calls
```

### Filtering Specific System Calls

```bash
strace -e trace=open,close,read,write ./myapp
# Only traces file operations
```

### Tracing Child Processes

```bash
strace -f ./myapp
# Includes system calls made by forked/exec'ed child processes
```

### Output to File for Analysis

```bash
strace -o output.txt ./myapp
# Saves complete trace for later review
```

### Performance Analysis / Summary

```bash
strace -c ./myapp
# Provides count, time spent, and errors for each syscall
```

### Debugging Network Calls

```bash
strace -e trace=network curl http://example.com
# Traces network-related system calls
```

### Combined Options Example

```bash
strace -f -o trace.log -e trace=file,network ./myapp
# Traces file and network calls of myapp and its children, logs to trace.log
```

---

## Notes & Best Practices

* Use `-p` to attach to long-running processes without restarting them.
* Combine `-e trace=` with categories (`file`, `network`, `process`) to focus on relevant system calls.
* Use `-c` to get a performance overview of system calls.
* Redirect output to file (`-o`) for large or continuous traces.
* Avoid tracing system-critical processes unless necessary.
* `strace` is powerful for debugging, profiling, and learning how programs interact with the kernel.

---

## Sources & Verification

Derived from `strace --help`, `man strace`, and Ubuntu 22.04 official documentation.
