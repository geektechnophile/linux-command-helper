# **Embedded Linux Command Cheat Sheet (0→100 Mastery)**

---

## **1️⃣ File System & Navigation**

| Command                | Purpose                     | Example                       |
| ---------------------- | --------------------------- | ----------------------------- |
| `pwd`                  | Show current directory      | `pwd`                         |
| `ls`                   | List files/folders          | `ls -alh`                     |
| `cd`                   | Change directory            | `cd /home/user`               |
| `pushd` / `popd`       | Stack-based dir navigation  | `pushd /tmp`                  |
| `tree`                 | Directory tree              | `tree -L 2`                   |
| `file`                 | File type                   | `file hello.bin`              |
| `stat`                 | File info                   | `stat firmware.img`           |
| `basename` / `dirname` | Extract file/directory name | `basename /home/a/b.txt`      |
| `realpath`             | Absolute path               | `realpath ./file`             |
| `lsattr` / `chattr`    | File attributes             | `lsattr file; chattr +i file` |
| `find`                 | Locate files                | `find / -name "*.ko"`         |
| `locate`               | Fast file search            | `locate gcc`                  |
| `updatedb`             | Update locate db            | `sudo updatedb`               |

---

## **2️⃣ File Operations**

| Command         | Purpose            | Example                   |
| --------------- | ------------------ | ------------------------- |
| `cp`            | Copy files/folders | `cp src dest`             |
| `mv`            | Move/rename        | `mv old new`              |
| `rm`            | Remove files       | `rm -rf /tmp/test`        |
| `mkdir`         | Make directory     | `mkdir -p /tmp/test`      |
| `rmdir`         | Remove empty dir   | `rmdir olddir`            |
| `touch`         | Create empty file  | `touch file.txt`          |
| `cat` / `tac`   | Read file          | `cat file.txt`            |
| `less` / `more` | Paginate           | `less file.log`           |
| `head` / `tail` | Start/end lines    | `tail -f /var/log/syslog` |

---

## **3️⃣ Permissions & Ownership**

| Command               | Purpose             | Example                                  |
| --------------------- | ------------------- | ---------------------------------------- |
| `chmod`               | Change permissions  | `chmod 755 file`                         |
| `chown`               | Change owner        | `chown root:root file`                   |
| `chgrp`               | Change group        | `chgrp developers file`                  |
| `umask`               | Default permissions | `umask 022`                              |
| `getfacl` / `setfacl` | ACL management      | `getfacl file; setfacl -m u:user:r file` |

---

## **4️⃣ Process & Jobs**

| Command                      | Purpose                 | Example             |       |
| ---------------------------- | ----------------------- | ------------------- | ----- |
| `ps`                         | Process list            | `ps aux`            |       |
| `top` / `htop`               | Live processes          | `top`               |       |
| `jobs` / `fg` / `bg`         | Job control             | `bg %1`             |       |
| `kill` / `killall` / `pkill` | Kill process            | `kill -9 1234`      |       |
| `nice` / `renice`            | Priority control        | `nice -n 10 ./prog` |       |
| `uptime`                     | System load             | `uptime`            |       |
| `dmesg`                      | Kernel messages         | `dmesg              | tail` |
| `strace` / `ltrace`          | Trace syscalls/libcalls | `strace ./prog`     |       |

---

## **5️⃣ Text Processing**

| Command           | Purpose               | Example                     |             |
| ----------------- | --------------------- | --------------------------- | ----------- |
| `grep`            | Search text           | `grep "ERROR" log.txt`      |             |
| `egrep` / `fgrep` | Extended/fixed search | `egrep 'err                 | fail' file` |
| `awk`             | Column parsing        | `awk '{print $1}' file`     |             |
| `sed`             | Stream edit           | `sed 's/foo/bar/g' file`    |             |
| `cut`             | Extract fields        | `cut -d':' -f1 /etc/passwd` |             |
| `sort`            | Sort lines            | `sort file.txt`             |             |
| `uniq`            | Unique lines          | `uniq file.txt`             |             |
| `tr`              | Translate             | `tr 'a-z' 'A-Z'`            |             |
| `wc`              | Count words/lines     | `wc -l file.txt`            |             |
| `xargs`           | Argument builder      | `find . -name "*.ko"        | xargs rm`   |
| `strings`         | Printable chars       | `strings firmware.bin`      |             |
| `hexdump` / `xxd` | Hex view              | `xxd firmware.bin`          |             |
| `diff` / `cmp`    | File differences      | `diff old new`              |             |
| `patch`           | Apply diff            | `patch < fix.patch`         |             |

---

## **6️⃣ Networking**

| Command                     | Purpose          | Example                   |
| --------------------------- | ---------------- | ------------------------- |
| `ping`                      | Connectivity     | `ping 8.8.8.8`            |
| `traceroute`                | Path trace       | `traceroute google.com`   |
| `netstat` / `ss`            | Socket info      | `ss -tuln`                |
| `ip`                        | IP config        | `ip addr show`            |
| `ifconfig`                  | Legacy IP config | `ifconfig eth0`           |
| `route`                     | Routing table    | `route -n`                |
| `arp`                       | ARP table        | `arp -a`                  |
| `ethtool`                   | NIC info         | `ethtool eth0`            |
| `tcpdump`                   | Capture packets  | `tcpdump -i eth0`         |
| `nmap`                      | Port scanning    | `nmap 192.168.1.0/24`     |
| `curl` / `wget`             | HTTP/FTP         | `curl -O file`            |
| `scp` / `rsync`             | Remote copy      | `scp file user@host:/tmp` |
| `dig` / `nslookup` / `host` | DNS queries      | `dig google.com`          |

---

## **7️⃣ Disk & Storage**

| Command            | Purpose     | Example                          |
| ------------------ | ----------- | -------------------------------- |
| `df`               | Disk usage  | `df -h`                          |
| `du`               | Dir size    | `du -sh /home`                   |
| `lsblk` / `blkid`  | Disk info   | `lsblk -f`                       |
| `fdisk` / `parted` | Partition   | `sudo fdisk /dev/sda`            |
| `mkfs`             | Format FS   | `mkfs.ext4 /dev/sdb1`            |
| `fsck`             | Check FS    | `fsck /dev/sdb1`                 |
| `mount` / `umount` | Mount FS    | `mount /dev/sdb1 /mnt`           |
| `losetup`          | Loop device | `losetup /dev/loop0 file.img`    |
| `dd`               | Copy raw    | `dd if=fw.bin of=/dev/sdb bs=1M` |
| `smartctl`         | Disk health | `smartctl -a /dev/sda`           |

---

## **8️⃣ Kernel & Modules**

| Command                           | Purpose             | Example                                   |       |
| --------------------------------- | ------------------- | ----------------------------------------- | ----- |
| `uname`                           | Kernel info         | `uname -a`                                |       |
| `modprobe` / `insmod` / `rmmod`   | Load/unload modules | `modprobe my_driver`                      |       |
| `lsmod`                           | List modules        | `lsmod`                                   |       |
| `depmod`                          | Module deps         | `depmod -a`                               |       |
| `sysctl`                          | Kernel params       | `sysctl -w net.ipv4.ip_forward=1`         |       |
| `cat /proc/*`                     | Kernel info         | `cat /proc/cpuinfo`                       |       |
| `cat /sys/*`                      | Device info         | `cat /sys/class/gpio/gpio0/value`         |       |
| `dmesg`                           | Kernel logs         | `dmesg                                    | tail` |
| `perf`                            | Profiling           | `perf top`                                |       |
| `ftrace` / `trace-cmd`            | Kernel tracing      | `trace-cmd record -p function`            |       |
| `make`                            | Kernel build        | `make -C /usr/src/linux M=$(pwd) modules` |       |
| `gcc`, `objdump`, `nm`, `readelf` | Compile/analyze     | `gcc -Wall -o test test.c`                |       |

---

## **9️⃣ Build & Development**

| Command                   | Purpose         | Example                      |
| ------------------------- | --------------- | ---------------------------- |
| `git`                     | Version control | `git clone repo`             |
| `cmake` / `make`          | Build system    | `cmake . && make -j8`        |
| `clang-tidy` / `cppcheck` | Static analysis | `cppcheck src/`              |
| `gdb`                     | Debug           | `gdb ./prog`                 |
| `valgrind`                | Memory check    | `valgrind ./prog`            |
| `nm`, `size`, `ldd`       | ELF analysis    | `nm my_driver.ko`            |
| `addr2line`               | Debug addr      | `addr2line -e prog 0x401234` |

---

## **🔟 Serial & Embedded Hardware**

| Command                           | Purpose              | Example                         |
| --------------------------------- | -------------------- | ------------------------------- |
| `minicom` / `screen` / `picocom`  | Serial console       | `screen /dev/ttyUSB0 115200`    |
| `i2cdetect` / `i2cget` / `i2cset` | I2C                  | `i2cdetect -y 1`                |
| `spidev_test`                     | SPI                  | `spidev_test -D /dev/spidev0.0` |
| `gpio` / `devmem2`                | GPIO / Memory access | `gpio -g read 17`               |
| `lsusb` / `lspci`                 | Bus devices          | `lsusb`                         |
| `udevadm`                         | Device events        | `udevadm monitor`               |
| `openocd` / `jlink` / `st-flash`  | Debug flash          | `openocd -f interface.cfg`      |

---

## **11️⃣ System Monitoring & Maintenance**

| Command                     | Purpose        | Example                |
| --------------------------- | -------------- | ---------------------- |
| `uptime`                    | Load           | `uptime`               |
| `vmstat` / `iostat` / `sar` | Performance    | `vmstat 1`             |
| `free`                      | Memory         | `free -h`              |
| `lsof`                      | Open files     | `lsof -p 1234`         |
| `fuser`                     | Files/process  | `fuser -v /dev/sdb1`   |
| `cron` / `crontab`          | Scheduling     | `crontab -e`           |
| `systemctl` / `journalctl`  | Services/logs  | `systemctl status ssh` |
| `watch`                     | Repeat command | `watch -n 2 df -h`     |

---

## **12️⃣ Compression & Archiving**

| Command             | Purpose  | Example                          |                          |
| ------------------- | -------- | -------------------------------- | ------------------------ |
| `tar`               | Archive  | `tar -cvf fw.tar src/`           |                          |
| `gzip` / `gunzip`   | Compress | `gzip file`                      |                          |
| `bzip2` / `bunzip2` | Compress | `bzip2 file`                     |                          |
| `xz` / `unxz`       | Compress | `xz file`                        |                          |
| `zip` / `unzip`     | Zip      | `zip file.zip file.txt`          |                          |
| `cpio`              | Archive  | `find .                          | cpio -ov > archive.cpio` |
| `dd`                | Raw copy | `dd if=fw.bin of=/dev/sdb bs=1M` |                          |

---

## **13️⃣ Containers & Virtualization**

| Command                    | Purpose       | Example                          |
| -------------------------- | ------------- | -------------------------------- |
| `docker`                   | Containers    | `docker build -t fw .`           |
| `docker run`               | Run container | `docker run -it fw bash`         |
| `docker exec`              | Exec command  | `docker exec -it container bash` |
| `docker logs`              | Logs          | `docker logs container`          |
| `qemu-system-*`            | Emulation     | `qemu-system-arm -kernel zImage` |
| `virt-manager` / `vagrant` | VM management | `virt-manager`                   |

---

## **14️⃣ Utilities & Misc**

| Command                       | Purpose   | Example                      |
| ----------------------------- | --------- | ---------------------------- |
| `echo` / `printf`             | Print     | `echo "hello"`               |
| `date` / `cal`                | Time      | `date +%F`                   |
| `alias` / `unalias`           | Shortcuts | `alias ll='ls -al'`          |
| `export` / `env` / `printenv` | Env vars  | `export PATH=$PATH:/opt/bin` |
| `bc` / `expr` / `seq`         | Math      | `expr 5 + 3`                 |
| `md5sum` / `sha256sum`        | Checksum  | `md5sum file.bin`            |
| `rsync`                       | Transfer  | `rsync -av src dst`          |

---