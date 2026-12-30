# 01. Linux 架構、Kernel、開機與目錄結構

預估時間：3 小時

## 學習目標

- 區分 Linux kernel、distribution、shell 與 application。
- 說明 process 如何透過 system call 使用 kernel 資源。
- 說明 UEFI/BIOS 到 systemd service 的開機流程。
- 理解 `/proc`、`/sys`、`/dev` 與常見 filesystem hierarchy。
- 能對「主機開不了」先判斷故障階段。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME"/{logs,notes}
```

## 1. Linux 不只是一個東西

嚴格來說，Linux 是 kernel。平常所稱的 Ubuntu、Debian、RHEL 是 distribution，通常組合了：

- Linux kernel
- GNU 與其他 userspace tools
- C library
- Package manager 與 repository
- Init/service manager，例如 systemd
- Installer、預設設定與維護政策

```bash
uname -r
cat /etc/os-release
bash --version
```

`uname -r` 顯示 kernel release，`/etc/os-release` 顯示 distribution 資訊。Ubuntu 版本和 kernel 版本不是同一件事。

## 2. 從硬體到 application

簡化分層：

```text
Application / CLI tools
Shell / Runtime / Libraries
System calls
Linux kernel
CPU / Memory / Disk / NIC / Devices
```

Kernel 的主要責任：

- Process scheduling
- Virtual memory
- Filesystem 與 page cache
- Device driver
- Network stack
- IPC
- Security 與權限 enforcement

Application 一般不直接控制硬體，而是經由 system call 請 kernel 工作，例如 `open()`、`read()`、`write()`、`fork()`、`execve()`、`socket()`。

```bash
strace -o "$COURSE_HOME/logs/true.strace" /usr/bin/true
less "$COURSE_HOME/logs/true.strace"
```

若沒有 `strace` 可先略過。重點是即使 `/usr/bin/true` 幾乎不做事，啟動與結束仍涉及 loader、memory mapping 與 system call。

## 3. User mode 與 kernel mode

CPU 會區分不同 privilege level。Application 通常執行在 user mode，kernel 執行在高權限模式。

- User mode process 不能任意讀寫 kernel memory 或直接操作 device。
- System call 是受控地進入 kernel 的介面。
- Process crash 通常不應直接讓整個 kernel crash。
- Kernel bug 或 driver 問題影響範圍可能是整台主機。

Container 雖然看起來像獨立系統，仍與 host 共用同一個 kernel，這也是 container 和 VM 的關鍵差異之一。

## 4. Kernel 與 module

部分功能編入 kernel，部分可以 module 動態載入：

```bash
lsmod
modinfo overlay
```

不要在不熟悉的主機隨意執行 `modprobe -r`。移除正在使用的 network、storage module 可能中斷服務甚至造成資料風險。

Kernel runtime parameter 可透過 sysctl 介面檢視：

```bash
sysctl kernel.hostname
sysctl vm.swappiness
sysctl net.ipv4.ip_forward
```

`sysctl -w` 會修改 runtime 值，`/etc/sysctl.conf` 或 `/etc/sysctl.d/*.conf` 常用於持久化。此章只讀取，不修改。

## 5. Linux 開機流程

典型流程：

```text
Power on
  -> Firmware (UEFI/BIOS)
  -> Bootloader (常見 GRUB)
  -> Kernel + initramfs
  -> 掛載真正 root filesystem
  -> PID 1 (通常 systemd)
  -> targets、mounts、sockets、services
  -> login / application ready
```

### 5.1 Firmware

Firmware 初始化硬體並選擇 boot device。UEFI 常從 EFI System Partition 載入 boot entry。

若連 firmware 畫面都沒有，問題通常比 Linux filesystem 更前面，例如 power、hardware、console 或 firmware。

### 5.2 Bootloader

Bootloader 選擇 kernel、initramfs 與 kernel command line：

```bash
cat /proc/cmdline
```

常見失敗：boot entry 錯誤、bootloader 損壞、選錯 root device、更新中斷。

### 5.3 Kernel 與 initramfs

Kernel 初始化 CPU、memory、driver。initramfs 是早期 userspace，提供掛載真正 root filesystem 前需要的 driver 與工具，例如 RAID、LVM、disk encryption。

常見失敗：找不到 root filesystem、必要 storage driver 缺失、filesystem 損壞。

### 5.4 PID 1 與 systemd

```bash
ps -p 1 -o pid,comm,args
systemctl get-default
systemctl --failed
```

PID 1 有特殊責任，包括啟動 userspace service 與回收 orphan process。大部分 Ubuntu 主機的 PID 1 是 systemd；container 中則可能不同。

## 6. Boot 與 kernel log

```bash
journalctl -b --no-pager
journalctl -b -p warning..alert --no-pager
journalctl -b -1 --no-pager
dmesg -T
```

- `journalctl -b`：本次 boot。
- `-b -1`：前一次 boot，前提是 journal 有持久保存。
- `dmesg`：kernel ring buffer，讀取權限可能受限。
- `-T` 的人類時間轉換可能不完全精準，嚴格時間關聯可保留原始 timestamp。

看到紅字或 warning 不代表它就是事故 root cause。必須和故障時間、device、service 與症狀建立關聯。

## 7. Filesystem hierarchy

| 路徑 | 主要用途 | 常見例子 |
|---|---|---|
| `/` | 整棵 filesystem tree 起點 | 其他目錄都掛在其下 |
| `/boot` | Kernel、initramfs、bootloader 資料 | `/boot/vmlinuz-*` |
| `/etc` | Host-specific system configuration | `/etc/ssh/sshd_config` |
| `/home` | 一般 user home | `/home/ubuntu` |
| `/root` | root 的 home | 不等於 `/` |
| `/usr` | 大多數 userspace program、library、read-only data | `/usr/bin/curl` |
| `/var` | 會變動的資料 | log、cache、spool、database data |
| `/tmp` | 暫存資料 | 可能在 reboot/排程時清除 |
| `/run` | 本次 boot 的 runtime state | PID、socket、lock |
| `/dev` | Device node | `/dev/null`、`/dev/sda` |
| `/proc` | Process 與 kernel 資訊的虛擬 filesystem | `/proc/cpuinfo` |
| `/sys` | Device/kernel object 的虛擬 filesystem | `/sys/class/net` |
| `/opt` | 額外 application package | vendor software |
| `/srv` | Service 提供的資料，使用方式依組織 | web/ftp data |
| `/mnt`、`/media` | 暫時或 removable filesystem mount point | external disk |

`/bin`、`/sbin`、`/lib` 在現代 Ubuntu 可能是指向 `/usr` 下路徑的 symlink，這是 usr merge 的結果。

```bash
ls -ld /bin /sbin /lib
readlink -f /bin
```

## 8. `/proc`、`/sys`、`/dev`

### `/proc`

`/proc` 多數內容不是 disk 上的普通檔案，而是 kernel 動態提供：

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/loadavg
cat /proc/uptime
cat /proc/$$/status
```

`$$` 是目前 shell PID。`/proc/PID` 可觀察特定 process 的 status、fd、maps、limits 等。

### `/sys`

```bash
ls /sys/class/net
cat /sys/class/net/lo/operstate
```

`/sys` 呈現 device、driver 與 kernel object。部分檔案可寫入並立即改變設備行為，不要因為看起來像文字檔就任意寫入。

### `/dev`

```bash
ls -l /dev/null /dev/zero /dev/random /dev/urandom
```

- `/dev/null`：丟棄寫入資料，讀取立即 EOF。
- `/dev/zero`：讀取時持續提供 zero bytes。
- `/dev/random`、`/dev/urandom`：randomness interface；現代 Linux 行為要以該 kernel 文件為準。

Device node 不是 device 資料本身，它是 userspace 與 kernel driver 互動的介面。

## 9. Mount：把 filesystem 接到 tree

Linux 沒有以磁碟機代號呈現每個 filesystem。Filesystem 會掛載到單一 directory tree 的 mount point。

```bash
findmnt
findmnt /
df -hT
mount | less
```

同一 directory 被新 filesystem mount 覆蓋時，原本內容不是被刪除，而是暫時被 mount 遮住。Unmount 後才再次看得到。

## 10. 常見開機問題的分段判斷

| 症狀 | 優先懷疑階段 | 先收集什麼 |
|---|---|---|
| 沒電源或 console 畫面 | Hardware/firmware | 電源、BMC、console、hardware event |
| 顯示 no boot device | Firmware/bootloader/storage | boot order、disk 是否出現、EFI entry |
| GRUB 出現但 kernel 無法載入 | Bootloader/kernel files | GRUB entry、`/boot` 空間、kernel/initramfs |
| Kernel panic 找不到 root | initramfs/storage/filesystem | kernel cmdline、UUID、driver、LVM/RAID |
| 進 emergency mode | mount/fsck/systemd dependency | journal、failed unit、`/etc/fstab` |
| 可登入但 application 未啟動 | userspace service | `systemctl --failed`、service journal、port |

## Lab

1. 將 OS version、kernel version、PID 1、default systemd target 寫入筆記。
2. 畫出這台主機從 firmware 到 application ready 的流程。
3. 比較 `/proc/meminfo` 與一般檔案的 `stat`、size 與內容特性。
4. 找出目前 shell 的 `/proc/PID/status` 與 open file descriptors。
5. 使用 `findmnt` 找出 `/` 的 source、filesystem type 與 mount options。
6. 從本次 boot journal 找一條 storage、一條 network 訊息，解釋它們只是證據而非 root cause。

提示：

```bash
printf 'shell_pid=%s\n' "$$"
ls -l "/proc/$$/fd"
findmnt -no SOURCE,FSTYPE,OPTIONS /
journalctl -b -k --no-pager
```

## 自我測驗

1. Ubuntu 24.04 和 Linux kernel 版本為什麼不是同一件事？
2. Application 為何不能直接任意讀寫硬體？
3. VM 與 container 在 kernel 使用方式上有何關鍵差異？
4. initramfs 在開機時解決什麼問題？
5. PID 1 在一般 Ubuntu 主機通常是誰？
6. `/proc/cpuinfo` 是儲存在 disk 的普通文字檔嗎？
7. `/root` 和 `/` 有什麼不同？
8. `journalctl -b -1` 為什麼可能沒有資料？
9. `df -hT` 和 `findmnt` 各偏向回答什麼？
10. 主機進入 emergency mode 時，為何不應先假設 kernel 壞了？

## 詳解

<details>
<summary>展開答案</summary>

1. Ubuntu 版本描述 distribution 的 release 與套件集合；kernel 只是其中一個 component，而且同一 Ubuntu release 可因更新、HWE 或 cloud image 使用不同 kernel。
2. CPU privilege 與 kernel protection 將 application 放在 user mode。Application 透過 system call 由 kernel 驗證參數與權限，再由 driver 操作硬體，避免單一 process 任意破壞全系統。
3. VM 通常有自己的 guest kernel，由 hypervisor 提供虛擬硬體；container 透過 namespace/cgroup 隔離，但共用 host kernel。
4. 真正 root filesystem 可能位於需要額外 driver、LVM、RAID 或解密後才能存取的設備。initramfs 提供早期 userspace，先準備這些依賴再切換到真正 root。
5. 多數現代 Ubuntu 是 systemd，可用 `ps -p 1` 驗證；container 或特殊系統可能不同。
6. 通常不是。它是 procfs 中由 kernel 動態產生的介面，讀取時呈現資訊。
7. `/` 是整棵 directory tree 的 root；`/root` 是 root user 的 home directory。
8. Journal 可能使用 volatile storage、前次紀錄已 rotated、沒有權限，或環境根本沒有前一次完整 boot。
9. `df` 著重已掛載 filesystem 的 block 使用量與 type；`findmnt` 著重 mount tree、source、target 與 options。
10. Emergency mode 是 systemd/userspace 的結果，常見原因包括 `/etc/fstab` 錯誤、mount timeout、filesystem check 或 dependency 失敗。Kernel 已可能成功啟動，因此要先定位 boot 階段。

</details>

## 通過標準

- 能不看文件畫出 boot flow。
- 能清楚區分 kernel、distribution、shell、application。
- 能說明 `/proc`、`/sys`、`/dev` 不是一般靜態資料目錄。
- 面對 boot failure 能先定位階段，而不是直接重灌。
