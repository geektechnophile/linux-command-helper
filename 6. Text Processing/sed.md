# **SED — Exhaustive Command & Flags Reference**

Complete subcommands, flags, examples, and short explanations for **sed** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `sed` — Description

`sed` (Stream EDitor) is a non-interactive text-processing tool used to parse, transform, and manipulate text streams. It supports substitution, insertion, deletion, pattern matching, filtering, and advanced scripting.

---

## 2) Global Flags Examples & Explanation

* `-n` : Suppress automatic printing

```bash
sed -n 'p' file.txt
# Prints only lines explicitly asked for
```

* `-e` : Add script to the execution commands

```bash
sed -e 's/foo/bar/' -e 's/hello/world/' file.txt
# Runs multiple editing commands in order
```

* `-f` : Load sed commands from file

```bash
sed -f script.sed file.txt
# Executes commands written inside script.sed
```

* `-i` : Edit files in place (modifies source file)

```bash
sed -i 's/error/success/' log.txt
# Rewrites file directly
```

* `-i.bak` : Edit in place and create backup

```bash
sed -i.bak 's/apple/orange/' fruits.txt
# Saves original file as fruits.txt.bak
```

* `-r` or `-E` : Enable extended regex (ERE)

```bash
sed -E 's/[0-9]{3}/###/' file.txt
# Uses ERE for pattern matching
```

* `-u` : Unbuffered output

```bash
sed -u 's/a/A/' file.txt
# Flushes output immediately
```

---

## 3) Subcommands Examples & Explanation

### Substitution (`s`)

* Basic Replacement

```bash
sed 's/foo/bar/' file.txt
# Replaces first occurrence of 'foo' with 'bar' in each line
```

* Replace all occurrences

```bash
sed 's/foo/bar/g' file.txt
# Global replacement on each line
```

* Case-insensitive replace

```bash
sed 's/foo/bar/Ig' file.txt
# Ig = ignore case + global
```

### Deleting (`d`)

* Delete specific line

```bash
sed '5d' file.txt
# Deletes line 5
```

* Delete a range

```bash
sed '10,20d' file.txt
# Deletes lines 10 to 20
```

* Delete matching pattern

```bash
sed '/ERROR/d' file.txt
# Deletes all lines containing ERROR
```

### Printing (`p`)

* Print matching pattern

```bash
sed -n '/success/p' log.txt
# Prints only lines with pattern 'success'
```

* Print specific line

```bash
sed -n '3p' file.txt
# Prints line 3 only
```

### Inserting (`i`), Appending (`a`), Changing (`c`)

```bash
sed '3i New Line Before' file.txt
# Inserts text before line 3
```

```bash
sed '4a New Line After' file.txt
# Appends text after line 4
```

```bash
sed '5c Replaced Entire Line' file.txt
# Replaces entire line 5 with given text
```

### Extracting (Filtering)

* Print only lines between two patterns

```bash
sed -n '/START/,/END/p' config.txt
# Extracts block between START and END
```

### Transforming (`y`)

```bash
sed 'y/abc/ABC/' file.txt
# Translates characters a→A, b→B, c→C
```

---

## 4) Advanced Sed Usage

### Using capture groups

```bash
sed -E 's/(user_)([0-9]+)/\1ID-\2/' file.txt
# Adds prefix 'ID-' to numbers after 'user_'
```

### Remove leading/trailing spaces

```bash
sed 's/^[ \t]*//; s/[ \t]*$//' file.txt
# Trims whitespace on both sides
```

### Multi-line delete using addresses

```bash
sed '1,/pattern/d' file.txt
# Deletes from start until matching line
```

### Edit only specific file line in-place

```bash
sed -i '12s/.*/updated content/' notes.txt
# Replaces only line 12 without touching others
```

---

## 5) Common Use-case Examples

### Replace text in all `.txt` files

```bash
sed -i 's/foo/bar/g' *.txt
```

### Comment lines containing a pattern

```bash
sed 's/^/# /' config.txt
```

### Uncomment lines starting with `#`

```bash
sed 's/^# *//' config.txt
```

### Extract only numbers from file

```bash
sed -n 's/[^0-9]//gp' file.txt
```

### Delete blank lines

```bash
sed '/^$/d' file.txt
```

### Find & replace using variable (bash)

```bash
sed "s/$old/$new/g" file.txt
```

---

## Notes & Best Practices

* Use `-n` with `p` to avoid printing modified and unmodified lines together.
* Always keep backup when using `-i` unless you are sure.
* Prefer `-E` for readability of complex regex.
* Use sed scripts (`.sed` files) for long transformations.
* Combine multiple commands using `-e` or semicolons inside quotes.
* Ensure proper escaping when using characters like `/`, `\`, `&`.

---

## Sources & Verification

Derived from `sed --help`, `man sed`, and GNU sed documentation on Ubuntu 22.04.
