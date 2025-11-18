# SNAP — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **snap** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `snap` — Description

Snap is a package management system for installing, configuring, and managing self-contained applications called **snaps**. Snaps include all dependencies and are designed to work across Linux distributions.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help message

```bash
snap --help
# Displays help for snap command
```

* `-v`, `--version` : Show snap version

```bash
snap --version
# Shows snapd version
```

* `--beta` : Use beta channel

```bash
snap install vlc --beta
# Installs VLC from beta channel
```

* `--edge` : Use edge channel

```bash
snap install vlc --edge
# Installs VLC from edge channel
```

* `--classic` : Enable classic confinement

```bash
snap install code --classic
# Installs Visual Studio Code with classic confinement
```

---

## 3) Subcommands Examples & Explanation

### Installation & Removal

* `snap install`

```bash
snap install vlc
# Installs VLC snap from stable channel
```

* `snap remove`

```bash
snap remove vlc
# Removes VLC snap
```

### Management & Info

* `snap list`

```bash
snap list
# Lists installed snaps with version and revision
```

* `snap find`

```bash
snap find vlc
# Searches snap store for vlc packages
```

* `snap info`

```bash
snap info vlc
# Shows detailed info about VLC snap, channels, and confinement
```

* `snap refresh`

```bash
snap refresh vlc
# Updates VLC snap to the latest version
```

* `snap revert`

```bash
snap revert vlc
# Reverts VLC snap to previous version
```

* `snap enable`

```bash
snap enable vlc
# Enables a snap that was disabled
```

* `snap disable`

```bash
snap disable vlc
# Disables a snap without removing it
```

### Snap Services

* `snap services`

```bash
snap services
# Lists services provided by snaps and their status
```

* `snap start`

```bash
snap start vlc
# Starts snap service (if applicable)
```

* `snap stop`

```bash
snap stop vlc
# Stops snap service
```

### Confinement & Connections

* `snap connect`

```bash
snap connect vlc:camera
# Connects interface for snap
```

* `snap disconnect`

```bash
snap disconnect vlc:camera
# Disconnects interface for snap
```

### Other Useful Commands

* `snap changes`

```bash
snap changes
# Lists pending and completed snap tasks
```

* `snap tasks <change-id>`

```bash
snap tasks 25
# Shows tasks of a specific snap change
```

* `snap logs <snap-name>`

```bash
snap logs vlc
# Displays logs of the snap service
```

* `snap revert`

```bash
snap revert vlc
# Reverts snap to previous version
```

---

## Notes & Best Practices

* Use channels (`stable`, `candidate`, `beta`, `edge`) wisely based on stability needs.
* Use `--classic` only when snap requires full system access.
* Regularly refresh snaps to keep applications up to date.
* Use `snap disable` instead of removal if you may need the snap later.
* Manage services for snaps that provide background processes using `snap services`.
* Check logs with `snap logs <snap>` for debugging.

---

## Sources & Verification

Derived from `snap --help` and `man snap` on Ubuntu 22.04.
