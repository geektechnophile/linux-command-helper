# PUSH/POP DIRECTORY — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **pushd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `pushd` — Description

`pushd` is a shell built-in command that saves the current directory on a stack and changes to a new directory. It is commonly used in combination with `popd` to navigate back to previously visited directories efficiently.

---

## 2) Global Flags Examples & Explanation

`pushd` has minimal flags since it is a shell built-in, but some useful options include:

* `+N` : Rotate the Nth directory from the stack to the top

```bash
pushd +1
# Rotates the second directory in the stack to the top
```

* `-N` : Rotate the Nth directory from the stack to the bottom

```bash
pushd -1
# Rotates the last directory in the stack to the top
```

* `--help` : Display help for pushd

```bash
pushd --help
# Shows usage and options for pushd
```

---

## 3) Subcommands Examples & Explanation

### Basic Usage

* `pushd <directory>`

```bash
pushd /home/user/Documents
# Saves current directory on stack and switches to /home/user/Documents
```

* `pushd` without arguments

```bash
pushd
# Swaps the top two directories on the stack
```

### Using with `popd`

* `popd`

```bash
popd
# Returns to the last directory saved on the stack
```

### Directory Stack Management

* `dirs` — View the current stack

```bash
dirs -v
# Lists directories in stack with index numbers
```

* Rotate stack

```bash
pushd +2
# Moves the third directory in the stack to the top
```

* Swap directories

```bash
pushd
# Swaps top two directories in the stack
```

---

## Notes & Best Practices

* Combine `pushd` and `popd` for efficient navigation in nested directories.
* Use `dirs -v` to keep track of directory stack indexes before using `+N` or `-N`.
* In scripts, `pushd` can simplify relative path management without hardcoding paths.
* Remember `pushd` modifies the shell environment, so it works best in interactive shells or scripts sourced via `.` or `source`.

---

## Sources & Verification

Derived from `man pushd`, `help pushd`, and Bash official documentation on Ubuntu 22.04.
