# 19. Kubernetes 安全與維運

預估時間：5 小時

對應題目：K4、K10–K12、K14、K16、K17、S12、S13、X9

## 學習目標

- 追蹤一個 API request 經過的 authentication、authorization、admission。
- 設計最小權限 RBAC，並找出間接提權路徑。
- 正確解讀 NetworkPolicy 的 AND/OR 與雙向規則。
- 規劃升級、備份與還原。

## 1. API request 的關卡

```text
Request → Authentication → Authorization → Mutating admission
        → Schema validation → Validating admission → etcd
```

| 關卡 | 問題 | 失敗 |
|---|---|---|
| Authentication | 你是誰？ | 401 |
| Authorization | 你能對這個資源做這個動作嗎？ | 403 |
| Admission | 這個物件的內容可以接受嗎？ | 拒絕並附訊息 |

RBAC 只能判斷「可否建立 Pod」，無法判斷「這個 Pod 是否 privileged」。後者是 admission 的工作，兩者缺一不可。

Admission 主要針對寫入操作，不會攔截一般讀取；它也不會處理規則建立**之前**就存在的物件，所以還需要背景掃描。

## 2. 身分

- **人：** Kubernetes 沒有內建的 User 物件，通常以 OIDC 或雲端 IAM 整合。
- **程式：** ServiceAccount。

現代 ServiceAccount token 由 kubelet 透過 TokenRequest API 取得並掛載，具有**期限、audience 與 Pod 綁定**，會自動更新。1.24 起不再自動為每個 ServiceAccount 產生永久的 Secret token；手動建立的舊式 token 不會過期，應盤點移除。

這種可驗證的 token 也是 workload identity 的基礎：雲端 IAM 信任叢集的 OIDC issuer，把特定 ServiceAccount 對應到雲端 role，Pod 就不需要 access key。

## 3. RBAC

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: prod
  name: deploy-viewer
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

- 規則只有允許，沒有 deny，多個 binding 的權限取聯集。
- `RoleBinding` 可以引用 `ClusterRole`，但權限只在該 namespace 生效。常用來重用共通角色。
- `list` 或 `watch` secrets 就能看到內容，不是只看名稱。

### 間接提權

| 權限 | 為何危險 |
|---|---|
| 建立 Pod/Deployment | 可掛載同 namespace 任意 Secret、使用任意 ServiceAccount |
| `pods/exec` | 進入 container，取得其 token 與環境 |
| `bind`、`escalate` | 可授予自己沒有的權限 |
| `impersonate` | 可冒充其他使用者 |
| 建立 PV 或 `hostPath` | 可能存取 node 檔案系統 |
| 修改 admission webhook | 可改寫或繞過檢查 |

因此 **namespace 內能建立 workload 的人，應視為能取得該 namespace 的全部 Secret**。隔離敏感資料要靠分開 namespace，而不是只靠移除 `get secrets`。

## 4. Secret 保護

| 威脅 | 控制 |
|---|---|
| etcd 或備份外洩 | Encryption at rest，搭配 KMS |
| API 過度讀取 | 最小 RBAC、audit log |
| Git 外洩 | External Secrets、SOPS、Sealed Secrets |
| 應用洩漏 | 檔案掛載、短期憑證、log 遮蔽 |
| Node 被入侵 | 敏感 workload 使用專屬 node |

啟用 encryption at rest 後，**既有 Secret 不會自動重新加密**，需要重新寫入一次。

External Secrets Operator 會在叢集內產生一般的 Secret，所以 RBAC 與 etcd 加密仍然重要。CSI driver 可以只掛載檔案而不建立 Secret 物件。

## 5. Pod Security

Pod Security Standards 三個等級：

- **privileged：** 不限制。
- **baseline：** 擋下已知的提權方式，相容性高。
- **restricted：** 要求 non-root、drop ALL、seccomp 等。

以 namespace label 套用：

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

這個組合先擋掉最危險的設定，同時顯示離 `restricted` 還差多少，適合漸進導入。

`enforce` 只作用在 Pod。若 Deployment 的 template 不合規，Deployment 會建立成功，但**沒有 Pod 出現**，錯誤在 ReplicaSet 的 Events。

不能表達的規則（例如限制 registry）可用內建的 ValidatingAdmissionPolicy：

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: internal-registry-only
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  validations:
    - expression: "object.spec.containers.all(c, c.image.startsWith('registry.example.com/'))"
      message: "Image must come from registry.example.com"
```

還需要一個 `ValidatingAdmissionPolicyBinding` 才會生效。上例只檢查 `containers`，完整規則還要包含 `initContainers` 與 `ephemeralContainers`，否則可以繞過。

它在 API server 內執行，沒有 webhook 的可用性問題；需要 mutation 或驗證 image 簽章時，再用 Kyverno 等工具。

## 6. NetworkPolicy 語意

1. 沒有被任何 policy 選中的 Pod：全部允許。
2. 被某方向的 policy 選中後，該方向只允許明確列出的流量。
3. 多個 policy 取聯集，沒有 deny 規則與優先順序。
4. A 到 B 要通，**A 的 egress 與 B 的 ingress 都必須允許**。
5. 允許的連線，其回應流量自動允許。

最容易寫錯的是縮排：

```yaml
# AND：prod namespace 中的 frontend Pod
from:
  - namespaceSelector:
      matchLabels: { env: prod }
    podSelector:
      matchLabels: { app: frontend }
```

```yaml
# OR：prod namespace 的所有 Pod，或本 namespace 的 frontend
from:
  - namespaceSelector:
      matchLabels: { env: prod }
  - podSelector:
      matchLabels: { app: frontend }
```

只差一個 `-`，後者開放的範圍大很多。

封鎖 egress 後放行 DNS：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```

使用 NodeLocal DNSCache 的叢集，DNS 目的位址不同，要另外處理。

標準 NetworkPolicy 只到 L3/L4。依網域或 HTTP path 控制需要 Cilium 等 CNI 的擴充或 service mesh。

## 7. 多租戶

| 模式 | 隔離 | 成本 |
|---|---|---|
| Namespace | 軟隔離，共用 control plane、kernel、CRD | 低 |
| 專屬 node pool | 增加 kernel 層隔離 | 中 |
| 專屬叢集 | 強 | 高 |

彼此信任的內部團隊用 namespace 加上 quota、RBAC、NetworkPolicy 通常足夠；執行客戶提供的程式碼則不夠。

## 8. etcd、備份與還原

Quorum = `floor(n/2) + 1`：

| 節點 | Quorum | 可容忍故障 |
|---:|---:|---:|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

要備份的有兩種東西：

- **叢集狀態：** etcd snapshot，或由 GitOps 重建大部分物件。
- **應用資料：** PV 內容要另外備份，etcd snapshot **不包含**。

使用 GitOps 時仍要確認 Git 之外的狀態：secret 來源、雲端 LB 與 DNS、PV 對應、CRD 產生的資源。唯一可靠的驗證是實際在新叢集重建一次。

## 9. 升級

版本差異規則（現行版本）：

- kubelet 不能比 API server 新，最多可舊 3 個 minor version。
- Control plane 一次升一個 minor version。

流程：

```text
檢查移除的 API → 檢查 add-on 相容性 → 測試環境 → control plane → add-ons → node 分批
```

需要注意「已儲存的物件」與「manifest」是兩回事。API server 會轉換既有物件，但 Git 與 Helm chart 裡的舊 `apiVersion` 在升級後會 apply 失敗。

Node 更新：

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
```

`--delete-emptydir-data` 會刪除 emptyDir 內容，執行前要確認沒有重要資料。PDB 只限制**自願性中斷**（drain 等），擋不住 node 突然故障。

## 10. Audit log

等級：`None`、`Metadata`、`Request`、`RequestResponse`。

Secret 相關資源應只記錄 `Metadata`，否則 audit log 本身會變成 secret 外洩點。

值得告警的事件：

- `pods/exec`、`pods/attach`、ephemeral container
- 讀取 Secret，尤其是大量 `list`
- 建立 `ClusterRoleBinding` 或綁定 `cluster-admin`
- 建立 privileged 或 `hostPath` Pod
- 大量 403，可能是攻擊者在探測權限

## Lab

在支援 NetworkPolicy 的可丟棄叢集執行。先確認 CNI 真的會執行 policy。

**Lab A：間接讀取 Secret**

建立只能 `create pods` 與讀取 `pods/log`、不能讀 `secrets` 的 ServiceAccount，再用它建立掛載 Secret 並印出內容的 Pod。說明為何能取得內容，以及如何防範。

**Lab B：NetworkPolicy**

```bash
kubectl create namespace np-lab
kubectl -n np-lab run server --image=nginx:1.29 --port=80
kubectl -n np-lab expose pod server --port=80
kubectl -n np-lab run client --image=busybox:1.36 --command -- sleep 3600
kubectl -n np-lab wait --for=condition=Ready pod --all --timeout=90s
kubectl -n np-lab exec client -- wget -qO- -T 3 http://server
```

套用 default deny，確認失敗；再逐步加入 DNS、client egress、server ingress，記錄每一步的錯誤有何不同。

**Lab C：Pod Security**

在 `enforce: restricted` 的 namespace 建立一般 nginx Deployment，找出錯誤訊息出現在哪個物件。

## 自我測驗

1. 401 與 403 各在哪個關卡產生？
2. RBAC 為何無法阻止 privileged Pod？
3. 沒有 `get secrets` 權限，但能建立 Pod，能否取得 Secret？
4. `RoleBinding` 引用 `ClusterRole` 時，範圍為何？
5. 啟用 etcd encryption 後，舊 Secret 是否已加密？
6. Deployment 建立成功卻沒有 Pod，可能原因與查看位置？
7. A 可以送出、B 沒有允許 ingress，連線會成功嗎？
8. `namespaceSelector` 與 `podSelector` 寫在同一項或不同項的差別？
9. PDB 能防止 node 突然當機造成的中斷嗎？
10. etcd snapshot 包含 PV 的資料嗎？

## 詳解

<details>
<summary>展開答案</summary>

1. 401 是 authentication 失敗，403 是 authorization 拒絕（admission 拒絕也可能以 403 表示，要看訊息）。
2. RBAC 只看資源與動作，不檢查物件內容；內容由 admission 檢查。
3. 能。可以把 Secret 掛載進自己建立的 Pod。
4. 只限該 RoleBinding 所在的 namespace。
5. 不會自動加密，要重新寫入既有物件。
6. Admission（如 Pod Security）拒絕 Pod。查看 ReplicaSet 的 Events。
7. 不會。兩端都必須允許。
8. 同一項是 AND，不同項是 OR，後者範圍通常大很多。
9. 不能。PDB 只限制自願性中斷。
10. 不包含，應用資料要另外備份。

</details>

## 通過標準

- 能指出一份 Role 的間接提權風險。
- 能正確判斷 NetworkPolicy 的允許範圍。
- 能說明分階段導入 Pod Security 的方式。
- 能列出叢集重建時 Git 以外還需要什麼。
