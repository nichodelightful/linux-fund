# 07. Storage、Filesystem、Inode 與 I/O

預估時間：4 小時

## 學習目標

- 理解 block device、partition、filesystem、mount point 的差異。
- 使用 `lsblk`、`blkid`、`findmnt`、`df`、`du`。
- 解釋 inode、link count、deleted-open file。
- 看懂基本 IOPS、throughput、latency、queue。
- 知道 mount、`fstab`、fsck、LVM 操作的風險邊界。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch07"
```

## 1. Storage stack

簡化路徑：

```text
Application
  -> system call / page cache
  -> VFS
  -> filesystem (ext4/xfs/...)
  -> block layer / device mapper / LVM
  -> driver
  -> virtual/physical disk, SAN, cloud volume
```

Network filesystem 的路徑還會經過 network stack 與 remote server。Application 看到「寫檔慢」，不等於本機 disk hardware 一定有問題。

## 2. Device、Partition、Filesystem、Mount

- Block device：可隨機讀寫固定大小 block 的 device abstraction，例如 `/dev/sda`、`/dev/nvme0n1`。
- Partition：device 的一段範圍，例如 `/dev/sda1`。
- Filesystem：在 block device 或 logical volume 上管理 file/directory/metadata 的格式。
- Mount：將 filesystem 接到 Linux directory tree 的 mount point。
- LVM：在 physical volume 上建立 volume group/logical volume，提供彈性配置。

```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,FSVER,LABEL,UUID,MOUNTPOINTS
findmnt
findmnt /
sudo blkid
```

`lsblk` 呈現 block device topology；`findmnt` 呈現 mount；`blkid` 識別 filesystem signature/UUID。不要把三者混為一談。

## 3. `df` 與 `du`

```bash
df -hT
df -h /
du -sh "$COURSE_HOME"
du -xhd1 "$COURSE_HOME"
```

- `df` 從 filesystem 角度看 block 使用量。
- `du` 走訪可見 directory entries，累計 file allocated blocks。
- `du -x` 不跨 filesystem，避免掃到其他 mount。

`df` 和 `du` 不一致的原因：

- Deleted but still open file。
- Sparse file 與 apparent size 差異。
- Reserved blocks、filesystem metadata。
- Snapshot、reflink、compression/deduplication。
- `du` 權限不足或跨 mount 規則。
- Mount 遮住底下原有檔案。

## 4. Inode

Inode 保存 file metadata 與 data block reference；directory entry 將 name 指向 inode。

```bash
df -i
stat FILE
ls -li FILE
```

大量小檔可先耗盡 inode，即使 data blocks 還很多，仍無法建立新檔。症狀可能是 `No space left on device`。

Inode number 只在同一 filesystem 內有意義。跨 filesystem copy 會產生新 inode；rename 若跨 filesystem，通常成為 copy + unlink 類行為，不再是單純更名。

## 5. Sparse File

Sparse file 的 logical/apparent size 可大於實際 allocated blocks：

```bash
mkdir -p "$COURSE_HOME/ch07"
truncate -s 1G "$COURSE_HOME/ch07/sparse.img"
ls -lh "$COURSE_HOME/ch07/sparse.img"
du -h "$COURSE_HOME/ch07/sparse.img"
du --apparent-size -h "$COURSE_HOME/ch07/sparse.img"
```

不要把 sparse file 複製到不保留 hole 的目標而未評估空間。不同工具、filesystem、network protocol 對 sparse 支援不同。

## 6. Deleted but Open File

Unix unlink 移除 directory entry；只要 process 還持有 open FD，inode/data 仍存在，`df` 空間不會立即釋放，但 `du` 已找不到 pathname。

受控 Lab，只建立 1 MiB：

```bash
python3 -c '
import os, time
path = os.environ["COURSE_HOME"] + "/ch07/held-open.bin"
f = open(path, "wb")
f.write(b"x" * 1024 * 1024)
f.flush()
os.unlink(path)
time.sleep(180)
' &
HOLDER_PID=$!
```

觀察：

```bash
lsof +L1
ls -l "/proc/$HOLDER_PID/fd"
```

正常終止後空間才釋放：

```bash
kill -TERM "$HOLDER_PID"
```

Production 遇到大型 deleted-open log，不一定要直接 restart。可評估讓 service 正常 reopen log、graceful reload、輪替修復；直接 truncate `/proc/PID/fd/N` 有資料與 application 行為風險。

## 7. Mount 與 option

```bash
findmnt -no SOURCE,TARGET,FSTYPE,OPTIONS /
cat /proc/mounts | less
```

常見 options：

- `ro`/`rw`：read-only/read-write。
- `noexec`：不允許直接執行該 filesystem 上的 binary；不代表檔案完全不能被 interpreter 讀取。
- `nosuid`：忽略 setuid/setgid effect。
- `nodev`：不解釋 device special file。
- `relatime`/`noatime`：access time 更新策略。

Mount option 是 defense-in-depth，不應被誤認為完整 sandbox。

## 8. `/etc/fstab`

`/etc/fstab` 描述預期 mount：

```text
UUID=... /data ext4 defaults,nofail 0 2
```

六欄通常是：source、target、filesystem type、options、dump、fsck order。

修改前：

```bash
findmnt --verify
sudo mount -a
```

`mount -a` 仍會真的嘗試 mount，應在維護情境、確認 target 與 dependency 後執行。錯誤 `fstab` 可能讓 boot 進 emergency mode；remote filesystem 還需 network dependency 與 timeout 設計。

## 9. Filesystem 建立與修復風險

以下 command 具破壞性，本課程只解釋，不對現有 device 執行：

```bash
mkfs.ext4 /dev/TEST_DEVICE
fsck /dev/TEST_DEVICE
wipefs /dev/TEST_DEVICE
```

- `mkfs` 建立 filesystem，會破壞原有資料結構。
- `wipefs` 可移除 signature，可能讓資料難以辨識。
- 多數 filesystem 不應在 mounted read-write 狀態執行 offline fsck。
- XFS 常用 `xfs_repair` 而不是傳統 `fsck` 修復流程。

執行前必須核對 device path、serial、size、mount、backup、snapshot 與 maintenance plan。Device name 在 reboot 後可能改變，持久 mount 常使用 UUID/LABEL。

## 10. I/O 的四個觀念

- IOPS：每秒 I/O operation 數。
- Throughput：每秒資料量，例如 MiB/s。
- Latency：單次 operation 延遲。
- Queue depth：等待/進行中的 I/O 數量。

小型 random I/O 常受 IOPS/latency 限制；大型 sequential I/O 常受 throughput 限制。Cloud volume 還可能有 burst credit、provisioned IOPS、instance bandwidth 上限。

## 11. `iostat`

```bash
iostat -xz 1 5
pidstat -d 1 5
```

常見欄位會依 sysstat 版本不同：

- `r/s`、`w/s`：read/write IOPS。
- `rkB/s`、`wkB/s`：throughput。
- `await`：平均 request latency，可能拆 read/write。
- `aqu-sz`：平均 queue size。
- `%util`：device busy time；對 modern parallel device/virtual storage 不能單獨當飽和結論。

第一份 report 常是自 boot 平均，使用 interval 觀察事故時段。還要對照 application latency、filesystem、device mapper、remote/cloud metrics。

## 12. 常見問題

### Filesystem 100%

1. `df -hT` 確認哪個 filesystem，不是只看 `/`。
2. `df -i` 確認 inode。
3. `du -x` 找 visible usage，限制深度與同 filesystem。
4. `lsof +L1` 找 deleted-open file。
5. 查 growth rate、log rotation、temporary file、snapshot。
6. 緩解前考慮刪除資料的業務與 audit requirement。

### Read-only filesystem

可能是原本 mount option、cloud snapshot、container image，也可能 filesystem 遇錯誤後 remount ro。先查：

```bash
findmnt -T PATH
journalctl -k --since '30 minutes ago'
```

不要直接 remount rw 掩蓋 storage/filesystem error。

### Disk latency 高

確認 workload、I/O pattern、device layer、queue、latency、error、cloud limit、backup/snapshot、noisy neighbor。高 `%util` 單一欄不夠。

## Lab

1. 畫出 root filesystem 從 mount point 到 block device 的 topology。
2. 比較 `$COURSE_HOME` 的 `df` 與 `du`。
3. 建立 sparse 1 GiB file，比較 apparent 與 allocated size，完成後刪除。
4. 執行 1 MiB deleted-open file Lab，用 `lsof` 找出 PID/FD。
5. 查看 root mount options，解釋至少三項。
6. 使用 `iostat -xz 1 5` 記錄 idle baseline；沒有工具則記錄需安裝 `sysstat`。
7. 寫一份「`/var` 95%」runbook，不實際刪除任何 system data。

## 自我測驗

1. Block device、filesystem、mount point 有何不同？
2. `lsblk` 與 `findmnt` 各看什麼？
3. `df` 與 `du` 為何可能不一致？
4. Block 未滿仍出現 no space，還要檢查什麼？
5. Hard link count 與空間釋放有何關係？
6. Sparse file 的 `ls -l` size 和 `du` 為何不同？
7. Deleted-open file 為何 `du` 看不到但 `df` 尚未釋放？
8. `noexec` 是否表示檔案內容完全不能被讀取？
9. 為何 `fstab` 錯誤可能影響 boot？
10. 為何不能對 mounted filesystem 隨意 `fsck`？
11. IOPS、throughput、latency 分別描述什麼？
12. `%util=100` 能單獨證明所有 storage 都飽和嗎？

## 詳解

<details>
<summary>展開答案</summary>

1. Block device 是 I/O device abstraction；filesystem 是管理 file/metadata 的格式；mount point 是把 filesystem 接入 directory tree 的位置。
2. `lsblk` 看 block device topology/type/size；`findmnt` 看目前 mount source、target、type、options 與 tree。
3. Deleted-open file、sparse/reserved blocks、metadata、snapshot/reflink、mount 遮蔽、權限或跨 filesystem 等都可能造成差異。
4. Inode，可用 `df -i`。也可檢查 quota、reserved space 與 read-only 狀態。
5. Unlink 使 link count 減少；最後一個 directory link 消失且無 process open reference 時，inode/data 才可釋放。
6. `ls` 顯示 logical size；`du` 預設顯示 allocated blocks。Sparse hole 不實際占相同數量 block。
7. Pathname 已 unlink，directory traversal 找不到；process FD 仍引用 inode，所以 filesystem 不能回收 blocks。
8. 不是。它主要禁止直接 exec，interpreter 仍可能讀 script，其他 process 也可依 read permission 讀取。
9. Systemd/mount 在 boot 依 fstab 建立 mount unit；必要 filesystem 失敗可能阻斷 dependency 並進 emergency mode。
10. Online read-write metadata 持續變動，offline repair 工具可能看到不一致狀態並造成損壞；要依 filesystem 官方流程。
11. IOPS 是 operation rate、throughput 是資料速率、latency 是單次等待時間。三者受 I/O size/pattern 影響。
12. 不能。Modern NVMe、RAID、virtual/cloud device 可有 parallelism，欄位語意與工具版本也不同；需搭配 await、queue、throughput、limits 與 app latency。

</details>

## 通過標準

- 能畫出 device 到 mount point 的層次。
- 能系統化排查 block、inode、deleted-open file。
- 能說明 IOPS、throughput、latency、queue。
- 知道 mkfs/fsck/fstab/mount 是高風險操作，會先驗證與備份。
