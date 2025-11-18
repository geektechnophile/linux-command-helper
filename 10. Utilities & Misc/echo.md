# ECHO — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **echo** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `echo` — Description

`echo` is a shell built-in command that outputs the strings it is passed as arguments. It is commonly used for printing messages, variables, or formatted text in scripts and terminal sessions.

---

## 2) Global Flags Examples & Explanation

* `-n` : Do not output the trailing newline

```bash
echo -n "Hello, World!"
# Prints text without a newline at the end
```

* `-e` : Enable interpretation of backslash escapes

```bash
echo -e "Hello\tWorld\nNew Line"
# Interprets \t as tab and \n as newline
```

* `-E` : Disable interpretation of backslash escapes (default)

```bash
echo -E "Hello\tWorld\nNew Line"
# Prints \t and \n literally
```

---

## 3) Usage Examples & Explanation

### Simple Output

```bash
echo "Hello, Ubuntu 22.04"
# Prints the string to stdout
```

### Variable Printing

```bash
name="Khaju"
echo "Hello, $name"
# Prints Hello, Khaju
```

### Command Substitution

```bash
echo "Today is $(date)"
# Prints Today is <current date and time>
```

### Special Characters & Escapes

```bash
echo -e "Line1\nLine2\tTabbed"
# Line1
# Line2    Tabbed
```

* Common escape sequences:

  * `\n` : newline
  * `\t` : horizontal tab
  * `\\` : backslash
  * `\"` : double quote
  * `\a` : alert (bell)
  * `\b` : backspace
  * `\r` : carriage return

### File Redirection

```bash
echo "Hello File" > output.txt
# Writes "Hello File" to output.txt, overwriting it

echo "Append this line" >> output.txt
# Appends the line to output.txt
```

### Combining Flags

```bash
echo -ne "Loading...\r"
# Prints Loading... without newline and returns cursor to start
```

### Printing Literal Backslashes

```bash
echo -E "C:\\Users\\Username"
# Prints C:\Users\Username literally
```

### Multi-line String

```bash
echo -e "Line1\nLine2\nLine3"
# Prints text in multiple lines
```

---

## Notes & Best Practices

* Use `-n` when you don’t want an automatic newline.
* Use `-e` to interpret escape sequences for formatting.
* Prefer `echo` built-in in shell scripts over external `/bin/echo` for speed.
* Always quote variables to prevent word splitting or globbing.
* Use redirection (`>`, `>>`) for saving output to files.
* Combine `$(command)` with `echo` for dynamic content display.

---

## Sources & Verification

Derived from `echo --help` and `man echo` on Ubuntu 22.04.
