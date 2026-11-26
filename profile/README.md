<p align="center">
  <a href="https://graphlab.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/header-light.svg" />
      <img alt="GraphLab — Autonomous AI agents in Slack, 100% inside your own cloud" src="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/header-light.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://graphlab.ai"><strong>Website</strong></a> &nbsp;·&nbsp;
  <a href="https://graphlab.ai/#sikkerhet"><strong>Security &amp; GDPR</strong></a> &nbsp;·&nbsp;
  <a href="https://graphlab.ai/#kontakt"><strong>Request Security Brief</strong></a> &nbsp;·&nbsp;
  <a href="https://graphlab.ai/#kontakt"><strong>Book a 20-min Walkthrough</strong></a> &nbsp;·&nbsp;
  <a href="mailto:hei@graphlab.ai"><strong>hei@graphlab.ai</strong></a>
</p>

---

**GraphLab** builds a self-hosted, zero-trust autonomous AI-agent platform inside Slack — running **100% inside your own cloud** (AWS EKS, GCP GKE, Azure AKS, or single-VM `k3s`). Built in Oslo for Nordic and European teams moving past private chat tabs into safe, multiplayer agent workflows across Engineering, Product, Support, Ops, and Finance.

### Zero-Trust Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/architecture-light.svg" />
    <img alt="GraphLab Zero-Trust Two-Namespace Kubernetes Architecture" src="https://raw.githubusercontent.com/graphlab-ai/.github/main/assets/architecture-light.svg" width="100%" />
  </picture>
</p>

Every deployment splits workloads across two Kubernetes namespaces enforcing Pod Security `restricted` and default-deny `NetworkPolicy`:

- **`graphlab-system`** holds long-lived infrastructure and credentials (`graphlab-listener` over outbound-only Slack Socket Mode, `graphlab-gateway` multi-LLM SSE proxy + Policy-as-Code brokers, PostgreSQL 18, and OpenObserve).
- **`graphlab-jobs`** runs ephemeral, air-gapped single-run sandboxes (rootless `UID 10001`, read-only root filesystem, zero raw secrets, zero MCP) that communicate strictly with `graphlab-gateway` over plain HTTP/JSON and SSE using a short-lived, channel-scoped HS256 job token.

---

### Core Engineering Guarantees

| Pillar | How It Works |
| :--- | :--- |
| **100% Own Cloud · 0 Inbound Ports** | Deploys into your VPC/Kubernetes cluster or a single `k3s` VM via a versioned OCI Helm chart. Slack Socket Mode connects outbound over TLS 1.3 only — zero source code or customer data touches GraphLab servers. |
| **Zero-Trust Brokers & Progressive Autonomy** | Sandboxes never see API keys or OAuth tokens. Policies run outside the LLM via declarative YAML (`brokers.yaml`): start with read-only or Draft PRs, then unlock scoped, audited, revertible writes per channel. |
| **Prompt-Injection & Lethal Trifecta Defense** | Untrusted external inputs (e.g. support tickets or external docs) are architecturally isolated from unsupervised external writes and unrelated private brokers. Slack guests and Slack Connect channels are blocked by default. |
| **Model-Agnostic · >90% Prompt Caching** | Route tasks across Vertex EU, Bedrock EU, Azure Sweden, OpenRouter, or self-hosted local LLMs with automatic failover, hard daily/monthly USD spend caps, and per-job step limits — zero vendor lock-in. |
| **Auditability, PII Scrubbing & Compliance** | Deterministic secret and Norwegian PII (`fnr`, email, phone) redaction before context or output; metadata-only Postgres + OpenObserve telemetry (zero raw prompt logging by default); ships with ROS/DPIA, AML kap. 9, and EU AI Act templates. |
| **GitOps & InfoSec-Inspectable** | Two-file customer configuration (`values.yaml` + `brokers.yaml`) ready for Flux CD or Argo CD. InfoSec teams can inspect rendered Kubernetes manifests (`helm template`) and source code under NDA prior to rollout. |

---

### Scoped Tool & Nordic Register Ecosystem

| Category | Integrations | Default Broker Posture |
| :--- | :--- | :--- |
| **Code & Engineering** | GitHub, GitLab, Azure DevOps, Kubernetes / Argo CD | Read + signed Draft PR/MR only — approve, merge, main pushes & CI secrets hard-blocked |
| **Docs & Product** | Notion, Confluence, Linear, Jira, Google Workspace, M365 | Allowlisted spaces/projects; scoped, versioned & revertible writes |
| **Observability & Support** | Grafana, Sentry, Datadog, Zendesk, Intercom, OpenObserve | Read-only logs/metrics (validated SQL/queries); PII-scrubbed support drafts & gradual HITL |
| **Finance, ERP & CRM** | Tripletex, PowerOffice Go, Xledger, HubSpot, Salesforce | **Strict read-only** for ERP/finance — payments, payroll & ledger posting hard-blocked |
| **Norwegian & EU Registers** | Brreg, Doffin, Finanstilsynet, SSB, Norges Bank, Kartverket, Peppol, TED, VIES, GLEIF | Read-only verified public data with deterministic DOB/PII stripping & SSRF protection |

---

### 60-Day Production Pilot

| Phase | Scope |
| :--- | :--- |
| **Week 1 · Discovery & Risk** | Select 5–8 priority tools, complete per-tool risk/GDPR cards, and sign off Policy-as-Code rules with InfoSec/DPO. |
| **Week 2 · Live in Your Cloud** | Deploy via Helm / GitOps into your cluster with scoped brokers, EU/local LLM routing, and telemetry (~4–6 hrs from 1 platform engineer). |
| **Weeks 3–8 · Org-Wide Rollout** | Hands-on workshops across Product, Support, Ops, Finance, and Engineering + nightly QA/doc jobs and a Day-50 telemetry report. Clean Day-45 opt-out gate. |

---

<p align="center">
  <sub>
    <strong>Graphlab AS</strong> · Org.nr. 933 516 040 · Oslo, Norway ·
    <a href="https://graphlab.ai">graphlab.ai</a> ·
    <a href="mailto:hei@graphlab.ai">hei@graphlab.ai</a>
    <br />
    Platform repositories are private and distributed as versioned OCI Helm charts &amp; GitOps templates (source &amp; manifests inspectable under NDA).
  </sub>
</p>
