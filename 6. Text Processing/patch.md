# PATCH — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **patch** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `patch` — Description

The `patch` command applies changes to files based on a diff file or patch file. It reads a patch created by `diff` and updates the original files accordingly.

---

## 2) Global Flags Examples & Explanation

* `-pNUM` : Strip NUM leading components from file paths

```bash
patch -p1 < fix.patch
# Applies patch, removing the first directory component from file paths
```

* `--dry-run` : Simulate patch without applying

```bash
patch --dry-run < fix.patch
# Shows what would be done without modifying files
```

* `-R`, `--reverse` : Reverse patch application

```bash
patch -R < fix.patch
# Reverts the patch if it was already applied
```

* `-b`, `--backup` : Make backup of original files

```bash
patch -b < fix.patch
# Keeps a backup of files before patching
```

* `--suffix=SUF` : Specify suffix for backup files

```bash
patch -b --suffix=.orig < fix.patch
# Creates backup files with .orig extension
```

* `-i FILE` : Read patch from specified file

```bash
patch -i fix.patch
# Applies patch from fix.patch instead of stdin
```

* `-N`, `--forward` : Ignore patches that are already applied

```bash
patch -N < fix.patch
# Skips already applied patches
```

* `-s`, `--silent` : Suppress nonessential output

```bash
patch -s < fix.patch
# Runs patch quietly
```

---

## 3) Subcommands / Common Usage Examples

### Applying a Patch

```bash
patch < file.patch
# Applies patch to files in current directory
```

```bash
patch -p0 < file.patch
# Apply patch with full paths as in patch file
```

```bash
patch -p1 < file.patch
# Strips the first directory component from paths in patch
```

### Reversing a Patch

```bash
patch -R < file.patch
# Reverts changes made by the patch
```

### Backup Original Files

```bash
patch -b < file.patch
# Original files are backed up automatically
```

```bash
patch -b --suffix=.bak < file.patch
# Backup files have .bak extension
```

### Applying Patch to Specific File

```bash
patch target_file < patch_file
# Apply patch only to target_file
```

### Dry-Run / Testing

```bash
patch --dry-run < file.patch
# Simulate patch application without changing files
```

### Ignoring Already Applied Patches

```bash
patch -N < file.patch
# Skip patch if already applied
```

---

## Notes & Best Practices

* Always use `--dry-run` before applying important patches.
* Use `-b` to back up originals in case patch fails.
* Use `-pNUM` carefully depending on how the patch file paths were generated.
* For multiple patches, apply in the correct order to avoid conflicts.
* To revert a patch, use `-R` instead of manually editing files.
* Combine `-s` with `--dry-run` for quiet verification.

---

## Sources & Verification

Derived from `patch --help` and `man patch` on Ubuntu 22.04.
