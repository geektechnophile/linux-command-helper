# RM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **rm** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `rm` — Description

`rm` (remove) is a command-line utility used to delete files and directories in Linux. It permanently removes data and does not move it to the trash.

---

## 2) Global Flags Examples & Explanation

* `-f`, `--force` : Ignore nonexistent files, never prompt

```bash
rm -f file.txt
# Removes file.txt without confirmation
```

* `-i` : Prompt before every removal

```bash
rm -i file.txt
# Asks for confirmation before deleting
```

* `-I` : Prompt once before removing more than three files or recursively

```bash
rm -I *.txt
# Asks for confirmation if deleting multiple files
```

* `-v`, `--verbose` : Explain what is being done

```bash
rm -v file.txt
# Outputs which file is being removed
```

* `--one-file-system` : Do not cross filesystem boundaries (used with recursive)

```bash
rm -rf --one-file-system /mnt/data
# Recursively deletes files but stays on same filesystem
```

* `--no-preserve-root` : Do not treat `/` specially with `-rf`

```bash
rm -rf --no-preserve-root /some/path
# Allows deletion even at root path if specified
```

---

## 3) Subcommands / Usage Examples & Explanation

### File Removal

* Remove a single file

```bash
rm file.txt
# Deletes file.txt
```

* Remove multiple files

```bash
rm file1.txt file2.txt file3.txt
# Deletes multiple files at once
```

* Remove files with pattern

```bash
rm *.log
# Deletes all files ending with .log
```

### Directory Removal

* Remove an empty directory

```bash
rmdir mydir
# Removes empty directory mydir
```

* Remove non-empty directory recursively

```bash
rm -r mydir
# Deletes mydir and all its contents recursively
```

* Force remove a directory and its contents

```bash
rm -rf mydir
# Deletes directory without prompts, including all subdirectories and files
```

* Verbose recursive removal

```bash
rm -rv mydir
# Shows files and directories being deleted
```

### Safety Options

* Interactive deletion for multiple files

```bash
rm -i *.txt
# Prompts before deleting each file
```

* Interactive once for multiple or recursive deletion

```bash
rm -I mydir/*
# Prompts once if deleting many files
```

---

## Notes & Best Practices

* Always double-check paths when using `rm -rf`.
* Use `-i` for safety when deleting important files.
* Consider backing up important data before mass deletion.
* Combine `-v` with `-r` for transparency during recursive removal.
* Avoid using `rm -rf /` unless you are certain of the consequences.
* Use wildcards carefully to avoid unintended deletions.

---

## Sources & Verification

Derived from `rm --help` and `man rm` on Ubuntu 22.04.
