# PING — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **ping** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `ping` — Description

`ping` is a network diagnostic tool used to test connectivity between the local machine and a remote host. It sends ICMP echo-request packets and waits for responses to measure packet loss, latency, and network reliability.

---

## 2) Global Flags / Options — Examples & Explanation

* `-c <count>` : Number of packets to send

```bash
ping -c 5 google.com
# Sends 5 ICMP echo requests and stops automatically
```

* `-i <interval>` : Interval between packets (in seconds)

```bash
ping -i 2 google.com
# Sends a ping every 2 seconds
```

* `-w <timeout>` : Total timeout before ping exits

```bash
ping -w 10 google.com
# Stops after 10 seconds regardless of packet count
```

* `-W <timeout>` : Timeout for each reply (in seconds)

```bash
ping -W 2 google.com
# Waits max 2 seconds for each reply
```

* `-s <size>` : Packet size (payload only)

```bash
ping -s 1024 google.com
# Sends ICMP packets with 1024 bytes of payload
```

* `-t <ttl>` : Set Time-To-Live value

```bash
ping -t 64 google.com
# Sets packet TTL to 64 hops
```

* `-4` : Use IPv4 explicitly

```bash
ping -4 google.com
# Forces IPv4 ping
```

* `-6` : Use IPv6 explicitly

```bash
ping -6 google.com
# Forces IPv6 ping
```

* `-a` : Audible ping

```bash
ping -a google.com
# Beeps on each reply
```

* `-q` : Quiet output (summary only)

```bash
ping -q google.com
# Prints only start & summary statistics
```

* `-f` : Flood ping (root only)

```bash
sudo ping -f google.com
# Sends packets as fast as possible (use with caution)
```

* `-p <pattern>` : Specify custom payload pattern (hex)

```bash
ping -p ff google.com
# Sends packets filled with 0xff
```

---

## 3) Subcommands / Usage Variants — Examples & Explanation

### Basic Connectivity Test

* Simple ping with no limit:

```bash
ping google.com
# Continuously pings the host until stopped with Ctrl+C
```

### Ping with Statistics Only

* Show stats after completion:

```bash
ping -c 4 -q google.com
# Quiet mode, prints only the summary
```

### High Payload Testing

* Test MTU or packet fragmentation:

```bash
ping -c 4 -s 1472 google.com
# Payload near typical 1500 MTU size
```

### Network Congestion/Flood Test

* Stress test link (root only):

```bash
sudo ping -f google.com
# Flood mode for performance testing
```

### IPv6 Ping

* Ping an IPv6-enabled host:

```bash
ping -6 ipv6.google.com
# Performs ping using ICMPv6 packets
```

### TTL Hops Debugging

* Check routing path:

```bash
ping -t 1 google.com
# TTL=1 to see first hop (similar to traceroute behavior)
```

### Ping with Deadline

* Stop after exactly N seconds:

```bash
ping -w 5 google.com
# Ends at 5 seconds regardless of replies
```

---

## Notes & Best Practices

* Use `-c` to avoid infinite pings when running scripts.
* Use `-4` or `-6` when DNS resolves to both IP families.
* High packet sizes help identify fragmentation issues.
* Flood mode (`-f`) should be used cautiously—can overload networks.
* TTL helps in debugging paths and routing loops.
* Quiet mode (`-q`) is useful for automation and cronjobs.

---

## Sources & Verification

Derived from `ping --help` and `man ping` on Ubuntu 22.04.
