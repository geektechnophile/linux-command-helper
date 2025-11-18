# QEMU-SYSTEM — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **qemu-system-*** commands on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `qemu-system-*` — Description

QEMU is a generic and open-source machine emulator and virtualizer. `qemu-system-*` commands emulate full system architectures (x86, ARM, MIPS, PowerPC, etc.), allowing you to run entire operating systems in a virtual environment.

---

## 2) Global Flags Examples & Explanation

* `-name` : Set the name of the virtual machine

```bash
qemu-system-x86_64 -name testvm
# Names the VM as testvm
```

* `-m` : Set memory size

```bash
qemu-system-x86_64 -m 2048
# Allocates 2048 MB RAM to VM
```

* `-smp` : Set number of CPUs

```bash
qemu-system-x86_64 -smp 4
# Allocates 4 CPU cores to VM
```

* `-cpu` : Specify CPU type

```bash
qemu-system-x86_64 -cpu host
# Uses host CPU model
```

* `-enable-kvm` : Enable hardware virtualization

```bash
qemu-system-x86_64 -enable-kvm
# Uses KVM for faster execution
```

* `-drive` : Attach a disk image

```bash
qemu-system-x86_64 -drive file=ubuntu.qcow2,format=qcow2
# Attaches QCOW2 disk image
```

* `-cdrom` : Attach a CD-ROM ISO image

```bash
qemu-system-x86_64 -cdrom ubuntu.iso
# Boots from ISO image
```

* `-boot` : Set boot order

```bash
qemu-system-x86_64 -boot d
# Boots from CD-ROM first
```

* `-net` / `-nic` : Configure network

```bash
qemu-system-x86_64 -nic user,model=virtio
# Adds a user-mode network interface
```

* `-display` : Set display type

```bash
qemu-system-x86_64 -display sdl
# Uses SDL window for graphical output
```

* `-nographic` : Disable graphical output, use terminal only

```bash
qemu-system-x86_64 -nographic
# VM uses console only
```

* `-monitor` : Access QEMU monitor

```bash
qemu-system-x86_64 -monitor stdio
# Uses terminal as QEMU monitor
```

* `-serial` : Redirect serial port

```bash
qemu-system-x86_64 -serial mon:stdio
# Sends serial output to terminal
```

* `-snapshot` : Enable snapshot mode (changes not saved)

```bash
qemu-system-x86_64 -snapshot -drive file=ubuntu.qcow2
# VM changes are not persistent
```

---

## 3) Subcommands / Options Examples & Explanation

### Disk & Storage

* `-hda`, `-hdb`, `-hdc`, `-hdd` (legacy)

```bash
qemu-system-x86_64 -hda disk.img
# Attaches disk image as first hard disk
```

* `-drive` (modern, versatile)

```bash
qemu-system-x86_64 -drive file=disk.qcow2,format=qcow2,if=virtio
# Attaches QCOW2 image with virtio interface
```

* `-cdrom`

```bash
qemu-system-x86_64 -cdrom ubuntu.iso
# Boot from ISO image
```

### Networking

* `-netdev` & `-device`

```bash
qemu-system-x86_64 -netdev user,id=net0 -device virtio-net-pci,netdev=net0
# Adds user-mode network interface with virtio
```

* `-nic`

```bash
qemu-system-x86_64 -nic user,model=virtio
# Quick network setup
```

### Boot Options

* `-boot order`

```bash
qemu-system-x86_64 -boot order=dc
# Boots first from disk, then CD-ROM
```

* `-kernel` : Boot with custom kernel

```bash
qemu-system-x86_64 -kernel bzImage -append "root=/dev/sda1"
# Boots directly with kernel
```

### Display & Graphics

* `-display`

```bash
qemu-system-x86_64 -display gtk
# Uses GTK window for VM display
```

* `-nographic`

```bash
qemu-system-x86_64 -nographic
# Console-only mode
```

* `-vnc`

```bash
qemu-system-x86_64 -vnc :1
# Enable VNC server on display :1
```

### Snapshot & Persistence

* `-snapshot`

```bash
qemu-system-x86_64 -snapshot -drive file=disk.qcow2
# VM changes are temporary
```

* `-loadvm`

```bash
qemu-system-x86_64 -loadvm snap1
# Loads previously saved VM snapshot
```

* `-savevm`

```bash
(qemu) savevm snap1
# Saves snapshot from QEMU monitor
```

### Monitor & Debug

* `-monitor stdio`

```bash
qemu-system-x86_64 -monitor stdio
# Access monitor in terminal
```

* `-S -s`

```bash
qemu-system-x86_64 -S -s
# Wait for debugger on TCP:1234 before starting
```

* `-d` : Enable logging/debugging

```bash
qemu-system-x86_64 -d cpu_reset,int
# Logs CPU reset and interrupts
```

---

## Notes & Best Practices

* Use `-enable-kvm` whenever host CPU supports it for performance.
* Prefer `-drive` over legacy `-hda/-hdb` options.
* Use `-nic` for simple network setup; `-netdev` + `-device` for advanced.
* Snapshot mode is useful for testing non-persistent VMs.
* Access monitor via `-monitor stdio` or `Ctrl+Alt+2` in GUI mode.
* Redirect serial output to terminal or file for debugging.
* Allocate sufficient memory (`-m`) and CPUs (`-smp`) according to workload.
* For headless servers, use `-nographic` and VNC for remote access.

---

## Sources & Verification

Derived from `qemu-system-x86_64 --help`, `man qemu-system-x86_64`, and QEMU documentation on Ubuntu 22.04.
