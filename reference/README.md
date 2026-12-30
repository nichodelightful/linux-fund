# Linux 系統與網路完整基礎課程

> 這是補強基礎用的教材。面試題庫請看[上層 README](../README.md)。

這是一套針對「有一些操作經驗，但底層概念不完整」學習者設計的原創課程。內容從 Linux 架構與常用指令開始，延伸到 CPU、memory、storage、systemd、TCP/IP、網段計算、交換器、VLAN、網路查障、SSH、安全與 Bash 自動化。

課程不以背誦指令為目標。每個 command 都應回答一個具體問題，每個故障判斷都應區分：

1. 觀察到的事實
2. 尚未驗證的假設
3. 用來驗證假設的證據
4. 修復與風險
5. 如何避免再次發生

## 適合程度

- 知道 Linux 是作業系統，也用過一些 command。
- 可以登入 Linux，但對權限、process state、load average、CIDR、route 等概念沒有把握。
- 做過 DevOps 工作，希望重新建立完整基礎並準備面試。
- 預設環境為 Ubuntu 22.04/24.04 與 bash；其他 distribution 的 command 或檔案位置可能不同。

## 課程地圖

| 章節 | 主題 | 建議時間 | 核心實作 |
|---|---|---:|---|
| [00](./00-lab-environment.md) | Lab 環境、求助方法與安全原則 | 1.5 小時 | 建立 sandbox、收集主機 baseline |
| [01](./01-linux-architecture-and-boot.md) | Linux 架構、kernel、開機與目錄結構 | 3 小時 | 追蹤 boot、`/proc`、`/sys`、filesystem hierarchy |
| [02](./02-shell-filesystem-and-commands.md) | Shell、檔案、路徑、stream 與常用指令 | 4 小時 | 建立與整理檔案、pipe、archive |
| [03](./03-users-groups-and-permissions.md) | 使用者、群組、權限、umask、ACL | 3.5 小時 | 設計共享目錄權限 |
| [04](./04-text-processing-and-regex.md) | grep、regex、sed、awk 與 log 分析 | 4 小時 | 分析 access log 與產生報表 |
| [05](./05-process-jobs-and-signals.md) | Process、thread、job、signal | 3.5 小時 | 管理背景服務與 zombie 情境分析 |
| [06](./06-cpu-memory-and-load.md) | CPU、memory、load、swap 與效能判讀 | 4 小時 | 建立效能診斷流程 |
| [07](./07-storage-filesystem-and-io.md) | Disk、partition、filesystem、inode、I/O | 4 小時 | 排查容量與 deleted-open file |
| [08](./08-systemd-logs-and-scheduling.md) | systemd、journal、排程與 log rotation | 3.5 小時 | 建立 user service 與 timer |
| [09](./09-networking-tcp-ip.md) | TCP/IP、Ethernet、ARP、DNS、DHCP、NAT | 4.5 小時 | 追蹤一次 request 的完整路徑 |
| [10](./10-subnetting-and-cidr.md) | 二進位、netmask、CIDR、網段計算 | 4 小時 | 徒手完成 subnet 題目 |
| [11](./11-switching-arp-and-vlan.md) | 交換器、MAC table、broadcast、VLAN、STP | 3.5 小時 | 分析同網段與跨 VLAN 流量 |
| [12](./12-linux-network-troubleshooting.md) | Linux 網路 command 與分層查障 | 4.5 小時 | DNS、TCP、TLS、HTTP 綜合 Lab |
| [13](./13-packages-ssh-and-security.md) | Package、SSH、firewall 與基本 hardening | 3.5 小時 | SSH 設定分析與風險檢查 |
| [14](./14-bash-scripting-and-automation.md) | Bash scripting、安全自動化與測試 | 4.5 小時 | 撰寫健康檢查工具 |
| [15](./15-comprehensive-troubleshooting.md) | 綜合故障排除與面試表達 | 4.5 小時 | 8 個事故案例與 final assessment |
| | **基礎篇小計** | **約 60 小時** | |
| [16](./16-container-internals.md) | Namespace、cgroup、image、capability、seccomp | 4 小時 | 重現 OOM 與 CPU throttling |
| [17](./17-http-tls-and-load-balancing.md) | HTTP、TLS/PKI、proxy、load balancing | 4.5 小時 | 建立 CA 並測試 mTLS |
| [18](./18-kubernetes-core.md) | Reconciliation、workload、網路、資源 | 6 小時 | 製造並排查四種故障 |
| [19](./19-kubernetes-security-and-operations.md) | RBAC、NetworkPolicy、Pod Security、升級 | 5 小時 | 間接提權與 default deny |
| [20](./20-infrastructure-as-code.md) | Terraform、state、變更安全 | 5 小時 | 重現 `count` 位移 |
| [21](./21-cicd-gitops-and-supply-chain.md) | CI/CD、GitOps、供應鏈安全 | 5.5 小時 | Script injection 與 workflow 審查 |
| [22](./22-cloud-architecture.md) | VPC、IAM、高可用、災難復原 | 5 小時 | 可用性計算與架構設計 |
| [23](./23-observability-and-sre.md) | Metrics、SLO、事故管理 | 4.5 小時 | Burn rate 計算與 postmortem |
| [24](./24-devsecops-practice.md) | 風險、secret、漏洞、偵測、應變 | 5.5 小時 | Threat model 與桌上演練 |
| | **進階篇小計** | **約 45 小時** | |

實際時間會依既有經驗與選做題增加。基礎篇（00–15）是原本的課程，進階篇（16–24）補足面試題庫所需的知識。

## 題庫對照

答不出某題時，直接讀對應章節：

| 題庫 | 對應章節 |
|---|---|
| [01 Linux](../01-linux.md) | 01–08、14、16 |
| [02 網路](../02-networking.md) | 09–12、17 |
| [03 Container 與 Kubernetes](../03-containers-kubernetes.md) | 16、18、19 |
| [04 IaC 與 CI/CD](../04-iac-cicd.md) | 20、21 |
| [05 雲端架構](../05-cloud-architecture.md) | 10、22 |
| [06 SRE](../06-observability-sre.md) | 15、23 |
| [07 DevSecOps](../07-devsecops.md) | 13、16、19、21、24 |
| [08 情境題](../08-scenarios.md) | 15，加上題目相關章節 |

## 建議學習順序

### 第一階段：Linux 操作底座

依序完成 00 至 04。這一階段不要急著碰複雜效能工具，先做到：

- 清楚知道 command 的輸入、輸出與 exit status。
- 能安全處理檔案與權限。
- 能從文字資料抽出證據，而不是肉眼掃完整份 log。

### 第二階段：主機管理與效能

依序完成 05 至 08。完成後應能區分：

- Process 存在、service 正常、application 可用是三件不同的事。
- CPU 高、load 高、memory 用量高不必然等於故障。
- `df`、`du`、inode 與 I/O latency 回答不同問題。

### 第三階段：網路

依序完成 09 至 12。第 10 章網段計算與第 11 章交換器概念不應跳過，否則只會使用 `ping`、`curl`，但無法理解封包為什麼走那條路。

### 第四階段：維運能力整合

依序完成 13 至 15。最後應能把 Linux、網路、安全與 shell 結合成有證據的故障分析。

### 第五階段：Container、雲端與 DevSecOps

建議順序是 16 → 17 → 18 → 19 → 20 → 21 → 22 → 23 → 24。

- 第 16 章是第 18 章的前提，不要跳過。
- 第 20 章不依賴 Kubernetes，可以提早讀。
- 第 24 章會用到 13、16、19、21，應放在最後。

## 十週安排範例（基礎篇）

每週約 6 小時：

| 週次 | 內容 | 每週產物 |
|---:|---|---|
| 1 | 00、01 | 主機 baseline、Linux 架構圖 |
| 2 | 02 | 指令筆記、檔案操作 Lab |
| 3 | 03、04 前半 | 權限設計、regex 練習 |
| 4 | 04 後半、05 | Log 報表、process 查障紀錄 |
| 5 | 06 | CPU/memory 診斷表 |
| 6 | 07、08 | Storage runbook、systemd user service |
| 7 | 09 | Request 流程圖 |
| 8 | 10、11 | Subnet 題目、VLAN 流量圖 |
| 9 | 12、13 | 網路查障紀錄、安全檢查表 |
| 10 | 14、15 | Bash 工具、final assessment |

## 每章的正確使用方式

1. **第一次閱讀：** 不查答案，標記不懂的名詞。
2. **實際操作：** 自己輸入 command，不要整段無腦貼上。
3. **預測再執行：** 執行前先寫下預期 output 或 exit status。
4. **完成測驗：** 用自己的話作答，再展開詳解。
5. **口頭解釋：** 不看文件，用 5 分鐘說明該章核心概念。
6. **建立錯題：** 記錄錯誤原因，不只記正確選項。

## 掌握程度標準

| 等級 | 判斷方式 |
|---:|---|
| 0 | 沒看過，無法說明用途 |
| 1 | 看得懂，但離開講義無法操作 |
| 2 | 能獨立完成正常操作與基本查障 |
| 3 | 能預測失敗模式、比較替代方案並教別人 |

每章通過條件：

- 自我測驗至少答對 80%。
- Lab 能在不看詳解的情況下完成。
- 能解釋「為什麼」，不只重述 command。
- 知道哪些操作有破壞性、需要 sudo 或會影響 production。

## 共用 Lab 規則

大部分練習使用：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME"
```

安全規則：

- 執行寫入、刪除、權限、service 或 network command 前先確認目前主機與路徑。
- 不在 production 主機練習 package、firewall、mount、user management。
- 不熟悉 `rm -rf`、`chmod -R`、`chown -R`、`find -delete` 時不要執行。
- 不把 `kill -9`、restart、reboot 當成第一個診斷步驟。
- Packet capture、log、private key 可能含敏感資料，不上傳公開服務。
- 雲端 VM 練習完成後記得停止或刪除資源，避免持續計費。

## 學習紀錄模板

每章可建立自己的筆記：

```markdown
# Chapter XX 學習紀錄

## 我原本不懂的概念

## 三個最重要的觀念

## 我實際執行的 command

## 與預期不同的 output

## 錯題與錯誤原因

## 能連結到工作的案例

## 仍需追問的問題
```

## Command 不是答案

面試或事故中，避免只回答：「我會下 `top`、`free`、`df`、`ping`。」更完整的說法是：

> 我先確認影響範圍與開始時間，再依症狀建立 CPU saturation、memory pressure 或 dependency timeout 等假設。`vmstat 1` 用來觀察 run queue、CPU breakdown、swap 與 I/O 趨勢；如果 run queue 持續高於可用 CPU 且 user/system time 很高，再找出消耗者並與變更及 workload 對照。

這套課程的所有章節都以這種思考方式編寫。
