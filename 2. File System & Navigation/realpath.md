# REALPATH — Exhaustive Command & Flags Reference

Complete options, examples, and explanations for **realpath** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `realpath` — Description

`realpath` resolves all symbolic links, extra `/` characters, and references like `.` and `..` to produce the absolute canonical path of a file or directory.

---

## 2) Global Options & Explanation

* `--canonicalize` / `-e` : Output absolute path, fail if the file does not exist

```bash
realpath -e ./file.txt
# Returns absolute path if file.txt exists, errors otherwise
```

* `--canonicalize-missing` / `-m` : Output absolute path even if file does not exist

```bash
realpath -m ./nonexistent/file.txt
# Returns absolute path without checking existence
```

* `--relative-to=DIR` : Show path relative to DIR

```bash
realpath --relative-to=/home/user ./docs/file.txt
# Outputs relative path from /home/user to ./docs/file.txt
```

* `--relative-base=DIR` : Base directory for relative path resolution (less commonly used)

```bash
realpath --relative-base=/home/user ./docs/file.txt
```

* `--zero` / `-z` : End output with NUL character instead of newline

```bash
realpath -z ./file.txt
# Useful for scripts that process filenames with find/xargs
```

* `--help` : Display help message

```bash
realpath --help
# Shows usage and options
```

* `--version` : Show version information

```bash
realpath --version
# Displays realpath version
```

---

## 3) Usage Examples & Explanation

### Resolving Absolute Paths

```bash
realpath ./file.txt
# Outputs /home/user/currentdir/file.txt
```

### Resolving Symbolic Links

```bash
ln -s /etc/passwd ./passwd_link
realpath ./passwd_link
# Outputs /etc/passwd
```

### Using Canonicalize Missing

```bash
realpath -m ./doesnotexist.txt
# Returns absolute path even though file does not exist
```

### Getting Relative Paths

```bash
realpath --relative-to=/home/user ./docs/file.txt
# Outputs docs/file.txt
```

### Using NUL Separator for Scripts

```bash
find . -name "*.txt" -print0 | xargs -0 realpath -z
# Outputs absolute paths separated by NUL characters
```

---

## Notes & Best Practices

* Prefer `-e` when you want to ensure the file exists.
* Use `-m` for generating paths in scripts where files may not yet exist.
* Combine `--relative-to` for generating portable paths in scripts.
* Useful in scripts to canonicalize paths before processing files.
* Avoid relying solely on relative paths in complex scripts—`realpath` can normalize them.

---

## Sources & Verification

Derived from `man realpath` and `realpath --help` on Ubuntu 22.04.
