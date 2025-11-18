# SYSTEMCTL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **systemctl** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `systemctl` — Description

`systemctl` is the control interface for **systemd**, the init system used to manage services, units, and the system state. It allows starting, stopping, enabling, disabling, and inspecting services and units.

---

## 2) Global Flags Examples & Explanation

* `-t, --type=TYPE` : Filter by unit type

```bash
systemctl -t service
# Lists only service units
```

* `-a, --all` : Show all units, including inactive

```bash
systemctl list-units -a
# Lists active and inactive units
```

* `--state=STATE` : Filter units by state (active, inactive, failed)

```bash
systemctl --state=failed
# Shows failed units only
```

* `-H, --host=HOST` : Operate on remote host

```bash
systemctl -H root@192.168.1.10 status ssh
# Checks ssh service on remote host
```

* `--no-pager` : Disable pager for output

```bash
systemctl status ssh --no-pager
# Shows status without paging
```

* `--user` : Operate on user services

```bash
systemctl --user status myapp.service
# Check status of user-level service
```

---

## 3) Subcommands Examples & Explanation

### Service Management

* `systemctl start`

```bash
systemctl start nginx.service
# Starts the nginx service immediately
```

* `systemctl stop`

```bash
systemctl stop nginx.service
# Stops the nginx service
```

* `systemctl restart`

```bash
systemctl restart nginx.service
# Restarts the service
```

* `systemctl reload`

```bash
systemctl reload nginx.service
# Reloads configuration without stopping service
```

* `systemctl status`

```bash
systemctl status nginx.service
# Displays current status of the service
```

* `systemctl enable`

```bash
systemctl enable nginx.service
# Enables service to start on boot
```

* `systemctl disable`

```bash
systemctl disable nginx.service
# Disables service from starting on boot
```

* `systemctl is-enabled`

```bash
systemctl is-enabled nginx.service
# Checks if service is enabled
```

* `systemctl is-active`

```bash
systemctl is-active nginx.service
# Checks if service is currently active
```

### Unit Management

* `systemctl list-units`

```bash
systemctl list-units
# Lists currently loaded units
```

* `systemctl list-unit-files`

```bash
systemctl list-unit-files
# Lists all unit files with enabled/disabled state
```

* `systemctl cat`

```bash
systemctl cat nginx.service
# Shows the service unit file content
```

* `systemctl mask`

```bash
systemctl mask nginx.service
# Prevents the service from being started manually or automatically
```

* `systemctl unmask`

```bash
systemctl unmask nginx.service
# Removes mask on the service
```

### System Commands

* `systemctl reboot`

```bash
systemctl reboot
# Reboots the system
```

* `systemctl poweroff`

```bash
systemctl poweroff
# Shuts down the system
```

* `systemctl suspend`

```bash
systemctl suspend
# Suspends the system
```

* `systemctl isolate`

```bash
systemctl isolate multi-user.target
# Switches system to a specific target (runlevel)
```

* `systemctl daemon-reload`

```bash
systemctl daemon-reload
# Reloads systemd manager configuration
```

* `systemctl show`

```bash
systemctl show nginx.service
# Displays detailed properties of a unit
```

---

## Notes & Best Practices

* Always check service status with `systemctl status <service>` before and after changes.
* Use `enable` and `disable` carefully for boot-time services.
* Use `mask` to prevent accidental start of critical services.
* Combine `--no-pager` for scripts or logs to avoid interactive paging.
* Use `--user` for per-user services rather than system-wide.
* Reload systemd daemon after manually editing unit files with `daemon-reload`.

---

## Sources & Verification

Derived from `systemctl --help` and `man systemctl` on Ubuntu 22.04.
