# 00. Lab 環境、求助方法與安全原則

預估時間：1.5 小時

## 學習目標

- 選擇適合的 Linux 練習環境。
- 看懂 shell prompt 與 command 基本結構。
- 知道一般使用者、root、sudo 的差異。
- 建立不污染正式環境的 sandbox。
- 收集一份可用於求助與查障的主機 baseline。

## 1. 選擇 Lab 環境

推薦順序：

| 環境 | 優點 | 限制 |
|---|---|---|
| 本機 VM | 可 snapshot、接近完整 Linux、適合破壞性實驗 | 需要 RAM、disk 與虛擬化支援 |
| 雲端 VM | 接近實務、可練 SSH 與 cloud network | 有費用與公開暴露風險 |
| 實體 Linux | 效能與硬體資訊最真實 | 誤操作可能影響自己的主機 |
| WSL2 | Windows 上容易開始 | systemd、network 與 filesystem 行為可能和 VM 不同 |
| Container | 啟動快、容易重建 | 沒有完整 init/kernel/device，不能取代系統管理 VM |

推薦使用 2 CPU、4 GB RAM、20 GB disk 的 Ubuntu VM。需要 storage Lab 時再加一顆不含資料的測試 disk；不要直接操作系統 disk。

## 2. Shell prompt

常見 prompt：

```text
student@labhost:~$
root@labhost:/#
```

- `student`：目前 user。
- `labhost`：hostname。
- `~`：目前位於 user home。
- `$`：一般使用者，文件中的 `$` 不要輸入。
- `#`：root。文件中的 `#` 也常表示 comment，要依上下文判斷。

確認自己的身分與位置：

```bash
whoami
id
hostname
pwd
```

## 3. Command 結構

```text
command [options] [arguments]
```

```bash
ls -lah /var/log
```

- command：`ls`
- options：`-l`、`-a`、`-h`
- argument：`/var/log`

同一字母在不同 command 可能有不同意義。`-h` 可能表示 human-readable，也可能表示 help，必須讀該 command 的 manual。

## 4. 查詢說明

```bash
type cd
type ls
command -v curl
ls --help
man ls
apropos 'copy files'
```

`type` 可分辨 shell builtin、alias、function 與 executable。`command -v` 適合 script 確認 command 是否存在。`which` 在互動環境常見，但它未必能正確解釋 shell builtin、alias 或 function。

閱讀 `man`：

- `Space`：下一頁
- `b`：上一頁
- `/word`：向下搜尋
- `n`：下一個結果
- `q`：離開

Manual section 常見分類：

| Section | 內容 |
|---:|---|
| 1 | 一般 command |
| 2 | System call |
| 3 | Library function |
| 5 | File format，例如 `passwd(5)` |
| 7 | Convention/protocol |
| 8 | 系統管理 command |

```bash
man 1 passwd
man 5 passwd
```

兩者名稱相同，但前者是 command，後者是 `/etc/passwd` 格式。

## 5. Root 與 sudo

Kernel 依 effective UID 與其他 security mechanism 判斷 process 權限。UID 0 是 root，通常可繞過多數 discretionary access control。

```bash
sudo -l
sudo command
```

重要原則：

- 不要為了方便長時間停留在 root shell。
- `sudo` 只提高該 command 權限，不會讓 redirection 自動獲得 root 權限。
- 執行前確認 command、target、主機與影響範圍。
- 不懂從網路找到的 command，就不要加 sudo 嘗試。

以下常見寫法會失敗，因為 `>` 是目前 shell 處理：

```bash
sudo printf 'value\n' > /root/example
```

需要 root 寫入時常使用 `tee`，但本課程不要求實際執行：

```bash
printf 'value\n' | sudo tee /root/example >/dev/null
```

## 6. 建立 sandbox

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME"/{notes,data,logs,backup,bin}
cd "$COURSE_HOME"
pwd
ls -la
```

`/tmp` 通常會在 reboot 或系統清理時被刪除，不應存放唯一副本。這裡使用它是為了隔離練習內容。

每次開新 shell，變數不會自動保留，可重新執行：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
```

## 7. 確認工具

```bash
for cmd in bash grep sed awk find ip ss curl openssl python3; do
  if command -v "$cmd" >/dev/null 2>&1; then
    printf 'OK      %s\n' "$cmd"
  else
    printf 'MISSING %s\n' "$cmd"
  fi
done
```

Ubuntu 選用套件：

```bash
sudo apt update
sudo apt install dnsutils traceroute netcat-openbsd lsof tcpdump sysstat
```

先理解套件來源與主機用途。在公司或 production 主機不要自行安裝。

## 8. 收集 baseline

Baseline 是故障前或正常狀態的參考，不是看到一份 output 就直接判定健康。

```bash
date --iso-8601=seconds
whoami
id
hostnamectl
cat /etc/os-release
uname -a
uptime
nproc
free -h
df -hT
ip -br address
ip route
```

將 stdout 與 stderr 一起保留：

```bash
{
  date --iso-8601=seconds
  hostnamectl
  uname -a
  uptime
  free -h
  df -hT
  ip -br address
  ip route
} > "$COURSE_HOME/notes/baseline.txt" 2>&1
```

閱讀：

```bash
less "$COURSE_HOME/notes/baseline.txt"
```

## 9. 有效求助資訊

只說「Linux 壞了」不足以分析。至少提供：

```text
目標：原本想完成什麼？
環境：distribution、version、VM/container/cloud、是否 production？
操作：執行的完整 command 或變更。
結果：完整錯誤與 exit status，不只截最後一行。
時間：何時開始、是否曾正常、最近有何變更？
範圍：單一 user、host、service、AZ，還是全部？
已驗證：做了哪些檢查，結果是什麼？
限制：不能 restart、不能 sudo、資料不能外流等。
```

分享前要移除 password、token、private key、cookie、內部客戶資料與不必要的 public IP。

## 10. Lab：建立環境紀錄

1. 建立 `$COURSE_HOME` 目錄結構。
2. 產生 `notes/baseline.txt`。
3. 找出目前 shell 是什麼，以及 `cd` 是 builtin 還是 executable。
4. 找出 `curl` 的實際路徑。
5. 查詢 `passwd` command 與 `/etc/passwd` 格式的兩份 manual。
6. 在 `notes/environment.md` 寫下 VM/WSL/實體機、OS version、CPU、RAM、disk 與網卡數。

## 自我測驗

1. 為什麼 container 不適合取代所有 Linux 系統管理 Lab？
2. `$` 和 `#` 在 prompt 通常分別表示什麼？
3. `sudo echo x > /root/file` 為何可能 permission denied？
4. `type` 比只使用 `which` 多回答了什麼？
5. `/tmp` 適合存放唯一的重要筆記嗎？
6. 為什麼單次 `free -h` output 不能證明系統一直健康？
7. 求助時為何要提供完整 command 與錯誤，而不是只說「不能用」？
8. 哪些資訊不應直接貼到公開討論區？至少列三項。

## 詳解

<details>
<summary>展開答案</summary>

1. Container 共用 host kernel，通常沒有完整 init、device、bootloader 或權限，也可能使用獨立 namespace。它適合 application Lab，但無法忠實呈現 boot、kernel module、完整 systemd、block device 等情境。
2. `$` 通常是一般 user prompt，`#` 通常是 root prompt；但 `#` 在 shell script 也表示 comment，不能只看字元下結論。
3. `sudo` 只套用到 `echo`，redirection `>` 由尚未提權的目前 shell 開啟 `/root/file`。可在確認風險後使用 `sudo tee`，或進入受控 root shell 操作。
4. `type` 能辨認 builtin、alias、function、keyword 與 PATH 中 executable；外部 `which` 通常只搜尋 PATH，行為也依實作而異。
5. 不適合。`/tmp` 可能在 reboot、定期清理或空間壓力時消失，Lab 結果若重要應另外保存。
6. 它只是單一時間點。事故可能是間歇性，也要看歷史、趨勢、workload、swap activity、OOM log 與 application 指標。
7. 錯誤類型、參數、target 與 exit status 會改變診斷方向。「不能用」無法區分權限、路徑、DNS、network、service 或語法問題。
8. Password、API token、private key、session cookie、未遮蔽的客戶資料、公司內部 topology、敏感 hostname 等都不應公開。

</details>

## 通過標準

- 能獨立重建 sandbox。
- 能用 `type`、`command -v`、`man` 找到 command 資訊。
- 能說明 sudo 與 shell redirection 的邊界。
- 能提供一份不含 secret 的 baseline 與有效求助描述。
