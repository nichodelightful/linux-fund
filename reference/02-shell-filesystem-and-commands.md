# 02. Shell、檔案、路徑、Stream 與常用指令

預估時間：4 小時

## 學習目標

- 理解 shell 如何解析 command。
- 安全操作檔案、目錄、link 與 archive。
- 熟悉 stdin、stdout、stderr、pipe、exit status。
- 理解 glob、quoting、variable 與 command substitution。
- 能選擇正確工具尋找檔案與內容。

## 1. Shell 是 command interpreter

Terminal、shell 與 command 不是同一件事：

- Terminal 提供文字輸入輸出介面。
- Shell 解析文字、展開變數與 glob、處理 redirection，再啟動 command。
- Command 可能是 shell builtin、function、alias 或 external executable。

```bash
printf 'shell=%s\n' "$SHELL"
printf 'process=%s\n' "$0"
type cd
type printf
type ls
```

`$SHELL` 常是 login shell 設定，不保證等於目前正在執行的 shell；`$0` 也會受啟動方式影響。需要嚴格判斷時要理解環境上下文。

## 2. Path

| 表示 | 意義 |
|---|---|
| `/etc/hosts` | Absolute path，從 `/` 開始 |
| `data/file.txt` | Relative path，從目前目錄開始 |
| `.` | 目前目錄 |
| `..` | Parent directory |
| `~` | 目前 user home，由 shell 展開 |
| `~alice` | user alice 的 home，需存在且 shell 支援 |
| `cd -` | 切回前一個工作目錄 |

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME"
cd "$COURSE_HOME"
pwd
```

Linux path 使用 `/` 分隔，filename 區分大小寫。除了 `/` 與 NUL byte，幾乎任何 byte 都可能出現在 filename，所以空白、換行、`-` 都可能造成 script 陷阱。

## 3. 基本檔案操作

| Command | 用途 | 安全提醒 |
|---|---|---|
| `pwd` | 顯示目前目錄 | 寫入或刪除前先確認 |
| `ls -lah` | 列出含 hidden file 的詳細資訊 | 不代表 recursive 內容 |
| `mkdir -p` | 建立多層目錄 | 已存在時通常不報錯 |
| `touch` | 建空檔或更新 timestamp | 不是文字 editor |
| `cp -a` | 盡量保留 metadata 複製 | target 規則依是否為目錄而異 |
| `mv` | 移動或重新命名 | 可能覆蓋，跨 filesystem 行為較複雜 |
| `rm -i` | 互動確認刪除 | 沒有一般回收桶 |
| `file` | 依內容特徵判斷類型 | 不只看 extension |
| `stat` | 顯示 inode、size、mode、timestamp | 方便比較 metadata |

```bash
mkdir -p "$COURSE_HOME/ch02"/{source,target}
printf 'alpha\nbeta\ngamma\n' > "$COURSE_HOME/ch02/source/list.txt"
cp -a "$COURSE_HOME/ch02/source/list.txt" "$COURSE_HOME/ch02/target/"
mv "$COURSE_HOME/ch02/target/list.txt" "$COURSE_HOME/ch02/target/names.txt"
file "$COURSE_HOME/ch02/target/names.txt"
stat "$COURSE_HOME/ch02/target/names.txt"
```

## 4. Hidden file 與 extension

Filename 以 `.` 開頭時，`ls` 預設不顯示：

```bash
touch "$COURSE_HOME/ch02/.hidden"
ls "$COURSE_HOME/ch02"
ls -la "$COURSE_HOME/ch02"
```

Linux 不依賴 extension 決定檔案類型或可否執行。`.log`、`.txt` 是慣例；實際還要看內容、permission 與執行方式。

## 5. Inode、hard link 與 symbolic link

Directory entry 將 filename 對應到 inode。Inode 保存 metadata 與指向資料的資訊，filename 本身不在 inode 中。

```bash
cd "$COURSE_HOME/ch02"
printf 'original\n' > source/original.txt
ln source/original.txt source/hard.txt
ln -s original.txt source/symbolic.txt
ls -li source
```

### Hard link

- 多個 filename 指向同一 inode。
- 修改任何一個名稱看到的是同一份資料。
- 刪除一個名稱只是 link count 減少，直到最後一個 link 與 open reference 消失才真正釋放。
- 一般不能跨 filesystem，且通常不允許一般 user 對 directory 建 hard link。

### Symbolic link

- 是另一個 inode，內容是 target path。
- 可跨 filesystem，也可指向 directory。
- Target 被移動或刪除時會變成 dangling symlink。
- Relative symlink 是相對於 symlink 所在目錄解析，不是建立時的工作目錄。

```bash
readlink source/symbolic.txt
readlink -f source/symbolic.txt
```

## 6. Shell expansion 與 glob

常見展開大致發生在 command 執行前：

```bash
printf '%s\n' "$HOME"
printf '%s\n' "$(date +%F)"
printf '%s\n' "$COURSE_HOME"/ch02/source/*.txt
printf '%s\n' file{1,2,3}.log
```

| 語法 | 用途 |
|---|---|
| `*` | 任意數量字元，不含 path separator |
| `?` | 單一字元 |
| `[abc]` | 集合中的一個字元 |
| `{a,b}` | Brace expansion，產生多個文字片段 |
| `$var`、`${var}` | Parameter expansion |
| `$(command)` | Command substitution |

Glob 不是 regular expression。`*.log` 是 shell glob，regex 的 `.*\.log$` 是不同語法。

## 7. Quoting

```bash
name='api service'
printf '<%s>\n' "$name"
printf '<%s>\n' $name
printf '%s\n' '$name'
```

- Unquoted：會做 parameter expansion，接著可能 word splitting 與 pathname expansion。
- Double quote：會展開 `$variable`、`$(command)` 等，但保留為單一 argument。
- Single quote：內容幾乎完全 literal，不能直接放入單引號。
- Backslash：escape 下一個字元，規則依上下文。

一般原則：除非刻意需要 splitting/globbing，variable expansion 使用 `"$variable"`。

以 `-` 開頭的 filename 可能被當 option：

```bash
touch -- "$COURSE_HOME/ch02/-strange"
rm -i -- "$COURSE_HOME/ch02/-strange"
```

`--` 常表示 options 結束，但仍應查看 command manual。

## 8. 讀取檔案

```bash
cat file
less file
head -n 20 file
tail -n 20 file
tail -f application.log
wc -l file
```

- `cat` 適合小檔案或串接，不適合直接噴巨大 log。
- `less` 適合互動閱讀與搜尋。
- `tail -f` 依 filename 追蹤；log rotation 後可能需要 `tail -F` 依名稱重試。
- Binary file 不要隨意輸出到 terminal，可先用 `file`、`hexdump -C` 或 `xxd`。

## 9. Standard streams 與 redirection

| FD | Stream | 預設 |
|---:|---|---|
| 0 | stdin | terminal keyboard |
| 1 | stdout | terminal |
| 2 | stderr | terminal |

```bash
printf 'new\n' > file.txt
printf 'append\n' >> file.txt
command 2> error.log
command > output.log 2>&1
command &> all.log
command < input.txt
```

順序很重要：

```bash
command > all.log 2>&1
command 2>&1 > output.log
```

第一行讓 stderr 指向已重導的 stdout；第二行先讓 stderr 指向當時的 terminal，之後只改 stdout，因此結果不同。

`/dev/null` 可丟棄輸出：

```bash
command >/dev/null 2>&1
```

不要為了隱藏錯誤而習慣丟掉 stderr；自動化中應保存或適當處理。

## 10. Pipe 與 exit status

```bash
printf '%s\n' api worker api web api | sort | uniq -c | sort -nr
```

Pipe 把左側 stdout 接到右側 stdin。預設不包含 stderr。

```bash
test -f /etc/hosts
printf 'status=%s\n' "$?"
```

Exit status `0` 通常代表成功，非 `0` 代表不同失敗。它不保證業務結果正確，例如 HTTP 500 時 `curl` 未加 `--fail` 仍可能 exit 0。

```bash
command_a && command_b
command_a || command_b
```

- `&&`：左側成功才做右側。
- `||`：左側失敗才做右側。

Pipeline 預設 status 常是最後一個 command 的 status。Bash script 常使用：

```bash
set -o pipefail
```

這讓 pipeline 中較前面的失敗不容易被最後成功的 command 隱藏，但要理解每個 command 的正常非零狀態。

## 11. `find`：依 metadata 找檔案

```bash
find "$COURSE_HOME" -type f
find "$COURSE_HOME" -type f -name '*.txt'
find "$COURSE_HOME" -type f -size +1M
find "$COURSE_HOME" -type f -mmin -30
find "$COURSE_HOME" -type l
```

先列出，再考慮 `-exec` 或刪除。不要一開始就加 `-delete`。

處理含空白/換行的 filename 時，NUL delimiter 比逐行處理可靠：

```bash
find "$COURSE_HOME" -type f -print0 | xargs -0 -r file
```

也可使用 `find ... -exec command {} +`，避免文字重新解析 filename。

## 12. `locate` 與 command 搜尋

`locate` 查預先建立的 database，速度快但資料可能過期，也可能未安裝：

```bash
locate sshd_config
```

找 executable：

```bash
command -v python3
type -a python3
```

不要用 `find /` 當第一個手段搜尋所有東西，可能慢、產生大量 permission error 與 I/O。

## 13. Archive 與 compression

```bash
tar -czf "$COURSE_HOME/backup/ch02.tar.gz" -C "$COURSE_HOME" ch02
tar -tzf "$COURSE_HOME/backup/ch02.tar.gz"
mkdir -p "$COURSE_HOME/restore"
tar -xzf "$COURSE_HOME/backup/ch02.tar.gz" -C "$COURSE_HOME/restore"
```

- `-c` create
- `-t` list
- `-x` extract
- `-z` gzip
- `-f` archive filename，通常緊接在後
- `-C` 先切換目錄

不要直接 extract 來源不可信的 archive 到重要路徑。先 `-t` 檢查是否有 absolute path、`..`、異常 permission 或 symlink。

## 14. 常見問題

### `No such file or directory` 但檔案明明存在

可能原因：

- Current directory 或 path 拼錯。
- Filename 含不可見字元、空白或大小寫不同。
- Symlink target 不存在。
- Script shebang 指向不存在的 interpreter。
- Dynamic loader 不存在，執行 binary 時也可能顯示類似錯誤。

```bash
pwd
ls -lb PATH
file PATH
readlink -f PATH
head -n 1 SCRIPT
```

### `Permission denied`

不一定只看檔案本身：

- Parent directory 缺少 execute/traverse。
- Filesystem 以 `noexec` 或 read-only mount。
- SELinux/AppArmor、ACL 或 capability。
- Script interpreter 無權限或不存在。

下一章會完整處理權限。

## Lab

1. 建立 `ch02/project/{bin,config,data,logs}`。
2. 建立有空白、以 `-` 開頭、hidden 的三個 filename，安全列出與刪除。
3. 建立原檔、hard link、relative symlink，記錄 inode 與 link count。
4. 刪除原檔名後，測試 hard link 與 symlink 哪個仍能讀取並解釋。
5. 產生一個同時輸出 stdout/stderr 且 exit 非 0 的 command，分別保存兩個 stream。
6. 使用 `find` 找出 30 分鐘內修改的 `.txt`。
7. 將整個 `ch02` 封裝、列出內容、還原到 `restore`，比較檔案數量。

可用 command：

```bash
bash -c 'printf "normal\n"; printf "error\n" >&2; exit 7'
```

## 自我測驗

1. Absolute path 與 relative path 的差別？
2. Filename extension 是否決定 Linux 檔案可執行？
3. Hard link 與 symlink 各自保存什麼？
4. 為何 `rm original` 後 hard link 仍能讀資料？
5. `"$var"` 與 `$var` 的關鍵差異？
6. `>` 和 `>>` 有何不同？
7. `command >file 2>&1` 中的 `2>&1` 是什麼？
8. Pipeline 預設會傳 stderr 嗎？
9. Exit status 0 是否一定代表網站業務正常？
10. `find` 和 `grep` 的核心差異？
11. 為何處理任意 filename 時，`-print0`/`-0` 更可靠？
12. 解壓縮不可信 archive 前應先做什麼？

## 詳解

<details>
<summary>展開答案</summary>

1. Absolute path 從 `/` 開始，不依賴 current directory；relative path 從 current directory 解讀。
2. 不決定。Kernel/loader、execute permission、file format 與 interpreter 才是主要因素，extension 只是慣例。
3. Hard link 是另一個指向同 inode 的 directory entry；symlink 自己有 inode，其內容是 target path。
4. `rm` 移除的是一個 directory entry。只要 link count 或 open reference 尚未歸零，inode 與 data blocks 仍存在。
5. Double quote 保留 expansion 結果為單一 argument，避免 word splitting 與 pathname expansion；unquoted variable 可能拆成多個 argument 或展開 glob。
6. `>` 建立或截斷檔案後寫入；`>>` 從尾端追加。
7. FD 2 是 stderr，`2>&1` 讓它指向當時 FD 1 的目的地。Redirection 順序會影響結果。
8. 不會，預設只傳 stdout。需要合併時要明確 redirection，但也要考慮是否會混淆資料與錯誤。
9. 不一定。Command 執行成功不等於業務正確，例如 `curl` 取得 HTTP 500 時預設仍可能 exit 0。
10. `find` 主要依 pathname 與 metadata 找 filesystem entry；`grep` 主要在文字內容中找符合 pattern 的行。
11. Filename 可以含空白甚至換行，以換行分隔會誤拆。NUL 是 filename 不能包含的 byte，所以可作可靠分隔。
12. 先用 list 模式檢查內容與路徑，並在隔離目錄 extract，避免 path traversal、覆蓋重要檔案或危險 symlink。

</details>

## 通過標準

- 能預測 quoting、glob、redirection 結果。
- 能解釋 inode、hard link、symlink。
- 能安全搜尋、封裝與還原練習資料。
- 遇到 file not found/permission denied 會先收集證據，不會立刻 sudo 或 chmod 777。
