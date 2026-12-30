# 09. TCP/IP、Ethernet、ARP、DNS、DHCP 與 NAT

預估時間：4.5 小時

## 學習目標

- 用實務分層說明一次 request 如何從 application 到 wire。
- 理解 MAC、IP、port 各自解決的問題。
- 說明 ARP/NDP、DHCP、DNS、routing、NAT 的角色。
- 理解 TCP handshake、retransmission、flow/congestion control 與 UDP 差異。
- 能從症狀判斷問題比較可能落在哪一層。

## 1. 分層不是為了背名稱

實務常用 TCP/IP 四層或簡化五層：

| 層次 | 主要資料單位 | 解決的問題 | 例子 |
|---|---|---|---|
| Application | Message/data | 應用語意與資料格式 | DNS、HTTP、SSH |
| Transport | Segment/datagram | Process-to-process、可靠性 | TCP、UDP、port |
| Network | Packet | 跨網段定址與 routing | IPv4、IPv6、ICMP |
| Link | Frame | 同一 link 傳輸 | Ethernet、Wi-Fi、MAC、VLAN |
| Physical | Bit/signal | 電、光、無線訊號 | Cable、fiber、radio |

OSI 七層有助溝通，但事故不會因背出七層就自動解決。重點是每層的 header、state、failure mode 與工具。

## 2. Encapsulation

送出 HTTP request 時，概念上：

```text
HTTP message
  -> TCP header + data = TCP segment
  -> IP header + segment = IP packet
  -> Ethernet header/trailer + packet = Ethernet frame
  -> bits/signals
```

接收端反向拆解。每個中間 router 通常會更換 link-layer frame，但 IP source/destination 多半保持，除非經過 NAT/tunnel 等功能。

## 3. MAC、IP、Port

### MAC address

- Link-layer identifier，常為 48-bit。
- Switch 在同一 L2 domain 依 destination MAC forwarding。
- MAC address 不負責 Internet-wide routing。

### IP address

- Network-layer logical address。
- Prefix 決定 network，router 依 destination prefix 選 route。
- IPv4 32-bit；IPv6 128-bit。

### Port

- TCP/UDP 16-bit number，範圍 0 到 65535。
- Server 常 listen known port；client 通常使用暫時的 ephemeral source port。
- TCP 與 UDP 的 port namespace 分開，例如 TCP/53 和 UDP/53 可同時存在。

TCP connection 常以 5-tuple 識別：protocol、source IP、source port、destination IP、destination port。

## 4. IPv4 address 類型

RFC 1918 private ranges：

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

其他常見：

| Range | 用途 |
|---|---|
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | IPv4 link-local，常見於自動設定失敗/無 DHCP |
| `0.0.0.0/0` | Route 中表示所有 IPv4 destination |
| `0.0.0.0` | Bind 時常表示所有本機 IPv4 address；不是正常 remote destination |
| `224.0.0.0/4` | Multicast |
| `255.255.255.255` | Limited broadcast |

Private 不等於安全。它只表示不在 public Internet 直接 globally routed，仍需 firewall、identity、encryption 與 segmentation。

## 5. Interface 與 address

```bash
ip -br link
ip -br address
ip -s link
```

- Interface 可為 physical NIC、loopback、bridge、bond、VLAN、veth、tunnel。
- 一個 interface 可有多個 IPv4/IPv6 address。
- `UP` 是 administrative state；`LOWER_UP` 代表 lower-layer link state，但 virtual interface 語意可能不同。
- RX/TX error/drop 的累積值要看是否持續增加及 baseline。

## 6. 同網段還是交給 Gateway

Host 要送到 destination IP 時：

1. 依 routing table 做 longest prefix match。
2. 若 destination 在 directly connected route，解析 destination 自身的 L2 address。
3. 若走 gateway，解析 gateway 的 L2 address。
4. Ethernet destination MAC 是 next hop，不一定是最終 destination host。
5. IP destination 仍是最終 host，除非 NAT/tunnel 改寫。

```bash
ip route
ip route get 1.1.1.1
```

## 7. ARP 與 IPv6 Neighbor Discovery

IPv4 ARP 在 local broadcast domain 查詢「誰擁有這個 IPv4，請回覆 MAC」。

```bash
ip neigh show
```

常見 neighbor states：

- `REACHABLE`：近期確認可達。
- `STALE`：entry 尚可用，但需要時可能重新確認，不等於故障。
- `DELAY`/`PROBE`：正在確認。
- `FAILED`：解析失敗。

IPv6 使用 ICMPv6 Neighbor Discovery，不使用 ARP。NDP 還處理 router discovery、address resolution、duplicate address detection 等。

ARP spoofing 是 L2 security 問題；交換網路可使用 DHCP snooping、Dynamic ARP Inspection 等能力，但要正確規劃 trusted ports。

## 8. Routing

```bash
ip route show
ip -6 route show
ip route get 8.8.8.8
```

Route 包含 destination prefix、next hop、outgoing interface、metric/source/table 等。選擇基本原則：

1. Policy routing rule 先決定查哪張 table。
2. 在 table 中做 longest prefix match。
3. 同 prefix 可能再比較 metric 或使用 multipath。

Default route 是 `0.0.0.0/0`，因為 prefix 最短，只有沒有更精確 route 時才匹配。

Return path 同樣重要。Request 能到 server，但 server 沒有回 client 的 route、被 reverse-path/filter 擋或 asymmetric path policy 不接受，連線仍失敗。

## 9. DHCP

IPv4 DHCP 常簡化為 DORA：

1. Discover：client 尋找 server。
2. Offer：server 提供 address/option。
3. Request：client 請求其中一個 offer。
4. Acknowledge：server 確認 lease。

DHCP 通常還提供 subnet mask、default gateway、DNS server、lease time、search domain 等 options。Client 與 server 不同 subnet 時，由 DHCP relay 將 request 轉送。

取得 `169.254.x.x` 常表示沒有成功取得正常 IPv4 設定，但不能只靠這點判定 DHCP server 壞了；也可能 interface policy 本來就只用 link-local。

```bash
networkctl status
nmcli device show
```

實際工具依系統使用 systemd-networkd、NetworkManager、netplan 或 cloud agent 而不同。

## 10. DNS

DNS 將名稱對應到資料，不只 IP：

| Record | 用途 |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias 到另一個 canonical name |
| MX | Mail exchanger |
| NS | Zone authoritative nameserver |
| TXT | Arbitrary text，常用驗證/policy |
| PTR | Reverse lookup |
| SOA | Zone authority 與 timing metadata |

Recursive resolver 代表 client 查詢，必要時從 root、TLD、authoritative server 取得答案並 cache。Stub resolver 是 host/application 端較簡單的 resolver。

TTL 控制 cache 可保留多久，但實際 resolver/application 可能有上下限或自己的 cache。DNS 變更不是按下儲存就全球同時生效。

```bash
getent ahosts example.com
resolvectl query example.com
dig example.com A
dig example.com AAAA
dig example.com NS
dig +trace example.com
```

`getent` 走 NSS，最接近一般 system lookup；`dig` 直接查 DNS。兩者回答的問題不同。

遷移服務 IP 的安全順序：

1. 把 TTL 降低，例如 3600 秒改為 60 秒。
2. **等待至少一個舊 TTL**（3600 秒），讓舊紀錄從 cache 過期。
3. 切換 record，舊服務繼續執行。
4. 確認舊服務已沒有流量再下線，之後把 TTL 調回。

跳過第 2 步，降低 TTL 就沒有作用。部分 client 會長時間保留解析結果或連線，所以要以實際流量判斷，不能只算時間。

**Split-horizon DNS**：同一名稱依查詢來源回傳不同答案，例如內網得到 private IP、外部得到 NXDOMAIN 或 public IP。案例見[第 15 章](./15-comprehensive-troubleshooting.md) Case 5。

## 11. NAT

NAT 會改寫 packet address/port：

- SNAT：改 source，private client 出 Internet 常見。
- DNAT：改 destination，port forwarding/load balancer 常見。
- PAT/NAPT：多個 connection 共用 address，以 port 區分。

NAT gateway 通常維護 connection tracking state，return traffic 才能反向轉換。

NAT 不等於 firewall：

- NAT 解決位址轉換。
- Firewall 根據 policy allow/drop/reject。
- 同一設備可同時做兩者，仍是不同功能。

NAT 常見限制：ephemeral/SNAT port exhaustion、idle timeout、protocol payload 含 address、失去 end-to-end source visibility。

## 12. TCP

TCP 提供有序、可靠的 byte stream。它不保留 application message boundary。

Three-way handshake：

```text
Client -> Server  SYN      seq=x
Server -> Client  SYN-ACK  seq=y ack=x+1
Client -> Server  ACK      ack=y+1
```

為何不是 two-way：雙方都要同步自己的 initial sequence number，並確認彼此收發路徑。

常見 flags：

- SYN：建立 connection。
- ACK：acknowledgement field 有效。
- FIN：正常關閉一個方向。
- RST：立即 reset/拒絕或異常狀態。
- PSH：提示儘快把資料交 application，不應被過度解讀成 message boundary。

TCP 還有：

- Retransmission：未被 ACK 的資料重送。
- Flow control：receiver window 防止壓垮接收端。
- Congestion control：調節送入 network 的量。
- MSS：TCP payload segment 尺寸協商。
- Keepalive：可選的 idle connection 探測，不等於 application health check。

## 13. TCP state

```bash
ss -tan
ss -s
```

| State | 意義 |
|---|---|
| LISTEN | Server 等待新 connection |
| SYN-SENT | Client 已送 SYN |
| SYN-RECV | 收到 SYN 並回 SYN-ACK |
| ESTABLISHED | Connection 建立，可傳資料 |
| FIN-WAIT-* | Active close 端等待關閉流程 |
| CLOSE-WAIT | 已收到對方 FIN，等待本地 application close |
| TIME-WAIT | Active close 後保留一段時間處理舊 segment |

大量 CLOSE-WAIT 常表示 application 沒有及時 close socket。大量 TIME-WAIT 不一定是故障，要看 connection rate、port、reuse policy、NAT/load balancer 與實際 error。

## 14. UDP

UDP 是 connectionless datagram：

- 沒有 handshake。
- 不保證送達、順序、去重。
- 保留 datagram boundary。
- Application 可自行實作 retry、ordering、congestion behavior。

DNS 常用 UDP，但大 response、truncation、zone transfer 或 policy 可改用 TCP。QUIC 在 UDP 上由 userspace 實作可靠性、TLS 與 multiplexing。

## 15. ICMP

ICMP 傳遞 network control/error 與診斷資訊，例如 echo、destination unreachable、time exceeded、packet too big。

- Ping 成功只證明 ICMP echo 往返。
- Ping 失敗不代表 TCP/443 一定失敗。
- 完全封鎖 ICMP 可能破壞 Path MTU Discovery 等功能。

## 16. MTU 與 Fragmentation

MTU 是 link 可承載的最大 network packet 尺寸。常見 Ethernet MTU 1500，但 tunnel/VPN/VXLAN 會增加 outer header，需調整 inner MTU 或 underlay jumbo frame。

症狀可能是小 request 正常，大 response、TLS handshake 或特定 payload 卡住。IPv4 router 可在允許時 fragmentation；IPv6 router 不做中途 fragmentation，依 ICMPv6 Packet Too Big 進行 PMTUD。

```bash
ip link show
tracepath example.com
```

## 17. HTTP 與 TLS 的位置

典型 HTTPS：

1. DNS 解析 hostname。
2. Route/ARP 找 next hop。
3. TCP connect 到 443；HTTP/3/QUIC 是 UDP。
4. TLS 協商版本、cipher、SNI、certificate、key。
5. HTTP request/response。
6. Proxy/application 呼叫 dependency。

所以 HTTP 503 表示已經比 DNS/TCP 走得更遠；`Could not resolve host` 則還沒進 TCP。

TLS handshake、憑證鏈、load balancer 與 SNAT port 計算見[第 17 章](./17-http-tls-and-load-balancing.md)。

## Lab：追蹤一次 Request

選 `https://example.com/`，依序記錄：

1. NSS 與 DNS 得到的 IPv4/IPv6。
2. 對其中一個 IP，kernel 選的 source、gateway、interface。
3. Gateway/destination neighbor state。
4. TCP/443 是否可連線。
5. TLS certificate subject、issuer、SAN、有效期。
6. HTTP status、remote IP、DNS/connect/TLS/first byte/total time。
7. 畫出 application、transport、network、link 每層的 source/destination。

可用 command：

```bash
getent ahosts example.com
dig +short example.com A
ip route get DESTINATION_IP
ip neigh
nc -vz example.com 443
openssl s_client -connect example.com:443 -servername example.com </dev/null
curl -sS -o /dev/null -w 'code=%{http_code} remote=%{remote_ip} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' https://example.com/
```

## 自我測驗

1. Switch 主要依 MAC 還是 destination IP forwarding Ethernet frame？
2. Router 每一跳改變的通常是 Ethernet destination 還是最終 IP destination？
3. Host 要送不同 subnet 時，ARP 查最終 server 還是 gateway？
4. `0.0.0.0:8080` 作為 listen address 代表什麼？
5. `STALE` neighbor 是否必然故障？
6. Default route 為何不會搶過 `/24` route？
7. DHCP 除 IP 外通常還提供哪些資訊？
8. `getent` 與 `dig` 的主要差異？
9. NAT 與 firewall 是否相同？
10. TCP handshake 三步為何需要雙方 sequence number？
11. TCP 是否保留 application message boundary？
12. 大量 CLOSE-WAIT 常提醒什麼？
13. UDP 是否完全不能做可靠傳輸？
14. Ping 失敗是否可直接宣告網站 down？
15. 為何 tunnel 常造成 MTU 問題？

## 詳解

<details>
<summary>展開答案</summary>

1. L2 switch 主要依 destination MAC 與 MAC table forwarding；L3 switch/router 才做 IP routing。
2. 每個 L2 segment 通常重建 frame，因此 source/destination MAC 改變；end-to-end IP 多半維持，除非 NAT/tunnel 等改寫。
3. 查 next-hop gateway 的 MAC。IP destination 仍是最終 server。
4. Server 接受所有本機 IPv4 interface 上目的 port 8080 的連線，仍受 route/firewall/namespace 影響。
5. 不必然。它只是近期未確認，使用時可重新 probe。持續 FAILED 或 traffic 異常才值得深入。
6. Routing 使用 longest prefix match，`/24` 比 `/0` 精確。
7. Subnet mask/prefix、default gateway、DNS、lease、search domain 等 options。
8. `getent` 經 NSS，可能查 files、DNS、mDNS/LDAP 等；`dig` 直接發 DNS query，可指定 resolver/record type。
9. 不同。NAT 改寫 address/port，firewall 執行 allow/drop/reject policy。
10. TCP 是雙向 byte stream，雙方各自選 initial sequence number；三步確認彼此都收到對方的同步資訊。
11. 不保留。Application 要自己定義 length、delimiter 或 protocol framing。
12. Remote 已關閉，但 local application 尚未 close FD，可能是 connection cleanup bug/卡住。
13. Application 可在 UDP 上實作 ACK、retry、ordering、congestion control，QUIC 是例子；UDP 本身不提供。
14. 不可。ICMP 可能被擋，但 TCP/TLS/HTTP 正常；應測目標 protocol/port。
15. Encapsulation 增加 outer headers，inner packet 若仍接近 1500，可能超過 underlay MTU；PMTUD 被擋時會出現黑洞。

</details>

## 通過標準

- 能畫出同 subnet 與跨 subnet 的 MAC/IP 變化。
- 能解釋 DNS、DHCP、ARP、route、NAT 的邊界。
- 能說明 TCP handshake/state 與 UDP 差異。
- 能將錯誤定位到解析、L2/L3、transport、TLS 或 HTTP。
