# AR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **ar** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `ar` — Description

`ar` is a utility for creating, modifying, and extracting from **archives**. It is commonly used to create **static libraries** (`.a` files) for C/C++ development.

---

## 2) Global Flags Examples & Explanation

* `-c` : Create the archive silently (do not warn if it already exists)

```bash
ar -rc libexample.a file1.o file2.o
# Creates libexample.a or replaces objects quietly
```

* `-r` : Insert files into archive (replace if already present)

```bash
ar -r libexample.a file3.o
# Adds file3.o to libexample.a, replaces if exists
```

* `-s` : Create an index (symbol table) in archive (required for linking)

```bash
ar -rs libexample.a *.o
# Adds index for linker usage
```

* `-t` : List contents of archive

```bash
ar -t libexample.a
# Shows files inside archive
```

* `-x` : Extract files from archive

```bash
ar -x libexample.a file1.o
# Extracts file1.o from archive
```

* `-d` : Delete file(s) from archive

```bash
ar -d libexample.a file2.o
# Removes file2.o from archive
```

* `-A` : Quickly append all members from another archive

```bash
ar -A libexample.a libother.a
# Appends contents of libother.a to libexample.a
```

* `-v` : Verbose mode

```bash
ar -rv libexample.a file4.o
# Shows each action performed
```

---

## 3) Subcommands Examples & Explanation

### Archive Creation & Modification

* `ar rcs libexample.a *.o`

```bash
ar rcs libexample.a file1.o file2.o file3.o
# Creates a static library with index, replacing existing objects
```

* `ar rc libexample.a file4.o`

```bash
ar rc libexample.a file4.o
# Adds file4.o to existing archive
```

* `ar r libexample.a file5.o`

```bash
ar r libexample.a file5.o
# Inserts or replaces file5.o in archive
```

### Archive Inspection

* `ar t libexample.a`

```bash
ar t libexample.a
# Lists object files inside archive
```

* `ar tv libexample.a`

```bash
ar tv libexample.a
# Lists contents with verbose info: permissions, date, size
```

### Extraction

* `ar x libexample.a`

```bash
ar x libexample.a
# Extracts all files from archive
```

* `ar x libexample.a file1.o file3.o`

```bash
ar x libexample.a file1.o file3.o
# Extracts only specified files
```

### Deletion

* `ar d libexample.a file2.o`

```bash
ar d libexample.a file2.o
# Removes specific file from archive
```

### Indexing

* `ar s libexample.a`

```bash
ar s libexample.a
# Updates symbol table for linker
```

* `ar rs libexample.a *.o`

```bash
ar rs libexample.a file1.o file2.o
# Creates archive with index
```

---

## Notes & Best Practices

* Use `ar rcs` to create libraries ready for linking.
* Always include `s` to generate a symbol table if the archive is used for static linking.
* Use `t` or `tv` to verify archive contents before linking.
* `ar` archives are commonly used for **C/C++ static libraries** (`lib*.a`).
* Keep object files up to date in archive to avoid linker errors.

---

## Sources & Verification

Derived from `ar --help` and `man ar` on Ubuntu 22.04.
