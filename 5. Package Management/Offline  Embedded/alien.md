# ALIEN — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **alien** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `alien` — Description

`alien` is a tool to convert between different Linux package formats: `.rpm`, `.deb`, `.slp`, and `.tgz`. It allows installing software from foreign package formats on Debian-based systems.

---

## 2) Global Flags Examples & Explanation

* `-d` : Convert package to Debian `.deb`

```bash
sudo alien -d package.rpm
# Converts RPM to DEB
```

* `-r` : Convert package to RPM `.rpm`

```bash
sudo alien -r package.deb
# Converts DEB to RPM
```

* `-t` : Convert package to tarball `.tgz`

```bash
sudo alien -t package.rpm
# Converts RPM to tar.gz
```

* `-p` : Convert package to Slackware `.slp`

```bash
sudo alien -p package.rpm
# Converts RPM to Slackware package
```

* `-c` : Include scripts (post-install, pre-install) in converted package

```bash
sudo alien -d -c package.rpm
# Converts RPM to DEB and includes scripts
```

* `--scripts` : Same as `-c`, preserve maintainer scripts

```bash
sudo alien --scripts -d package.rpm
# Includes install scripts
```

* `-k` : Keep version number (do not change)

```bash
sudo alien -k -d package.rpm
# Converts RPM to DEB while keeping original version
```

* `-i` : Install the converted package after conversion

```bash
sudo alien -i package.rpm
# Converts and installs in one step
```

* `-v` : Verbose mode

```bash
sudo alien -v -d package.rpm
# Shows detailed conversion steps
```

---

## 3) Subcommands Examples & Explanation

### Basic Conversion

* RPM → DEB

```bash
sudo alien -d firefox.rpm
# Creates firefox.deb
```

* DEB → RPM

```bash
sudo alien -r example.deb
# Creates example.rpm
```

* RPM → TGZ

```bash
sudo alien -t sample.rpm
# Creates sample.tgz
```

* RPM → Slackware

```bash
sudo alien -p package.rpm
# Creates Slackware package
```

### Conversion With Scripts

```bash
sudo alien -d -c software.rpm
# Converts to DEB including pre/post-install scripts
```

### Convert and Install

```bash
sudo alien -i program.rpm
# Converts and installs automatically
```

### Keep Version During Conversion

```bash
sudo alien -k -d tool.rpm
# DEB created retains original RPM version
```

### Verbose Conversion

```bash
sudo alien -v -d app.rpm
# Shows detailed messages during conversion
```

---

## Notes & Best Practices

* Always run `alien` with `sudo` for installation.
* Use `-c` or `--scripts` if the package requires post-install scripts.
* Use `-k` to retain versioning when converting packages for production systems.
* Converting packages does not guarantee 100% compatibility; test after installation.
* Avoid overwriting system-critical packages with alien-converted files.
* Check dependencies before installing converted packages.

---

## Sources & Verification

Derived from `alien --help` and `man alien` on Ubuntu 22.04.
