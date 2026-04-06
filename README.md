# Kubernetes Deployment Plans — AI-400 Project 2

This repository contains production-quality Kubernetes deployment plans for two AI application scenarios, plus a reusable agent skill that can generate equivalent plans for any future project.

---

## Files

| File | Description |
|---|---|
| [`plan1-ai-task-manager.md`](plan1-ai-task-manager.md) | K8s deployment plan for the AI Native Task Manager |
| [`plan2-ai-employee-openclaw.md`](plan2-ai-employee-openclaw.md) | K8s deployment plan for the AI Employee using OpenClaw |
| [`k8-planning-skill.md`](k8-planning-skill.md) | Reusable K8 Planning Skill (Anthropic Skill Creator format) |
| [`skill-eval.md`](skill-eval.md) | Skill evaluation with 3 test cases and scoring rubric |

---

## Scenario 1 — AI Native Task Manager

**Components:** UI Interface, Backend APIs, Task Agent, Notification Service, PostgreSQL, Redis

**Plan covers:**
- Deployments for all stateless services with securityContext hardening
- StatefulSets for PostgreSQL and Redis with headless services and encrypted PVCs
- Ingress → ClusterIP architecture (no direct LoadBalancer exposure)
- Default-deny-all NetworkPolicy with per-connection allow rules
- ConfigMaps per service, Secrets via External Secrets Operator + HashiCorp Vault
- 90-day DB credential rotation, 30-day LLM API key rotation, Stakater Reloader integration
- Per-service ServiceAccounts with named resourceNames in all RBAC Roles
- HPA for all user-facing Deployments (CPU + memory targets)
- Full inter-service DNS communication matrix

**Security tier:** Standard (with High-tier RBAC practices)

---

## Scenario 2 — AI Employee using OpenClaw

**Components:** OpenClaw Runtime, Vector DB (Qdrant), Tool Execution Sandboxes

**Plan covers:**
- OpenClaw Deployment with PVC for persistent agent memory (ports 18789/18790)
- Qdrant StatefulSet with encrypted storage for semantic memory
- Ephemeral Jobs for all tool execution — destroyed after use (ttlSecondsAfterFinished: 60)
- Istio STRICT mTLS across entire namespace — no plaintext inter-pod traffic
- Mutual TLS at Istio Gateway — client certificates required, not just server TLS
- Namespace ResourceQuota capping pods at 20 and concurrent Jobs at 5
- Sandbox ServiceAccount with `automountServiceAccountToken: false`
- Audit logging sidecar (Fluent Bit) on the runtime pod
- 30-day secret rotation with ESO + Vault dynamic secrets

**Security tier:** Critical (zero-trust, ephemeral sandboxes, Istio mTLS, full audit trail)

---

## K8 Planning Skill

The [`k8-planning-skill.md`](k8-planning-skill.md) is a reusable agent skill in Anthropic Skill Creator format. Any Claude agent loaded with this skill can generate complete K8s deployment plans for any application scenario.

**Skill capabilities:**
- Classifies every service component via four decision trees (StatefulSet vs Deployment, Service type, Security tier, AI/ML workload)
- Applies Standard / High / Critical security checklists automatically based on stated security sensitivity
- Enforces 10 non-negotiable quality rules across all plans
- Includes a 15-row resource sizing reference table for common service archetypes
- Produces plans covering all 8 required sections consistently

**Usage:** Load `k8-planning-skill.md` into Claude Code or any Claude agent session, then describe your application and ask for a K8s plan.

---

## Skill Evaluation

The [`skill-eval.md`](skill-eval.md) contains:
- 3 test cases: Standard CRUD app, AI/ML workload, Security-Critical autonomous agent
- 8 scored assertions per test case mapped to the 8 required plan sections
- Pass threshold: 7/8 assertions per test (≥ 87.5%)
- evals.json format compatible with Anthropic Skill Creator

---

## Design Principles Applied

All plans enforce these non-negotiable rules:

1. Databases and caches → StatefulSets with headless services (never Deployments)
2. No application pod directly exposed via LoadBalancer — Ingress or Istio Gateway only
3. Every pod has its own ServiceAccount — never share or use `default`
4. All containers: `runAsNonRoot`, `readOnlyRootFilesystem`, `drop: [ALL]` capabilities
5. Secrets via External Secrets Operator — never hardcoded, never in ConfigMaps
6. Stakater Reloader on all Deployments for zero-downtime secret rotation
7. Default-deny-all NetworkPolicy is the baseline — every allowed connection is explicit
8. HPA defined for all user-facing Deployments
9. All resource requests and limits defined — no unbounded containers
10. ASCII architecture diagrams in every plan

---

## Project Context

PIAIC AI-400 Hackathon — Project 2: Kubernetes Deployment Planning
