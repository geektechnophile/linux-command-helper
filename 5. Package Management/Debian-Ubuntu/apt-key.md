# APT-KEY — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **apt-key** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `apt-key` — Description

`apt-key` is used to manage the list of trusted keys used by `apt` to authenticate packages. Keys can be added, removed, or listed to ensure package sources are trusted.

> **Note:** `apt-key` is deprecated in Ubuntu 22.04. Users are encouraged to place key files in `/etc/apt/trusted.gpg.d/` or use signed-by in source lists.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help information

```bash
apt-key --help
# Displays usage information
```

* `-v`, `--version` : Show version information

```bash
apt-key --version
# Shows apt-key version
```

* `-q`, `--quiet` : Suppress output messages

```bash
apt-key list -q
# Lists keys quietly
```

* `-y` : Automatically answer yes to prompts (rarely used with apt-key)

```bash
apt-key add keyfile.gpg -y
# Adds key without confirmation
```

---

## 3) Subcommands Examples & Explanation

### Key Listing

* `apt-key list`

```bash
apt-key list
# Displays all trusted keys on the system
```

* `apt-key finger`

```bash
apt-key finger
# Shows fingerprint of all keys
```

### Adding Keys

* From a file

```bash
sudo apt-key add /path/to/keyfile.gpg
# Adds a GPG key from a file
```

* From a URL (using curl or wget)

```bash
curl -fsSL https://example.com/key.gpg | sudo apt-key add -
# Adds remote GPG key
```

### Removing Keys

* By key ID

```bash
sudo apt-key del ABCD1234
# Deletes key with ID ABCD1234
```

### Exporting Keys

* Export a key to a file

```bash
apt-key export ABCD1234 > mykey.gpg
# Exports key with ID ABCD1234
```

* Export all keys

```bash
apt-key exportall > trusted-keys.gpg
# Saves all trusted keys to a file
```

### Deprecated Usage Notice

* Using `apt-key add` is deprecated; use `/etc/apt/trusted.gpg.d/` or `signed-by` in `.list` files for repositories.

---

## Notes & Best Practices

* Avoid using `apt-key` in new systems; use repository-specific keyring files.
* Always verify GPG keys from trusted sources.
* Prefer `signed-by` option in `/etc/apt/sources.list.d/*.list` over global keys.
* Remove unused or old keys to reduce security risks.

---

## Sources & Verification

Derived from `apt-key --help`, `man apt-key`, and official Ubuntu documentation for 22.04 (Jammy).
