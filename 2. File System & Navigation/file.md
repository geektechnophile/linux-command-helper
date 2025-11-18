# FILE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **file** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `file` — Description

The `file` command is used to determine the type of a file. It performs magic number tests, checks extensions, and heuristics to classify files as text, binary, executable, archive, etc.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--brief` : Do not prepend filenames to output

```bash
file -b example.txt
# Outputs: ASCII text
```

* `-i`, `--mime` : Output MIME type

```bash
file -i example.txt
# Outputs: text/plain; charset=us-ascii
```

* `-f <namefile>` : Read file names from a file

```bash
file -f list_of_files.txt
# Determines file types for all files listed
```

* `-L`, `--dereference` : Follow symbolic links

```bash
file -L symlink
# Shows type of target file
```

* `-s`, `--special-files` : Read special files

```bash
file -s /dev/sda
# Checks type of device files
```

* `-z`, `--uncompress` : Try to look inside compressed files

```bash
file -z archive.gz
# Detects file type inside gzip archive
```

* `-0` : End filenames with NUL, for use with xargs

```bash
file -0 * | xargs -0 echo
# Safe handling of filenames with spaces/newlines
```

---

## 3) Usage Examples & Explanation

### Basic File Type Detection

```bash
file example.txt
# Outputs: ASCII text
```

```bash
file script.sh
# Outputs: Bourne-Again shell script, ASCII text
```

```bash
file image.png
# Outputs: PNG image data, 800 x 600, 8-bit/color RGBA
```

### Multiple Files

```bash
file file1.txt file2.bin image.png
# Outputs file type of each file
```

### Using MIME Type

```bash
file -i document.pdf
# Outputs: application/pdf; charset=binary
```

### Reading File List

```bash
echo "example.txt" > files.txt
file -f files.txt
# Determines type for all files listed in files.txt
```

### Compressed & Archived Files

```bash
file -z archive.tar.gz
# Shows type of file inside compressed archive
```

### Symbolic Links

```bash
ln -s original.txt link.txt
file link.txt
# Outputs: symbolic link to `original.txt`
file -L link.txt
# Outputs: ASCII text (type of the target)
```

---

## Notes & Best Practices

* `file` does not rely solely on extensions; it checks content.
* Use `-i` for scripts or automation to detect MIME types reliably.
* Use `-z` for compressed files to inspect contents without extraction.
* Combine with `xargs` using `-0` for filenames with spaces.
* Always use `-L` if you want to determine the type of the target of symbolic links.

---

## Sources & Verification

Derived from `file --help` and `man file` on Ubuntu 22.04.
