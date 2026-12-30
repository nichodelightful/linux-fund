# 06. 可觀測性、SRE 與事故處理

**為什麼重要：** 能分辨「架過 Prometheus」和「靠監控維持過服務」的人。資深職位幾乎一定會問一次真實事故。

**本章重點中的重點：** SLO 與 error budget（O2）、告警設計（O3）、事故處理（O6）、你的事故故事（O8）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [23 可觀測性與 SRE](./reference/23-observability-and-sre.md)

---

### O1. ⭐⭐⭐ Metrics、logs、traces 各解決什麼問題？

<details>
<summary>解答</summary>

- **Metrics：** 有沒有問題、多嚴重。便宜，適合告警與趨勢。
- **Traces：** 問題在哪個服務或哪一段。
- **Logs：** 具體發生什麼事。

典型流程：metrics 告警 → trace 定位慢的環節 → 用 trace ID 找到相關 log。

**OpenTelemetry** 是蒐集與傳輸的開放標準，避免 instrumentation 綁定單一廠商。

</details>

### O2. ⭐⭐⭐ SLI、SLO、SLA、error budget 是什麼？

<details>
<summary>解答</summary>

- **SLI：** 實際量測值，例如成功請求比例。
- **SLO：** 內部目標，例如 30 天內 99.9% 成功。
- **SLA：** 對客戶的合約，未達成有賠償，通常比 SLO 寬鬆。
- **Error budget：** 1 − SLO，可以「花掉」的失敗額度。

| SLO | 30 天允許完全中斷 |
|---|---|
| 99% | 7.2 小時 |
| 99.9% | 43.2 分鐘 |
| 99.99% | 4.3 分鐘 |

**真正的重點是用來做決策：** 額度充足就加快發布；用完就暫停高風險變更，優先改善穩定性。

**追問：為什麼不訂 100%？** 成本極高，而且使用者自己的網路就不到 100%，感受不出差別。

</details>

### O3. ⭐⭐⭐ 告警太多，大家都麻痺了，怎麼改善？

<details>
<summary>解答</summary>

**原則：** 會吵醒人的告警，必須**緊急、可行動、影響使用者**。

1. 統計告警，找出最吵的和從未採取行動的，刪除或降級為 ticket。
2. 從「原因」改成「**症狀**」告警：告警錯誤率，而不是 CPU 80%。
3. 使用 SLO burn rate 搭配多時間窗。
4. 分組、抑制、去重。
5. 每則告警附 runbook 與負責人。

**Burn rate 例子：** 30 天 SLO 下，burn rate 14.4 持續 1 小時，會消耗 2% 的 budget，適合立即呼叫；緩慢燃燒則開 ticket。

**例外：** 磁碟快滿、憑證將過期這類可預測的問題，值得在影響使用者前先告警。

</details>

### O4. ⭐⭐ RED、USE、四個黃金訊號？

<details>
<summary>解答</summary>

- **RED**（服務）：Rate、Errors、Duration
- **USE**（資源）：Utilization、Saturation、Errors
- **四個黃金訊號：** Latency、Traffic、Errors、Saturation

看 latency 要用 percentile（P95、P99）而非平均，平均會掩蓋最慢的那群使用者。失敗請求的 latency 要分開看，快速失敗會讓數字變漂亮。

</details>

### O5. ⭐⭐ Prometheus 怎麼運作？High cardinality 是什麼？

<details>
<summary>解答</summary>

Prometheus 定期 pull 各 target 的 `/metrics`，存成時間序列，用 PromQL 查詢，由 Alertmanager 處理通知。

```promql
# 5xx 錯誤率
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))

# P99 latency
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

**High cardinality：** 每種 label 組合都是一條獨立序列。把 `user_id`、`request_id` 放進 label，會讓記憶體爆掉。這類資料應放在 log 或 trace。

**追問：如何長期保存與水平擴展？** Thanos、Mimir 或 VictoriaMetrics。

**追問：監控系統自己掛了怎麼知道？** 用持續發送的 heartbeat 告警（dead man's switch）接到外部服務，停止收到就通知。

</details>

### O6. ⭐⭐⭐ 正式環境出事了，你怎麼處理？

<details>
<summary>解答</summary>

1. **確認影響：** 哪些使用者、什麼功能、多嚴重，宣告等級。
2. **分工：** Incident commander 決策、operations 操作、communications 對外更新。小團隊可兼任，但要說清楚。
3. **先止血：** 最近有變更就先 rollback；或切流、擴容、關閉 feature flag、降級。
4. **保留證據：** 重啟前先蒐集 log、dump、時間線。
5. **定期更新**，即使沒有新進展。
6. **確認恢復：** 看使用者端 SLI，不是只看 Pod 綠燈。
7. **事後檢討**並追蹤改善項目。

**最重要的觀念：** 先恢復服務，再找根因。

**例外：** 若懷疑是資安事件，直接重啟或重建可能毀掉證據，要先隔離、保存，並通知資安團隊。

</details>

### O7. ⭐⭐⭐ Blameless postmortem 要寫什麼？

<details>
<summary>解答</summary>

摘要、影響（量化）、時間線、根因與促成因素、如何偵測、哪些有效或無效、改善項目（**負責人、期限、驗證方式**）。

**Blameless 不是沒有責任**，而是假設每個人依當時資訊做了合理判斷，追問系統為什麼允許錯誤發生。

- 不好：「工程師打錯指令。」
- 比較好：「刪除指令可在 prod 直接執行，沒有確認、權限隔離或復原機制。」

**常見錯誤：** 改善項目寫「以後更小心」。應該是可驗證的技術控制。

</details>

### O8. ⭐⭐⭐ 說一次你處理過最嚴重的事故

<details>
<summary>回答架構</summary>

**這題沒有標準答案，但幾乎必問，一定要事先準備。** 準備 2–3 個真實案例，各控制在 3 分鐘內：

```text
情境：系統規模、影響範圍、時間
發現：告警還是客訴？（客訴也要誠實說，並說明後來怎麼補監控）
判斷：當時有哪些假設？用什麼證據排除？
行動：怎麼止血？你個人負責什麼？
結果：多久恢復、影響多少（量化）
改善：做了什麼，讓它不再發生？
反思：重來一次會怎麼做？
```

**扣分項：** 全用「我們」而說不出自己的貢獻、把錯推給別人、只講到重啟就好了。

建議至少一個案例是**你自己造成的**，誠實加上具體改善，比完美故事更有說服力。注意不要透露前公司的機密。

</details>

### O9. ⭐⭐ Retry 為什麼會讓事故更嚴重？

<details>
<summary>解答</summary>

服務變慢 → client timeout 後重試 → 負載更高 → 更慢，形成 **retry storm**。多層服務各重試 3 次會相乘，三層最多可達 27 倍。

**正確做法：**

- Exponential backoff 加 **jitter**
- 設定重試次數上限與 retry budget
- 只在一層重試
- 只重試暫時性錯誤和**冪等**操作
- 搭配 circuit breaker 與 load shedding

</details>

### O10. ⭐⭐ 什麼是 toil？怎麼決定要不要自動化？

<details>
<summary>解答</summary>

Toil 是手動、重複、可自動化、沒有長期價值，且隨服務規模線性成長的工作。

決定時比較「頻率 × 每次時間 × 出錯風險」與開發加維護成本。順序是：能不能消除 → 寫成標準流程 → 半自動 → 全自動或自助平台。

**注意：** 流程本身有問題時，自動化只會更快地產生錯誤。

</details>
