# **TEE — Exhaustive Command & Flags Reference**

Complete subcommands, flags, examples, and short explanations for **tee** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tee` — Description

`tee` reads from **standard input** and simultaneously **writes output to one or more files** and also prints it to the terminal.
It is commonly used in pipelines to save command output while still viewing it.

---

## 2) Global Flags, Examples & Explanation

* `-a`, `--append` : Append to file instead of overwriting.

```bash
echo "Hello" | tee -a output.txt
# Appends "Hello" to output.txt while printing to terminal
```

* `-i`, `--ignore-interrupts` : Ignore interrupt signals.

```bash
some_command | tee -i log.txt
# Prevents Ctrl+C from stopping tee; command still may stop
```

* `--help` : Show help menu.

```bash
tee --help
# Displays all available options
```

* `--version` : Show version information.

```bash
tee --version
# Displays version of tee
```

---

## 3) Subcommands / Usage Patterns — Examples & Explanation

### Basic usage

* Write output to file **and** terminal:

```bash
ls | tee files.txt
# Prints directory contents and saves them in files.txt
```

### Append mode

* Add output to an existing file:

```bash
df -h | tee -a disk_usage.log
# Appends disk usage output to log file
```

### Write to multiple files

```bash
echo "INFO" | tee a.txt b.txt c.txt
# Writes same output to 3 files simultaneously
```

### Combine with sudo

* Write output to a file requiring elevated permissions:

```bash
echo "config=true" | sudo tee /etc/myconfig.conf
# Writes to a root-owned file
```

### Silent terminal output

* Only write to file, no terminal output:

```bash
command | tee output.txt > /dev/null
# Redirect terminal output to null, tee only writes to file
```

### Capture command output while logging it

```bash
ping -c 5 google.com | tee ping.log
# Ping results appear on terminal and saved to ping.log
```

### Use with scripts to log actions

```bash
./install.sh 2>&1 | tee install_log.txt
# Logs all stdout & stderr into file
```

---

## 4) Practical Scenarios

* **Debugging scripts** — capture runtime info.
* **Saving program output** while still monitoring it.
* **Logging long operations** (e.g., system updates).
* **Writing to protected files using sudo**.
* **Duplicating output across multiple files**.

---

## Notes & Best Practices

* Use **`tee -a`** for logs to avoid overwriting.
* For capturing both **stdout & stderr**, use:

```bash
command 2>&1 | tee log.txt
```

* To prevent terminal output, redirect:

```bash
... | tee file.txt >/dev/null
```

* Useful in pipelines where multiple tools process the same output stream.

---

## Sources & Verification

Derived from `tee --help` and `man tee` on Ubuntu 22.04.
