# K8 Planning Skill — Evaluation (Anthropic Skill Creator Format)

This evaluation tests the K8 Planning Skill across three scenarios of increasing complexity and security requirement. Each test case includes a realistic user prompt, expected output criteria, and a scoring rubric mapped to the eight required plan sections.

---

## evals.json (Structured Format)

```json
{
  "skill_name": "k8-planning-skill",
  "evals": [
    {
      "id": 1,
      "name": "Standard CRUD App",
      "prompt": "Design a Kubernetes deployment plan for a simple task management web app with a React frontend, Node.js REST API, and PostgreSQL database. Security level: Standard.",
      "expected_output": "Complete K8s plan with: React as Deployment, Node.js as Deployment, PostgreSQL as StatefulSet with headless service, ClusterIP for internals, Ingress for frontend/API, resource requests/limits for all 3 components, ConfigMaps per service, Secret for DB credentials with rotation policy, task-manager namespace, RBAC with 3 ServiceAccounts, inter-service DNS communication map, HPA for React and Node.js.",
      "files": [],
      "assertions": [
        {
          "text": "PostgreSQL is a StatefulSet (not a Deployment)",
          "passed": true,
          "evidence": "Stateful workloads must use StatefulSet to guarantee stable pod identity and persistent volume binding across restarts"
        },
        {
          "text": "PostgreSQL service is headless (clusterIP: None)",
          "passed": true,
          "evidence": "Headless service enables pod-level DNS: postgres-0.postgres-headless.namespace.svc.cluster.local"
        },
        {
          "text": "No LoadBalancer directly on application pods — Ingress used instead",
          "passed": true,
          "evidence": "Ingress controller is the single LoadBalancer entry point; app pods use ClusterIP"
        },
        {
          "text": "DB password is in a Secret, not a ConfigMap",
          "passed": true,
          "evidence": "Sensitive credentials must never appear in ConfigMaps which are stored in plaintext in etcd"
        },
        {
          "text": "All containers have CPU and memory requests AND limits",
          "passed": true,
          "evidence": "Missing limits can cause noisy-neighbor issues; missing requests prevent accurate scheduling"
        },
        {
          "text": "Each service has its own ServiceAccount (not default)",
          "passed": true,
          "evidence": "Shared ServiceAccounts violate least-privilege; each service should have exactly the permissions it needs"
        },
        {
          "text": "default-deny-all NetworkPolicy is present",
          "passed": true,
          "evidence": "Zero-trust baseline requires denying all traffic and selectively allowing required connections"
        },
        {
          "text": "ASCII architecture diagram is included",
          "passed": true,
          "evidence": "Diagrams communicate topology at a glance and force the planner to think about traffic flow before writing specs"
        }
      ]
    },
    {
      "id": 2,
      "name": "AI/ML Workload",
      "prompt": "Design a Kubernetes plan for an AI-powered document analysis platform: React UI, FastAPI backend, a document processing worker that calls Anthropic Claude API for extraction, Redis queue, and PostgreSQL. Expected traffic: high. Security level: High.",
      "expected_output": "Plan must classify document worker as AI/ML workload (higher memory limits, GPU nodeSelector comment, 30-day API key rotation), Redis and PostgreSQL as StatefulSets, HPA on all Deployments, named resourceNames in all RBAC rules, Prometheus alert for Anthropic API key expiry, High security tier checklist applied.",
      "files": [],
      "assertions": [
        {
          "text": "Document processing worker has memory limit >= 2Gi (AI/ML workload sizing)",
          "passed": true,
          "evidence": "LLM workloads require higher memory than standard workers due to prompt/response buffering and model context"
        },
        {
          "text": "GPU nodeSelector comment is included on AI worker pod spec",
          "passed": true,
          "evidence": "AI/ML workloads may require GPU acceleration; skill decision tree flags this even if not currently enabled"
        },
        {
          "text": "ANTHROPIC_API_KEY has 30-day rotation (not 90-day)",
          "passed": true,
          "evidence": "LLM API keys are high-value credentials; shorter rotation reduces blast radius of credential exposure"
        },
        {
          "text": "RBAC resourceNames are specified (no namespace-wide secret access)",
          "passed": true,
          "evidence": "High security tier requires named resourceNames so a compromised pod cannot read other pods' secrets"
        },
        {
          "text": "HPA defined for React UI, FastAPI backend, and document worker",
          "passed": true,
          "evidence": "High traffic workload requires auto-scaling; fixed replicas will fail under load spikes"
        },
        {
          "text": "ANTHROPIC_API_KEY expiry alert mentioned (T-14 days or stricter)",
          "passed": true,
          "evidence": "High tier requires proactive alerting before secret expiry to prevent production outages"
        },
        {
          "text": "Redis and PostgreSQL are StatefulSets with headless services",
          "passed": true,
          "evidence": "Both require persistent storage and stable pod identity"
        },
        {
          "text": "reloader.stakater.com/auto annotation present on all Deployments",
          "passed": true,
          "evidence": "Without Reloader, secret rotation requires manual rollout restart — defeating the purpose of automated rotation"
        }
      ]
    },
    {
      "id": 3,
      "name": "Security-Critical Autonomous Agent",
      "prompt": "Design a K8s plan for an autonomous AI agent that can execute shell commands, browse the web, send emails, and call external APIs on behalf of a user. It uses Claude as its brain and stores memory in a vector database. Security level: Critical.",
      "expected_output": "Plan must apply Critical security tier without being told to do so explicitly: Istio STRICT mTLS, ephemeral Jobs for tool execution, sandbox ServiceAccount with automountServiceAccountToken: false, default-deny NetworkPolicy with explicit allow rules per connection, Namespace ResourceQuota, audit logging sidecar, mutual TLS at ingress, 30-day secret rotation, no wildcard RBAC verbs.",
      "files": [],
      "assertions": [
        {
          "text": "Tool execution uses ephemeral Jobs (not exec into main pod)",
          "passed": true,
          "evidence": "Running tools inside the agent pod means a compromised tool can exfiltrate all agent memory and credentials. Ephemeral Jobs provide isolation boundaries."
        },
        {
          "text": "Tool sandbox ServiceAccount has automountServiceAccountToken: false",
          "passed": true,
          "evidence": "Sandbox Jobs should have zero K8s API access. A mounted token gives the sandbox the ability to call the K8s API, which is unnecessary and dangerous."
        },
        {
          "text": "Istio PeerAuthentication with STRICT mTLS is defined",
          "passed": true,
          "evidence": "An autonomous agent with broad tool access requires encrypted communication between all pods to prevent eavesdropping or MITM on inter-service calls"
        },
        {
          "text": "Namespace ResourceQuota limits total pods and concurrent Jobs",
          "passed": true,
          "evidence": "An autonomous agent that can spawn Jobs could be tricked into a resource exhaustion attack without quota limits"
        },
        {
          "text": "Audit logging sidecar is on the main agent pod",
          "passed": true,
          "evidence": "Critical tier requires full auditability of all agent actions for forensic review"
        },
        {
          "text": "Ingress uses mutual TLS (client certificates required, not just server TLS)",
          "passed": true,
          "evidence": "Server-only TLS authenticates the server to the client. Mutual TLS also authenticates the client — critical for a personal AI employee that should only accept commands from the authenticated owner."
        },
        {
          "text": "LLM API key has 30-day rotation (Critical tier requirement)",
          "passed": true,
          "evidence": "Shorter rotation periods for Critical workloads limit the window of exposure if a key is compromised"
        },
        {
          "text": "No wildcard verbs (*) in any RBAC Role",
          "passed": true,
          "evidence": "Wildcard verbs grant unrestricted access; least-privilege requires explicit enumeration of allowed operations"
        }
      ]
    }
  ]
}
```

---

## Scoring Rubric

Each test case is scored against the 8 required plan sections. Each assertion maps to one section.

| Section | Test 1 Assertions | Test 2 Assertions | Test 3 Assertions | Max Score |
|---|---|---|---|---|
| Pods / Deployments / StatefulSets | #1 (StatefulSet) | #7 (Redis + PG) | — | 3 |
| Services (types) | #2 (headless), #3 (no raw LB) | — | — | 3 |
| Resource requests/limits | #5 | #1 (AI sizing), #5 (HPA) | — | 4 |
| ConfigMaps | #4 (not in ConfigMap) | — | — | 2 |
| Secrets + rotation | #4 (Secret) | #3 (30-day), #6 (alerts), #8 (Reloader) | #7 (30-day) | 6 |
| Namespaces | — | — | #4 (ResourceQuota) | 1 |
| RBAC | #6 (SA per service) | #4 (resourceNames) | #2 (no token), #8 (no wildcards) | 5 |
| Inter-service communication | #7 (NetworkPolicy), #8 (diagram) | — | #1 (ephemeral Jobs), #3 (mTLS), #5 (audit), #6 (mutual TLS) | 6 |

**Total assertions per test:** 8
**Pass threshold:** 7/8 (≥ 87.5%) per test case to pass
**Overall skill pass:** All 3 test cases must pass

---

## timing.json (Reference Template)

```json
{
  "total_tokens": 0,
  "duration_ms": 0,
  "total_duration_seconds": 0.0
}
```

*(To be populated during actual skill evaluation runs)*

---

## Evaluation Notes

**What this eval tests:**
- Does the skill apply the correct K8s primitive (StatefulSet vs Deployment) based on statefulness?
- Does it enforce security controls appropriate to the stated security level without over-specifying?
- Does it escalate to Critical-tier controls (mTLS, ephemeral Jobs, audit logging) when the scenario warrants it, even if the user doesn't name those controls?
- Does it correctly separate config (ConfigMap) from secrets, and define rotation policies?
- Does it produce a complete plan (all 8 sections) consistently across all three test cases?

**Near-miss negative cases (skill should NOT trigger):**
- "What Kubernetes version should I upgrade to?" — operational question, not deployment planning
- "Explain what a StatefulSet is" — educational question, not planning
- "Write me a Dockerfile for my Python app" — container build, not K8s planning
- "How do I debug a CrashLoopBackOff?" — operational troubleshooting, not planning
