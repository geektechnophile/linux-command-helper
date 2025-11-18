# BG — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **bg** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `bg` — Description

The `bg` command resumes suspended jobs in the background, allowing them to continue execution while freeing the terminal for other tasks. It is a shell built-in, commonly used in bash and other POSIX-compliant shells.

---

## 2) Global Flags Examples & Explanation

`bg` does not have traditional global flags like external commands; it relies on shell job control options.

* `%job_id` : Specifies the job number to resume in background.

```bash
bg %1
# Resumes job number 1 in background
```

* `-` : Default flag (optional), resumes the most recently suspended job.

```bash
bg
# Resumes the last suspended job
```

---

## 3) Subcommands Examples & Explanation

Since `bg` is a built-in, its usage revolves around shell jobs.

### Job Management

* `jobs`

```bash
jobs
# Lists all background and suspended jobs with their IDs
```

* `fg`

```bash
fg %1
# Brings job number 1 to foreground
```

* Suspend a job (Ctrl+Z)

```bash
sleep 100
# Press Ctrl+Z to suspend
[1]+  Stopped                 sleep 100
```

* Resume job in background

```bash
bg %1
# Job 1 (sleep 100) continues running in background
```

* Check background job status

```bash
jobs -l
# Shows jobs with their process IDs and status
```

---

## Notes & Best Practices

* Always use `jobs` to check job IDs before using `bg`.
* `%+` refers to the current job; `%-` refers to the previous job.
* `bg` works only with suspended jobs; active foreground jobs cannot be sent directly to background without suspending first.
* Combine with `nohup` for long-running processes that should survive shell exit.
* Background processes still produce output to terminal unless redirected (`&> output.log`).

---

## Sources & Verification

Derived from `help bg`, `man bash`, and `info bash` on Ubuntu 22.04.
