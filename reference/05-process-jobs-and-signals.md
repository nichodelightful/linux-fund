# 05. Process、Thread、Job 與 Signal

預估時間：3.5 小時

## 學習目標

- 理解 PID、PPID、process tree、thread 與 process state。
- 區分 shell job、process、daemon、service。
- 使用 `ps`、`pgrep`、`pstree`、`top`、`/proc` 收集證據。
- 正確使用 signal，不把 `kill -9` 當第一步。
- 理解 zombie、orphan、nice、resource limit 與 open file。

## 1. 什麼是 Process

Program 是 disk 上的 executable/code；process 是正在執行的 instance，包含：

- Virtual address space
- PID、PPID
- User/group credentials
- Open file descriptors
- Current directory、root directory
- Environment variables
- Signal disposition
- Threads 與 scheduling state

```bash
ps -p $$ -o pid,ppid,user,stat,lstart,etime,cmd
cat "/proc/$$/status"
readlink "/proc/$$/cwd"
tr '\0' '\n' < "/proc/$$/environ" | less
```

Environment 可能含 secret，查看或分享時要遮蔽。

## 2. Fork 與 Exec 的概念

傳統 Unix process 建立常簡化為：

1. Parent 呼叫 `fork()` 建立 child。
2. Child 呼叫 `execve()`，以新 program 取代自己目前的 process image。
3. Parent 可呼叫 `wait()` 回收 child exit status。

Shell 執行 external command 時通常涉及這個模型；shell builtin 則可由 shell 自己執行，所以 `cd` 必須是 builtin，否則 child 改變 directory 不會影響 parent shell。

## 3. PID、PPID、process tree

```bash
ps -ef
ps aux
pstree -p
pgrep -af systemd
```

- `ps -ef` 是 System V style，便於看 PPID 與完整 command。
- `ps aux` 是 BSD style，常看 CPU/memory 與 state。
- `pgrep -af PATTERN` 比 `ps | grep` 更直接，但 pattern 太寬仍可能選錯 process。
- PID 會重用，僅保存 PID 不足以永久識別同一 process；還應核對 start time、command、service/cgroup。

自訂欄位：

```bash
ps -eo pid,ppid,user,stat,ni,psr,%cpu,%mem,rss,etime,cmd --sort=-%cpu
```

## 4. Thread

同一 process 的 threads 通常共享 address space 與多數資源，但各自有 task ID、stack 與 scheduling state。

```bash
ps -eLf
ps -T -p PID
top -H -p PID
```

Linux scheduler 實際排程的是 task/thread。單一 multi-thread process 的總 CPU 可能超過 100%，取決於工具顯示方式與 CPU 數。

## 5. Process state

`ps` 常見 state：

| State | 意義 | 判讀 |
|---|---|---|
| `R` | running/runnable | 正執行或等待 CPU |
| `S` | interruptible sleep | 等待 event，最常見正常狀態 |
| `D` | uninterruptible sleep | 常在 kernel 等 I/O，signal 暫時無法處理 |
| `T` | stopped/traced | 被 job control 停止或 debugger trace |
| `Z` | zombie | 已 exit，parent 尚未 `wait()` |
| `I` | idle kernel thread | 部分版本顯示 |

大量持續 `D` 可能指向 disk、NFS、device 或 kernel path 卡住。`kill -9` 對尚未離開 uninterruptible kernel wait 的 task 不一定立即生效。

## 6. Shell Job Control

```bash
sleep 300 &
jobs -l
fg %1
```

互動操作：

- `Ctrl-C`：通常送 SIGINT 給 foreground process group。
- `Ctrl-Z`：送 SIGTSTP，暫停而非終止。
- `bg %1`：讓 stopped job 在 background 繼續。
- `fg %1`：帶回 foreground。
- `jobs` 只知道目前 shell 建立/管理的 jobs，不是全系統 process list。

關閉 terminal 後，process 是否繼續取決於 SIGHUP、shell、session、terminal、service manager。正式長期服務應使用 systemd、container orchestrator 等 supervisor，而不是只靠 `nohup command &`。

## 7. Signal

```bash
kill -l
kill -TERM PID
kill -HUP PID
kill -KILL PID
```

| Signal | Number | 常見用途 |
|---|---:|---|
| SIGHUP | 1 | Terminal hangup；部分 daemon 定義為 reload |
| SIGINT | 2 | Interactive interrupt |
| SIGTERM | 15 | 請 process 正常結束 |
| SIGKILL | 9 | Kernel 強制終止，不能捕捉/忽略 |
| SIGSTOP | 19 | 強制停止，不能捕捉/忽略 |
| SIGCONT | 18 | 繼續 stopped process |

SIGHUP 是否 reload 是 application 定義，不能假設所有程式都一樣。優先 SIGTERM，給予合理 grace period；SIGKILL 會跳過 application cleanup、flush、graceful shutdown。

## 8. Process、Daemon、Service

- Process：執行 instance。
- Daemon：傳統上指在 background 長期執行、提供功能的 process。
- Service：較高層的管理單位，可能由一個或多個 process、socket、dependency 組成。

Process 存在不代表 service healthy：

- 可能未 listen。
- Event loop deadlock。
- Dependency unavailable。
- 只能回錯誤 response。
- Health check path 與真實功能不同。

驗證至少包含 supervisor 狀態、listener、application request、log 與 dependency。

## 9. Zombie 與 Orphan

### Zombie

Child 已結束並釋放大部分資源，但 kernel 暫留 PID/exit status 等資訊，等待 parent `wait()`：

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^Z/'
```

Zombie 已經死了，對 zombie 本身送 signal 沒有作用。應調查 parent 為何不回收；parent 結束後通常由 subreaper/PID 1 接手回收。

### Orphan

Parent 比 child 先結束，仍在執行的 child 成為 orphan，會被 PID 1 或 subreaper 收養。Orphan 不等於 zombie。

## 10. Priority 與 Nice

```bash
nice -n 10 command
renice 10 -p PID
ps -o pid,ni,pri,cmd -p PID
```

Nice value 常見範圍 `-20` 到 `19`，較小代表較高 CPU scheduling priority。一般 user 可降低自己的 priority（增加 nice），提高 priority 通常需權限。

Nice 只影響特定 scheduler 下 CPU 競爭，不是 I/O、memory 或 application latency 的萬用解法。

## 11. Resource Limit

```bash
ulimit -a
ulimit -n
cat "/proc/$$/limits"
```

Soft limit 可由 process 在 hard limit 內調整；hard limit 提高通常需權限。常見限制：

- Open files
- Processes
- Stack size
- Core dump size
- Locked memory

「Too many open files」要同時查看 process limit、實際 FD、system-wide limit、是否 leak 與正常 workload，不是只把 limit 調大。

`/etc/security/limits.conf` 由 PAM 在登入時套用，**不影響 systemd service**。Service 要在 unit 中設定：

```ini
[Service]
LimitNOFILE=65536
```

修改後需要 `daemon-reload` 並重啟 service，再用 `/proc/PID/limits` 確認實際值。

Process 在 container 中擔任 PID 1 時，signal 與 zombie 回收的行為不同，見[第 16 章](./16-container-internals.md)。

## 12. File Descriptor 與 Open File

```bash
ls -l "/proc/$$/fd"
lsof -p PID
lsof -iTCP -sTCP:LISTEN -nP
```

Socket、pipe、device 等也可透過 file descriptor 存取。「Everything is a file」是有用的介面比喻，但不是說所有 kernel object 都是 disk regular file。

## 13. Lab：管理一個背景 HTTP Process

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch05/www"
printf '<h1>process lab</h1>\n' > "$COURSE_HOME/ch05/www/index.html"
python3 -m http.server 18085 \
  --bind 127.0.0.1 \
  --directory "$COURSE_HOME/ch05/www" \
  > "$COURSE_HOME/ch05/server.log" 2>&1 &
SERVER_PID=$!
```

任務：

1. 使用 `jobs`、`ps`、`pgrep` 三種方式觀察，說明範圍差異。
2. 找 PID、PPID、state、nice、elapsed time、RSS、open FD。
3. 找出它 listen 的 address/port，發送一個 HTTP request。
4. 送 SIGSTOP，觀察 state 與 request 行為。
5. 送 SIGCONT，確認恢復。
6. 送 SIGTERM，確認 process、listener 消失。
7. 回答：如果只看到 process 存在，能否宣告 service 正常？

可用 command：

```bash
ps -o pid,ppid,user,stat,ni,rss,etime,cmd -p "$SERVER_PID"
ls -l "/proc/$SERVER_PID/fd"
ss -lntp '( sport = :18085 )'
curl --noproxy '*' --max-time 2 http://127.0.0.1:18085/
kill -STOP "$SERVER_PID"
kill -CONT "$SERVER_PID"
kill -TERM "$SERVER_PID"
```

## 自我測驗

1. Program 與 process 差在哪裡？
2. 為何 `cd` 必須影響目前 shell，而不能只在 child process 執行？
3. PID 是否永遠識別同一個 process？
4. `S` state 是否表示 process 壞掉？
5. 大量持續 `D` state 常優先調查什麼？
6. `Ctrl-Z` 和 `Ctrl-C` 差在哪裡？
7. 為何先使用 SIGTERM 而非 SIGKILL？
8. Zombie 能靠對它 `kill -9` 清掉嗎？
9. Orphan 與 zombie 是同一件事嗎？
10. Nice 增加代表 priority 通常提高還是降低？
11. Process 存在為何不能證明 service healthy？
12. `jobs` 為何看不到所有 system process？

## 詳解

<details>
<summary>展開答案</summary>

1. Program 是儲存的 code/data；process 是執行中的 instance，具有 PID、memory、credentials、FD、threads 等 runtime state。
2. Current directory 是 process state。若 external child 執行 `chdir` 後結束，parent shell 的 current directory 不會改變，因此 shell 自己要實作 `cd`。
3. 不會。Process 結束後 PID 可重用，需搭配 start time、command、cgroup/service 等識別。
4. 不一定。`S` 是 interruptible sleep，等待 timer、I/O/event 時很常見。
5. 優先看 task 等待的 kernel path、storage/NFS/device latency、kernel stack 與相關 log，不要只強制 kill。
6. `Ctrl-Z` 通常送 SIGTSTP 暫停 foreground process group；`Ctrl-C` 通常送 SIGINT，application 多半用它中止。
7. SIGTERM 可被處理，application 有機會停止接收、完成 request、flush、釋放 lock。SIGKILL 不能捕捉，可能造成中斷與狀態風險。
8. 不能。Zombie 已不執行，需 parent `wait()` 或讓合適 subreaper 接手。
9. 不是。Orphan 仍可執行，只是 parent 已離開；zombie 是 child 已 exit 但尚未被回收。
10. Nice 數字增加通常降低 CPU priority，讓其他 task 更優先。
11. 它可能沒 listen、卡住、dependency 失效、只回 5xx。要驗證功能與 health，而不是只有 PID。
12. `jobs` 是目前 shell 的 job table，只包含它管理的 pipeline/job；`ps` 才查 system process 資訊。

</details>

## 通過標準

- 能看 process tree、state、thread、FD 與 limit。
- 能安全使用 STOP、CONT、TERM，並解釋 KILL 風險。
- 能區分 process、job、daemon、service、zombie、orphan。
- 不會把「PID 存在」等同「服務可用」。
