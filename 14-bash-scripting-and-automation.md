# 14. Bash Scripting、安全自動化與測試

預估時間：4.5 小時

## 學習目標

- 撰寫有參數、條件、迴圈、function、exit status 的 Bash script。
- 正確處理 quoting、array、temporary file、signal、error。
- 理解 `set -euo pipefail` 的用途與限制。
- 避免 command injection、secret leakage 與不具 idempotency 的自動化。
- 完成一個可測試的 HTTP health check 工具。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch14"
```

## 1. 何時使用 Bash

Bash 適合：

- 串接既有 CLI。
- 簡單檔案與文字流程。
- Bootstrap、CI glue、runbook automation。
- 小型、依賴少的系統工作。

考慮 Python/Go 等語言：

- 複雜 data structure/JSON/API model。
- 大量 concurrency。
- 跨平台需求。
- 嚴格型別、library、unit testing。
- Script 已成為長期核心 application。

不要因為「能用 Bash 寫」就讓 1000 行維運 script 無限成長。

## 2. 第一個 Script

建立 `$COURSE_HOME/ch14/hello.sh`：

```bash
#!/usr/bin/env bash

name=${1:-world}
printf 'hello, %s\n' "$name"
```

```bash
chmod u+x "$COURSE_HOME/ch14/hello.sh"
"$COURSE_HOME/ch14/hello.sh" Linux
```

Shebang 指定直接執行時的 interpreter。`/usr/bin/env bash` 依 PATH 找 Bash，portable 但也意味 PATH trust；固定 `/bin/bash` 路徑較明確但跨系統可能不同。

## 3. Variable 與 Quoting

```bash
service_name='order api'
readonly service_name
printf '%s\n' "$service_name"
```

規則：

- Assignment 等號兩側不能有空白。
- Variable expansion 原則上加 double quotes。
- `readonly` 表示後續不可重新 assignment。
- Environment variable 要 `export` 才傳給 child process。

```bash
local_value='only shell'
export child_value='visible to child'
bash -c 'printf "%s\n" "$child_value"'
```

不要將 secret 放 command argument，可能被 process list、shell history、CI log 看見。Environment 也不是完美 secret store，需使用正式 secret mechanism。

## 4. Positional Parameter

| 語法 | 意義 |
|---|---|
| `$0` | Script name |
| `$1`... | Argument |
| `$#` | Argument count |
| `"$@"` | 每個 argument 保持獨立，最常用 |
| `"$*"` | 所有 arguments 合成一個字串 |
| `$?` | 前一個 command status |
| `$$` | 目前 shell PID |
| `$!` | 最近 background PID |

```bash
for arg in "$@"; do
  printf '<%s>\n' "$arg"
done
```

## 5. Condition

```bash
if [[ -f "$path" ]]; then
  printf 'regular file\n'
elif [[ -d "$path" ]]; then
  printf 'directory\n'
else
  printf 'missing or other type\n' >&2
fi
```

常用 test：

| Test | 意義 |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file |
| `-d` | Directory |
| `-r/-w/-x` | 目前 process 可讀/寫/執行 |
| `-n "$s"` | Non-empty string |
| `-z "$s"` | Empty string |
| `"$a" == "$b"` | String equal |
| `(( a > b ))` | Arithmetic comparison |

Bash 中通常優先 `[[ ... ]]`，它比傳統 `[ ... ]` 減少 word splitting/glob 陷阱，但不是 POSIX `/bin/sh`。

## 6. Loop 與 Case

```bash
for file in "$COURSE_HOME"/logs/*.log; do
  [[ -e "$file" ]] || continue
  printf '%s\n' "$file"
done
```

```bash
while IFS= read -r line; do
  printf '%s\n' "$line"
done < input.txt
```

`IFS= read -r` 避免 trim leading/trailing whitespace 與 backslash 解釋。逐行處理仍不能安全表示含 newline 的 filename；filename 使用 NUL delimiter。

```bash
case "$action" in
  start|stop|status) printf 'action=%s\n' "$action" ;;
  *) printf 'invalid action\n' >&2; exit 2 ;;
esac
```

## 7. Function 與 Local Variable

```bash
log() {
  local level=$1
  shift
  printf '%s [%s] %s\n' "$(date --iso-8601=seconds)" "$level" "$*" >&2
}
```

Bash function return 是 0-255 exit status，不適合回傳任意字串。資料可寫 stdout、使用 global variable（較難維護）或由 caller command substitution，但要分清楚 log 應送 stderr。

```bash
is_readable() {
  [[ -r "$1" ]]
}

if is_readable /etc/hosts; then
  printf 'readable\n'
fi
```

## 8. Error Handling

常見起點：

```bash
set -Eeuo pipefail
```

- `-e`：部分未處理的 command failure 使 shell exit。
- `-E`：ERR trap 在 function/subshell 等情境較一致繼承。
- `-u`：使用 unset variable 時 error。
- `pipefail`：pipeline 不只看最後 command。

限制：`set -e` 在 `if` condition、`&&`/`||`、pipeline、subshell、command substitution 等有複雜例外，不能取代明確 error handling。

```bash
if ! output=$(some_command 2>&1); then
  status=$?
  printf 'failed: %s\n' "$output" >&2
  exit "$status"
fi
```

注意：上例用 `!` 時 `$?` 會反映 negation 後狀態，若要保留原始 status，較安全寫法：

```bash
set +e
output=$(some_command 2>&1)
status=$?
set -e
if (( status != 0 )); then
  printf 'failed status=%d: %s\n' "$status" "$output" >&2
  exit "$status"
fi
```

更簡單時直接放在 `if` 並在 `else` 立即取得狀態：

```bash
if output=$(some_command 2>&1); then
  printf '%s\n' "$output"
else
  status=$?
  printf 'failed status=%d: %s\n' "$status" "$output" >&2
  exit "$status"
fi
```

## 9. Trap 與 Cleanup

```bash
tmp_dir=$(mktemp -d)

cleanup() {
  rm -rf -- "$tmp_dir"
}

trap cleanup EXIT
```

這裡 `tmp_dir` 由 `mktemp -d` 建立且已檢查，才適合精確刪除。一般 script 還應確認變數非空、路徑在預期 prefix，避免 cleanup bug 變成大量刪除。

Signal trap：

```bash
trap 'printf "interrupted\n" >&2; exit 130' INT TERM
```

不要在 trap 裡做不保證 async-safe 或可能長時間卡住的複雜操作，並考慮 child process/whole process group。

## 10. Array

```bash
hosts=('api-1' 'api 2' 'worker-1')
for host in "${hosts[@]}"; do
  printf '<%s>\n' "$host"
done
```

Array 可保留 argument boundary，比用空白字串拼 command 安全。

```bash
curl_args=(--silent --show-error --max-time 5)
curl_args+=(--header 'Accept: application/json')
curl "${curl_args[@]}" https://example.com/
```

不要使用 `eval "$user_input"` 組 command，容易 command injection。使用 array 將每個 argument 明確分開。

## 11. Option Parsing

```bash
usage() {
  printf 'Usage: %s [-t seconds] URL\n' "$0" >&2
}

timeout_seconds=5
while getopts ':t:h' option; do
  case "$option" in
    t) timeout_seconds=$OPTARG ;;
    h) usage; exit 0 ;;
    :) printf 'option -%s needs a value\n' "$OPTARG" >&2; exit 2 ;;
    \?) printf 'unknown option: -%s\n' "$OPTARG" >&2; exit 2 ;;
  esac
done
shift "$((OPTIND - 1))"
```

接著驗證 argument count、timeout 是正整數、URL scheme/allowlist。不要因為 input 來自內部就完全不驗證。

## 12. Idempotency

同一 automation 重跑多次，結果應保持在 desired state，而不是每次追加/破壞：

不理想：

```bash
printf 'setting=true\n' >> config
```

每次都增加 duplicate。可先解析與判斷、產生完整新檔後 atomic replace，或使用專門 configuration management 工具。

Idempotent 不代表沒有 side effect，也不代表 concurrency-safe。還要考慮 lock、transaction、partial failure、retry。

## 13. Atomic File Update

概念流程：

1. 在同 filesystem 建 temporary file。
2. 寫入並驗證完整內容。
3. 設定 owner/mode。
4. 必要時 flush。
5. `mv` rename 到 target，同 filesystem rename 通常 atomic。

```bash
target="$COURSE_HOME/ch14/config"
tmp=$(mktemp "${target}.tmp.XXXXXX")
printf 'enabled=true\n' > "$tmp"
chmod 600 "$tmp"
mv -f -- "$tmp" "$target"
```

仍需 trap cleanup、disk full、concurrent writer、symlink/path attack 與 durability 設計。高權限 script 尤其要使用可信 directory。

## 14. ShellCheck 與測試

```bash
shellcheck script.sh
bash -n script.sh
```

- `bash -n` 只檢查 syntax，不執行，也不能證明邏輯正確。
- ShellCheck 做 static analysis，能發現 quoting、word splitting、unused variable 等常見問題。
- 測試應包含 success、timeout、invalid input、missing command、permission denied、empty output。

可用 Bats 等框架，但小 script 也至少要有可重複的 test cases 與 exit status assertion。

## 15. Capstone：HTTP Health Check

建立 `$COURSE_HOME/ch14/healthcheck.sh`：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

usage() {
  printf 'Usage: %s [-t seconds] URL\n' "$0" >&2
}

log() {
  local level=$1
  shift
  printf '%s [%s] %s\n' "$(date --iso-8601=seconds)" "$level" "$*" >&2
}

timeout_seconds=5
while getopts ':t:h' option; do
  case "$option" in
    t) timeout_seconds=$OPTARG ;;
    h) usage; exit 0 ;;
    :) log ERROR "option -$OPTARG requires a value"; exit 2 ;;
    \?) log ERROR "unknown option -$OPTARG"; exit 2 ;;
  esac
done
shift "$((OPTIND - 1))"

if (( $# != 1 )); then
  usage
  exit 2
fi

if [[ ! $timeout_seconds =~ ^[1-9][0-9]*$ ]]; then
  log ERROR 'timeout must be a positive integer'
  exit 2
fi

url=$1
if [[ $url != http://* && $url != https://* ]]; then
  log ERROR 'URL must start with http:// or https://'
  exit 2
fi

if ! command -v curl >/dev/null 2>&1; then
  log ERROR 'curl is required'
  exit 3
fi

curl_args=(
  --silent
  --show-error
  --output /dev/null
  --connect-timeout "$timeout_seconds"
  --max-time "$timeout_seconds"
  --write-out '%{http_code} %{time_total}'
)

if result=$(curl "${curl_args[@]}" "$url"); then
  read -r status total_time <<< "$result"
else
  rc=$?
  log ERROR "request failed curl_exit=$rc url=$url"
  exit 4
fi

if [[ ! $status =~ ^[0-9]{3}$ ]]; then
  log ERROR "invalid HTTP status: $status"
  exit 5
fi

if (( status >= 200 && status < 400 )); then
  log INFO "healthy status=$status total=${total_time}s url=$url"
  exit 0
fi

log ERROR "unhealthy status=$status total=${total_time}s url=$url"
exit 1
```

測試：

```bash
chmod u+x "$COURSE_HOME/ch14/healthcheck.sh"
bash -n "$COURSE_HOME/ch14/healthcheck.sh"
"$COURSE_HOME/ch14/healthcheck.sh" https://example.com/
"$COURSE_HOME/ch14/healthcheck.sh" -t 2 http://127.0.0.1:1/
"$COURSE_HOME/ch14/healthcheck.sh" -t zero https://example.com/
```

討論限制：

- Redirect 目前被視為 healthy，但沒有 `-L` 跟隨，是否符合需求？
- HTTP 401/403 對 protected endpoint 是 unhealthy 還是服務存在？
- `--max-time` 與 `--connect-timeout` 設同值是否合理？
- URL 可能把 credential 放 query，log 會洩漏。
- IPv4/IPv6、proxy、DNS、TLS error 目前都被映射到 exit 4，是否要細分？
- 監控執行頻率與 timeout 會不會造成重疊？

## Lab

1. 完成 healthcheck script 並通過 syntax check。
2. 啟動 local Python HTTP server，驗證 200。
3. 測試 refused、invalid timeout、missing URL。
4. 修改 script：新增 `-e EXPECTED_STATUS`。
5. 修改 script：將 output 同時輸出 machine-readable single line，但不混入 log。
6. 模擬 `curl` 不存在：在受控 shell 調整 PATH，驗證 exit 3。
7. 用 ShellCheck 檢查並解釋所有 warning；不要直接無腦 disable rule。
8. 寫出至少 8 個 test case 的 input、expected output、expected exit。

## 自我測驗

1. Bash 適合與不適合的自動化各舉兩例。
2. `"$@"` 和 `"$*"` 有何差異？
3. 為何 variable expansion 通常要 double quote？
4. `[[ ... ]]` 與 `[ ... ]` 是否完全相同？
5. `read -r` 的 `-r` 避免什麼？
6. Function `return` 能回傳任意字串嗎？
7. `set -e` 能取代所有 error handling 嗎？
8. `pipefail` 解決什麼問題？
9. Cleanup trap 使用 `rm -rf "$tmp"` 前要保證什麼？
10. Array 為何比組一條 command string 再 eval 安全？
11. Idempotent 是否等同 concurrency-safe？
12. `bash -n` 通過是否代表 script 正確？
13. 為何 log 常送 stderr、資料送 stdout？
14. Health check 只看 PID 有什麼缺陷？

## 詳解

<details>
<summary>展開答案</summary>

1. 適合串 CLI、bootstrap、簡單檔案/CI glue；不適合複雜資料模型、大型 concurrent service、需要強型別與大型 library 的專案。
2. `"$@"` 保留每個 positional argument 為獨立 argument；`"$*"` 以 IFS 第一字元合成單一字串。
3. 避免 word splitting 與 pathname expansion，保留空白與 argument boundary。
4. 不完全相同。`[[` 是 Bash/Ksh construct，對 quoting、pattern、operator 有不同語意；`[` 是 command/test syntax，偏 POSIX。
5. 禁止 backslash escape 處理，讓 input 更接近原始文字。
6. 不能。Return 是 0-255 status；資料可寫 stdout 或使用其他設計。
7. 不能。它有多種 context 例外，且無法提供 domain-specific recovery、message、cleanup。仍需明確檢查。
8. 避免 pipeline 前段 failure 被最後一個成功 command 的 status 蓋掉。
9. Temp path 由可信 `mktemp` 成功建立、非空、位於預期安全 prefix，且不會被使用者替換/控制。
10. Array 固定 argument boundaries，不會讓 spaces/metacharacters 被重新 shell parse；eval 會重新解釋 input，產生 injection。
11. 不等同。重跑相同結果不代表兩份同時執行沒有 race/lock/partial update。
12. 不代表。它只檢查 syntax；runtime、logic、permission、network、edge cases 還需測試。
13. Caller 可把 stdout 當可 parse data，stderr 保留 human diagnostic；pipe/command substitution 不會被 log 污染。
14. Process 可活著但未 listen、deadlock、dependency 失敗或持續回 5xx。應測有意義的 readiness/function。

</details>

## 通過標準

- 能安全處理 argument、quote、array、exit、trap。
- 能說明 strict mode 限制，不把它當魔法。
- Health check 能處理成功、拒絕、timeout、invalid input。
- 自動化設計考慮 idempotency、concurrency、secret、log 與 rollback。
