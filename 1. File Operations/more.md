# MORE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **more** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `more` — Description

`more` is a terminal pager program used to view text files one screen at a time. It allows forward navigation and simple search within the file.

---

## 2) Global Flags Examples & Explanation

* `-d` : Display a prompt with instructions instead of the bell

```bash
more -d file.txt
# Shows instructions like "Press space to continue"
```

* `-c` : Clear the screen before displaying the next page

```bash
more -c file.txt
# Refreshes screen instead of scrolling
```

* `-s` : Squeeze multiple blank lines into one

```bash
more -s file.txt
# Reduces consecutive blank lines
```

* `-f` : Count logical lines, not just screen lines (long lines treated as single)

```bash
more -f file.txt
# Treats wrapped lines as one
```

* `-u` : Suppress underlining

```bash
more -u file.txt
# Displays text without underlining
```

* `+number` : Start displaying from a specific line number

```bash
more +20 file.txt
# Starts showing from line 20
```

* `+/pattern` : Start displaying from a line matching a pattern

```bash
more +/Chapter file.txt
# Starts showing from first occurrence of "Chapter"
```

---

## 3) Subcommands / Navigation & Usage

### Basic Navigation

* `Space` : Move forward one screen

* `Enter` : Move forward one line

* `b` : Move backward one screen

* `/pattern` : Search forward for pattern

* `n` : Repeat previous search

* `q` : Quit more

* `h` : Display help within more

### Examples

* View a file one screen at a time

```bash
more file.txt
# Opens file in pager, scrolls with space
```

* Start from specific line

```bash
more +50 file.txt
# Opens file starting from line 50
```

* Search and start from pattern

```bash
more +/Introduction file.txt
# Opens file starting from first "Introduction"
```

* Combine flags

```bash
more -s -d file.txt
# Squeezes blank lines and shows instructions prompt
```

---

## Notes & Best Practices

* `more` allows only forward navigation; use `less` for full backward/forward scrolling.
* Combine with pipes to view command output:

```bash
ls -l | more
# Displays long directory listing page by page
```

* Use `+number` or `+/pattern` to jump to relevant content quickly.
* For large files, consider `less` for more advanced navigation.

---

## Sources & Verification

Derived from `more --help` and `man more` on Ubuntu 22.04.
