# 22. 雲端架構：VPC、IAM、高可用與災難復原

預估時間：5 小時

對應題目：C1–C10、N7、X5

## 學習目標

- 從 route table 判斷流量走向，設計多 AZ VPC。
- 依評估邏輯判斷一個 IAM request 是否允許。
- 計算可用性、容量餘裕與 RPO/RTO。
- 比較資料庫擴展與 cache 策略的代價。

以 AWS 為例。先完成第 10 章網段計算。

## 1. Region、AZ 與責任分界

- **Region：** 地理區域，多數服務彼此獨立。
- **AZ：** Region 內獨立供電與網路的資料中心群。
- **Shared responsibility：** 供應商負責雲端**本身**的安全，你負責雲端**裡面**的安全。

服務越託管，你負責的越少，但資料分類、IAM、設定永遠是你的責任。多數雲端資料外洩來自設定錯誤，而非供應商被入侵。

## 2. VPC 路由

Subnet 的性質由 route table 決定：

| Subnet | `0.0.0.0/0` 指向 | 可從網際網路連入 |
|---|---|---|
| Public | Internet Gateway | 有 public IP 且 SG 允許時可以 |
| Private | NAT Gateway | 不行，只能主動出站 |
| Isolated/data | 沒有預設路由 | 不行 |

IGW 只替**有 public IP** 的 instance 做一對一轉換，所以 public subnet 中沒有 public IP 的 instance 仍無法經 IGW 上網，這是常見的陷阱題。

### 範例規劃

VPC `10.20.0.0/16`，3 個 AZ：

| 用途 | AZ-a | AZ-b | AZ-c |
|---|---|---|---|
| Private app | `10.20.0.0/19` | `10.20.32.0/19` | `10.20.64.0/19` |
| Public | `10.20.96.0/24` | `10.20.97.0/24` | `10.20.98.0/24` |
| Data | `10.20.100.0/24` | `10.20.101.0/24` | `10.20.102.0/24` |

App 使用較大的 `/19`（8,192 個位址），因為 VPC-native 的 Pod 會消耗大量 IP。`10.20.128.0/17` 整段保留給未來。

### 連線方式

| 方式 | 適用 | 限制 |
|---|---|---|
| VPC peering | 少量 VPC | 不可遞移，CIDR 不可重疊 |
| Transit Gateway | 大量 VPC、混合雲 | 依連接與流量計費 |
| PrivateLink | 只公開一個服務 | 單向，CIDR 可重疊 |
| Gateway endpoint | S3、DynamoDB | 免費，以路由實作 |
| Interface endpoint | 多數其他服務 | 有費用，以 ENI 實作 |

不可遞移的意思是：A–B、B–C 有 peering，A 仍無法經 B 到 C。

## 3. Security Group 與 NACL

一條連線從 client `203.0.113.5:51000` 到 server `:443`：

- **SG（stateful）：** 只需 inbound 443，回應自動允許。
- **NACL（stateless）：** 需要 inbound 443，**以及** outbound 到 1024–65535。

SG 引用另一個 SG，代表「掛有該 SG 的來源」，擴縮時不必改規則：

```text
alb-sg:  inbound 443  from 0.0.0.0/0
app-sg:  inbound 8080 from alb-sg
db-sg:   inbound 5432 from app-sg
```

## 4. IAM 評估邏輯

以下為同帳號的簡化流程：

```text
1. 任何一處有明確 Deny？              → 拒絕
2. SCP/RCP 是否允許？                 → 否則拒絕
3. Permission boundary 是否允許？     → 否則拒絕
4. Session policy 是否允許？          → 否則拒絕
5. Identity 或 resource policy 允許？ → 允許
6. 都沒有                             → 預設拒絕
```

（Resource policy 直接授權給特定 session 等情況有例外，細節查官方文件。）

- SCP 與 permission boundary **只能限制，不能授予**。
- **跨帳號**存取需要兩邊都允許：對方的 resource policy 或 trust policy，加上自己這邊的 identity policy。

### Role 的兩份 policy

- **Trust policy：** 誰可以 assume 這個 role。
- **Permission policy：** assume 後能做什麼。

讓第三方 SaaS assume 你的 role 時，要加上 `sts:ExternalId` 條件，防止 **confused deputy**：其他客戶誘使該 SaaS 存取你的帳號。

### 提權路徑

| 權限組合 | 結果 |
|---|---|
| `iam:PassRole` + `ec2:RunInstances` | 啟動帶有高權限 role 的機器 |
| `iam:PassRole` + 建立並執行 Lambda | 以高權限 role 執行程式碼 |
| `iam:CreatePolicyVersion` | 改寫自己擁有的 policy |
| `iam:UpdateAssumeRolePolicy` | 讓自己可以 assume 其他 role |

`iam:PassRole` 應限制到特定 role ARN，並用 `iam:PassedToService` 限制服務。

## 5. 可用性計算

**串聯（全部都要正常）：** 相乘

```text
0.999 × 0.999 × 0.999 = 0.997 → 約 99.7%
```

**並聯（任一個正常即可）：** 1 減去全部失敗的機率

```text
1 − (1 − 0.99)² = 0.9999 → 99.99%
```

並聯公式假設故障**彼此獨立**，實際上常不成立：同一次錯誤部署、同一份設定、同一個 DNS 或憑證都會同時影響兩邊。所以分批部署與隔離設定，和增加副本一樣重要。

**容量餘裕：** N 個 AZ 壞 1 個時，每個 AZ 平時的使用率上限：

```text
(N − 1) / N → 2 個 AZ 50%，3 個 AZ 約 66%
```

不要依賴故障當下才擴容。其他客戶也在同時擴容，容量可能不足。

## 6. 故障隔離模式

| 模式 | 解決 |
|---|---|
| Timeout | 避免無限等待、耗盡 thread/connection |
| Retry + backoff + jitter | 暫時性錯誤，且不同步重試 |
| Circuit breaker | 停止呼叫已故障的服務，讓它恢復 |
| Bulkhead | 分開 pool，避免一個依賴拖垮全部 |
| Load shedding | 超載時快速拒絕，保住核心流量 |
| Queue | 吸收尖峰；要監控積壓年齡 |
| Graceful degradation | 次要功能失敗時仍保留主要功能 |

Queue 只是延後工作。若平均進入速度大於處理速度，積壓會無限成長。

## 7. 災難復原

```text
上次可用備份 ←—— RPO ——→ 故障 ←—— RTO ——→ 恢復服務
```

RTO 要包含**全部**時間：發現、決策、還原資料、重建環境、切換 DNS、驗證。還原 2 TB 資料可能就要數小時，只有實測才知道。

| 資料複寫 | RPO | 代價 |
|---|---|---|
| Synchronous | 接近 0 | 增加寫入延遲，距離受限 |
| Asynchronous | 複寫延遲 | Failover 可能遺失最後的寫入 |
| Snapshot | 備份間隔 | 成本最低 |

**備份原則 3-2-1：** 3 份資料、2 種儲存、1 份異地。現在應再加上 1 份**不可變或離線**，以防勒索軟體。

備份必須和正式環境有不同的管理權限。能刪除 prod 的角色，不應能刪除備份。

Replication、Multi-AZ 都不是備份，它們會忠實複製誤刪與資料損壞。

## 8. 資料庫擴展

| 問題 | 手段 | 代價 |
|---|---|---|
| 慢查詢 | 索引、改寫查詢 | 索引拖慢寫入 |
| 連線太多 | Connection pooler | Transaction mode 限制部分 session 功能 |
| 讀取太多 | Read replica | Replication lag，可能讀到舊資料 |
| 重複讀取 | Cache | 失效與一致性 |
| 寫入太多 | 垂直擴展、分片 | 分片使跨片查詢與交易困難 |

**Read-your-writes 問題：** 使用者更新資料後立刻從 replica 讀取，看到舊值。解法是寫入後短時間讀 primary，或依 replication 位置判斷。

### Cache

Cache-aside：先查 cache，沒有再查 DB 並寫回。常見問題：

- **Stampede：** 熱門 key 過期，大量請求同時打 DB。用 request coalescing、TTL 加 jitter。
- **Penetration：** 一直查不存在的 key。短時間快取「不存在」的結果。
- **Cache 全部消失：** DB 能否承受 0% hit rate？若不能，cache 其實是必要依賴，要以同等可用性設計。

## 9. 成本

帳單主要由運算、儲存、**流量**組成。流量最常被忽略：跨 AZ、NAT 處理、跨 region、出網際網路。

優化順序：先刪除閒置 → right-sizing → 自動擴縮 → 最後才買 commitment。順序反過來會把浪費鎖定一到三年。

Spot instance 適合可中斷的工作（CI、批次）。資料庫與單副本服務不適合。

## 10. 多帳號基礎

```text
Organization
├─ management（只管理組織，不放 workload）
├─ security（GuardDuty、Security Hub）
├─ log-archive（不可變 log）
├─ network（共用連線）
└─ workloads：dev / staging / prod
```

常見 SCP 護欄：禁止離開組織、禁止關閉 CloudTrail、限制可用 region、禁止建立 IAM user access key。

SCP 不影響 management account，這是它不應該放 workload 的主要原因之一。

## Lab

**Lab A：可用性計算**

```bash
python3 - <<'PY'
from math import prod
serial = prod([0.9999, 0.999, 0.9995])   # LB、app、DB
print(f"serial   {serial:.4%}  down {(1-serial)*30*24*60:.1f} min/30d")
parallel = 1 - (1 - 0.99) ** 2
print(f"parallel {parallel:.4%}  down {(1-parallel)*30*24*60:.1f} min/30d")
PY
```

修改數字，找出哪個元件對整體影響最大。

**Lab B：紙上設計**

為一個台灣電商設計架構：平時 200 RPS、活動時 3,000 RPS，RPO 5 分鐘、RTO 1 小時。交付：

1. VPC 與 subnet 規劃。
2. SG 引用關係。
3. 單一 AZ 故障時的行為與容量。
4. 備份、還原與演練方式。
5. 最大的三個風險，以及你選擇接受哪一個。

**Lab C：IAM 判斷**

一個 role 的 identity policy 允許 `s3:*`，permission boundary 只允許 `s3:GetObject`，SCP 允許全部。判斷 `GetObject`、`PutObject`、`ec2:RunInstances` 的結果並說明原因。

答案：依序為允許、拒絕（boundary 未允許）、拒絕（identity 與 boundary 都未允許）。

## 自我測驗

1. Public subnet 中的 instance 沒有 public IP，能否經 IGW 上網？
2. A–B 與 B–C 有 peering，A 能否到 C？
3. NACL 只開 inbound 443，為何連線 timeout？
4. SCP 允許 `s3:*`，沒有其他 policy，能存取 S3 嗎？
5. `iam:PassRole` 為何危險？
6. `sts:ExternalId` 防止什麼？
7. 兩個 99% 副本並聯，理論可用性多少？為何實際較低？
8. 三個 AZ，要承受一個故障，平時使用率上限？
9. Multi-AZ 資料庫為何不能取代備份？
10. 更新後立刻讀到舊資料，可能原因？
11. 為何不應先買 commitment 再做 right-sizing？

## 詳解

<details>
<summary>展開答案</summary>

1. 不行。IPv4 需要 public IP 或經由 NAT Gateway。
2. 不行，peering 不可遞移。
3. NACL 是 stateless，回應流量需要 outbound ephemeral ports 規則。
4. 不能。SCP 只設定上限，不授予權限。
5. 可以把高權限 role 交給自己能控制的運算資源，間接取得該權限。
6. Confused deputy：第三方服務被其他客戶利用來存取你的帳號。
7. 99.99%。同一份部署、設定、依賴會造成同時故障，並非彼此獨立。
8. 約 66%。
9. 誤刪、程式錯誤、勒索加密都會同步到 standby。
10. 從有延遲的 read replica 或過期的 cache 讀取。
11. 會以過大的規格鎖定長期費用。

</details>

## 通過標準

- 能規劃三 AZ VPC 並說明每個 subnet 的路由。
- 能逐步判斷 IAM request 的結果。
- 能計算可用性並說明公式的限制。
- 能為指定的 RPO/RTO 選擇方案並說明代價。
