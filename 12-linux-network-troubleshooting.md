# 12. Linux 網路指令與分層 Troubleshooting

預估時間：4.5 小時

## 學習目標

- 熟悉 `ip`、`ss`、`dig`、`curl`、`openssl`、`tcpdump` 等工具。
- 對 DNS、route、TCP、TLS、HTTP 建立固定查障順序。
- 分辨 refused、timeout、reset、TLS error、HTTP 5xx。
- 能閱讀 packet capture 的 TCP handshake 與重傳線索。
- 以證據縮小範圍，不使用「可能是網路」當結論。

## 1. 先定義問題

開始下 command 前先問：

- 正確 URL/IP/port/protocol 是什麼？
- 何時開始？持續還是間歇？
- 所有 client、單一 subnet、單一 host 還是單一 process？
- IPv4、IPv6 都失敗嗎？
- 最近 deploy、DNS、certificate、firewall、route 有何變更？
- 錯誤發生在 resolve、connect、TLS、first byte 還是 response？
- 有無 proxy、VPN、service mesh、load balancer、NAT？

「連不上」至少可能是十種不同問題。

## 2. Interface 與 IP

```bash
ip -br link
ip -br address
ip -s link
```

要回答：

- 預期 interface 存在嗎？
- Administrative/link state？
- IP/prefix 正確嗎？
- RX/TX error/drop 是否增加？
- 是否在錯誤 network namespace？

只看 `UP` 不夠，address、route、VLAN、namespace、link lower state 都可能有問題。

## 3. Route

```bash
ip route
ip rule
ip route show table all
ip route get 1.1.1.1
```

`ip route get DEST` 直接顯示 kernel 針對特定 destination 預計選的 source、gateway、interface。多 NIC/VPN/policy routing 環境不要只看 default route。

常見錯誤：

- `Network is unreachable`：沒有匹配 route/interface。
- 選錯 source IP，return path 或 allowlist 不接受。
- 更精確 route 蓋過 default。
- Policy rule 導向不同 table。
- Asymmetric return path 被 stateful firewall/rp_filter 擋。

## 4. Neighbor

```bash
ip neigh show
ip neigh show dev eth0
```

如果 next hop 在 local link：

- `FAILED` 可能是 VLAN/subnet/link/ARP policy。
- 沒 entry 可先產生 traffic 再觀察。
- `STALE` 一般不是直接故障。
- Duplicate IP 可能造成 neighbor entry 在不同 MAC 間變動。

不要隨便 flush production neighbor table；先 capture ARP/NDP 與查看 switch MAC table。

## 5. DNS 與 NSS

```bash
grep '^hosts:' /etc/nsswitch.conf
getent ahosts example.com
cat /etc/resolv.conf
resolvectl status
resolvectl query example.com
dig example.com A
dig example.com AAAA
dig @1.1.1.1 example.com A
```

判讀：

| 結果 | 意義方向 |
|---|---|
| `NXDOMAIN` | 名稱不存在，或查到的 DNS view 認為不存在 |
| `SERVFAIL` | Resolver 無法完成，可能 upstream/DNSSEC/authoritative 問題 |
| Timeout | DNS server/path/firewall 無 response |
| `NOERROR` 無 answer | Name 可能存在但沒有該 record type |
| Public resolver 成功、system resolver 失敗 | 可能 local resolver/VPN/split DNS；不能直接改 8.8.8.8 |

內部 domain 不應交給 public resolver。`/etc/resolv.conf` 看到 `127.0.0.53` 常是 systemd-resolved stub，不是實際 upstream。

## 6. Port 與 Socket

```bash
ss -lnt
sudo ss -lntp
ss -lun
ss -tan state established
ss -s
lsof -nP -iTCP:443 -sTCP:LISTEN
```

Option：

- `-l` listen
- `-n` numeric，不做 name/service lookup
- `-t` TCP
- `-u` UDP
- `-p` process
- `-a` all

Server 查障要確認：

- Process listen 了嗎？
- Listen 在預期 protocol/port 嗎？
- `127.0.0.1`、specific IP、`0.0.0.0` 或 `[::]`？
- Process 在 host 還是 container namespace？
- Port 被其他 process 占用嗎？

## 7. Connect Test

```bash
nc -vz -w 3 example.com 443
```

| 症狀 | 目前可推論 | 下一步 |
|---|---|---|
| Refused | 對端/中間設備主動 reject，常見無 listener | Server `ss`、bind、port、service log、reject rule |
| Timeout | SYN/response 被 drop、route/return path、server 無回應 | 兩端 capture、firewall、route、listener/resource |
| Reset | Peer/中間設備送 RST | Capture 確認來源、application/proxy log |
| Connect success | TCP 建立 | 繼續 TLS/application，不能宣告服務完整健康 |

不要只靠 client error 決定是哪個 firewall。Capture client 與 server 可判斷 SYN 到哪裡、SYN-ACK 是否回來。

## 8. Ping、Tracepath、Traceroute

```bash
ping -c 4 1.1.1.1
tracepath example.com
traceroute example.com
```

- Ping 測 ICMP echo，不是 TCP/application。
- Traceroute 依 TTL/hop limit 與 ICMP/UDP/TCP probe 顯示 path。
- 中間 `*` 可能只是不回覆 probe，後面 hops 若出現代表仍 forwarding。
- ECMP、firewall、asymmetric path 使每次 path 不同。
- `tracepath` 可提供 path MTU 線索。

## 9. HTTP 與 Curl

```bash
curl -v https://example.com/
curl -I https://example.com/
curl -L https://example.com/
curl --connect-timeout 3 --max-time 10 https://example.com/
```

Timing：

```bash
curl -sS -o /dev/null \
  -w 'code=%{http_code} remote=%{remote_ip} dns=%{time_namelookup}s connect=%{time_connect}s tls=%{time_appconnect}s first_byte=%{time_starttransfer}s total=%{time_total}s\n' \
  https://example.com/
```

`--resolve` 暫時指定 hostname:port 到 IP，同時保留 HTTP Host 與 TLS SNI：

```bash
curl --resolve example.com:443:DESTINATION_IP https://example.com/
```

這可分離 DNS path，但成功不代表 production DNS root cause 已確定。

`curl -k` 跳過 certificate verification，只能作受控診斷，不能作正式修復。

HTTP status：

- 4xx 通常表示 request/client/auth/policy 類問題，但可由 proxy 產生。
- 502 常見 proxy 收到 upstream 無效 response/連線錯誤。
- 503 常見 service unavailable/no healthy upstream/overload。
- 504 常見 gateway 等 upstream timeout。

Status 只是起點，要看 response headers/body、request ID 與哪一層產生。

## 10. TLS 與 OpenSSL

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null
```

只看 certificate：

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

常見問題：

- Certificate 過期/尚未生效。
- SAN 不含 hostname。
- Intermediate chain 不完整。
- Client trust store 缺 CA。
- SNI 缺失拿到 default certificate。
- TLS version/cipher 不相容。
- Client/server clock 錯誤。
- Corporate proxy interception。

TCP success 只證明 transport；TLS 仍可失敗。

## 11. Firewall 與多層 Policy

Linux 現代系統常用 nftables，亦可能有 iptables compatibility、ufw、firewalld：

```bash
sudo nft list ruleset
sudo iptables -S
sudo ufw status verbose
```

只讀其中系統實際使用的工具。不要同時隨意修改多套 frontend/backend。

實際 traffic 可能經過：

- Host firewall
- Cloud security group/firewall
- Network ACL
- Load balancer listener/security policy
- Kubernetes NetworkPolicy/service mesh
- Corporate proxy/VPN
- Application allowlist

`DROP` 常表現 timeout；`REJECT` 可回 ICMP unreachable 或 TCP RST，較快失敗。這是常見情況，不是所有設備都一致。

## 12. Tcpdump

```bash
sudo tcpdump -D
sudo tcpdump -i any -nn -c 20
sudo tcpdump -i any -nn 'host 1.1.1.1'
sudo tcpdump -i any -nn 'tcp port 443'
sudo tcpdump -i any -nn 'udp port 53 or tcp port 53'
sudo tcpdump -i any -nn -w "$COURSE_HOME/ch12.pcap" 'tcp port 443'
sudo tcpdump -nn -r "$COURSE_HOME/ch12.pcap"
```

常見 filter：

- `host`、`src host`、`dst host`
- `net 10.0.0.0/8`
- `port`、`src port`、`dst port`
- `tcp`、`udp`、`icmp`
- `and`、`or`、`not`

Capture 位置很重要。Client 看到 SYN 送出，不代表 server NIC 收到；server 收到並回 SYN-ACK，不代表 client 收到。兩端 capture 是定位中間 path 的強證據。

注意 offload、namespace、interface、snap length、packet loss。Pcap 可能含 token、cookie、內部 DNS 與明文資料，應依政策保護。

## 13. TCP Capture 基本判讀

```text
SYN ->
    <- SYN,ACK
ACK ->
```

情境：

- Client 重送 SYN，server 完全沒看到：client 到 server path 中間。
- Server 看到 SYN 並回 SYN-ACK，client 沒看到：return path。
- Client 收到立即 RST：目標或中間設備拒絕。
- Handshake 完成，之後 application 無 response：問題已高於 connect，查 TLS/app/dependency。
- Duplicate ACK/retransmission：可能 packet loss、reordering、capture artifact；需量化與雙端對照。

## 14. Local 綜合 Lab

建立 server：

```bash
export COURSE_HOME="/tmp/linux-course-$USER"
mkdir -p "$COURSE_HOME/ch12/www"
printf '<h1>network lab</h1>\n' > "$COURSE_HOME/ch12/www/index.html"
python3 -m http.server 18120 \
  --bind 127.0.0.1 \
  --directory "$COURSE_HOME/ch12/www" \
  > "$COURSE_HOME/ch12/server.log" 2>&1 &
SERVER_PID=$!
```

任務 A：

1. 故意連 `127.0.0.1:18121`，記錄 refused/timeout。
2. 用 `ss` 找真正 listener 與 process。
3. 連 18120，取得 status、remote IP、total time。
4. 說明 bind `127.0.0.1` 為何不能讓 remote host 直接連入。

任務 B：

1. `training.invalid` 正常不由 public DNS 解析。
2. 執行 `getent ahosts training.invalid` 與 `dig training.invalid`。
3. 使用以下方式繞過 DNS，但不改 `/etc/hosts`：

```bash
curl --noproxy '*' --resolve training.invalid:18120:127.0.0.1 \
  http://training.invalid:18120/
```

4. 解釋這只證明 local TCP/HTTP endpoint 可用，不證明 DNS 的細部 root cause。

任務 C（有 sudo 時）：

1. Terminal A：`sudo tcpdump -i lo -nn 'tcp port 18120'`
2. Terminal B：對 18120 發 request。
3. 找 SYN、SYN-ACK、ACK 與關閉流程。
4. 停止 server 後再 request，比較 RST。

清理：

```bash
kill -TERM "$SERVER_PID"
```

## 15. 固定 Troubleshooting Checklist

```text
[ ] 目標 hostname/IP/port/protocol 正確
[ ] 問題時間、範圍、變更已確認
[ ] Interface/IP 正確
[ ] Route/source/gateway 正確
[ ] Neighbor 正常
[ ] NSS/DNS 有預期答案
[ ] TCP/UDP port 與 listener 正確
[ ] Firewall/NAT/LB/return path 已檢查
[ ] TLS SNI/certificate/trust/time 正常
[ ] HTTP status/header/body/request ID 已取得
[ ] Application/dependency log 與 metrics 已對照
[ ] 兩端 packet capture 支持推論
[ ] 緩解、root cause、預防分開記錄
```

## 自我測驗

1. `ip route get` 比只看 default route 多回答什麼？
2. `getent` 有答案但 `dig` 沒答案是否可能？
3. `ss -lntp` 的 `l n t p` 各代表什麼？
4. Listen 在 `127.0.0.1` 與 `0.0.0.0` 差別？
5. Connection refused 常代表什麼？
6. Timeout 能直接證明是 firewall 嗎？
7. Ping 失敗但 curl 成功是否矛盾？
8. `curl --resolve` 保留哪兩個重要 hostname 語意？
9. 為何不應用 `curl -k` 當修復？
10. HTTP 503 是否表示 DNS/TCP/TLS 一定失敗？
11. OpenSSL `-servername` 用途？
12. Client capture 有 SYN，能證明 server 收到嗎？
13. Server 回 SYN-ACK 但 client 沒收到，優先看哪個方向？
14. Pcap 為何是敏感資料？
15. 為何 troubleshooting 要記錄每個 command 的預期結果？

## 詳解

<details>
<summary>展開答案</summary>

1. 它針對特定 destination 套用 rule/table，顯示實際預計使用的 source、gateway、interface，不只靜態 default。
2. 可能。NSS 可從 `/etc/hosts`、mDNS、LDAP 等來源；dig 只問 DNS。
3. Listening、numeric、TCP、process。
4. Loopback 只接受本機 IPv4 loopback destination；wildcard 接受本機所有 IPv4 interface 上該 port，仍受 firewall/namespace 影響。
5. 對端或中間設備主動拒絕，常見沒有 listener、bind/port 錯或 reject rule；仍需 server/capture 證據。
6. 不能。Drop firewall 是可能之一，也可能 route、return path、server overload、NAT state、packet loss。
7. 不矛盾。ICMP echo 可被擋，TCP/HTTP 仍允許。
8. HTTP Host header 與 TLS SNI，讓 virtual hosting/certificate 選擇仍依 hostname。
9. 它關閉身份驗證，隱藏 expired/SAN/chain/trust/MITM 問題，正式使用會降低安全性。
10. 不是。收到 HTTP 503 表示 client 至產生 response 的 HTTP server/proxy 路徑已完成 DNS（若使用名稱）、transport 與可能的 TLS；問題常在 upstream/overload/policy。
11. 傳送 SNI hostname，讓共用 IP 的 server 選正確 virtual host/certificate。
12. 不能，只證明封包經過 client capture point。中間可能 drop。
13. Return path，包括 server route、egress firewall、NAT、network ACL、client ingress。
14. 可含內部 topology、DNS、payload、token/cookie、使用者資料與可重播資訊。
15. 預期結果讓每一步對應假設；實際不同時才能改變方向，避免無順序蒐集大量 output。

</details>

## 通過標準

- 能依 interface、route、neighbor、DNS、port、TLS、HTTP 的順序查障。
- 能分辨 refused、timeout、RST、5xx 的證據邊界。
- 能用 `curl -w` 與 OpenSSL 拆分階段。
- 能從雙端 capture 說明 packet 停在哪一段。
