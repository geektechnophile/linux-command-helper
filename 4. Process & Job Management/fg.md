# FG — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **fg** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `fg` — Description

`fg` is a shell builtin command used to resume a job that was suspended or running in the background. It brings the specified job to the foreground of the current shell session.

---

## 2) Global Flags Examples & Explanation

`fg` does not have global flags like typical commands. Its behavior is controlled through job specifications and shell options.

---

## 3) Usage Examples & Explanation

### Basic Usage

* Resume the most recent background job:

```bash
fg
# Brings the most recently suspended or backgrounded job to foreground
```

* Resume a specific job by job number:

```bash
fg %1
# Brings job number 1 to foreground
```

* Using job name pattern (if supported by shell):

```bash
fg %[job_name]
# Brings job matching the name to foreground
```

---

### Job Management Integration

* List jobs to identify job numbers:

```bash
jobs
# Lists all background/suspended jobs with job numbers
```

* Suspend a running job:

```bash
Ctrl+Z
# Suspends the currently running foreground job
```

* Send a job to background:

```bash
bg %1
# Resumes job number 1 in the background
```

* Bring that background job back to foreground:

```bash
fg %1
# Moves job 1 from background to foreground
```

---

## Notes & Best Practices

* Use `jobs` to check job status before using `fg`.
* The `%` symbol is required to specify job numbers.
* Only jobs from the current shell session can be resumed with `fg`.
* Use `Ctrl+Z` to suspend and `bg` to continue in background before bringing it to foreground with `fg`.

---

## Sources & Verification

Derived from `man bash` and `help fg` on Ubuntu 22.04.
