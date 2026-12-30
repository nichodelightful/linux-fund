# 03. Container 與 Kubernetes

**為什麼重要：** 職缺若寫到 Kubernetes，這通常是問得最深的一區，而且會從概念一路追問到故障排查。

**本章重點中的重點：** Pod 故障排查（K5）、probe（K6）、requests/limits（K7）、零停機部署（K8）、Service 網路（K9）。

重要度：⭐⭐⭐ 必須能流暢回答｜⭐⭐ 常見追問｜⭐ 加分題

**背景知識：** [16 Container 底層](./reference/16-container-internals.md)、[18 Kubernetes 核心](./reference/18-kubernetes-core.md)、[19 Kubernetes 安全與維運](./reference/19-kubernetes-security-and-operations.md)

---

### K1. ⭐⭐⭐ 怎麼寫一個好的 Dockerfile？

<details>
<summary>解答</summary>

```dockerfile
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /app ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /app /app
USER nonroot
ENTRYPOINT ["/app"]
```

- **Multi-stage：** 編譯工具不進最終 image，更小、攻擊面更少。
- **Layer cache：** 先複製依賴清單，再複製原始碼。
- **非 root 執行。**
- **固定版本：** 正式環境的 base image 應 pin 到 digest，並用 Renovate 之類的工具自動更新。
- **`.dockerignore`：** 排除 `.git`、`.env`。

**追問：build 時需要 token 怎麼辦？** 用 BuildKit secret（`RUN --mount=type=secret,...`）。`ARG`、`ENV` 會留在 image 歷史或設定中；`COPY` 後再 `rm`，檔案仍存在前一層。

</details>

### K2. ⭐⭐⭐ Kubernetes 的架構？執行 `kubectl apply` 後發生什麼？

<details>
<summary>解答</summary>

**Control plane：** API server（唯一入口）、etcd（狀態儲存）、scheduler（選 node）、controller manager（調和狀態）。
**Node：** kubelet、container runtime、kube-proxy（或由 CNI 取代）。

以 Deployment 為例：

1. API server：authentication → authorization（RBAC）→ mutating admission → schema 驗證 → validating admission → 寫入 etcd。
2. Deployment controller 建立 ReplicaSet，ReplicaSet controller 建立 Pod。
3. Scheduler 過濾並評分 node，把 Pod 綁定到 node。
4. 該 node 的 kubelet 透過 CRI 拉 image、啟動 container，由 CNI 設定網路。
5. Readiness 通過後，Pod 加入 Service 的 EndpointSlice。

**核心觀念：** 宣告式加上 reconciliation loop，controller 持續把實際狀態拉向期望狀態。

**追問：control plane 掛了，既有服務還能跑嗎？** 已在執行的 Pod 通常繼續服務，但無法部署、擴縮，node 故障時也不會重新調度。

</details>

### K3. ⭐⭐ Deployment、StatefulSet、DaemonSet、Job 怎麼選？

<details>
<summary>解答</summary>

| 類型 | 用途 | 特性 |
|---|---|---|
| Deployment | 無狀態服務 | Pod 可互換、滾動更新 |
| StatefulSet | 資料庫、Kafka | 固定名稱、各自的 PVC、有序啟停 |
| DaemonSet | Log agent、CNI、監控 | 每個符合條件的 node 一份 |
| Job/CronJob | 批次、遷移 | 執行到完成 |

**追問：會把資料庫放在 Kubernetes 嗎？** 看團隊能力。StatefulSet 只提供身分與儲存，不處理備份、failover、升級，需要成熟的 operator 與維運經驗。沒有特殊理由時，我會優先選託管資料庫。

</details>

### K4. ⭐⭐ ConfigMap 和 Secret？Secret 安全嗎？

<details>
<summary>解答</summary>

**一句話：** Secret 預設只是 base64 編碼，**不是加密**。

要做到安全：

- 啟用 etcd encryption at rest，最好搭配 KMS。託管服務要確認實際的預設行為。
- 用 RBAC 限制 `get`、`list`、`watch` secrets。注意：能在 namespace 建立 Pod 的人，可以透過掛載間接讀到裡面的 Secret。
- 真正的來源放在 Vault 或雲端 secret manager，透過 External Secrets Operator 或 CSI driver 帶入。
- 不要把 base64 的 Secret commit 進 Git。

**追問：更新 ConfigMap 後 Pod 會更新嗎？** 以 volume 掛載的會延遲更新（`subPath` 除外），環境變數則不會，需要重啟。常見做法是在 Pod annotation 放設定的 checksum 來觸發 rollout。

</details>

### K5. ⭐⭐⭐ Pod 起不來，怎麼查？

<details>
<summary>解答</summary>

```bash
kubectl get pod <pod> -o wide
kubectl describe pod <pod>             # 先看 Events
kubectl logs <pod> -c <container> --previous
kubectl get events --sort-by=.lastTimestamp
```

| 狀態 | 常見原因 |
|---|---|
| `Pending` | 資源 requests 不足、taint/affinity 不符、PVC 未綁定 |
| `ImagePullBackOff` | Tag 錯誤、registry 權限、網路 |
| `CrashLoopBackOff` | 應用啟動失敗、設定缺漏、liveness probe 太嚴 |
| `CreateContainerConfigError` | 引用的 ConfigMap 或 Secret 不存在 |
| `OOMKilled` | 超過 memory limit |
| `ContainerCreating` 卡住 | CNI 沒有 IP、volume 掛載失敗 |
| `Running` 但沒流量 | Readiness 未通過、Service selector 不符 |

Image 沒有 shell 時，用 ephemeral container：

```bash
kubectl debug -it <pod> --image=busybox:1.36 --target=<container>
```

**常見錯誤：** 把 CrashLoopBackOff 當成原因。它只是「反覆失敗、延後重啟」的結果，要看前一次的 log 和 exit code。

</details>

### K6. ⭐⭐⭐ Liveness、readiness、startup probe 差在哪？

<details>
<summary>解答</summary>

| Probe | 失敗後果 | 回答的問題 |
|---|---|---|
| Startup | 重啟 container；成功前不執行另外兩種 | 啟動完成了嗎？ |
| Readiness | 從 Service 移除，**不重啟** | 現在能接流量嗎？ |
| Liveness | **重啟** container | 是否卡死且無法自行恢復？ |

**最重要的坑：** 不要在 liveness 檢查資料庫等外部依賴。DB 一慢，全部 Pod 會同時重啟，原本的小問題變成連鎖故障。

啟動慢的應用用 startup probe，不要靠拉長 liveness 的 `initialDelaySeconds`。

</details>

### K7. ⭐⭐⭐ Requests 和 limits 怎麼運作？

<details>
<summary>解答</summary>

- **Requests：** scheduler 用來決定放哪個 node，也是 CPU 競爭時的分配權重。
- **Limits：** 執行時的上限。

| 超過 limit | 結果 |
|---|---|
| CPU | **Throttling**，變慢但不會被殺 |
| Memory | **OOMKilled** |

**QoS class**（影響 node 壓力時的驅逐順序）：

- Guaranteed：每個 container 的 CPU 和 memory 都設定，且 requests = limits
- Burstable：有設定但不符合上述條件
- BestEffort：完全沒設，優先被驅逐

**我的建議：** Memory requests 設為等於 limits，避免超賣造成意外 OOM。CPU 一定設 requests；limits 有取捨，延遲敏感的服務可不設，多租戶叢集則通常要設。數值依實際使用量的 P95/P99 調整。

**追問：CPU 用量平均不高，延遲卻飆高？** 查 `container_cpu_cfs_throttled_periods_total`。Limit 以短週期（預設 100ms）計算，瞬間爆量會被節流，平均值看不出來。

</details>

### K8. ⭐⭐⭐ 如何做到零停機部署？

<details>
<summary>解答</summary>

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: registry.example.com/app:1.4.2
          readinessProbe:
            httpGet: { path: /ready, port: 8080 }
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "10"]
```

1. **Readiness probe 正確**，新 Pod 準備好才接流量。
2. **優雅關閉：** 應用處理 SIGTERM。
3. **`preStop` 延遲：** 移除 endpoint 和送 SIGTERM 是**同時進行**的，稍等一下才能避免流量仍被送到關閉中的 Pod。（上例需要 image 內有 `sleep`。）
4. **PodDisruptionBudget 與跨 AZ 分散**，應付 node 維護。
5. **資料庫變更向後相容：** 採 expand/contract，先加新欄位、程式雙寫並遷移，最後才移除舊欄位。

**加分：** 多數人只答 rolling update。第 3 和第 5 點最能展現實戰經驗。

</details>

### K9. ⭐⭐⭐ Service 的類型？流量怎麼到 Pod？

<details>
<summary>解答</summary>

- **ClusterIP：** 叢集內部的虛擬 IP（預設）。
- **NodePort：** 每個 node 開一個 port。
- **LoadBalancer：** 向雲端要一個外部 LB。
- **Headless**（`clusterIP: None`）：DNS 直接回傳 Pod IP，常搭配 StatefulSet。

流量路徑：外部 LB → Ingress/Gateway → Service → 由 kube-proxy（iptables、nftables）或 eBPF 選一個 Pod。

**追問：Service 連不到怎麼查？**

```bash
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
```

沒有 endpoint：selector 不符或 Pod 未 Ready。有 endpoint：查 `targetPort`、NetworkPolicy、應用是否只綁 `127.0.0.1`。

**追問：Ingress 和 Gateway API？** Gateway API 是後繼標準，角色分工更清楚，支援流量切分等功能。Ingress API 仍可用但已凍結；社群的 ingress-nginx controller 已於 2026 年 3 月停止維護，仍在使用的團隊需要規劃遷移。

</details>

### K10. ⭐⭐⭐ NetworkPolicy 是什麼？預設行為？

<details>
<summary>解答</summary>

**一句話：** 沒有任何 policy 時，Pod 之間**預設全通**。NetworkPolicy 是 Pod 層級的防火牆。

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

先 default deny，再逐一開放。

**兩個必提的坑：**

1. CNI 必須支援才會生效（如 Calico、Cilium）。不支援時 API 照樣接受，卻完全沒有作用。
2. 封鎖 egress 後要記得放行 DNS（UDP 和 TCP 53），否則全部服務都解析不了。

</details>

### K11. ⭐⭐⭐ RBAC 怎麼設計？

<details>
<summary>解答</summary>

- **Role/RoleBinding：** namespace 範圍。
- **ClusterRole/ClusterRoleBinding：** 叢集範圍。
- 主體是 User、Group、ServiceAccount。權限只能累加，沒有 deny。

**原則：** 綁定群組而非個人、不用 `*`、每個 workload 用專屬 ServiceAccount、不需要 API 的 Pod 設定 `automountServiceAccountToken: false`。

**高風險權限：** `secrets` 的讀取、建立 Pod、`pods/exec`、`escalate`、`bind`、`impersonate`。建立 Pod 之所以危險，是因為可以掛載該 namespace 的 Secret、使用其他 ServiceAccount。

```bash
kubectl auth can-i --list --as=system:serviceaccount:prod:app -n prod
```

</details>

### K12. ⭐⭐⭐ 怎麼強化 Pod 安全？

<details>
<summary>解答</summary>

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

避免 `privileged: true`、`hostNetwork`、`hostPID`、`hostPath`，也不要掛載 container runtime socket，這些幾乎等於交出整台 node。

**怎麼強制執行？** 用 Pod Security Admission 在 namespace 套用 `restricted` 或 `baseline`。需要自訂規則時，用 Kyverno、OPA Gatekeeper 或內建的 ValidatingAdmissionPolicy。PodSecurityPolicy 已在 1.25 移除，別再提它當解法。

**推行方式：** 先 `warn`、`audit` 盤點影響，修正後再 `enforce`。

</details>

### K13. ⭐⭐ HPA、VPA、Cluster Autoscaler 差在哪？

<details>
<summary>解答</summary>

- **HPA：** 調整 Pod 數量。
- **VPA：** 調整 requests/limits。
- **Cluster Autoscaler、Karpenter：** 調整 node 數量。

HPA 公式：`desired = ceil(current × 目前值 / 目標值)`。CPU 百分比是相對於 **requests** 計算，沒設 requests 就無法運作。

**追問：為什麼擴展來不及？** 指標延遲、開 node、拉 image、應用暖機都要時間。可保留餘裕容量、縮小 image，或改用 queue length 之類的領先指標（KEDA）。

**注意：** HPA 和 VPA 不要同時依據同一個 CPU/memory 指標調整。

</details>

### K14. ⭐⭐ 如何安全升級 Kubernetes 叢集？

<details>
<summary>解答</summary>

1. 讀 release notes，檢查**已移除的 API**（用 `pluto`、`kubent`）與 add-on 相容性。
2. 先升非正式環境，驗證備份可還原。
3. 先升 control plane，一次一個 minor version，再升 node。
4. Node 逐批 `cordon`、`drain`，或建立新 node group 做藍綠替換。
5. 每批之間觀察 SLI，異常就停止。

**重要：** Control plane 升級後通常**不能直接降版**，所以事前測試和備份比 rollback 計畫更關鍵。

**追問：drain 卡住？** 常見原因是 PDB 太嚴（例如單副本又設 `minAvailable: 1`）。

</details>

### K15. ⭐⭐ Taint/toleration、affinity、topology spread 用在哪？

<details>
<summary>解答</summary>

- **Taint/toleration：** node 排斥 Pod。Toleration 只是「允許」，不保證會排到那裡。
- **Node affinity：** Pod 主動選擇 node。GPU 專用 node 通常兩者一起用。
- **Topology spread constraints：** 把副本平均分散到 AZ 或 node，避免單點故障。

</details>

### K16. ⭐ etcd 為什麼用奇數節點？怎麼備份？

<details>
<summary>解答</summary>

etcd 用 Raft，寫入需要過半數同意。3 個節點可容忍 1 個故障，4 個同樣只能容忍 1 個，還增加協調成本；5 個可容忍 2 個。

備份用 `etcdctl snapshot save`，並**定期演練還原**。Snapshot 內含 Secret，要加密保存並限制存取。etcd 對磁碟 fsync 延遲很敏感，應使用低延遲 SSD。

</details>

### K17. ⭐⭐ 需要 service mesh 嗎？

<details>
<summary>解答</summary>

它提供 mTLS、細粒度流量控制、服務間授權與一致的觀測，代價是複雜度、資源與延遲。

**我的判斷：** 服務很少，或只需要基本隔離時，NetworkPolicy 加上應用層重試就夠了。當有很多服務、多種語言，又有 mTLS 或 zero trust 要求時才值得。Istio ambient、Cilium 等無 sidecar 方案可降低負擔。

這題重點是取捨，不要只說「大家都在用」。

</details>
