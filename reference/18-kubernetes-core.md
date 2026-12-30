# 18. Kubernetes 核心：Reconciliation、Workload、網路與資源

預估時間：6 小時

對應題目：K2、K3、K5–K9、K13、K15、X3、X4

## 學習目標

- 用 reconciliation loop 解釋 Kubernetes 的大部分行為。
- 說明 Pod 從建立、接流量到終止的完整過程。
- 計算 rolling update、probe 與 HPA 的實際數字。
- 依層次排查 Service 連線問題。

先完成第 16 章。Lab 使用 [kind](https://kind.sigs.k8s.io/) 或任何可丟棄的叢集。

## 1. 核心概念：期望狀態與調和

```text
觀察實際狀態 → 與 spec 比較 → 採取動作 → 更新 status → 重複
```

多數物件都有 `spec`（你要什麼）與 `status`（現在如何）。Controller 不是執行一次性腳本，而是持續收斂。

由此可以推論：

- 手動刪掉 Deployment 的 Pod，它會被補回來。
- 手動改 ReplicaSet 的副本數，會被 Deployment 改回去。
- Controller 重啟不會遺失工作，因為狀態在 API server/etcd。

## 2. 元件分工

| 元件 | 負責 | 故障時 |
|---|---|---|
| API server | 唯一入口、驗證、授權、admission | 無法變更；既有 Pod 繼續執行 |
| etcd | 儲存叢集狀態 | 失去 quorum 就無法寫入 |
| Scheduler | 為 Pod 選 node | 新 Pod 停在 Pending |
| Controller manager | 執行各種 controller | 不再補 Pod、不更新 endpoint |
| kubelet | 在 node 上執行 Pod、回報狀態 | Node 變 NotReady |
| kube-proxy | 設定 Service 轉送規則 | 規則停止更新 |
| CoreDNS | 叢集內名稱解析 | 大範圍連線失敗 |

元件之間不直接互相指揮，都透過 watch API server 的變化來協作。

## 3. Scheduling

1. **Filter：** 排除不符合的 node（requests 不足、taint、affinity、volume 所在 zone）。
2. **Score：** 對剩下的評分，選最高者。

Scheduler 看的是 **requests 總和**，不是實際使用量。所以 node 實際 CPU 只有 20%，仍可能因 requests 已滿而無法排入新 Pod。

```bash
kubectl describe node <node> | sed -n '/Allocated resources/,/Events/p'
```

| 機制 | 語意 |
|---|---|
| Taint/toleration | Node 拒絕 Pod；toleration 只代表可以容忍 |
| Node affinity | Pod 要求或偏好某些 node |
| Pod anti-affinity | 避免和特定 Pod 放在一起 |
| Topology spread | 控制各 zone/node 的數量差 |

這些規則主要在排程當下評估。Node 恢復後，既有 Pod 不會自動重新平均分散。

## 4. Requests、limits 與 QoS

底層機制見第 16 章。Kubernetes 額外做的事：

| QoS | 條件 |
|---|---|
| Guaranteed | 每個 container 的 CPU 與 memory 都設定，且 requests = limits |
| Burstable | 至少一個 container 有設定，但不符合 Guaranteed |
| BestEffort | 完全沒有設定 |

兩種不同的「記憶體不足」要分清楚：

- **OOMKilled：** Container 超過自己的 limit，由 kernel 終止，Pod 留在原 node 重啟 container。
- **Evicted：** Node 資源壓力，由 kubelet 驅逐整個 Pod，由 controller 另外建立新的 Pod。

Node 壓力驅逐時，會優先考慮用量超過 requests 的 Pod。所以 requests 設得準確也是一種保護。

## 5. Probe 的數學

主要參數預設值：`periodSeconds: 10`、`timeoutSeconds: 1`、`failureThreshold: 3`。

- 偵測失敗約需 `periodSeconds × failureThreshold`，預設約 30 秒。
- Startup probe 允許的啟動時間約 `periodSeconds × failureThreshold`。例如 10 秒 × 30 次 = 300 秒。

`timeoutSeconds: 1` 常是誤殺來源：GC 停頓或 CPU throttling 超過 1 秒，連續三次就會重啟。重啟又增加其他 Pod 的負載，可能引發連鎖效應。

判斷該用哪一種：

```text
重啟能修好嗎？
  能，例如 deadlock          → liveness
  不能，例如 dependency 掛掉 → readiness 或不檢查，改用告警
只是啟動慢？                 → startup
```

## 6. Rolling update 的數學

`maxSurge` 與 `maxUnavailable` 預設都是 25%。使用百分比時，**surge 無條件進位，unavailable 無條件捨去**。

10 個副本、預設值：

```text
maxSurge       = ceil(2.5)  = 3  → 最多 13 個 Pod
maxUnavailable = floor(2.5) = 2  → 至少 8 個可用
```

更新過程會多出 surge 的 Pod，node 與 DB connection 都要有餘裕。13 個 Pod 各開 20 條連線，就是 260 條，而不是 200 條。

```bash
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
```

`progressDeadlineSeconds` 超時後會標記失敗，但**不會自動 rollback**，要由 pipeline 或 Argo Rollouts 之類的工具處理。

## 7. Pod 終止時間線

```text
t=0   Pod 標記為 Terminating，grace period 開始計時（預設 30 秒）
      ├─ 路徑 A：kubelet 執行 preStop → 完成後送 SIGTERM
      └─ 路徑 B：EndpointSlice 更新 → 各 node 規則與外部 LB 更新
t=30  仍未結束 → SIGKILL
```

A、B **同時進行**，沒有先後保證。若應用收到 SIGTERM 立刻關閉 listener，而部分 node 還沒更新規則，新連線就會 refused。

`preStop` sleep 用來等路徑 B 完成。它的時間**包含在 grace period 內**，所以：

```text
terminationGracePeriodSeconds > preStop 時間 + 應用處理完請求的時間
```

外部 LB 直接以 Pod IP 為目標時，還要考慮 LB 的 deregistration delay。

## 8. 網路模型

基本要求：每個 Pod 有自己的 IP，Pod 之間不經 NAT 就能互通。由 CNI plugin 實作，常見兩類：

- **Overlay**（VXLAN 等）：不消耗底層網路 IP，但有封裝成本與 MTU 問題。
- **Routable/VPC-native：** Pod 使用 VPC IP，效能與可視性好，但要規劃足夠位址。

### Service

ClusterIP 是虛擬 IP，沒有任何 interface 擁有它，所以 ping 不通**不代表**壞掉。流程是：

```text
Client Pod → ClusterIP:port → node 上的規則 DNAT → 某個 Pod IP:targetPort
```

`port` 是 Service 的 port，`targetPort` 是 Pod 實際 listen 的 port，填錯是最常見的錯誤之一。

EndpointSlice 記錄可用的後端。Pod 未 Ready 就不會成為正常接流量的 endpoint。

### DNS

```text
<service>.<namespace>.svc.cluster.local
```

Pod 的 `/etc/resolv.conf` 常見 `ndots:5`：名稱中的點少於 5 個時，會先逐一嘗試 search domain。查詢 `api.example.com` 可能先產生數次失敗的叢集內查詢，放大 CoreDNS 負載。大量呼叫外部網域時，可使用結尾加點的 FQDN 或調整 `dnsConfig`。

### 對外入口

- **Service type LoadBalancer：** 通常是 L4，每個 Service 一個 LB。
- **Ingress：** HTTP routing 規則，需要 controller 才會生效。
- **Gateway API：** `GatewayClass`、`Gateway`、`HTTPRoute` 分離平台與應用團隊的責任。

## 9. Storage

```text
Pod → PVC（需求）→ StorageClass（如何建立）→ PV（實際 volume）
```

- `ReadWriteOnce` 是限制**單一 node** 掛載，同 node 的多個 Pod 仍可能同時使用；要限制單一 Pod 用 `ReadWriteOncePod`。
- 雲端 block volume 通常綁定 zone。`volumeBindingMode: WaitForFirstConsumer` 讓 volume 在 Pod 排程後才建立，避免 zone 不符。
- 動態建立的 PV 預設 `reclaimPolicy: Delete`，**刪除 PVC 可能連資料一起刪除**。重要資料要改為 `Retain` 並另外備份。

## 10. Autoscaling

HPA：

```text
desired = ceil(current × currentMetric / targetMetric)
```

例：4 個副本，平均 CPU 90%，目標 60% → `ceil(4 × 90 / 60) = 6`。

- 百分比的分母是 **requests**。Requests 設太低會讓百分比虛高、過度擴展。
- 比例接近 1 時（預設容忍 10%）不動作，避免抖動。
- 縮容預設有 300 秒 stabilization window。

從流量上升到新容量可用，延遲是累加的：

```text
指標蒐集 + HPA 週期 + node 啟動 + 拉 image + 應用啟動 + readiness
```

這段時間只能靠既有餘裕承受，所以 autoscaling 不能取代容量規劃。

## 11. Service 不通的排查順序

```bash
kubectl get pod -l app=<app> -o wide                       # 1. Ready 嗎？
kubectl get endpointslices -l kubernetes.io/service-name=<svc>   # 2. 有 endpoint 嗎？
kubectl get svc <svc> -o yaml                              # 3. selector、targetPort
kubectl exec <client> -- nslookup <svc>                    # 4. DNS
kubectl exec <client> -- wget -qO- -T 3 http://<pod-ip>:<port>   # 5. 直連 Pod
kubectl get networkpolicy -A                               # 6. Policy
```

| 結果 | 推論 |
|---|---|
| 沒有 endpoint | Selector 不符或 Pod 未 Ready |
| Pod IP 通、Service 不通 | `port`/`targetPort` 或 kube-proxy |
| 同 node 通、跨 node 不通 | CNI、overlay、底層 firewall、MTU |
| IP 通、名稱不通 | CoreDNS 或 egress policy |

## Lab

```bash
kind create cluster --name lab
kubectl create deployment web --image=nginx:1.29 --replicas=3
kubectl expose deployment web --port=80
kubectl rollout status deployment/web
```

依序製造故障，**先預測再觀察**：

1. **Selector 錯誤：**

   ```bash
   kubectl patch svc web -p '{"spec":{"selector":{"app":"wrong"}}}'
   kubectl get endpointslices -l kubernetes.io/service-name=web
   ```

2. **不存在的 image：** 確認舊 Pod 是否仍在服務。

   ```bash
   kubectl set image deployment/web nginx=nginx:does-not-exist
   kubectl get pods
   kubectl rollout undo deployment/web
   ```

3. **無法排程：** 將 requests 設為 `cpu: "100"`，從 Events 找出原因。

4. **OOM：** 把 memory limit 設為 `8Mi`，觀察狀態與 `Last State`。

完成後清理：

```bash
kind delete cluster --name lab
```

## 自我測驗

1. 為何手動刪除 Pod 後會自動恢復？
2. Node 實際 CPU 使用率只有 20%，Pod 為何仍 Pending？
3. OOMKilled 與 Evicted 的差別？
4. 預設 liveness 約多久會判定失敗？
5. 7 個副本、預設 rolling 參數，更新時最多與最少可用各幾個？
6. 為何只處理 SIGTERM 仍可能在部署時掉請求？
7. ClusterIP ping 不通是否代表 Service 壞掉？
8. `ndots:5` 會造成什麼影響？
9. 6 個副本，CPU 平均 40%，目標 80%，HPA 會算出幾個？
10. 刪除 PVC 為何可能遺失資料？
11. 直連 Pod IP 成功、Service 失敗，查哪裡？

## 詳解

<details>
<summary>展開答案</summary>

1. ReplicaSet controller 發現實際數量少於期望，建立新的 Pod。
2. Scheduler 依 requests 總和計算。已分配的 requests 接近上限就排不進去。
3. OOMKilled 是 container 超過自己的 cgroup limit，在原 node 重啟；Evicted 是 node 壓力下 kubelet 驅逐整個 Pod。
4. 約 30 秒（10 秒 × 3 次），另加 probe timeout。
5. Surge = ceil(1.75) = 2，最多 9 個；unavailable = floor(1.75) = 1，至少 6 個可用。
6. Endpoint 移除與 SIGTERM 同時進行，規則未更新完前仍會有新流量。需要 `preStop` 延遲。
7. 不代表。ClusterIP 是虛擬 IP，許多模式只處理定義好的 port。應測試實際 port。
8. 外部短名稱會先嘗試多個 search domain，增加延遲與 CoreDNS 負載。
9. ceil(6 × 40 / 80) = 3，但會受 `minReplicas` 與 stabilization window 影響。
10. 動態建立的 PV 預設 reclaim policy 是 Delete，底層 volume 會一起刪除。
11. Service 的 `port`/`targetPort`、kube-proxy 或取代它的 CNI。

</details>

## 通過標準

- 能畫出 Pod 建立與終止的時間線。
- 能徒手計算 rolling update 與 HPA 結果。
- 能在 10 分鐘內依序定位 Service 不通的原因。
- 能說明 requests 對排程、HPA、驅逐三者的影響。
