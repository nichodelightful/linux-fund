# 03. 使用者、群組、權限、umask 與 ACL

預估時間：3.5 小時

## 學習目標

- 理解 username、UID、group、GID 與 process credential。
- 看懂 `/etc/passwd`、`/etc/group` 與 shadow password 的角色。
- 正確計算 file/directory 的 rwx 權限。
- 理解 umask、setuid、setgid、sticky bit 與 ACL。
- 能針對共享目錄設計 least privilege，而不是使用 `777`。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch03"
```

## 1. Identity：系統主要看數字 ID

```bash
whoami
id
id -u
id -g
groups
```

Kernel 主要使用 UID/GID 判斷傳統 Unix 權限，username/group name 是 humanspace 的對應名稱。這也是搬移 disk、NFS 或 container volume 時，即使名稱相同但 UID 不同仍可能出現 owner 問題的原因。

Process 有 real/effective/saved UID/GID 等 credential。一般操作主要關注 effective ID，setuid executable 會讓 effective UID 產生變化。

## 2. 帳號資料來源

```bash
getent passwd "$USER"
getent group "$(id -gn)"
grep '^passwd:' /etc/nsswitch.conf
```

應優先使用 `getent`，因為帳號可能來自 local files、LDAP、SSSD 或其他 NSS source，不一定只存在 `/etc/passwd`。

典型 `/etc/passwd` 欄位：

```text
name:password-placeholder:UID:GID:GECOS:home:shell
```

Password hash 通常不直接放 `/etc/passwd`，而在只有高權限可讀的 `/etc/shadow`。不要複製、傳送或嘗試破解真實環境的 hash。

Service account 常使用 `/usr/sbin/nologin` 或 `/bin/false` 阻止互動登入，但是否能執行 service 還取決於 service manager 與 credential，不代表帳號完全不能啟動 process。

## 3. User 與 group 管理概念

常見管理 command：

```bash
sudo useradd ...
sudo usermod ...
sudo userdel ...
sudo groupadd ...
sudo passwd ...
```

此課程不在共用主機實際建立帳號。不同 distribution 對 `adduser`、`useradd` 的預設 home、shell、skeleton 與 private group 行為不同，實作前必須讀 manual 與組織政策。

把 user 加入 supplementary group 後，既有 login session 通常不會自動取得新 group list，需要重新登入或啟動新 session。

## 4. 傳統 rwx mode

```bash
ls -l /etc/hosts
stat -c '%A %a %U %G %n' /etc/hosts
```

範例：

```text
-rw-r----- 1 app ops 1200 Jul 20 10:00 config
```

```text
-  rw-  r--  ---
   user group other
```

權限數字：

- `r = 4`
- `w = 2`
- `x = 1`

| Mode | Symbolic | 常見用途 |
|---:|---|---|
| `600` | `rw-------` | Private secret/config |
| `640` | `rw-r-----` | Owner 修改、group 讀取 |
| `644` | `rw-r--r--` | 一般公開可讀檔案 |
| `700` | `rwx------` | Private directory/script |
| `750` | `rwxr-x---` | Team 可進入/執行 |
| `755` | `rwxr-xr-x` | 公開可 traverse 的 directory |

這只是常見例子，不是所有檔案都應套固定 mode。

## 5. File 與 directory 的 rwx 不同

| Permission | Regular file | Directory |
|---|---|---|
| `r` | 讀取內容 | 列出 entry names |
| `w` | 修改內容 | 建立、刪除、rename entry |
| `x` | 當程式執行 | Traverse，存取目錄內項目 |

Directory 的重要組合：

- 有 `r` 無 `x`：可能看見 names，但無法正常 `stat`/open 內部項目。
- 有 `x` 無 `r`：若已知確切 filename 且其權限允許，可能可存取，但不能列出所有 names。
- 刪除檔案主要受 parent directory `w+x` 控制，不是檔案本身 `w`。

因此一個 read-only file 仍可能被擁有 parent directory 寫權限的人刪除。

## 6. 權限檢查順序

傳統 mode bits 並不是 user/group/other 三組全部相加：

1. 如果 effective UID 是 file owner，使用 user bits。
2. 否則若任一 effective/supplementary GID 符合 file group，使用 group bits。
3. 否則使用 other bits。

Owner bits 不足時，不會再改用更寬鬆的 other bits。ACL、capability、SELinux/AppArmor、mount option 等還可能額外影響。

檢查整條 path：

```bash
namei -l /var/log/application/app.log
```

這能找出是哪一層 directory 缺少 traverse permission。

## 7. `chmod` 與 `chown`

```bash
chmod u+x script.sh
chmod g-w config
chmod o-rwx secret
chmod 640 config
chgrp ops config
sudo chown app:ops config
```

Recursive 操作前先列出範圍：

```bash
find TARGET -maxdepth 2 -printf '%M %u %g %p\n'
```

不要直接執行不確定範圍的 `chmod -R`、`chown -R`。File 與 directory 常需要不同 execute mode，一律遞迴套 `755` 或 `777` 會造成過度授權。

## 8. umask

Process 建立檔案時會提供初始 mode，再由 umask 遮掉權限。常見基底：

- Regular file：`666`
- Directory：`777`

```bash
umask
umask -S
```

若 umask 是 `0027`：

```text
file:      666 & ~027 = 640
directory: 777 & ~027 = 750
```

Umask 是 mask，不應只用十進位相減理解；遇到特殊 mode 應做 bitwise 思考。

Lab：

```bash
mkdir -p "$COURSE_HOME/ch03"
cd "$COURSE_HOME/ch03"
old_umask=$(umask)
umask 0027
touch new-file
mkdir new-directory
stat -c '%A %a %n' new-file new-directory
umask "$old_umask"
```

Umask 屬於 process 狀態，child 會繼承。修改目前 shell 的 umask 會影響之後由它啟動的 command，所以練習後恢復。

## 9. Special permission bits

### setuid

Regular executable 設定 setuid 後，執行時 effective UID 可變成 file owner：

```bash
ls -l /usr/bin/passwd
```

它讓一般 user 能透過受控程式執行需要的特權操作。Setuid 程式若有漏洞風險很高；Linux 通常忽略 shell script 的 setuid。

盤點系統上的 setuid 程式，並與已知基線比較：

```bash
sudo find / -xdev -perm -4000 -type f 2>/dev/null
```

若程式只需要單一特權，可改用 file capability，例如 `cap_net_bind_service` 只允許綁定特權 port。Capability 與 `no_new_privs` 的原理見[第 16 章](./16-container-internals.md)。

### setgid

- 用於 executable：effective GID 可變成 file group。
- 用於 directory：新建項目繼承 directory group，適合共享目錄。

```bash
chmod g+s shared-directory
```

### sticky bit

用於共享 directory 時，即使所有人都有 directory write，通常只有 file owner、directory owner 或 privileged user 能刪除/rename 各自檔案：

```bash
ls -ld /tmp
```

常見 `/tmp` mode 是 `1777`，最後顯示 `t`。

## 10. ACL

ACL 可為額外 user/group 指定權限：

```bash
getfacl PATH
setfacl -m u:someuser:r-- PATH
setfacl -m g:somegroup:rw- PATH
setfacl -m d:g:somegroup:rwx DIRECTORY
```

此章先在自己的檔案上練習，`someuser` 必須是系統實際存在的 user。

ACL 的 `mask` 限制 named user（owner 除外）與 group class 的有效權限。看到 `ls -l` mode 後有 `+` 時，應用 `getfacl` 檢查，不要只看 mode bits。

Default ACL 只對 directory 有意義，用來影響新建 child 的 ACL；不會自動 retroactively 修改既有項目。

## 11. sudo 與 least privilege

`sudo` policy 可限制誰能以哪個 user 執行哪些 command。不要直接手動用一般 editor 修改 `/etc/sudoers`；應使用 `visudo` 做 syntax check。

```bash
sudo -l
```

風險重點：

- 能以 root 執行 editor、shell、package manager、`find -exec` 等，常等同取得 root shell。
- Wildcard 與可控制 argument/path 可能造成 policy bypass。
- Environment variable 與 executable search path 需要控制。
- Least privilege 不只是 command 名稱，還包括 target、arguments、run-as user 與 audit。

## 12. 常見 Permission denied 排查

順序：

```bash
id
namei -l /full/path/to/file
stat /full/path/to/file
getfacl /full/path/to/file
findmnt -T /full/path/to/file
```

再確認：

- Process 實際以誰執行，不要只看登入 user。
- Parent directory 是否有 `x`。
- Filesystem 是否 read-only、`noexec`。
- ACL mask 是否限制有效權限。
- AppArmor/SELinux 是否 deny。
- File capability 或 service sandbox 是否影響。

不要先 `chmod 777`。它可能仍無法修好 read-only filesystem 或 security module 問題，卻新增資料外洩與竄改風險。

## Lab：設計共享目錄

不建立新 user，先用目前 user 與主要 group 模擬：

```bash
mkdir -p "$COURSE_HOME/ch03/shared"
chgrp "$(id -gn)" "$COURSE_HOME/ch03/shared"
chmod 2770 "$COURSE_HOME/ch03/shared"
touch "$COURSE_HOME/ch03/shared/report.txt"
mkdir "$COURSE_HOME/ch03/shared/archive"
stat -c '%A %a %U %G %n' "$COURSE_HOME/ch03/shared"/*
```

任務：

1. 解釋 `2770` 每一位數。
2. 驗證 child 是否繼承 group。
3. 將 `report.txt` 設為 owner/group 可讀寫，other 無權限。
4. 設定適當 umask，讓之後新檔預設為 `660`、新目錄為 `770`。
5. 使用 `namei -l` 檢查完整 path。
6. 如果系統有 ACL 工具，在自己的檔案增加 read-only named user ACL，再觀察 `getfacl`；沒有其他 user 可跳過。

## 自我測驗

1. Kernel 判斷 owner 時主要使用 username 還是 UID？
2. 為何優先用 `getent passwd` 而不是只 grep `/etc/passwd`？
3. Directory 的 `x` 代表什麼？
4. 為何沒有 file write permission 仍可能刪除檔案？
5. File owner bits 為 `---`、other 為 `r--`，owner 本人能讀嗎？
6. Umask `0027` 下，一般 file 與 directory 常得到什麼 mode？
7. setgid directory 的主要用途？
8. `/tmp` 為何常設 `1777` 而不是只有 `0777`？
9. Default ACL 會自動修改舊檔案嗎？
10. `chmod 777` 為何不是 permission denied 的合理通用解法？
11. Group membership 修改後，既有 shell 為何可能仍看不到？
12. `ls -l` mode 後的 `+` 通常提醒你檢查什麼？

## 詳解

<details>
<summary>展開答案</summary>

1. 主要是數字 UID。Name 是經 NSS 映射的人類可讀表示。
2. NSS 可從 local file、LDAP、SSSD 等多個 source 取得帳號。只 grep local file 會漏掉集中式 identity。
3. Traverse/search permission，允許通過目錄並存取已知名稱的 child；不等於列出名稱，列出主要需要 `r`。
4. 刪除是修改 parent directory 的 entry，主要檢查 directory 的 `w+x`。Sticky bit 等規則可再限制。
5. 不能。符合 owner 後使用 owner bits，不會因 other 更寬鬆而 fallback。
6. 常見 file 是 `640`，directory 是 `750`，來自建立 mode 與 mask 的 bitwise 計算。
7. 讓 directory 下新項目繼承該 directory 的 group，便於 team collaboration。
8. `0777` 讓所有人可刪除彼此檔案；sticky bit 限制刪除/rename 通常只能由 file owner、directory owner 或 privileged user 執行。
9. 不會。Default ACL 影響之後新建 child；既有項目要另外調整。
10. 它過度開放 confidentiality/integrity，且無法解決 ACL mask、read-only mount、AppArmor/SELinux、缺 parent traverse 等問題。
11. Group list 通常在 login/session 建立時載入 process credential。Parent shell 不會因資料庫更新自動改變，需新 session 或受控方式更新。
12. Extended ACL。應使用 `getfacl` 查看 named entries、default ACL 與 mask 的有效權限。

</details>

## 通過標準

- 能徒手計算 `640`、`750`、`2770`、`1777`。
- 能解釋 directory rwx 與 file rwx 的差異。
- 能用 identity、path、mode、ACL、mount/security 五個方向查 permission denied。
- 不以 `777` 當快捷修復。
