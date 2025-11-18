# GLANCES — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **glances** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `glances` — Description

Glances is a cross-platform monitoring tool for system resources including CPU, memory, disk I/O, network, processes, and sensors. It provides real-time information in a terminal-based interface and supports web server mode.

---

## 2) Global Flags Examples & Explanation

* `-h`, `--help` : Display help message

```bash
glances -h
# Shows available options and usage
```

* `-v`, `--version` : Display version

```bash
glances -v
# Shows glances version
```

* `-t`, `--time` : Set refresh interval in seconds

```bash
glances -t 5
# Updates statistics every 5 seconds
```

* `-w`, `--webserver` : Launch web server interface

```bash
glances -w
# Starts Glances in web server mode at http://localhost:61208
```

* `-C`, `--config` : Use custom configuration file

```bash
glances -C /home/user/glances.conf
# Loads Glances configuration from specified file
```

* `-B`, `--bind` : Bind address for web server

```bash
glances -w -B 0.0.0.0
# Makes web interface accessible from all network interfaces
```

* `-p`, `--port` : Set web server port

```bash
glances -w -p 8080
# Runs web server on port 8080
```

* `-s`, `--server` : Run Glances in server mode for remote monitoring

```bash
glances -s
# Starts Glances as server waiting for client connections
```

* `-c`, `--client` : Connect to remote Glances server

```bash
glances -c 192.168.1.10:61208
# Connects to remote Glances server at given IP and port
```

* `--disable-plugin` : Disable specific plugin(s)

```bash
glances --disable-plugin mem,network
# Disables memory and network plugins
```

* `-q`, `--quiet` : Minimal output (no curses interface)

```bash
glances -q
# Outputs stats in non-interactive mode
```

* `-f`, `--export` : Export stats to file or external system (e.g., CSV, JSON, InfluxDB)

```bash
glances -f csv -o /home/user/glances.csv
# Exports system metrics to CSV file
```

---

## 3) Subcommands Examples & Explanation

### Local Monitoring

* `glances` (default)

```bash
glances
# Opens interactive curses interface showing all system stats
```

* `glances -t 2`

```bash
glances -t 2
# Updates stats every 2 seconds
```

### Remote Monitoring

* `glances -s`

```bash
glances -s
# Runs server for remote monitoring
```

* `glances -c 192.168.0.100`

```bash
glances -c 192.168.0.100
# Connects to remote Glances server at 192.168.0.100
```

### Web Interface

* `glances -w`

```bash
glances -w
# Starts web server interface at http://localhost:61208
```

* `glances -w -B 0.0.0.0 -p 8080`

```bash
glances -w -B 0.0.0.0 -p 8080
# Web server accessible from all interfaces on port 8080
```

### Exporting Metrics

* `glances -f csv -o /tmp/glances.csv`

```bash
glances -f csv -o /tmp/glances.csv
# Exports system stats to CSV file
```

* `glances -f influxdb -o "http://localhost:8086"`

```bash
glances -f influxdb -o "http://localhost:8086"
# Sends metrics to InfluxDB instance
```

### Plugins Control

* `glances --disable-plugin diskio,network`

```bash
glances --disable-plugin diskio,network
# Disables disk I/O and network monitoring
```

---

## Notes & Best Practices

* Use `-t` to adjust refresh interval for better performance.
* Run with `--webserver` for remote access without SSH.
* Combine server (`-s`) and client (`-c`) modes for distributed monitoring.
* Export metrics to CSV/JSON for integration with dashboards.
* Disable unnecessary plugins to reduce CPU usage.
* Web interface defaults to port `61208` unless overridden.

---

## Sources & Verification

Derived from `glances --help`, `man glances`, and official documentation at [https://nicolargo.github.io/glances/](https://nicolargo.github.io/glances/).
