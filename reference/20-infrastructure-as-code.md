# 20. Infrastructure as Code：Terraform、State 與變更安全

預估時間：5 小時

對應題目：I1–I6

## 學習目標

- 說明 Terraform 如何由設定、state、真實資源計算 plan。
- 判讀 plan，分辨安全變更與破壞性變更。
- 實際重現 `count` 位移，並用 `for_each`、`moved` 解決。
- 設計 state 的切分、鎖定與存取控制。

Lab 使用內建的 `terraform_data`，不需要雲端帳號，不產生費用。OpenTofu 使用者可將 `terraform` 換成 `tofu`。

## 1. 宣告式與命令式

- **命令式：** 描述步驟。「建立三台機器」執行兩次會得到六台。
- **宣告式：** 描述結果。「應該有三台機器」執行兩次仍是三台。

重複執行結果相同，稱為 **idempotent**。這是自動化可以安全重跑的前提。

| | Terraform | Ansible |
|---|---|---|
| 主要用途 | 建立與管理雲端資源 | 設定主機內容 |
| State | 有 | 通常沒有，執行時檢查現況 |
| 刪除資源 | 從設定移除即可 | 要明確寫 `state: absent` |

Ansible 的 `shell`、`command` module 預設不是 idempotent，要用 `creates` 或 `changed_when` 等處理，優先使用專用 module。

## 2. Plan 如何產生

```text
設定（.tf） ─┐
State       ─┼→ 差異 → Plan → Apply → 更新 state
真實資源    ─┘（refresh 讀取）
```

State 存在的理由：

1. **對應：** 設定中的 `aws_instance.web` 是雲端上的哪個 ID。
2. **刪除：** 設定已移除的資源，只有 state 記得它存在過。
3. **依賴與屬性：** 記錄銷毀順序與已知屬性。

資源之間的引用形成 dependency graph，Terraform 據此決定順序並平行處理。引用屬性會自動產生依賴，`depends_on` 只用於無法從引用看出的隱藏依賴。

## 3. 判讀 Plan

| 符號 | 意義 | 風險 |
|---|---|---|
| `+` | 建立 | 低 |
| `~` | 原地更新 | 中，可能重啟 |
| `-` | 刪除 | 高 |
| `-/+` | 先刪除再建立 | 很高，有中斷 |
| `+/-` | 先建立再刪除 | 高，注意名稱衝突 |

審查 plan 時：

1. 先看最後的 `Plan: X to add, Y to change, Z to destroy`。
2. Destroy 不是 0 時，逐一確認。
3. 尋找 `# forces replacement`，了解哪個屬性造成替換。
4. `(known after apply)` 代表目前無法判斷結果。

Plan 正常不代表 apply 會成功：權限、配額、名稱重複、API 限制都可能在 apply 才出現。

**Apply 沒有交易性。** 中途失敗時，已完成的部分會留下並寫入 state。處理方式是修正後再次 plan，而不是手動刪除資源。

## 4. State 管理

```hcl
terraform {
  required_version = ">= 1.11"
  backend "s3" {
    bucket       = "example-tfstate"
    key          = "prod/network/terraform.tfstate"
    region       = "ap-northeast-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

`use_lockfile` 預設為 `false`，不設定就**沒有鎖定**。執行角色還需要對 `.tflock` 物件有讀、寫、刪除權限。

必要控制：

- **版本控制：** Bucket versioning 是 state 損壞時的復原方式。
- **存取：** 能讀 state 等於能讀其中的密碼；能寫 state 等於能影響下一次 apply。
- **切分：** 依變更頻率與 blast radius 分開。

```text
network/   很少變更，影響全部
data/      很少變更，不可遺失
platform/  偶爾變更
apps/      經常變更
```

切得太大：plan 慢、鎖定互相等待、一次錯誤影響全部。切得太細：跨 state 依賴難以管理。

### State 中的 secret

Resource 的多數屬性會以明文寫進 state，包含產生的密碼。`sensitive = true` 只影響畫面輸出。

處理方式，依優先順序：

1. 讓雲端服務自行產生並管理密碼，Terraform 不接觸。
2. 使用 ephemeral resource 與 write-only argument（需 provider 支援）。
3. 無法避免時，嚴格保護 state。

## 5. count、for_each 與資源位址

Terraform 以**位址**識別資源，位址改變就等於舊的刪除、新的建立。

```text
count    → server[0]、server[1]、server[2]
for_each → server["a"]、server["b"]、server["c"]
```

從 list 移除第一個元素，`count` 之後所有索引都會前移。`for_each` 用 key 識別，只影響被移除的那個。

`count` 適合「有或沒有」的開關：`count = var.enabled ? 1 : 0`。

重新命名或搬進 module 也會改變位址，用 `moved` 告知：

```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
```

相較於 `terraform state mv`，`moved` 會留在程式碼中、經過審查，且所有環境都會套用。

## 6. 防止破壞性變更

| 層次 | 控制 |
|---|---|
| Terraform | `lifecycle { prevent_destroy = true }` |
| 雲端 | Deletion protection、備份保留 |
| CI | Policy 檢查 plan JSON，刪除有狀態資源需額外核准 |
| IAM | Pipeline role 沒有刪除 DB 的權限 |

`prevent_destroy` 寫在 resource block 內，**整個 block 被刪掉時保護也跟著消失**，所以需要多層。

`ignore_changes` 讓 Terraform 忽略特定屬性，適用於由 autoscaler 管理的數量。過度使用會讓 drift 看不見。

想停止管理但保留真實資源時，用 `removed` block 並設定 `destroy = false`。

## 7. Drift

```bash
terraform plan -detailed-exitcode   # 0 無差異，1 錯誤，2 有差異
terraform plan -refresh-only        # 只看真實資源與 state 的差異
```

Drift 是**未受管控變更**的訊號。流程：偵測 → 查 audit log 找出誰與原因 → 決定寫回或還原 → 修補允許它發生的權限。

Terraform 只知道 state 中的資源。有人手動新建的資源不會出現在 plan 中，需要 AWS Config 或資產盤點工具。

## 8. Import 既有資源

```hcl
import {
  to = aws_s3_bucket.logs
  id = "example-logs"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

完成標準是 plan 只顯示 import，**沒有 change 或 destroy**。產生的設定通常要整理，移除預設值並改為引用。

## 9. Module 設計

- 一個 module 解決一個清楚的問題，隱藏組織標準（加密、tag、log）。
- 變數提供安全的預設值，並用 `validation` 提早擋下錯誤。
- 引用時固定版本，升級是明確的變更。
- 不要只是包一層把所有參數原樣傳入，那只增加維護成本。

`.terraform.lock.hcl` 要 commit，它鎖定 provider 版本與 checksum，也是供應鏈保護的一部分。

## 10. 安全的 IaC pipeline

```text
PR    → fmt、validate、lint、安全掃描 → plan（唯讀角色）→ 結果貼到 PR
Merge → 重新 plan → 核准 → apply 已核准的 plan 檔 → 驗證
```

```bash
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform show -json tfplan > plan.json
terraform apply tfplan
```

重點：

- **Apply 已核准的 plan 檔**，避免審查後內容改變。State 若已變動，該 plan 會因過期而被拒絕。
- Plan 檔與 JSON 可能含 secret，不要公開為 artifact。
- **`terraform plan` 不是無害的。** 它會執行 provider 與 external data source，不受信任的 PR 可藉此執行任意程式碼。Plan 角色也必須最小權限。

## Lab

### Lab A：重現 count 位移

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch20" && cd "$COURSE_HOME/ch20"
```

建立 `main.tf`：

```hcl
variable "names" {
  type    = list(string)
  default = ["a", "b", "c"]
}

resource "terraform_data" "by_count" {
  count            = length(var.names)
  triggers_replace = var.names[count.index]
}

resource "terraform_data" "by_key" {
  for_each         = toset(var.names)
  triggers_replace = each.key
}
```

```bash
terraform init
terraform apply -auto-approve
terraform state list
terraform plan -var='names=["b","c"]'
```

先預測再看結果：`by_key` 只刪除 1 個；`by_count` 會**替換 2 個並刪除 1 個**。想像這些是資料庫。

### Lab B：重新命名

把 `by_key` 改名為 `servers`，執行 plan 觀察 3 個刪除與 3 個建立。加入以下內容再 plan，應變成沒有刪除：

```hcl
moved {
  from = terraform_data.by_key
  to   = terraform_data.servers
}
```

### Lab C：prevent_destroy 的限制

```hcl
resource "terraform_data" "db" {
  lifecycle {
    prevent_destroy = true
  }
}
```

Apply 後，先執行 `terraform plan -destroy`，確認被阻擋。接著從 `main.tf` 刪除整個 block 再執行 `terraform plan`，觀察保護消失。

## 自我測驗

1. State 遺失但雲端資源還在，下一次 plan 會顯示什麼？
2. `sensitive = true` 是否會加密 state？
3. 為何從 list 開頭移除一項，用 `count` 很危險？
4. `moved` 相較 `terraform state mv` 的優點？
5. Apply 中途失敗會自動復原嗎？
6. `prevent_destroy` 在什麼情況下無效？
7. 有人在 console 新建一台 VM，`terraform plan` 能發現嗎？
8. 為何要 apply 已儲存的 plan 檔？
9. 為何對不受信任的 PR 執行 `terraform plan` 有風險？
10. S3 backend 沒有設定 `use_lockfile` 或 DynamoDB，會發生什麼？

## 詳解

<details>
<summary>展開答案</summary>

1. 會想重新建立所有資源，因為沒有對應紀錄。應從 bucket versioning 還原 state，或重新 import。
2. 不會，只遮蔽 CLI 輸出。
3. 後續資源的索引全部前移，被視為內容改變，可能逐一替換。
4. 寫在程式碼中，可以審查，並在每個環境自動套用。
5. 不會。已完成的變更保留並記錄在 state，修正後重新 plan/apply。
6. 整個 resource block 從設定中移除，或有人直接在雲端刪除。
7. 不能。Terraform 只比對 state 中管理的資源。
8. 確保執行的內容就是審查過的內容。
9. Plan 會執行 provider 與 external data source，可執行任意程式碼並取得 job 的憑證。
10. 沒有鎖定，兩個同時執行的 apply 可能互相覆蓋 state。

</details>

## 通過標準

- 能從 plan 找出會造成中斷或資料遺失的變更。
- 能重現並修正 `count` 位移。
- 能說明 state 的三個用途與四項保護。
- 能設計 plan 與 apply 權限分離的 pipeline。
