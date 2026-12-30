# 21. CI/CD、GitOps 與軟體供應鏈安全

預估時間：5.5 小時

對應題目：I7–I12、S2、S5–S7

## 學習目標

- 設計 build once、promote everywhere 的 pipeline。
- 理解部署策略與資料庫 expand/contract。
- 說明 OIDC federation 的 token、claim 與信任條件。
- 找出 GitHub Actions 常見的安全漏洞。
- 區分 SBOM、signature、provenance 各證明什麼。

## 1. 名詞

- **Continuous Integration：** 頻繁合併，每次都自動建置與測試。
- **Continuous Delivery：** 隨時可以部署，上線由人決定。
- **Continuous Deployment：** 通過檢查就自動上線。

## 2. Artifact promotion

```text
commit → build → registry/app@sha256:abc
                    ├→ dev
                    ├→ staging
                    └→ prod      （同一個 digest）
```

每個環境各自重新 build 時，依賴版本、base image、build 工具都可能不同，測試過的就不是上線的。

因此 image 內不能包含環境專屬設定，設定在部署時注入。

## 3. 測試與檢查的位置

| 階段 | 內容 | 目標時間 |
|---|---|---|
| Pre-commit | 格式、secret scan | 數秒 |
| PR | Unit test、SAST、SCA、IaC scan | 10 分鐘內 |
| Merge 後 | Build、image scan、SBOM、簽章 | 數分鐘 |
| Staging | Integration、DAST | 較長 |
| 排程 | 全量掃描、已部署 image 的新漏洞 | 不阻擋開發 |

已部署的 image 沒有改變，但**漏洞資料庫會更新**，所以昨天乾淨的 image 今天可能有新漏洞。只在 build 時掃描是不夠的。

## 4. 部署策略與資料庫

三種策略的比較見題庫 I8。這裡補充最難的部分：資料庫。

不論 rolling、blue-green 或 canary，**新舊程式都會同時使用同一個 schema**。把 `name` 欄位改名為 `full_name` 的安全步驟：

| 步驟 | Schema | 程式 | 可否退回前一步 |
|---|---|---|---|
| 1. Expand | 新增 `full_name`（nullable） | 只用 `name` | 可 |
| 2. 雙寫 | 不變 | 寫兩個欄位，讀 `name` | 可 |
| 3. Backfill | 分批填舊資料 | 同上 | 可 |
| 4. 切換讀取 | 不變 | 寫兩個欄位，讀 `full_name` | 可 |
| 5. 停止舊寫入 | 不變 | 只用 `full_name` | 有限，舊欄位開始過期 |
| 6. Contract | 移除 `name` | 不變 | **不可** |

每一步是獨立部署。Backfill 要分批，避免長時間 lock 與 replication lag。

Schema migration 建議作為獨立步驟，不要放在應用啟動程式碼中，否則多個副本會同時執行。

## 5. Canary 自動判斷

- 比較 canary 與**同時間、同樣數量的 baseline**，不要只和歷史值比。
- 流量太少沒有統計意義。1% 流量只有 50 個 request 時，1 個錯誤就是 2%。
- 同時看錯誤率、latency 與業務指標。
- 事先定義自動終止條件。

## 6. OIDC federation

```text
1. Job 向 CI 平台要求 ID token
2. 平台簽發 JWT，claim 描述是哪個 repo、branch、environment
3. Job 把 JWT 交給雲端 STS
4. STS 以平台公鑰驗證簽章，再比對 trust policy
5. 回傳短期憑證
```

| Claim | 意義 | 必須檢查 |
|---|---|---|
| `iss` | 簽發者 | 是 |
| `aud` | 給誰使用 | 是 |
| `sub` | 哪個 repo 與情境 | **是，最關鍵** |
| `exp` | 期限 | 平台自動 |

常見 `sub` 格式：

```text
repo:my-org/my-repo:ref:refs/heads/main
repo:my-org/my-repo:environment:production
repo:my-org/my-repo:pull_request
```

所有 GitHub 使用者的 token 都由**同一個 issuer** 簽發。如果 trust policy 只驗證 `iss` 與 `aud`，任何人的 repo 都能取得你的 role。

使用 `environment:production` 搭配核准規則，才能讓「需要人員核准」成為取得憑證的前提。

## 7. 較安全的 workflow

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<FULL_COMMIT_SHA>
        with:
          persist-credentials: false
      - run: make test

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-24.04
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@<FULL_COMMIT_SHA>
        with:
          persist-credentials: false
      - run: ./scripts/deploy.sh
```

- 預設唯讀，只有 `deploy` 能要求 OIDC token。
- `persist-credentials: false` 避免 token 留在 git 設定中被後續步驟讀取。
- 測試與部署分開 job，測試執行的第三方程式碼碰不到部署憑證。

## 8. Pipeline 的主要攻擊方式

### Script injection

```yaml
# 不安全：內容在 shell 執行前就被代入
- run: echo "${{ github.event.pull_request.title }}"

# 安全：以環境變數傳遞，shell 視為資料
- env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "$TITLE"
```

PR 標題、branch 名稱、issue 內容、commit 訊息都由外部控制。

### pull_request_target

它在 base repo 的情境執行，具有 secret 與可能的寫入權限。若再 checkout PR 的程式碼並執行 `npm install` 或 `make`，等於把權限交給陌生人。

需要對外部 PR 執行程式碼時，用沒有 secret 的 `pull_request`。

### 可變的 tag

`uses: vendor/action@v1` 的 `v1` 可以被改指到其他 commit。Pin 完整 commit SHA 可避免直接被替換，但仍有限制：

- 被 pin 的 action 內部仍可能以 tag 引用其他 action。
- 第一次 pin 之前沒有審查，只是固定住未知內容。

所以要再搭配最小 token 權限、限制可用 action 清單、控管 runner 出站流量。2026 年 3 月 `trivy-action` 事件中，就有使用者 pin 了 SHA 仍因巢狀引用受影響。

### Cache 與 self-hosted runner

- 低信任的 job 能寫入 cache、高信任的 job 讀取，就可能被植入內容。
- 長駐 runner 會殘留檔案、憑證或惡意 process。使用一次性 runner，且不要用於公開 repo。

## 9. 依賴的風險

| 攻擊 | 說明 | 控制 |
|---|---|---|
| Typosquatting | 名稱相似的惡意套件 | 審查新依賴、允許清單 |
| Dependency confusion | 公開 registry 出現與內部同名的高版本套件 | Scope/namespace、限制來源 |
| 維護者帳號被盜 | 正常套件發布惡意版本 | Lockfile、延遲採用新版本 |
| Install script | 安裝時執行程式碼 | 停用或隔離、限制網路 |

在 CI 使用會嚴格遵守 lockfile 的指令，例如 `npm ci`、`pip install --require-hashes`。

延遲採用新版本要保留例外：重大安全修補必須能快速通過。

## 10. SBOM、簽章、Provenance

| | 回答的問題 | 不能證明 |
|---|---|---|
| SBOM | 裡面有什麼？ | 沒有漏洞、內容完整 |
| Signature | 是誰簽的？有沒有被改？ | 內容安全、build 環境可信 |
| Provenance | 從哪份原始碼、由哪個 builder 產生？ | 原始碼沒有惡意 |

SBOM 常見格式是 SPDX 與 CycloneDX。

**SLSA Build track** 簡化說明：

- **L1：** 有 provenance。
- **L2：** 由託管平台產生並簽章的 provenance。
- **L3：** Build 環境經過強化與隔離，租戶難以偽造 provenance。

**Keyless signing**（Sigstore）：用 OIDC 身分向 Fulcio 取得短期憑證來簽章，並記錄在 Rekor 透明日誌，不必長期保管私鑰。

驗證時必須指定**預期的身分**：

```bash
cosign verify \
  --certificate-identity 'https://github.com/my-org/my-repo/.github/workflows/release.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  registry.example.com/app@sha256:<DIGEST>
```

只確認「有合法簽章」沒有意義，因為任何人都能用自己的身分簽章。

最後要在 admission 階段強制驗證，否則攻擊者只要直接部署未簽章的 image 就能繞過。

## 11. GitOps

四個原則：宣告式、版本化、自動拉取、持續調和。

```text
app repo → CI build → 更新 config repo 的 digest → PR/merge
config repo ← Argo CD/Flux 拉取 → 叢集
```

應用與設定分開 repo，可避免 CI 更新設定時觸發自己，也能分開權限。

實務問題：

- **HPA 與 replicas：** Git 固定 `replicas` 會和 HPA 互相覆蓋。使用 HPA 時從 manifest 移除該欄位。
- **Auto-prune：** 從 Git 刪除檔案會刪除資源，對 namespace、PVC 要加保護。
- **緊急修改：** 直接改叢集會被自動還原，事故流程要說明如何暫停 sync，以及事後補回 Git。
- **Rollback：** `git revert` 只還原 manifest，不會還原資料庫。

## Lab

### Lab A：在本機重現 script injection

CI 的範本代入等同把文字貼進 script。以下在本機模擬：

```bash
TITLE='x"; echo "INJECTED: could read secrets"; echo "'

# 模擬不安全的代入：內容成為程式碼
printf 'echo "%s"\n' "$TITLE" > /tmp/unsafe.sh
bash /tmp/unsafe.sh

# 安全：內容只是資料
printf 'echo "$TITLE"\n' > /tmp/safe.sh
TITLE="$TITLE" bash /tmp/safe.sh
rm -f /tmp/unsafe.sh /tmp/safe.sh
```

第一個會執行注入的 `echo`，第二個原樣印出標題。

### Lab B：審查 workflow

選一個自己的 repo，逐項回答：

1. 哪些 action 使用可變 tag？
2. 每個 job 的 token 權限是否最小？
3. 外部 PR 能否觸發含 secret 的 job？
4. 有無把外部輸入直接放進 `run`？
5. 部署憑證是長期金鑰還是 OIDC？`sub` 限制到哪裡？

### Lab C：設計 migration

把 `orders.amount`（浮點數）改為 `amount_cents`（整數），寫出每次部署的 schema、程式行為與復原方式。

## 自我測驗

1. 為何不應在每個環境重新 build？
2. Image 沒變，為何還要持續掃描？
3. 欄位改名為何不能一次完成？
4. Trust policy 只檢查 `iss` 與 `aud` 有何問題？
5. `pull_request_target` 何時危險？
6. Pin commit SHA 為何仍不是完整防護？
7. 有效簽章是否代表 image 沒有漏洞？
8. 驗證 keyless 簽章時為何必須指定 identity？
9. GitOps 中 HPA 與 `replicas` 為何衝突？
10. `git revert` 能否復原資料庫 migration？

## 詳解

<details>
<summary>展開答案</summary>

1. 產物可能不同，無法保證上線的就是測試過的。
2. 漏洞資料庫會更新，舊 image 可能出現新發現的漏洞。
3. 部署期間新舊程式並存，舊程式仍需要舊欄位，一次改名會讓其中一方失敗，也無法 rollback。
4. 所有使用者的 token 都來自同一 issuer，別人的 repo 也能滿足條件。必須限制 `sub`。
5. Checkout 並執行 PR 提供的程式碼時，外部程式碼會在有權限的情境執行。
6. Action 內部可能以 tag 引用其他 action，而且固定前的內容未必審查過。
7. 不代表。它只證明簽署者身分與內容未被修改。
8. 任何人都能取得合法的簽章憑證，必須確認簽署者是預期的 workflow。
9. HPA 調整副本數後，GitOps 會視為 drift 並改回 Git 中的值。
10. 不能。它只還原設定，schema 與資料需要另外的復原計畫。

</details>

## 通過標準

- 能寫出一個欄位改名的完整部署步驟。
- 能審查 workflow 並指出至少三類風險。
- 能解釋 OIDC 流程與 `sub` 條件的必要性。
- 能說明 SBOM、signature、provenance 的不同用途。
