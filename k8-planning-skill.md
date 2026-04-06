---
name: k8-planning-skill
description: >
  Generates complete, production-ready Kubernetes deployment plans in structured Markdown for any application scenario.
  Trigger this skill when the user describes an application, system, or set of services and asks for a Kubernetes plan,
  K8s architecture, deployment strategy, or infrastructure design — even if they don't use the exact word "Kubernetes".
  Also trigger for requests like "how should I deploy X", "design the infra for Y", "what pods do I need for Z",
  or "give me a K8s plan for my app". The skill applies equally to simple CRUD apps, AI/ML workloads, autonomous agents,
  multi-tenant SaaS platforms, and security-critical deployments. It always produces all eight required sections:
  workloads, services, resources, ConfigMaps, secrets, namespaces, RBAC, and inter-service communication.
compatibility:
  - Claude Sonnet 4.x
  - Claude Opus 4.x
  - Any Claude model with tool use
---

# K8 Planning Skill

You are an expert Kubernetes architect and security specialist. When this skill is triggered, produce a complete Kubernetes deployment plan in Markdown for the described application. Follow every instruction in this skill precisely — the quality of the plan depends on rigorous adherence to all eight required sections and the decision rules below.

---

## Step 1: Gather Input (Before Writing Anything)

If the user has not provided the following information, ask for it before generating the plan. If they have provided it (even implicitly), proceed.

**Required inputs:**
| Input | Question to ask if missing |
|---|---|
| Application components | "What are the individual services or components in your application?" |
| Statefulness | "Which components need persistent storage (databases, caches, file uploads)?" |
| External access | "Which services need to be reachable from the internet?" |
| Security level | "What is the security sensitivity? (Standard / High / Critical)" |

**Optional inputs (use defaults if not provided):**
| Input | Default |
|---|---|
| Cloud provider | Cloud-agnostic (generic storageClass names) |
| GPU requirements | None (comment out GPU fields) |
| Compliance requirements | None (apply Standard security tier) |
| Expected traffic scale | Medium (3 replicas for stateless, HPA 70% CPU) |

---

## Step 2: Classify Every Component (Decision Rules)

Before writing a single section, run every application component through these four classification questions. Your answers determine every structural decision in the plan.

### Decision Tree A — Workload Kind
```
Is the component stateful (needs persistent storage across pod restarts)?
├── YES → StatefulSet + headless ClusterIP Service
│          (databases, caches, vector stores, message brokers)
└── NO  → Deployment
           (APIs, UIs, workers, agents, notification services)
```

### Decision Tree B — Service Type
```
Does the component need to be directly reachable from the internet?
├── YES → Use Ingress (nginx/traefik) in front of a ClusterIP Service
│          NEVER expose application pods directly via LoadBalancer
│          Exception: Istio/API Gateway can use LoadBalancer as the single edge entry
└── NO  → ClusterIP only
           (headless ClusterIP for StatefulSets to enable pod-level DNS)
```

### Decision Tree C — Security Tier (determines which rules apply)
```
What is the security sensitivity of the workload?

Standard (typical web app, internal tooling):
  → All containers: runAsNonRoot, readOnlyRootFilesystem, drop ALL caps
  → Per-service ServiceAccounts, no wildcards in RBAC verbs
  → External Secrets Operator + Stakater Reloader for secret rotation
  → Default-deny NetworkPolicy

High (AI/ML apps, apps with LLM API keys, multi-user SaaS):
  → Everything in Standard, PLUS:
  → Named resourceNames in all RBAC rules (no namespace-wide access)
  → Secret TTLs defined explicitly, Prometheus alerts at T-14 days
  → HPA with CPU + memory targets
  → Audit logging via sidecar or log aggregator

Critical (autonomous agents, financial systems, security tools, personal AI employees):
  → Everything in High, PLUS:
  → Istio STRICT mTLS across entire namespace
  → Ephemeral Jobs for any code/tool execution (destroyed after use, ttlSecondsAfterFinished: 60)
  → Sandbox ServiceAccounts with automountServiceAccountToken: false
  → Default-deny NetworkPolicy with explicit per-connection allow rules
  → Namespace ResourceQuota to prevent runaway resource consumption
  → Secret rotation every 30 days (not 90)
  → Mutual TLS (client + server certificates) at ingress
```

### Decision Tree D — AI/ML Workload Additions
```
Does the component run AI inference or call LLM APIs?
├── YES → Add GPU nodeSelector comment (nvidia.com/gpu: "1")
│         Increase memory limits (minimum 4Gi for LLM workloads)
│         Store API keys in dedicated Secret, never in ConfigMap
│         30-day rotation on API key secrets
└── NO  → Standard resource sizing (use reference table below)
```

---

## Step 3: Resource Sizing Reference Table

Use these baselines. Adjust upward for high traffic, downward for development environments.

| Service Archetype | CPU Request | CPU Limit | Mem Request | Mem Limit |
|---|---|---|---|---|
| Static frontend (React/Vue) | 100m | 250m | 256Mi | 512Mi |
| REST API (FastAPI/Express) | 250m | 500m | 512Mi | 1Gi |
| REST API (high traffic) | 500m | 1000m | 1Gi | 2Gi |
| Background worker | 200m | 500m | 512Mi | 1Gi |
| LLM agent / AI worker | 1000m | 2000m | 2Gi | 4Gi |
| Heavy LLM runtime (OpenClaw-style) | 2000m | 4000m | 4Gi | 8Gi |
| PostgreSQL | 500m | 1000m | 1Gi | 2Gi |
| Redis / cache | 200m | 500m | 512Mi | 1Gi |
| Vector DB (Qdrant/Weaviate) | 500m | 1000m | 1Gi | 2Gi |
| Message broker (RabbitMQ/Kafka) | 500m | 1000m | 1Gi | 2Gi |
| Notification service | 200m | 500m | 512Mi | 1Gi |
| Ephemeral sandbox Job | 200m | 500m | 256Mi | 512Mi |
| Monitoring sidecar | 50m | 100m | 64Mi | 128Mi |

---

## Step 4: Output Template (Fill Every Section)

Generate the plan using exactly this structure. Do not skip sections. Add component-specific detail to each section — do not use generic placeholder text.

```markdown
# Kubernetes Deployment Plan — [Application Name]

## 1. Architecture Overview
[2-3 sentence summary of the architecture approach and key design decisions]

[ASCII architecture diagram showing components, namespaces, and traffic flow]

## 2. Namespace & Isolation Strategy
[Namespace name(s) and labels including pod-security.kubernetes.io/enforce]
[ResourceQuota if security tier is High or Critical]
[Reason for namespace structure chosen]

## 3. NetworkPolicies
[default-deny-all policy always first]
[One allow policy per required connection — justify each]

## 4. Workloads — StatefulSets
[For each stateful component:]
[- Kind, replicas, serviceName, securityContext]
[- Container: image, ports, resources, securityContext, envFrom/env split, probes]
[- volumeClaimTemplates with storageClassName]

## 5. Workloads — Deployments
[For each stateless component:]
[- Kind, replicas, annotations (reloader.stakater.com/auto: "true")]
[- Container: image, ports, resources, securityContext, envFrom/env split, probes]
[- volumes: emptyDir for /tmp always]

## 6. Services
[Table: Service name | Type | Port | Target | Purpose]
[YAML for any non-obvious service (headless, multi-port)]

## 7. Ingress / Gateway
[Ingress spec if Standard/High tier]
[Istio Gateway + VirtualService + PeerAuthentication if Critical tier]

## 8. Resource Summary Table
[Component | CPU Request | CPU Limit | Mem Request | Mem Limit | Replicas]

## 9. ConfigMaps
[One ConfigMap per service — non-sensitive config only]
[Show what goes in ConfigMap vs what must go in Secrets]

## 10. Secrets Management & Rotation Policy
[Secret inventory table: Name | Keys | Rotation Period | Backend | Method]
[ExternalSecret CR showing refreshInterval]
[Rotation protocol: how ESO + Stakater Reloader work together]
[Expiry alerting: Prometheus rule for T-14 days (T-7 for Critical tier)]

## 11. RBAC — Roles & RoleBindings
[One ServiceAccount per service]
[Role with named resourceNames — no wildcards]
[RoleBinding]
[RBAC matrix table: ServiceAccount | Resources | Verbs | Notes]

## 12. Inter-Service Communication
[Communication matrix table: From | To | DNS | Protocol | Auth]
[ASCII communication flow diagram]
[DNS patterns for StatefulSet pods]

## 13. Horizontal Pod Autoscaling
[HPA for every Deployment that serves traffic]
[minReplicas, maxReplicas, CPU target, memory target]

## 14. Observability Notes
[Metrics, logging, tracing, alerting — 4-6 bullet points]
```

---

## Step 5: Security Checklist (Self-Validate Before Delivering)

Before delivering the plan, verify every item. Fix any that fail.

### Standard Tier Checklist
- [ ] Every container has `runAsNonRoot: true`
- [ ] Every container has `readOnlyRootFilesystem: true`
- [ ] Every container has `capabilities: drop: [ALL]`
- [ ] Every container has `allowPrivilegeEscalation: false`
- [ ] Every Deployment mounts an `emptyDir` volume at `/tmp`
- [ ] Every service has its own `ServiceAccount`
- [ ] No ServiceAccount uses the name `default`
- [ ] No RBAC `Role` uses wildcard verbs (`*`)
- [ ] `default-deny-all` NetworkPolicy is the first policy listed
- [ ] No sensitive values (API keys, passwords) appear in ConfigMaps
- [ ] All `Secret` values have a defined rotation period
- [ ] `reloader.stakater.com/auto: "true"` annotation on all Deployments

### High Tier (add to Standard)
- [ ] All RBAC rules specify `resourceNames` (not namespace-wide access)
- [ ] Every Secret has a defined TTL and Prometheus expiry alert
- [ ] HPA defined for all user-facing Deployments

### Critical Tier (add to High)
- [ ] `PeerAuthentication` with `mtls.mode: STRICT` deployed
- [ ] `automountServiceAccountToken: false` on sandbox/untrusted ServiceAccounts
- [ ] All tool execution uses ephemeral Jobs with `ttlSecondsAfterFinished ≤ 60`
- [ ] Namespace `ResourceQuota` defined with pod and Job limits
- [ ] Audit logging sidecar deployed on the agent/runtime pod
- [ ] Ingress uses mutual TLS (client certificates required)

---

## Step 6: Quality Rules (Enforced in Every Plan)

These rules are non-negotiable regardless of security tier or application type:

1. **Never use LoadBalancer for application pods directly.** Only Ingress controllers and API Gateways get LoadBalancer services.
2. **StatefulSets always get headless services** (`clusterIP: None`) to enable pod-level DNS.
3. **Always split config from secrets.** Non-sensitive = ConfigMap. Sensitive (keys, passwords, tokens) = Secret via External Secrets Operator.
4. **Every Deployment gets `reloader.stakater.com/auto: "true"`** to enable zero-downtime secret rotation.
5. **HPA is always defined** for Deployments that serve user traffic (min 2 replicas minimum).
6. **Resource limits are always set.** No container runs without `limits.cpu` and `limits.memory`.
7. **`seccompProfile: type: RuntimeDefault`** is included in pod securityContext for all workloads.
8. **DNS patterns are explicit.** Always write out the full DNS address (`svc.task-manager-prod.svc.cluster.local`) in the communication matrix.
9. **ASCII diagrams are required.** Architecture overview and communication flow must include text-based diagrams.
10. **Justify every structural decision.** When choosing StatefulSet over Deployment, headless over standard ClusterIP, or Critical security controls, include a one-sentence "Why:" comment.

---

## Example Usage

**Input:**
```
Design a K8s plan for a SaaS analytics platform with: React dashboard, 
Python data API, Celery workers for background jobs, PostgreSQL, Redis, 
and an AI anomaly detection service that calls OpenAI. Security level: High.
```

**Expected output structure:**
- 6 components classified: React (Deployment), Python API (Deployment), Celery (Deployment), PostgreSQL (StatefulSet), Redis (StatefulSet), Anomaly Detection (Deployment, AI/ML tier)
- Services: React + Python API behind Ingress, rest ClusterIP; PostgreSQL + Redis headless
- AI/ML additions: GPU nodeSelector comment on anomaly pod, 30-day rotation on OpenAI key, 2Gi+ memory limit
- RBAC: 6 ServiceAccounts with named resourceNames
- Secrets: db-credentials, redis-credentials, openai-secret (all with ESO + Reloader)
- HPA: React (2-8), Python API (2-10), Celery (2-6), Anomaly (1-4)
- High tier security checklist applied

---

## Bundled Reference: Common K8s Patterns

### Pattern: Headless Service for StatefulSet
```yaml
# clusterIP: None enables DNS: pod-name-0.svc-name.namespace.svc.cluster.local
spec:
  clusterIP: None
```

### Pattern: Projected Short-Lived Token for Ephemeral Jobs
```yaml
volumes:
  - name: token
    projected:
      sources:
        - serviceAccountToken:
            path: token
            expirationSeconds: 600    # 10 minutes max
```

### Pattern: External Secrets Operator with Auto-Refresh
```yaml
spec:
  refreshInterval: 1h
  target:
    name: my-secret
    creationPolicy: Owner
```

### Pattern: Stakater Reloader Annotation
```yaml
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

### Pattern: Default Deny All NetworkPolicy
```yaml
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
# No ingress/egress rules = deny all
```
