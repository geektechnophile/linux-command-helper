# LOGINCTL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **loginctl** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `loginctl` — Description

`loginctl` is a command-line utility to introspect and control the state of the **systemd login manager**. It allows administrators to manage user sessions, seats, and user logins.

---

## 2) Global Flags Examples & Explanation

* `--no-pager` : Do not pipe output into a pager

```bash
loginctl --no-pager
# Displays all output directly in terminal
```

* `-p`, `--property` : Show only specific properties

```bash
loginctl show-session 2 -p Name,Active
# Displays only Name and Active status of session 2
```

* `-h`, `--help` : Show help information

```bash
loginctl --help
# Displays help for loginctl command
```

* `-V`, `--version` : Show version of systemd/loginctl

```bash
loginctl --version
# Displays loginctl/systemd version
```

---

## 3) Subcommands Examples & Explanation

### Session Management

* `loginctl list-sessions`

```bash
loginctl list-sessions
# Lists all current sessions with IDs, users, and seats
```

* `loginctl show-session <ID>`

```bash
loginctl show-session 2
# Shows detailed properties of session 2
```

* `loginctl terminate-session <ID>`

```bash
loginctl terminate-session 2
# Terminates session 2
```

* `loginctl unlock-session <ID>`

```bash
loginctl unlock-session 2
# Unlocks session 2 if it is locked
```

* `loginctl lock-session <ID>`

```bash
loginctl lock-session 2
# Locks session 2
```

### User Management

* `loginctl list-users`

```bash
loginctl list-users
# Lists all logged-in users
```

* `loginctl show-user <USER>`

```bash
loginctl show-user gecko
# Shows properties of the user "gecko"
```

* `loginctl enable-linger <USER>`

```bash
loginctl enable-linger gecko
# Allows user "gecko" to run long-lived processes even when logged out
```

* `loginctl disable-linger <USER>`

```bash
loginctl disable-linger gecko
# Disables lingering for user "gecko"
```

### Seat Management

* `loginctl list-seats`

```bash
loginctl list-seats
# Lists seats (hardware login contexts)
```

* `loginctl show-seat <SEAT>`

```bash
loginctl show-seat seat0
# Displays details of seat0
```

* `loginctl activate <SEAT>`

```bash
loginctl activate seat0
# Activates the specified seat
```

### Miscellaneous

* `loginctl reboot`

```bash
loginctl reboot
# Requests system reboot via systemd
```

* `loginctl power-off`

```bash
loginctl power-off
# Requests system power off via systemd
```

* `loginctl suspend`

```bash
loginctl suspend
# Suspends the system
```

* `loginctl hibernate`

```bash
loginctl hibernate
# Hibernates the system
```

* `loginctl hybrid-sleep`

```bash
loginctl hybrid-sleep
# Suspends and hibernates the system
```

---

## Notes & Best Practices

* Use `list-sessions` and `list-users` to quickly inspect logged-in entities.
* `terminate-session` is safer than `kill` for ending user sessions.
* Use `enable-linger` for running background services for a user.
* Always check session IDs carefully before locking, unlocking, or terminating.
* Seat management is mostly relevant on multi-seat systems.

---

## Sources & Verification

Derived from `loginctl --help` and `man loginctl` on Ubuntu 22.04.
