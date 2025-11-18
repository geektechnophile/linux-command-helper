# YUM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **yum** command on **RHEL/CentOS 8** with **Linux kernel 6.8** environments.

---

## 1) `yum` — Description

`yum` (Yellowdog Updater, Modified) is a package manager for RPM-based distributions. It automates the process of installing, updating, removing, and managing software packages and their dependencies.

---

## 2) Global Flags Examples & Explanation

* `-y` : Assume yes; automatically answer yes to prompts

```bash
yum -y update
# Updates all packages without asking confirmation
```

* `-q` : Quiet mode; minimal output

```bash
yum -q info vim
# Shows info quietly
```

* `-v` : Verbose mode; detailed output

```bash
yum -v install git
# Detailed installation output
```

* `--enablerepo` : Enable specific repository

```bash
yum --enablerepo=epel install htop
# Installs package from EPEL repository
```

* `--disablerepo` : Disable specific repository

```bash
yum --disablerepo=epel install vim
# Installs package without using EPEL repo
```

* `--showduplicates` : Show all available versions

```bash
yum --showduplicates list nginx
# Lists all available nginx versions
```

* `--downloadonly` : Download packages without installing

```bash
yum install --downloadonly --downloaddir=/tmp nginx
# Downloads nginx RPM to /tmp
```

* `--nogpgcheck` : Skip GPG signature check

```bash
yum install --nogpgcheck custom.rpm
# Installs RPM ignoring signature check
```

---

## 3) Subcommands Examples & Explanation

### Package Installation & Removal

* `yum install`

```bash
yum install vim
# Installs vim package with dependencies
```

* `yum remove`

```bash
yum remove nano
# Removes nano package
```

* `yum update`

```bash
yum update
# Updates all packages to latest versions
```

* `yum upgrade`

```bash
yum upgrade
# Updates all packages; also handles obsoletes
```

* `yum reinstall`

```bash
yum reinstall git
# Reinstalls git package
```

### Package Search & Info

* `yum search`

```bash
yum search httpd
# Searches for packages matching httpd
```

* `yum info`

```bash
yum info python3
# Displays detailed info about python3 package
```

* `yum list`

```bash
yum list installed
# Lists all installed packages
```

* `yum list available`

```bash
yum list available
# Lists packages available for installation
```

### Repository Management

* `yum repolist`

```bash
yum repolist
# Lists all enabled repositories
```

* `yum repoinfo`

```bash
yum repoinfo epel
# Shows detailed info about EPEL repo
```

* `yum-config-manager --enable`

```bash
yum-config-manager --enable epel
# Enables EPEL repository
```

* `yum-config-manager --disable`

```bash
yum-config-manager --disable epel
# Disables EPEL repository
```

### Cleanup & Maintenance

* `yum clean all`

```bash
yum clean all
# Removes cached packages and metadata
```

* `yum history`

```bash
yum history
# Shows transaction history
```

* `yum history undo <ID>`

```bash
yum history undo 10
# Reverts transaction with ID 10
```

* `yum check-update`

```bash
yum check-update
# Checks for available package updates
```

---

## Notes & Best Practices

* Use `-y` carefully; auto-confirm can lead to unintended removals.
* Enable or disable repositories explicitly to control package sources.
* Regularly clean cache with `yum clean all` to free disk space.
* Check transaction history to audit package changes (`yum history`).
* Use `--downloadonly` for offline installations.
* Prefer `yum update` for routine upgrades and `yum upgrade` for major version updates.

---

## Sources & Verification

Derived from `yum --help`, `man yum`, and official RHEL/CentOS documentation.
