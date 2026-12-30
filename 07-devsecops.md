# 07. DevSecOps

**為什麼重要：** 面試 DevSecOps 時這是主場。面試一般 DevOps 時，能主動帶出安全考量也很加分。

**本章重點中的重點：** Secret 管理與外洩處理（S3、S4）、供應鏈安全（S6）、CI/CD 安全（S7）、漏洞優先順序（S8）。

**核心心態：** 安全是**風險管理**，不是把所有東西擋下來。好答案會同時提到風險、開發體驗與推行方式。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [24 DevSecOps 實務](./reference/24-devsecops-practice.md)、[21 CI/CD 與供應鏈](./reference/21-cicd-gitops-and-supply-chain.md)、[19 Kubernetes 安全](./reference/19-kubernetes-security-and-operations.md)

---

### S1. ⭐⭐⭐ DevSecOps 是什麼？Shift left 是什麼意思？

<details>
<summary>解答</summary>

**一句話：** 把安全變成開發與維運流程中自動化、共同負責的一部分，而不是上線前的最後一關。

**Shift left** 是提早發現問題，修復成本較低。但只有左移不夠，執行期的偵測與應變同樣重要，因為永遠有未知漏洞。

**成熟的做法是提供 paved road：** 預先做好安全的 base image、pipeline 範本、Terraform module，讓安全的方式同時是最省事的方式。

</details>

### S2. ⭐⭐⭐ SAST、DAST、SCA、IaC scan 差在哪？放在哪個階段？

<details>
<summary>解答</summary>

| 類型 | 檢查什麼 | 階段 | 工具例子 |
|---|---|---|---|
| Secret scan | 外洩的金鑰 | Pre-commit、PR | Gitleaks、TruffleHog |
| SAST | 自己的原始碼 | PR | Semgrep、CodeQL |
| SCA | 第三方依賴的漏洞與授權 | PR、持續 | Dependabot、Grype |
| IaC scan | 雲端與 K8s 設定錯誤 | PR | Checkov、Trivy |
| Image scan | OS 套件與依賴 | Build、registry | Trivy、Grype |
| DAST | 執行中的應用 | Staging | OWASP ZAP |

**取捨：** SAST 能指出程式位置，但誤報較多；DAST 較貼近真實攻擊，但覆蓋不足也較慢。

**常見盲點：** 掃描工具很難找到**商業邏輯與授權漏洞**，仍需要 threat modeling、code review 與滲透測試。

</details>

### S3. ⭐⭐⭐ Secret 該怎麼管理？

<details>
<summary>解答</summary>

依優先順序：

1. **盡量不要有 secret：** 用 workload identity（IRSA、OIDC）取代靜態金鑰。
2. **用動態短期憑證：** 例如 Vault 動態產生 DB 帳號，到期自動失效。
3. **必須是靜態的：** 放進 secret manager，加密、最小權限、稽核、自動輪替。

**傳遞方式：** 優先用檔案掛載（tmpfs）或 runtime 讀取。環境變數方便，但容易經由 crash dump、除錯頁面、子 process 洩漏。

**追問：secret zero 問題？** 「拿 secret 的憑證從哪來？」用平台提供的身分解決，例如 Kubernetes ServiceAccount token 或雲端 instance identity。

**追問：如何不中斷地輪替？** 支援新舊並存：建立新憑證 → 部署使用者 → 確認舊的無人使用 → 撤銷。

</details>

### S4. ⭐⭐⭐ 有人把 AWS key commit 到 GitHub，怎麼辦？

<details>
<summary>解答</summary>

**第一步是撤銷，不是刪 commit。** 公開 repo 的金鑰可能在幾分鐘內就被自動掃描利用。

1. **立即停用金鑰**，並評估對服務的影響。
2. **處理已發出的臨時憑證：** 停用 key 不會讓已經 assume 的 role session 失效，需要另外撤銷。
3. **調查：** 用 CloudTrail 查該 key 的使用紀錄，看是否有新建 IAM user、role、陌生 region 的資源。
4. **清除後門並輪替相關憑證。**
5. **清理 Git 歷史**（`git filter-repo`）。這只是善後，fork、clone、cache 都可能留有副本。
6. **預防：** push protection、pre-commit 掃描、改用 OIDC。

**常見錯誤：** 只說「刪掉再 force push」。這題考的就是你知不知道該先撤銷。

</details>

### S5. ⭐⭐⭐ CI 如何不存長期金鑰就能部署到雲端？

<details>
<summary>解答</summary>

使用 **OIDC federation：** CI 平台簽發代表該 job 的短期 token，雲端驗證後換發臨時憑證。

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:environment:production"
    }
  }
}
```

**關鍵在 `sub` 條件。** 沒限制或寫成過寬的 `repo:*`，其他人的 repo 也可能取得你的 role。應限制到特定 repo 與 branch 或 environment，並搭配 environment 的核准規則。

</details>

### S6. ⭐⭐⭐ 如何保護軟體供應鏈？

<details>
<summary>解答</summary>

| 環節 | 風險 | 控制 |
|---|---|---|
| 原始碼 | 帳號被盜、惡意 commit | MFA、branch protection、必要審查 |
| 依賴 | Typosquatting、套件被植入惡意程式 | Lockfile、內部 proxy、新版本冷卻期 |
| Build | Runner 被入侵 | 隔離的臨時 runner、最小權限、provenance |
| Artifact | 被替換 | 簽章、以 digest 引用 |
| 部署 | 執行未驗證的 image | Admission 驗證簽章與來源 |

**名詞：**

- **SBOM：** 軟體成分清單。爆出新漏洞時能快速查出哪些服務受影響。
- **SLSA：** 供應鏈安全框架，重點是可驗證的 build 來源。
- **Sigstore/cosign：** Artifact 簽章工具，keyless 模式用 OIDC 身分簽章。

**常見錯誤：** 以為有簽章就安全。簽章只證明**來源與完整性**，不代表沒有漏洞；而且只簽不驗等於沒做。

**案例：** SolarWinds（build 系統被入侵）、Log4Shell（不知道自己哪裡有用）、xz-utils（維護者身分被長期滲透）。

</details>

### S7. ⭐⭐⭐ CI/CD pipeline 本身有哪些風險？

<details>
<summary>解答</summary>

**一句話：** Pipeline 有原始碼、secret 和 prod 權限，是高價值目標，應視為正式環境來保護。

- **第三方 action：** Tag 可以被改指向惡意程式碼，應 pin 到完整 commit SHA。2025 年的 `tj-actions/changed-files` 和 2026 年 3 月的 `trivy-action` 都是 tag 被劫持、竊取 CI secret。後者連**安全掃描工具本身**都成了攻擊入口。Pin SHA 也非萬全，因為該 action 內部仍可能用 tag 引用其他 action，所以還要縮小 token 權限並控管 runner 出站流量。
- **不受信任的 PR：** GitHub Actions 的 `pull_request_target` 具有 base repo 的權限，若 checkout 並執行 PR 的程式碼，secret 會外洩。
- **Script injection：** 不要把 PR 標題直接插入 shell，應先放進環境變數再引用。
- **Token 權限過大：** 預設 `permissions: contents: read`，需要時才逐 job 增加。
- **Self-hosted runner：** 不要給公開 repo 使用；用一次性的 runner，避免殘留。
- **Docker-in-Docker 或掛載 docker.sock：** 等同取得 host 的 root 權限。

</details>

### S8. ⭐⭐⭐ 掃描出 2,000 個漏洞，怎麼處理？

<details>
<summary>解答</summary>

**不要只依 CVSS 排序。** CVSS 描述嚴重程度，不等於你環境中的風險。

**優先順序考量：**

1. 是否已被實際利用（CISA KEV）、利用機率（EPSS）
2. 是否對外暴露、程式是否真的會執行到
3. 資產重要性與資料敏感度
4. 有沒有修補版本

**執行：**

- 先更新 base image，常可一次消除大量漏洞。改用 minimal image 也能減少。
- 去除重複，把問題歸到擁有者。
- 訂修補 SLA，例如 KEV 且對外暴露者 48 小時內處理。
- 無法立即修補時，用 WAF、隔離等補償控制，並記錄**有期限**的例外。
- **先止血再清庫存：** 新程式碼不得引入新的高風險漏洞，舊的逐步消化。

**衡量指標：** 看修復時間與 SLA 達成率，不要只看漏洞總數。

</details>

### S9. ⭐⭐⭐ 開發團隊抱怨安全檢查擋住上線，怎麼辦？

<details>
<summary>解答</summary>

這題考溝通與判斷。

1. **先聽並看數據：** 誤報率多少？多花幾分鐘？哪條規則最常擋人？
2. **立即處理：** 確認這次的風險。風險低就給有期限、有紀錄的例外；真的高風險則一起找最快的修法。
3. **改善機制：** 調整規則、只阻擋高信心且高風險的項目、錯誤訊息附修復方式、提早到 IDE 或 PR 回饋。
4. **漸進推行：** 觀察 → 警告 → 阻擋。
5. **明確風險擁有者：** 接受風險是業務主管的決定，安全團隊負責說明清楚。

**扣分：** 「安全政策就是這樣，不能通融」，或反過來「那就先關掉」。

</details>

### S10. ⭐⭐⭐ 什麼是 zero trust？怎麼落實？

<details>
<summary>解答</summary>

**一句話：** 不因為來自內網就信任，每次存取都依身分、裝置與情境驗證並授權。

- **人：** SSO、抗釣魚 MFA（passkey、FIDO2）、裝置狀態檢查、以身分感知代理取代全網段 VPN。
- **服務：** Workload identity、mTLS、服務層授權。
- **網路：** 微分段、default deny、出站控管。
- **持續：** 短期憑證、完整稽核、異常偵測。

**重點：** 它是策略，不是買一套產品。應從最重要的資產與身分系統開始，分階段推行。

</details>

### S11. ⭐⭐ 怎麼做 threat modeling？

<details>
<summary>解答</summary>

回答四個問題：我們在做什麼？可能出什麼錯？要怎麼處理？做得夠好嗎？

做法是畫資料流圖，標出**信任邊界**，用 STRIDE 逐一檢查：

| 威脅 | 對應控制 |
|---|---|
| Spoofing 偽冒身分 | 驗證、MFA |
| Tampering 竄改 | 簽章、完整性檢查 |
| Repudiation 否認 | 稽核紀錄 |
| Information disclosure 洩漏 | 加密、存取控制 |
| Denial of service 阻斷 | 限流、擴展 |
| Elevation of privilege 提權 | 最小權限 |

在**設計階段**做最有價值，產出必須變成可追蹤的工作項目。

</details>

### S12. ⭐⭐ Policy as Code 是什麼？

<details>
<summary>解答</summary>

把規範寫成可版本控制、可測試、可自動執行的程式碼，例如「S3 不得公開」、「image 必須來自內部 registry」。

**多層執行：** PR 階段檢查 IaC（Conftest、Checkov）→ 部署時 admission control（Kyverno、Gatekeeper）→ 執行期持續稽核（AWS Config、CSPM）。

前面的層提供快速回饋，後面的層防止繞過。

**追問：admission webhook 掛掉會怎樣？** 取決於 `failurePolicy`。`Fail` 較安全，但 webhook 故障會阻擋部署；`Ignore` 可用性高，但可能被繞過。安全關鍵規則選 `Fail`，並做高可用、排除系統 namespace。

</details>

### S13. ⭐⭐⭐ 懷疑一個 container 被入侵，怎麼處理？

<details>
<summary>解答</summary>

**不要第一時間刪掉 Pod，** 否則證據會消失。

1. **通報並啟動應變流程。**
2. **隔離：** 用 NetworkPolicy 切斷進出流量；移除 Service selector 對應的 label，讓它不再接流量；`cordon` 該 node。注意部分 CNI 不會中斷既有連線，要實際驗證。
3. **保存證據：** Log、process、網路連線、filesystem、node snapshot、Kubernetes audit log。
4. **判斷範圍：** 它的 ServiceAccount、雲端 role 能做什麼？是否存取過其他 Secret？是否逃逸到 node？
5. **清除：** 撤銷並輪替它能接觸到的所有憑證，從乾淨來源重建。懷疑逃逸就替換整台 node。
6. **修補入口**，否則重建後會再被入侵。
7. **檢討**偵測與防護缺口。

若影響正在快速擴大，止血優先於保存證據，這個取捨要說出來。

</details>

### S14. ⭐⭐ 執行期安全要監控什麼？

<details>
<summary>解答</summary>

- **Container：** 非預期的 shell、寫入執行檔、讀取敏感檔案、連到礦池，用 Falco 或 Tetragon（eBPF）偵測。
- **Kubernetes audit log：** `exec` 進 Pod、讀取 Secret、建立 ClusterRoleBinding。
- **雲端：** root 登入、關閉 CloudTrail、新建 access key、修改 IAM，搭配 GuardDuty。

Log 應集中到獨立帳號，限制刪除，避免攻擊者抹除軌跡。

**重點：** 每個偵測規則都要有對應的處理流程，並定期模擬測試是否真的會觸發。

</details>

### S15. ⭐⭐ Linux 主機 hardening 你會做什麼？

<details>
<summary>解答</summary>

1. **減少攻擊面：** 移除不必要的套件與服務，用 `ss -lntup` 盤點對外 port。
2. **身分：** 禁止 root 直接登入、停用密碼登入、短期憑證或 SSM、`sudo` 最小化。
3. **修補：** 自動安全更新，或定期重建 image。
4. **強制存取控制：** 保持 SELinux/AppArmor 為 enforcing。
5. **網路：** Default deny 的 host firewall。
6. **稽核：** auditd、集中 log、時間同步。
7. **基線與驗證：** 以 CIS Benchmark 為起點，用自動化持續檢查。

**常見錯誤：** 把改 SSH port 當主要防護，那只能減少雜訊。逐條套用 CIS 而不測試，也可能造成服務中斷。

延伸：[SSH、firewall 與安全](./reference/13-packages-ssh-and-security.md)

</details>

### S16. ⭐⭐ Hash、加密、簽章、編碼差在哪？

<details>
<summary>解答</summary>

| | 用途 | 可逆 | 例子 |
|---|---|---|---|
| 編碼 | 格式轉換，**無安全性** | 任何人可逆 | Base64 |
| 加密 | 機密性 | 有金鑰可逆 | AES-GCM |
| Hash | 完整性、指紋 | 不可逆 | SHA-256 |
| 簽章 | 身分與完整性 | 用公鑰驗證 | Ed25519 |

**密碼儲存**要用加 salt 的慢速 hash（Argon2id、bcrypt），不能只用 SHA-256，因為它太快、容易暴力破解。

**追問：KMS 的 envelope encryption？** 用 data key 加密資料，再用 KMS 裡的 master key 加密 data key。大量資料不必送進 KMS，也便於集中控管與稽核。

</details>

### S17. ⭐⭐ 要通過 SOC 2 或 ISO 27001，infra 團隊負責什麼？

<details>
<summary>解答</summary>

常見項目：存取控制與定期審查、變更管理、log 保留、備份還原演練、漏洞管理、事件應變、資產盤點。

**DevSecOps 的做法是自動產生證據：** PR 審查紀錄就是變更管理證據，IaC 就是設定基線，pipeline 紀錄就是測試證據，不必稽核前才臨時截圖。

**記得補一句：** 合規不等於安全，它是最低標準。

</details>
