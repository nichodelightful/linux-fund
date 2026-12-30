# 16. Container 底層：Namespace、cgroup、Image 與隔離邊界

預估時間：4 小時

對應題目：L3、L7、L9、L11、K1、K7、K12

## 學習目標

- 說明 container 為什麼只是「受限制的 process」。
- 使用 namespace、cgroup 重現 container 的隔離與限制。
- 理解 image layer、tag、digest 與 copy-on-write。
- 解釋 CPU throttling 與 cgroup OOM 的機制差異。
- 理解 capability、seccomp、LSM 各擋住什麼。

本章 Lab 需要可丟棄的 Ubuntu VM 與 sudo，不要在 production 主機執行。

## 1. Container 不是輕量 VM

Kernel 裡沒有「container」這個物件。它是 userspace 工具把幾種 kernel 功能組合起來的結果：

| 問題 | 機制 |
|---|---|
| 看得到什麼 | Namespaces |
| 能用多少 | cgroups |
| 檔案從哪來 | Image + overlayfs |
| 能做什麼特權操作 | Capabilities |
| 能呼叫哪些 system call | seccomp |
| 能存取哪些物件 | AppArmor/SELinux |

在 host 上執行 `ps` 可以直接看到 container 內的 process，因為它們就是 host 的 process。

與 VM 的關鍵差異是**隔離邊界**：VM 有自己的 guest kernel，攻擊者要突破 hypervisor；container 共用 host kernel，kernel 漏洞就可能跨越邊界。

## 2. Namespaces

| Namespace | 隔離的內容 |
|---|---|
| `mnt` | Mount point |
| `pid` | PID 編號與可見的 process |
| `net` | Interface、IP、route、port、firewall 規則 |
| `ipc` | System V IPC、POSIX message queue |
| `uts` | Hostname |
| `user` | UID/GID 對應 |
| `cgroup` | 看到的 cgroup 路徑 |
| `time` | Monotonic/boot clock offset |

```bash
lsns                       # 目前可見的 namespace
ls -l /proc/$$/ns          # 目前 shell 所屬的 namespace
```

兩個 process 的 namespace link 指向相同 inode，代表它們在同一個 namespace。

**Kubernetes 的應用：** 同一個 Pod 的 container 共用 network namespace，所以能以 `localhost` 互連，也不能同時 listen 相同 port。

**User namespace** 可把 container 內的 UID 0 對應到 host 上的一般 UID。沒有它時，container 內的 root 就是 host 的 UID 0，只是 capability 被縮減。

## 3. cgroup v2：限制與統計

cgroup 是一棵樹，在 `/sys/fs/cgroup` 以檔案呈現：

| 檔案 | 用途 |
|---|---|
| `cpu.max` | `quota period`，例如 `50000 100000` 是 0.5 CPU |
| `cpu.weight` | CPU 競爭時的相對權重 |
| `cpu.stat` | 含 `nr_throttled`、`throttled_usec` |
| `memory.max` | 硬上限，回收後仍超過會觸發 cgroup OOM |
| `memory.high` | 軟上限，超過會加強回收並拖慢 |
| `memory.events` | 含 `oom`、`oom_kill` 次數 |
| `pids.max` | Process/thread 數量上限，可防 fork bomb |

### CPU：超過就等待

`cpu.max` 以週期計算，預設 100ms。Limit 為 1 CPU 時，每 100ms 可用 100ms 的 CPU 時間。

若程式同時跑 8 個 thread：

```text
100ms 額度 ÷ 8 threads = 12.5ms 就用完
剩下 87.5ms 全部 thread 被暫停
```

因此平均 CPU 使用率看起來不高，P99 latency 卻可能很差。判斷時要看**被節流的週期比例**，不是平均用量。

常見誘因是 runtime 依 host CPU 數決定 thread 數。64 核 node 上 limit 2 CPU，程式卻開 64 個 worker。

### Memory：無法等待

CPU 時間可以延後，記憶體不行。達到 `memory.max` 且回收不出空間時，kernel 會在該 cgroup 內選 process 終止。

Page cache 也計入 cgroup 用量，但多半可回收。Kubernetes 用來判斷驅逐的 **working set** 大致是「用量減去 inactive file cache」。

## 4. Overlayfs 與 image layer

```text
merged   ← container 看到的檔案系統
upperdir ← 可寫層（container 專屬，刪除後消失）
lowerdir ← 唯讀 image layers（多個 container 共用）
```

- 修改 lower 的檔案時，先整份複製到 upper，稱為 **copy-up**。大檔案的第一次修改因此較慢。
- 刪除 lower 的檔案時，只是在 upper 放一個 **whiteout** 標記。

這解釋了兩件常考的事：

1. Dockerfile 前一個 `RUN` 建立的檔案，後一個 `RUN rm` **不會縮小 image**，要在同一層刪除。
2. `COPY secret` 之後再刪除，secret 仍在前一層，可以被取出。

資料庫等大量寫入應使用 volume，不要寫在可寫層。

## 5. Tag 與 digest

Image 由 manifest、config、layers 組成，每個都以內容的 SHA-256 定址。

- **Tag**（`app:1.4`）是可變的指標，可以被重新指向。
- **Digest**（`app@sha256:...`）由內容決定，內容改變 digest 就不同。

正式部署使用 digest，才能保證測試過的就是上線的。Multi-arch image 的 tag 指向 index，再依平台選擇 manifest，所以同一個 tag 在 amd64 與 arm64 取得的 layer 不同。

## 6. PID 1 的特殊性

Container 的主程式通常是該 PID namespace 的 PID 1，有兩個特殊行為：

1. **訊號：** Kernel 對 namespace 內的 PID 1 有保護，若程式沒有註冊 SIGTERM handler，從 namespace 內或以一般方式送來的 SIGTERM 不會執行預設的終止動作。結果是停止時等到 grace period 結束才被 SIGKILL。
2. **回收：** Orphan 會交給 PID 1，不回收就會累積 zombie。

處理方式：

- 使用 exec form：`CMD ["app"]`，避免 shell 夾在中間不轉送訊號。
- Entrypoint script 最後一行用 `exec app "$@"`，讓 app 取代 shell。
- 會產生 child process 時使用 `tini` 之類的 init。

## 7. Capabilities 與 no_new_privs

傳統 root 權限被切成多個 capability：

| Capability | 能力 | 風險 |
|---|---|---|
| `CAP_NET_BIND_SERVICE` | 綁定特權 port | 低 |
| `CAP_NET_RAW` | Raw socket | 可做封包偽造 |
| `CAP_NET_ADMIN` | 修改網路設定 | 中高 |
| `CAP_SYS_PTRACE` | 追蹤其他 process | 高 |
| `CAP_SYS_ADMIN` | Mount 等大量操作 | 極高，接近 root |

```bash
grep Cap /proc/$$/status
getcap -r /usr/bin 2>/dev/null
```

`no_new_privs` 設定後，`execve()` 不會再因 SUID 或 file capability 增加權限，且會被 child 繼承、無法取消。Kubernetes 的 `allowPrivilegeEscalation: false` 就是設定它。

## 8. seccomp 與 LSM

- **seccomp** 依 system call 編號與參數過濾。Container runtime 的預設 profile 會封鎖少用且危險的呼叫，減少 kernel 攻擊面。
- **AppArmor** 以路徑為主，**SELinux** 以 label 為主，限制 process 能存取哪些檔案與資源。

這是縱深防禦：capability 管特權、seccomp 管 kernel 入口、LSM 管物件存取，三者互補。

Kubernetes 沒有指定時，seccomp 可能是 `Unconfined`，所以要明確設定 `RuntimeDefault`。

## 9. 會打破隔離的設定

| 設定 | 為何危險 |
|---|---|
| `--privileged` | 給全部 capability、開放 device、關閉多數防護 |
| 掛載 `docker.sock` | 可以要求 daemon 建立特權 container |
| 掛載 host `/` | 可修改 host 的 cron、SSH key、systemd unit |
| `hostPID` + 特權 | 可進入 host process 的 namespace |
| `hostNetwork` | 可存取 host 上只綁 localhost 的服務與 metadata |

這些不需要任何 kernel 漏洞，設定本身就等於交出 host。

## 10. Runtime 分工

```text
kubelet --CRI--> containerd / CRI-O --OCI runtime spec--> runc --> process
```

runc 負責設定 namespace、cgroup 後啟動程式就離開。需要更強隔離時可換成 gVisor（userspace kernel 攔截 system call）或 Kata Containers（每個 Pod 一個輕量 VM），代價是效能或相容性。

Docker 建立的 image 符合 OCI 標準，所以 Kubernetes 移除 dockershim 後仍能執行。

## Lab

### Lab A：用 unshare 建立 PID namespace

```bash
sudo unshare --pid --fork --mount-proc bash -c 'echo "PID=$$"; ps -ef'
```

預期只看到寥寥幾個 process，且 bash 的 PID 是 1。

### Lab B：觸發 cgroup OOM

```bash
sudo systemd-run --scope -p MemoryMax=100M -p MemorySwapMax=0 \
  python3 -c 'x = b"x" * (300 * 1024 * 1024); print("allocated")'
echo "exit=$?"
journalctl -k -n 20 --no-pager | grep -i oom
```

預期沒有印出 `allocated`，且 kernel log 顯示 memory cgroup OOM。同時用 `free -h` 確認 host 還有大量可用記憶體。

### Lab C：觀察 CPU throttling

```bash
sudo systemd-run --unit=cpu-lab --scope -p CPUQuota=20% \
  timeout 20s sha256sum /dev/zero &
sleep 5
cat /sys/fs/cgroup/system.slice/cpu-lab.scope/cpu.stat
wait
```

預期 `nr_throttled` 持續增加，且 `top` 顯示該 process 約 20%。

### Lab D：觀察 copy-up 與 whiteout

```bash
D="$(mktemp -d)"
mkdir "$D"/{lower,upper,work,merged}
echo original > "$D/lower/a"
echo remove-me > "$D/lower/b"
sudo mount -t overlay overlay \
  -o "lowerdir=$D/lower,upperdir=$D/upper,workdir=$D/work" "$D/merged"
echo changed | sudo tee "$D/merged/a" >/dev/null
sudo rm "$D/merged/b"
cat "$D/lower/a"
ls -la "$D/upper"
sudo umount "$D/merged"
```

預期 `lower/a` 仍是 `original`；`upper` 裡有新的 `a`，以及代表刪除的 character device `b`。

## 自我測驗

1. 為何在 host 上能看到 container 的 process？
2. 同一個 Pod 的兩個 container 為何不能都 listen 8080？
3. CPU 超過 limit 與 memory 超過 limit 的結果為何不同？
4. Limit 1 CPU、8 個 thread 全速執行，每個週期約多久會被節流？
5. 為何 `RUN rm bigfile` 不一定會縮小 image？
6. Tag 與 digest 的主要差別？
7. 為何 container 內程式可能不理會 SIGTERM？
8. `allowPrivilegeEscalation: false` 在 kernel 層做了什麼？
9. 掛載 `docker.sock` 為何等同 host root？
10. Seccomp 和 capability 的差別？

## 詳解

<details>
<summary>展開答案</summary>

1. 它們是同一個 kernel 上的 process，只是處在不同 namespace。Host 的 PID namespace 是上層，看得到下層的 process。
2. 它們共用 network namespace，port 空間相同。
3. CPU 時間可以延後分配，所以節流；記憶體無法等待，回收不足只能 OOM kill。
4. 100ms 額度除以 8，約 12.5ms 用完，之後等待到下個週期。
5. 前一層是唯讀的，刪除只在新的一層加上 whiteout，原資料仍在。
6. Tag 是可變指標，digest 由內容計算，不可變。
7. 可能是 shell 當 PID 1 沒有轉送訊號，或程式是 PID 1 又沒有註冊 handler，預設終止動作不會生效。
8. 設定 `no_new_privs`，之後的 `execve()` 不能透過 SUID 或 file capability 取得更多權限。
9. 能控制 daemon 就能啟動掛載 host `/` 的特權 container，而 daemon 通常以 root 執行。
10. Capability 決定是否具備某類特權；seccomp 決定能否呼叫某個 system call，與是否為 root 無關。

</details>

## 通過標準

- 不看筆記說出 namespace、cgroup、capability、seccomp 各解決什麼問題。
- 能計算 CPU 節流的發生時間。
- 能指出一份 Dockerfile 中 secret 與 image 大小的問題。
- 能說明哪些設定會直接打破隔離。
