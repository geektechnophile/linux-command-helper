# CHOWN — Exhaustive Command & Flags Reference

Complete options, flags, examples, and short explanations for **chown** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `chown` — Description

`chown` is used to **change the owner and/or group of a file or directory**. Ownership determines which users or groups can access and modify files.

---

## 2) Global Options & Explanation

* `--recursive`, `-R` : Recursively change ownership of directories and their contents

```bash
sudo chown -R user:group /path/to/directory
# Changes owner and group for directory and all sub-files
```

* `--verbose`, `-v` : Show files as they are processed

```bash
sudo chown -v user:group file.txt
# Prints the ownership change for file.txt
```

* `--changes`, `-c` : Like verbose, but only reports when a change is actually made

```bash
sudo chown -c user:group file.txt
# Shows output only if ownership changed
```

* `--dereference` : Affect the target of symbolic links (default behavior)

```bash
sudo chown --dereference user:group symlink
# Changes owner of the file symlink points to
```

* `--no-dereference`, `-h` : Affect the symlink itself rather than the target

```bash
sudo chown -h user:group symlink
# Changes ownership of the symlink itself
```

* `--from=<current_owner>:<current_group>` : Change only if current owner and group match

```bash
sudo chown --from=olduser:oldgroup newuser:newgroup file.txt
# Changes only if current owner is olduser and group is oldgroup
```

* `--reference=<ref_file>` : Set ownership same as reference file

```bash
sudo chown --reference=ref.txt target.txt
# target.txt gets same owner/group as ref.txt
```

---

## 3) Examples & Explanation

### Change Owner

```bash
sudo chown alice file.txt
# Changes owner to alice, group remains unchanged
```

### Change Owner and Group

```bash
sudo chown alice:developers file.txt
# Changes owner to alice and group to developers
```

### Recursive Ownership Change

```bash
sudo chown -R alice:developers /var/www
# Changes ownership for /var/www and all its contents
```

### Change Ownership Using Reference

```bash
sudo chown --reference=sample.txt target.txt
# Sets target.txt ownership same as sample.txt
```

### Change Only If Matches Current Ownership

```bash
sudo chown --from=bob:users alice:developers file.txt
# Changes ownership only if current owner is bob and group is users
```

### Change Ownership of Symbolic Link Itself

```bash
sudo chown -h alice:developers symlink
# Modifies the symlink, not the file it points to
```

---

## Notes & Best Practices

* Always verify ownership changes using `ls -l` after running `chown`.
* Use `-R` carefully; recursive ownership changes can affect system files.
* Consider using `--from` to avoid accidental modifications.
* Only root or users with sufficient privileges can change ownership of files they don’t own.

---

## Sources & Verification

Derived from `man chown` and `chown --help` on Ubuntu 22.04.
