# UPDATEDB — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **updatedb** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `updatedb` — Description

`updatedb` is used to create or update the database used by the `locate` command. This database contains a list of files and directories on the system to allow for fast filename searches.

---

## 2) Global Flags Examples & Explanation

* `--help` : Display help information

```bash
updatedb --help
# Shows all options and usage
```

* `--version` : Show version information

```bash
updatedb --version
# Displays version of updatedb
```

* `--prunepaths` : Exclude directories from database

```bash
sudo updatedb --prunepaths='/tmp /var/cache'
# Excludes /tmp and /var/cache from being indexed
```

* `--prunefs` : Exclude specific filesystem types

```bash
sudo updatedb --prunefs='tmpfs devtmpfs'
# Excludes tmpfs and devtmpfs filesystems
```

* `--output` : Specify output database file path

```bash
sudo updatedb --output=/var/lib/mlocate/mlocate.db
# Writes database to specified file
```

* `--localpaths` : Limit indexing to certain directories

```bash
sudo updatedb --localpaths='/home /etc'
# Index only /home and /etc directories
```

* `--require-visibility` : Include only directories visible to all users

```bash
sudo updatedb --require-visibility 0
# Index directories even if not visible to all
```

---

## 3) Usage Examples & Explanation

* Basic Database Update

```bash
sudo updatedb
# Updates the default locate database
```

* Exclude Temporary Directories

```bash
sudo updatedb --prunepaths='/tmp /var/tmp /run'
# Prevents indexing of temporary directories
```

* Index Only Specific Directories

```bash
sudo updatedb --localpaths='/home /opt'
# Limits database to /home and /opt
```

* Use a Custom Database File

```bash
sudo updatedb --output=/home/user/mydb.db
# Creates a locate database at custom location
```

* Exclude Certain Filesystems

```bash
sudo updatedb --prunefs='nfs cifs'
# Skips NFS and CIFS mounts
```

---

## Notes & Best Practices

* Run `updatedb` with `sudo` to ensure all files are indexed.
* Customize `--prunepaths` and `--prunefs` to speed up updates and avoid indexing irrelevant directories.
* After updating the database, use `locate <filename>` to quickly search for files.
* Consider running `updatedb` via cron for automated periodic updates.

---

## Sources & Verification

Derived from `updatedb --help`, `man updatedb`, and `locate` documentation on Ubuntu 22.04.
