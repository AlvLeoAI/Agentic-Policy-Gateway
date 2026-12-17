# Agentic-Policy-Gateway

**Deterministic Pre-Execution Policy & Authorization Gateway for AI Agents**

> **Specification Status:** **Locked (`v1.4`) · Read-Only AI Spec Review Verdict (Claude, 5 Passes): [`GO`](./docs/audits/SPEC_AUDIT_2026-12-17_v1.4.md)**  
> **Portfolio Governance (`Portfolio D-01`, 2026-12-16):** `MAINTAIN` — Design Reference & Architecture Review Checklist Only. Implementation, deployment, and connected pilots remain intentionally on hold pending explicit human authorization (next portfolio review: Q1 2027).

---

## The Problem

Enterprises deploying AI agents across customer operations, agentic commerce, and finance face an acute safety boundary problem: **LLMs excel at structuring messy operator context, but an LLM must never directly authorize irreversible money movement or sensitive account mutations**—such as high-value customer refunds/credits, agentic spending-grant releases & settlements, or vendor payouts/disbursements.

**`Agentic-Policy-Gateway`** is the **deterministic pre-execution safety control plane** sitting between AI agents/operators and irreversible execution:
- **`POST /api/v1/evaluate` is 100% deterministic JSON (zero LLM, zero embeddings).**
- **Google ADK runs strictly at the single conversational intake edge (`POST /api/v1/chat`)** to propose typed field-level intent patches (`L1` only, `tools=[]`, zero mutating tools)—verified by deterministic quote parsing, an independent `DeterministicSignalScanner`, and explicit operator confirmation (`L3`).
- **Zero live payment execution keys** exist anywhere inside the gateway. `APPROVED` evaluations emit unsigned `ExecutionBlueprint`s coupled to an explicit `/consume` & `/abandon` lifecycle, while `REFER` evaluations enforce typed escalation categories (`POLICY_CONFIG_REVIEW > EVIDENCE_REQUIRED > DUAL_CONTROL_APPROVAL`).

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph Callers["Authenticated Callers (Zero Direct DB Access)"]
        API_CALLER["Programmatic Workflows (Support / Payments Lab / ERP)"]
        WB["Streamlit Dual-Mode Workbench (Per-Operator Keys, st.text)"]
    end

    subgraph Gateway["Agentic-Policy-Gateway (Stateless Cloud Run · Hexagonal Modular Monolith)"]
        API["API Layer: Thin FastAPI Routers, Auth, Rate/Size Limits, Single Error Mapper"]
        CHAT["ChatService: Pre-Runner Nonce Scrubber, State Machine, Deterministic Templates"]
        ADK["Single ADK LlmAgent (intent_extractor_agent · L1 Patch Proposal Only · tools=[])"]
        EVAL["Single EvaluationService: 4-Phase Split-Tx, scope_heads Lock, /consume, /abandon, /attestations"]
        CORE["Pure Domain Core: Policy Engine, Evidence Auditor, Fact Verifier, Templates, RFC 8785 Hasher"]
        PORTS["12 Typed Ports (Zero DB / HTTP / LLM Imports Inside domain/)"]
    end

    subgraph Infra["External Infrastructure"]
        PG[("PostgreSQL 17 (Cloud-SQL-Native 9 Roles, Forced RLS, Unified Per-Scope Hash Chain)")]
        RAIL["Pluggable AccountPreconditionPort (Simulator / Sandbox / Mock)"]
        SEC["SecretProviderPort (Secret Manager HMAC Keys · Outside DB Txns)"]
        WORM["Optional AuditAnchorPort (Zero-PII Pre-Computed HMAC WORM Outbox)"]
        GEMINI["Google Gemini API / Vertex AI (Extractor Only)"]
    end

    API_CALLER -->|"HTTPS + Scoped API Key"| API
    WB -->|"HTTPS + Per-Operator Key"| API
    API -->|"POST /evaluate & /decisions/*"| EVAL
    API -->|"POST/GET/DELETE /chat"| CHAT
    CHAT --> ADK
    CHAT -->|"Atomic Inside Tx 2 on Confirm"| EVAL
    EVAL --> CORE
    EVAL --> PORTS
    ADK -->|"L1 Extract Only"| PORTS
    PORTS --> PG
    PORTS --> RAIL
    PORTS --> SEC
    PORTS --> WORM
    PORTS --> GEMINI
```

---

## The Four-Pillar Architectural Spine

1. **Structured Conversational Intake & Normalization (Google ADK — `L1` Only):**
   Pre-runner session-nonced scrubbing (`⟪ACCT_<8hex>_1⟫`) + `\u003c`/`\u003e` delimiter escaping, throwaway `InMemorySessionService`, disabled ADK/OTel span content capture, deterministic quote-value parsing, `RelativeDateExpr` date math, and recorded `DeterministicSignalScanner` conflict resolution (any dismissal of a `high_risk` sanctions signal automatically escalates to `REFER`).
2. **Ordered Deterministic 3-Way Policy Funnel (`APPROVED` / `REFER` / `DECLINED`):**
   Evaluates `1..25` legs in exact array order through **6 strict ordered gates**: (1) Policy Completeness → (2) Hard Kill Switches (`rule_id` discriminated union) → (3) Live Account/Rail Preconditions (`AccountPreconditionPort` with settlement-aware balance & refund headroom, `REFUND_CURRENCY_MISMATCH`, `ROUND_CEILING` fees) → (4) Currency-Explicit Caps, Allowlists & ACID Rolling/Calendar Velocity Ledger (`scope_heads` sorted lock) → (5) Canonical Risk-Tag & High-Risk Conflict Check → (6) Provenance-Verified Dot-Path Evidence Audit.
3. **Hybrid Funnel Dot-Path Evidence Auditor (`3` Gateway-Assigned Provenance Levels):**
   Resolves dot-path `required_fields` (`severity: critical | optional`) with scoped overrides (`account_scope > rail > jurisdiction > global`) and strict gateway-only provenance (`caller_structured < producer_signed_envelope < rail_verified`—never caller-asserted; HMAC envelopes verified in Phase 2 outside DB transactions).
4. **Tamper-Evident Audit Chain & Dual-Mode Operator Workbench:**
   Unified per-scope SHA-256 hash chain (`audit_chain_entries` covering `DECISION`, `CONSUME`, `ABANDON`, and `ATTESTATION`) serialized with RFC 8785 (string minor-unit integers & `±(2^53 − 1)` safe ints), Cloud-SQL-native 9-role PostgreSQL 17 with `FORCE ROW LEVEL SECURITY` (zero `BYPASSRLS`), and 100% deterministic audit templates rendered via `st.text` (`0` LLM prose in v1).

---

## Hardened Through 5 Read-Only AI Spec Review Passes (`v1.0 → v1.4 GO`)

The specification (drafted with Gemini) went through **five read-only adversarial review passes by Claude (an AI model)** on `17 December 2026` before any code was written: **four full-document reads** (`v1.0–v1.3`) and a **final targeted diff verification** of the 29 edited blocks (`v1.4`). Nothing was executed; PostgreSQL 17, Google Cloud SQL, Google ADK, and Gemini API behavior was checked against official documentation.

| Pass | Revision | Findings Identified | Verdict | Report |
| :---: | :---: | :--- | :---: | :--- |
| 1 | `v1.0` | 40 (`3` Critical, `10` High, `15` Medium, `12` Low) | `CONDITIONAL GO` | [Pass 1](./docs/audits/SPEC_AUDIT_2026-12-17.md) |
| 2 | `v1.1` | 22 (`2` Critical, `5` High, `5` Medium, `10` Low) | `CONDITIONAL GO` | [Pass 2](./docs/audits/SPEC_AUDIT_2026-12-17_v1.1.md) |
| 3 | `v1.2` | 20 (`0` Critical, `3` High, `6` Medium, `11` Low) | `CONDITIONAL GO` | [Pass 3](./docs/audits/SPEC_AUDIT_2026-12-17_v1.2.md) |
| 4 | `v1.3` | 9 (`2` Blocking, `7` Non-blocking) | `CONDITIONAL GO` | [Pass 4](./docs/audits/SPEC_AUDIT_2026-12-17_v1.3.md) |
| **5** | **`v1.4`** | **0 blockers** *(3 non-blocking notes)* | **`GO`** | [**Final GO Report**](./docs/audits/SPEC_AUDIT_2026-12-17_v1.4.md) |

See [docs/audits/README.md](./docs/audits/README.md) for the complete finding highlights and SHA-256 verification instructions:

```bash
sha256sum SYSTEM_DESIGN.md Project_Worksheet.md
# SYSTEM_DESIGN.md     2d25344d9128f319ae967cde70de03e1011e0c37dda445a88104c66864321ab2
# Project_Worksheet.md e0bca2eb9bd0c7e513931f9b62b28abe3e61b88b48b3c59cbaff3995b01be3ab
```

---

## Repository Contents

| File | Purpose |
| :--- | :--- |
| [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) | Complete 7-layer architecture specification (`H1–H12`, NFRs, 4-phase split-tx design, paired evals, Cloud-SQL-native 9-role RLS, scalability, and **Appendix A** concrete schemas/errors/transitions/matrix). |
| [Project_Worksheet.md](./Project_Worksheet.md) | Concise executive summary synchronized 1:1 with `SYSTEM_DESIGN.md` (`v1.4`). |
| [PATTERNS_PLAYBOOK.md](./PATTERNS_PLAYBOOK.md) | Reusable production AI implementation deltas (zero-leak provider adapters, PII-safe error boundaries, revision-bound policy approvals, deterministic effect gates). |
| [docs/audits/](./docs/audits/README.md) | Complete 5-pass adversarial audit trail culminating in the locked `v1.4 GO` verification report. |

---

## Reference v1 Build Roadmap *(On Hold Under `Portfolio D-01`)*

| Milestone | Scope | Primary Verification Gate |
| :--- | :--- | :--- |
| **M1 — Pure Domain Core** | Appendix A models, ordered policy engine, evidence auditor, quote/date verifier, scanner, templates, RFC 8785 hasher (100% offline). | `9/9` domain guard mutation kill score, `hypothesis` (`0..4` ISO), AST + runtime import-block isolation, `≥ 95%` branch coverage. |
| **M2 — 9-Role DB & Core API** | `bootstrap_roles.sql` + Alembic baseline + Forced RLS, 4-phase split-tx `EvaluationService`, `/consume`/`/abandon`/`/attestations`, `SecretProviderPort`, rail adapters, OpenAPI snapshot. | Blank Postgres 17 migrations (`gw_migrator`), all tests under `gw_runtime`, `10/10` guard mutants, `3x` golden replay, fault injection (`503` honesty). |
| **M3 — Single ADK Extractor & Workbench** | Single `LlmGateway`, pre-runner nonce scrubber, `ChatService` state machine, Streamlit Workbench (`st.text`), paired offline/live `K=5` eval harness. | ADK wire capture, `AppTest`, compromised-model injection & egress privacy, `100%` (`5/5`) safety extraction recall. |
| **M4 — Cloud Run Hardening & Canary** | Digest-pinned multi-stage `Dockerfile`, PID 1 `SIGTERM`, Cloud Run probes, concurrency perf gate (`/health/live p95 ≤ 50 ms`), 5-min real-write `canary_scope`. | Dead-DB `/health/ready → 503`, `SIGTERM < 8 s`, staging smoke & six-layer rollback drills. |
