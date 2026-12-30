# 06. CPU、Memory、Load、Swap 與效能判讀

預估時間：4 小時

## 學習目標

- 看懂 CPU core/thread、utilization、run queue、load average。
- 區分 user、system、iowait、steal time。
- 理解 virtual memory、RSS、page cache、available、swap、OOM。
- 使用 `top`、`vmstat`、`mpstat`、`pidstat`、PSI 建立診斷流程。
- 避免「CPU 100% 就加機器」、「free 很少就是 memory leak」等誤判。

## 1. CPU 基本概念

```bash
lscpu
nproc
grep -E 'processor|physical id|core id' /proc/cpuinfo | less
```

名詞：

- Socket：實體 CPU package。
- Core：可獨立執行指令的實體核心。
- Hardware thread/logical CPU：SMT/Hyper-Threading 暴露給 OS 的 scheduling unit。
- Process/thread：由 scheduler 排到 logical CPU 執行。

兩個 hardware threads 不等於兩倍效能，共享 core resource，提升程度依 workload。

## 2. CPU Time 分類

`top`、`vmstat`、`mpstat` 常見：

| 類型 | 意義 |
|---|---|
| user/us | Userspace code |
| system/sy | Kernel code、system call、interrupt 等 |
| idle/id | 沒有 runnable work |
| iowait/wa | CPU idle 且系統有 outstanding I/O 的時間分類 |
| steal/st | VM vCPU 想執行但 hypervisor 把 physical CPU 給別人 |
| irq/hi | Hardware interrupt |
| softirq/si | Software interrupt，例如部分 network processing |

Iowait 不是「CPU 忙著做 I/O」，也不能直接換算 disk utilization。它是 CPU accounting 的一種，仍要看 `iostat`、latency、queue 與 application wait。

## 3. Utilization 不等於 Saturation

- Utilization：資源忙碌比例。
- Saturation：需求超過可服務能力，形成 queue。
- Errors：操作失敗或丟棄。

CPU 100% 但沒有 queue、latency 正常，可能只是有效使用；CPU 70% 但單一 critical thread 飽和在一顆 core，仍可能造成 latency。

```bash
uptime
vmstat 1 5
mpstat -P ALL 1 5
pidstat -u 1 5
```

`mpstat`、`pidstat` 由 `sysstat` package 提供。

## 4. Load Average

```bash
uptime
cat /proc/loadavg
```

Linux load average 大致反映 runnable task 加上 uninterruptible sleep task 的平均數，常顯示 1、5、15 分鐘。

判讀不能只看「是否大於 1」：

- 1 CPU 主機 load 4 與 32 CPU 主機 load 4 意義不同。
- Load 包含 `D` state，可能 CPU 很 idle 但 storage 卡住造成 load 高。
- 1 分鐘快速上升、15 分鐘仍低，表示近期尖峰；三者都高表示持續一段時間。
- Container 看到的 load 可能是 host/global view，還需看 cgroup quota。

## 5. Run Queue 與 Context Switch

`vmstat 1`：

```text
r  b  swpd free buff cache si so bi bo in cs us sy id wa st
```

- `r`：runnable tasks，大致看 CPU queue。
- `b`：blocked tasks。
- `in`：interrupts/s。
- `cs`：context switches/s。
- `si/so`：swap in/out。
- `bi/bo`：block input/output。

第一行常是自 boot 以來平均，後續才是 interval。高 context switch 需搭配 workload、thread count、system time 與基線，不是看到數字大就判故障。

## 6. Controlled CPU Lab

只在自己的 Lab 執行，限制 10 秒：

Terminal A：

```bash
timeout 10s sha256sum /dev/zero >/dev/null &
LOAD_PID=$!
```

Terminal B：

```bash
pidstat -p "$LOAD_PID" 1
vmstat 1
```

觀察單一 thread 通常只使用約一個 logical CPU。`top` 顯示 100% 的定義可能是「一顆 logical CPU」，不是整台主機。

## 7. Virtual Memory

每個 process 看到自己的 virtual address space。Kernel 與 MMU 將 virtual page 對應到 physical memory、shared mapping、file-backed page 或 swap。

好處：

- Process 隔離
- Demand paging
- Shared library/page
- Memory-mapped file
- 比 physical RAM 更一致的 address abstraction

```bash
cat "/proc/$$/maps" | less
cat "/proc/$$/status" | grep -E 'Vm(Size|RSS|Swap)'
```

## 8. Memory 指標

```bash
free -h
cat /proc/meminfo
ps -eo pid,user,vsz,rss,%mem,cmd --sort=-rss | head -n 20
```

| 指標 | 簡化解釋 |
|---|---|
| total | 可管理的總 memory |
| used | 工具依公式計算，不等同不可回收 |
| free | 完全未使用 |
| buff/cache | Buffer/page cache 與可回收 slab 等 |
| available | Kernel 估計不 swap 即可提供給新 workload 的量 |
| VSZ/VIRT | Virtual address space 大小，不等於實體占用 |
| RSS/RES | Resident physical pages，可能含 shared pages |
| PSS | 將 shared pages 依使用者數平均分攤，加總多個 process 時較準確；見 `/proc/PID/smaps_rollup` |

Linux 會使用閒置 RAM 作 page cache。`free` 很少可以是正常狀態，通常優先看 `available`、swap activity、reclaim pressure、OOM 與 application latency。

## 9. Page Cache

讀過的 file data 可留在 page cache，加速後續讀取。Application write 常先進 cache，之後由 kernel writeback；`fsync()` 等用於要求持久化語意，但實際 durability 仍涉及 filesystem、device cache 與 hardware。

不應為了「讓 free 看起來多」定期 drop cache。這通常只會丟掉有用 cache，造成後續 I/O 變慢，並掩蓋真正問題。

## 10. Swap

```bash
swapon --show
free -h
vmstat 1 10
sysctl vm.swappiness
```

Swap used 不等於現在正在 thrashing。某些冷頁面曾被換出後可長時間留在 swap。更重要的是：

- `si/so` 是否持續很高。
- Major page fault 與 latency。
- Available memory 與 reclaim pressure。
- Workload working set 是否超過 RAM/cgroup limit。

完全停用 swap 不是通用最佳實務，要依 latency、OOM policy、hibernate、Kubernetes/node policy 等情境決定。

## 11. OOM 與 cgroup

當 kernel 無法滿足 memory allocation，可能觸發 OOM killer。Container/cgroup 也可能先達到自己的 limit，即使 host 還有 available memory。

```bash
journalctl -k -g 'oom|Out of memory|Killed process' --no-pager
dmesg -T | grep -Ei 'oom|out of memory|killed process'
```

調查：

- 是 global OOM 還是 cgroup OOM？
- 哪個 process 被 kill，不一定是最初造成壓力者。
- Memory limit、request、working set、cache、leak、traffic 是否改變？
- 是否有 retry storm 或 batch workload 同時啟動？

只把 limit 調高可能延後事故，也可能把壓力轉移到 host。

CPU limit 的行為不同：超過時不會被 kill，而是在該週期內被暫停（throttling），表現為平均 CPU 不高但 tail latency 變差。計算方式與 Lab 見[第 16 章](./16-container-internals.md)。

## 12. Memory Leak 與正常成長

RSS 成長不一定是 leak：

- Cache 暖機
- JIT/runtime heap 成長
- Traffic/concurrency 增加
- Memory allocator 未立即還給 OS
- Memory-mapped file

Leak 的判斷需要時間序列、workload 對照、GC/runtime metrics、heap profile 或可重現測試，不是單次 `top`。

## 13. PSI：Pressure Stall Information

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

PSI 描述 task 因 CPU、memory 或 I/O 資源不足而 stall 的時間比例。`some` 表示至少部分 task stalled，`full` 表示所有 non-idle task 同時 stalled（CPU 的語意不同，通常只有 some）。是否可用依 kernel/config。

PSI 比單純 utilization 更接近「workload 是否因資源等待受影響」，但仍需基線與 application latency。

## 14. 診斷流程

遇到「主機很慢」：

1. 確認時間、範圍、workload 與近期變更。
2. 看 application latency/error，不先假設 host 資源。
3. `uptime`、`vmstat 1` 同時看 CPU、run queue、blocked、swap、I/O。
4. CPU：`mpstat -P ALL` 看單 core/steal；`pidstat -u` 找 process/thread。
5. Memory：`free`、`/proc/meminfo`、PSI、OOM log、cgroup limit。
6. I/O：`iostat -xz` 與 process I/O，下一章詳述。
7. 對照 deploy、traffic、batch、backup、noisy neighbor。
8. 先緩解影響，再進行 profile/root cause。

## Lab：製作效能快照

建立一份包含以下資訊的 `performance-snapshot.txt`：

1. Timestamp、hostname、CPU 數。
2. Load average。
3. `vmstat 1 5`。
4. Per-CPU utilization（若有 `mpstat`）。
5. Top 10 RSS process。
6. Memory、swap。
7. CPU/memory/I/O PSI。
8. 最近 OOM 訊息。

接著執行 10 秒 controlled CPU Lab，比較前後：

- 一顆 CPU 的 utilization。
- `r`、load average。
- Process `%CPU`。
- 10 秒結束後是否恢復。

## 自我測驗

1. Logical CPU 一定等同 physical core 嗎？
2. CPU utilization 100% 是否一定代表使用者受影響？
3. Iowait 是否代表 CPU 正在忙著執行 disk I/O？
4. 8 CPU 主機 load 4 一定過載嗎？
5. CPU idle 但 load 很高，哪種 process state 值得檢查？
6. `vmstat` 第一行為何要小心？
7. `free` 很少為何可能正常？
8. VSZ 與 RSS 哪個更接近 resident physical pages？
9. Swap 有 used space 是否等同正在 thrashing？
10. Host 有空閒 memory，container 還可能 OOM 嗎？
11. RSS 持續成長是否足以證明 memory leak？
12. 為何不建議定時 drop page cache？

## 詳解

<details>
<summary>展開答案</summary>

1. 不一定。SMT 可讓一個 physical core 暴露多個 logical CPU，它們共享部分 execution resource。
2. 不一定。若 workload 是 batch、無 queue、latency/SLO 正常，可能只是充分利用；也要看單 core、run queue 與優先工作。
3. 不是。Iowait 是 CPU idle 時存在 outstanding I/O 的 accounting 分類，需搭配 device latency/queue 判讀。
4. 不一定。它甚至可能有容量，但要看 task 類型、單 core bottleneck、cgroup quota 與歷史基線。
5. `D` uninterruptible sleep。大量 I/O wait task 可推高 load，但 CPU 仍 idle。
6. 許多版本第一行是自 boot 以來平均，不是第一個 1 秒 sample。
7. Kernel 會使用 RAM 作可回收 cache；重點是 available、reclaim/swap activity、pressure 與 OOM。
8. RSS。VSZ 是 virtual mappings 總量，可能包含尚未 resident、shared、reserved address space。
9. 不等同。冷頁可能留在 swap；要看持續 `si/so`、fault、latency 與 pressure。
10. 可以。Cgroup/container limit 是獨立邊界，達到 limit 可觸發 cgroup OOM。
11. 不足。還需 workload、GC/runtime、allocator、cache、長期趨勢與 heap profile 等證據。
12. 會丟失可用 cache、增加後續 I/O，讓數字好看卻可能降低效能，且沒有修正 working set 或 leak。

</details>

## 通過標準

- 能區分 utilization、saturation、load、iowait、steal。
- 能從 `vmstat` 同時觀察 CPU、memory、swap、I/O。
- 能解釋 available、cache、RSS、VSZ。
- 面對主機變慢能提出有順序的驗證，而不是直接 scale/restart。
