# QEMU-SYSTEM-ARM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **qemu-system-arm** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `qemu-system-arm` — Description

`qemu-system-arm` is a full system emulator for ARM architectures. It allows running ARM virtual machines, emulating various boards, CPUs, and peripherals for development, testing, and debugging.

---

## 2) Global Flags Examples & Explanation

* `-M`, `--machine` : Specify machine type

```bash
qemu-system-arm -M versatilepb -m 256M
# Emulates VersatilePB board with 256MB RAM
```

* `-cpu` : Specify CPU model

```bash
qemu-system-arm -M versatilepb -cpu cortex-a8
# Uses Cortex-A8 CPU
```

* `-m` : Set memory size

```bash
qemu-system-arm -M versatilepb -m 512M
# Sets 512MB RAM
```

* `-nographic` : Disable graphical output

```bash
qemu-system-arm -M versatilepb -nographic -kernel zImage
# Runs without GUI, uses serial console
```

* `-kernel` : Specify kernel image

```bash
qemu-system-arm -M versatilepb -kernel zImage
# Loads ARM kernel image
```

* `-append` : Kernel command line

```bash
qemu-system-arm -M versatilepb -kernel zImage -append "console=ttyAMA0 root=/dev/sda1"
# Passes arguments to kernel
```

* `-drive` : Define storage devices

```bash
qemu-system-arm -M versatilepb -drive file=rootfs.img,if=scsi,format=raw
# Attaches storage image
```

* `-netdev` & `-device` : Networking

```bash
qemu-system-arm -M versatilepb -netdev user,id=net0 -device rtl8139,netdev=net0
# Configures user-mode networking
```

* `-smp` : Number of CPUs

```bash
qemu-system-arm -M versatilepb -smp 2
# Uses 2 CPU cores
```

* `-serial` : Serial port redirection

```bash
qemu-system-arm -M versatilepb -serial stdio
# Maps serial console to host terminal
```

* `-monitor` : Monitor interface

```bash
qemu-system-arm -M versatilepb -monitor stdio
# Access QEMU monitor from terminal
```

* `-S` : Freeze CPU at startup

```bash
qemu-system-arm -M versatilepb -S -s
# Waits for debugger connection
```

* `-gdb` : GDB server for debugging

```bash
qemu-system-arm -M versatilepb -gdb tcp::1234 -S
# Waits for GDB to connect on port 1234
```

---

## 3) Subcommands Examples & Explanation

### System Emulation

* `qemu-system-arm -M versatilepb -kernel zImage -hda rootfs.img`

```bash
qemu-system-arm -M versatilepb -kernel zImage -hda rootfs.img -append "console=ttyAMA0 root=/dev/sda1"
# Boots ARM system with kernel and root filesystem
```

* `qemu-system-arm -M vexpress-a9 -m 1024M`

```bash
qemu-system-arm -M vexpress-a9 -m 1024M -nographic
# Emulates VExpress-A9 board with 1GB RAM without GUI
```

### Networking

* User-mode networking

```bash
qemu-system-arm -M versatilepb -netdev user,id=net0 -device rtl8139,netdev=net0
# Quick network access without host setup
```

* TAP networking

```bash
qemu-system-arm -M versatilepb -netdev tap,id=net0,ifname=tap0,script=no,downscript=no -device rtl8139,netdev=net0
# Uses TAP interface for bridged network
```

### Storage Devices

* IDE drive

```bash
qemu-system-arm -M versatilepb -hda rootfs.img
# Attaches IDE hard disk image
```

* SD card

```bash
qemu-system-arm -M versatilepb -sd sdcard.img
# Emulates SD card
```

### Debugging

* Serial console

```bash
qemu-system-arm -M versatilepb -serial stdio
# Access serial console directly from terminal
```

* GDB debugging

```bash
qemu-system-arm -M versatilepb -S -gdb tcp::1234
# Waits for GDB connection before starting CPU
```

* Monitor interface

```bash
qemu-system-arm -M versatilepb -monitor stdio
# QEMU monitor for runtime commands
```

### Snapshot & State Management

* Save VM state

```bash
qemu-system-arm -M versatilepb -loadvm snap1
# Loads previously saved snapshot
```

* Create snapshot

```bash
qemu-system-arm -M versatilepb -snapshot -hda rootfs.img
# Runs VM in snapshot mode; changes not saved to disk
```

---

## Notes & Best Practices

* Use `-nographic` with `-serial stdio` for headless servers.
* Always specify `-M` and `-cpu` to match target hardware.
* Use snapshots (`-snapshot`) for safe testing without modifying disk images.
* Configure networking according to host environment (user-mode vs TAP).
* Use `-S` with `-gdb` for kernel or application debugging.
* Monitor interface (`-monitor`) allows runtime inspection and device control.
* Combine `-m` and `-smp` to match target hardware resources.

---

## Sources & Verification

Derived from `qemu-system-arm --help`, `man qemu-system-arm`, and official QEMU documentation on Ubuntu 22.04.
