# 05. 雲端與系統架構

**為什麼重要：** 考的是取捨能力。答案通常沒有標準解，但必須說得出**為什麼**、**代價**和**怎麼壞**。

以 AWS 為例，GCP 與 Azure 概念相通。

**本章重點中的重點：** VPC 設計（C1）、IAM（C3）、HA 設計（C5）、RTO/RPO（C6）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [22 雲端架構](./reference/22-cloud-architecture.md)

---

### C1. ⭐⭐⭐ 設計一個三層式 Web 服務的 VPC

<details>
<summary>解答</summary>

```text
Internet → CDN/WAF → ALB（public subnet）
                       ↓
                 App（private subnet，跨 3 AZ）
                       ↓
                 DB（data subnet，無對外路由，Multi-AZ）
```

- 只有 LB 放 public subnet，App 和 DB 都沒有 public IP。
- 出站經 NAT Gateway。Zonal NAT Gateway 建議每個 AZ 一個，避免單 AZ 故障影響全部，也省跨 AZ 流量費。
- 用 VPC endpoint 存取 S3、ECR、Secrets Manager，減少走公網和 NAT 費用。
- Security group 互相**引用**：DB 只允許來自 App SG 的連線，不寫死 IP。
- 管理存取用 SSM Session Manager，不開 SSH port。
- 開啟 VPC Flow Logs 供稽核與排查。

**追問：public 和 private subnet 的差別？** 差在 route table。有通往 Internet Gateway 的路由就是 public。

</details>

### C2. ⭐⭐⭐ Security group 和 NACL 差在哪？

<details>
<summary>解答</summary>

| | Security Group | NACL |
|---|---|---|
| 層級 | ENI/instance | Subnet |
| 狀態 | **Stateful**，回程自動允許 | **Stateless**，回程要另外開 |
| 規則 | 只有 allow | allow 和 deny |
| 評估 | 全部規則一起看 | 依編號順序，先符合先生效 |

**常見的坑：** 自訂 NACL 忘了放行 ephemeral ports（通常 1024–65535），造成連線 timeout。

實務上以 SG 為主，NACL 用於 subnet 級的粗略阻擋。

</details>

### C3. ⭐⭐⭐ IAM 怎麼做到最小權限？

<details>
<summary>解答</summary>

- **人：** SSO 加 MFA，用短期 role，不建 IAM user。
- **機器：** 用 instance role、IRSA 或 EKS Pod Identity、CI 用 OIDC，**不使用長期 access key**。
- **範圍：** 限制 action、resource、condition，避免 `*`。
- **護欄：** 用 SCP 設定帳號上限，用 permission boundary 限制被委派建立的 role。
- **持續收斂：** 用 Access Analyzer 和實際使用紀錄移除沒用到的權限。

**評估邏輯：** 預設拒絕；明確 Deny 永遠優先；SCP 與 permission boundary 只設上限，本身不授予權限。

**追問：哪些權限能提權？** `iam:PassRole` 搭配建立運算資源、`iam:CreatePolicyVersion`、`iam:AttachRolePolicy`、修改 trust policy。

</details>

### C4. ⭐⭐ SSRF 和 IMDSv2 有什麼關係？

<details>
<summary>解答</summary>

SSRF 是攻擊者讓你的 server 代為發出請求。如果能打到 `169.254.169.254`，IMDSv1 只要一個 GET 就會交出 role 憑證。

IMDSv2 要求先用 PUT 取得 token，再以 header 帶入，可擋下多數單純的 SSRF。

**完整防護：** 強制 IMDSv2、hop limit 設為 1（阻擋一般 container 網路存取）、role 最小權限、驗證應用程式的目的 URL、控管出站流量。

</details>

### C5. ⭐⭐⭐ 怎麼設計高可用？

<details>
<summary>解答</summary>

**先問需求：** 目標可用性、可接受的資料遺失、預算。不是每個系統都需要 multi-region。

1. **消除單點：** 跨 AZ 部署、LB、DB 自動 failover。
2. **應用無狀態：** Session 放外部儲存。
3. **容量餘裕：** 3 個 AZ 壞 1 個，剩下 2 個要撐住全部流量，因此平時每個 AZ 使用率不宜超過約 66%。
4. **隔離故障：** Timeout、有上限並帶 jitter 的重試、circuit breaker、bulkhead、降級。
5. **演練：** 沒測過的 failover 不能算數。

**計算：** 串聯依賴的可用性相乘。三個 99.9% 的必要依賴，整體約 99.7%。

**Multi-region 的代價：** 資料複寫延遲、一致性與衝突處理、成本、維運複雜度。先把 multi-AZ 做好。

</details>

### C6. ⭐⭐⭐ RTO 和 RPO？災難復原策略怎麼選？

<details>
<summary>解答</summary>

- **RPO：** 最多能遺失多久的資料 → 決定備份或複寫頻率。
- **RTO：** 最多能中斷多久 → 決定復原架構。

| 策略 | RTO/RPO | 成本 |
|---|---|---|
| Backup & restore | 數小時 | 低 |
| Pilot light | 數十分鐘 | 中低 |
| Warm standby | 數分鐘 | 中高 |
| Active-active | 接近零 | 高 |

（時間為概略量級，實際取決於資料量與自動化程度。）

**最重要的一句：** **沒有演練過還原的備份，不算備份。**

**DevSecOps 角度：** 為了防勒索，備份要放在獨立帳號並設為不可變（例如 S3 Object Lock），避免攻擊者取得 prod 權限後連備份一起刪。

**常見錯誤：** 把 replication 當備份。誤刪資料會立刻同步到 replica。

</details>

### C7. ⭐⭐ 為什麼要用多帳號？

<details>
<summary>解答</summary>

帳號是雲端最強的隔離邊界，可限制 blast radius、分離權限與配額、清楚歸屬成本。

常見劃分：management、security、log archive、shared services，以及各環境的 workload 帳號。用 Organizations 與 SCP 統一護欄，log 集中到獨立帳號並限制刪除。

</details>

### C8. ⭐⭐ 雲端費用突然暴增，怎麼查？

<details>
<summary>解答</summary>

1. 用 Cost Explorer 依服務、帳號、region、usage type 找出增加的項目。
2. 對照變更時間：部署、流量、設定。
3. **排除資安事件：** 不常用的 region 出現大量運算資源，可能是憑證外洩被拿去挖礦，要立即走事件應變。

常見的隱形成本：跨 AZ 流量、NAT Gateway 處理費、過量 log、未掛載的 volume、舊 snapshot、閒置 LB。

預防：tagging、預算告警、anomaly detection、right-sizing，穩定用量再買 commitment。

</details>

### C9. ⭐⭐ 資料庫成為瓶頸，怎麼擴展？

<details>
<summary>解答</summary>

依複雜度由低到高：

1. 找出慢查詢，補索引、修 N+1。
2. Connection pool（如 PgBouncer）。
3. Cache，並設計失效策略。
4. 垂直擴展。
5. Read replica，須處理複寫延遲。
6. 分區、分片，最後才考慮。

**追問：cache 大量同時過期？** 稱為 cache stampede。解法是 TTL 加隨機值、request coalescing、先回傳舊值並在背景更新。

</details>

### C10. ⭐⭐ VM、container、serverless 怎麼選？

<details>
<summary>解答</summary>

- **VM：** 需要完整 OS 控制、特殊 kernel、傳統軟體。
- **Container：** 長時間執行的服務、需要可攜性與密度。
- **Serverless：** 事件驅動、流量不規則、不想管理主機；要考慮 cold start、執行時間與並行上限。

穩定的高流量下，serverless 可能比較貴。小團隊沒有平台人力時，託管 container 服務（如 ECS Fargate、Cloud Run）常比自己維運 Kubernetes 更合適。

</details>
