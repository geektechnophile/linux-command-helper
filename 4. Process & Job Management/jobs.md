# JOBS — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **jobs** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `jobs` — Description

The `jobs` command displays the status of jobs started in the current shell session. Jobs are processes that the shell manages, which can be running in the foreground or background.

---

## 2) Global Flags Examples & Explanation

* `-l` : Display process IDs (PIDs) along with job numbers

```bash
jobs -l
# Lists jobs with their process IDs
```

* `-p` : Display only the PIDs of the jobs

```bash
jobs -p
# Prints only process IDs of current jobs
```

* `-r` : Display only running jobs

```bash
jobs -r
# Lists jobs that are currently running
```

* `-s` : Display only stopped jobs

```bash
jobs -s
# Lists jobs that are currently stopped
```

---

## 3) Subcommands Examples & Explanation

### Job Control

* `bg`

```bash
bg %1
# Resumes job number 1 in the background
```

* `fg`

```bash
fg %1
# Brings job number 1 to the foreground
```

* `kill %1`

```bash
kill %1
# Terminates job number 1
```

### Job Listing

* `jobs`

```bash
jobs
# Lists all jobs with status: Running, Stopped
```

* `jobs -l`

```bash
jobs -l
# Lists jobs with job numbers and PIDs
```

* `jobs -p`

```bash
jobs -p
# Lists only PIDs of jobs
```

---

## Notes & Best Practices

* Use `%job_number` to reference a job for `fg`, `bg`, or `kill`.
* Jobs are shell-specific; opening a new terminal will not show jobs from another shell session.
* Use `Ctrl+Z` to suspend a foreground job and place it in the background with `bg`.
* Combine `jobs` with `ps` for more detailed process info.

---

## Sources & Verification

Derived from `jobs --help`, `man bash`, and Bash shell job control documentation on Ubuntu 22.04.
