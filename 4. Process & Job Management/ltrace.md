# LTRACE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **ltrace** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `ltrace` — Description

`ltrace` is a diagnostic tool that intercepts and records dynamic library calls (library functions) made by a program and the signals received by it. It helps developers debug runtime behavior and trace library-level function calls.

---

## 2) Global Flags Examples & Explanation

* `-c` : Count time, calls, and errors for each function

```bash
ltrace -c ./myapp
# Summarizes calls with count, errors, and time spent
```

* `-f` : Follow child processes

```bash
ltrace -f ./myapp
# Traces function calls in child processes too
```

* `-S` : Print addresses with symbols

```bash
ltrace -S ./myapp
# Shows function addresses along with names
```

* `-i` : Print instruction pointer (IP) of function calls

```bash
ltrace -i ./myapp
# Displays IP for each library call
```

* `-p <pid>` : Attach to a running process

```bash
ltrace -p 12345
# Traces library calls of process with PID 12345
```

* `-l <lib>` : Trace only calls to specified library

```bash
ltrace -l libc.so.6 ./myapp
# Shows only calls to libc.so.6
```

* `-e <expr>` : Trace specific function(s)

```bash
ltrace -e malloc,free ./myapp
# Traces only malloc and free calls
```

* `-o <file>` : Redirect output to file

```bash
ltrace -o trace.log ./myapp
# Saves trace output to trace.log
```

* `-s <size>` : Set maximum string size to print

```bash
ltrace -s 256 ./myapp
# Prints up to 256 characters for string arguments
```

---

## 3) Usage Examples & Explanation

### Basic Usage

```bash
ltrace ./myapp
# Traces all library calls of myapp
```

### Attach to Running Process

```bash
ltrace -p 1234
# Attaches to PID 1234 and traces library calls
```

### Trace Specific Functions Only

```bash
ltrace -e fopen,fclose ./myapp
# Shows only fopen and fclose calls
```

### Follow Child Processes

```bash
ltrace -f ./myapp
# Traces myapp and any child processes it spawns
```

### Count Calls & Timing

```bash
ltrace -c ./myapp
# Outputs function call counts, total time, and errors
```

### Trace a Specific Library

```bash
ltrace -l libpthread.so.0 ./myapp
# Only traces calls to libpthread
```

### Redirect Output to File

```bash
ltrace -o trace.log ./myapp
# Saves trace output for later analysis
```

---

## Notes & Best Practices

* Use `-f` when tracing programs that spawn child processes.
* Combine `-e` to focus on functions of interest and reduce noise.
* `-s` is useful for printing long strings safely without truncation.
* Attach with `-p` cautiously on production processes to avoid disruption.
* Use output redirection `-o` for large traces to prevent terminal overflow.
* For performance-sensitive applications, tracing may slow execution.

---

## Sources & Verification

Derived from `ltrace --help`, `man ltrace`, and Ubuntu 22.04 official documentation.
