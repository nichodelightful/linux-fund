# 10. IPv4 網段計算與 CIDR

預估時間：4 小時

## 學習目標

- 理解 IPv4 32 bits、netmask、prefix 與 host bits。
- 徒手算出 network、broadcast、host range、address count。
- 依需求切 subnet，理解 VLSM 與 overlap。
- 看懂 route table、security rule、cloud subnet 的 CIDR。
- 建立可靠的計算步驟，不只依賴 subnet calculator。

## 1. IPv4 是 32 bits

IPv4 dotted decimal 有四個 octet，每個 8 bits：

```text
192.168.10.77
11000000.10101000.00001010.01001101
```

每個 octet 權重：

```text
128 64 32 16 8 4 2 1
```

例如 77：

```text
64 + 8 + 4 + 1 = 77
0  1  0  0 1 1 0 1
01001101
```

## 2. Prefix 與 Netmask

CIDR `/n` 表示前 n bits 是 network prefix，其餘是 host bits。

```text
/24 = 11111111.11111111.11111111.00000000
    = 255.255.255.0
```

常用表：

| Prefix | Netmask | Addresses | 傳統 usable hosts | Block size（變動 octet） |
|---:|---|---:|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 | 256（跨後三 octet） |
| /16 | 255.255.0.0 | 65,536 | 65,534 | 256（跨後兩 octet） |
| /20 | 255.255.240.0 | 4,096 | 4,094 | 16（第三 octet） |
| /21 | 255.255.248.0 | 2,048 | 2,046 | 8 |
| /22 | 255.255.252.0 | 1,024 | 1,022 | 4 |
| /23 | 255.255.254.0 | 512 | 510 | 2 |
| /24 | 255.255.255.0 | 256 | 254 | 256（第四 octet） |
| /25 | 255.255.255.128 | 128 | 126 | 128 |
| /26 | 255.255.255.192 | 64 | 62 | 64 |
| /27 | 255.255.255.224 | 32 | 30 | 32 |
| /28 | 255.255.255.240 | 16 | 14 | 16 |
| /29 | 255.255.255.248 | 8 | 6 | 8 |
| /30 | 255.255.255.252 | 4 | 2 | 4 |
| /31 | 255.255.255.254 | 2 | 點對點可使用兩個位址 |
| /32 | 255.255.255.255 | 1 | 單一位址/host route |

傳統 usable hosts 公式：

```text
addresses = 2^(32-prefix)
traditional usable = addresses - 2
```

`/31` 可依 RFC 3021 用於 point-to-point，不使用傳統 network/broadcast 保留方式。Cloud provider 常在 subnet 額外保留多個位址，因此可用數量要查平台文件。

## 3. AND 找 Network Address

IP 與 netmask 做 bitwise AND：

```text
IP:      192.168.10.77   11000000.10101000.00001010.01001101
Mask:    255.255.255.192 11111111.11111111.11111111.11000000
Network: 192.168.10.64   11000000.10101000.00001010.01000000
```

`192.168.10.77/26`：

- Network：`192.168.10.64`
- Broadcast：`192.168.10.127`
- Traditional hosts：`192.168.10.65` 至 `192.168.10.126`
- Addresses：64
- Traditional usable：62

## 4. Block Size 快算法

找到 netmask 第一個不是 255/0 的 octet：

```text
block size = 256 - mask_octet
```

`/26` mask 最後一個 octet 是 192：

```text
256 - 192 = 64
boundaries: 0, 64, 128, 192
```

77 落在 64 到 127，所以 network 64、broadcast 127。

`/20` mask 第三 octet 是 240：

```text
256 - 240 = 16
boundaries: 0,16,32,48,...
```

`10.20.37.200/20` 的第三 octet 37 落在 32 到 47：

- Network：`10.20.32.0`
- Broadcast：`10.20.47.255`
- Host range：`10.20.32.1` 至 `10.20.47.254`

## 5. 固定計算流程

拿到 `IP/prefix`：

1. 算 host bits：`32-prefix`。
2. 算 address count：`2^host_bits`。
3. 寫出 netmask。
4. 找變動 octet與 block size。
5. 找 IP 落在哪個 boundary range。
6. Range 第一個是 network，最後一個是 broadcast。
7. 傳統 host 是中間範圍。
8. 最後用工具驗證，不要用工具取代思考。

可選：

```bash
ipcalc 192.168.10.77/26
```

## 6. 判斷兩個 IP 是否同網段

必須知道各自 prefix。比較各自 network address：

```text
192.168.10.10/24 -> network 192.168.10.0
192.168.10.240/24 -> network 192.168.10.0
```

同網段。

```text
192.168.10.10/25  -> network 192.168.10.0
192.168.10.240/25 -> network 192.168.10.128
```

不同網段。只看前三個 octet 不可靠。

兩端 prefix 配置不一致可能造成 asymmetric 認知：A 覺得 B 在 local link，B 卻覺得 A 要走 gateway。

## 7. 從 `/24` 切成等大 Subnet

需求：`192.168.50.0/24` 至少切 4 個 subnet。

借 2 host bits：

```text
2^2 = 4 subnets
/24 + 2 = /26
```

結果：

| Subnet | Network | Host range | Broadcast |
|---:|---|---|---|
| 1 | 192.168.50.0/26 | .1-.62 | .63 |
| 2 | 192.168.50.64/26 | .65-.126 | .127 |
| 3 | 192.168.50.128/26 | .129-.190 | .191 |
| 4 | 192.168.50.192/26 | .193-.254 | .255 |

需求至少 6 個 subnet：借 3 bits 得 8 個 `/27`，每個傳統可用 30 hosts。

## 8. 依 Host 數選 Prefix

需求至少 50 usable hosts：

```text
2^h - 2 >= 50
h=6 -> 62 usable
prefix=32-6=/26
```

需求至少 200 hosts：

```text
h=8 -> 254 usable
prefix=/24
```

Cloud subnet 要再扣 provider reservation，並預留成長、load balancer、node upgrade、pod secondary ranges 等需求。

## 9. VLSM

Variable Length Subnet Mask 依不同需求分配不同 prefix，減少浪費。從最大需求開始，並按 boundary 對齊。

需求：在 `10.10.0.0/24` 分配 100、50、20、10 hosts：

| 需求 | Prefix | Allocation | Usable |
|---:|---:|---|---|
| 100 | /25 | 10.10.0.0-10.10.0.127 | .1-.126 |
| 50 | /26 | 10.10.0.128-10.10.0.191 | .129-.190 |
| 20 | /27 | 10.10.0.192-10.10.0.223 | .193-.222 |
| 10 | /28 | 10.10.0.224-10.10.0.239 | .225-.238 |

剩餘 `10.10.0.240/28`。若不從最大開始，很容易產生 fragmentation，導致大 subnet 無法連續配置。

## 10. Overlap

兩個 CIDR 只要 address range 有交集就是 overlap：

```text
10.0.0.0/23 = 10.0.0.0 - 10.0.1.255
10.0.1.0/24 = 10.0.1.0 - 10.0.1.255
```

完全 overlap。

Overlap 會影響 VPC peering、VPN、route propagation、service discovery 與 merger。NAT 可暫時繞過某些問題，但增加 state、observability 與雙向連線複雜度。

## 11. Route Aggregation

連續且 boundary 對齊的 subnet 可 summary：

```text
10.20.0.0/24
10.20.1.0/24
```

可聚合為 `10.20.0.0/23`。但：

```text
10.20.1.0/24
10.20.2.0/24
```

不能精確聚合成單一 `/23`，因為 `/23` boundary 第三 octet 必須是偶數；若宣告更大的 summary 可能涵蓋不存在或不應路由的網段。

## 12. IPv6 基礎

IPv6 128 bits，以 hexadecimal 表示：

```text
2001:db8:1234:5678::10/64
```

- 一段連續零可用一次 `::` 壓縮。
- Leading zeros 可省略。
- 一般 LAN subnet 常使用 `/64`，因 SLAAC 等機制依賴 64-bit interface identifier。
- `::1/128` 是 loopback。
- `fe80::/10` 是 link-local。
- IPv6 沒有 broadcast，使用 multicast/anycast 等。

不能直接把 IPv4 的「扣 network/broadcast」規則套到 IPv6。

## 練習題

每題都寫出步驟，不只答案。

1. `192.168.1.130/25` 的 network、broadcast、host range、address count？
2. `172.16.5.130/27` 的 network、broadcast、host range？
3. `10.20.37.200/20` 的 network 與 broadcast？
4. `/22` 的 netmask、address count、傳統 usable hosts？
5. `/28` 每個 block 多大？第四 octet boundaries 是什麼？
6. `192.168.10.10/26` 與 `192.168.10.70/26` 是否同 subnet？
7. `192.168.10.100/25` 與 `192.168.10.200/24` 的兩端認知是否一致？
8. `/24` 至少切 6 個等大 subnet，應用什麼 prefix？每個 usable hosts？
9. 至少容納 500 traditional hosts，最小 subnet prefix？
10. `10.0.0.0/23` 與 `10.0.2.0/24` 是否 overlap？
11. `10.0.0.0/23` 與 `10.0.1.128/25` 是否 overlap？
12. `192.168.4.0/24` 與 `192.168.5.0/24` 可否精確 summary？
13. `192.168.5.0/24` 與 `192.168.6.0/24` 可否精確 summary 成 `/23`？
14. `172.32.0.1` 是 RFC 1918 private address 嗎？
15. `/31` 為何不能一律套用 `addresses - 2`？

## 詳解

<details>
<summary>展開答案</summary>

1. `/25` block 128。130 落在 128-255。Network `192.168.1.128`，broadcast `.255`，hosts `.129-.254`，addresses 128。
2. `/27` block 32，boundaries 0/32/64/96/128/160...。130 落 128-159。Network `172.16.5.128`，broadcast `.159`，hosts `.129-.158`。
3. `/20` mask `255.255.240.0`，第三 octet block 16。37 落 32-47。Network `10.20.32.0`，broadcast `10.20.47.255`。
4. `/22` mask `255.255.252.0`，addresses `2^10=1024`，traditional usable 1022。
5. `/28` block 16。Boundaries：0、16、32、48、64、80、96、112、128、144、160、176、192、208、224、240。
6. 不同。`.10/26` network `.0`；`.70/26` network `.64`。
7. 不一致。`.100/25` 覺得 `.200` 在 `192.168.10.128/25`，是 remote；`.200/24` 覺得 `.100` 同在 `192.168.10.0/24`，會直接 ARP。這可能導致連線異常。
8. 借 3 bits，`2^3=8`，prefix `/27`；每個 32 addresses、traditional usable 30。
9. `2^9-2=510`，需要 9 host bits，所以 `/23`。
10. 不 overlap。`10.0.0.0/23` 到 `10.0.1.255`；另一段從 `10.0.2.0` 開始。
11. Overlap。`10.0.1.128/25` 完全落在 `/23` 的 `10.0.0.0-10.0.1.255`。
12. 可以，兩個連續且從偶數 boundary 4 開始，summary `192.168.4.0/23`。
13. 不能精確成單一 `/23`。`/23` boundary 是第三 octet偶數，包含 5 的 `/23` 是 `192.168.4.0/23`，不含 6；包含 6 的是 `192.168.6.0/23`。更大 summary 會涵蓋額外網段。
14. 不是。Private `172.16.0.0/12` 只到 `172.31.255.255`。
15. RFC 3021 point-to-point `/31` 將兩個 address 都作 endpoint，不使用傳統 network/broadcast 語意，因此可有兩個可用位址。

</details>

## 通過標準

- 15 題至少答對 12 題，且能寫出 boundary/host bit 步驟。
- 能在 2 分鐘內完成 `/25` 到 `/30` 的 block size。
- 能判斷 overlap 與 summary alignment。
- 知道 cloud reservation、`/31`、IPv6 不能硬套傳統 IPv4公式。
