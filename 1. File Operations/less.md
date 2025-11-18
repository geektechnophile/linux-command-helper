# LESS — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **less** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `less` — Description

`less` is a terminal pager program used to view the content of text files or output from commands one screen at a time. It supports forward and backward navigation, searching, and various display options.

---

## 2) Global Flags Examples & Explanation

* `-N`, `--LINE-NUMBERS` : Show line numbers

```bash
less -N file.txt
# Displays file with line numbers
```

* `-S`, `--chop-long-lines` : Do not wrap long lines

```bash
less -S file.txt
# Long lines are truncated, horizontal scroll enabled
```

* `-i`, `--ignore-case` : Ignore case in searches

```bash
less -i file.txt
# Case-insensitive search
```

* `-I` : Case-insensitive search even if pattern contains uppercase

```bash
less -I file.txt
# Forces ignore-case for all searches
```

* `-X`, `--no-init` : Do not clear screen on exit

```bash
less -X file.txt
# Keeps content on screen after quitting
```

* `-F`, `--quit-if-one-screen` : Automatically exit if content fits on one screen

```bash
less -F file.txt
# Quits immediately if file is short
```

* `-R`, `--RAW-CONTROL-CHARS` : Display raw control characters

```bash
less -R file.txt
# Shows ANSI colors properly
```

---

## 3) Usage Examples & Explanation

### Basic Viewing

* Open a file

```bash
less file.txt
# Opens file for viewing
```

* View command output

```bash
ps aux | less
# Pages through command output
```

### Navigation

* Scroll down line by line

```text
j or Down Arrow
# Moves one line down
```

* Scroll up line by line

```text
k or Up Arrow
# Moves one line up
```

* Page down

```text
Space or Page Down
# Moves one screen down
```

* Page up

```text
b or Page Up
# Moves one screen up
```

* Go to beginning of file

```text
g
# Moves to start of file
```

* Go to end of file

```text
G
# Moves to end of file
```

### Searching

* Forward search

```text
/pattern
# Searches forward for 'pattern'
```

* Backward search

```text
?pattern
# Searches backward for 'pattern'
```

* Repeat last search forward

```text
n
# Repeats previous search forward
```

* Repeat last search backward

```text
N
# Repeats previous search backward
```

### Marking & Jumping

* Set a mark

```text
m[a-z]
# Marks current position with a letter
```

* Return to mark

```text
'[a-z]
# Jumps back to marked position
```

### Other Useful Commands

* Display help

```text
h
# Shows less help screen
```

* Quit less

```text
q
# Exits less
```

* Toggle line numbers

```text
-l
# Turns line numbers on/off during session
```

* Follow appended data (like tail -f)

```text
F
# Follows file as it grows
```

---

## Notes & Best Practices

* Combine `-S` with horizontal scrolling for wide files.
* Use `-R` when viewing colored output from commands.
* Pipe command output into less for easier reading.
* Use search (`/` and `?`) to quickly locate content.
* Combine `-N` and `-i` for numbered, case-insensitive searches.
* `F` mode is ideal for log files that are actively written.

---

## Sources & Verification

Derived from `less --help` and `man less` on Ubuntu 22.04.
