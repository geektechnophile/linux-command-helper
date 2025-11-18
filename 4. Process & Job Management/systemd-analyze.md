# SYSTEMD-ANALYZE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **systemd-analyze** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `systemd-analyze` — Description

`systemd-analyze` is a tool to analyze and debug the boot performance of systemd-based Linux systems. It can show total boot time, breakdown of kernel and userspace initialization, critical chain analysis, and plot boot sequences.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Show help message

```bash
systemd-analyze --help
# Displays all options and usage
```

* `-v`, `--version` : Show version information

```bash
systemd-analyze --version
# Shows version of systemd-analyze
```

* `blame` : Lists services ordered by time taken

```bash
systemd-analyze blame
# Shows boot time per service
```

* `critical-chain` : Shows the time-critical chain of units

```bash
systemd-analyze critical-chain
# Displays which services delayed boot the most
```

* `time` : Show total startup time

```bash
systemd-analyze time
# Kernel, userspace, and total boot time
```

* `plot` : Generate an SVG plot of boot sequence

```bash
systemd-analyze plot > boot.svg
# Creates visual representation of boot process
```

* `dot` : Output boot sequence as Graphviz DOT format

```bash
systemd-analyze dot | dot -Tsvg -o boot-graph.svg
# Graphviz-based boot graph
```

---

## 3) Subcommands Examples & Explanation

### Boot Timing

* `systemd-analyze time`

```bash
systemd-analyze time
# Example output: Startup finished in 2.345s (kernel) + 3.456s (userspace) = 5.801s
```

* `systemd-analyze blame`

```bash
systemd-analyze blame
# Lists all services sorted by initialization time
```

* `systemd-analyze critical-chain`

```bash
systemd-analyze critical-chain
# Shows which units block boot progression
```

### Plotting Boot Sequence

* `systemd-analyze plot > boot.svg`

```bash
systemd-analyze plot > boot.svg
# Generates an SVG file visualizing service startup times
```

* `systemd-analyze dot | dot -Tsvg -o boot-graph.svg`

```bash
systemd-analyze dot | dot -Tsvg -o boot-graph.svg
# Converts boot dependencies into Graphviz format
```

### Security & Misc

* `systemd-analyze security`

```bash
systemd-analyze security
# Evaluates security configuration of units
```

* `systemd-analyze verify <unit-file>`

```bash
systemd-analyze verify nginx.service
# Checks validity of a systemd unit file
```

---

## Notes & Best Practices

* Use `blame` to quickly identify slow-starting services.
* Use `critical-chain` to optimize boot by analyzing dependent units.
* `plot` and `dot` outputs are useful for visual inspection of boot process.
* Combine with `journalctl -b` for detailed boot logs.
* Consider disabling or masking unneeded services to improve startup time.
* Ensure Graphviz (`dot`) is installed to utilize `dot` output format.

---

## Sources & Verification

Derived from `systemd-analyze --help` and `man systemd-analyze` on Ubuntu 22.04.
