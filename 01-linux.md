# 01. Linux 與作業系統

**為什麼重要：** Container、Kubernetes node、CI runner 底下都是 Linux。面試官常用這一區判斷你是「會用工具」還是「懂底層」。

**本章重點中的重點：** load 與 CPU 的差別（L1）、記憶體與 OOM（L2、L3）、磁碟滿了怎麼查（L4）、namespace/cgroup（L9）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [16 Container 底層](./reference/16-container-internals.md)

---

### L1. ⭐⭐⭐ Load average 很高，但 CPU 很閒，為什麼？

<details>
<summary>解答</summary>

**一句話：** Linux 的 load 除了可執行（`R`）的 task，也計入不可中斷睡眠（`D`）的 task，所以卡在 I/O 也會推高 load。

**怎麼查：**

```bash
nproc                                          # load 要和 CPU 數一起看
vmstat 1 5                                     # r = 等 CPU，b = 卡在 I/O
ps -eo pid,stat,wchan:32,cmd | awk '$2 ~ /^D/' # 找 D state 的 process
iostat -xz 1 5                                 # await、aqu-sz、%util
```

- `r` 高、us/sy 高：真的缺 CPU，往下找消耗者。
- `b` 高、CPU idle：查 disk latency、NFS、雲端 volume 的 IOPS/throughput 上限。

**追問：D state 的 process 能 `kill -9` 嗎？** 訊號會 pending，通常要等它離開 kernel wait 才會處理。要修的是底層 I/O 問題。

**常見錯誤：** 說「load 超過 1 就是過載」。64 核主機 load 40 可能完全正常。

延伸：[CPU、Memory、Load](./reference/06-cpu-memory-and-load.md)

</details>

### L2. ⭐⭐⭐ `free` 顯示可用記憶體很少，是 memory leak 嗎？

<details>
<summary>解答</summary>

**一句話：** 不一定。Linux 會拿空閒記憶體做 page cache，這部分多半可回收，要看 `available` 而不是 `free`。

判斷是否真的有壓力：

- `available` 是否持續下降
- `vmstat` 的 `si`/`so` 是否持續有 swap 進出
- `/proc/pressure/memory`（PSI）是否有 stall
- `dmesg -T | grep -i oom` 是否有 OOM 紀錄

判斷是否為 leak：看單一 process 的 RSS 是否在**流量穩定時**仍持續上升且不回落。只看一個時間點無法下結論。

**追問：RSS 和 VSZ 差在哪？** VSZ 是配置的虛擬位址空間，RSS 是實際在 RAM 的部分。RSS 會重複計算 shared library，要精確分攤可看 PSS（`/proc/PID/smaps_rollup`）。

</details>

### L3. ⭐⭐⭐ 主機還有 8 GB 可用，container 為什麼被 OOMKilled？

<details>
<summary>解答</summary>

**一句話：** Container 受自己的 cgroup memory limit 限制，達到上限就會觸發 cgroup OOM，與主機剩多少無關。

**怎麼確認：**

```bash
kubectl describe pod <pod>       # Last State: Terminated, Reason: OOMKilled
kubectl logs <pod> --previous
kubectl top pod <pod> --containers
```

Exit code 137 = 128 + 9，只代表收到 SIGKILL。OOM 是常見原因，但超過 grace period 被強制終止也會是 137，要看 `Reason` 才能確定。

**修法順序：** 先確認是 leak、流量增加，還是 limit 設太低。提高 limit 是緩解手段，JVM 之類的 runtime 還要確認 heap 加上 non-heap 小於 limit。

</details>

### L4. ⭐⭐⭐ `df` 顯示磁碟 100%，但 `du` 加總只有 40%，怎麼回事？

<details>
<summary>解答</summary>

**一句話：** 最常見的是檔案已刪除，但 process 還開著 file descriptor，空間不會釋放。

```bash
sudo lsof +L1        # link count 為 0 但仍被開啟的檔案
df -i                # inode 是否用完
findmnt              # 是否有 mount 遮蔽底下的舊資料
```

**處理：** 讓持有 FD 的服務重新開檔（reload 或 logrotate 的 postrotate），必要時 restart。

**其他可能：** mount 遮蔽、ext4 保留給 root 的 blocks（預設 5%）、`du` 權限不足、snapshot。

**追問：磁碟還有空間卻出現 `No space left on device`？** 查 inode（`df -i`），大量小檔案會先用完 inode。

**常見錯誤：** 直接 `rm` 正在寫入的 log。空間不會釋放，還可能毀掉事故證據。

延伸：[Storage 與 I/O](./reference/07-storage-filesystem-and-io.md)

</details>

### L5. ⭐⭐⭐ 一台主機很慢，你會怎麼查？

<details>
<summary>解答</summary>

面試官看的是**順序**，不是指令數量。

1. **釐清：** 誰覺得慢？哪個操作？何時開始？最近有什麼變更？
2. **先看使用者端指標：** latency、error rate，確認問題真的在這台主機。
3. **依 USE 檢查每個資源**（Utilization、Saturation、Errors）：

| 資源 | 指令 | 看什麼 |
|---|---|---|
| CPU | `vmstat 1`、`mpstat -P ALL 1` | run queue、單核飽和、steal |
| Memory | `free -h`、`vmstat 1` | available、swap 活動 |
| Disk | `iostat -xz 1` | await、queue |
| Network | `ip -s link`、`ss -s` | drop、error、連線數 |
| Kernel | `dmesg -T` | OOM、I/O error |

4. **先緩解再根因：** 若是剛部署造成的，先 rollback。
5. **驗證並預防：** 指標回復、補告警。

**加分：** 四種資源都正常時，懷疑外部 dependency、lock 競爭或 connection pool 耗盡，改看 trace 與 application 指標。

</details>

### L6. ⭐⭐ Zombie 和 orphan process 有什麼差別？

<details>
<summary>解答</summary>

- **Zombie：** child 已結束，但 parent 還沒 `wait()` 回收 exit status。它不佔 CPU 和一般記憶體，但佔用 PID。
- **Orphan：** parent 先結束，child 仍在執行，會由 PID 1 或 subreaper 接管。

Zombie 無法被 `kill -9`，因為它已經死了。要修 parent 的回收邏輯，或重啟 parent。

**追問：和 container 有什麼關係？** Container 裡的 PID 1 通常是你的應用程式，不一定會回收 child。會 fork 的應用可用 `tini`（`docker run --init`）當 PID 1。

</details>

### L7. ⭐⭐⭐ SIGTERM 和 SIGKILL 差在哪？為什麼對部署很重要？

<details>
<summary>解答</summary>

**一句話：** SIGTERM 可被程式攔截來優雅關閉，SIGKILL 由 kernel 直接終止，無法攔截。

Kubernetes 刪除 Pod 時先送 SIGTERM，等 `terminationGracePeriodSeconds`（預設 30 秒），未結束才送 SIGKILL。應用程式收到 SIGTERM 應停止接新請求、處理完手上的請求、關閉連線再退出。

**常見的坑：** Dockerfile 用 shell form 的 `CMD node app.js`，PID 1 可能是 `sh`，它不會轉送 SIGTERM，結果每次部署都等滿 30 秒再被強殺。改用 exec form：

```dockerfile
CMD ["node", "app.js"]
```

</details>

### L8. ⭐⭐ systemd service 起不來，怎麼查？

<details>
<summary>解答</summary>

```bash
systemctl status app
journalctl -u app -b --no-pager | tail -50
systemctl cat app            # 實際生效的 unit，含 drop-in
systemctl show app -p User,WorkingDirectory,ExecStart,Environment
```

**手動執行成功、systemd 失敗**時，差異通常在：執行的 user、環境變數、working directory、相對路徑、SELinux/AppArmor，或 `ProtectSystem` 之類的 sandbox 設定。

**追問：**

- `enable` 是設定開機啟動，`start` 是現在啟動，`daemon-reload` 是重讀 unit 檔，不會重啟服務。
- `After=` 只管順序，`Requires=` 只管依賴，通常要兩個一起寫。

延伸：[systemd 與 logs](./reference/08-systemd-logs-and-scheduling.md)

</details>

### L9. ⭐⭐⭐ Container 的隔離是怎麼做到的？

<details>
<summary>解答</summary>

**一句話：** Container 是受限制的 Linux process：namespace 決定「看得到什麼」，cgroup 決定「能用多少」。

| 機制 | 作用 |
|---|---|
| Namespaces | 隔離 PID、network、mount、UTS、IPC、user |
| cgroups | 限制 CPU、memory、I/O、PID 數量 |
| Union filesystem（overlayfs） | 唯讀 image layer 加上可寫層 |
| Capabilities | 把 root 權限切細，只給需要的 |
| seccomp、AppArmor/SELinux | 限制 system call 與資源存取 |

**追問：和 VM 的安全差異？** VM 有自己的 guest kernel，隔離邊界是 hypervisor。Container 共用 host kernel，kernel 漏洞可能導致逃逸。執行不受信任的程式碼應考慮 gVisor、Kata Containers 或獨立 VM。

</details>

### L10. ⭐⭐ 沒有檔案的寫入權限，為什麼還能刪除它？

<details>
<summary>解答</summary>

**一句話：** 刪除檔案是修改**目錄**的內容，要的是目錄的 `w` 和 `x`，不是檔案的 `w`。

- 目錄 `r`：列出名稱；`w`：新增、刪除、改名；`x`：進入與存取。
- `/tmp` 設為 `1777`，sticky bit 限制只有檔案擁有者、目錄擁有者或 root 能刪。

**追問：Permission denied 怎麼查？** 依序看：以誰的身分執行（`id`）、整條路徑的權限（`namei -l /path`）、ACL（`getfacl`）、mount 選項（`ro`、`noexec`）、SELinux/AppArmor。

**絕對不要答 `chmod 777`。**

延伸：[權限與 ACL](./reference/03-users-groups-and-permissions.md)

</details>

### L11. ⭐⭐ SUID 是什麼？為什麼是資安重點？

<details>
<summary>解答</summary>

**一句話：** 有 SUID 的執行檔會以**檔案擁有者**的身分執行，若擁有者是 root 且程式可被利用，就能提權。

```bash
sudo find / -xdev -perm -4000 -type f 2>/dev/null
```

盤點結果要和已知基線比較，找出不該存在的項目。替代做法是給細粒度 capability，例如只給 `cap_net_bind_service` 讓程式綁 1024 以下的 port。

**在 Kubernetes：** `allowPrivilegeEscalation: false` 會設定 `no_new_privs`，讓 SUID 無法提權。

</details>

### L12. ⭐⭐ `Too many open files` 怎麼處理？

<details>
<summary>解答</summary>

先分辨是上限太低還是 FD 洩漏：

```bash
grep 'open files' /proc/<PID>/limits
sudo ls /proc/<PID>/fd | wc -l
sudo lsof -p <PID> | awk '{print $5}' | sort | uniq -c | sort -rn
```

- 數量持續上升不回落：多半是沒關閉檔案或 socket，要修程式。
- 數量穩定但接近上限：調高 limit。systemd 服務要設 `LimitNOFILE=`，改 `/etc/security/limits.conf` 對 systemd 服務無效。

</details>

### L13. ⭐⭐⭐ 寫 Bash 自動化腳本時，你會注意什麼？

<details>
<summary>解答</summary>

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

tmp="$(mktemp -d)"
trap 'rm -rf -- "$tmp"' EXIT
```

- `-e` 失敗即停，`-u` 未定義變數報錯，`pipefail` 讓 pipe 中任何一段失敗都算失敗。
- 變數一律加引號，傳遞參數用 `"$@"`。
- **冪等：** 重跑一次結果相同，不會重複新增設定。
- 不把 secret 放在命令列參數（`ps` 看得到），也不要在有 secret 時開 `set -x`。
- 用 ShellCheck 放進 CI。

**追問：`set -e` 可靠嗎？** 不完全。在 `if` 條件或 `&&`、`||` 左側的失敗不會觸發，重要步驟仍要明確檢查。

**追問：何時不用 Bash？** 需要複雜資料結構、API 呼叫、重試或單元測試時，改用 Python 或 Go。

延伸：[Bash scripting](./reference/14-bash-scripting-and-automation.md)

</details>

### L14. ⭐ 說明 Linux 開機流程

<details>
<summary>解答</summary>

Firmware（UEFI/BIOS）→ bootloader（GRUB）→ kernel 與 initramfs → 掛載真正的 root filesystem → systemd（PID 1）→ target 與 services。

**重點在能對應故障階段：** 進入 emergency mode 時 kernel 通常已經正常，常見原因是 `/etc/fstab` 寫錯。雲端 VM 可看 serial console，或把 root disk 掛到另一台機器修復。

延伸：[架構與開機](./reference/01-linux-architecture-and-boot.md)

</details>
