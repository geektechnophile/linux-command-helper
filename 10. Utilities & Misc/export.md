# EXPORT — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **export** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `export` — Description

`export` is a shell builtin used to set environment variables and mark them to be exported to child processes. It ensures that any child processes spawned from the shell inherit these variables.

---

## 2) Global Flags Examples & Explanation

* `-n` : Remove variable from export list

```bash
export -n MY_VAR
# MY_VAR is no longer exported to child processes
```

* `-p` : Display all exported variables

```bash
export -p
# Lists all exported environment variables
```

---

## 3) Subcommands Examples & Explanation

### Setting & Exporting Variables

* `export VAR=value`

```bash
export PATH=$PATH:/home/user/bin
# Appends /home/user/bin to PATH and exports it
```

* `export VAR1=value1 VAR2=value2`

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64 ANDROID_HOME=/home/user/Android/Sdk
# Exports multiple variables simultaneously
```

### Removing Variables from Export

* `export -n VAR`

```bash
export -n PATH
# Removes PATH from exported variables (does not unset it locally)
```

### Listing Exported Variables

* `export -p`

```bash
export -p
# Shows all environment variables currently marked for export
```

---

## Notes & Best Practices

* Use `export VAR=value` to ensure variables are inherited by child processes.
* Combine multiple variables in a single `export` statement for cleaner scripts.
* Use `export -n VAR` carefully; it removes export but keeps the variable in the shell.
* Check exported variables with `export -p` before running scripts that depend on environment settings.
* Persistent environment variables should be added to `~/.bashrc`, `~/.profile`, or `/etc/environment`.

---

## Sources & Verification

Derived from `help export` and `man bash` on Ubuntu 22.04.
