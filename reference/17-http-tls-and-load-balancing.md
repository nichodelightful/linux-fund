# 17. HTTP、TLS/PKI、Proxy 與 Load Balancing

預估時間：4.5 小時

對應題目：N1、N3、N5、N6、N9、N10、N13、S16

## 學習目標

- 區分 hash、encryption、signature 與 key exchange 的角色。
- 說明 TLS 1.3 handshake 與憑證驗證過程。
- 理解 L4/L7 load balancer 的能力、限制與 timeout 關係。
- 計算 ephemeral port 與 SNAT port 的上限。
- 自己建立 CA 並完成 mTLS 測試。

先完成第 09 與第 12 章。

## 1. 密碼學最小知識

| 工具 | 提供 | 例子 |
|---|---|---|
| Hash | 指紋，偵測改變 | SHA-256 |
| MAC | 完整性 + 持有共享金鑰的證明 | HMAC-SHA256 |
| Symmetric encryption | 機密性，速度快 | AES-GCM、ChaCha20-Poly1305 |
| Signature | 身分 + 完整性，公鑰可驗證 | Ed25519、ECDSA、RSA |
| Key exchange | 在公開通道協商共享金鑰 | ECDHE（X25519） |
| Password hashing | 刻意緩慢，抵抗暴力破解 | Argon2id、bcrypt |

常見誤解：

- Base64 是 encoding，沒有任何保護。
- 單純 hash 不能證明是誰產生的，攻擊者可以連內容帶 hash 一起換掉。
- 密碼不能只用 SHA-256。GPU 每秒可嘗試極大量組合，所以要用慢速且加 salt 的演算法。

### Envelope encryption

```text
KMS 裡的 KEK（不離開 KMS） --加密--> DEK
DEK --加密--> 資料
儲存：加密後的資料 + 加密後的 DEK
```

好處是大量資料不必送進 KMS；輪替 KEK 時只需重新加密 DEK；撤銷 KEK 權限即可讓資料無法解密。

## 2. TLS 1.3 handshake

```text
Client -> Server  ClientHello：版本、cipher、key share、SNI、ALPN
Server -> Client  ServerHello：選定 cipher、key share
                  （以下已加密）
                  Certificate、CertificateVerify、Finished
Client -> Server  Finished
Client <-> Server Application data
```

重點：

- 雙方以 **ECDHE** 產生共享秘密，私鑰只用來**簽章**證明身分，不用來加密資料。
- 每次連線用臨時金鑰，所以日後私鑰外洩也無法解密先前錄下的流量，稱為 **forward secrecy**。
- TLS 1.3 一般是 1-RTT，TLS 1.2 是 2-RTT。
- 0-RTT 可更快，但資料可能被重放，只適合冪等請求。
- SNI 讓同一 IP 的 server 選擇正確憑證。ALPN 協商使用 HTTP/1.1 或 HTTP/2。

## 3. 憑證驗證

```text
Root CA（在 client 的 trust store）
  └─ 簽發 Intermediate CA
       └─ 簽發 Server certificate
```

Client 會檢查：

1. 能否串到信任的 root。
2. 每一層簽章是否正確。
3. Hostname 是否在 **SAN** 中（現代 client 不看 CN）。
4. 是否在有效期內。
5. 用途是否允許（例如 server authentication）。

Server 必須送出自己的憑證**和 intermediate**。漏掉 intermediate 時，瀏覽器可能因快取或自動下載而正常，但 `curl` 或後端服務會失敗，這是很常見的「我這邊可以啊」。

### 自動簽發：ACME

| 驗證方式 | 條件 | 適用 |
|---|---|---|
| HTTP-01 | 對外開放 port 80 | 單一公開網站 |
| DNS-01 | 能修改 DNS TXT record | Wildcard、內部服務 |

公開 TLS 憑證的最長效期分階段縮短：2026 年 3 月起 200 天，2027 年 3 月起 100 天，2029 年 3 月起 47 天。自動化更新是必要條件。

自動化也會失敗，所以仍要從**外部**實際連線檢查剩餘天數。只檢查磁碟上的憑證檔，抓不到「檔案更新了但 process 沒有 reload」。

## 4. mTLS

一般 TLS 只有 client 驗證 server。mTLS 中 server 也要求 client 憑證。

它回答「你是誰」，不回答「你能做什麼」。取得身分後仍需授權規則，例如只有 `orders` 服務可以呼叫 `payments` 的 `POST /charge`。

維運難點在憑證生命週期：簽發、分發、輪替、撤銷。這就是 service mesh 與 SPIFFE/SPIRE 想解決的問題。

## 5. HTTP 必備語意

| Method | Safe | Idempotent |
|---|:---:|:---:|
| GET、HEAD | 是 | 是 |
| PUT、DELETE | 否 | 是 |
| POST | 否 | 否 |
| PATCH | 否 | 不保證 |

Idempotent 代表重複執行的最終效果相同，這決定了能否安全 retry。POST 要重試時需搭配 idempotency key。

| 版本 | Transport | 特性 |
|---|---|---|
| HTTP/1.1 | TCP | 一條連線一次處理一個 response |
| HTTP/2 | TCP | Multiplexing；TCP 掉包會卡住全部 stream |
| HTTP/3 | QUIC（UDP） | Stream 各自獨立，避免 TCP 層的 head-of-line blocking |

HTTP/2 與 gRPC 使用長連線，L4 load balancer 只在建立連線時選後端，容易造成**流量集中在少數後端**。需要 L7 load balancing 或 client-side balancing。

## 6. L4 與 L7 Load Balancer

| | L4 | L7 |
|---|---|---|
| 看到的內容 | IP、port、protocol | 完整 HTTP request |
| 分配單位 | Connection | Request |
| TLS | 通常 passthrough，也可終止 | 通常終止 |
| 功能 | 任意 TCP/UDP | Path/host routing、header、retry、WAF |

演算法：

- **Round robin：** 簡單，假設每個 request 成本接近。
- **Least connections/requests：** 適合處理時間差異大。
- **Consistent hashing：** 後端增減時只影響少量 key，適合 cache。

TLS 處理：

- **Termination：** LB 解密，後端走明文。
- **Re-encryption：** LB 解密檢查後再加密送往後端。
- **Passthrough：** LB 不解密，無法做 L7 功能。

## 7. Health check 設計

- **Shallow：** Process 能回應。
- **Deep：** 連同 dependency 一起檢查。

共用的 DB 變慢時，deep check 會讓**所有**後端同時失敗，LB 沒有任何可用目標。建議 LB 檢查只反映「這個 instance 本身是否有問題」，dependency 狀態另外以 metrics 告警。

摘除後端前要 **connection draining**：停止分配新連線，等既有請求完成。

## 8. Timeout 的順序

```text
Client  >  LB  >  Application  >  DB query
```

外層應比內層久，內層才有機會回傳明確錯誤。若 client 先放棄，後端仍在做沒人要的工作。

**Keep-alive 是另一個方向：** 後端的 idle keep-alive 時間應**長於** LB 的 idle timeout。否則後端剛關閉連線時，LB 恰好重用它送出 request，就會出現偶發的 502。這是低流量時零星 502 的經典原因。

## 9. Client IP 與信任

```text
X-Forwarded-For: 偽造的值, 真實 client IP, proxy1
```

每個 proxy 把**它看到的來源**附加在右邊，所以左邊的值可能由 client 自行填寫。正確做法是從右往左，跳過已知可信的 proxy，取第一個不可信的位址。

直接取最左邊的值來做 rate limit 或 allowlist，可以被輕易繞過。

L4 沒有 HTTP header，可用 Proxy Protocol 傳遞原始位址，但兩端都要啟用。

## 10. Ephemeral port 與 SNAT 計算

一條 TCP connection 由 protocol、source IP/port、destination IP/port 識別。同一來源連到**同一個目的 IP:port** 時，只有 source port 可以變。

Linux 預設範圍：

```bash
sysctl net.ipv4.ip_local_port_range   # 常見 32768 60999
```

共 28,232 個 port。主動關閉端的 `TIME_WAIT` 在 Linux 約 60 秒，若每個 request 都建立新連線且無法重用：

```text
28,232 ÷ 60 ≈ 470 個新連線/秒
```

超過就可能出現 `Cannot assign requested address`。

SNAT gateway 有相同問題，而且是**多台主機共用**同一組 port。解法依序是：

1. 重用連線（keep-alive、connection pool）。
2. 增加來源 IP 或 NAT IP。
3. 用 private endpoint 繞過 NAT。

NAT 與 stateful firewall 都依賴 connection tracking table：

```bash
sudo sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
sudo dmesg -T | grep 'nf_conntrack: table full'
```

表滿時新連線會被丟棄，既有連線卻正常，症狀看起來像隨機 timeout。

## 11. Forward proxy 與出站控管

Reverse proxy 保護 server，forward proxy 管理 client 出站。

限制 workload 只能連往核准網域，可以：

- 阻擋惡意程式下載第二階段 payload 或連回 C2。
- 降低資料外洩風險。
- 限制 SSRF 可到達的範圍。

只以 IP 控管不適合使用動態 IP 的 SaaS；以 hostname 控管則要留意 DNS tunneling 等繞過方式。

## Lab：建立 CA 並測試 mTLS

需要 OpenSSL 3 以上，先用 `openssl version` 確認。macOS 內建的 `/usr/bin/openssl` 是 LibreSSL，不支援下方 `s_server` 的寫法，請改用 Homebrew 的 `openssl`。

```bash
L="$(mktemp -d)"
cd "$L"

# 1. CA
openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -keyout ca.key -out ca.crt -subj '/CN=Lab CA'

# 2. Server 憑證，SAN 為 localhost
openssl req -newkey rsa:2048 -nodes -keyout server.key -out server.csr -subj '/CN=server'
printf 'subjectAltName=DNS:localhost\nextendedKeyUsage=serverAuth\n' > server.ext
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 1 -extfile server.ext -out server.crt

# 3. Client 憑證
openssl req -newkey rsa:2048 -nodes -keyout client.key -out client.csr -subj '/CN=orders'
printf 'extendedKeyUsage=clientAuth\n' > client.ext
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 1 -extfile client.ext -out client.crt

openssl verify -CAfile ca.crt server.crt client.crt
```

啟動要求 client 憑證的 server：

```bash
openssl s_server -accept 127.0.0.1:9443 -cert server.crt -key server.key \
  -CAfile ca.crt -Verify 1 -verify_return_error \
  -client_sigalgs 'ECDSA+SHA256:RSA-PSS+SHA256:RSA+SHA256' -www &
SERVER_PID=$!
sleep 1
```

`-client_sigalgs` 是為了相容性：macOS 內建的 curl 使用 LibreSSL，可能無法處理新版 OpenSSL 較長的演算法清單，只要 server 要求 client 憑證就出現 `alert decode error`。這也是真實案例的縮影：TLS 失敗不一定是憑證問題，也可能是兩端實作不相容。

依序測試並先預測結果：

```bash
# A. 不信任 CA
curl -sS https://localhost:9443/ -o /dev/null

# B. 信任 CA，但沒有 client 憑證
curl -sS --cacert ca.crt https://localhost:9443/ -o /dev/null

# C. 完整 mTLS
curl -sS --cacert ca.crt --cert client.crt --key client.key \
  https://localhost:9443/ -o /dev/null -w '%{http_code}\n'

# D. 名稱不符
curl -sS --cacert ca.crt --cert client.crt --key client.key \
  --resolve wrong.test:9443:127.0.0.1 https://wrong.test:9443/ -o /dev/null

kill "$SERVER_PID"
```

預期只有 C 回傳 200。A 是 client 不信任 server，B 是 server 拒絕 client，D 是 SAN 不符。

## 自我測驗

1. 為何單純附上 SHA-256 不能證明檔案來源？
2. TLS 1.3 中 server 私鑰的用途？
3. Forward secrecy 防止什麼情境？
4. 瀏覽器正常但 `curl` 出現憑證錯誤，最可能缺什麼？
5. mTLS 成功是否代表 client 有權限執行該操作？
6. gRPC 經 L4 LB 為何可能負載不均？
7. 為何 health check 不應包含共用 DB？
8. 偶發 502 與 keep-alive 設定有何關係？
9. 為何不能直接信任最左邊的 `X-Forwarded-For`？
10. 28,232 個 port、TIME_WAIT 60 秒，每秒新連線的概略上限？
11. Conntrack table 滿時的典型症狀？

## 詳解

<details>
<summary>展開答案</summary>

1. 攻擊者可以同時替換檔案與 hash。要用簽章，以可信公鑰驗證。
2. 對 handshake 內容簽章，證明持有憑證對應的私鑰；資料加密用 ECDHE 導出的對稱金鑰。
3. 攻擊者先錄下加密流量，日後取得 server 私鑰再解密。
4. Server 沒有送出 intermediate certificate。
5. 不代表。mTLS 是 authentication，仍需要 authorization。
6. L4 在連線建立時選後端，gRPC 在同一條長連線上送出大量 request，全都到同一後端。
7. DB 異常會讓全部後端同時被摘除，把部分降級放大成全面中斷。
8. 後端 idle timeout 比 LB 短時，LB 可能重用剛被後端關閉的連線。
9. 該值可由 client 自行設定。應從右側往左排除可信 proxy。
10. 約 470 個/秒（28,232 ÷ 60）。
11. 既有連線正常，新連線間歇性 timeout，kernel log 出現 `table full, dropping packet`。

</details>

## 通過標準

- 能畫出 TLS 1.3 handshake 並說明每一步的目的。
- 能獨立完成 mTLS Lab 並解釋四種結果。
- 能說明 timeout 與 keep-alive 的正確順序。
- 能計算 port 耗盡的概略上限並提出解法。
