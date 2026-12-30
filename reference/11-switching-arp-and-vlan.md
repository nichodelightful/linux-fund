# 11. Ethernet Switching、ARP、VLAN、STP 與 LACP

預估時間：3.5 小時

## 學習目標

- 解釋 switch 如何 learning、forwarding、flooding、aging。
- 區分 collision domain、broadcast domain 與 subnet。
- 說明 access port、trunk、802.1Q tag、native VLAN。
- 理解 L2 loop、broadcast storm、MAC flapping 與 STP。
- 說明同 VLAN、跨 VLAN 封包路徑與 Linux bridge 基礎。

## 1. Hub、Switch、Router

| Device | 主要層次 | Forwarding 依據 | Domain |
|---|---|---|---|
| Hub/repeater | L1 | 不理解 frame，重送 signal | 所有 port 共用 collision domain |
| Switch/bridge | L2 | Destination MAC、VLAN | 每個 port 一般是獨立 collision domain；VLAN 分 broadcast domain |
| Router | L3 | Destination IP、routing table | 分隔 broadcast domain |

現代 full-duplex switched Ethernet 通常沒有傳統 shared-media collision，但 interface error、duplex mismatch 在舊設備仍可能造成問題。

「L3 switch」是能以硬體高效進行 routing 的 switch；功能上仍要分辨 bridge switching 與 IP routing。

## 2. Ethernet Frame

常見欄位概念：

```text
Destination MAC
Source MAC
Optional 802.1Q tag
EtherType/Length
Payload
Frame Check Sequence
```

EtherType 可表示 payload 是 IPv4、IPv6、ARP 等。FCS 用於 link-level error detection，錯誤 frame 通常被丟棄；packet capture 在 host 上不一定看到 NIC 已丟掉或 offload 處理前後的完整 frame/FCS。

## 3. MAC Address Table Learning

Switch 收到 frame 時：

1. 從 **source MAC** 學習「這個 MAC 在哪個 ingress port/VLAN」。
2. 查 destination MAC。
3. 已知且在不同 port：只 forward 到該 port。
4. 已知且就是 ingress port：filter，不需送回。
5. Unknown unicast：在該 VLAN 內 flood 到其他 eligible ports。
6. Broadcast：在該 VLAN 內 flood。
7. Entry 一段時間沒使用會 aging out。

Switch 不是從 destination MAC 學習位置；source 才能證明 frame 從哪裡來。

MAC table 也稱 CAM/FDB：

```text
show mac address-table
show bridge address-table
```

實際 command 依廠牌與 OS。

## 4. Broadcast Domain

ARP request、IPv4 limited broadcast 會在同一 VLAN/broadcast domain flood，但 router 預設不轉送 L2 broadcast。

- VLAN 通常定義一個 L2 broadcast domain。
- IP subnet 常一對一配置在 VLAN 上，但這是良好設計慣例，不是 Ethernet 強制。
- 同 VLAN 可錯誤配置多個 subnet，hosts 是否通訊取決於 IP/ARP/route 設計。
- 同一 IP subnet 分散在沒有 L2 extension 的兩個 VLAN 通常不能直接 ARP。

## 5. ARP 與 Switch 的合作

Host A `192.168.10.10/24` 要找同 subnet Host B `192.168.10.20`：

1. A 判斷 B directly connected。
2. A 發 ARP broadcast，Ethernet destination `ff:ff:ff:ff:ff:ff`。
3. Switch 從 source MAC 學到 A 的 port，並在 VLAN 內 flood ARP。
4. B unicast ARP reply 給 A。
5. Switch 從 reply source 學到 B 的 port。
6. 後續 A/B unicast frame 可精確 forwarding。

如果 B 在不同 subnet，A ARP 的是 default gateway，不是 B。

## 6. VLAN

VLAN 在同一 physical switching infrastructure 上建立多個邏輯 L2 domain。常見用途：

- 隔離不同 team/environment/device class。
- 控制 broadcast 範圍。
- 配合 L3 firewall/routing policy。
- 讓 topology 與 physical port 不必完全綁死。

VLAN ID 由 802.1Q tag 中 12-bit VID 表示，可用範圍與保留值依標準/平台，常見使用 1 到 4094。

## 7. Access 與 Trunk

### Access port

- 通常屬於單一 VLAN。
- 終端送收 untagged frame。
- Switch 在內部將 ingress frame 歸入 access VLAN。

### Trunk port

- 承載多個 VLAN。
- Frame 通常帶 802.1Q tag。
- Allowed VLAN list 決定哪些 VLAN 可通過。
- Native VLAN 在一些設計中以 untagged frame 傳送，兩端 mismatch 可造成流量跑錯 VLAN 或 security 問題。

Trunk 兩端必須在 encapsulation、native VLAN、allowed VLAN、LACP 等設定一致。不要把「port link up」等同 VLAN traffic 一定正常。

## 8. Inter-VLAN Routing

不同 VLAN 要互通需 L3 routing：

- Router-on-a-stick：router 單一 physical link 上建立多個 tagged subinterface。
- Switch Virtual Interface（SVI）：L3 switch 為每個 VLAN 建 interface/gateway。
- Firewall：不同 zone/VLAN 間 routing 並套 security policy。

Host 預設 gateway 通常是所在 subnet 的 router/SVI address。跨 VLAN packet 流程會重建 L2 frame：

```text
Host A frame: dst MAC = VLAN10 gateway
Router routes IP packet
Router frame: src MAC = VLAN20 router, dst MAC = Host B
```

IP source/destination 通常仍是 A/B，除非有 NAT。

## 9. L2 Loop

Ethernet frame 沒有像 IP TTL 的每跳遞減欄位。冗餘 link 若形成 loop：

- Broadcast/unknown unicast 無限複製，造成 broadcast storm。
- Switch 在不同 port 反覆看到同 source MAC，MAC table flapping。
- Link/CPU 飽和，管理平面失聯。
- Duplicate frame 影響 hosts。

不能只因網路有冗餘就關閉 STP；要有 loop prevention/controlled topology。

## 10. STP/RSTP

Spanning Tree Protocol 建立無 loop 的 logical topology：

1. 選 root bridge，最小 bridge ID（priority + MAC）勝出。
2. 非 root switch 選 root port，通往 root 的最佳 path。
3. 每個 segment 選 designated port。
4. 其他冗餘 port 進 blocking/discarding，避免 data loop。

RSTP 改善 convergence。Production 應明確設定 root primary/secondary，不應讓隨機低 MAC 的 access switch 當 root。

Edge/PortFast 類功能讓終端 port 快速 forwarding，但若誤接 switch 形成 loop，風險更高，通常搭配 BPDU Guard。

## 11. LACP 與 Link Aggregation

多條 physical link 聚合成 logical link：

- 增加 aggregate bandwidth。
- 提供 link redundancy。
- LACP 協商成員與狀態。

Traffic 通常以 hash（source/destination MAC/IP/port 等）選 member，單一 flow 一般不會自動使用所有 links 的總頻寬，這是為了避免 packet reordering。

兩端 member、speed、duplex、VLAN、LACP mode/hash 需一致。Partial failure 可能 link up 但 member 未進 forwarding bundle。

## 12. Linux Bridge 與 VLAN 觀察

Linux bridge 是 software L2 switch，常出現在 VM、container、Kubernetes node：

```bash
ip -d link show type bridge
bridge link show
bridge fdb show
bridge vlan show
```

其他常見 virtual interface：

- `veth` pair：像 virtual cable，一端進 namespace/container。
- `tap`：讓 userspace/VM 接收 Ethernet frame。
- `bond`：多 NIC bonding。
- VLAN subinterface：例如 `eth0.100`。

```bash
ip -d link show
```

沒有權限時只觀察，不建立 bridge/VLAN。Network namespace Lab 可在後續需要時另建 disposable VM。

## 13. 常見交換網路問題

| 症狀 | 可能方向 | 證據 |
|---|---|---|
| Link down | Cable/SFP/NIC/admin shutdown | Interface state、optics、error counter |
| 同 VLAN 部分 host 不通 | VLAN membership、MAC/ARP、port security | MAC table、ARP、access VLAN |
| Trunk 某 VLAN 不通 | Allowed list、tag/native mismatch | Trunk state、VLAN list、capture |
| 間歇大規模斷線 | Loop/STP change/MAC flap | STP log、topology change、MAC move |
| 單 flow 不超過一條 link | LACP hashing 正常特性 | Bundle/member counters、5-tuple |
| Gateway 可達但 remote 不通 | L3 route/firewall/return path | Route、ACL、capture |

## Lab：Packet Walk

Topology：

```text
Host A: 10.10.10.11/24, MAC AA, VLAN 10, GW 10.10.10.1 MAC R10
Host B: 10.10.10.22/24, MAC BB, VLAN 10
Host C: 10.20.20.33/24, MAC CC, VLAN 20, GW 10.20.20.1 MAC R20
L3 switch 提供 VLAN 10/20 SVI
```

任務：

1. 畫 A 第一次連 B 的 ARP request/reply 與 data frame。
2. 寫出每一步 source/destination MAC 與 IP。
3. 畫 A 連 C，說明 A 為何不 ARP C。
4. 寫出 routing 前後 frame 的 MAC，與保持不變的 IP。
5. 如果 VLAN 10 在 trunk allowed list 缺失，哪些步驟失敗？
6. 如果 A 誤配 `/16`，它會如何看待 C？結果可能如何？
7. 說明兩條 LACP 1 Gbps link 為何單一 TCP flow 常仍只有約一條 link 容量。

## 自我測驗

1. Switch 從 source 還是 destination MAC learning？
2. Unknown unicast 一般如何處理？
3. Switch 是否預設把 broadcast 送過 router？
4. VLAN 與 IP subnet 是否由協定強制一對一？
5. Access port 與 trunk 的主要差異？
6. Native VLAN mismatch 有何風險？
7. 跨 VLAN 時 host 對 remote host 還是 gateway 做 ARP？
8. Ethernet loop 為何比 IP routing loop 更容易持續？
9. STP root 如何選出？
10. Edge/PortFast 類功能為何常搭配 BPDU Guard？
11. 兩條 1 Gbps LACP 是否讓單一 flow 必然得到 2 Gbps？
12. Linux bridge 常在哪些場景出現？

## 詳解

<details>
<summary>展開答案與 Packet Walk 重點</summary>

1. Source MAC。Ingress frame 證明 source 可從該 port/VLAN 到達。
2. 在同 VLAN 的其他 eligible forwarding ports flood，直到學到位置或 entry aging。
3. 不會。Router 分隔 L2 broadcast domain，除非特別實作 relay/helper 等 L3 功能。
4. 不強制，但一般設計一個 VLAN 對一個 subnet，讓 failure/security domain 清楚。
5. Access 通常承載一個 VLAN 且終端 frame untagged；trunk 承載多 VLAN，通常以 802.1Q tag 區分。
6. Untagged traffic 在兩端被歸入不同 VLAN，造成失聯、流量外洩或 VLAN hopping 類風險。
7. Gateway。Host 依 prefix 判斷 remote，不需知道 remote MAC。
8. Ethernet frame 沒有 IP TTL 類每跳遞減機制，broadcast/unknown unicast 可持續複製直到資源飽和或 topology 改變。
9. 最小 bridge ID，通常先比 priority，再比 MAC。應由管理者設計 priority。
10. Edge port 快速 forwarding，若誤接 switch/收到 BPDU 可能形成 loop；BPDU Guard 可將異常 port disable/保護 topology。
11. 不必然。Hash 常把同一 flow 固定到一個 member，aggregate 提升來自多 flows 分散。
12. VM virtual switch、container host、Kubernetes CNI、network namespace、software router/firewall。

Packet walk：

- A 到 B：ARP request `src=AA,dst=ff:ff:ff:ff:ff:ff`，IP/ARP target 是 B；reply `src=BB,dst=AA`。Data frame `AA -> BB`，IP `10.10.10.11 -> 10.10.10.22`。
- A 到 C：A 判斷 C remote，ARP `10.10.10.1` 得 R10。第一段 frame `AA -> R10`，IP `A -> C`。L3 switch routing 後在 VLAN20 建 frame `R20 -> CC`，IP 仍 `A -> C`。
- A 誤配 `/16` 時會把 `10.20.20.33` 視為 local 並直接 ARP；ARP broadcast 不會跨 VLAN，因此通常失敗，除非有 proxy ARP 等特殊行為。

</details>

## 通過標準

- 能不看講義解釋 MAC learning、unknown unicast、broadcast。
- 能完整畫同 VLAN 與跨 VLAN packet walk。
- 能說明 VLAN tag、trunk、native VLAN、STP、LACP。
- 看到 L2 問題會查 MAC/ARP/VLAN/STP，而不是只看 IP route。
