# 15. 綜合 Troubleshooting、事故案例與 Final Assessment

預估時間：4.5 小時

## 學習目標

- 將 Linux、CPU、memory、storage、systemd 與 network 串成固定查障框架。
- 從有限證據區分事實、假設與未知資訊。
- 練習八個常見事故案例。
- 將技術查障轉換成 Senior 面試可理解的結構化回答。
- 完成課程總驗收並建立後續補強清單。

## 1. Troubleshooting 不是 Command Bingo

低效率方式：

```text
先 top，再 free，再 df，再 ping，再 restart，看看會不會好。
```

較成熟方式：

1. **症狀與影響：** 誰失敗、何時、比例、SLO/業務影響。
2. **建立時間線：** first alert、deploy/change、traffic、mitigation。
3. **確認範圍：** client/server、單 AZ/region、單 version、IPv4/IPv6。
4. **建立假設：** 每個假設應可被證偽。
5. **最小驗證：** 一次用最小成本證據改變判斷。
6. **先緩解：** rollback、切流、scale、降級、停止 batch。
7. **找 root cause：** 不把 restart 後恢復當根因。
8. **預防：** owner、deadline、驗收指標、guardrail。

## 2. Evidence Ladder

從接近使用者到內部：

```text
User symptom / SLI
  -> DNS / endpoint
  -> Network connect / TLS
  -> Load balancer / proxy
  -> Listener / process / service
  -> Application log / trace
  -> Dependency
  -> CPU / memory / storage / kernel
  -> Change / capacity / failure mode
```

不一定每次照固定方向，但要解釋為何跳到某層。

## 3. Case 1：Service 起不來

證據：

```text
systemctl status order-api
Active: failed (Result: exit-code)
Main PID: ... status=1/FAILURE

journal:
bind: address already in use 0.0.0.0:8080
```

問題：

1. 目前可確定什麼？
2. 下一個 command？
3. 為何不直接 kill 所有 Java/Python process？
4. 如何安全緩解？

<details>
<summary>Case 1 詳解</summary>

可確定 application 啟動時 bind 8080 失敗，不能只說「systemd 壞了」。下一步用 `ss -lntp '( sport = :8080 )'` 或 `lsof -iTCP:8080 -sTCP:LISTEN` 找 owner process，再核對它的 service/cgroup、start time 與預期用途。

可能是舊 instance 未退出、另一 service 配錯 port、socket activation、restart race。直接 kill 模糊 process 可能停止無關服務。緩解依 ownership：停止錯誤/舊 service、修正 port、避免雙重 supervisor，然後驗證 listener、request、log 與 restart behavior。

</details>

## 4. Case 2：Disk 100%，du 找不到

證據：

```text
df -h /var     -> 100%
du -xsh /var/* -> 合計只有 40%
```

問題：

1. 至少列三個原因。
2. 哪個 command 優先檢查 deleted-open file？
3. 為何直接刪除 `/var/log` 風險高？

<details>
<summary>Case 2 詳解</summary>

可能有 deleted-open file、mount 遮蔽、du 權限不足、reserved blocks、filesystem metadata/snapshot、sparse/reflink accounting。優先 `lsof +L1` 並限制到 filesystem/process；也查 `df -i`、`findmnt`。

直接刪 log 可能破壞 audit/incident evidence，application 仍持有 FD 時也不釋放空間。先找 growth owner 與 retention，再採 graceful reopen/logrotate、擴容或受控清理，驗證 `df`、application write 與告警。

</details>

## 5. Case 3：Load 高但 CPU idle

證據：

```text
load average: 35, 30, 20
CPU idle: 85%
vmstat b: 28
多個 process state: D
```

問題：

1. 為何不矛盾？
2. 優先調查哪些資源？
3. `kill -9` 為何可能暫時無效？

<details>
<summary>Case 3 詳解</summary>

Linux load 包含 runnable 與 uninterruptible sleep tasks。大量 D state 可在 CPU idle 時推高 load。優先看 `iostat -xz 1`、`pidstat -d`、`/proc/PID/wchan`/kernel stack、NFS/storage/device log、PSI I/O 與 cloud volume limits。

D state task 正在 kernel uninterruptible wait，SIGKILL pending 也要等離開該狀態才處理。根因可能是 storage latency、NFS server/path、device error，不是 CPU capacity。

</details>

## 6. Case 4：Memory 使用高與 OOM

證據：

```text
Host available memory 尚有 8 GiB
Container exit code 137
Kubernetes reason: OOMKilled
limit: 512 MiB
```

問題：

1. Host 有空間為何仍 OOM？
2. Exit 137 是否單獨足以證明 OOM？
3. 修復是否只要提高 limit？

<details>
<summary>Case 4 詳解</summary>

Container/cgroup 有獨立 memory limit，達 512 MiB 可觸發 cgroup OOM，即使 host 有 available。Exit 137 常表示 process 收 SIGKILL，OOM 是常見來源但也可能人工/平台 kill；Kubernetes reason 與 kernel/cgroup event 提供更強證據。

提高 limit 是可能緩解，但要查 working set、heap、cache、traffic/concurrency、leak、request/limit 與 node capacity。無限制提高會把壓力移到 node，並影響 scheduling/reliability。

</details>

## 7. Case 5：公司內部 Domain 解析失敗

證據：

```text
dig @8.8.8.8 api.corp.example -> NXDOMAIN
resolvectl query api.corp.example -> 10.20.30.40（在正常 laptop）
故障 VM 沒有 VPN/internal DNS 設定
```

問題：

1. Public resolver NXDOMAIN 是否證明 record 不存在？
2. 最可能的設計是什麼？
3. 為何不應把 VM DNS 一律改 8.8.8.8？

<details>
<summary>Case 5 詳解</summary>

不證明 internal DNS view 不存在。這是 split-horizon/split DNS 的典型證據：internal resolver 回 private answer，public authority 不公開。故障 VM 缺少正確 resolver、VPN route、conditional forwarding 或 search config。

改 public DNS 會讓 internal name 永遠無法解析，也可能違反資料與 egress policy。應恢復預期 DHCP/VPN/resolved link-specific DNS，驗證 routing、resolver 與 query domain。

</details>

## 8. Case 6：HTTP 503

證據：

```text
DNS 正常
TCP/TLS 正常
HTTP/1.1 503 Service Unavailable
server: reverse-proxy
proxy log: no healthy upstream
```

問題：

1. 已排除哪些層？
2. 下一步看什麼？
3. 為何一直重試可能讓事故更糟？

<details>
<summary>Case 6 詳解</summary>

Client 至 reverse proxy 的 name resolution、transport、TLS、HTTP request/response 路徑已大致成功，但不能排除部分 endpoint/DNS。證據指向 upstream pool 無 healthy backend：查 service discovery、health check、backend listener、deploy、readiness、dependency 與 capacity。

無 backoff/jitter/budget 的 retry 會增加 proxy/backend load，形成 retry storm。可 rollback bad deploy、恢復 healthy backend、切流/降級，並限制 retry amplification。

</details>

## 9. Case 7：Subnet Mask 不一致

Topology：

```text
A: 192.168.10.100/25, GW 192.168.10.1
B: 192.168.10.200/24, GW 192.168.10.1
```

問題：

1. A 如何看 B？
2. B 如何看 A？
3. 可能發生什麼不對稱行為？
4. 哪些 capture/command 可驗證？

<details>
<summary>Case 7 詳解</summary>

A `/25` network 是 `192.168.10.0-127`，將 B 視為 remote，送 gateway。B `/24` 將 A 視為 directly connected，會 ARP A。若 router/proxy ARP/security policy 不符合，可能單向、間歇或完全不通。

用兩端 `ip addr`、`ip route get PEER`、`ip neigh`、ARP capture 與 gateway route 驗證。Root cause 是 prefix 配置不一致，不應用 static ARP 當長期修復。

</details>

## 10. Case 8：Systemd Permission Denied

證據：

```text
手動 sudo 執行成功
systemd User=app 啟動失敗：Permission denied
ExecStart=/srv/app/bin/server
```

問題：

1. 手動 root 成功能證明什麼？不能證明什麼？
2. 應檢查哪些權限層次？
3. 為何 `chmod -R 777 /srv/app` 不合理？

<details>
<summary>Case 8 詳解</summary>

只證明 root 在手動 environment/context 可執行，不能證明 service user、working directory、environment、mount、sandbox 正常。

查 `systemctl cat/show` 的 User/Group/WorkingDirectory/ExecStart，`namei -l` 全 path traverse、file execute、owner/group/ACL、interpreter/shebang、`findmnt` noexec/ro、AppArmor/SELinux、systemd `ProtectSystem`/`ReadWritePaths`、capability。`777` 過度授權且無法修復 noexec/security sandbox，還會引入竄改風險。

</details>

## 11. Incident Record Template

```markdown
# Incident title

## Summary
- 開始/結束時間：
- 影響範圍：
- 使用者/業務影響：
- Severity：

## Detection
- 第一個 signal：
- 為何現在才發現：

## Timeline
- UTC timestamp、actor、observation/action/result

## Evidence
- Metrics：
- Logs/traces：
- Commands/capture：
- Change：

## Hypotheses
- 已證實：
- 已排除：
- 尚未知：

## Mitigation and recovery

## Root cause and contributing factors

## What went well / poorly

## Actions
- Owner、deadline、priority、verification
```

Root cause 不等於最後一個錯誤訊息，也不等於操作人員。要分析技術條件、control gap、detection gap 與 blast radius。

## 12. 面試回答框架

Technical scenario：

```text
1. Clarify：影響、時間、範圍、SLO
2. Stabilize：需要先 rollback/切流嗎？
3. Hypothesize：依 layers/resources 建假設
4. Verify：command + 預期 output + 分支
5. Recover：低風險修復與驗證
6. Prevent：monitoring、test、automation、architecture
```

工作案例：

```text
Situation：背景、規模、限制
Task：你的責任與目標
Action：判斷、協作、技術取捨
Result：可靠性、MTTR、成本、交付的量化結果
Learning：失敗與後續改善
```

Senior 的差異通常在判斷、風險、協調與系統性預防，不是 command 數量。

## 13. Final Assessment

先不看其他章節，限時 60 分鐘回答：

1. Linux distribution 與 kernel 差異。
2. `/proc` 和 `/var` 的內容本質差異。
3. Hard link 與 symlink 在 target 被刪後的行為。
4. Directory `r/w/x` 各代表什麼。
5. Umask 0027 下 file/directory 常見 mode。
6. Zombie 的成因與正確處理方向。
7. CPU idle、load 高的可能原因。
8. `free` 很少為何不一定有 memory pressure。
9. `df` 100%、`du` 低的可能原因。
10. `iostat` 的 IOPS、throughput、await、queue 概念。
11. `enable`、`start`、`daemon-reload` 的差異。
12. `After=` 與 `Requires=` 的差異。
13. `192.168.20.77/26` 的 network/broadcast/hosts。
14. `/24` 至少切 5 個 subnet 應使用何 prefix。
15. Switch 如何學 MAC table。
16. Access/trunk port 差異。
17. STP 解決什麼問題。
18. Host 對 remote subnet 送 frame 時 destination MAC 是誰。
19. Connection refused 與 timeout 的差異。
20. `getent` 與 `dig` 差異。
21. TCP success 為何不能證明 HTTPS 正常。
22. `curl --resolve` 的用途。
23. SSH user key 與 host key 差異。
24. Bash 為何偏好 `"$@"` 與 array。
25. 為何 restart 後恢復不等於 root cause。

## Final Assessment 詳解

<details>
<summary>展開答案</summary>

1. Kernel 管理硬體與核心資源；distribution 組合 kernel、userspace、package、policy、release/support。
2. `/proc` 是 kernel 動態提供的虛擬 filesystem；`/var` 通常是 disk/filesystem 上持久且會變動的資料。
3. Hard link 仍指向同 inode 可讀；symlink 儲存 path，target name 消失後 dangling。
4. Directory r=list names、w=create/delete/rename entry、x=traverse/search。
5. File 640、directory 750，基於 666/777 被 mask 027。
6. Child exit、parent 未 wait；查/fix parent 回收行為，不能 kill 已死 zombie。
7. 大量 D state I/O wait、cgroup quota、單 core bottleneck等；題目典型先查 D/blocked/storage。
8. RAM 被 page cache 使用且可回收；看 available、PSI、swap activity、OOM、latency。
9. Deleted-open file、mount overlay、reserved/metadata、snapshot、權限；查 `lsof +L1`、inode、mount。
10. Operation rate、data rate、average request latency、pending/in-flight queue；要一起看與 app correlation。
11. Enable 建 boot relationship；start 立即啟動；daemon-reload 重讀 unit definition，不自動 restart。
12. After 是 ordering；Requires 是強 dependency，啟動/失敗關係較強但不自動描述完整 ordering。
13. `/26` block 64，77 在 64-127；network `.64`、broadcast `.127`、hosts `.65-.126`。
14. 借 3 bits 得 8 subnets，所以 `/27`，每個 traditional 30 hosts。
15. 從 ingress frame 的 source MAC 學 port/VLAN，依 destination 查表 forwarding；unknown 時 flood。
16. Access 一般單 VLAN/untagged endpoint；trunk 多 VLAN，以 802.1Q tags 與 allowed list 承載。
17. 阻止 Ethernet L2 loop/broadcast storm，建立無 loop logical topology並保留冗餘 path。
18. Next-hop gateway MAC；IP destination 仍是 remote host。
19. Refused 常有 RST/active reject，代表快速到達某 endpoint；timeout 是無有效 response，可能 drop/route/return/server。都需 capture 驗證。
20. Getent 走 NSS；dig 直接 DNS query。
21. TLS certificate/SNI/version 可失敗，HTTP/app 也可 4xx/5xx/timeout。
22. 暫時指定 hostname:port 到 IP，同時保留 Host/SNI，用於繞過/比較 DNS path。
23. User key 讓 server auth client account；host key 讓 client auth server。
24. 保留 argument boundary，避免 splitting/glob/injection；array 可安全組參數而非 eval string。
25. Restart 只是移除 transient state/重建 process，沒有說明 memory leak、deadlock、dependency、capacity 或變更原因，也無法防止復發。

</details>

評分：

- 22-25：基礎穩固，可進入 Linux/SRE 面試情境題。
- 18-21：可用，但針對錯題回讀章節並重做 Lab。
- 13-17：觀念仍有斷層，建議重做 01-12 的通過標準。
- 0-12：不要急著背面試題，重新按順序實作並建立筆記。

## 14. Capstone

選一台 disposable Ubuntu VM，交付四份產物：

1. **Baseline：** OS/kernel、CPU/memory/storage、mount、network、service、listen、time、package update。
2. **Architecture：** 從 client DNS 到 local application 的 packet/request flow 圖。
3. **Healthcheck：** 第 14 章 Bash 工具與至少 8 個 tests。
4. **Incident：** 從 Case 1-8 選一題，寫完整 incident record 與 5 分鐘口頭說明。

驗收問題：

- 每個 command 回答什麼？
- 哪些 output 是事實，哪些是推論？
- 修復有哪些風險與 rollback？
- 如何知道真的恢復？
- 哪個 automated control 可避免再次發生？

## 15. 後續補強清單

依錯題分類：

| 類別 | 回讀 | 進階方向 |
|---|---|---|
| Linux 架構/boot | 01、08 | initramfs、cgroup、namespace、kernel tracing |
| File/permission | 02、03、07 | ACL、capability、SELinux/AppArmor、filesystem internals |
| CPU/memory/I/O | 05-07 | perf、eBPF、flame graph、NUMA、runtime profiling |
| Network/CIDR | 09-12 | policy routing、BGP、VXLAN、conntrack、Kubernetes CNI |
| Security | 13 | PAM、SSH CA、auditd、hardening baseline、supply chain |
| Automation | 14 | Python/Go、test framework、Ansible、CI |
| Container/Kubernetes | 16、18、19 | Operator、CNI internals、eBPF |
| TLS/Load balancing | 17 | SPIFFE、service mesh、HTTP/3 |
| IaC/CI/CD | 20、21 | Policy testing、progressive delivery |
| Cloud | 22 | Multi-region、FinOps |
| SRE | 23 | Capacity modeling、chaos engineering |
| DevSecOps | 24 | Detection engineering、forensics |

## 課程完成標準

- Final Assessment 至少 80%。
- 所有章節 Lab 至少操作一次。
- 能在 10 分鐘內完成一題未知 troubleshooting，不亂跳層。
- 能清楚說明一次真實事故的影響、證據、緩解、root cause、預防。
- 對不確定的結論會說「目前證據不足，下一步如何驗證」，而不是硬猜。
