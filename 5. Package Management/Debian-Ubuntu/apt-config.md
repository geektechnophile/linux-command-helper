# APT-CONFIG — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt-config** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt-config` — Description

`apt-config` is a command-line tool to query or set configuration settings for APT (Advanced Package Tool). It allows inspection of configuration files, directories, and runtime values.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help information

```bash
apt-config --help
# Displays help and usage information
```

* `-v`, `--version` : Show version of APT

```bash
apt-config --version
# Prints APT version
```

* `-o KEY=VALUE` : Override configuration option temporarily

```bash
apt-config -o Dir::Cache::Archives="/tmp/cache" dump
# Temporarily sets cache directory
```

* `-c FILE`, `--config-file FILE` : Specify alternative config file

```bash
apt-config -c /etc/apt/apt.conf.d/99custom dump
# Uses specified configuration file
```

* `-q`, `-qq` : Quiet / very quiet mode

```bash
apt-config -qq dump
# Shows only essential configuration without warnings
```

---

## 3) Subcommands Examples & Explanation

### Query Configuration

* `apt-config dump`

```bash
apt-config dump
# Dumps all current configuration values
```

* `apt-config get KEY`

```bash
apt-config get APT::Cache-Limit
# Retrieves value of specific configuration key
```

* `apt-config shell`

```bash
apt-config shell APT::Cache-Limit Dir::Cache
# Outputs configuration in shell-friendly format
```

* `apt-config list`

```bash
apt-config list
# Lists configuration options with their values
```

### Set / Override Configuration Temporarily

* `apt-config -o KEY=VALUE dump`

```bash
apt-config -o Dir::Etc::sourcelist="/tmp/sources.list" dump
# Overrides the sources.list file path temporarily
```

* Combine multiple overrides

```bash
apt-config -o Dir::Cache::Archives="/tmp/cache" -o Debug::pkgAcquire=1 dump
# Overrides multiple settings temporarily
```

### Examples of Common Keys

* `Dir::Etc::sourcelist` : Path to sources.list
* `Dir::Cache::Archives` : Directory for downloaded packages
* `APT::Cache-Limit` : Max memory for cache
* `Acquire::Retries` : Number of retries for downloads
* `Debug::pkgAcquire` : Enable debugging for package acquisition

```bash
apt-config get Acquire::Retries
# Shows how many retries apt will attempt
```

---

## Notes & Best Practices

* Use `apt-config dump` to audit APT settings before scripting installations.
* Temporary overrides with `-o KEY=VALUE` do not modify system config files.
* `apt-config` is primarily for debugging, auditing, and scripting; not for persistent configuration changes.
* Combine `apt-config shell` with scripts for automated deployment setups.
* Always verify paths like `Dir::Etc::sourcelist` when using custom repositories.

---

## Sources & Verification

Derived from `apt-config --help` and `man apt-config` on Ubuntu 22.04.
