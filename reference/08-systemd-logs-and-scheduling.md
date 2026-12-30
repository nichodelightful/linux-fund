# 08. systemd、Journal、排程與 Log Rotation

預估時間：3.5 小時

## 學習目標

- 理解 PID 1、unit、dependency、ordering、target。
- 區分 start、enable、reload、restart。
- 使用 `systemctl` 與 `journalctl` 查 service failure。
- 理解 cron 與 systemd timer 的執行環境差異。
- 知道 logrotate 的目的與常見 deleted-open file 問題。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch08"
```

## 1. systemd 與 PID 1

```bash
ps -p 1 -o pid,comm,args
systemctl --version
```

Systemd 不只是 service launcher，也管理 unit dependency、socket activation、mount、timer、resource control、journal integration 等。Container/WSL 或精簡環境的 PID 1 可能不是 systemd。

## 2. Unit types

常見 unit：

| Type | Suffix | 用途 |
|---|---|---|
| Service | `.service` | 管理 process/service |
| Socket | `.socket` | Socket activation |
| Timer | `.timer` | 時間排程 |
| Target | `.target` | 聚合/同步 unit |
| Mount | `.mount` | Mount point |
| Automount | `.automount` | On-demand mount |
| Path | `.path` | 監看 path 觸發 unit |
| Device | `.device` | Kernel device |

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl list-units --state=failed
```

`list-units` 偏向已載入/active state；`list-unit-files` 看安裝的 unit file 與 enablement state。

## 3. Unit file 結構

典型 service：

```ini
[Unit]
Description=Example API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=app
Group=app
WorkingDirectory=/srv/api
ExecStart=/usr/local/bin/api-server
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

- `[Unit]`：description、dependency、ordering。
- `[Service]`：如何執行、credential、restart、sandbox/resource。
- `[Install]`：enable 時建立哪些 relationship。

`After=` 只表示 ordering，不自動表示 requirement。常搭配 `Wants=` 或 `Requires=`，但 dependency 強度要依需求設計。

## 4. State 與操作

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
systemctl show ssh -p ActiveState,SubState,MainPID,ExecMainStatus
```

| 操作 | 意義 |
|---|---|
| `start` | 現在啟動 |
| `stop` | 現在停止 |
| `restart` | 停止再啟動，可能中斷 |
| `reload` | 要求 service 重讀設定，需 service 支援 |
| `enable` | 建立 boot/target relationship，不一定現在啟動 |
| `disable` | 移除 enable relationship，不一定現在停止 |
| `mask` | 阻止 unit 被啟動，通常連 dependency/manual 都擋 |
| `daemon-reload` | unit file 改變後讓 manager 重讀，不等於 restart service |

`enable --now` 是 enable 加 start，但 production 操作前仍要評估。

## 5. Service type

常見 `Type=`：

- `simple`：ExecStart process 被視為 main process，通常立即視為 started。
- `exec`：等到 exec 成功才視為 started，比 simple 多捕捉 executable 問題。
- `forking`：舊式 daemon fork 到 background，常需 PIDFile。
- `oneshot`：執行一次，可搭配 `RemainAfterExit=yes`。
- `notify`：service 主動通知 ready，適合 readiness 語意。

Service 顯示 active 不一定 application ready，取決於 type 與 health/readiness 設計。

## 6. Dependency 與 critical chain

```bash
systemctl list-dependencies multi-user.target
systemd-analyze time
systemd-analyze blame
systemd-analyze critical-chain
```

`blame` 顯示 unit activation 所花時間，不直接等於它是 boot 慢的 root cause；可能在等 dependency、device、network 或 timeout。

## 7. Journal

```bash
journalctl -u ssh -n 100 --no-pager
journalctl -u ssh --since '30 minutes ago'
journalctl -b -p warning..alert --no-pager
journalctl -k -b --no-pager
journalctl _PID=1 --since today
journalctl -f
```

重要 filter：

- `-u UNIT`：unit。
- `-b`：本次 boot；`-b -1` 前一次。
- `-k`：kernel messages。
- `--since`/`--until`：時間。
- `-p`：priority range。
- `-g`：message regex，依版本支援。
- Field match：`_PID=123`、`_SYSTEMD_UNIT=...`。

輸出：

```bash
journalctl -u ssh -o short-iso
journalctl -u ssh -o json-pretty
```

Journal 是否 persistent 依 `/var/log/journal` 與 journald 設定。Disk usage：

```bash
journalctl --disk-usage
```

不要在未理解 retention/audit 要求時直接 vacuum 掉 incident 證據。

## 8. Service 啟動失敗流程

1. `systemctl status UNIT`：state、exit、最近 log。
2. `journalctl -u UNIT --since ...`：完整時間範圍。
3. `systemctl cat UNIT`：實際 unit 與 drop-in。
4. `systemctl show UNIT`：effective properties。
5. 驗證 executable、config、user、working directory、environment。
6. 查 port conflict、permission、mount、dependency、resource limit。
7. 手動執行前注意它是否需要 service environment/sandbox，不要直接 root 跑後宣告正常。

```bash
systemctl cat ssh
systemctl show ssh -p FragmentPath,DropInPaths,Environment,User,Group
```

## 9. User Service Lab

只有 user session 支援 systemd 時執行：

```bash
mkdir -p "$HOME/.config/systemd/user" "$COURSE_HOME/ch08"
```

建立 `$HOME/.config/systemd/user/linux-course-heartbeat.service`：

```ini
[Unit]
Description=Linux course heartbeat

[Service]
Type=oneshot
ExecStart=/usr/bin/date --iso-8601=seconds
```

操作：

```bash
systemctl --user daemon-reload
systemctl --user start linux-course-heartbeat.service
systemctl --user status linux-course-heartbeat.service
journalctl --user -u linux-course-heartbeat.service -n 20 --no-pager
```

`oneshot` 執行完後可能顯示 inactive/dead 且 exit 0，這不是失敗。完成課程後可移除 unit file並 `daemon-reload`。

## 10. Cron

```bash
crontab -l
```

五欄時間：

```text
minute hour day-of-month month day-of-week command
```

```cron
15 2 * * * /usr/local/bin/backup
```

常見問題：

- Cron environment 很精簡，`PATH`、working directory、shell 與互動登入不同。
- 使用 relative path 或依賴未設定 environment。
- stdout/stderr 無人收集。
- 任務重疊執行，需要 lock/idempotency。
- Host downtime 時錯過排程；傳統 cron 不一定補跑。
- Timezone/DST 造成重複或跳過。

Script 內使用 absolute path、明確 environment、log、timeout、lock 與可重入設計。

## 11. Systemd Timer

Timer unit 可搭配 service：

```ini
[Unit]
Description=Run heartbeat every five minutes

[Timer]
OnCalendar=*:0/5
Persistent=true
RandomizedDelaySec=30s

[Install]
WantedBy=timers.target
```

```bash
systemd-analyze calendar '*:0/5'
systemctl --user list-timers
```

- `Persistent=true` 可在 timer inactive 期間錯過排程後觸發補跑，但要確認工作是否適合。
- `RandomizedDelaySec` 可避免大量主機同時執行造成 thundering herd。
- Timer 仍需處理 overlap、timeout、failure alert 與 idempotency。

## 12. Logrotate

Log rotation 控制 log size、保留數量、compression、owner/mode 與 application reopen：

```bash
logrotate --debug /etc/logrotate.conf
```

常見策略：

- Rename 舊 log，通知 application reopen 新檔。
- `copytruncate` 複製後截斷原檔，避免 reopen，但存在少量 log loss/race 與額外 I/O。
- Application 自己 rotation。
- 直接寫 stdout，由 supervisor/journal/container runtime 收集。

若只 rename/delete，但 process 持續寫原 FD，會出現 deleted-open file，`df` 不釋放且新 log 沒內容。

## 13. Lab

1. 選一個現有 service，記錄 active/enabled、MainPID、unit path、drop-in。
2. 找該 service 最近 30 分鐘 log。
3. 列出 failed units；選一個失敗或 inactive service，不進行 restart，只分析狀態。
4. 執行 user oneshot service Lab，解釋 inactive/dead 是否必然失敗。
5. 為 heartbeat 設計每 5 分鐘 timer，但可只寫 unit，不必 enable。
6. 寫一個 cron 問題清單：PATH、working directory、overlap、timeout、log、timezone。
7. 找出系統一份 logrotate policy，解釋 rotate、frequency、compress、postrotate。

## 自我測驗

1. `After=` 是否自動代表 `Requires=`？
2. `enable` 是否等同現在 `start`？
3. `daemon-reload` 是否會自動 restart application？
4. `reload` 與 `restart` 有何主要差異？
5. Service active 是否必然 application ready？
6. `journalctl -b -1` 看什麼？
7. `systemd-analyze blame` 第一名必然是 boot root cause 嗎？
8. Cron 中 command 手動成功、排程失敗，常見原因？
9. 為何排程要避免 overlap？
10. Timer 的 `Persistent=true` 有何作用與風險？
11. Rename log 後 application 沒 reopen 會怎樣？
12. `copytruncate` 為何不是零風險？

## 詳解

<details>
<summary>展開答案</summary>

1. 不會。`After` 只描述 ordering。Requirement 常用 `Wants`/`Requires`，但還要理解 stop/restart propagation。
2. 不等同。Enable 建立開機/target relationship，start 是立即啟動；可用 `enable --now` 同時做，但仍是兩個概念。
3. 不會。它讓 manager 重讀 unit definitions；已執行 process 不會因此自動重啟。
4. Reload 要求 process 在不中斷或較少中斷下重讀設定，需 application 支援；restart 停止後重新啟動，會影響連線/state。
5. 不必然。Type=simple 可在 process exec 後很快 active，但 application 仍在初始化；也可能 process 活著卻不能服務。
6. 前一次 boot 的 journal，前提是資料有持久保存。
7. 不必然。它顯示 activation duration，不完整呈現 dependency critical path 或等待背後原因。
8. PATH、shell、environment、permission、working directory、HOME、credential、network availability 或 output handling 不同。
9. 多份同時執行可能重複處理、互相覆蓋、放大 load、產生 lock/data corruption。
10. 補跑 inactive 期間錯過的排程；如果工作不具 idempotency 或 downtime 後不應立即大量執行，可能造成風險。
11. Process 繼續寫舊 inode，pathname 可能顯示 deleted；新檔沒有 log，disk 空間也未釋放。
12. Copy 與 truncate 之間有 race，可能遺失或重複少量 log；大檔 copy 也產生 I/O 與暫時雙倍空間。

</details>

## 通過標準

- 能區分 dependency、ordering、enablement、runtime state。
- 能從 unit、journal、credential、port、dependency 查啟動失敗。
- 能說明 cron/timer 的 environment、補跑、重疊與 idempotency。
- 能解釋 log rotation 與 deleted-open file 的關聯。
