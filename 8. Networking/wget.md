# WGET — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **wget** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `wget` — Description

`wget` is a non-interactive network downloader supporting HTTP, HTTPS, and FTP. It can download files, mirror entire websites, resume downloads, handle authentication, and operate in background scripts or cron jobs.

---

## 2) Global Flags, Examples & Explanation

### Basic Options

* `-O`, `--output-document=<file>` : Save download to a specific filename

```bash
wget -O ubuntu.iso https://releases.ubuntu.com/22.04/ubuntu.iso
# Saves the file as ubuntu.iso
```

* `-c`, `--continue` : Resume partial download

```bash
wget -c https://example.com/largefile.zip
# Continues downloading if partially downloaded
```

* `--no-check-certificate` : Skip SSL certificate verification

```bash
wget --no-check-certificate https://self-signed.example.com/file
# Ignores invalid SSL certificate
```

* `--user`, `--password` : HTTP/FTP authentication

```bash
wget --user admin --password pass123 http://example.com/secure/file
# Downloads using basic auth
```

* `-q`, `--quiet` : Suppress output

```bash
wget -q https://example.com/file
# No output printed
```

* `-v`, `--verbose` : Enable verbose output

```bash
wget -v https://example.com/file
# Detailed output
```

* `--timeout=<seconds>` : Set network timeout

```bash
wget --timeout=10 https://example.com/file
# Times out if no response within 10s
```

---

## 3) Subcommands / Functional Groups, Examples & Explanation

### Download Management

* Basic download

```bash
wget https://example.com/file.zip
# Downloads file to current directory
```

* Download multiple files from list

```bash
wget -i urls.txt
# Downloads each URL listed in urls.txt
```

* Retry downloads

```bash
wget --tries=10 https://example.com/file
# Set number of retries to 10
```

* Limit download speed

```bash
wget --limit-rate=500k https://example.com/file
# Limits speed to 500 KB/s
```

### Recursive Downloading (Website Mirroring)

* Enable recursive download

```bash
wget -r https://example.com/
# Recursively download website content
```

* Convert links for local browsing

```bash
wget -r -k https://example.com/
# Converts links to local paths
```

* Mirror site completely

```bash
wget --mirror https://example.com/
# Equivalent to: -r -N -l inf --no-remove-listing
```

* Set recursion depth

```bash
wget -r -l 3 https://example.com/
# Recursion depth = 3
```

* Exclude file types

```bash
wget -r --reject=png,jpg https://example.com/
# Avoids downloading images
```

### HTTP / HTTPS Options

* Custom headers

```bash
wget --header="Authorization: Bearer TOKEN" https://api.example.com/data
# Adds custom HTTP header
```

* POST request

```bash
wget --post-data="name=john&age=25" https://example.com/api
# Sends POST request with form data
```

* Cookies support

```bash
wget --save-cookies=cookies.txt --keep-session-cookies https://example.com/login
# Saves cookies for next use
```

```bash
wget --load-cookies=cookies.txt https://example.com/profile
# Uses saved cookies
```

### FTP Options

* FTP download with credentials

```bash
wget ftp://user:password@example.com/file
# Downloads file from FTP server
```

* Passive mode

```bash
wget --ftp-pasv ftp://example.com/file
# Uses passive FTP mode
```

---

## 4) Advanced Options

### Background & Logging

* Run in background

```bash
wget -b https://example.com/file
# Output logged to wget-log
```

* Log output to specific file

```bash
wget -o download.log https://example.com/file
# Saves logs to download.log
```

### User-Agent Modification

```bash
wget --user-agent="Mozilla/5.0" https://example.com
# Spoofs browser user-agent
```

### Robots.txt

```bash
wget -e robots=off -r https://example.com
# Ignores robots.txt restrictions
```

### IPv4 / IPv6 Preference

```bash
wget -4 https://example.com
# Use IPv4 only
```

```bash
wget -6 https://example.com
# Use IPv6 only
```

---

## Notes & Best Practices

* Always use `-c` when downloading large files to prevent data loss on network failure.
* Use `--limit-rate` when downloading from slow servers to avoid connection resets.
* Use `--mirror` + `-k` for clean website backups.
* For automation scripts, combine:

  * `-q` for suppressed output
  * `-o logfile` for logging
  * `-c` for resume
* For authenticated environments, avoid plain-text passwords; prefer `.wgetrc` or token-based headers.
* When dealing with self-signed SSL certificates, only use `--no-check-certificate` when trusted.

---

## Sources & Verification

Derived from `wget --help`, `man wget`, and GNU Wget 1.21.2 documentation on Ubuntu 22.04.
