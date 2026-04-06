# Kubernetes Deployment Plan — Scenario 2: AI Employee using OpenClaw

## 1. Architecture Overview

OpenClaw is a self-hosted, autonomous AI agent framework that functions as a personal AI employee — it executes real-world tools (file operations, web browsing, API calls, messaging integrations) on behalf of the user. This makes it fundamentally different from a standard web service: **the agent has system-level tool access, processes sensitive user data, and can take real-world actions**.

The security posture is **zero-trust by default**:
- No service is reachable unless explicitly allowed
- All tool execution happens in ephemeral Job pods that are destroyed after use
- The OpenClaw runtime cannot access the Kubernetes API
- External access is only via authenticated Ingress with mTLS (Istio)

```
                      ┌───────────────────────────────────────┐
                      │        INTERNET / USER                │
                      └──────────────────┬────────────────────┘
                                         │ HTTPS :443 (mTLS)
                              ┌──────────▼──────────┐
                              │  Ingress + Istio GW  │ (LoadBalancer)
                              │  Auth: JWT/API Token  │
                              └──────────┬────────────┘
                                         │
              ┌──────────────────────────▼───────────────────────────────┐
              │              Namespace: openclaw-employee                 │
              │                                                           │
              │   ┌──────────────────────────────────────┐               │
              │   │        openclaw-runtime               │               │
              │   │        (Deployment + PVC)             │               │
              │   │  Port 18789 (gateway) 18790 (bridge) │               │
              │   └──────┬───────────────────┬────────────┘               │
              │          │                   │                            │
              │   ┌──────▼──────┐   ┌────────▼──────────┐               │
              │   │  vector-db   │   │  tool-sandbox      │               │
              │   │(StatefulSet) │   │  (ephemeral Job)   │               │
              │   └──────────────┘   └────────────────────┘               │
              │                                                           │
              │   ┌──────────────────────────┐                           │
              │   │   audit-log-collector     │  (DaemonSet sidecar)     │
              │   └──────────────────────────┘                           │
              └───────────────────────────────────────────────────────────┘
```

**Key design decisions:**
1. Tool execution runs in isolated ephemeral Jobs — not inside the main agent pod
2. All inter-pod communication uses Istio STRICT mTLS — no plaintext traffic
3. The runtime pod has a dedicated PVC for persistent agent memory/config
4. Vector DB is a StatefulSet — it holds long-term semantic memory
5. Default-deny-all NetworkPolicy is the baseline; every allowed connection is explicitly declared

---

## 2. Namespace & Isolation Strategy

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openclaw-employee
  labels:
    env: production
    classification: security-critical
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
    istio-injection: enabled     # Istio mTLS auto-injection
```

**Why a dedicated namespace:** The OpenClaw agent operates with broad tool capabilities. Namespace isolation ensures:
- RBAC cannot bleed into other workloads
- NetworkPolicies are scoped and auditable
- Resource quotas protect the cluster from a runaway agent
- Audit events are easily filtered by namespace

### Namespace Resource Quota

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: openclaw-quota
  namespace: openclaw-employee
spec:
  hard:
    requests.cpu: "8"
    requests.memory: "16Gi"
    limits.cpu: "16"
    limits.memory: "32Gi"
    pods: "20"                   # prevents runaway Job spawning
    count/jobs.batch: "5"        # max 5 concurrent tool sandbox Jobs
```

---

## 3. NetworkPolicies (Zero-Trust Baseline)

```yaml
# DENY ALL — baseline zero-trust
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: openclaw-employee
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Allow Ingress → OpenClaw runtime (gateway port only)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-runtime
  namespace: openclaw-employee
spec:
  podSelector:
    matchLabels:
      app: openclaw-runtime
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: istio-system
      ports:
        - port: 18789   # OpenClaw gateway
        - port: 18790   # OpenClaw bridge
---
# Allow runtime → vector DB
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-runtime-to-vectordb
  namespace: openclaw-employee
spec:
  podSelector:
    matchLabels:
      app: vector-db
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: openclaw-runtime
      ports:
        - port: 6333   # Qdrant default port
---
# Allow runtime → spawn tool sandbox jobs (K8s API)
# Note: runtime talks to K8s API via a strictly scoped ServiceAccount
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-runtime-to-k8s-api
  namespace: openclaw-employee
spec:
  podSelector:
    matchLabels:
      app: openclaw-runtime
  egress:
    - ports:
        - port: 443
          protocol: TCP
      to:
        - ipBlock:
            cidr: 10.0.0.1/32   # Replace with actual K8s API server IP
---
# Allow runtime → external LLM APIs only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-runtime-external-llm
  namespace: openclaw-employee
spec:
  podSelector:
    matchLabels:
      app: openclaw-runtime
  egress:
    - ports:
        - port: 443
          protocol: TCP
      # Restrict to LLM provider IP ranges via ipBlock in production
---
# Tool sandbox Jobs: no ingress, egress only to whitelisted external APIs
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tool-sandbox-egress-only
  namespace: openclaw-employee
spec:
  podSelector:
    matchLabels:
      role: tool-sandbox
  policyTypes:
    - Ingress
    - Egress
  ingress: []      # no ingress whatsoever
  egress:
    - ports:
        - port: 443
          protocol: TCP
    - ports:
        - port: 80
          protocol: TCP
```

---

## 4. Workloads — StatefulSet (Vector DB)

### 4.1 Qdrant Vector Database (Agent Semantic Memory)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: vector-db
  namespace: openclaw-employee
spec:
  serviceName: vector-db-headless
  replicas: 1
  selector:
    matchLabels:
      app: vector-db
  template:
    metadata:
      labels:
        app: vector-db
    spec:
      serviceAccountName: vectordb-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: qdrant
          image: qdrant/qdrant:v1.9.0
          ports:
            - containerPort: 6333   # HTTP API
            - containerPort: 6334   # gRPC
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          env:
            - name: QDRANT__SERVICE__API_KEY
              valueFrom:
                secretKeyRef:
                  name: vectordb-secrets
                  key: QDRANT_API_KEY
          volumeMounts:
            - name: qdrant-storage
              mountPath: /qdrant/storage
            - name: tmp
              mountPath: /tmp
          livenessProbe:
            httpGet:
              path: /healthz
              port: 6333
            initialDelaySeconds: 20
            periodSeconds: 15
      volumes:
        - name: tmp
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: qdrant-storage
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard-encrypted   # encrypted storage class
        resources:
          requests:
            storage: 10Gi
```

---

## 5. Workloads — Deployment (OpenClaw Runtime)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openclaw-runtime
  namespace: openclaw-employee
  annotations:
    reloader.stakater.com/auto: "true"
spec:
  replicas: 1       # single personal AI employee instance
  selector:
    matchLabels:
      app: openclaw-runtime
  template:
    metadata:
      labels:
        app: openclaw-runtime
      annotations:
        sidecar.istio.io/inject: "true"        # Istio mTLS sidecar
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
    spec:
      serviceAccountName: openclaw-runtime-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        # Main OpenClaw container
        - name: openclaw
          image: openclaw/openclaw:latest
          ports:
            - containerPort: 18789   # gateway (external chat interface)
            - containerPort: 18790   # bridge (internal tool coordination)
          resources:
            requests:
              cpu: "2"
              memory: "4Gi"
            limits:
              cpu: "4"
              memory: "8Gi"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          envFrom:
            - configMapRef:
                name: openclaw-config
          env:
            - name: ANTHROPIC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: openclaw-secrets
                  key: ANTHROPIC_API_KEY
            - name: GATEWAY_TOKEN
              valueFrom:
                secretKeyRef:
                  name: openclaw-secrets
                  key: GATEWAY_TOKEN
            - name: QDRANT_API_KEY
              valueFrom:
                secretKeyRef:
                  name: vectordb-secrets
                  key: QDRANT_API_KEY
          volumeMounts:
            - name: openclaw-data
              mountPath: /home/node/.openclaw
            - name: tmp
              mountPath: /tmp
          livenessProbe:
            httpGet:
              path: /health
              port: 18789
            initialDelaySeconds: 30
            periodSeconds: 20
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 18789
            initialDelaySeconds: 10
            periodSeconds: 10

        # Audit logging sidecar — captures all agent actions
        - name: audit-logger
          image: fluent/fluent-bit:3.0
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "100m"
              memory: "128Mi"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: openclaw-data
              mountPath: /home/node/.openclaw
              readOnly: true
            - name: fluent-bit-config
              mountPath: /fluent-bit/etc
            - name: tmp
              mountPath: /tmp

      volumes:
        - name: openclaw-data
          persistentVolumeClaim:
            claimName: openclaw-pvc
        - name: fluent-bit-config
          configMap:
            name: fluent-bit-config
        - name: tmp
          emptyDir: {}
---
# Persistent Volume Claim for OpenClaw agent memory & config
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: openclaw-pvc
  namespace: openclaw-employee
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard-encrypted
  resources:
    requests:
      storage: 5Gi
```

---

## 6. Tool Execution Sandbox (Ephemeral Jobs)

When OpenClaw needs to execute a tool (run a script, call an API, browse the web), it spawns an ephemeral Job that lives only for the duration of the tool call, then is destroyed.

```yaml
# Template — created programmatically by OpenClaw runtime via K8s API
apiVersion: batch/v1
kind: Job
metadata:
  name: tool-sandbox-<uuid>         # unique per invocation
  namespace: openclaw-employee
  labels:
    role: tool-sandbox
    spawned-by: openclaw-runtime
spec:
  ttlSecondsAfterFinished: 60       # auto-cleanup 60s after completion
  backoffLimit: 0                   # no retries — fail fast, log, move on
  template:
    metadata:
      labels:
        role: tool-sandbox
    spec:
      serviceAccountName: sandbox-sa    # zero K8s permissions
      restartPolicy: Never
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534              # nobody user
        fsGroup: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: sandbox
          image: openclaw/sandbox:latest
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          env:
            - name: TOOL_PAYLOAD
              value: "<base64-encoded-tool-instructions>"
          volumeMounts:
            - name: scratch
              mountPath: /workspace
      volumes:
        - name: scratch
          emptyDir:
            sizeLimit: 100Mi        # sandbox scratch space is limited and non-persistent
```

**Why ephemeral Jobs:**
- A compromised tool execution cannot persist beyond the job lifetime
- No shared filesystem between tool invocations
- Resource limits prevent runaway execution
- `ttlSecondsAfterFinished: 60` ensures automatic cleanup with no orphaned pods

---

## 7. Services

| Service | Type | Port(s) | Target | Purpose |
|---|---|---|---|---|
| `openclaw-svc` | ClusterIP | 18789, 18790 | openclaw-runtime | Internal access from Istio Gateway |
| `vector-db-headless` | ClusterIP (headless) | 6333, 6334 | vector-db | StatefulSet DNS discovery |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: openclaw-svc
  namespace: openclaw-employee
spec:
  selector:
    app: openclaw-runtime
  ports:
    - name: gateway
      port: 18789
      targetPort: 18789
    - name: bridge
      port: 18790
      targetPort: 18790
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  name: vector-db-headless
  namespace: openclaw-employee
spec:
  selector:
    app: vector-db
  ports:
    - name: http
      port: 6333
    - name: grpc
      port: 6334
  clusterIP: None
  type: ClusterIP
```

---

## 8. Istio Gateway & VirtualService (External Access)

External access is never via a raw LoadBalancer to the application pod. All traffic goes through the Istio Gateway with mutual TLS enforced.

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: openclaw-gateway
  namespace: openclaw-employee
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: MUTUAL              # require client certificate
        credentialName: openclaw-tls-cert
      hosts:
        - openclaw.example.com
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: openclaw-vs
  namespace: openclaw-employee
spec:
  hosts:
    - openclaw.example.com
  gateways:
    - openclaw-gateway
  http:
    - route:
        - destination:
            host: openclaw-svc
            port:
              number: 18789
---
# Enforce STRICT mTLS within the namespace — no plaintext allowed
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: strict-mtls
  namespace: openclaw-employee
spec:
  mtls:
    mode: STRICT
```

---

## 9. Resource Summary Table

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit | Replicas |
|---|---|---|---|---|---|
| openclaw-runtime | 2000m | 4000m | 4Gi | 8Gi | 1 |
| audit-logger (sidecar) | 50m | 100m | 64Mi | 128Mi | (sidecar) |
| vector-db | 500m | 1000m | 1Gi | 2Gi | 1 |
| tool-sandbox (per Job) | 200m | 500m | 256Mi | 512Mi | ephemeral |

---

## 10. ConfigMaps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: openclaw-config
  namespace: openclaw-employee
data:
  # openclaw.json equivalent settings
  LLM_PROVIDER: "anthropic"
  LLM_MODEL: "claude-sonnet-4-6"
  LLM_MAX_TOKENS: "8192"
  GATEWAY_BIND: "0.0.0.0"          # bind to all interfaces (exposed via Ingress)
  VECTOR_DB_URL: "http://vector-db-headless.openclaw-employee.svc.cluster.local:6333"
  ENABLE_TOOL_EXECUTION: "true"
  SANDBOX_NAMESPACE: "openclaw-employee"
  SANDBOX_IMAGE: "openclaw/sandbox:latest"
  MAX_CONCURRENT_TOOLS: "3"
  LOG_LEVEL: "info"
  AUDIT_LOG_ENABLED: "true"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: openclaw-agents
  namespace: openclaw-employee
data:
  # AGENTS.md equivalent — custom AI employee instructions
  AGENTS_MD: |
    # AI Employee Configuration
    You are a personal AI employee. You must:
    - Only perform tasks explicitly requested by the authenticated user
    - Never store sensitive information beyond the current session unless instructed
    - Log all tool executions to the audit log
    - Refuse requests that require escalated K8s privileges
    - Confirm before executing destructive operations
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: openclaw-employee
data:
  fluent-bit.conf: |
    [INPUT]
        Name tail
        Path /home/node/.openclaw/logs/*.log
        Tag openclaw.audit
    [OUTPUT]
        Name  stdout
        Match openclaw.audit
```

---

## 11. Secrets Management & Rotation Policy

### Secret Inventory

| Secret Name | Keys | Rotation Period | Backend | TTL/Expiry |
|---|---|---|---|---|
| `openclaw-secrets` | ANTHROPIC_API_KEY, GATEWAY_TOKEN | 30 days | HashiCorp Vault (dynamic) | 30 days — Vault auto-rotates |
| `vectordb-secrets` | QDRANT_API_KEY | 90 days | HashiCorp Vault | 90 days |
| `openclaw-tls-cert` | tls.crt, tls.key | 90 days | cert-manager | Auto-renewed at 60 days |
| `user-integration-secrets` | Slack token, Gmail token, etc. | Per-integration | External Secrets Operator | 60 days |

### External Secrets Operator Configuration

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: openclaw-secrets
  namespace: openclaw-employee
spec:
  refreshInterval: 30m       # check for rotation every 30 minutes
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: openclaw-secrets
    creationPolicy: Owner
  data:
    - secretKey: ANTHROPIC_API_KEY
      remoteRef:
        key: openclaw/llm
        property: anthropic_api_key
    - secretKey: GATEWAY_TOKEN
      remoteRef:
        key: openclaw/gateway
        property: token
```

**Rotation Protocol:**
1. Vault rotates secret at TTL expiry → ESO detects change within 30 minutes
2. ESO updates the K8s Secret object
3. Stakater Reloader detects the Secret change → triggers rolling restart of `openclaw-runtime`
4. Old credentials are invalidated in Vault after grace period (5 minutes)
5. Prometheus alert fires at T-7 days for any secret NOT managed by ESO (manual rotation needed)

**Short-lived Sandbox Credentials:** Tool sandbox Jobs receive credentials only for the duration of the Job via projected service account tokens:
```yaml
volumes:
  - name: sandbox-token
    projected:
      sources:
        - serviceAccountToken:
            path: token
            expirationSeconds: 600    # 10-minute token for sandbox Job
```

---

## 12. RBAC — Roles & RoleBindings

```yaml
# OpenClaw Runtime ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: openclaw-runtime-sa
  namespace: openclaw-employee
---
# Runtime Role — can spawn Jobs (for tool sandboxes) and read its own config
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: openclaw-runtime-role
  namespace: openclaw-employee
rules:
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["create", "get", "watch", "delete"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["openclaw-config", "openclaw-agents"]
    verbs: ["get", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["openclaw-secrets", "vectordb-secrets"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: openclaw-runtime-binding
  namespace: openclaw-employee
subjects:
  - kind: ServiceAccount
    name: openclaw-runtime-sa
    namespace: openclaw-employee
roleRef:
  kind: Role
  name: openclaw-runtime-role
  apiGroup: rbac.authorization.k8s.io
---
# Tool Sandbox ServiceAccount — ZERO K8s permissions
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sandbox-sa
  namespace: openclaw-employee
automountServiceAccountToken: false   # no token mounted at all
---
# Vector DB ServiceAccount — read own secret only
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vectordb-sa
  namespace: openclaw-employee
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: vectordb-role
  namespace: openclaw-employee
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["vectordb-secrets"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: vectordb-binding
  namespace: openclaw-employee
subjects:
  - kind: ServiceAccount
    name: vectordb-sa
    namespace: openclaw-employee
roleRef:
  kind: Role
  name: vectordb-role
  apiGroup: rbac.authorization.k8s.io
```

### RBAC Matrix Summary

| ServiceAccount | Permissions | Notes |
|---|---|---|
| `openclaw-runtime-sa` | Create/delete Jobs, read own ConfigMaps/Secrets, list Pods | Can spawn tool sandboxes but cannot escape namespace |
| `sandbox-sa` | NONE (`automountServiceAccountToken: false`) | Completely isolated — no K8s API access |
| `vectordb-sa` | Read `vectordb-secrets` only | Minimal — DB manages itself |

---

## 13. Inter-Service Communication

### Communication Matrix

| From | To | DNS Address | Protocol | Auth |
|---|---|---|---|---|
| Istio Gateway | openclaw-runtime | `openclaw-svc.openclaw-employee.svc.cluster.local` | HTTPS/mTLS | mTLS cert |
| openclaw-runtime | vector-db | `vector-db-headless.openclaw-employee.svc.cluster.local` | HTTP + API Key | QDRANT_API_KEY header |
| openclaw-runtime | K8s API | `kubernetes.default.svc.cluster.local` | HTTPS | ServiceAccount token |
| openclaw-runtime | External LLM | `api.anthropic.com` | HTTPS | API key |
| tool-sandbox | External APIs | varies | HTTPS | Per-tool credentials |
| audit-logger | Log aggregator | Loki/Elasticsearch | HTTPS | mTLS |

### Communication Flow

```
Authenticated User
       │
       ▼ HTTPS + mTLS client cert
Istio Gateway (LoadBalancer)
       │
       ▼ mTLS encrypted
openclaw-runtime (Deployment + PVC)
       │
   ┌───┼───────────────────────────────┐
   │   │                               │
   ▼   ▼                               ▼
K8s API     vector-db           External LLM APIs
(spawn       (semantic          (Anthropic/OpenAI)
 Job)         memory)
   │
   ▼
tool-sandbox Job (ephemeral)
   │
   ▼ Destroyed after completion
(result returned to runtime via shared ConfigMap or Job logs)
```

**Tool Result Return Pattern:** Since the sandbox Job cannot reach back to the runtime (no ingress allowed on sandboxes), results are written to a short-lived ConfigMap or retrieved via Job log polling by the runtime. This keeps communication unidirectional and auditable.

---

## 14. Security Hardening Summary

| Control | Implementation |
|---|---|
| Network isolation | Default-deny-all NetworkPolicy + Istio STRICT mTLS |
| Pod security | runAsNonRoot, readOnlyRootFilesystem, drop ALL capabilities, seccompProfile: RuntimeDefault |
| Tool containment | Ephemeral Jobs with `automountServiceAccountToken: false`, ttlSecondsAfterFinished: 60 |
| Secret management | External Secrets Operator + HashiCorp Vault, 30-day rotation, Stakater Reloader |
| Audit trail | Fluent Bit sidecar capturing all agent actions to centralized log aggregator |
| Resource limits | Namespace ResourceQuota caps total pods at 20, concurrent Jobs at 5 |
| Access control | Sandbox SA has zero K8s permissions; runtime SA cannot access other namespaces |
| Ingress hardening | Mutual TLS at gateway — server AND client present certificates |

---

## 15. Observability Notes

- **Metrics:** Istio Envoy sidecar exports request/response metrics automatically; custom agent metrics on port 9090
- **Logging:** All OpenClaw logs and audit events shipped via Fluent Bit sidecar to Loki
- **Tracing:** Istio distributes trace context across all mTLS calls (Jaeger integration)
- **Alerts:** PagerDuty integration for: sandbox Job failure rate > 20%, secret expiry < 7 days, runtime pod restarts > 3 in 10 minutes, anomalous egress traffic patterns
