# 23. 可觀測性、SLO 與事故管理

預估時間：4.5 小時

對應題目：O1–O10、I12、X1、X2

## 學習目標

- 正確選擇 metric 類型並讀懂基本 PromQL。
- 估算 cardinality，避免監控系統被壓垮。
- 計算 error budget 與 burn rate，設計多時間窗告警。
- 說明 retry 放大、佇列與連線數的數學。
- 掌握事故指揮與 postmortem 的作法。

## 1. Metric 類型

| 類型 | 特性 | 例子 | 查詢方式 |
|---|---|---|---|
| Counter | 只增加，重啟歸零 | `http_requests_total` | 用 `rate()` |
| Gauge | 可增可減 | 記憶體用量、佇列長度 | 直接看或 `avg_over_time()` |
| Histogram | 分桶計數 | Request duration | `histogram_quantile()` |
| Summary | Client 端算好的 quantile | — | 無法跨 instance 合併 |

直接畫 counter 只會看到一條往上的線，沒有意義。`rate()` 會處理重啟歸零。

順序很重要：**先 `rate()` 再 `sum()`**。先加總會破壞 counter reset 的偵測。

```promql
sum by (service) (rate(http_requests_total[5m]))
```

## 2. Percentile 的陷阱

- **平均值掩蓋問題：** 99 個 request 是 10ms、1 個是 5s，平均約 60ms，看起來正常。
- **Percentile 不能平均：** 10 台機器各自的 P99 取平均，不是整體的 P99。要先合併 histogram bucket 再計算。
- **Bucket 決定精度：** SLO 門檻是 300ms，就要有 300ms 的 bucket 邊界。
- **放大效應：** 一個頁面平行呼叫 100 個後端，每個有 1% 機率變慢，頁面變慢的機率是 `1 − 0.99^100 ≈ 63%`。

## 3. Cardinality

時間序列數量是各 label 可能值的**乘積**：

```text
method(5) × status(10) × endpoint(50) × pod(20) = 50,000
再加 user_id(100,000)                          = 50 億
```

不應放進 label：user ID、request ID、email、含 ID 的完整 URL、錯誤訊息全文。URL 應使用 route 範本，例如 `/orders/{id}`。

Kubernetes 每次部署都會產生新的 Pod 名稱，頻繁部署會持續增加序列（churn）。

## 4. Log

- 使用結構化格式（JSON），固定欄位：timestamp、level、service、trace_id。
- 時間使用 UTC 並包含時區。
- **不要記錄**密碼、token、完整卡號、個資。Log 的存取權通常比資料庫寬鬆。
- 外部輸入要編碼，避免 log injection 偽造紀錄。
- 依用途設定保留期限：除錯用較短，稽核用較長且不可變。

## 5. Trace

Trace 由多個 span 組成，靠 context 傳遞串接。W3C 標準 header：

```text
traceparent: 00-<trace-id>-<parent-id>-<flags>
```

任何一個服務沒有轉送 header，trace 就會斷掉。經過 message queue 時要放進訊息 metadata。

| 取樣 | 優點 | 缺點 |
|---|---|---|
| Head-based | 簡單、便宜 | 開始時就決定，可能漏掉錯誤 |
| Tail-based | 可保留錯誤與慢請求 | 需要暫存完整 trace，成本較高 |

## 6. SLI 與 SLO

SLI 建議寫成比例：

```text
SLI = 好的事件 / 有效事件
```

例：「30 天內，99.9% 的 checkout request 在 500ms 內回傳非 5xx」。

制定步驟：

1. 找出關鍵使用者旅程。
2. 選擇最接近使用者的量測點，例如 LB，而不是應用內部（應用掛掉時無法回報自己的錯誤）。
3. 依歷史表現與業務需求訂目標。
4. 事先約定 budget 用完時的行動，否則 SLO 只是報表。

4xx 通常不計入失敗，但要監控突增。部署錯誤也可能造成大量 401 或 404。

## 7. Error budget 與 burn rate

```text
Error budget = 1 − SLO
Burn rate    = 實際錯誤率 / (1 − SLO)
```

Burn rate 1 代表剛好在期限結束時用完。SLO 99.9% 時：

| 錯誤率 | Burn rate | 30 天 budget 用完時間 |
|---:|---:|---|
| 0.1% | 1 | 30 天 |
| 1% | 10 | 3 天 |
| 10% | 100 | 7.2 小時 |
| 100% | 1000 | 43 分鐘 |

「1 小時用掉 2% budget」對應的 burn rate：

```text
0.02 × (30 × 24 小時) / 1 小時 = 14.4
```

常用組合：

| 消耗 | 長時間窗 | 短時間窗 | Burn rate | 動作 |
|---:|---|---|---:|---|
| 2% | 1 小時 | 5 分鐘 | 14.4 | 立即呼叫 |
| 5% | 6 小時 | 30 分鐘 | 6 | 立即呼叫 |
| 10% | 3 天 | 6 小時 | 1 | 開 ticket |

長窗確保問題夠嚴重，短窗確保問題**仍在發生**，恢復後告警能很快解除。

```yaml
groups:
  - name: checkout-slo
    rules:
      - alert: CheckoutFastBurn
        expr: |
          (
            sum(rate(http_requests_total{service="checkout",status=~"5.."}[1h]))
              / sum(rate(http_requests_total{service="checkout"}[1h])) > 14.4 * 0.001
          )
          and
          (
            sum(rate(http_requests_total{service="checkout",status=~"5.."}[5m]))
              / sum(rate(http_requests_total{service="checkout"}[5m])) > 14.4 * 0.001
          )
        labels:
          severity: page
        annotations:
          summary: "Checkout is burning its error budget too fast"
          runbook_url: "https://runbooks.example.com/checkout-errors"
```

低流量服務不適合直接套用：每小時只有 10 個 request 時，1 個失敗就是 10%。可加長時間窗、加入最低流量條件，或使用 synthetic check。

## 8. 必要的數學

### Little's Law

```text
同時進行中的請求 L = 到達率 λ × 平均處理時間 W
```

200 RPS、每個 0.1 秒 → 同時 20 個。若 DB 變慢使處理時間變成 2 秒 → 同時 **400** 個。

流量完全沒變，connection pool 卻耗盡了。這就是「CPU 正常但服務掛了」的常見機制。

### Retry 放大

三層服務各自最多嘗試 3 次，最底層最壞收到 `3³ = 27` 倍流量。因此只在一層重試，並用 retry budget 限制重試占比（例如不超過 10%）。

Jitter 避免所有 client 在同一時間重試：

```text
sleep = random(0, min(cap, base × 2^attempt))
```

### 使用率與延遲

以最簡單的佇列模型（M/M/1）估計，回應時間約為 `服務時間 / (1 − 使用率)`：

| 使用率 | 回應時間倍數 |
|---:|---:|
| 50% | 2 倍 |
| 80% | 5 倍 |
| 90% | 10 倍 |
| 95% | 20 倍 |

真實系統不完全符合，但趨勢一致：接近滿載時延遲會急遽上升，所以不能以 95% 使用率為目標。

## 9. 事故管理

| 角色 | 職責 |
|---|---|
| Incident commander | 掌握全局、分派、決策；**不親自除錯** |
| Operations | 執行調查與修復 |
| Communications | 對內對外更新 |
| Scribe | 記錄時間線 |

嚴重度範例：

| 等級 | 條件 | 回應 |
|---|---|---|
| SEV1 | 核心功能全面中斷、資料遺失或外洩 | 立即，全天候 |
| SEV2 | 重要功能降級、部分使用者受影響 | 立即 |
| SEV3 | 輕微影響，有替代方式 | 上班時間 |

不確定時先宣告較高等級，之後可以降級。

更新訊息範本：

```text
[時間 UTC] 狀態：調查中 / 已找到原因 / 緩解中 / 已恢復
影響：約 20% 使用者無法結帳
目前動作：正在 rollback 14:02 的部署
下次更新：15 分鐘後
```

## 10. Postmortem

「五個為什麼」容易收斂到單一原因或某個人。實際事故通常是多個條件同時成立，建議分開問：

1. **觸發：** 什麼事件引發？
2. **條件：** 哪些既有弱點讓它成為事故？
3. **偵測：** 為何沒有更早發現？
4. **恢復：** 什麼拖慢了恢復？
5. **範圍：** 為何影響這麼大？

改善項目的強度，由強到弱：

```text
消除危險 > 自動防護 > 自動偵測 > 檢查清單 > 訓練與提醒
```

如果全部項目都落在最弱的兩類，事故很可能重演。

## 11. DORA 指標

| 指標 | 分組 |
|---|---|
| Change lead time | Throughput |
| Deployment frequency | Throughput |
| Failed deployment recovery time | Throughput |
| Change fail rate | Instability |
| Deployment rework rate | Instability |

較舊的資料寫四項指標並使用 MTTR，現行定義只計算**由部署造成**的失敗，不含資料中心斷電等外部事件。

## Lab

**Lab A：Burn rate 計算機**

```bash
python3 - <<'PY'
slo, days = 0.999, 30
budget = 1 - slo
print(f"budget = {budget*days*24*60:.1f} min of full outage")
for err in (0.001, 0.005, 0.01, 0.0144, 0.1, 1.0):
    burn = err / budget
    print(f"error {err:7.2%}  burn {burn:7.1f}  exhausted in {days*24/burn:8.2f} h")
PY
```

改成 99.5% 與 99.99%，說明告警反應時間需求如何改變。

**Lab B：Percentile 不能平均**

```bash
python3 - <<'PY'
import random
random.seed(1)
def p99(xs): return sorted(xs)[int(len(xs)*0.99)-1]
busy  = [random.gauss(50, 5)   for _ in range(10000)]
quiet = [random.gauss(900, 50) for _ in range(100)]
print("average of p99:", round((p99(busy)+p99(quiet))/2))
print("true p99      :", round(p99(busy+quiet)))
PY
```

說明兩個數字為何差這麼多。

**Lab C：撰寫 postmortem**

選第 15 章的一個 case 或你的工作經驗，依第 10 節的五個問題撰寫，並為每個改善項目標示強度。

## 自我測驗

1. 為何要先 `rate()` 再 `sum()`？
2. 為何不能平均多台機器的 P99？
3. `user_id` 為何不應是 metric label？
4. SLI 為何適合在 LB 量測，而不是只在應用內？
5. SLO 99.9%、錯誤率 0.5%，burn rate 多少？30 天 budget 多久用完？
6. 多時間窗中短窗的用途？
7. 100 RPS、處理時間從 50ms 變成 3 秒，並行數如何變化？
8. 兩層服務各最多嘗試 4 次，最壞放大幾倍？
9. Incident commander 為何不應親自除錯？
10. 「加強教育訓練」為何是較弱的改善項目？

## 詳解

<details>
<summary>展開答案</summary>

1. `rate()` 要在單一序列上偵測 counter reset，先加總會讓重啟看起來像下降。
2. Percentile 不可加總平均，要合併原始分布或 histogram bucket。
3. 序列數會乘上使用者數，造成記憶體與查詢成本爆炸。
4. 應用當機或連線失敗時，自己無法回報錯誤，LB 仍看得到。
5. 0.5% / 0.1% = 5，30 / 5 = 6 天。
6. 確認問題仍在發生，並讓告警在恢復後快速解除。
7. 從 5 個增加到 300 個。
8. 4² = 16 倍。
9. 陷入細節就會失去全局，影響決策、協調與溝通。
10. 依賴人記得，不會改變系統條件；應優先採用消除風險或自動防護。

</details>

## 通過標準

- 能徒手計算 error budget 與 burn rate。
- 能找出一個 metric 設計的 cardinality 問題。
- 能用 Little's Law 解釋 connection pool 耗盡。
- 能寫出含可驗證改善項目的 postmortem。
