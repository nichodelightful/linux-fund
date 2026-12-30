# 04. IaC、CI/CD 與 GitOps

**為什麼重要：** 這是 DevOps 的日常工作，也是 DevSecOps 落實安全控制的主要位置。面試官會問你**實際做過**的設計與踩過的坑。

**本章重點中的重點：** Terraform state（I2）、plan 出現 destroy（I4）、pipeline 設計（I7）、部署策略（I8）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [20 Infrastructure as Code](./reference/20-infrastructure-as-code.md)、[21 CI/CD、GitOps 與供應鏈](./reference/21-cicd-gitops-and-supply-chain.md)

---

### I1. ⭐⭐ 為什麼要用 IaC？Terraform 和 Ansible 差在哪？

<details>
<summary>解答</summary>

**一句話：** IaC 讓基礎設施可審查、可重現、可稽核、可復原。

- **Terraform/OpenTofu：** 宣告式，用 state 追蹤資源，適合**建立**雲端資源。
- **Ansible：** 以 task 為單位，通常無 state、免 agent，適合**設定**主機內容。

兩者可並用。更現代的做法是 immutable infrastructure：用 Packer 或 container 預先建好 image，更新時直接替換，減少在線上主機改設定。

</details>

### I2. ⭐⭐⭐ Terraform state 是什麼？怎麼管理？

<details>
<summary>解答</summary>

**一句話：** State 記錄設定與真實資源的對應，Terraform 靠它計算差異。

- **放 remote backend**，不要放本機或 Git。
- **加上 locking**，避免兩人同時 apply 損壞 state。S3 backend 用原生 lockfile（`use_lockfile = true`，**預設是關閉的**），舊的 DynamoDB locking 已被標示為 deprecated。
- **加密、開啟版本控制、嚴格限制存取。**
- **依環境和 blast radius 拆分 state**，例如 network、cluster、app 分開。

**資安必答：** State 可能含**明文**的密碼與金鑰。`sensitive = true` 只隱藏 CLI 輸出，不會加密 state。較新的版本可用 ephemeral values 或 write-only arguments 避免寫入。

**追問：state lock 卡住？** 先確認真的沒有人在執行，再用 `terraform force-unlock <ID>`。

</details>

### I3. ⭐⭐⭐ 有人在 console 手動改了設定（drift），怎麼處理？

<details>
<summary>解答</summary>

1. **偵測：** 定期執行 `terraform plan -detailed-exitcode`，exit code 2 代表有差異。
2. **判斷：** 是事故期間的緊急修改，還是未授權的變更？查 CloudTrail 確認是誰、何時、為什麼。
3. **收斂：** 該保留就寫回程式碼；不該保留就 apply 還原。
4. **預防：** 平時 console 唯讀，寫入走 pipeline，保留有稽核的 break-glass 帳號。

**常見錯誤：** 看到 drift 就直接 apply，可能把事故中的救命修改蓋掉。

</details>

### I4. ⭐⭐⭐ `terraform plan` 顯示要刪除並重建正式資料庫，怎麼辦？

<details>
<summary>解答</summary>

**先停下來，不要 apply。** 找到 plan 中標示 `# forces replacement` 的屬性。

| 原因 | 處理 |
|---|---|
| 改了不可變屬性（如名稱、subnet group） | 還原變更，或規劃真正的資料遷移 |
| 重新命名或搬進 module | 用 `moved` block |
| `count` 索引位移 | 改用 `for_each` |
| Provider 升級改變行為 | 鎖定版本，讀 changelog |

**防護：** `prevent_destroy`、雲端 deletion protection、備份，並在 CI 用 policy 擋下對有狀態資源的刪除。

注意 `prevent_destroy` 在整個 resource block 被移除時不會保護，所以雲端端的 deletion protection 不可省略。

**追問：`count` 和 `for_each`？** `count` 用索引識別，刪掉中間一個，後面全部位移。`for_each` 用 key 識別，較穩定。

</details>

### I5. ⭐⭐ 如何把既有資源納入 Terraform？

<details>
<summary>解答</summary>

用 `import` block（1.5 以上）宣告，`terraform plan -generate-config-out=generated.tf` 可產生初稿，整理後反覆 plan，直到**沒有任何變更**才算完成。

分批進行，從低風險資源開始，並先備份 state。

</details>

### I6. ⭐⭐ Terraform 專案怎麼組織多環境？

<details>
<summary>解答</summary>

```text
modules/          可重用、有版本
envs/dev/         各自的 backend 與變數
envs/staging/
envs/prod/        獨立帳號、獨立權限
```

我偏好**每個環境獨立目錄與獨立雲端帳號**，權限與 blast radius 都清楚。CLI workspace 共用同一個 backend 設定，容易選錯環境，不適合用來隔離 prod。

Module 保持小而明確，不要包成有上百個參數的巨型 module。

</details>

### I7. ⭐⭐⭐ 請設計一條安全的 CI/CD pipeline

<details>
<summary>解答</summary>

```text
PR      → lint、unit test、secret scan、SAST、SCA、IaC scan
Merge   → build 一次 → image scan → SBOM → 簽章 → push（記錄 digest）
Staging → 部署同一個 digest → integration test、DAST
Prod    → 核准 → 驗證簽章 → canary → 自動觀察 SLI → 全量或 rollback
```

**關鍵原則：**

- **Build once, promote everywhere：** 各環境部署同一個 digest，不要重新 build。
- **無長期金鑰：** CI 用 OIDC 換短期憑證。
- **權限分離：** 跑 PR 的 job 碰不到 prod 憑證。
- **快速回饋：** 快的檢查放前面，慢的平行或排程執行。
- **可復原：** rollback 要有演練。

**追問：掃描太多拖慢開發？** PR 只做增量掃描，只有高風險且有修補版本的問題才阻擋，完整掃描放在 nightly。

</details>

### I8. ⭐⭐⭐ Rolling、blue-green、canary 怎麼選？

<details>
<summary>解答</summary>

| 策略 | 優點 | 代價 | 適用 |
|---|---|---|---|
| Rolling | 簡單、省資源 | 新舊並存，rollback 較慢 | 一般服務 |
| Blue-green | 切換與回退快 | 短期雙倍資源 | 需要快速回退 |
| Canary | 影響範圍最小 | 需要流量切分與良好指標 | 高流量、高風險 |

**Feature flag** 把「部署」和「發布」分開，可以不重新部署就關閉功能。

**關鍵追問：資料庫怎麼辦？** 不論哪種策略，新舊版本都會同時使用同一個 DB，所以 schema 變更必須向後相容（expand/contract）。這才是 rollback 能否成功的關鍵。

</details>

### I9. ⭐⭐⭐ GitOps 是什麼？和一般 CI/CD 有什麼不同？

<details>
<summary>解答</summary>

**一句話：** Git 是期望狀態的唯一來源，由叢集內的 agent（Argo CD、Flux）主動拉取並持續調和。

| | Push 式 CD | GitOps |
|---|---|---|
| 憑證 | CI 持有叢集權限 | 憑證留在叢集內 |
| Drift | 部署後不管 | 持續偵測並修正 |
| Rollback | 重跑 pipeline | `git revert` |
| 稽核 | 分散在 CI log | Git 歷史 |

**追問：Secret 怎麼處理？** Git 只放引用（External Secrets）或加密內容（SOPS、Sealed Secrets）。

**安全重點：** Git 寫入權等於 prod 部署權，所以 branch protection、CODEOWNERS 和 Argo CD 本身的權限都要嚴格管控。

</details>

### I10. ⭐⭐ Trunk-based 和 Git Flow？

<details>
<summary>解答</summary>

- **Trunk-based：** 短命分支、頻繁合併、搭配 feature flag，適合持續部署。
- **Git Flow：** 長期分支較多，適合需要同時維護多個版本的產品。

長命分支會累積合併衝突並延後整合風險。多數網路服務我會選 trunk-based，前提是有可靠的自動化測試。

</details>

### I11. ⭐⭐ Pipeline 從 5 分鐘變成 40 分鐘，怎麼改善？

<details>
<summary>解答</summary>

**先量測再優化：** 找出最慢的階段，並分清楚是排隊時間還是執行時間。

- 排隊久：增加或自動擴展 runner。
- 依賴下載：以 lockfile 的 hash 作為 cache key。
- Image build：調整 layer 順序、使用 remote cache。
- 測試：平行切分、只測受影響的部分、修掉 flaky test。
- 掃描：全量掃描移到排程。

**安全提醒：** 不受信任的 PR 不應能寫入正式 build 使用的 cache，否則有 cache poisoning 風險。

</details>

### I12. ⭐⭐ DORA metrics 是什麼？

<details>
<summary>解答</summary>

目前的模型是五項指標：

- **交付吞吐量：** 部署頻率、變更前置時間、部署失敗後的恢復時間
- **不穩定性：** 變更失敗率、部署重工率（為處理線上問題而做的非計畫部署比例）

核心觀點是速度與穩定不互斥，小批量變更能同時改善兩者。

很多資料仍寫「四項指標」並把恢復時間（舊稱 MTTR）歸在穩定性，知道這個演變即可。

**注意：** 用來看團隊趨勢，不要用來評比個人，否則數字會被操弄。

</details>
