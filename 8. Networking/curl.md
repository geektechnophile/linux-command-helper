# CURL — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **curl** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `curl` — Description

`curl` is a powerful command-line tool for transferring data using URLs. It supports HTTP, HTTPS, FTP, SMTP, IMAP, SCP, SFTP, and many other protocols. Commonly used for API requests, downloading files, uploading data, and debugging network services.

---

## 2) Global Flags Examples & Explanation

* `-X`, `--request` : Specify HTTP request method

```bash
curl -X GET https://example.com
# Sends GET request
```

* `-d`, `--data` : Send POST data

```bash
curl -d "username=john&pass=123" https://example.com/login
# Sends URL-encoded data in POST request
```

* `-H`, `--header` : Add custom header

```bash
curl -H "Authorization: Bearer TOKEN" https://api.example.com
# Adds HTTP header to request
```

* `-o`, `--output` : Write output to file

```bash
curl -o file.html https://example.com
# Saves output to file.html
```

* `-O` : Save file with remote name

```bash
curl -O https://example.com/file.zip
# Saves file as file.zip
```

* `-I`, `--head` : Fetch headers only

```bash
curl -I https://example.com
# Shows response headers
```

* `-L`, `--location` : Follow redirects

```bash
curl -L https://short.url/link
# Automatically follows HTTP redirects
```

* `-u`, `--user` : Authentication

```bash
curl -u user:pass https://secure.example.com
# Sends basic auth credentials
```

* `-k`, `--insecure` : Skip TLS certificate validation

```bash
curl -k https://selfsigned.local
# Allows insecure SSL connections
```

* `-v`, `--verbose` : Detailed request/response info

```bash
curl -v https://example.com
# Debug verbose output
```

* `--compressed` : Request compressed response

```bash
curl --compressed https://example.com
# Server returns gzip/deflate if supported
```

* `-s`, `--silent` : No progress meter / errors only

```bash
curl -s https://example.com
# Quiet mode
```

* `-f`, `--fail` : Fail silently on HTTP errors

```bash
curl -f https://example.com/notfound
# Exits with error code on 4xx/5xx
```

---

## 3) Subcommands Examples & Explanation

### HTTP Request Operations

* GET request

```bash
curl https://api.example.com/users
# Simple GET request
```

* POST JSON request

```bash
curl -X POST -H "Content-Type: application/json" \
     -d '{"name":"John","age":30}' \
     https://api.example.com/users
# Sends JSON payload
```

* PUT request

```bash
curl -X PUT -d "name=John Updated" https://api.example.com/users/1
# Updates resource
```

* DELETE request

```bash
curl -X DELETE https://api.example.com/users/1
# Deletes resource
```

### Authentication & Tokens

* Basic Auth

```bash
curl -u admin:password https://example.com/admin
# Basic authentication
```

* Bearer Token

```bash
curl -H "Authorization: Bearer <token>" https://api.example.com/data
# Bearer token authentication
```

### File Downloading

* Single file

```bash
curl -O https://example.com/file.iso
# Saves as file.iso
```

* Download multiple URLs

```bash
curl -O https://a.com/a.txt -O https://b.com/b.zip
# Downloads multiple files
```

### File Uploading

* Upload with multipart/form-data

```bash
curl -F "file=@image.png" https://upload.example.com
# Uploads file to server
```

* Upload via FTP

```bash
curl -T backup.zip ftp://ftp.example.com/dir/
# Uploads via FTP
```

### SSL/TLS Options

* Use custom CA certificate

```bash
curl --cacert /path/ca.pem https://secure.example.com
# Verifies using provided CA file
```

* Client certificate

```bash
curl --cert client.pem --key client.key https://secure.example.com
# Mutual TLS authentication
```

### Proxy Usage

* Use HTTP proxy

```bash
curl -x http://proxy:8080 https://example.com
# Route request through proxy
```

* Proxy authentication

```bash
curl -x http://proxy:8080 -U user:pass https://example.com
# Proxy with credentials
```

### Cookies

* Save cookies

```bash
curl -c cookies.txt https://example.com
# Writes cookies to file
```

* Send cookies

```bash
curl -b cookies.txt https://example.com/dashboard
# Sends cookies from file
```

### Debugging & Timing

* Show timing breakdown

```bash
curl -w "%{time_total}\n" -o /dev/null -s https://example.com
# Outputs total request time
```

* Trace request

```bash
curl --trace trace.txt https://example.com
# Full dump of incoming/outgoing data
```

---

## Notes & Best Practices

* Always use `-L` when interacting with links that may redirect.
* When sending JSON, always include header `Content-Type: application/json`.
* Use `-v` or `--trace` for debugging API requests.
* Use `-f` in scripts to avoid ignoring HTTP error codes.
* Use `--compressed` for efficient network transfer.
* Do not use `-k` unless absolutely necessary; it bypasses SSL security.
* Use `-o` instead of `-O` when you want custom filenames.

---

## Sources & Verification

Derived from `curl --help` and `man curl` on Ubuntu 22.04.
