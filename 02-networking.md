# 02. 網路

**為什麼重要：** 多數「服務連不上」的事故都要靠網路知識縮小範圍，VPC、Kubernetes Service、mTLS 也都建立在這些概念上。

**本章重點中的重點：** 輸入網址後發生什麼（N1）、refused 與 timeout（N2）、DNS（N3）、TLS（N5）、CIDR（N7）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [17 HTTP、TLS 與 Load Balancing](./reference/17-http-tls-and-load-balancing.md)

---

### N1. ⭐⭐⭐ 在瀏覽器輸入 `https://example.com` 後發生什麼事？

<details>
<summary>解答</summary>

1. **DNS：** 瀏覽器與 OS cache → recursive resolver → root → TLD → authoritative，取得 IP。
2. **Routing：** 不在同網段就交給 default gateway，用 ARP 找 gateway 的 MAC。
3. **TCP：** 三向交握（SYN、SYN-ACK、ACK）。
4. **TLS：** 協商版本與加密套件、驗證憑證、建立 session key。
5. **HTTP：** 送出 request，經 CDN/WAF → load balancer → reverse proxy → application → DB/cache。
6. **回應與渲染。**

**Infra 職位的加分方向：** 主動說明每一段會怎麼壞、用什麼查。例如「DNS 用 `dig`，TCP 用 `nc`，TLS 用 `openssl s_client`，HTTP 用 `curl -v`」。

**補充：** HTTP/3 使用 QUIC（UDP），把 transport 與 TLS 交握合併。

</details>

### N2. ⭐⭐⭐ Connection refused、timeout、reset 差在哪？

<details>
<summary>解答</summary>

| 現象 | 代表 | 優先查 |
|---|---|---|
| Refused | 對方回了 RST，通常主機可達但 port 沒人 listen | 服務是否啟動、是否只綁 `127.0.0.1`、port 是否正確 |
| Timeout | 完全沒有有效回應，封包可能被丟棄 | Security group、firewall、route、回程路徑 |
| Reset | 連線建立後被中斷 | 應用 crash、LB idle timeout、proxy、協定不符 |

**這題的價值：** 能從錯誤訊息直接縮小範圍。防火牆若設定為 REJECT，也可能表現為 refused，所以仍要驗證。

</details>

### N3. ⭐⭐⭐ DNS 解析出問題，你怎麼查？

<details>
<summary>解答</summary>

```bash
getent hosts api.example.com      # 走系統 NSS，和應用程式較接近
dig api.example.com               # 直接查 DNS
dig @1.1.1.1 api.example.com      # 換 resolver 比較
dig +trace api.example.com        # 從 root 往下追
cat /etc/resolv.conf
```

`dig` 成功但應用失敗，常見原因是 `/etc/hosts`、NSS 設定或應用自己的 DNS cache。

| 結果 | 意義 |
|---|---|
| NXDOMAIN | 這個 resolver 看到的名稱不存在 |
| SERVFAIL | Resolver 無法完成查詢，例如 DNSSEC 或上游失敗 |
| Timeout | 連不到 DNS server |

**追問：改了 DNS 為什麼有人還連到舊 IP？** 舊紀錄仍在 cache，要等 TTL 過期。遷移前應先降低 TTL，並至少等完一個舊 TTL 再切換。

**追問：內網網域在公司查得到、外面查不到？** Split-horizon DNS，內外網給不同答案，屬正常設計。

</details>

### N4. ⭐⭐ TCP 和 UDP 怎麼選？

<details>
<summary>解答</summary>

- **TCP：** 有連線、保證順序與重傳、流量與壅塞控制。HTTP/1.1、HTTP/2、SSH、資料庫。
- **UDP：** 無連線、低開銷，可靠性由應用處理。DNS 查詢、VoIP、QUIC。

**常見錯誤：** 說 DNS 只用 UDP。回應過大、zone transfer 時會用 TCP，防火牆只開 UDP/53 會造成間歇性失敗。

</details>

### N5. ⭐⭐⭐ TLS 怎麼運作？mTLS 又多了什麼？

<details>
<summary>解答</summary>

**一句話：** 用非對稱加密驗證身分並協商金鑰，之後用對稱加密傳輸資料。

TLS 1.3 簡化流程：

1. Client 送支援的加密套件、key share 與 SNI。
2. Server 回 key share、憑證，並用私鑰簽章證明身分。
3. Client 驗證：信任鏈、網域名稱（SAN）、有效期限。
4. 雙方用 ECDHE 導出 session key，具備 forward secrecy。

**mTLS：** server 也驗證 client 的憑證，常用於服務對服務。注意它解決的是**身分驗證**，能做什麼仍要另外授權。

**排查：**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

常見問題：憑證過期、漏裝 intermediate CA、SAN 不符、系統時間錯誤。

**追問：如何避免憑證過期事故？** 自動化簽發與更新（ACME、cert-manager），並從外部監控剩餘天數。公開憑證的最長效期正分階段縮短，2029 年起上限為 47 天，手動更新不再可行。

</details>

### N6. ⭐⭐⭐ L4 和 L7 load balancer 差在哪？

<details>
<summary>解答</summary>

| | L4 | L7 |
|---|---|---|
| 依據 | IP、port、protocol | Host、path、header、cookie |
| 能力 | 快、支援任意 TCP/UDP | 路由、TLS 終止、重試、WAF |
| AWS 例子 | NLB | ALB |

**追問：health check 怎麼設計？** 檢查「這個 instance 能否服務」。若把共用 DB 也放進檢查，DB 短暫異常會讓所有 instance 同時被摘除，小問題變成全面中斷。

**追問：後端怎麼拿到真實 client IP？** L7 看 `X-Forwarded-For`，但只能信任自己 proxy 加上的部分，client 可以偽造。L4 可用保留來源 IP 或 Proxy Protocol。

**追問：502、503、504？** 一般而言，502 是上游回應無效或連線失敗，503 是沒有可用後端，504 是上游逾時。

</details>

### N7. ⭐⭐⭐ `10.0.20.77/26` 的網段範圍是什麼？VPC 網段怎麼規劃？

<details>
<summary>解答</summary>

`/26` 每段 64 個 IP，77 落在 64–127：

- Network：`10.0.20.64`
- Broadcast：`10.0.20.127`
- 可用 host：`.65`–`.126`，共 62 個

快速心算：`/24`=256、`/25`=128、`/26`=64、`/27`=32、`/28`=16。

**規劃原則：**

- 不要和其他 VPC、公司內網、VPN 重疊，否則日後無法直接 peering 或路由。
- 依 AZ 和用途（public、private、data）切分，並預留成長空間。
- AWS 每個 subnet 保留 5 個 IP，`/24` 實際可用 251。
- EKS 使用 VPC CNI 時，Pod 預設會消耗 VPC 的 IP，subnet 太小會導致 Pod 起不來。

延伸：[網段計算](./reference/10-subnetting-and-cidr.md)

</details>

### N8. ⭐⭐ 同網段和跨網段的封包怎麼走？

<details>
<summary>解答</summary>

- **同網段：** ARP 查對方的 MAC，直接送。
- **跨網段：** ARP 查 **gateway** 的 MAC，封包交給 gateway。

跨網段時，frame 的目的 MAC 是 gateway，IP header 的目的 IP 仍是最終主機。每經過一個 router，MAC 會換，IP 不變（除非經過 NAT）。

```bash
ip route get 10.0.5.9     # 顯示實際會走的路徑與來源 IP
ip neigh                  # ARP/NDP 表
```

延伸：[Switching、ARP、VLAN](./reference/11-switching-arp-and-vlan.md)

</details>

### N9. ⭐⭐ NAT 是什麼？SNAT 和 DNAT？

<details>
<summary>解答</summary>

- **SNAT：** 改來源位址。私有網段出網際網路，例如 NAT Gateway。
- **DNAT：** 改目的位址。把對外 IP 轉到內部服務，例如 port forwarding、kube-proxy 處理 ClusterIP。

**追問：SNAT port exhaustion？** 大量連線到同一個目的 IP 和 port 時，來源 port 會用完，出現間歇性連線失敗。解法是重用連線（keep-alive、connection pool）、增加 NAT IP，或用 private endpoint 繞過 NAT。

**常見錯誤：** 把 NAT 當成安全控制。它只是隱藏位址，仍需要防火牆規則。

</details>

### N10. ⭐⭐ 大量 `TIME_WAIT` 或 `CLOSE_WAIT` 代表什麼？

<details>
<summary>解答</summary>

- **TIME_WAIT：** 出現在主動關閉連線的一方，屬正常機制。過多代表短連線太多，用 keep-alive 或 connection pool 改善。
- **CLOSE_WAIT：** 對方已關閉，但**本機應用沒有呼叫 close()**。持續累積幾乎都是程式 bug。

```bash
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c
```

</details>

### N11. ⭐⭐⭐ 服務 A 連不到服務 B，你的排查順序？

<details>
<summary>解答</summary>

**在 A 上執行**，從自己的電腦測試沒有代表性：

```bash
getent hosts b.internal                                    # 1. 名稱
ip route get <B_IP>                                        # 2. 路由
nc -vz -w 3 b.internal 443                                 # 3. TCP
openssl s_client -connect b.internal:443 -servername b.internal </dev/null  # 4. TLS
curl -v --max-time 5 https://b.internal/healthz            # 5. HTTP
```

在 B 上確認 `ss -lntp`，看服務是否 listen，以及綁在 `0.0.0.0` 還是 `127.0.0.1`。

仍無法判斷時，**兩端同時抓包**：

```bash
sudo tcpdump -ni any host <PEER_IP> and port 443
```

- A 有送 SYN、B 沒收到：中間被擋。
- B 收到也回了 SYN-ACK、A 沒收到：回程問題。
- B 收到但沒回應：B 的防火牆或服務問題。

延伸：[網路 troubleshooting](./reference/12-linux-network-troubleshooting.md)

</details>

### N12. ⭐ 小封包正常、大傳輸卡住，可能是什麼？

<details>
<summary>解答</summary>

典型的 **MTU** 問題，常見於 VPN、overlay network（VXLAN）。封裝增加 header，超過路徑 MTU，而 ICMP「Fragmentation Needed」又被防火牆擋掉，Path MTU Discovery 因此失效。

```bash
ping -M do -s 1472 <IP>    # 1472 + 28 = 1500；逐步降低找出上限
tracepath <IP>
```

解法：設定正確的 MTU、啟用 MSS clamping，並放行必要的 ICMP。

</details>

### N13. ⭐⭐ Forward proxy 和 reverse proxy 差在哪？

<details>
<summary>解答</summary>

- **Forward proxy** 代表 client：管控出站流量、allowlist、稽核。
- **Reverse proxy** 代表 server：TLS 終止、路由、快取、限流，例如 Nginx、Envoy。

**DevSecOps 角度：** 出站管控常被忽略。限制 workload 只能連到核准的網域，可以降低資料外洩與 C2 連線的風險。

</details>
