# JOURNALCTL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **journalctl** command on **Ubuntu 22.04 (Jammy)** with **systemd 253** environments.

---

## 1) `journalctl` — Description

`journalctl` is a utility for querying and displaying logs from **systemd’s journal**. It can show logs from the kernel, services, and applications in a structured, time-ordered manner.

---

## 2) Global Flags Examples & Explanation

* `-b`, `--boot` : Show messages from a specific boot

```bash
journalctl -b
# Displays logs from current boot
```

```bash
journalctl -b -1
# Displays logs from previous boot
```

* `-u`, `--unit` : Show messages for a specific systemd unit

```bash
journalctl -u nginx.service
# Shows logs for nginx service
```

* `-f`, `--follow` : Follow new log entries

```bash
journalctl -f
# Follows journal in real-time
```

* `-n`, `--lines` : Show last N lines

```bash
journalctl -n 50
# Displays last 50 log entries
```

* `-r`, `--reverse` : Reverse output order

```bash
journalctl -r
# Shows newest entries first
```

* `--since` / `--until` : Show logs in a time range

```bash
journalctl --since "2025-11-01 10:00" --until "2025-11-01 12:00"
# Shows logs in specified time window
```

* `-p`, `--priority` : Show logs of a specific priority

```bash
journalctl -p err
# Shows only error-level logs
```

* `-k`, `--dmesg` : Show kernel messages only

```bash
journalctl -k
# Displays kernel logs
```

* `-o`, `--output` : Specify output format (short, json, cat, verbose)

```bash
journalctl -o json-pretty
# Outputs logs in JSON format
```

* `-x` : Show explanatory messages

```bash
journalctl -xe
# Shows logs with extra explanations for errors
```

---

## 3) Subcommands Examples & Explanation

### Boot Logs

* `journalctl -b`

```bash
journalctl -b
# Shows logs from current boot
```

* `journalctl -b -1`

```bash
journalctl -b -1
# Shows logs from previous boot
```

### Service Logs

* `journalctl -u <service>`

```bash
journalctl -u ssh.service
# Displays logs for SSH service
```

* `journalctl -u <service> -f`

```bash
journalctl -u nginx.service -f
# Follows Nginx logs in real-time
```

### Time Filtering

* `journalctl --since "2025-11-01"`

```bash
journalctl --since "2025-11-01"
# Shows logs from Nov 1, 2025 to now
```

* `journalctl --since "10:00" --until "12:00"`

```bash
journalctl --since "10:00" --until "12:00"
# Shows logs between 10:00 and 12:00 today
```

### Priority & Kernel Logs

* `journalctl -p warning`

```bash
journalctl -p warning
# Shows warning and higher severity logs
```

* `journalctl -k -f`

```bash
journalctl -k -f
# Follows kernel messages in real-time
```

### Output Formats

* `journalctl -o short-monotonic`

```bash
journalctl -o short-monotonic
# Shows logs with monotonic timestamps
```

* `journalctl -o json`

```bash
journalctl -o json
# Outputs logs in JSON format
```

---

## Notes & Best Practices

* Use `-u <service>` to debug specific services.
* Use `-f` to monitor live logs during troubleshooting.
* Combine `--since` and `--until` for targeted log inspection.
* Combine `-p` with `-u` to focus on critical errors in a service.
* Kernel logs (`-k`) are useful for driver or hardware issues.
* Persistent logs require `/var/log/journal` directory to exist.
* Output formats (`-o`) can be used for automated parsing.

---

## Sources & Verification

Derived from `journalctl --help` and `man journalctl` on Ubuntu 22.04.
