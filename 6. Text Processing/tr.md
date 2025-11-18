# **TR — Exhaustive Command & Flags Reference**

Complete flags, examples, and short explanations for **`tr`** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `tr` — Description

`tr` (translate) reads from **STDIN** and replaces, deletes, or squeezes characters based on sets.
Common uses include lowercasing, uppercasing, removing characters, and compressing repeated characters.

---

## 2) Global Syntax

```bash
tr [OPTION]... SET1 [SET2]
```

* **SET1** – characters to match
* **SET2** – replacement characters (optional depending on operation)

---

## 3) Flags Examples & Explanation

### **`-d` — Delete characters**

```bash
echo "hello 123" | tr -d '0-9'
# Output: hello 
# Deletes digits
```

---

### **`-s` — Squeeze (merge repeated characters)**

```bash
echo "aa    bb" | tr -s ' '
# Output: a bb
# Replaces repeated spaces with a single space
```

---

### **`-c` — Complement SET1 (i.e., NOT the set)**

```bash
echo "abc123" | tr -cd '0-9'
# Output: 123
# Keeps only digits (deletes all non-digits)
```

---

### **`-t` — Truncate SET1 to SET2 length**

```bash
echo "abcdef" | tr -t 'a-z' 'A'
# Output: AAAAAA
# SET1 is truncated to the length of SET2 (1 character)
```

---

## 4) Common SET Expressions

| Expression  | Meaning                 |
| ----------- | ----------------------- |
| `a-z`       | All lowercase letters   |
| `A-Z`       | All uppercase letters   |
| `0-9`       | Digits                  |
| `[:space:]` | Whitespace              |
| `[:alnum:]` | Alphanumeric characters |
| `[:lower:]` | Lowercase letters       |
| `[:upper:]` | Uppercase letters       |

---

## 5) Translation Examples (SET1 → SET2)

### **Lowercase → Uppercase**

```bash
echo "hello" | tr 'a-z' 'A-Z'
# Output: HELLO
```

### **Uppercase → Lowercase**

```bash
echo "HELLO" | tr 'A-Z' 'a-z'
# Output: hello
```

### **Replace spaces with underscores**

```bash
echo "hello world test" | tr ' ' '_'
# Output: hello_world_test
```

### **ROT13 encoding**

```bash
echo "hello" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
# Output: uryyb
```

---

## 6) Delete Examples (`-d`)

### **Remove digits**

```bash
echo "abc123" | tr -d '0-9'
# Output: abc
```

### **Remove specific characters**

```bash
echo "hello!" | tr -d '!'
# Output: hello
```

---

## 7) Squeeze Examples (`-s`)

### **Remove duplicate letters**

```bash
echo "aaabbbccc" | tr -s 'abc'
# Output: abc
```

### **Compress repeated newlines**

```bash
tr -s '\n' < file.txt
# Removes extra blank lines
```

---

## 8) Complement Examples (`-c`)

### **Keep only letters**

```bash
echo "a1b2c3!" | tr -cd 'a-zA-Z'
# Output: abc
```

### **Keep only numbers**

```bash
echo "id=45&user=20" | tr -cd '0-9'
# Output: 4520
```

---

## 9) Advanced Usage

### **Map multiple characters to a single character**

```bash
echo "12345" | tr '0-9' 'X'
# Output: XXXXX
```

---

### **Remove non-printable characters**

```bash
tr -cd '[:print:]' < file.txt
```

---

### **Convert Windows CRLF → Linux LF**

```bash
tr -d '\r' < winfile.txt > linuxfile.txt
```

---

### **Translate tabs → spaces**

```bash
tr '\t' ' ' < file.txt
```

---

## Notes & Best Practices

* `tr` works **only with STDIN**, not files directly — always use pipes or input redirection.
* Character ranges (`a-z`) depend on locale; use `LC_ALL=C` for predictable behavior.
* Use `[:lower:]`/`[:upper:]` instead of `a-z`/`A-Z` in multilingual environments.
* For complex text processing, prefer `sed` or `awk`.

---

## Sources & Verification

Derived from `tr --help` and `man tr` on Ubuntu 22.04.
