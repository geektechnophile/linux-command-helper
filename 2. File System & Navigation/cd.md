# CD — Exhaustive Command & Flags Reference

Complete usage, flags, examples, and short explanations for **cd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cd` — Description

`cd` (change directory) is a shell builtin command used to navigate the filesystem by changing the current working directory.

---

## 2) Global Flags Examples & Explanation

`cd` does not have traditional global flags like standalone commands. Its behavior is affected by shell options and environment variables such as `CDPATH`, `PWD`, and `OLDPWD`.

---

## 3) Usage Examples & Explanation

### Basic Navigation

* `cd <directory>`

```bash
cd /home/user/Documents
# Changes current directory to /home/user/Documents
```

* `cd ..`

```bash
cd ..
# Moves up one directory level
```

* `cd ../..`

```bash
cd ../..
# Moves up two directory levels
```

* `cd ~`

```bash
cd ~
# Changes to the current user's home directory
```

* `cd`

```bash
cd
# Same as cd ~, moves to home directory
```

* `cd -`

```bash
cd -
# Changes to the previous working directory
```

### Using Environment Variables

* `cd $HOME`

```bash
cd $HOME
# Changes to the directory specified in HOME variable
```

* `cd $OLDPWD`

```bash
cd $OLDPWD
# Changes to previous working directory stored in OLDPWD
```

### Using CDPATH

* `CDPATH` lets you specify search paths for `cd`:

```bash
export CDPATH=.:/usr/local:/opt
cd bin
# If "bin" exists in current, /usr/local, or /opt, cd changes to the first found
```

### Combining with Commands

* `cd` can be used inline with other commands using `&&`:

```bash
cd /var/log && ls -l
# Changes to /var/log and lists files
```

* Using `cd` in scripts:

```bash
#!/bin/bash
cd /tmp
touch testfile.txt
# Script navigates to /tmp and creates a file
```

---

## Notes & Best Practices

* `cd` is shell builtin, so check `help cd` or `man bash` for shell-specific behavior.
* Use `cd -` for quick toggling between two directories.
* Consider setting `CDPATH` to simplify navigation for frequently used directories.
* Always quote directory names with spaces: `cd "/path/with space"`.

---

## Sources & Verification

Derived from `help cd` and `man bash` on Ubuntu 22.04.
