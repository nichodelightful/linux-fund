# 08. 情境題演練

**為什麼重要：** 中高階面試的勝負通常在這裡。前面章節是知識，這裡是把知識組合起來做判斷。

**練習方式：** 先不看解答，計時 5 分鐘**開口說**，再對照。說得出來才算會。

## 通用回答框架

```text
1. 釐清    影響誰？何時開始？最近有什麼變更？
2. 止血    需要先 rollback、切流或降級嗎？
3. 假設    依層次列出 2–3 個可能，說明為何先查這個
4. 驗證    用什麼指令？看到什麼結果代表什麼？
5. 修復    風險與復原方式？怎麼確認真的好了？
6. 預防    監控、測試、自動化、架構
```

**資訊不足時就問面試官。** 會先釐清問題是優點，不是弱點。

**背景知識：** [15 綜合 Troubleshooting](./reference/15-comprehensive-troubleshooting.md)

---

### X1. ⭐⭐⭐ 部署後 API 出現 20% 的 5xx

<details>
<summary>解答</summary>

**釐清：** 是否和部署時間吻合？集中在特定版本、AZ、endpoint 嗎？

**止血：** 時間吻合就**先 rollback**，不要在線上慢慢除錯。但先確認這次有沒有包含不相容的資料庫變更，否則 rollback 可能更糟。

**為何是 20% 而非 100%？** 這是重要線索：

- 只有部分 Pod 是新版本
- 某個 AZ 或 node 有問題
- 只有某個 endpoint 或特定資料會觸發
- 只在部署期間發生：優雅關閉沒做好

**驗證：** 依 version、pod、endpoint 拆分錯誤率，再看 trace 和 log。

**預防：** Canary 加自動 rollback、補上會抓到此問題的測試。

</details>

### X2. ⭐⭐⭐ 網站間歇性變慢，但 CPU 和記憶體都正常

<details>
<summary>解答</summary>

資源正常代表多半在**等待**某個東西。

1. 看 P50 和 P99。只有 P99 變差，代表影響部分請求。
2. 用 trace 找出時間花在哪一段。
3. 依可能性檢查：
   - DB：慢查詢、lock、connection pool 耗盡
   - 外部 API 變慢，又沒設 timeout
   - CPU throttling（平均值看不出來）
   - GC 停頓
   - DNS 延遲、SNAT port 耗盡
   - Disk I/O 額度用完（burst credit）
4. 找週期性：每小時整點變慢，很可能是 cron 或批次工作。

**預防：** 所有外部呼叫設 timeout，監控 pool 使用率與等待時間。

</details>

### X3. ⭐⭐⭐ Pod 每隔幾小時重啟一次

<details>
<summary>解答</summary>

```bash
kubectl describe pod <pod>      # Last State、Reason、Exit Code
kubectl logs <pod> --previous
```

| 線索 | 方向 |
|---|---|
| `OOMKilled` | 看記憶體曲線：穩定爬升像 leak，突然跳升像大請求 |
| Exit 137，且 Events 有 liveness 失敗 | 應用卡住，或 probe timeout 太短 |
| Exit 1 或其他 | 應用自己的錯誤，看前次 log |
| Pod 名稱改變、狀態 Evicted | Node 資源壓力，不是 container 重啟 |

**止血：** 確認副本數足夠，視情況暫時調高 limit。

**根因：** Leak 要取 heap dump 或 profile 比較，不能永遠靠重啟。

</details>

### X4. ⭐⭐⭐ 同一個 namespace 內，服務 A 突然連不到服務 B

<details>
<summary>解答</summary>

由近到遠：

1. **B 健康嗎？** Pod 是否 Ready。
2. **Endpoint 存在嗎？** `kubectl get endpointslices -l kubernetes.io/service-name=b`
3. **DNS：** 從 A 解析 `b`。失敗就檢查 CoreDNS 與 egress policy。
4. **直連 Pod IP：** 成功但 Service 失敗，問題在 Service 設定或 kube-proxy；兩者都失敗，查 NetworkPolicy、CNI、應用。
5. **Port：** `targetPort` 是否等於應用實際的 port。
6. **只有某些 node 失敗？** 懷疑該 node 的 CNI 或跨 node 網路。

「突然」代表有變更，同步查最近的 NetworkPolicy、label、部署紀錄。

</details>

### X5. ⭐⭐⭐ 收到告警：陌生 region 開了 50 台 GPU instance

<details>
<summary>解答</summary>

**先假設憑證外洩，走資安事件應變。**

1. **通報，**宣告事件。
2. **止血：** 從 CloudTrail 找出是哪個身分，停用 key、撤銷既有 session，用 SCP 封鎖該 region。
3. **保存證據**，再停止 instance。
4. **找持久化後門：** 新的 IAM user、access key、role trust policy、Lambda、修改過的 SG。
5. **判斷範圍：** 挖礦可能只是表面，確認是否有資料被讀取。這會影響法務與通報義務。
6. **找入口：** 金鑰外洩、SSRF、CI 被入侵？
7. **聯絡雲端供應商**，處理費用與濫用問題。
8. **預防：** 移除長期 key、限制可用 region、預算告警、GuardDuty。

**高分關鍵：** 沒有停在「關掉機器」，而是繼續查後門和資料外洩。

</details>

### X6. ⭐⭐⭐ 爆出類似 Log4Shell 的重大漏洞，你怎麼應對？

<details>
<summary>解答</summary>

1. **評估適用性：** 影響哪些版本？觸發條件？是否已被利用？
2. **盤點：** 用 SBOM 查受影響的服務，包括間接依賴和第三方產品。沒有 SBOM 就掃描 registry 與執行中的 image。
3. **排序：** 對外暴露且處理使用者輸入的優先。
4. **立即緩解：** WAF 規則、關閉功能、限制出站流量。說明這些只是爭取時間。
5. **修補：** 更新依賴、重建、走加速但不跳過測試的部署流程。
6. **回溯調查：** 從漏洞公開前開始查是否已被入侵。**修補不會趕走已經進來的攻擊者。**
7. **溝通：** 定期同步進度與剩餘風險。

</details>

### X7. ⭐⭐⭐ 主機磁碟 95%，還在持續上升

<details>
<summary>解答</summary>

```bash
df -hT; df -i
sudo du -xh --max-depth=1 /var | sort -h
sudo lsof +L1
```

1. **估算剩餘時間**，決定先擴容還是先清理。
2. **安全清理：** 已輪替的舊 log、套件 cache、未使用的 image。先確認歸屬，不要刪 DB 檔案或稽核 log。
3. **檔案仍被開啟：** 用 `truncate -s 0 file` 釋放空間（內容會消失，必要時先備份），或讓服務重新開檔。
4. **找原因：** Debug log 沒關、logrotate 失效、流量成長。
5. **預防：** 依成長速度預測並告警（如 `predict_linear`）、log 輪替、集中 log、獨立分割區。

</details>

### X8. ⭐⭐ 接手一個沒有文件、全靠手動部署的系統，前 90 天做什麼？

<details>
<summary>解答</summary>

**先了解與保命，再改善，不要一來就重寫。**

- **0–30 天：** 盤點系統、擁有者、依賴與存取權。確認**備份可還原**、基本監控存在、離職人員權限已移除、憑證到期日已掌握。
- **31–60 天：** 建立 CI/CD，先自動化風險最高或最頻繁的部署；把 secret 移出程式碼；為關鍵系統寫 runbook。
- **61–90 天：** 逐步 import 到 IaC、訂出第一個 SLO、開始漏洞管理。

用事故次數、部署時間、手動工時展示成果，爭取後續資源。

</details>

### X9. ⭐⭐⭐ 設計一個安全的 Kubernetes 平台給 20 個團隊使用

<details>
<summary>解答</summary>

**先問：** 團隊之間信任程度？合規要求？平台團隊人數？

| 面向 | 設計 |
|---|---|
| 隔離 | 依團隊劃分 namespace；prod 獨立叢集；高敏感或不信任的 workload 用專屬 node 或叢集 |
| 身分 | SSO 群組對應 RBAC；workload identity 存取雲端 |
| 資源 | ResourceQuota、LimitRange、成本歸屬 |
| 網路 | Default deny NetworkPolicy、出站管控、統一 Gateway |
| 準入 | Pod Security `restricted`、只允許已簽章的內部 image |
| 交付 | GitOps、標準 pipeline 範本 |
| Secret | 集中式 secret manager |
| 觀測 | 預設就有 metrics、log、trace 與 audit log |

**必提：** Namespace 是**軟隔離**，共用 control plane 和 kernel，不足以隔離互不信任的租戶。

**推行：** 先找 1–2 個團隊試行，讓標準路徑比自己做更省事。

</details>

### X10. ⭐⭐ 主管要求今晚跳過安全檢查上線，你怎麼做？

<details>
<summary>解答</summary>

1. **了解急迫性：** 是修復正在發生的事故，還是商業期限？
2. **看清楚跳過的是什麼：** 誤報、低風險，還是真的可被利用？
3. **提供選項而非只說不：** 縮小發布範圍、用 feature flag 關閉高風險部分、加上 WAF 與加強監控、只對內部開放。
4. **真的要例外：** 由有權限的風險擁有者書面核准，附期限、補償控制與補做檢查的日期。
5. **不可妥協的底線：** 例如已知可被利用、會洩漏客資，就清楚說明後果並往上升級。
6. **事後改善：** 如果常發生，要建立正式的緊急變更流程。

</details>
