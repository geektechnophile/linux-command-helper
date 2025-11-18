# POPD — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **popd** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `popd` — Description

`popd` is a shell builtin command used to remove directories from the directory stack and change the current working directory to the new top directory in the stack. It is commonly used in combination with `pushd` for directory navigation in Bash.

---

## 2) Global Flags Examples & Explanation

* `-n` : Removes the directory from the stack without changing the current directory

```bash
popd -n
# Pops top of stack but stays in current directory
```

* `+N` : Removes the Nth entry from the stack (count starts from 0)

```bash
popd +1
# Removes the second directory in the stack
```

* `-v` : Displays the directory stack after operation

```bash
popd -v
# Shows the stack after popping
```

---

## 3) Subcommands Examples & Explanation

### Basic Usage

* Pop top directory from stack

```bash
pushd /tmp
pushd /var
popd
# Returns to /tmp and removes /var from the stack
```

### Remove Specific Stack Entry

* Remove a specific entry without changing current directory

```bash
pushd /tmp
pushd /var
popd -n +0
# Removes /tmp from stack but stays in /var
```

### View Directory Stack

* Display stack before or after popping

```bash
pushd /home
pushd /usr
popd -v
# Pops /usr and displays remaining stack
```

---

## Notes & Best Practices

* `popd` works only with the directory stack; combine with `pushd` for effective navigation.
* Use `dirs` to check the current stack at any time.
* `+N` indexing can help manipulate deeper stack entries without disturbing the top directory.
* `popd -n` is useful when you want to clean stack entries without changing the current working directory.

---

## Sources & Verification

Derived from `help popd`, `man bash`, and official GNU Bash documentation on Ubuntu 22.04.
