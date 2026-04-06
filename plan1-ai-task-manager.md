# Kubernetes Deployment Plan — Scenario 1: AI Native Task Manager

## 1. Architecture Overview

The AI Native Task Manager is a microservices application consisting of four primary services (UI, Backend APIs, Task Agent, Notification Service) backed by PostgreSQL for persistence and Redis for task queuing. The design prioritizes horizontal scalability for stateless services, strict data isolation for stateful components, and least-privilege security throughout.

All external traffic enters through an Ingress controller. Internal services communicate exclusively over ClusterIP. Stateful workloads (PostgreSQL, Redis) are managed as StatefulSets with headless services for stable DNS-based pod discovery.

```
                        ┌─────────────────────────────────────────────┐
                        │           INTERNET / USERS                  │
                        └──────────────────┬──────────────────────────┘
                                           │ HTTPS :443
                                ┌──────────▼──────────┐
                                │   Ingress Controller  │  (LoadBalancer)
                                │   (nginx/traefik)     │
                                └──────────┬────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────────┐
                    │              Namespace: task-manager-prod        │
                    │                                                  │
                    │  ┌──────────────┐     ┌──────────────────────┐  │
                    │  │  ui-frontend │────▶│    backend-api        │  │
                    │  │  (Deployment)│     │    (Deployment)       │  │
                    │  └──────────────┘     └────────┬─────────────┘  │
                    │                               │         │        │
                    │                     ┌─────────▼──┐  ┌───▼────┐  │
                    │                     │ task-agent  │  │notif-  │  │
                    │                     │(Deployment) │  │service │  │
                    │                     └──────┬──────┘  └───┬────┘  │
                    │                            │             │        │
                    │              ┌─────────────▼──┐  ┌───────▼────┐  │
                    │              │  postgres-db    │  │ redis-cache│  │
                    │              │  (StatefulSet)  │  │(StatefulSet│  │
                    │              └────────────────┘  └────────────┘  │
                    └──────────────────────────────────────────────────┘
```

---

## 2. Namespace & Isolation Strategy

```yaml
# Single namespace for full environment isolation
apiVersion: v1
kind: Namespace
metadata:
  name: task-manager-prod
  labels:
    env: production
    team: ai-taskmanager
    pod-security.kubernetes.io/enforce: restricted
```

All resources in this plan reside in `task-manager-prod`. The `pod-security.kubernetes.io/enforce: restricted` label enforces the Kubernetes Pod Security Standard at the restricted level — blocking privileged containers, requiring non-root users, and enforcing read-only root filesystems at the admission level.

---

## 3. NetworkPolicies (Default-Deny Baseline)

```yaml
# Deny ALL ingress and egress by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: task-manager-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Allow UI → Backend API only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ui-to-backend
  namespace: task-manager-prod
spec:
  podSelector:
    matchLabels:
      app: backend-api
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: ui-frontend
      ports:
        - port: 8000
---
# Allow Backend API → Task Agent, Postgres, Redis
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-egress
  namespace: task-manager-prod
spec:
  podSelector:
    matchLabels:
      app: backend-api
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: task-agent
      ports:
        - port: 8001
    - to:
        - podSelector:
            matchLabels:
              app: postgres-db
      ports:
        - port: 5432
    - to:
        - podSelector:
            matchLabels:
              app: redis-cache
      ports:
        - port: 6379
---
# Allow Task Agent → Notification Service + Redis + external LLM APIs
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-agent-egress
  namespace: task-manager-prod
spec:
  podSelector:
    matchLabels:
      app: task-agent
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: notification-service
      ports:
        - port: 8002
    - to:
        - podSelector:
            matchLabels:
              app: redis-cache
      ports:
        - port: 6379
    # External LLM API egress (Anthropic/OpenAI)
    - ports:
        - port: 443
          protocol: TCP
```

---

## 4. Workloads — StatefulSets (Data Layer First)

### 4.1 PostgreSQL StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-db
  namespace: task-manager-prod
spec:
  serviceName: postgres-headless
  replicas: 1
  selector:
    matchLabels:
      app: postgres-db
  template:
    metadata:
      labels:
        app: postgres-db
    spec:
      serviceAccountName: postgres-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 999          # postgres user
        fsGroup: 999
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
          env:
            - name: POSTGRES_DB
              valueFrom:
                configMapKeyRef:
                  name: backend-config
                  key: POSTGRES_DB_NAME
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_PASSWORD
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "$(POSTGRES_USER)"]
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "$(POSTGRES_USER)"]
            initialDelaySeconds: 5
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 20Gi
```

### 4.2 Redis StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis-cache
  namespace: task-manager-prod
spec:
  serviceName: redis-headless
  replicas: 1
  selector:
    matchLabels:
      app: redis-cache
  template:
    metadata:
      labels:
        app: redis-cache
    spec:
      serviceAccountName: redis-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        fsGroup: 999
      containers:
        - name: redis
          image: redis:7-alpine
          command: ["redis-server", "--requirepass", "$(REDIS_PASSWORD)"]
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: "200m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: redis-credentials
                  key: REDIS_PASSWORD
          volumeMounts:
            - name: redis-data
              mountPath: /data
          livenessProbe:
            exec:
              command: ["redis-cli", "ping"]
            initialDelaySeconds: 15
            periodSeconds: 10
  volumeClaimTemplates:
    - metadata:
        name: redis-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 5Gi
```

---

## 5. Workloads — Deployments (Application Layer)

### 5.1 UI Frontend

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ui-frontend
  namespace: task-manager-prod
  annotations:
    reloader.stakater.com/auto: "true"   # auto-restart on ConfigMap/Secret change
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ui-frontend
  template:
    metadata:
      labels:
        app: ui-frontend
    spec:
      serviceAccountName: ui-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        readOnlyRootFilesystem: true
      containers:
        - name: ui
          image: task-manager/ui:latest
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          envFrom:
            - configMapRef:
                name: ui-config
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

### 5.2 Backend API

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
  namespace: task-manager-prod
  annotations:
    reloader.stakater.com/auto: "true"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend-api
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      serviceAccountName: backend-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        readOnlyRootFilesystem: true
      containers:
        - name: backend
          image: task-manager/backend:latest
          ports:
            - containerPort: 8000
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "2Gi"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          envFrom:
            - configMapRef:
                name: backend-config
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: DATABASE_URL
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: redis-credentials
                  key: REDIS_URL
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 5
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

### 5.3 Task Agent

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: task-agent
  namespace: task-manager-prod
  annotations:
    reloader.stakater.com/auto: "true"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: task-agent
  template:
    metadata:
      labels:
        app: task-agent
    spec:
      serviceAccountName: agent-sa
      # GPU node selection (uncomment if GPU inference required)
      # nodeSelector:
      #   accelerator: nvidia-tesla-t4
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        readOnlyRootFilesystem: true
      containers:
        - name: agent
          image: task-manager/task-agent:latest
          ports:
            - containerPort: 8001
          resources:
            requests:
              cpu: "1"
              memory: "2Gi"
            limits:
              cpu: "2"
              memory: "4Gi"
            # GPU limit (uncomment if needed):
            # nvidia.com/gpu: "1"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          envFrom:
            - configMapRef:
                name: agent-config
          env:
            - name: ANTHROPIC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: llm-api-secrets
                  key: ANTHROPIC_API_KEY
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: redis-credentials
                  key: REDIS_URL
          livenessProbe:
            httpGet:
              path: /health
              port: 8001
            initialDelaySeconds: 20
            periodSeconds: 20
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

### 5.4 Notification Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-service
  namespace: task-manager-prod
  annotations:
    reloader.stakater.com/auto: "true"
spec:
  replicas: 2
  selector:
    matchLabels:
      app: notification-service
  template:
    metadata:
      labels:
        app: notification-service
    spec:
      serviceAccountName: notification-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        readOnlyRootFilesystem: true
      containers:
        - name: notification
          image: task-manager/notification:latest
          ports:
            - containerPort: 8002
          resources:
            requests:
              cpu: "200m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          envFrom:
            - configMapRef:
                name: notification-config
          env:
            - name: SENDGRID_API_KEY
              valueFrom:
                secretKeyRef:
                  name: notification-secrets
                  key: SENDGRID_API_KEY
            - name: TWILIO_AUTH_TOKEN
              valueFrom:
                secretKeyRef:
                  name: notification-secrets
                  key: TWILIO_AUTH_TOKEN
          livenessProbe:
            httpGet:
              path: /health
              port: 8002
            initialDelaySeconds: 10
            periodSeconds: 15
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

---

## 6. Services

| Service | Kind | Type | Port | Target | Purpose |
|---|---|---|---|---|---|
| `ingress-nginx` | Service | LoadBalancer | 443 | 80 (Ingress) | External HTTPS entry point |
| `ui-frontend-svc` | Service | ClusterIP | 3000 | ui-frontend | Internal UI access |
| `backend-api-svc` | Service | ClusterIP | 8000 | backend-api | Internal API access |
| `task-agent-svc` | Service | ClusterIP | 8001 | task-agent | Internal agent access |
| `notification-svc` | Service | ClusterIP | 8002 | notification-service | Internal notifications |
| `postgres-headless` | Service | ClusterIP (headless) | 5432 | postgres-db | StatefulSet DNS discovery |
| `redis-headless` | Service | ClusterIP (headless) | 6379 | redis-cache | StatefulSet DNS discovery |

```yaml
# Example: Backend API ClusterIP Service
apiVersion: v1
kind: Service
metadata:
  name: backend-api-svc
  namespace: task-manager-prod
spec:
  selector:
    app: backend-api
  ports:
    - port: 8000
      targetPort: 8000
  type: ClusterIP
---
# Headless service for PostgreSQL StatefulSet
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: task-manager-prod
spec:
  selector:
    app: postgres-db
  ports:
    - port: 5432
  clusterIP: None    # headless — enables DNS: postgres-db-0.postgres-headless.task-manager-prod.svc.cluster.local
  type: ClusterIP
```

---

## 7. Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: task-manager-ingress
  namespace: task-manager-prod
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.taskmanager.example.com
      secretName: task-manager-tls
  rules:
    - host: app.taskmanager.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: ui-frontend-svc
                port:
                  number: 3000
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-api-svc
                port:
                  number: 8000
```

---

## 8. Resource Summary Table

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit | Replicas |
|---|---|---|---|---|---|
| ui-frontend | 250m | 500m | 512Mi | 1Gi | 3 |
| backend-api | 500m | 1000m | 1Gi | 2Gi | 3 |
| task-agent | 1000m | 2000m | 2Gi | 4Gi | 2 |
| notification-service | 200m | 500m | 512Mi | 1Gi | 2 |
| postgres-db | 500m | 1000m | 1Gi | 2Gi | 1 |
| redis-cache | 200m | 500m | 512Mi | 1Gi | 1 |

---

## 9. ConfigMaps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ui-config
  namespace: task-manager-prod
data:
  BACKEND_API_URL: "http://backend-api-svc:8000"
  FEATURE_FLAG_DARK_MODE: "true"
  LOG_LEVEL: "info"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: task-manager-prod
data:
  POSTGRES_DB_NAME: "taskmanager"
  TASK_AGENT_URL: "http://task-agent-svc:8001"
  NOTIFICATION_URL: "http://notification-svc:8002"
  REDIS_DB_INDEX: "0"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "20"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: agent-config
  namespace: task-manager-prod
data:
  LLM_MODEL: "claude-sonnet-4-6"
  LLM_MAX_TOKENS: "4096"
  TASK_QUEUE_NAME: "task-agent-queue"
  MAX_CONCURRENT_TASKS: "10"
  LOG_LEVEL: "info"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: notification-config
  namespace: task-manager-prod
data:
  EMAIL_FROM: "noreply@taskmanager.example.com"
  SMS_FROM_NUMBER: "+15551234567"
  RETRY_ATTEMPTS: "3"
  LOG_LEVEL: "info"
```

---

## 10. Secrets Management & Rotation Policy

### Secret Inventory

| Secret Name | Keys | Rotation Period | Backend | Method |
|---|---|---|---|---|
| `db-credentials` | POSTGRES_USER, POSTGRES_PASSWORD, DATABASE_URL | 90 days | HashiCorp Vault | External Secrets Operator |
| `redis-credentials` | REDIS_PASSWORD, REDIS_URL | 90 days | HashiCorp Vault | External Secrets Operator |
| `llm-api-secrets` | ANTHROPIC_API_KEY | 30 days | AWS Secrets Manager | External Secrets Operator |
| `notification-secrets` | SENDGRID_API_KEY, TWILIO_AUTH_TOKEN | 60 days | AWS Secrets Manager | External Secrets Operator |
| `task-manager-tls` | tls.crt, tls.key | 90 days (auto) | cert-manager | Let's Encrypt auto-renew |

### Rotation Strategy

**External Secrets Operator (ESO) Configuration:**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: llm-api-secrets
  namespace: task-manager-prod
spec:
  refreshInterval: 1h          # checks for rotation every hour
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: llm-api-secrets
    creationPolicy: Owner
  data:
    - secretKey: ANTHROPIC_API_KEY
      remoteRef:
        key: task-manager/llm
        property: anthropic_api_key
```

**Stakater Reloader** watches all Secrets tagged with `reloader.stakater.com/auto: "true"` and triggers a rolling restart of dependent Deployments automatically when a Secret is rotated — zero manual intervention required.

**Expiry Alerting:** Prometheus + Alertmanager rule fires at T-14 days before any secret expiry. Alert routes to PagerDuty/Slack for manual renewal of secrets not managed by ESO.

---

## 11. RBAC — Roles & RoleBindings

### ServiceAccounts (one per service — never share)

```yaml
# Example for Task Agent — highest privilege of the group
apiVersion: v1
kind: ServiceAccount
metadata:
  name: agent-sa
  namespace: task-manager-prod
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: agent-role
  namespace: task-manager-prod
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["agent-config"]
    verbs: ["get", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["llm-api-secrets", "redis-credentials"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: agent-rolebinding
  namespace: task-manager-prod
subjects:
  - kind: ServiceAccount
    name: agent-sa
    namespace: task-manager-prod
roleRef:
  kind: Role
  name: agent-role
  apiGroup: rbac.authorization.k8s.io
```

### RBAC Matrix Summary

| ServiceAccount | Resources | Verbs | Notes |
|---|---|---|---|
| `ui-sa` | configmaps/ui-config | get, watch | Read-only, named resource only |
| `backend-sa` | configmaps/backend-config, secrets/db-credentials, secrets/redis-credentials | get, watch | No write access |
| `agent-sa` | configmaps/agent-config, secrets/llm-api-secrets, secrets/redis-credentials | get, watch | Named resourceNames only |
| `notification-sa` | configmaps/notification-config, secrets/notification-secrets | get, watch | Named resourceNames only |
| `postgres-sa` | secrets/db-credentials | get | Minimal — DB manages itself |
| `redis-sa` | secrets/redis-credentials | get | Minimal |

**Principles enforced:**
- No wildcard verbs (`*`) anywhere
- `resourceNames` specified for all sensitive secrets — pods cannot access other secrets in the namespace
- No ClusterRole for any application workload — all Roles are namespace-scoped

---

## 12. Inter-Service Communication

### DNS-Based Service Discovery

Kubernetes internal DNS resolves service names using the pattern:
```
<service-name>.<namespace>.svc.cluster.local
```

| From | To | DNS Address | Protocol | Port |
|---|---|---|---|---|
| Ingress | ui-frontend | `ui-frontend-svc.task-manager-prod.svc.cluster.local` | HTTP | 3000 |
| Ingress | backend-api | `backend-api-svc.task-manager-prod.svc.cluster.local` | HTTP | 8000 |
| backend-api | task-agent | `task-agent-svc.task-manager-prod.svc.cluster.local` | HTTP/gRPC | 8001 |
| task-agent | notification-service | `notification-svc.task-manager-prod.svc.cluster.local` | HTTP | 8002 |
| backend-api | postgres | `postgres-headless.task-manager-prod.svc.cluster.local` | TCP | 5432 |
| task-agent | redis | `redis-headless.task-manager-prod.svc.cluster.local` | TCP | 6379 |
| task-agent | External LLM APIs | api.anthropic.com | HTTPS | 443 |

StatefulSet pod-level DNS (headless service):
```
postgres-db-0.postgres-headless.task-manager-prod.svc.cluster.local
redis-cache-0.redis-headless.task-manager-prod.svc.cluster.local
```

### Communication Flow

```
User Request
    │
    ▼ HTTPS
Ingress (nginx)
    │
    ├──▶ /        → ui-frontend-svc:3000
    │
    └──▶ /api     → backend-api-svc:8000
                          │
                  ┌───────┴────────┐
                  │                │
                  ▼                ▼
          task-agent-svc:8001   postgres:5432
                  │
         ┌────────┴────────┐
         │                 │
         ▼                 ▼
  redis:6379      notification-svc:8002
                           │
                           ▼
                  External (SendGrid/Twilio)
```

---

## 13. Horizontal Pod Autoscaling

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-api-hpa
  namespace: task-manager-prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend-api
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

HPA configured for: `backend-api` (3–10 replicas), `task-agent` (2–8 replicas), `ui-frontend` (3–8 replicas), `notification-service` (2–5 replicas). StatefulSets are not auto-scaled.

---

## 14. Observability Notes

- **Metrics:** Prometheus scrapes all pods via `prometheus.io/scrape: "true"` annotations
- **Logging:** Structured JSON logs from all services; collected by Fluentd/Loki
- **Tracing:** OpenTelemetry SDK instrumented in backend-api and task-agent for distributed tracing (Jaeger/Tempo)
- **Dashboards:** Grafana dashboards per service for CPU, memory, request rate, error rate, LLM token consumption
