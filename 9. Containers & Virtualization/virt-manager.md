# VIRT-MANAGER — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **virt-manager** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `virt-manager` — Description

Virt-Manager (Virtual Machine Manager) is a desktop user interface for managing virtual machines through libvirt. It supports KVM, QEMU, Xen, and LXC containers. It allows creation, configuration, and monitoring of virtual machines and networks.

---

## 2) Global Flags Examples & Explanation

* `-c`, `--connect` : Connect to remote or local hypervisor

```bash
virt-manager -c qemu:///system
# Connects to local system QEMU/KVM hypervisor
```

* `--no-fork` : Run in foreground (useful for debugging)

```bash
virt-manager --no-fork
# Prevents virt-manager from detaching to background
```

* `-v`, `--version` : Show version info

```bash
virt-manager --version
# Displays virt-manager version
```

* `-h`, `--help` : Show help

```bash
virt-manager --help
# Lists global flags and options
```

* `--debug` : Enable debug logging

```bash
virt-manager --debug
# Provides detailed debug information
```

---

## 3) Subcommands Examples & Explanation

### Virtual Machine Management

* `virt-manager` (GUI launch)

```bash
virt-manager
# Opens Virt-Manager GUI to manage VMs
```

* `virt-install`

```bash
virt-install --name vm1 --ram 2048 --disk path=/var/lib/libvirt/images/vm1.qcow2,size=20 --vcpus 2 --os-variant ubuntu22.04 --cdrom /tmp/ubuntu.iso
# Creates and installs a VM from ISO
```

* `virt-clone`

```bash
virt-clone --original vm1 --name vm2 --file /var/lib/libvirt/images/vm2.qcow2
# Clones an existing VM
```

* `virsh start`

```bash
virsh start vm1
# Starts a defined VM
```

* `virsh shutdown`

```bash
virsh shutdown vm1
# Gracefully shuts down a running VM
```

* `virsh destroy`

```bash
virsh destroy vm1
# Forcefully stops a VM
```

* `virsh undefine`

```bash
virsh undefine vm1
# Removes VM definition (disk remains)
```

* `virsh list`

```bash
virsh list --all
# Lists all VMs including stopped
```

* `virsh console`

```bash
virsh console vm1
# Opens text console of VM
```

### Storage & Disk Management

* `virsh vol-create-as`

```bash
virsh vol-create-as default vm1_disk 20G --format qcow2
# Creates a storage volume in default pool
```

* `virsh vol-list`

```bash
virsh vol-list default
# Lists storage volumes in default pool
```

* `virsh vol-delete`

```bash
virsh vol-delete vm1_disk --pool default
# Deletes a storage volume
```

### Network Management

* `virsh net-list`

```bash
virsh net-list --all
# Lists all networks managed by libvirt
```

* `virsh net-start`

```bash
virsh net-start default
# Starts a network
```

* `virsh net-destroy`

```bash
virsh net-destroy default
# Stops a network
```

* `virsh net-define`

```bash
virsh net-define /tmp/network.xml
# Defines a network from XML file
```

* `virsh net-undefine`

```bash
virsh net-undefine default
# Removes network definition
```

### Snapshot & Backup

* `virsh snapshot-create-as`

```bash
virsh snapshot-create-as vm1 snap1 "Snapshot description"
# Creates snapshot of VM
```

* `virsh snapshot-list`

```bash
virsh snapshot-list vm1
# Lists all snapshots of a VM
```

* `virsh snapshot-revert`

```bash
virsh snapshot-revert vm1 snap1
# Reverts VM to snapshot
```

---

## Notes & Best Practices

* Use `--name` for VM identification.
* Allocate RAM, CPU, and disk according to host capacity.
* Always define networks for VMs needing connectivity.
* Use snapshots before risky operations or updates.
* Prefer `virsh shutdown` over `destroy` for safe shutdown.
* Store VM images in dedicated storage pools.
* Combine `virt-install` with `--graphics none` for headless servers.

---

## Sources & Verification

Derived from `virt-manager --help`, `virt-install --help`, `virsh --help`, and official libvirt documentation on Ubuntu 22.04.
