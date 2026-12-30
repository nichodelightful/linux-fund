# 04. 文字處理、Regular Expression 與 Log 分析

預估時間：4 小時

## 學習目標

- 區分 shell glob 與 regular expression。
- 使用 `grep`、`cut`、`sort`、`uniq`、`tr`、`sed`、`awk`。
- 從結構化程度不一的 log 中提取可驗證資訊。
- 避免 `grep | awk | cut` 無目的堆疊與錯誤欄位假設。
- 產生 status、client、latency 的基本報表。

## 1. 先認識資料

建立練習 log：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch04"
printf '%s\n' \
  '2026-07-20T09:00:01Z 10.0.0.11 GET /health 200 12 req-001' \
  '2026-07-20T09:00:02Z 10.0.0.12 GET /api/orders 200 85 req-002' \
  '2026-07-20T09:00:03Z 10.0.0.11 POST /api/orders 500 230 req-003' \
  '2026-07-20T09:00:04Z 10.0.0.13 GET /api/orders 429 18 req-004' \
  '2026-07-20T09:00:05Z 10.0.0.11 GET /api/users 200 45 req-005' \
  '2026-07-20T09:00:06Z 10.0.0.12 GET /not-found 404 9 req-006' \
  '2026-07-20T09:00:07Z 10.0.0.11 POST /api/orders 500 190 req-007' \
  '2026-07-20T09:00:08Z 10.0.0.14 GET /api/orders 200 110 req-008' \
  > "$COURSE_HOME/ch04/access.log"
```

欄位：

```text
timestamp client_ip method path status latency_ms request_id
```

先確認：

```bash
wc -l "$COURSE_HOME/ch04/access.log"
head -n 3 "$COURSE_HOME/ch04/access.log"
file "$COURSE_HOME/ch04/access.log"
```

分析資料前要知道 delimiter、欄位是否固定、encoding、timezone、rotation、缺值與 multiline 規則。若 path 可能包含空白，這種簡單 whitespace split 就不再可靠。

## 2. Glob 不是 Regex

Shell glob：

```bash
ls "$COURSE_HOME/ch04"/*.log
```

Regex：

```bash
grep -E '\.log$' file-list.txt
```

| 目的 | Glob | Regex |
|---|---|---|
| 任意多個字元 | `*` | `.*` |
| 單一任意字元 | `?` | `.` |
| 以 `.log` 結尾 | `*.log` | `\.log$` |

Glob 通常由 shell 展開 pathname；regex 由 `grep`、`sed`、`awk` 等工具解釋文字 pattern。

## 3. Regular expression 基礎

| 語法 | 意義 | 例子 |
|---|---|---|
| `^` | 行首 | `^ERROR` |
| `$` | 行尾 | `done$` |
| `.` | 任意單一字元 | `a.c` |
| `*` | 前一項出現 0 次以上 | `ab*c` |
| `+` | 前一項 1 次以上，ERE | `ab+c` |
| `?` | 前一項 0 或 1 次，ERE | `https?` |
| `[abc]` | 集合中一個字元 | `[Ww]arn` |
| `[^0-9]` | 不在集合中的字元 | non-digit |
| `[[:digit:]]` | POSIX digit class | `[[:digit:]]+` |
| `()` | group，ERE | `(GET|POST)` |
| `|` | alternation，ERE | `200|500` |

使用 `grep -E` 明確啟用 extended regular expression：

```bash
grep -E ' (GET|POST) ' "$COURSE_HOME/ch04/access.log"
grep -E ' 4[0-9]{2} | 5[0-9]{2} ' "$COURSE_HOME/ch04/access.log"
```

Regex 用單引號包住，避免 shell 先解釋 `$`、`*`、backslash。

## 4. `grep`

```bash
grep 'req-003' "$COURSE_HOME/ch04/access.log"
grep -n 'POST' "$COURSE_HOME/ch04/access.log"
grep -v ' /health ' "$COURSE_HOME/ch04/access.log"
grep -i 'get' "$COURSE_HOME/ch04/access.log"
grep -F '/api/orders' "$COURSE_HOME/ch04/access.log"
grep -r --include='*.log' ' 500 ' "$COURSE_HOME/ch04"
```

| Option | 用途 |
|---|---|
| `-n` | 顯示行號 |
| `-i` | 忽略大小寫 |
| `-v` | 選擇不符合的行 |
| `-F` | 固定字串，不解析 regex |
| `-E` | Extended regex |
| `-r` | Recursive |
| `-C 2` | 前後各兩行 context |
| `-c` | 每個 input 的 matching line count |
| `-q` | 不輸出，只用 exit status 表示是否 match |

不要只搜尋 `500` 就認定 status 500，因為 latency、request ID 或 path 也可能包含 500。資料有固定欄位時，使用欄位工具判斷更可靠。

`grep` 常見 exit status：

- `0`：有 match
- `1`：沒有 match，通常不是工具故障
- `2`：發生 error，例如檔案不存在或 regex 無效

## 5. `cut`、`paste`、`tr`

```bash
cut -d' ' -f2 "$COURSE_HOME/ch04/access.log"
cut -c1-20 "$COURSE_HOME/ch04/access.log"
printf 'a,b,c\n' | tr ',' '\t'
printf 'lowercase\n' | tr '[:lower:]' '[:upper:]'
```

`cut -d` 只接受單一字元 delimiter，連續空白可能產生空欄。複雜 CSV 有 quote/newline 規則，不應只用 `cut -d,`，應使用 CSV parser。

`paste` 可水平合併檔案：

```bash
printf 'a\nb\n' > "$COURSE_HOME/ch04/left"
printf '1\n2\n' > "$COURSE_HOME/ch04/right"
paste "$COURSE_HOME/ch04/left" "$COURSE_HOME/ch04/right"
```

## 6. `sort`、`uniq`、`wc`

```bash
awk '{print $2}' "$COURSE_HOME/ch04/access.log" | sort | uniq -c | sort -nr
wc -l -w -c "$COURSE_HOME/ch04/access.log"
```

`uniq` 只合併相鄰重複行，所以統計前通常先 `sort`。常用：

```bash
sort -n        # numeric
sort -r        # reverse
sort -k2,2     # key field 2
sort -t, -k3n  # comma delimiter，以第 3 欄 numeric sort
uniq -c        # count
uniq -d        # 只顯示重複
```

Locale 會影響文字排序與 character class。需要可重現 byte order 時常暫時使用：

```bash
LC_ALL=C sort file
```

## 7. `sed`

`sed` 是 stream editor，預設讀取每行、套用 command、輸出結果，不修改原檔：

```bash
sed 's#/api/orders#/api/v2/orders#' "$COURSE_HOME/ch04/access.log"
sed -n '3,5p' "$COURSE_HOME/ch04/access.log"
sed '/ \/health /d' "$COURSE_HOME/ch04/access.log"
```

- `s/old/new/`：每行替換第一個 match。
- `s/old/new/g`：每行替換所有 match。
- `-n`：關閉預設輸出，搭配 `p`。
- Address 可限制 line number 或 pattern。

使用 `sed -i` 會直接修改檔案，各平台 backup suffix 行為不同。正式檔先建立備份、看 diff，或輸出到新檔：

```bash
sed 's/old/new/g' input > output
```

## 8. `awk`

Awk 以 record 和 field 處理文字：

```bash
awk '{print $2, $5, $6}' "$COURSE_HOME/ch04/access.log"
awk '$5 >= 400 {print}' "$COURSE_HOME/ch04/access.log"
awk '$6 > 100 {print $4, $5, $6}' "$COURSE_HOME/ch04/access.log"
```

常用 built-in：

- `$0`：整個 record
- `$1`...：field
- `NF`：本行 field 數
- `NR`：目前總 record number
- `FNR`：目前 file 內 record number
- `FS`：input field separator
- `OFS`：output field separator

Aggregation：

```bash
awk '{count[$5]++} END {for (s in count) print s, count[s]}' \
  "$COURSE_HOME/ch04/access.log" | sort -k2,2nr
```

平均 latency：

```bash
awk '{sum += $6} END {if (NR) printf "avg=%.2f ms\n", sum / NR}' \
  "$COURSE_HOME/ch04/access.log"
```

依 path 計算 request 數與平均 latency：

```bash
awk '
  {count[$4]++; total[$4] += $6}
  END {
    for (path in count)
      printf "%s count=%d avg=%.2fms\n", path, count[path], total[path] / count[path]
  }
' "$COURSE_HOME/ch04/access.log" | sort
```

## 9. JSON 與 `jq`

現代 log 常用 JSON：

```bash
printf '%s\n' \
  '{"level":"info","status":200,"latency_ms":12,"service":"api"}' \
  '{"level":"error","status":500,"latency_ms":230,"service":"api"}' \
  > "$COURSE_HOME/ch04/app.jsonl"
```

如果有 `jq`：

```bash
jq '.' "$COURSE_HOME/ch04/app.jsonl"
jq 'select(.status >= 500)' "$COURSE_HOME/ch04/app.jsonl"
jq -r '[.service, .status, .latency_ms] | @tsv' "$COURSE_HOME/ch04/app.jsonl"
```

JSON string 可能含空白、escaped quote、nested object，不能可靠地用 `grep | cut` 當通用 parser。

## 10. 大型 Log 的處理原則

- 先限制時間、service、request ID、host，不要把全部資料拉回本機。
- Streaming tools 通常比整份載入 editor 更節省 memory。
- 避免在 busy production disk 執行多次 full scan 與 sort。
- `sort` 可能使用大量 memory/temp disk，確認空間與優先級。
- Log rotation 後 filename、inode 可能改變；`tail -f` 與 `tail -F` 行為不同。
- Timezone 要統一，跨系統關聯最好使用 UTC 與 request/trace ID。
- 不要把 password、token、authorization header 寫入或貼出 log。

## 11. Lab：產生服務報表

使用 `access.log` 完成：

1. 精確計算 status 500 數量。
2. 計算各 status 的數量，由多至少排序。
3. 找出 request 最多的 client IP。
4. 列出 latency 大於 100 ms 的 timestamp、path、status、latency。
5. 計算整體平均 latency。
6. 計算 `/api/orders` 的平均 latency。
7. 排除 `/health` 後，將 status >= 400 的行存成 `errors.log`。
8. 驗證 `errors.log` 行數，並保留產生命令到筆記。
9. 選做：輸出 CSV header `status,count` 與各 status 統計。

## 自我測驗

1. `*.log` 和 `.*\.log$` 分別是哪種 pattern？
2. Regex 中 `^`、`$`、`.` 各代表什麼？
3. 為何固定字串搜尋可使用 `grep -F`？
4. `grep` exit 1 一定是 command 壞掉嗎？
5. `uniq -c` 前為何常先 `sort`？
6. 為何 `cut -d,` 不適合所有 CSV？
7. `sed` 預設會直接修改 input file 嗎？
8. Awk 的 `$0`、`$1`、`NF`、`NR` 是什麼？
9. 計算平均值時為何要防止 `NR == 0`？
10. 為何 JSON 應使用 `jq` 等 parser，而不是通用 `grep`？
11. `tail -f` 在 log rotation 後可能有什麼問題？
12. 大型 log 在 production 做 full sort 有何風險？

## 詳解

<details>
<summary>展開答案與 Lab 參考</summary>

1. `*.log` 是 shell glob；`.*\.log$` 是 regex。
2. `^` 行首、`$` 行尾、`.` 任意單一字元。Literal dot 要 escape。
3. Fixed-string 不需 regex 語意，特殊字元不會被誤解，通常也更符合「找原文」意圖。
4. 不一定。Grep exit 1 通常只是沒有 match；exit 2 才常是實際 error。
5. `uniq` 只處理相鄰重複行，先 sort 才會把相同值排在一起。
6. 合法 CSV 可能有 quoted comma、quoted newline、escaped quote，單字元切割不理解這些規則。
7. 不會，預設輸出轉換結果到 stdout。`-i` 才是 in-place，使用前應備份或看 diff。
8. `$0` 整行、`$1` 第一欄、`NF` 本行欄位數、`NR` 目前總 record number。
9. Empty input 會除以零，應在 `END` 中先判斷 count。
10. Parser 理解 JSON grammar、escape、type、nested structure；文字搜尋容易誤判或破壞資料。
11. Rotation 可能 rename 舊 inode 並建立新檔，`tail -f` 可能繼續追舊 inode；`-F` 會依名稱重試，但仍要理解平台行為。
12. 會消耗 CPU、memory、temporary disk 與 I/O，反而加劇事故，還可能和 application 爭用 storage。

Lab 參考：

```bash
awk '$5 == 500 {n++} END {print n + 0}' "$COURSE_HOME/ch04/access.log"
awk '{n[$5]++} END {for (s in n) print s, n[s]}' "$COURSE_HOME/ch04/access.log" | sort -k2,2nr
awk '{print $2}' "$COURSE_HOME/ch04/access.log" | sort | uniq -c | sort -nr
awk '$6 > 100 {print $1, $4, $5, $6}' "$COURSE_HOME/ch04/access.log"
awk '{sum += $6} END {if (NR) print sum / NR}' "$COURSE_HOME/ch04/access.log"
awk '$4 == "/api/orders" {sum += $6; n++} END {if (n) print sum / n}' "$COURSE_HOME/ch04/access.log"
awk '$4 != "/health" && $5 >= 400' "$COURSE_HOME/ch04/access.log" > "$COURSE_HOME/ch04/errors.log"
wc -l "$COURSE_HOME/ch04/errors.log"
```

</details>

## 通過標準

- 能區分 glob、BRE/ERE 與固定字串。
- 能用欄位而非模糊文字正確計算 status。
- 能以 `awk` 完成 filter、aggregation 與 average。
- 知道大型 production log 分析的效能與敏感資料風險。
