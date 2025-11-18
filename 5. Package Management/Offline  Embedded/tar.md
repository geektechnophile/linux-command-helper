# TAR — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **tar** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tar` — Description

`tar` (tape archive) is a utility to create, maintain, modify, and extract files from archives. It supports `.tar`, `.tar.gz`, `.tar.bz2`, and other compressed formats.

---

## 2) Global Flags Examples & Explanation

* `-c`, `--create` : Create a new archive

```bash
tar -cvf archive.tar file1 file2
# Creates archive.tar containing file1 and file2
```

* `-x`, `--extract`, `--get` : Extract archive contents

```bash
tar -xvf archive.tar
# Extracts all files from archive.tar
```

* `-t`, `--list` : List archive contents

```bash
tar -tvf archive.tar
# Lists files inside archive.tar
```

* `-v`, `--verbose` : Show progress

```bash
tar -cvf archive.tar file1 -v
# Displays files being added
```

* `-f`, `--file` : Specify archive file name

```bash
tar -cf myarchive.tar file1 file2
# myarchive.tar is the target archive
```

* `-z`, `--gzip` : Use gzip compression

```bash
tar -czvf archive.tar.gz folder/
# Creates gzip-compressed tar archive
```

* `-j`, `--bzip2` : Use bzip2 compression

```bash
tar -cjvf archive.tar.bz2 folder/
# Creates bzip2-compressed archive
```

* `-J`, `--xz` : Use xz compression

```bash
tar -cJvf archive.tar.xz folder/
# Creates xz-compressed archive
```

* `--exclude` : Exclude files/directories

```bash
tar -czvf archive.tar.gz folder/ --exclude='folder/temp/*'
# Excludes temp files while archiving
```

* `-C` : Change directory before operation

```bash
tar -czvf archive.tar.gz -C /home/user documents/
# Archives documents/ from /home/user
```

---

## 3) Subcommands Examples & Explanation

### Creating Archives

* Basic tar archive

```bash
tar -cvf backup.tar file1 file2
# Creates archive backup.tar
```

* Gzip compressed

```bash
tar -czvf backup.tar.gz folder/
# Compresses folder using gzip
```

* Bzip2 compressed

```bash
tar -cjvf backup.tar.bz2 folder/
# Compresses folder using bzip2
```

* XZ compressed

```bash
tar -cJvf backup.tar.xz folder/
# Compresses folder using xz
```

### Extracting Archives

* Extract tar

```bash
tar -xvf backup.tar
# Extracts archive contents
```

* Extract gzip-compressed tar

```bash
tar -xzvf backup.tar.gz
# Extracts gzip archive
```

* Extract bzip2-compressed tar

```bash
tar -xjvf backup.tar.bz2
# Extracts bzip2 archive
```

* Extract xz-compressed tar

```bash
tar -xJvf backup.tar.xz
# Extracts xz archive
```

* Extract to specific directory

```bash
tar -xvf backup.tar -C /home/user/restore/
# Extracts files into /home/user/restore
```

### Listing & Inspecting

* List contents of archive

```bash
tar -tvf backup.tar
# Shows files inside backup.tar
```

* List compressed archive

```bash
tar -tzvf backup.tar.gz
# Lists files in gzip archive
```

### Updating Archives

* Append files to archive

```bash
tar -rvf backup.tar newfile.txt
# Adds newfile.txt to existing archive
```

* Remove files from archive (GNU tar >= 1.28)

```bash
tar --delete -f backup.tar file1.txt
# Removes file1.txt from archive
```

### Other Useful Options

* Preserve permissions

```bash
tar -cvpzf backup.tar.gz folder/
# Preserves permissions during archiving
```

* Extract only specific files

```bash
tar -xvf backup.tar file1.txt folder2/file2.txt
# Extracts only selected files
```

* Verbose listing with sizes and dates

```bash
tar -tvf backup.tar
# Displays file size, permissions, and modification dates
```

---

## Notes & Best Practices

* Always use `-f` to specify the archive filename; tar defaults to stdin/stdout otherwise.
* Combine `-v` for verbose output when creating or extracting archives.
* Use compression flags (`-z`, `-j`, `-J`) to save storage space.
* Use `--exclude` to skip unnecessary files and avoid bloated archives.
* For backup scripts, always test extraction with `-t` before deploying.
* Prefer `-C` for clean directory management during archiving and extraction.
* Preserve file permissions and ownership when archiving system files.

---

## Sources & Verification

Derived from `tar --help` and `man tar` on Ubuntu 22.04.
