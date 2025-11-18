# MKDIR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **mkdir** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `mkdir` — Description

`mkdir` is a Linux command used to create directories. It supports creating single or multiple directories, parent directories, and setting permissions.

---

## 2) Global Flags Examples & Explanation

* `-m, --mode=MODE` : Set permissions for the new directory

```bash
mkdir -m 755 mydir
# Creates 'mydir' with rwxr-xr-x permissions
```

* `-p, --parents` : Create parent directories as needed

```bash
mkdir -p /home/user/projects/myapp
# Creates all missing directories in the path
```

* `-v, --verbose` : Print a message for each created directory

```bash
mkdir -v mydir
# Outputs: 'mkdir: created directory 'mydir''
```

* `--help` : Display help message

```bash
mkdir --help
# Shows usage information
```

* `--version` : Show version of mkdir

```bash
mkdir --version
# Displays mkdir version
```

---

## 3) Subcommands Examples & Explanation

### Basic Directory Creation

* Single Directory

```bash
mkdir mydir
# Creates a directory named 'mydir' in the current path
```

* Multiple Directories

```bash
mkdir dir1 dir2 dir3
# Creates 'dir1', 'dir2', and 'dir3' in current path
```

### Nested Directories

* Using `-p`

```bash
mkdir -p parent/child/grandchild
# Creates all directories in the hierarchy if they don't exist
```

### Setting Permissions

* Using `-m` with mode

```bash
mkdir -m 700 secure_dir
# Creates 'secure_dir' with rwx------ permissions
```

### Verbose Output

* Using `-v`

```bash
mkdir -v newdir
# Displays a message confirming directory creation
```

### Combining Options

```bash
mkdir -pv -m 755 parent/child
# Creates nested directories with permissions 755 and verbose output
```

---

## Notes & Best Practices

* Always use `-p` when creating nested directories to avoid errors.
* Use `-m` to set secure permissions when needed.
* Combine `-v` and `-p` for informative creation of complex directory structures.
* Avoid creating directories with spaces without quoting or escaping (`mkdir "my dir"`).

---

## Sources & Verification

Derived from `mkdir --help` and `man mkdir` on Ubuntu 22.04.
