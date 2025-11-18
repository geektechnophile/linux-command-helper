# DIRNAME — Exhaustive Command & Flags Reference

Complete options, usage, examples, and explanations for **dirname** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `dirname` — Description

`dirname` is a Linux command used to extract the directory path from a full file path, removing the file or last component. It is commonly used in shell scripts and command pipelines to isolate directory paths.

---

## 2) Global Flags Examples & Explanation

`dirname` has a very simple interface and supports primarily **POSIX-style** usage:

* `--version` : Show version info

```bash
dirname --version
# Displays version of coreutils package implementing dirname
```

* `--help` : Display help message

```bash
dirname --help
# Shows usage information and available options
```

> Note: `dirname` does not have complex flags like `docker`. Its behavior is mostly positional, acting on the first argument.

---

## 3) Usage Examples & Explanation

### Basic Directory Extraction

* Extract parent directory from a file path:

```bash
dirname /home/user/docs/file.txt
# Output: /home/user/docs
```

* For a path ending with a slash:

```bash
dirname /home/user/docs/
# Output: /home/user
```

### Using with Variables in Shell Scripts

* Extract directory from a variable:

```bash
FILE_PATH="/var/log/syslog"
DIR_PATH=$(dirname "$FILE_PATH")
echo $DIR_PATH
# Output: /var/log
```

* Combine with `basename` to get filename separately:

```bash
FILE_PATH="/etc/nginx/nginx.conf"
DIR=$(dirname "$FILE_PATH")
BASE=$(basename "$FILE_PATH")
echo "Directory: $DIR, File: $BASE"
# Output: Directory: /etc/nginx, File: nginx.conf
```

### Using with Command Substitution

* Dynamically get directory of a script:

```bash
SCRIPT_DIR=$(dirname "$(realpath "$0")")
echo $SCRIPT_DIR
# Prints absolute path of the directory containing the script
```

### Multiple Paths (POSIX-style behavior)

* With multiple paths, `dirname` processes each separately in a loop (no built-in multi-argument support):

```bash
for path in /tmp/file1 /var/log/syslog; do
    dirname "$path"
done
# Output:
# /tmp
# /var/log
```

---

## Notes & Best Practices

* `dirname` always removes the last path component.
* Trailing slashes are handled correctly: `/home/user/` → `/home`.
* Combine with `basename` to separate filename and directory.
* Often used in shell scripts to determine relative or absolute paths.
* Use `realpath` in combination with `dirname` to resolve symlinks and get canonical paths.

---

## Sources & Verification

Derived from `dirname --help`, `man dirname`, and GNU coreutils documentation on Ubuntu 22.04.
