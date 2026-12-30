# 13. Package、SSH、Firewall 與 Linux 基本安全

預估時間：3.5 小時

## 學習目標

- 理解 Debian/Ubuntu package、repository、dependency 與更新流程。
- 區分 SSH user key、host key、known_hosts、agent。
- 能分析 SSH authentication 與連線問題。
- 理解 firewall、least privilege、patching、time sync、audit 的基礎。
- 建立一份不破壞主機的安全 baseline。

開始本章前初始化 sandbox：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch13"
```

## 1. Package 解決什麼問題

Package 不只是壓縮檔，通常包含：

- 檔案與安裝位置
- Name、version、architecture
- Dependency/conflict
- Maintainer scripts
- Configuration/conffile metadata
- Signature/repository trust chain

Ubuntu/Debian 常見層次：

- `dpkg`：操作本機 `.deb` 與 package database 的低層工具。
- `apt`/`apt-get`：repository、dependency resolution、下載與安裝。
- Repository：提供 signed metadata 與 packages。

## 2. 查詢 Package

```bash
apt list --installed
apt-cache policy curl
apt-cache show curl
dpkg -l curl
dpkg -L curl
dpkg -S /usr/bin/curl
```

- `dpkg -L`：package 安裝了哪些 path。
- `dpkg -S`：某 path 屬於哪個 package。
- `apt-cache policy`：installed/candidate version 與來源 priority。

不要只用 `curl --version` 判斷 package patch level。Distribution 可能 backport security fix 而保留 upstream major/minor version，需看 distro package changelog/security advisory。

## 3. Update 與 Upgrade

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
```

- `apt update` 更新 repository metadata，不是升級已安裝 package。
- `apt upgrade` 安裝可升級 package，仍需看 proposed changes。
- Kernel/library 更新可能需要 reboot 或 restart dependent services 才使用新 code。

Production patch 流程應包含：

1. Asset 與版本盤點。
2. Security severity、exposure、exploitability。
3. Test/canary。
4. Backup/rollback/rebuild plan。
5. Maintenance/HA/drain。
6. 驗證 running process 是否載入新版本。
7. Monitoring 與 audit evidence。

盲目延後所有 patch 和立即升級全部 package 都不是成熟策略。

## 4. Repository Trust

APT 透過 signed repository metadata 驗證來源。安全原則：

- 不使用不明 curl-pipe-shell 安裝指令。
- 不關閉 signature verification 解決錯誤。
- Third-party repository 要確認 owner、key、scope、更新責任。
- Repository signing key 應限制到特定 source，而不是全域信任。
- Package 安裝 script 可能以 root 執行，等同高權限 code execution。

## 5. SSH 架構

SSH 連線有兩種不同身份驗證方向：

1. **Server 驗證 client user：** password、public key、certificate、MFA 等。
2. **Client 驗證 server：** server host key 與 `known_hosts`，防止連到假主機。

不要把 user public key 和 server host key 混在一起。

常見檔案：

| Path | 用途 |
|---|---|
| `~/.ssh/id_ed25519` | User private key，不可分享 |
| `~/.ssh/id_ed25519.pub` | User public key，可部署到 server |
| `~/.ssh/authorized_keys` | Server 上允許登入該 account 的 public keys |
| `~/.ssh/known_hosts` | Client 記住的 server host keys |
| `~/.ssh/config` | Client connection settings |
| `/etc/ssh/sshd_config` | OpenSSH server config，可能 include drop-in |
| `/etc/ssh/ssh_host_*` | Server host private/public keys |

## 6. 產生 User Key

練習 key 只放 sandbox：

```bash
mkdir -p "$COURSE_HOME/ch13"
ssh-keygen -t ed25519 \
  -f "$COURSE_HOME/ch13/lab_ed25519" \
  -C 'linux-course-lab'
```

實務 private key 應使用 passphrase，並透過 agent/硬體金鑰管理。Lab 可自行決定是否輸入短期 passphrase。

```bash
ls -l "$COURSE_HOME/ch13"/lab_ed25519*
ssh-keygen -lf "$COURSE_HOME/ch13/lab_ed25519.pub"
```

預期 private key mode 應嚴格，public key 可公開讀。絕不把 private key 內容貼到 ticket/chat/repository。

## 7. SSH 連線與 Debug

```bash
ssh user@host
ssh -p 2222 user@host
ssh -i ~/.ssh/id_ed25519 user@host
ssh -v user@host
ssh -vvv user@host
```

Debug output 可回答：

- DNS 解析到哪個 IP？
- TCP connect 是否成功？
- Server 提供哪個 host key？
- Client offer 哪些 user keys？
- Server 接受哪種 authentication method？

Debug log 仍可能含 username、hostname、path 與內部資訊，分享前遮蔽。

## 8. Host Key Verification

第一次連線顯示 fingerprint 時，不應無條件輸入 yes。應透過可信管道比對 server host key fingerprint，例如 cloud console、CMDB、管理員公告。

Host key changed 可能是：

- Server 重建/rotate key。
- IP/hostname 指向新主機。
- Load balancer/backend 設計不一致。
- DNS/hosts 污染。
- Man-in-the-middle attack。

不要直接 `rm ~/.ssh/known_hosts` 清掉所有信任紀錄。先驗證原因，再用精確方式更新：

```bash
ssh-keygen -F hostname
ssh-keygen -R hostname
```

`ssh-keyscan` 只能抓到目前 path 上對方提供的 key，不能自己建立身份可信性；fingerprint 仍要透過可信來源驗證。

## 9. SSH File Permission

OpenSSH 可能拒絕過度寬鬆的 private key、home、`.ssh`、`authorized_keys`：

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

實際還要檢查 owner、ACL、parent directory、mount 與 sshd `StrictModes`。不要在不知道內容時遞迴 `chmod 700 ~/.ssh/*`，public/config/known_hosts 的合理 mode 可以不同。

## 10. SSH Agent 與 Forwarding

```bash
ssh-add -l
ssh-add ~/.ssh/id_ed25519
```

Agent 保管解密後 key 的簽章能力，避免每次讀 private key。Agent forwarding 讓 remote host 可透過 forwarding socket 請本地 agent 簽章；若 remote host 被入侵，攻擊者在 session 期間可能濫用 agent。

優先考慮 ProxyJump、短期 certificate、bastion、workload identity，不要全面啟用 agent forwarding。

```bash
ssh -J bastion.example.com app.internal
```

## 11. SSH Server 設定檢查

只讀取 effective config：

```bash
sudo sshd -T
sudo sshd -t
```

- `sshd -t` 檢查 syntax/key sanity。
- `sshd -T` 輸出 effective config；Match 條件需用額外參數模擬特定 connection。

常見 hardening 方向，不能直接套用所有環境：

- 禁止直接 root login 或限制方法。
- 優先 public key/certificate/MFA。
- 限制允許 user/group/source network。
- 停用不需要的 forwarding/subsystem。
- 保持 OpenSSH patch。
- Log 與 alert brute force/異常來源。
- 修改 default port 只能減少 noise，不是主要 security control。

改設定前保留既有 session、測試 `sshd -t`，並準備 out-of-band console，避免把自己鎖在主機外。

## 12. Firewall 基礎

Firewall policy 通常依 direction、interface、source/destination、protocol、port、connection state 決定 action。

```bash
sudo nft list ruleset
sudo ufw status verbose
sudo iptables -S
```

不要在不確定 backend 時同時修改 nftables、iptables、ufw、firewalld。Cloud 還有 security group/NACL/LB policy，多層都要檢查。

Stateful firewall 可識別 established/related traffic。只開 inbound destination 22 不代表所有 return traffic 規則都正確，也要考慮 egress、NAT 與 ephemeral port。

## 13. 最小權限與 Attack Surface

主機 baseline：

```bash
ss -lntup
systemctl list-unit-files --state=enabled
sudo -l
findmnt
```

問題：

- 哪些 service 對 `0.0.0.0`/`[::]` listen？真的需要 remote access 嗎？
- 哪些 package/service 已不使用？
- Service 是否能使用 dedicated user、read-only path、capability 而非 root？
- Secret 是否放在 world-readable file/environment/command line？
- Admin access 是否有 MFA、short-lived credential、audit？

移除 attack surface 前要確認 dependency 與 rollback，不要直接停掉不認識的 system service。

## 14. Time Synchronization

時間錯誤會造成 TLS、Kerberos、signed request、log correlation、certificate 與 distributed system 問題：

```bash
timedatectl
timedatectl timesync-status
chronyc tracking
```

工具依系統使用 systemd-timesyncd、chrony、ntpd。不要在 production 任意大幅 step 時間，可能影響 database、scheduler、lease；遵循 time service policy。

## 15. Security Baseline Lab

建立報告，不做修改：

1. OS/kernel/package source 與可更新套件數。
2. 對外 listen 的 TCP/UDP sockets 與 owner process。
3. Enabled/failed services。
4. SSH effective config 中 root login、password auth、public key auth 設定。
5. Firewall frontend/backend 是否啟用，主要 inbound policy。
6. Time sync 狀態。
7. 目前 user 的 sudo scope。
8. 找一個不必要暴露的假設風險，寫出「證據、影響、修復、回滾、驗證」。

不要將完整報告公開，先遮蔽 hostname、IP、user、rule、repository、key fingerprint 等敏感資訊。

## 自我測驗

1. `apt update` 是否升級已安裝 package？
2. Distribution package version 看起來舊，是否必然沒有 security fix？
3. 安裝第三方 package 為何等同高權限 trust decision？
4. SSH user key 與 host key 解決哪兩種不同驗證？
5. 哪個 key 可以放進 `authorized_keys`？
6. Host key changed 時為何不能直接刪掉整份 known_hosts？
7. `ssh-keyscan` 能獨立證明 server 身份嗎？
8. Private key 為何通常需嚴格 permission？
9. Agent forwarding 有何主要風險？
10. 修改 sshd 前為何要保留 console/現有 session？
11. SSH 改成非 22 port 是否等同安全？
12. Host firewall allow 了，cloud connection 是否一定成功？
13. 為何要盤點 wildcard listen socket？
14. 系統時間錯誤可能影響哪些安全/維運功能？

## 詳解

<details>
<summary>展開答案</summary>

1. 不會。它更新 repository metadata；upgrade 才安裝更新。
2. 不必然。Distribution 常 backport patch，需查 package release/changelog/security advisory，而不是只比 upstream version string。
3. Package maintainer scripts 可在安裝時以 root 執行，package files 也會進入 trusted execution path。
4. User public key 讓 server 驗證 client/account；server host key 讓 client 驗證連到正確 server。
5. User public key，不是 private key，也不是 server host private key。
6. Changed key 可能是攻擊或錯誤指向。清掉所有 entries 會失去其他 host 的信任紀錄，應先可信比對再精確更新。
7. 不能。它只顯示目前 network path 上 endpoint 提供的 key，MITM 也可提供自己的 key；需 out-of-band trust。
8. 持有 private key 通常可代表 user 簽章登入。過度寬鬆會被其他 user 讀取，OpenSSH 也可能拒用。
9. Compromised remote host 可在 forwarding session 期間要求 agent 對 challenge 簽章，利用你的身份跳到其他主機。
10. 設定錯誤可能中斷新連線。現有 session與 out-of-band console 是修復路徑，還應先 `sshd -t`。
11. 不是。只能減少自動掃描 noise，不能取代 authentication、patch、allowlist、MFA、monitoring。
12. 不一定。Cloud SG/NACL、route、LB、host firewall、service bind、return path 都可能擋。
13. `0.0.0.0`/`[::]` 可能把管理介面暴露到不預期 network，應確認 necessity 與 firewall。
14. TLS certificate、Kerberos、token/signature validity、scheduler、lease、database ordering、log correlation、incident timeline。

</details>

## 通過標準

- 能查 package source、owner file 與 update 狀態。
- 能清楚區分 user key、host key、agent、known_hosts。
- 能用 SSH verbose output 定位 DNS/TCP/host key/user auth 階段。
- 能提出主機安全 baseline，而不是只列「關 root、改 port」。
