# TREE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **tree** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tree` — Description

`tree` is a recursive directory listing program that displays the directory structure in a tree-like format. It can show files, directories, and their permissions, sizes, and more.

---

## 2) Global Flags Examples & Explanation

* `-a` : All files are listed, including hidden files

```bash
tree -a /home/user
# Shows all files including dotfiles
```

* `-d` : List directories only

```bash
tree -d /home/user
# Shows only directories, no files
```

* `-L level` : Max display depth of the directory tree

```bash
tree -L 2 /home/user
# Shows tree up to depth 2
```

* `-f` : Prints the full path prefix for each file

```bash
tree -f /home/user
# Shows full paths of all files/directories
```

* `-i` : No indentation lines

```bash
tree -i /home/user
# Displays tree without graphical lines
```

* `-h` : Human-readable file sizes

```bash
tree -h /home/user
# Displays sizes like 1K, 234M
```

* `-s` : Show file size in bytes

```bash
tree -s /home/user
# Displays file sizes in bytes
```

* `-p` : Show file permissions

```bash
tree -p /home/user
# Displays permissions along with files
```

* `--du` : Show cumulative size of directories

```bash
tree --du /home/user
# Shows total size per directory
```

* `--noreport` : Omits the summary at the end

```bash
tree --noreport /home/user
# Hides total file/directory count
```

* `--charset CHARSET` : Sets character set for tree lines

```bash
tree --charset utf-8 /home/user
# Uses UTF-8 characters for drawing tree
```

---

## 3) Subcommands & Common Examples

* Basic usage

```bash
tree /home/user
# Displays directory tree starting at /home/user
```

* Tree with hidden files and directories

```bash
tree -a /home/user
# Includes .hidden files and directories
```

* Tree of directories only, max depth 2

```bash
tree -d -L 2 /home/user
# Shows only directories up to depth 2
```

* Full path and human-readable sizes

```bash
tree -f -h /home/user
# Displays full path with sizes like 1K, 2M
```

* Permissions and sizes

```bash
tree -p -s /home/user
# Shows permissions and size of each file
```

* No indentation lines, UTF-8 charset

```bash
tree -i --charset utf-8 /home/user
# Simple tree layout using UTF-8
```

* Cumulative directory size

```bash
tree --du /home/user
# Shows total size for each directory recursively
```

* Suppress summary report

```bash
tree --noreport /home/user
# Does not display total file/directory counts
```

---

## Notes & Best Practices

* Combine flags for more detailed output, e.g., `tree -ahL 2`.
* Use `-d` to focus on directory structure without clutter.
* Human-readable sizes (`-h`) help in quickly assessing space usage.
* For scripting, `-f` and `-i` are useful for parsing paths.
* Limit depth (`-L`) for very large directories to avoid huge outputs.
* Hidden files inclusion (`-a`) is useful for config inspection.

---

## Sources & Verification

Derived from `tree --help` and `man tree` on Ubuntu 22.04.
