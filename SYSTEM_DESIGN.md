# System Design — Agentic Pre-Execution Policy & Authorization Gateway (`Agentic-Policy-Gateway`)

> **Document Status:** All 7 Layers + Appendix A Locked · Audit Remediation Revision **v1.4**  
> **Repository:** https://github.com/AlvLeoAI/Agentic-Policy-Gateway  
> **Portfolio Governance (`Portfolio D-01`, 2026-12-16):** `MAINTAIN` — Design Reference & Review Checklist Only. Implementation, deployment, and connected pilots remain intentionally on hold pending explicit human authorization (next review: Q1 2027).  
> **Target Stack (v1 Reference):** Python 3.12 · FastAPI · Pydantic v2 · Google ADK (pinned version) · PostgreSQL 17 (Cloud SQL / local Docker) · Pluggable Account Precondition & Optional WORM Audit Anchor Ports · Streamlit Dual-Mode Workbench · Google Cloud Run

## Design Progress
- [x] **Layer 1:** Problem Framing, Portfolio Alignment, Functional Scope, Hard Invariants (`H1–H12`), Non-Functional Requirements & AI/LLM Justification
- [x] **Layer 2:** High-Level Architecture, Deterministic/Probabilistic Boundary, Component Topology, Mutation Authority (`L0–L4`), Separation of Concerns & State Ownership
- [x] **Layer 3:** Agent Loop, Context Construction, Explicit State Machine & Bounds, Capability Contracts, End-to-End Grounding & Offline Determinism
- [x] **Layer 4:** Data Model, Concurrency Control, Idempotency & Retries, Partial Failures & Expiry, and Clock/Timezone Discipline
- [x] **Layer 5:** Evaluation, Testing Pyramid, Paired Offline/Live Evals, Grading Strategy, Tagged Synthetic Datasets & Release Gates (`G1–G10`)
- [x] **Layer 6:** Security, Least-Privilege Auth/DB/IAM, Data Privacy & Retention, AI-Specific Security, and Reproducible Deployment & Six-Layer Rollback
- [x] **Layer 7:** Scalability Analysis (`1x → 100x`), Concurrency Perf Gate, Anti-Overengineering Guardrails & Phased Roadmap
- [x] **Appendix A:** Concrete v1 Core Contracts (Full Schemas, Policy Rules, RFC 8785 Hashing, Error Table, Session Transition Table & Cloud-SQL-Native 9-Role RLS Matrix)

---

## Layer 1: Problem Framing, Scope, Hard Invariants & NFRs

### 1.1 Problem Framing & System Boundary

**The problem in one line:**  
Enterprises want AI agents and automated workflows to handle high-stakes operational and financial actions—**high-value customer refunds/credits, agentic spending-grant releases & settlements, and vendor payouts/disbursements**—but cannot allow an LLM to directly authorize irreversible money movement or sensitive account mutations. Operators and orchestrators need an instant, reproducible, auditable control plane that evaluates every proposed action against overlapping corporate policies, live account/ledger preconditions, rolling velocity limits, and provenance-verified compliance evidence before anything executes.

**The Four-Pillar Architectural Spine:**
1. **Structured Intake & Normalization (Google ADK):** Converts messy operator chat into typed field-level `ActionIntent` proposals (`L1`) verified with verbatim `source_quote` grounding, deterministic quote-value parsing, and an independent `DeterministicSignalScanner` backstop (zero optimistic defaults).
2. **Ordered Deterministic 3-Way Policy Funnel (`APPROVED` / `REFER` / `DECLINED`):** Evaluates every leg against its explicit `account_scope_id` (bound strictly to one canonical `source_account_ref` shared across `allowed_rails`) through ordered deterministic gates: policy completeness → hard kill switches → account/rail preconditions → currency-explicit caps, allowlists & ACID rolling/calendar velocity ledger → provenance-verified dot-path evidence audit.
3. **Hybrid Funnel Dot-Path Evidence Auditor:** Resolves dot-path `required_fields` (`severity: critical | optional`, explicit `min_provenance ∈ {caller_structured, producer_signed_envelope, rail_verified}` assigned exclusively by the gateway—never caller-asserted) with scoped overrides (`account_scope > rail > jurisdiction > global`)—failing closed whenever a triggered risk condition's evidence block is absent, expired, or under-provenanced.
4. **Dual-Mode Operator Workbench (Streamlit):** Enables authenticated human operators to inspect **Conversational ADK Intake** and **Raw JSON Simulation / Replay** side-by-side with authoritative decision cards, gate traces, missing compliance evidence, and 100% deterministic templates (`0` LLM prose generation).

**What the system IS (v1 — Pure Pre-Execution Control Plane):**
- A **deterministic pre-execution policy & authorization gateway** serving both programmatic JSON workflows (`POST /api/v1/evaluate` — 100% LLM-free) and conversational operator intake (`POST /api/v1/chat`).
- A **live account & ledger precondition verifier** via a pluggable **`AccountPreconditionPort`** (v1 ships a deterministic **Simulator Ledger Adapter** plus **Sandbox/Mock Rail Adapters** verifying account existence, active/unfrozen/unpaused status, KYC/KYB verification, available balance or upstream spending-grant headroom, original-transaction refund headroom, sanctions/hold flags, currency precision, and fee/surcharge schedules).
- A **tamper-evident audit recorder** committing every non-dry-run decision AND lifecycle event (`DECISION`, `CONSUME`, `ABANDON`, `ATTESTATION`) durably to append-only PostgreSQL (`gw_runtime` `INSERT`/`SELECT`-only) linked by a single per-scope cryptographic **SHA-256 hash chain** (`scope_heads` + `audit_chain_entries`, RFC 8785 canonical JSON) plus an optional post-commit **`AuditAnchorPort`** outbox (WORM object store anchoring pre-computed zero-PII versioned per-tenant HMAC digests).
- An **unsigned blueprint emitter** *(non-dry-run evaluations only)*:
  - `APPROVED` → outputs a per-leg **unsigned `ExecutionBlueprint`** pinned to `decision_id`, `policy_snapshot_hash`, and `valid_until_utc`. Before moving funds, the authorized executor **must** call **`POST /api/v1/decisions/{decision_id}/consume`** under the `scope_heads` lock and pass `decision_id` as the rail's idempotency/settlement reference (`P3-H1`, `P3-L7`) so execution is recorded atomically and velocity capacity never expires after 15 minutes (`N-C1`). Unexecuted blueprints may be explicitly released via **`POST /api/v1/decisions/{decision_id}/abandon`**.
  - `REFER` → outputs a per-leg typed **`ReferCategory`** (`POLICY_CONFIG_REVIEW` > `EVIDENCE_REQUIRED` > `DUAL_CONTROL_APPROVAL`). Only `DUAL_CONTROL_APPROVAL` emits an **unsigned `DualControlApprovalBlueprint`** specifying `required_approvals[]` (per-triggered-rule `{rule_id, allowed_roles, min_count}`), `approval_expires_at_utc` (`min(window_hours)` across triggered rules), `trigger_rule_ids`, and zero-PII `summary_memo ≤ 100 chars`. `POLICY_CONFIG_REVIEW` (including `UNVERIFIED_FEE_SCHEDULE`) and `EVIDENCE_REQUIRED` are **never overridable by human sign-off**.
  - `DECLINED` → blocks pre-execution with full deterministic kill-switch/rule trace (`blueprint = None`).

**How `REFER` Closes Safely (No Cap Bypass, No Payload Swap, No Forged Approvers):**  
Upstream workflows (`multi-agent-ecommerce-support` per `Portfolio D-01`) remain the **authoritative system of record** for human review workflows, approval queues, tickets, and business overrides. `decision_attestations` inside the gateway is strictly a **gateway-local cryptographic pre-execution receipt** binding an authenticated operator's approval to a specific `(decision_id, intent_hash, trigger_rule_ids)` so the gateway never relies on unauthenticated assertions. To close a `DUAL_CONTROL_APPROVAL` referral safely:
1. Each distinct human approver authenticates with **their own scoped per-operator API key** (`principal_type == "human_operator"`, `approver != requester`, verified `roles`) and calls **`POST /api/v1/decisions/{decision_id}/attestations`**, appending a verified, hash-chained row to `decision_attestations` + `audit_chain_entries` bound to `(decision_id, parent_intent_hash, trigger_rule_ids)` before `approval_expires_at_utc`.
2. The caller submits a **new evaluation** (`POST /api/v1/evaluate`) with a leg setting `parent_decision_id` + `parent_link_mode = "refer_closure"`.
3. Under the sorted `scope_heads` lock in Tx 2, deterministic code enforces **`child_leg.intent_hash == parent_decision.intent_hash`**, reads verified rows directly from `decision_attestations`, **re-runs every hard kill switch, precondition check, and critical evidence rule**, discharges *only* dual-control rules whose `rule_id ∈ parent.trigger_rule_ids`, and—**strictly when the child leg evaluates to `APPROVED`**—inserts single-use `decision_links (PRIMARY KEY (parent_decision_id))` and reserves velocity atomically (`P3-M5`).

**Explicit Trust Boundary — What the Gateway Verifies vs. Trusts From Calling Systems (`N-H1`, `P3-H3`, `P3-M4`, `P3-L7`):**
- **Cryptographically / Deterministically Verified by Gateway:** Caller API key identity, `principal_type`, operator roles, `approver != requester`, scope-to-source-account & `allowed_rails` binding, HMAC signature integrity, `tenant_id`, `evidence_type`, `allowed_evidence_types`, `subject_ref` binding, and freshness of registered `trusted_producers` `EvidenceEnvelope`s, live account/rail preconditions from `AccountPreconditionPort`, exact minor-unit arithmetic, and per-scope hash-chain continuity across all chained lifecycle events.
- **Taken on Trust From Registered Producers:** When a registered producer (e.g., `multi-agent-ecommerce-support` or `agentic-payments-lab`) signs an `EvidenceEnvelope` with its Secret Manager HMAC key, the gateway verifies authenticity, tenant/subject binding, type authorization, and freshness—trusting that the producer truthfully observed the underlying off-gateway business event before signing.
- **Executor Obligations (`P3-H1`, `P3-L7`):** Velocity and balance/refund headroom soundness depend on the authorized executor honoring three obligations: (1) call `/consume` immediately before moving money, (2) pass `decision_id` as the rail's idempotency/settlement reference so the rail can report `settled_decision_refs`, and (3) call `/abandon` **only** when guaranteed no rail execution occurred or will occur.
- **Chat Scanner Scope (`P3-M4`):** `DeterministicSignalScanner` and the high-risk conflict dismissal guard protect the `/chat` intake path against LLM extraction errors and prompt injection; they are **not** a control over an already-authenticated principal posting structured JSON directly to `POST /api/v1/evaluate` (which is governed by kill switches, preconditions, caps, and provenance-verified evidence rules).

**Conceptual Portfolio Fit (Reference Boundary Only — Offline Through Ticket M7 per `Portfolio D-03`):**
| Action / Signal Domain | Conceptual Portfolio Counterpart | Strict Trust Boundary |
| :--- | :--- | :--- |
| **High-Value Refunds & Credits** | `multi-agent-ecommerce-support` (`CORE`) | Support owns orders, tickets, authoritative human review queues/overrides & commits; signs `EvidenceEnvelope`s as a registered producer. Gateway evaluates policy, refund currency & cumulative headroom (`original_transaction_ref`), refund velocity, and local pre-execution attestation receipts. |
| **Spending-Grant Releases & Settlements** | `Agentic-Payments-Lab` (`CORE`) | Payments Lab owns spending grants, concurrent execution reservations, and simulator ledger; signs consent/delivery envelopes. Gateway reads `grant_ref` headroom from `AccountPreconditionPort` (checking single-leg & intra-batch legs against the snapshot) and **keeps zero parallel grant counter**—cross-request grant concurrency is authoritatively bounded by Payments Lab's reservation at execution (`Portfolio D-01`). |
| **Vendor Payouts & Disbursements** | Universal enterprise rails (Simulator / Stripe / ACH / Wire) | Pluggable `AccountPreconditionPort`; zero live execution keys inside gateway. |
| **Optional Deterministic Risk Signals** | `Agent-Transaction-Monitoring` (`INTEGRATE · optional`) | Read-only caller-supplied `risk_tags` that may **only tighten/escalate** (`APPROVED → REFER/DECLINED`); gateway remains 100% usable without it. |

**What the system IS NOT (Permanent Boundaries):**
- **Not a custodial vault, HSM, or payment executor:** Zero live payment execution credentials, treasury signing keys, or autonomous fund-moving API tokens exist inside the gateway, prompts, LLM tools, database, or frontend.
- **Not a ticketing system, approval-queue UI, order management system, spending-grant ledger, corporate ERP, or general ledger.**
- **Not an FX/pricing oracle or financial/legal advisor.**
- **Not a full Identity Provider (IdP):** Validates caller credentials and enforces `(tenant_id, principal_id, roles, allowed_scope_ids)`.

**Central Architectural Decision:**  
**Google ADK (LLM) operates strictly at the single conversational intake edge (`intent_extractor_agent`)**—proposing canonical fields from pre-scrubbed operator text. **Pure deterministic code makes 100% of `APPROVED` / `REFER` / `DECLINED` decisions**, assigns evidence provenance, verifies preconditions and attestations, renders 100% of audit summaries/Q&A from templates, and emits unsigned blueprints.

---

### 1.2 Asymmetric Error-Cost Hierarchy

| Rank | Failure Mode | Impact | Policy Posture |
| :---: | :--- | :--- | :--- |
| **1 (Worst)** | **False Approval** | Authorizing a refund, payout, or grant release violating sanctions/denylists, caps, account holds/KYC, or missing/under-provenanced critical evidence → irreversible financial loss or regulatory breach. | **Unacceptable.** Prevented by fail-closed gates (`H1`, `H2`). |
| **2** | **Duplicate Execution / Velocity Cap Bypass / Payload Swap on Closure** | Expired unconsumed reserves freeing spent caps, concurrent headroom races, forged approvers, or child legs swapping payloads on a parent `REFER` approval. | **Unacceptable.** Prevented by `/consume` lifecycle, `scope_heads` locks, `decision_links`, `decision_attestations`, and per-leg `intent_hash` (`H11`). |
| **3** | **System Failure Disguised as `DECLINED` or `APPROVED`** | A Postgres, precondition-adapter, or policy-loader outage returning a fake verdict misleads operators and hides outages. | **Unacceptable.** Must surface explicit `SYSTEM_ERROR` (`H3`). |
| **4** | **False Decline** | Blocks a legitimate refund/payout; delays operations, but funds stay safe and operators can remediate. | **Recoverable.** Minimize via clean rules & regression tests. |
| **5** | **Conservative `REFER`** | Routes action to policy review, missing-evidence collection, or human dual-control attestation. Costs reviewer time; preserves safety. | **Safe Default** whenever confidence or evidence is incomplete (`H2`). |
| **6 (Safest Failure)** | **Explicit `SYSTEM_ERROR` (HTTP `503`)** | Halts execution and visibly alerts operators & monitoring that a dependency is degraded. | **Honest & Required** on infrastructure failure (`H3`). |

**Resulting Golden Rule:**  
> When policy confidence or compliance evidence is incomplete → **`REFER`**.  
> When an infrastructure dependency fails or state cannot be verified → **explicit `SYSTEM_ERROR` (`503`)**, never `APPROVED` and never disguised as `DECLINED`.

---

### 1.3 Functional Scope & The Single-Contract Rule

#### The Single-Contract Rule
- **`POST /api/v1/evaluate` is the sole authoritative decision contract (100% structured JSON, zero LLM).** Every auth check, scope-to-source-account binding, idempotency check, precondition lookup, deterministic gate, provenance-verified evidence audit, Postgres hash-chain commit, and optional WORM anchor enqueue runs through `EvaluationService.evaluate()`.
- **`POST /api/v1/chat` (Google ADK) has zero parallel decision paths.** It enforces identical caller auth and scope permissions, manages a mutable draft `ActionIntent` in Postgres, and—only after deterministic quote verification, recorded operator conflict resolution, and explicit confirmation (`L3`)—invokes `EvaluationService.evaluate()` atomically inside Tx 2 (zero mutating LLM tools).

#### Primary User Journeys (v1 Core)
1. **Single Action Pre-Flight (JSON API or Conversational ADK):** Evaluates one `ActionIntent` leg against its explicit `account_scope_id` (verifying canonical `source_account_ref` matches `account_scopes` and `rail_type ∈ allowed_rails`). Returns verdict, ordered `gate_trace` (keyed by `rule_id`), missing evidence (`critical`/`optional` with `min_provenance`), precondition snapshot, `policy_bundle_version` + `policy_snapshot_hash`, per-leg unsigned blueprint, live verdict-specific `freshness_status`, and hash-chain receipt.
2. **Batch Payout / Refund Evaluation (Multi-Leg Run):** Evaluates `1..25` legs on `/evaluate` (`1..5` legs per `/chat` session) in exact input array order with **cumulative intra-batch & cross-request velocity, source-balance headroom, and refund headroom tracking** (plus intra-batch `grant_ref` snapshot checking). Returns per-leg verdicts/blueprints plus a **most-restrictive `batch_verdict` (`DECLINED > REFER > APPROVED`)** with explicit counts.
3. **Attested `REFER` Closure (`POST /decisions/{id}/attestations` → `POST /evaluate`):** Human approvers record authenticated, hash-chained attestations bound to `(decision_id, intent_hash, trigger_rule_ids)`; caller submits a `refer_closure` leg matching `parent.intent_hash` to re-run all hard gates, discharge *only* attested `rule_id`s, and—when `APPROVED`—record single-use `decision_links` and reserve velocity atomically.
4. **Execution Consumption & Explicit Abandonment (`POST /decisions/{id}/consume`, `POST /decisions/{id}/abandon`):** Authorized executor locks `scope_heads` and records a hash-chained `CONSUME` immediately prior to moving money (passing `decision_id` as rail reference; making the decision non-supersedeable and deducting headroom until rail settlement or grace expiry), or explicitly records a hash-chained `ABANDON` for an unexecuted blueprint to free capacity.
5. **Iterative Draft Amendment & Superseding (`parent_link_mode="amend_supersede"`):** Parent's requester (or principal holding `decision:abandon`) edits/removes draft fields; re-evaluating an unconsumed `APPROVED` parent excludes that parent's own reserve during evaluation and atomically records `decision_links (AMEND_SUPERSEDE)` + `velocity_ledger (RELEASE_SUPERSEDED)` under both parent and child `scope_heads` locks.
6. **Deterministic Read-Only Audit Q&A, Session Reset/Close, Audit Lookup & Stateless Dry-Run Replay:** 100% deterministic template Q&A (`0` LLM calls); explicit `reset` / `DELETE /chat/{id}`; `GET /decisions/{id}` with live freshness; stateless `dry_run=True` replay (`decision_id=None`, `blueprint=None`, lock-free velocity read, structured audit log, reporting `engine_version_match`).

#### Secondary / Operational Journeys (v1 Supporting)
- **Dual-Mode Operator Workbench (Streamlit):** Per-operator API key input (never one shared key), Conversational ADK + Raw JSON Simulation side-by-side, `st.text`/escaped widgets only, verified by CI `AppTest`.
- **Versioned Policy & Evidence Rule Ingestion (`cli/ingest_policy.py` as `gw_ingest`) & Admin Provisioning (`cli/admin_ops.py` as `gw_admin`):** Offline Pydantic-validated ingestion + tenant/scope/API-key/trusted-producer lifecycle management.
- **Automated Evals & Regression Harness:** Paired offline + live synthetic evals covering `H1–H12`.
- **Health, Readiness & Provenance Endpoints:** `/health/live`, `/health/ready`, `/version`, structured logs, and fail-open usage telemetry.

#### Out of Scope by Design (Permanent)
- Holding live payment execution keys, custodial wallets, or autonomously moving real funds inside the gateway.
- LLM-authored policy verdicts, LLM-generated audit prose (in v1), or self-modifying rules learned from outcomes.
- Owning customer tickets, approval-queue UIs, orders, spending-grant balances, corporate ERP, general ledger, or tax reporting.
- Market/FX pricing oracles or financial/legal advice.
- Full user directory / SSO identity provider.

#### Explicitly Deferred to v2 (Tracked Roadmap — Zero Orphaned v1 Scope)
- Optional semantic/embeddings lookup, optional LLM prose explainer, JWT/OIDC auth, per-tenant Cloud KMS crypto-shredding & KMS digest signing, multi-scope candidate discovery, Web GUI policy authoring, live payment-rail executors, and optional Web3/stablecoin rail adapters.

---

### 1.4 Hard Invariants (`H1–H12`)

| # | Must Never… | Enforcement Mechanism (By Design) |
| :-: | :--- | :--- |
| **H1** | **Approve an action violating a Hard Kill Switch, account/headroom precondition, or provenance-verified critical evidence rule.** | Ordered gate pipeline executing canonicalized denylist, paused scope or disallowed `(action_type, rail_type, currency)` triple, 4-condition account checks (`pause`, `freeze/hold`, source+dest `kyc/kyb`, `rail_eligibility`), cumulative balance & refund headroom (incl. `REFUND_CURRENCY_MISMATCH` & settlement-tracked `CONSUME` deductions), single-leg & intra-batch `grant_ref` snapshot headroom, `ROUND_CEILING` fee headroom (unverified fee schedule = `POLICY_CONFIG_REVIEW`, never overridable!), hard caps, and gateway-assigned `min_provenance` critical evidence checks before any `APPROVED` path is reachable. JSON-string exact `Decimal` / minor-unit math only—**zero floats**. |
| **H2** | **Approve because we couldn't check—or by optimistically defaulting unknown risk fields.** | Unconditional fail-closed policy completeness validation (verifying explicit rule coverage for every allowed `(action_type, rail_type, currency)`). **Tri-State Unknown Rule:** every risk/compliance field defaults to `None` (`UNKNOWN`). Absent conditional evidence blocks report **all** `critical` fields missing. Unmatched currencies/rails/risk tags/rules default to `REFER`. |
| **H3** | **Disguise a system failure as a policy decision** (fake `DECLINED`, false `APPROVED`, or partial batch commit on leg outage). | Strict typed exception boundary: Postgres, `AccountPreconditionPort` (including lag `> 30 s` on any batch leg), policy loader, or internal errors abort cleanly with `503 DEPENDENCY_UNAVAILABLE` (`SYSTEM_ERROR`)—zero fabricated verdicts, zero partial batch commits. |
| **H4** | **Evaluate or expose scopes/accounts the caller is not authorized to access—or allow scope-account spoofing.** | Auth middleware enforced on **every** route; verified `(tenant_id, principal_id, roles, allowed_scope_ids)` checked **before** replay; each leg's canonical `source_account_ref` must match `account_scopes.canonical_source_account_ref` and `rail_type ∈ scope.allowed_rails` (`403 SCOPE_ACCOUNT_MISMATCH`, `N-H5`, `P3-M1`). |
| **H5** | **Let the LLM decide a verdict, generate unverified audit prose, or access payment primitives.** | Google ADK runs solely as `intent_extractor_agent` (`L1` proposal only, `tools=[]`, `disallow_transfer_*=True`). `/evaluate` has **zero LLM and zero embeddings**; audit Q&A uses **100% deterministic templates**. |
| **H6** | **Let assistant/bot text, stale session data, or unrecorded conflict dismissals become verified facts.** | Extraction parses only pre-scrubbed user text via a throwaway ADK session; `FactVerifier` parses amounts directly from `source_quote`; `DeterministicSignalScanner` discrepancies require explicit recorded operator choices (logged & hashed in `decision_records`; dismissing high-risk sanctions hits triggers `REFER`). |
| **H7** | **Mix tenants, operators, batches, or chat sessions.** | Mandatory client-minted `UUIDv4` `session_id` bound to `(tenant_id, principal_id)`, verified on every read/write/delete (`404` on mismatch), optimistic `turn_number` locking; per-leg `leg_index` isolation. |
| **H8** | **Leak sensitive compliance data, PII, transcripts, or secrets** (in logs, errors, ADK spans, external anchors, frontend, or git). | Auth on all routes; `exc.errors(include_input=False)`; banned `print()` (`ruff T201`); pre-runner reversible nonce-placeholder scrubber + disabled ADK span & OTel log-event content capture + `google_adk >= INFO`; external WORM anchors store versioned HMAC digests only; synthetic fixtures only in git; zero hardcoded keys. |
| **H9** | **Let optional telemetry block an evaluation—or fail silently.** | **Four explicit tiers:** *(a) `llm_usage_events`* = fail-open with visible `WARN` counter; *(b) `session_spend_ledger`* = independent commit enforcing spend caps even on failed turns; *(c) Primary Postgres audit & hash chain* = fail-closed (`H3`); *(d) Optional WORM `AuditAnchorPort`* = pre-leased `3 s` sync submit falling back to durable `audit_anchor_outbox` (`PENDING_RETRY`, `DEGRADED`). |
| **H10** | **Ship a change that breaks safety invariants.** | Protected `main` enforcing mandatory GitHub Actions gates `G1–G10` (blank-DB migrations via `gw_migrator`, tests under `gw_runtime`, guard mutations, contracts, privacy & secret scans)—blocking merge/deploy on any failure. |
| **H11** | **Double-count, double-execute, swap closure payloads, or bypass velocity/headroom caps.** | `(tenant_id, principal_id, idempotency_key)` + `claim_token` fencing; `account_scopes` (`UNIQUE (tenant_id, canonical_source_account_ref)`) serialized via sorted `scope_heads` lock; append-only `velocity_ledger` (`RESERVE` / `CONSUME` / `ABANDON` / `RELEASE_SUPERSEDED` — expiry NEVER frees velocity capacity; unconsumed reserves deduct headroom until `valid_until_utc + 60 s`; `CONSUME` deducts headroom until rail `settled_decision_refs` or `rail_settlement_grace_hours[row.rail_type]`, min `1 h`); `rule_id`-bound attestations; single-use `decision_links` (on `APPROVED` closure); per-leg `intent_hash` match; `(session_id, proposal_id)` confirm key. |
| **H12** | **Enable live payment rails by accident or lose historical decision reproducibility.** | Hard startup & rail-adapter allow-list guard (`RAIL_ADAPTER_MODE ∈ {"mock", "simulator", "sandbox"}`). Every non-dry-run `DecisionRecord` persists the full **Reproducibility Record** hashed with RFC 8785 (minor-unit integers as strings). |

---

### 1.5 Non-Functional Requirements (NFRs)

> **Note:** Numeric latency, availability, and cost targets below are **Proposed Design Budgets** until measured by our benchmark harness.

#### Latency Budgets & Timeout Discipline *(Proposed — Unified Across All Layers)*
| Path / Operation | p50 Target | p95 Target | Hard Cutoff | Engineering Constraint |
| :--- | :---: | :---: | :---: | :--- |
| **`POST /api/v1/evaluate`** *(simulator/mock rail, anchor off)* | ≤ 150 ms | ≤ 450 ms | **5 s** | Single pinned bundle snapshot + short Tx 2 (`< 20 ms`); zero LLM/embeddings. |
| **`POST /api/v1/evaluate`** *(live sandbox rail + optional sync anchor)* | ≤ 500 ms | ≤ 1.8 s | **8 s** | `AccountPreconditionPort` `≤ 2.0 s` (retry cap `≤ 3.0 s`); optional sync `AuditAnchorPort` `≤ 3.0 s`; Postgres `statement_timeout ≤ 3.0 s`. |
| **`POST /api/v1/decisions/{id}/consume` \| `/abandon` \| `/attestations`** | ≤ 80 ms | ≤ 250 ms | **5 s** | Single short `READ COMMITTED` transaction under `scope_heads` lock (`lock_timeout = 2 s`). |
| **`POST /api/v1/chat`** *(ADK intake turn)* | ≤ 2.0 s | ≤ 4.5 s | **20 s** | Explicit Gemini/ADK extractor timeout `≤ 15 s` (`max_retries = 0`); deterministic templates `< 20 ms`. |
| **`POST /api/v1/chat`** *(turn triggering `action="confirm"`)* | ≤ 1.0 s | ≤ 3.0 s | **25 s** | Zero LLM call on `confirm`; runs `EvaluationService` + atomic session commit in Tx 2. |
| **`GET /health/live` & `/health/ready`** | ≤ 10 ms / ≤ 100 ms | **≤ 50 ms** / ≤ 300 ms | **1 s** | Fully async I/O; sync/CPU offloaded via `asyncio.to_thread()` so `/health/live` stays `p95 ≤ 50 ms` under load. |

#### Consistency Guarantees (Strong vs. Eventual)
| State / Component | Consistency Model | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Policy Bundles & Evidence Rules** | **Strong (Immutable Snapshot)** | Immutable bundles; activation flips `tenants.active_policy_bundle_id` atomically. Tx 1 reads pinned bundle; Tx 2 performs an unlocked `READ COMMITTED` re-check of `active_policy_bundle_id` **after acquiring sorted `scope_heads` locks** (`409 POLICY_BUNDLE_CHANGED` if switched mid-flight; live freshness on `/consume` & `GET` closes any sub-millisecond boundary, `N-L6`, `P3-L11`). |
| **Auth, Scope Binding & Attestations** | **Strong** | Verified via `auth.lookup_api_key(key_id)` + scope-account/`allowed_rails` check **before** replay; `decision_attestations` & `decision_links` checked under `scope_heads` lock. **Errors are never cached.** |
| **Idempotency, Velocity Ledger, Headroom & Hash Chain** | **Strong (ACID)** | `UNIQUE (tenant_id, principal_id, idempotency_key)` + `claim_token` fencing + `account_scopes` (`UNIQUE (tenant_id, canonical_source_account_ref)`) serialized by sorted `SELECT ... FOR UPDATE` on `scope_heads` in `READ COMMITTED` Tx 2 (`lock_timeout = 2 s`, `idle_in_transaction_session_timeout = 5 s`) + `audit_chain_entries` (`UNIQUE (tenant_id, account_scope_id, chain_seq)`). |
| **ADK Chat Sessions** | **Strong per `session_id`** | Persisted in Postgres with optimistic `WHERE turn_number = expected_turn` (and inside Tx 2 on `action="confirm"`). |
| **External Account / Rail Preconditions** | **Eventual (`≤ 30 s` freshness bound)** | Logs `precondition_snapshot_ts_utc` + `fetched_at_utc`; rejects snapshots `> 30 s` stale (`503`, `H3`). Under `scope_heads` lock, balance & refund headroom deduct unconsumed `RESERVE`s while `as_of_utc <= row.valid_until_utc + 60 s` (`P4-2`, preventing boundary races with `/consume`) **plus** `CONSUME`d rows while `as_of_utc <= row.recorded_at_utc + bundle.rail_settlement_grace_hours[row.rail_type]` (`≥ 1 h`, using the consumed row's own `rail_type`) AND (`not supports_settled_refs` OR `row.decision_id not in settled_decision_refs`) (`P4-1`). |
| **Optional External Audit Anchor (`audit_anchor_outbox`)** | **Sync best-effort → Eventual (Durable Outbox)** | When enabled, Tx 2 writes finished zero-PII `anchor_payload_json` into pre-leased `SUBMITTING` row keyed on `audit_chain_entries.chain_entry_id`; sync `≤ 3 s` updates to `ANCHORED` (`OK`), else `PENDING_RETRY` (`DEGRADED`). When disabled, no outbox row is written (`anchor_status = "DISABLED"`). |

#### Availability, Failure Isolation & Monitoring *(Proposed)*
- **Availability Target:** 99.5% on Cloud Run (stateless compute, `--no-cpu-throttling` or `idle_in_transaction_session_timeout = 5 s`).
- **LLM Outage Isolation:** `/evaluate`, `/consume`, `/abandon`, `/attestations`, `/decisions/*`, deterministic templates, and Workbench JSON Simulation have **zero LLM on the critical path**—a Gemini outage degrades **only** `/chat` intake turns (`503`).
- **Cloud Run Health Probes:** `livenessProbe` → `/health/live` (zero-I/O); `startupProbe` & deploy gate → `/health/ready` (`health.check_readiness()`).
- **Synthetic Golden Canary (Every 5 Minutes):** Runs 3 real non-dry-run synthetic intents (`APPROVED` + `/abandon`, `REFER`, `DECLINED`) against an isolated `canary_scope` (exercising real Tx 2 writes, `scope_heads` locks, hash chain, and `/abandon` cleanup; detection `≤ 5 min`, recovery `≤ 1 hr`).

#### Cost Constraints & Attribution *(Proposed)*
- **Linear Token Growth:** ADK extracts incremental deltas from **only the latest pre-scrubbed user message + compact draft JSON** (`include_contents='none'`).
- **Budgets & Fail-Closed Spend Accounting:** `/evaluate` & templates = **\$0.00**. `/chat` target p95 `≤ $0.05/session`, hard-capped via independently committed `session_spend_ledger` (`≤ $0.25/session` & `≤ $25/day/tenant` → `403 BUDGET_LIMIT_EXCEEDED`, counting failed turns too!).
- **Model Change Guardrail:** Never swap or downgrade the pinned Gemini extractor model without passing Tier 3 `K=5` extraction + `H1–H12` safety suites (`H10`).

---

### 1.6 Why an LLM? (Tool Selection, Boundaries & Trade-Offs)

**Short answer:** The authorization decision does **not** need an LLM and never uses one (`H5`). Unstructured human operator intake does. Enterprise AI action authorization is a **deterministic policy-engine problem sitting behind a language intake problem**.

#### Sub-Problem Allocation (v1)
| Sub-Problem | Right Tool | Needs an LLM? |
| :--- | :--- | :--- |
| Core action parameters, `EvidenceEnvelope`s, attestations, `/consume`, `/abandon` | Canonical Pydantic v2 JSON | **No.** Programmatic callers (`Support`, `Payments Lab`, ERPs) hit `POST /api/v1/evaluate` directly—zero LLM latency, cost, or outage risk. |
| Messy natural-language operator intake on `/chat` *(negation, corrections, context)* | **Google ADK (`intent_extractor_agent`)** | **Yes.** Pure regex breaks on negation and context (*"no longer affiliated with restricted entity"* vs. *"pending compliance review"*). |
| Mapping risk phrasing to canonical policy tags | Deterministic canonical alias dictionary → unmapped = **`REFER (POLICY_CONFIG_REVIEW)`** | **No (v1).** Eliminates probabilistic drift from the decision path (`H5`). |
| Live account/ledger preconditions & headroom | Deterministic `AccountPreconditionPort` + `velocity_ledger` | **Never.** |
| Policy verdict, provenance audit & `REFER` closure | Deterministic Policy Engine + Evidence Auditor | **Never (`H5`).** |
| Clarifying checklists, conflict prompts, confirmation cards & audit Q&A | **100% Deterministic Templates** | **No (v1).** Eliminates prose hallucinations and Markdown exfiltration (`0` LLM calls). |

#### Accepted LLM Trade-Offs & Mitigations
1. **Extraction recall on `/chat`:** Mitigated by structured-first `/evaluate`, independent `AccountPreconditionPort`, `DeterministicSignalScanner` with recorded operator conflict resolution (dismissing high-risk sanctions hits escalates to `REFER`), Tri-State `None` defaults (`H2`), and Tier 3 `K=5` extraction evals.
2. **Latency & spend on `/chat`:** Mitigated via incremental delta extraction, 100% deterministic templates, independent `session_spend_ledger` caps, and LLM-free `/evaluate`.
3. **LLM provider outage:** Isolated strictly to `/chat` intake turns.
4. **Data boundary:** Mitigated by best-effort pre-runner reversible nonce scrubber, throwaway ADK session, disabled span & OTel log-event capture, `google_adk >= INFO`, and org-owned GCP Vertex AI zero-data-retention terms (`H8`).

---

## Layer 2: High-Level Architecture & the Deterministic / Probabilistic Boundary

### 2.1 The Deterministic / Probabilistic Boundary

#### 2.1.1 Core Boundary Rule
> **Google ADK (LLM) may only *propose candidate field patches* during `/chat` intake (`L1`).**  
> **Deterministic code *scrubs input, verifies facts & quotes, computes amounts/dates, assigns evidence provenance, enforces permissions & scope binding, runs every policy gate, owns 100% of verdicts, renders 100% of audit templates, and emits all unsigned blueprints*.**

#### 2.1.2 Authority Split Matrix
| Responsibility | Owner | Boundary & Enforcement |
| :--- | :---: | :--- |
| Proposing candidate intent deltas, risk tags & `RelativeDateExpr` from `/chat` text | **LLM (Google ADK — `intent_extractor_agent`)** | Emits typed `IntentPatchProposalSchema` (`L1`) with verbatim `source_quote` spans from pre-scrubbed text—zero tools, zero writes. |
| Canonical structured fields on `POST /api/v1/evaluate` | **Deterministic Code** | **100% structured JSON, zero LLM, zero `free_text_notes` extraction.** |
| **Pre-Runner Nonce Scrubbing, Quote-Value Parsing, Relative-Date Math & Conflict Reconciliation** | **Deterministic Code** | Session-nonced placeholders (`⟪ACCT_<nonce>_1⟫`) applied before ADK runner; `FactVerifier` parses amounts directly from `source_quote`, computes ISO dates from `RelativeDateExpr` + `as_of_utc`, and records `DeterministicSignalScanner` conflicts for explicit operator resolution. |
| **Workflow Control, Attestations, Consumption & Templates** | **Deterministic Code** | Batch legs are explicit arrays; all checklists, conflict cards, confirmation cards, and audit Q&A render from pure templates. |
| **Auth, Scope-Account Binding, Kill Switches, Preconditions, Caps, Velocity, Provenance Audit, Hash Chain, Blueprints** | **Deterministic Code** | `domain/` imports only Python stdlib + `pydantic`—enforced by CI AST + runtime import-block tests (`H5`, `H10`). |

#### 2.1.3 Closing the "Proposed Facts → Verified Facts" Gap
1. **Unforgeable Nonce Scrubbing + Exact-Text Grounding (`M-1`, `N-M5`):**
   - Before scrubbing, raw user text is neutralized against any marker-like literal strings (`⟪...⟫`) and angle brackets `<` / `>` are escaped as `\u003c` / `\u003e` inside the JSON-encoded `<untrusted_input>` payload (closing delimiter-breakout injection).
   - `PreLlmScrubber` applies **session-nonced reversible placeholders** (`⟪ACCT_<8hex>_1⟫`, `⟪EMAIL_<8hex>_1⟫`, `⟪PII_<8hex>_1⟫`) backed by a **session-stable placeholder map** inside `chat_sessions.draft_state` (scrubbed to `NULL` on expiry/close).
   - Both `FactVerifier` and `DeterministicSignalScanner` operate on the **exact scrubbed text the model saw**, verifying `source_quote` (`H6`) before resolving placeholders server-side into canonical rail account refs.
2. **Deterministic Quote-Value & Relative-Date Parsing (`M-2`):**
   - Deterministic code parses the numeric quantity and currency/unit directly from `source_quote` and requires exact equality with the LLM's proposed amount.
   - Ambiguous thousands/decimal separators (`"1.500"`) and bare `"$"` (unless tenant configures `default_dollar_currency`) are rejected with clarification (`AMBIGUOUS_AMOUNT_OR_CURRENCY`).
   - Canonical amounts store explicit `(amount_decimal, currency, unit_kind: "major" | "minor")` validated against the bundle's pinned ISO-4217 currency precision table (`0..4` decimals; rail mismatch → `REFER (POLICY_CONFIG_REVIEW)`).
   - For relative dates, the model emits `RelativeDateExpr(value, unit, direction)` and **deterministic code computes the exact ISO date from `as_of_utc`**.
3. **Explicit Conflict Resolution & Durable Recording (`M-3`, `N-M1`):**
   - When `DeterministicSignalScanner` disagrees with `intent_extractor_agent` (including negations like *"no longer affiliated with restricted entity"*), `ChatService` appends an `ExtractionConflict(conflict_id, field, severity, scanner_signal, llm_value)` to the draft.
   - Each conflict is resolved **only** by an explicit operator `action="resolve_conflicts"` choice (`confirm_llm_value` | `adopt_scanner_value` | `override_value`), persisted into `conflict_resolutions[]` on `decision_records` and included in `record_hash`.
   - **High-Risk Dismissal Guard (`P3-M4`):** On a `high_risk` (sanctions/restricted-entity) scanner hit, **any resolution other than `adopt_scanner_value`** (both `confirm_llm_value` and `override_value`) automatically triggers **`REFER (DUAL_CONTROL_APPROVAL, rule_id="builtin:high_risk_conflict_dismissal")`** so a single `/chat` operator cannot unilaterally dismiss a sanctions signal into `APPROVED`.

#### 2.1.4 Strict Two-Channel Output Contract (100% Deterministic in v1)
- **Channel 1 — `authoritative_result` (`DecisionResponseDTO | None`):** 100% deterministic JSON whose immutable per-leg core (`HashedLegDecision`) is hashed with RFC 8785 (`record_hash`); the outer `LegDecisionDTO` wrapper carries live-computed verdict-specific **`freshness_status`, `actionable`, and `closable`** outside `HashedLegDecision` (`P3-L11`).
- **Channel 2 — `assistant_message` (`str | None`):** 100% deterministic templates rendered via `domain/templates.py` (`0` LLM prose) and displayed in Streamlit via **`st.text` / escaped widgets** (zero raw Markdown, zero `unsafe_allow_html=True`).
- **Honest Empty-Set Formatting:** `0` authorized scopes → `403`; `0` leg outcomes after auth → `503` (`H3`), never `DECLINED`.

---

### 2.2 Component Topology & Enforced Layer Boundaries

#### 2.2.1 Runtime Topology
A **stateless, async FastAPI hexagonal modular monolith** deployed on Google Cloud Run alongside a separate thin **Streamlit Dual-Mode Workbench** container, backed by one **PostgreSQL 17** database (local Docker → Cloud SQL, 9 Cloud-SQL-native least-privilege roles without `BYPASSRLS`), isolated `AccountPreconditionPort` (`Simulator` / `Sandbox` / `Mock`), optional `AuditAnchorPort` (WORM), and single `LlmGateway` (`intent_extractor_agent` only).

#### 2.2.2 Component & Dependency Diagram
```mermaid
flowchart TD
    subgraph Clients["UI & Operational Clients (Zero Direct DB Access)"]
        WB["Streamlit Dual-Mode Workbench (Per-Operator Key, st.text)"]
        API_CALLER["Programmatic Callers (Support / Payments Lab / ERP / Canary)"]
        CLI["Operational CLIs (ingest_policy, admin_ops, worker_jobs, evals)"]
    end

    subgraph Backend["FastAPI Hexagonal Modular Monolith (Stateless Cloud Run)"]
        API["API Layer (api/): Thin Routers, Auth, CORS, Rate/Size Limits, Error Mapper"]
        CHAT_SVC["ChatService: Pre-Runner Nonce Scrubber, Draft/Conflict/Confirm State Machine, Deterministic Templates"]
        AGENT["ADK Agent Layer (agent/): Single intent_extractor_agent (L1 Proposal Only, Throwaway InMemorySessionService)"]
        EVAL_SVC["Single EvaluationService: Auth+Scope Binding, Idempotency, Preconditions, Tx 2 (scope_heads, velocity_ledger, audit_chain_entries), /consume, /abandon, /attestations"]
        DOMAIN["Pure Domain Core (domain/): Policy Engine, Evidence Auditor, Fact Verifier, Signal Scanner, Blueprint Builder, Templates, RFC 8785 Hasher (ZERO I/O, ZERO DB, ZERO LLM)"]
        PORTS["Ports (domain/ports.py): 12 Typed Python Protocols"]
        ADAPTERS["Adapters (adapters/): Postgres Async + Alembic, AccountPreconditionClient, AuditAnchorClient, SecretProvider, Single LlmGateway, Clock"]
    end

    subgraph External["External Infrastructure"]
        PG[("PostgreSQL 17 (Alembic + bootstrap_roles.sql, 9 Roles, Forced RLS, Per-Scope Hash Chain)")]
        LEDGER["Account Precondition Rail (Simulator / Sandbox / Mock)"]
        WORM["Optional WORM Audit Anchor (GCS Object Lock / Mock)"]
        GEMINI["Google Gemini API / Vertex AI (Extractor Only)"]
    end

    WB -->|"HTTPS + Per-Operator API Key"| API
    API_CALLER -->|"HTTPS + Scoped API Key"| API
    API -->|"POST/GET/DELETE /api/v1/chat"| CHAT_SVC
    API -->|"POST /api/v1/evaluate & /decisions/* (/consume, /abandon, /attestations, /replay)"| EVAL_SVC
    CHAT_SVC --> AGENT
    CHAT_SVC -->|"Atomic Inside Tx 2 After Operator Confirm"| EVAL_SVC
    CHAT_SVC --> DOMAIN
    CHAT_SVC --> PORTS
    AGENT -->|"L1 Extract Only"| PORTS
    EVAL_SVC --> DOMAIN
    EVAL_SVC --> PORTS
    CLI --> ADAPTERS
    CLI --> DOMAIN
    ADAPTERS -.->|"Implements"| PORTS
    ADAPTERS --> PG
    ADAPTERS --> LEDGER
    ADAPTERS --> WORM
    ADAPTERS --> GEMINI
```

#### 2.2.3 Subsystems by Layer
| Layer | Package / Location | Responsibility |
| :--- | :--- | :--- |
| **UI / Clients** | `workbench/` *(separate container)* | Dual-mode Streamlit app (**Conversational ADK** + **Raw JSON Simulation / Replay**). Pure HTTP client passing **per-operator API keys** per session (`st.text`/escaped widgets only, `H8`). |
| **CLI / Ops** | `src/policy_gateway/cli/`, `evals/` | `ingest_policy` (`gw_ingest`), `admin_ops` (`gw_admin`: tenants, scopes, `scope_heads`, `api_keys`, `trusted_producers`), `worker_jobs` (`gw_outbox_worker`: anchor drain + TTL purge), `run_canary`, and paired evals. |
| **API (Transport)** | `src/policy_gateway/api/` | Thin FastAPI routers (`/api/v1/evaluate`, `/api/v1/decisions/{id}`, `/api/v1/decisions/{id}/consume`, `/api/v1/decisions/{id}/abandon`, `/api/v1/decisions/{id}/attestations`, `/api/v1/decisions/{id}/replay`, `/api/v1/chat`, `/api/v1/chat/{session_id}`, `/health/live`, `/health/ready`, `/version`), auth middleware (`H4`), ASGI `256 KB` cap, rate limiter, CORS allowlist, single error mapper. |
| **Services (Orchestration)** | `src/policy_gateway/services/` | **Single `EvaluationService`** coordinating auth, scope-to-source-account & `allowed_rails` binding, `EvidenceEnvelope` HMAC verification & anchor-key pre-resolution in Phase 2 via `SecretProviderPort` (`0` DB connections held), idempotency claim/replay with live freshness, pinned bundle snapshot, preconditions, Tx 2 (`scope_heads` lock + `velocity_ledger` + `decision_links` + `decision_attestations` + `audit_chain_entries` + `decision_records`), `/consume`, `/abandon`, `/attestations`, and optional sync WORM anchor. **`ChatService`** runs pre-runner nonce scrubbing, invokes `intent_extractor_agent`, reconciles scanner conflicts, renders deterministic templates, and passes session commit into Tx 2 on `action="confirm"`. |
| **Agent (Probabilistic Edge)** | `src/policy_gateway/agent/` | Single Google ADK `LlmAgent` (`intent_extractor_agent`) using `static_instruction`/callable, throwaway `InMemorySessionService`, explicit `tools=[]`, `disallow_transfer_*=True`, `output_schema=IntentPatchProposalSchema`, and `before_model_callback` final-request prompt hash guard (`H5`). |
| **Domain (Pure Core)** | `src/policy_gateway/domain/` | **100% pure Python + Pydantic v2** (`models.py`, `policy_engine.py`, `evidence_auditor.py`, `fact_verifier.py`, `signal_scanner.py`, `blueprint_builder.py`, `templates.py`, `canonical_json.py`). Zero I/O, DB, network, env, or wall-clock calls. |
| **Ports & Adapters** | `src/policy_gateway/domain/ports.py`, `src/policy_gateway/adapters/` | **12 Typed Ports**: Postgres async repos, `AccountPreconditionClient` (`2 s` timeout, `≤ 30 s` lag guard, `RAIL_ADAPTER_MODE` allow-list), `AuditAnchorClient` (`3 s` sync timeout, finished zero-PII HMAC payload), `SecretProvider` (startup/TTL-cached Secret Manager `producer-hmac-*` & `anchor-hmac-*`, never called inside DB txns), single `LlmGateway` (`15 s`, `max_retries=0`, pinned ADK/model), and `Clock` adapters. |
| **Database** | `deploy/db/bootstrap_roles.sql` + `alembic/` + PostgreSQL 17 | Role bootstrap runs once as DB admin; **100% of schema, policies, functions & grants owned by Alembic** (`gw_migrator` via `SET LOCAL ROLE`, 9 Cloud-SQL-native roles without `BYPASSRLS`, Appendix A.6). |

#### 2.2.4 Enforced Structural Rules
1. **One Orchestrator (`EvaluationService`) — Never Two:** `/chat` confirm and `/evaluate` execute the identical pipeline (`H4`).
2. **Pure Domain Core:** `domain/` imports only Python stdlib + `pydantic`—enforced by CI AST + runtime import-block tests (`H3`, `H5`, `H10`).
3. **Single `LlmGateway` & Single Rail Adapter Package:** Zero scattered SDK clients (`H12`).
4. **Reproducible Database:** CI boots blank Postgres 17, runs `bootstrap_roles.sql`, runs `alembic upgrade head` as `gw_migrator`, provisions fixtures via `gw_admin`/`gw_ingest`, and runs all tests as `gw_runtime`.
5. **Zero Runtime Container File Uploads & Zero Dead-Code Drift:** Strict `ruff` (`T201` banning `print()`), `mypy --strict`, Pydantic `extra="forbid"`.

---

### 2.3 Mutation Authority & State-Transition Boundaries

#### 2.3.1 Governing Design Rule
> **The LLM never mutates persistent or decision-influencing state directly (`L4` is prohibited system-wide).**  
> Every LLM proposal passes deterministic code validation (`L2`), and anything decisive or durable (resolving extraction conflicts, confirming an intent draft, evaluating, attesting a `REFER`, consuming/abandoning a blueprint, or publishing policy bundles) requires **explicit authenticated human/executor action (`L3`)**.

#### 2.3.2 The Mutation Authority Ladder (`L0–L4`)
- **`L0` — No Access** · **`L1` — Proposal Only** · **`L2` — Code-Validated Commit** · **`L3` — Human-Confirmed Commit** · **`L4` — Direct LLM Write (Banned)**.

#### 2.3.3 State-by-State Mutation Authority Matrix
| State / Store | LLM Level | Who Commits? | Mandatory Guardrails |
| :--- | :---: | :--- | :--- |
| **Policy Bundles, Kill Switches, Currency Table & Allowlists** (`policy_bundles` + child tables) | **`L0`** | Git PR + `cli/ingest_policy.py` (`gw_ingest`, `L3`) | Append-only versioned, `--dry-run` impact diff, completeness check (`H2`), `pg_advisory_xact_lock`, atomic active-pointer swap. |
| **Tenants, Scopes, `scope_heads`, `api_keys`, `trusted_producers`** | **`L0`** | `cli/admin_ops.py` (`gw_admin`, `L3`) | Isolated admin role; zero runtime key/producer mutation. |
| **Chat Draft `ActionIntent` & `ExtractionConflict`s** (`chat_sessions.draft_state`) | **`L1` → `L2`** | `ChatService` after `FactVerifier` + `DeterministicSignalScanner` | Pre-runner nonce scrubbing; quote-value & relative-date validation; scanner conflicts require explicit operator `resolve_conflicts`. |
| **Evaluations, Hash Chain, Velocity Ledger, Links & Attestations** | **`L0`** | `EvaluationService` (`gw_runtime`, ACID Tx 2) | Append-only `audit_chain_entries` (`DECISION`/`CONSUME`/`ABANDON`/`ATTESTATION`), `decision_records`, `velocity_ledger`, `decision_links`, `decision_attestations`; `scope_heads` sorted lock; per-leg `intent_hash` closure match (`H11`, `H12`). |
| **Optional WORM Audit Anchor** (`audit_anchor_outbox`) | **`L0`** | `EvaluationService` + `AuditAnchorClient` | Anchors versioned per-tenant HMAC-SHA256 digest of `record_hash` only—zero PII. |
| **Session Spend & Usage Telemetry** (`session_spend_ledger`, `llm_usage_events`) | **`L0` / `L2`** | `LlmGateway` | Independent spend commit after every LLM call; fail-open analytics metadata (`NOT NULL request_id`, zero content `H8`, `H9`). |

#### 2.3.4 Deterministic Session State Machine *(Full Transition Table in Appendix A.5)*
```mermaid
stateDiagram-v2
    [*] --> COLLECTING: Turn 1 (mandatory client-minted session_id UUID)
    COLLECTING --> AWAITING_CONFIRMATION: Validated patch complete and 0 unresolved conflicts (L1 to L2)
    COLLECTING --> COLLECTING: Missing fields, ungrounded quote, or conflict recorded
    AWAITING_CONFIRMATION --> COLLECTING: action=amend OR 410 PROPOSAL_EXPIRED
    AWAITING_CONFIRMATION --> EXPLAINING: action=confirm atomic Tx 2 commit (L3; 503 keeps AWAITING_CONFIRMATION)
    EXPLAINING --> COLLECTING: action=amend (parent_link_mode=amend_supersede)
    EXPLAINING --> EXPLAINING: action=message (deterministic template Q&A only)
    COLLECTING --> RESET: action=reset
    AWAITING_CONFIRMATION --> RESET: action=reset
    EXPLAINING --> RESET: action=reset
    RESET --> COLLECTING: New intake message within TTL
    COLLECTING --> CLOSED: DELETE /chat/{id}
    AWAITING_CONFIRMATION --> CLOSED: DELETE /chat/{id}
    EXPLAINING --> CLOSED: DELETE /chat/{id}
    RESET --> CLOSED: DELETE /chat/{id}
    COLLECTING --> EXPIRED: TTL sweep (2h idle / 24h max)
    AWAITING_CONFIRMATION --> EXPIRED: TTL sweep (2h idle / 24h max)
    EXPLAINING --> EXPIRED: TTL sweep (2h idle / 24h max)
    RESET --> EXPIRED: TTL sweep (2h idle / 24h max)
    CLOSED --> [*]
    EXPIRED --> [*]
```
*(Note: `EVALUATING` is never persisted; `action="confirm"` commits `AWAITING_CONFIRMATION → EXPLAINING` atomically inside Tx 2.)*

---

### 2.4 Separation of Concerns & Enforced Decoupling

#### 2.4.1 Four Hard Decoupling Rules
1. **Domain ↔ HTTP Transport:** `domain/` never imports `fastapi`/`starlette`; `api/routes/` are thin adapters.
2. **Domain ↔ LLM Schemas (3-Schema Separation):** `api/schemas.py` (HTTP DTOs, string-only JSON amounts) vs. `agent/schemas.py` (`IntentPatchProposalSchema`, `source_quote`, `RelativeDateExpr`) vs. `domain/models.py` (verified domain models with exact `Decimal`/minor units, canonical `AccountRef`, Tri-State `None`).
3. **Domain ↔ Infrastructure SDKs:** `domain/` imports **only stdlib + `pydantic`**; all snapshots, permissions, clocks, and config passed as immutable arguments.
4. **Domain ↔ Process Environment:** Zero `os.getenv` in `domain/`; startup `AppSettings` produces an immutable `EngineConfig` hashed into `engine_config_hash`.

#### 2.4.2 Fail-Fast Startup Boot Guard (`validate_startup_invariants`)
Aborts boot (`SystemExit`) before serving traffic on:
- `RAIL_ADAPTER_MODE not in {"mock", "simulator", "sandbox"}` (`H12`, also checked inside `AccountPreconditionPort`).
- `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS != "false"` OR `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT != "false"` when chat is enabled (`H8`, `N-L3`).
- `google_adk` logger configured below `INFO` (`N-L3`).
- Missing API auth config or wildcard `CORS_ALLOW_ORIGINS=["*"]` with auth enabled (`H8`).
- Chat enabled without pinned Gemini model ID, pinned `google-adk` check, or explicit positive timeouts.

#### 2.4.3 Mandatory CI Isolation Tests (`H10`)
1. **Static AST Boundary Lint (`tests/architecture/test_import_boundaries.py`):** Bans forbidden SDK/env/clock imports inside `domain/` and backend imports inside `workbench/`.
2. **Runtime Blocked-Imports Isolation Test (`tests/architecture/test_domain_runtime_isolation.py`):** Blocks `fastapi`, `sqlalchemy`, `asyncpg`, `httpx`, `google`, and payment SDKs via `sys.meta_path` and runs the full pure domain funnel offline.

---

### 2.5 State Ownership, Lifecycles & Reproducibility

#### 2.5.1 Governing Rule
> **Conversation state is disposable, upstream business objects (tickets, approval queues, orders, spending grants) belong to the calling system, live account balances/holds belong to the external rail, and policy knowledge + immutable decision/attestation/velocity records belong to the Gateway.**

#### 2.5.2 Five Strictly Separated State Lifecycles
| State Class | System of Record | Durability & Scaling | Keying & Expiration | Rules & Guarantees |
| :--- | :--- | :--- | :--- | :--- |
| **1. Ephemeral Chat & Draft State** (`chat_sessions`, `chat_turn_receipts`) | Gateway Postgres *(disposable)* | Durable across restarts & `N` replicas | Mandatory client-minted `UUIDv4` bound to `(tenant_id, principal_id)`; **`2 h` idle / `24 h` max** | Stores `phase`, unconfirmed draft, session-stable nonce placeholder map, unresolved conflicts, `ConfirmationProposal`, FK `latest_decision_id`. Expired/closed → `410`; unknown/mismatched → `404`. |
| **2. Caller Business State** *(tickets, queues, orders, spending grants)* | Upstream Caller (`Support`, `Payments Lab`, ERP) | External to gateway | `external_request_ref` + `request_version` + `Idempotency-Key` | `POST /evaluate` is 100% stateless. Gateway never maintains duplicate spending-grant balances (`Portfolio D-01`). |
| **3. Policy & Compliance Knowledge** (`policy_bundles` + child tables) | Gateway Postgres *(immutable versions)* | Permanent, append-only | `(tenant_id, bundle_version)` & `(tenant_id, policy_snapshot_hash)` | All rules, kill switches, currency precisions, allowlists, aliases, and evidence rules/overrides live in the versioned bundle. |
| **4. Account / Rail Preconditions** | Payment Rail / Simulator Ledger | Authoritative externally | Canonical `AccountRef` + `snapshot_ts_utc` | Snapshotted with `≤ 30 s` freshness guard; local in-flight reserves deducted under `scope_heads` lock. |
| **5. Requests, Decisions, Chain, Attestations, Links & Velocity** (`evaluation_requests`, `audit_chain_entries`, `decision_records`, `scope_heads`, `decision_attestations`, `decision_links`, `velocity_ledger`, `audit_anchor_outbox`) | Gateway Postgres *(append-only SHA-256 chain)* + Optional WORM Anchor | **Append-only, permanent (7 yr default)** | `request_id`, `chain_entry_id`, `decision_id`, `PRIMARY KEY (parent_decision_id)` on `decision_links` | Immutable audit truth covering decisions, `/consume`, `/abandon`, and `/attestations`; encrypted at rest in Cloud SQL (`P3-L6`). |

#### 2.5.3 Complete Reproducibility Record (`H12`, RFC 8785 — Exact Fields in Appendix A.3)
Every non-dry-run `DecisionRecord` persists (unredacted inside encrypted-at-rest Postgres) and hashes into `record_hash`:
1. Full canonical `ActionIntent` + `intent_hash` + `request_hash`
2. `requester_principal_id` + `authorized_scope_ids`
3. `policy_bundle_version` + `policy_snapshot_hash`
4. `engine_code_version` + `engine_config_hash`
5. `precondition_snapshot` (with `snapshot_ts_utc`)
6. `velocity_snapshot` (exact pre-decision window totals & in-flight balance/refund deductions) + `as_of_utc`
7. `parent_decision_snapshot` + `verified_attestations[]` (for `refer_closure` / `amend_supersede`)
8. `conflict_resolutions[]` (from `/chat` confirm, empty list on direct `/evaluate`)

Replay (`POST /api/v1/decisions/{decision_id}/replay`, stateless `dry_run=True`) returns `ReplayResponseDTO` explicitly reporting `engine_version_match: bool` and `verdict_match: bool` (`P3-M6`).

---

## Layer 3: Agent Loop, Context Management, Tools & Protocol

### 3.1 Agent Loop, Context Construction, Output Constraints & Grounding

#### 3.1.1 Control Flow: Deterministic `ChatService` Driving One Scoped ADK Extractor
There is **no autonomous ReAct loop** and **zero mutating LLM tools**. Deterministic Python **`ChatService`** drives all state transitions and invokes **exactly one** Google ADK `LlmAgent` role during `COLLECTING` / `RESET` turns:

| Role | Implementation | Tools & Transfer Controls | History (`include_contents`) | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| **`intent_extractor_agent`** | Google ADK `LlmAgent` with `output_schema=IntentPatchProposalSchema`, **`static_instruction`** (or callable returning static prompt—zero `{state}` templating), throwaway `InMemorySessionService` per call | **Explicitly set** `tools=[]`, `disallow_transfer_to_parent=True`, `disallow_transfer_to_peers=True` | `'none'` | Parses **only** the pre-scrubbed latest user message into grounded field-level patch proposals (`L1`). |
| **Clarification Checklists, Conflict Cards, Confirmations & Audit Q&A** | **100% Deterministic Templates** (`domain/templates.py`, **zero LLM**) | N/A | N/A | Renders missing inputs, `ExtractionConflict` cards, confirmation summaries, and `EXPLAINING` Q&A answers with **`0` LLM calls and `< 20 ms`**. |

#### 3.1.2 Real Google ADK Engineering Guardrails (`M-4`, `M-5`, `N-L3`, `N-L4`)
- **Pre-Runner Reversible Scrubbing:** Runs **before** instantiating the throwaway `InMemorySessionService`—raw tokens/IBANs/emails never enter ADK events or spans.
- **Telemetry Content Capture Disabled & Logger Pinned:** Boot guard enforces `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS="false"`, `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT="false"`, and `google_adk` logger level `>= INFO`.
- **No ADK Database Tables:** Throwaway `InMemorySessionService` ensures ADK never creates unmanaged tables outside Alembic.
- **Final-Request Prompt Hash Guard (`before_model_callback`):** Hashes the **actual final `LlmRequest` system instruction** (`effective_prompt_sha256`, including ADK's appended identity text), verifies against the pinned boot allow-list hash (failing closed on unexpected drift), and records it in `llm_usage_events`.
- **Thinking-Aware Output Token Budget (`N-L4`):** Default **`max_output_tokens = 4,096`** (and `thinking_level="minimal"` where supported by the pinned Gemini model; never assuming undocumented `thinking_budget=0` or strict `temp=0` live determinism). Offline determinism is guaranteed by `ReplayLlmGateway`; live stability by Tier 3 `K = 5` (`pass^5`).
- **Pinned Versions + ADK Wire Contract Test:** Pin `google-adk` in `uv.lock` and assert exact serialized `LlmRequest` payloads in Tier 1 CI.

#### 3.1.3 Context Construction & Data Minimization
- **Minimal Input Payload (`H8`):** Passed strictly inside the **`user` turn**, with `<` and `>` escaped as `\u003c` and `\u003e` inside JSON wrapped in `<untrusted_input>...</untrusted_input>`: `{current_utc_timestamp}`, pre-scrubbed `{latest_user_message}` (`≤ 8,000` chars), and minimal non-PII `{compact_draft_summary}`.
- **Zero Sentinel Defaults (`H2`) & Honest Failure (`H3`):** Amounts are `None` or `> 0`; risk flags remain `None` when omitted. Extractor errors return `503 DEPENDENCY_UNAVAILABLE` preserving existing draft untouched.

---

### 3.2 Protocol, Explicit State Machine & Hard Bounds

#### 3.2.1 Loop Classification by Entrypoint
- **`POST /api/v1/evaluate` (Single, Batch & `REFER` Closure):** Single-turn, **100% deterministic, zero LLM**, zero session state.
- **`POST /api/v1/chat` (Conversational ADK):** Multi-turn **explicit state-machine workflow** driven by `ChatService` (full transition table in Appendix A.5).

#### 3.2.2 Explicit `SessionPhase` Enum & Typed `action` Protocol
1. **Persisted `SessionPhase` Enum:** `COLLECTING` · `AWAITING_CONFIRMATION` · `EXPLAINING` · `RESET` · `EXPIRED` · `CLOSED`.
2. **Mandatory Client-Minted `session_id` (UUIDv4, `N-L5`):** Minted by the client prior to turn 1 so lost turn-1 responses retry safely on `(session_id, client_message_id)`.
3. **Typed `action` Discriminator** (`message`, `resolve_conflicts`, `confirm`, `amend`, `reset`): zero heuristic resets from message prose; invalid `(phase, action)` → `409 INVALID_SESSION_TRANSITION`.

#### 3.2.3 Single Unified Extraction Path
Single-action and multi-leg conversational drafts use the identical field-level patch pipeline, capped at **`≤ 5` legs per `/chat` session** (extracted in one call). Larger batches (`6–25` legs) route directly through structured JSON `POST /api/v1/evaluate`.

#### 3.2.4 Complete Hard Bounds *(Unified Across All Layers — Proposed Budgets)*
| Dimension | Hard Bound *(Proposed)* | HTTP Code on Breach | Machine Error Code |
| :--- | :--- | :---: | :--- |
| **HTTP request body size** | `≤ 256 KB` | `413` | `PAYLOAD_TOO_LARGE` |
| **User message length (`/chat`)** | `≤ 8,000` chars | `422` | `MESSAGE_TOO_LONG` |
| **Structured batch legs (`/evaluate`)** | `≤ 25` legs/request | `422` | `BATCH_LIMIT_EXCEEDED` |
| **Conversational batch legs (`/chat`)** | `≤ 5` legs/session | `422` | `CHAT_BATCH_LIMIT_EXCEEDED` |
| **LLM calls per `/chat` turn** | `≤ 1` nominal (`≤ 2` max *only* on single grounding repair within `15 s`; `max_retries = 0` transport retries; `0` on confirm/templates) | — | Enforced by `ChatService` |
| **Extraction input budget** | `≤ 4,000` tokens (`include_contents='none'`) | `422` | `EXTRACTION_CONTEXT_LIMIT` |
| **Extractor output token cap** | **`4,096` tokens** (`thinking_level="minimal"` where supported) | `503` | `LLM_OUTPUT_TRUNCATED` |
| **Collection/amendment turns / session** | `≤ 12` turns *(counted even on failed turns)* | `422` | `SESSION_TURN_LIMIT_EXCEEDED` |
| **Follow-up Q&A turns / session** | `≤ 50` turns *(deterministic templates, `$0` LLM)* | `422` | `SESSION_QA_LIMIT_EXCEEDED` |
| **Session TTL** | `2 h` idle / `24 h` max | `410` | `SESSION_EXPIRED` |
| **External call timeouts** | Extractor `15 s` · Precondition Rail `2 s` (retry cap `3 s`) · Optional Sync Anchor `3 s` · Postgres `connect=2 s / pool=2 s / statement=3 s / lock=2 s / idle_in_tx=5 s` | `503` | `DEPENDENCY_UNAVAILABLE` |
| **End-to-end request deadlines** | `/evaluate`: `5 s` (simulator) / `8 s` (sandbox+anchor) · `/consume`/`/abandon`/`/attestations`: `5 s` · `/chat`: `20 s` (intake) / `25 s` (confirm) | `504` | `REQUEST_DEADLINE_EXCEEDED` |
| **Cumulative LLM spend / session & tenant** | `≤ $0.25/session` · `≤ $25/day/tenant` *(committed independently in `session_spend_ledger`)* | `403` | `BUDGET_LIMIT_EXCEEDED` |
| **Per-caller rate limits** | `/evaluate` (incl. `dry_run`): `60 req/min` (burst `20`) · `/chat`: `15 req/min` (burst `5`) | `429` *(with `Retry-After`)* | `RATE_LIMIT_EXCEEDED` |

---

### 3.3 Internal Capability Contracts, Unified Error Taxonomy & Fault Injection

#### 3.3.1 Twelve Strongly Typed Capability Ports (`domain/ports.py`)
Zero `Dict[str, Any]` across capability boundaries (typed `JsonValue` alias with `±(2^53 − 1)` safe integers used for bounded evidence payloads, `N-L10`, `P3-L9`) and strict enums (`GateOutcome`, `Verdict`, `ReferCategory(POLICY_CONFIG_REVIEW, EVIDENCE_REQUIRED, DUAL_CONTROL_APPROVAL)`) enforced with `ConfigDict(frozen=True, extra="forbid")` and `mypy --strict`:

| # | Capability Port | Contract Summary | Failure Behavior |
| :-: | :--- | :--- | :--- |
| **1** | **`PolicyRepository`** | Loads immutable `PolicyBundleSnapshot` (`policy_rules`, `kill_switches`, `currency_precision_table`, `rail_settlement_grace_hours`, `evidence_type_specs`, `counterparty_allowlists`, `canonical_aliases`, `evidence_rules`, overrides) by pinned `policy_bundle_id` all-or-nothing. | `PolicyStoreUnavailableError` → `503`. Never returns `{}`. |
| **2** | **`TenantScopeRepository`** | Verifies API key via `auth.lookup_api_key(key_id)` → `CallerContext (tenant_id, principal_id, principal_type, roles, scopes, allowed_scope_ids)`, validates `canonical_source_account_ref` + `allowed_rails` (`P3-M1`), and loads `trusted_producers` metadata (`secret_alias`, `allowed_evidence_types`). | Invalid key → `401`; unauthorized scope or account/rail mismatch → `403`. |
| **3** | **`AccountPreconditionPort`** | Input: `(canonical_source_account_ref, canonical_counterparty_ref, rail_type, currency, action_type, original_transaction_ref?, grant_ref?, settled_lookback_hours)`. Enforces `RAIL_ADAPTER_MODE` allow-list. Output: `AccountVerified(PreconditionSnapshot)` \| `AccountNotFound(ref)` (incl. `original_transaction_currency`, `supports_settled_refs`, and `settled_decision_refs` bounded to `(source_account_ref, original_transaction_ref?)` within `settled_lookback_hours = max(rail_settlement_grace_hours.values())`, `≤ 168 h`, `P4-4`). | Healthy rail `404` → deterministic `DECLINED` (`COUNTERPARTY_ACCOUNT_NOT_FOUND`). Timeout, `5xx`, or lag `> 30 s` → `503` (`H3`). |
| **4** | **`VelocityRepository`** | Under `scope_heads` lock in Tx 2 (or lock-free read for `dry_run`), computes active window velocity + settlement-aware in-flight balance & refund headroom (`P3-H1`, `P3-L1`, excluding same-tx superseded parents `P3-L3`), and appends `RESERVE` / `CONSUME` / `ABANDON` / `RELEASE_SUPERSEDED`. | DB / lock timeout → `503`. |
| **5** | **`IdempotencyRepository`** | Claims/replays `evaluation_requests` by `(tenant_id, principal_id, idempotency_key)` with `claim_token` fencing (`15 s` lease) and releases claim (`WHERE request_id = :rid AND claim_token = :tok`, `status='RELEASED'`) on handled failures (`N-L1`, `P3-L5`). | Payload mismatch → `409 IDEMPOTENCY_CONFLICT`; active lease → `409 REQUEST_IN_PROGRESS`. |
| **6** | **`AuditRepository`** | Inside `scope_heads`-locked transactions, updates `scope_heads` (`chain_seq + 1`), inserts append-only `audit_chain_entries` (`DECISION` \| `CONSUME` \| `ABANDON` \| `ATTESTATION`), `decision_records`, `decision_links`, `decision_attestations`, and pre-leased `audit_anchor_outbox` with finished zero-PII `anchor_payload_json` (`P3-L6`, `P3-L8`). | Commit failure → `503` (`H9`). |
| **7** | **`SessionRepository`** | Persists `chat_sessions`, `chat_turn_receipts` (`30 s` lease, released with `claim_token` fence on handled errors), and independent `session_spend_ledger`. Participates in Tx 2 on `action="confirm"`. | Version mismatch → `409 STALE_SESSION_TURN`; expired/closed → `410`. |
| **8** | **`AuditAnchorPort`** *(optional)* | Writes finished zero-PII `anchor_payload_json` (`hmac_key_version`, `anchor_hmac`) to WORM store keyed by `anchor_dedup_key`. Existing identical payload = success. | Sync `3 s` timeout → `AnchorPendingRetry` (`DEGRADED`). |
| **9** | **`LlmGatewayPort`** | Single pinned Gemini/ADK extractor (`15 s` timeout, `max_retries=0`, `before_model_callback` hash verification, independent spend commit). | Timeout / API / schema error → `503`. |
| **10** | **`ClockPort`** | Wall-clock UTC (`as_of_utc`) pinned once per request. | `SystemClock` / `FrozenClock`. |
| **11** | **`MonotonicClockPort`** | Monotonic seconds for deadlines, timeouts, and latencies. | `SystemMonotonicClock` / `FakeMonotonicClock`. |
| **12** | **`SecretProviderPort`** | In-memory bounded-TTL cache resolving Secret Manager `producer-hmac-*` and `anchor-hmac-*` keys by `secret_alias` / `(tenant_id, hmac_key_version)` **strictly in Phase 2 / outside DB transactions** (never inside Tx 1 or Tx 2; fetches on cache miss with bounded `≤ 2 s` timeout, `P4-3`). | Unknown/missing secret alias → `422 INVALID_EVIDENCE_SIGNATURE`; unavailable Secret Manager on cache miss → retryable `503 DEPENDENCY_UNAVAILABLE`. |

#### 3.3.2 Unified Error Taxonomy, Claim Release & One Grounding Repair
- Expected outcomes use closed ADTs; system/contract/auth errors inherit `GatewayError` and map **once** in `api/error_handlers.py` (Appendix A.4).
- On **any handled failure** (`409`, `422`, `503`, `504`), `IdempotencyRepository` / `SessionRepository` immediately releases the `IN_PROGRESS` claim fenced strictly by `WHERE ... AND claim_token = :tok` (`status='RELEASED'`) so `0.5–2 s` client retries execute immediately without clearing another worker's active claim (`N-L1`, `P3-L5`).
- At most **1 bounded repair attempt** only when `FactVerifier` rejects an ungrounded quote/format inside the same `15 s` extraction timeout (`max_retries = 0` transport retries).

#### 3.3.3 Top-Level `execution_status` Envelope (`OK | DEGRADED | ERROR`)
Every response carries `execution_status` and `warnings[]` on the outer envelope, and each `LegDecisionDTO` wraps its immutable `HashedLegDecision` with live-computed verdict-specific `freshness_status`, `actionable`, and `closable` outside the hashed core (`P3-L11`). Only secondary non-decision-altering degradations (`AUDIT_ANCHOR_PENDING_RETRY`, fail-open `TELEMETRY_WRITE_FAILED`) return `DEGRADED`.

#### 3.3.4 Mandatory Fault-Injection CI Suite (`tests/fault_injection/`)
Verifies: Postgres down (`503`), mid-load policy failure (`503`), `AccountPreconditionPort` timeout/`5xx`/stale `> 30 s` on single & batch leg #2 (entire batch `503`, zero commits), healthy rail `404` (`DECLINED`), Gemini timeout/malformed (`503`, spend committed, claim released), anchor sync timeout (`200 DEGRADED`), invalid key (`401`), scope/account mismatch (`403`), closure/consume/stale conflicts (`409`), and expired sessions/proposals/windows (`410`).

---

### 3.4 End-to-End Grounding & Deterministic Output Verification

#### 3.4.1 Complete 3-Status Rendering & Batch Aggregation Semantics
1. **Within Each Leg:** Strict most-restrictive wins (`DECLINED > REFER > APPROVED`); when multiple `REFER` rules fire on one leg, `ReferCategory` dominance is **`POLICY_CONFIG_REVIEW > EVIDENCE_REQUIRED > DUAL_CONTROL_APPROVAL`**. When multiple `DUAL_CONTROL_APPROVAL` rules fire on one leg, the blueprint preserves **every triggered rule's `ApproverRequirement` individually keyed by `rule_id`** (`required_approvals[]`) with deadline `min(window_hours)`. **Counting rule (`P3-L10`):** each distinct human principal submits at most one attestation declaring one `approver_role`, which counts toward **every** triggered `ApproverRequirement` whose `allowed_roles` includes `approver_role`; every requirement must independently accumulate `>= min_count` distinct matching attestations (`N-M3`, `P3-H2`).
2. **Across Multi-Leg Batches:** All three counts (`approved_count`, `refer_count`, `declined_count`) and every leg verdict render explicitly; `batch_verdict` is strictly **most-restrictive (`DECLINED > REFER > APPROVED`)**; blueprints are strictly **per-leg**.
3. **Empty Result Is Never `DECLINED`:** `0` authorized scopes → `403`; `0` leg outcomes → `503`.

#### 3.4.2 100% Deterministic Audit Templates & Safe UI Rendering
Zero LLM prose in v1. All checklists, conflict cards, confirmation cards, and `EXPLAINING` Q&A render via `domain/templates.py` and display in Streamlit via **`st.text` / `st.code` / escaped widgets** (zero raw Markdown, zero `unsafe_allow_html=True`), labeled **`Authoritative · Deterministic Engine`** vs. **`Unconfirmed AI Extraction — Operator Verification Required`**.

---

### 3.5 Determinism, Offline Replayability & Four-Tier Testing

- **Zero hidden clocks:** `ClockPort` (`as_of_utc`) injected everywhere; CI AST lint bans `datetime.now()`/`date.today()`/`time.time()` in `domain/` & `services/`.
- **Three-Mode Adapters (`Live/Sandbox` | `Replay` | `Fake`):** All nondeterministic ports swap cleanly without monkeypatching; missing replay cassettes fail immediately.
- **Default-Offline & Anti-Vacuous Testing:** `tests/conftest.py` never loads `.env`; outbound sockets blocked in Tiers 1–2; live Tier 3 requires `--run-live` + `LIVE_TEST_*` env vars; every eval test asserts exact `leg_decisions`, `Verdict`, `ReferCategory`, `rule_ids`, `missing_fields`, `confirmed_intent_echo`, and `execution_status`.
- **Four Test Tiers (`H10`):** Tier 1 (`< 10 s`, 0 DB/network, `≥ 95%` domain branch cov, `9/9` domain mutants in M1 / `10/10` in M2+), Tier 2 (`< 40 s`, blank Postgres 17 + `bootstrap_roles.sql` + `gw_migrator` + `gw_admin`/`gw_ingest` + tests under **`gw_runtime`** + `Replay*` + `AppTest`), Tier 3 (path-triggered/nightly live `K=5` extraction + sandbox rail/WORM), Tier 4 (zero-traffic Cloud Run deploy gate + 5-min real-write `canary_scope`).

---

## Layer 4: Data Model, Concurrency & Failure Recovery

### 4.1 Concurrency, Network Drops & Crash Recovery

#### 4.1.1 Collision & Concurrency Matrix
| Collision Scenario | Enforcement Mechanism | Guaranteed Outcome |
| :--- | :--- | :--- |
| **Double-submit on `/chat` (same turn retried)** | `chat_turn_receipts` (`UNIQUE (tenant_id, session_id, client_message_id)`, `30 s` lease, released on handled errors). | `IN_PROGRESS` → `409 REQUEST_IN_PROGRESS`; `COMPLETED` → exact reply replayed (with live freshness if decision linked); hash mismatch → `409 IDEMPOTENCY_CONFLICT`. |
| **Two concurrent or out-of-order `/chat` turns** | **Optimistic locking** (`UPDATE chat_sessions SET turn_number = turn_number + 1 ... WHERE session_id = :id AND tenant_id = :tid AND turn_number = :expected_turn`). | Racing/late turn gets `rowcount == 0` → `409 STALE_SESSION_TURN`. |
| **Two browser tabs clicking `confirm` on same `proposal_id`** | Eval idempotency key derived from `(tenant_id, session_id, proposal_id)` + `chat_sessions` optimistic update **inside Tx 2**. | Strictly 1 evaluation & 1 velocity reserve; second tab replays or gets `409`. |
| **Concurrent `/evaluate` with SAME `idempotency_key`** | `evaluation_requests` (`UNIQUE (tenant_id, principal_id, idempotency_key)`) + `claim_token` fencing (`15 s` lease, released on handled errors). | Active → `409 REQUEST_IN_PROGRESS`; `COMPLETED` → replays `authoritative_result` with **live freshness** (`409 IDEMPOTENCY_CONFLICT` on mismatch). Stalled worker loses `WHERE claim_token = :tok` in Tx 2 and replays winner cleanly. |
| **Concurrent `/evaluate`, `/consume`, `/abandon`, `/attestations`, or closure hitting SAME `account_scope_id` (any currency or rail!)** | Tx 2 (`READ COMMITTED`, `lock_timeout = 2 s`) locks **`scope_heads`** first in lexicographically sorted `account_scope_id` order (including `parent.account_scope_id` on closure/superseding!). | Strictly serializes per-scope `audit_chain_entries` (`DECISION`/`CONSUME`/`ABANDON`/`ATTESTATION`), `velocity_ledger` caps, settlement-aware in-flight balance & refund headroom, `decision_links`, and `/consume`—zero chain forks, zero cap/headroom races, zero deadlocks (`C-3`, `H11`, `P3-M1`, `P3-L6`). |
| **Concurrent `REFER` closure or `amend_supersede` targeting SAME `parent_decision_id`** | `decision_links (PRIMARY KEY (parent_decision_id))` verified under parent+child `scope_heads` locks. | First committing `APPROVED` closure or valid supersede wins; second gets clean **`409 PARENT_ALREADY_CLOSED`** / **`409 PARENT_ALREADY_SUPERSEDED`** (never an unmapped `503`, `N-H2`, `P3-M5`). |
| **Policy bundle activation between Tx 1 and Tx 2** | Tx 2 unlocked `READ COMMITTED` re-check of `tenants.active_policy_bundle_id == pinned_bundle_id` **after acquiring sorted `scope_heads` locks** (`N-L6`, `P3-L11`). | If switched mid-flight → rollback, release claim (`claim_token`), return `409 POLICY_BUNDLE_CHANGED`; any sub-millisecond boundary is caught by live freshness on `/consume` & `GET`. |
| **Concurrent load + `/health/live`** | Fully async I/O + CPU/sync offloaded via `asyncio.to_thread()`. | `/health/live` stays `p95 ≤ 50 ms`. |

#### 4.1.2 Network Drop, Timeout & Graceful Shutdown Discipline
- **Unified Deadlines:** `asyncio.timeout(...)` (`5 s`/`8 s` `/evaluate`, `5 s` `/consume`/`/abandon`/`/attestations`, `20 s`/`25 s` `/chat`) tracked on `MonotonicClockPort` → `504 REQUEST_DEADLINE_EXCEEDED`.
- **Five-Layer Postgres Timeouts:** `connect = 2 s`, `pool = 2 s`, `statement = 3 s`, `lock = 2 s`, `idle_in_transaction_session = 5 s` → fast `503 DEPENDENCY_UNAVAILABLE`.
- **Exec-Form PID 1 Entrypoint:** `CMD ["python", "-m", "policy_gateway.server"]` (`--timeout-graceful-shutdown 8`, Cloud Run `--no-cpu-throttling`). On `SIGTERM`, `/health/ready` immediately returns `503 DRAINING`, drains in-flight requests `≤ 8 s`, closes pools, exits `0`.

---

### 4.2 Concurrency Control Strategy & Core Relational Constraints

#### 4.2.1 Governing Rule: Zero External I/O Inside DB Transactions
> **Never hold a PostgreSQL connection or row lock across external network I/O (Gemini LLM, Account Precondition Rails, or Optional External Audit Anchors).**

#### 4.2.2 Concurrency Primitive Matrix
| State / Operation | Concurrency Primitive | Rationale |
| :--- | :--- | :--- |
| **1. Chat Turn Retries** (`chat_turn_receipts`) | `UNIQUE (tenant_id, session_id, client_message_id)` + `claim_token` (`30 s` lease, released on handled errors) | Byte-identical replay on `COMPLETED`; `409` while active or mismatched. |
| **2. Concurrent / Out-of-Order Chat Turns** (`chat_sessions`) | **Optimistic Locking** (`WHERE turn_number = expected_turn`) | Zero DB connections held during `2–15 s` Gemini calls (`409 STALE_SESSION_TURN`). |
| **3. Policy Bundle Reads** | Lock-free immutable read by pinned `policy_bundle_id` (`READ COMMITTED`) | Zero reader locks; bundles never mutate after activation. |
| **4. Policy Bundle Ingestion** (`cli/ingest_policy.py`) | `pg_advisory_xact_lock(tenant_id)` + natural-key `UNIQUE` + append-only versioning | Serializes ingests; identical `policy_snapshot_hash` = idempotent no-op. |
| **5. Evaluation Idempotency** (`evaluation_requests`) | `UNIQUE (tenant_id, principal_id, idempotency_key)` + `claim_token` (`15 s` lease, released on handled errors) in `READ COMMITTED` | Prevents duplicate execution & fences slow workers (`M-7`, `N-L1`). |
| **6. Hash Chain, Velocity, Headroom, Closure & Consumption** (`scope_heads`, `audit_chain_entries`, `decision_records`, `velocity_ledger`, `decision_links`, `decision_attestations`) | **Short Pessimistic `SELECT ... FOR UPDATE` on `scope_heads`** in sorted `account_scope_id` order inside `READ COMMITTED` Tx 2 (`< 20 ms`, zero external I/O!) | Serializes every financial & chain mutation per scope cleanly—zero forks, zero empty-row midnight races, zero deadlocks (`C-3`, `N-C1`, `N-H2`, `N-H3`, `P3-L6`). |
| **7. Spend Ledger & Usage Telemetry** (`session_spend_ledger`, `llm_usage_events`) | Independent append-only commit immediately after `LlmGateway` returns | Counts failed/truncated/409 turns toward `$0.25/session` & daily tenant budgets (`M-12`). |

#### 4.2.3 The 4-Phase Split-Transaction Execution Pattern (`POST /api/v1/evaluate`)
1. **Tx 1 — Auth, Scope-Account Binding, Metadata Read & Claim (`READ COMMITTED`, `< 15 ms`, ZERO External Network I/O):**
   - Authenticate via `auth.lookup_api_key(key_id)` → `SET LOCAL app.current_tenant_id = :tid`.
   - Authorize caller for every leg's `account_scope_id` AND verify canonical `source_account_ref == scope.canonical_source_account_ref` and `rail_type ∈ scope.allowed_rails` (`403 SCOPE_ACCOUNT_MISMATCH`, `N-H5`, `P3-M1`).
   - Load pinned `tenants.active_policy_bundle_id` + immutable `PolicyBundleSnapshot` and any referenced `trusted_producers` metadata (`secret_alias`, `allowed_evidence_types`, `active_from_utc`, `revoked_at_utc`).
   - Reject duplicate `parent_decision_id` within the same batch (`422 DUPLICATE_PARENT_DECISION_ID`).
   - If `dry_run=False`: require `Idempotency-Key` (`422` if missing) and check/claim `evaluation_requests` (`UNIQUE (tenant_id, principal_id, idempotency_key)` with `claim_token`). On `COMPLETED` + matching `request_hash` → compute live verdict-specific freshness and return replay immediately! (On `dry_run=True`, `Idempotency-Key` is optional/ignored and zero `evaluation_requests` rows are written.) Release DB connection before any secret fetch or external I/O (`P4-3`).
2. **External I/O & Secret Verification Phase (`0` DB connections held, `P4-3`, `P4-5`):**
   - **Envelope & Anchor Key Resolution (before rail call / Tx 2):** For any `EvidenceEnvelope`, check `evidence` map key `== envelope.evidence_type` (`422 EVIDENCE_KEY_TYPE_MISMATCH`), `envelope.evidence_type ∈ bundle.evidence_type_specs` (`422 UNKNOWN_EVIDENCE_TYPE`), `envelope.evidence_type ∈ producer.allowed_evidence_types` (`422 EVIDENCE_PRODUCER_UNAUTHORIZED`), `envelope.tenant_id == caller.tenant_id`, **`producer.active_from_utc <= as_of_utc` AND (`producer.revoked_at_utc is None` OR `as_of_utc < producer.revoked_at_utc`)** from the fresh Tx 1 row (`P4-5`), resolve `producer.secret_alias` via `SecretProviderPort` (fetching on cache miss outside DB txns; Secret Manager outage → release claim with `claim_token` & return retryable `503`), verify HMAC over `JCS({tenant_id, producer_id, key_version, evidence_type, subject_ref, issued_at_utc, payload})` (`422 INVALID_EVIDENCE_SIGNATURE`), verify `canonical(subject_ref) == canonical(leg.intent.<subject_ref_intent_field>)` (`422 EVIDENCE_SUBJECT_MISMATCH`), and `issued_at_utc <= as_of_utc + 60 s` (`422 INVALID_EVIDENCE_SIGNATURE`); assign `provenance = "producer_signed_envelope"`. On any `422`, release claim with `claim_token` & abort before calling the rail! When external anchoring is enabled, pre-resolve the tenant's active `anchor-hmac-*` key via `SecretProviderPort` here so Tx 2 executes with zero network I/O (`P4-3`).
   - **Rail Preconditions:** Call `AccountPreconditionPort` for each unique `(source_account_ref, counterparty_ref, rail_type, currency, original_transaction_ref, grant_ref, settled_lookback_hours = max(rail_settlement_grace_hours.values()))` across legs (`≤ 2 s`, retry cap `≤ 3 s`; any leg error releases claim with `claim_token` & aborts whole batch `503`).
3. **Tx 2 — Short Atomic Commit (`READ COMMITTED`, `< 20 ms`, `lock_timeout = 2 s`, `idle_in_transaction_session_timeout = 5 s`):**
   - **If `dry_run=True`:** Executes a **lock-free `READ COMMITTED` read** of `velocity_ledger` (never locks `scope_heads`, writes zero DB rows), runs pure `domain/` evaluation, emits a structured `dry_run_evaluation` log (`N-L2`), and returns `decision_id=None`, `blueprint=None`.
   - **If `dry_run=False`:**
     1. Lock `scope_heads` in sorted order across all leg `account_scope_id`s **plus** any referenced `parent_decision.account_scope_id`s (`FOR UPDATE`).
     2. **Under lock**, re-check `tenants.active_policy_bundle_id == pinned_bundle_id` (else rollback, release claim with `claim_token`, return `409 POLICY_BUNDLE_CHANGED`, `P3-L11`).
     3. Validate parent links per mode (`P3-L2`, `P3-L4`, `P3-M5`, `P4-7`):
        - **`parent_link_mode == "refer_closure"`:** Verify tenant match, caller authorized on `parent.account_scope_id`, parent not in `decision_links` (`409 PARENT_ALREADY_CLOSED`), `parent.policy_bundle_id == active` (`409 PARENT_POLICY_INACTIVE`), `as_of_utc <= parent.approval_expires_at_utc` (`410 APPROVAL_WINDOW_EXPIRED`), `parent.verdict == REFER` and `parent.refer_category == DUAL_CONTROL_APPROVAL` (`422 PARENT_NOT_CLOSABLE`), `child.intent_hash == parent.intent_hash` (`422 CLOSURE_INTENT_MISMATCH`), load verified `decision_attestations` bound to `(parent.decision_id, parent.intent_hash, parent.trigger_rule_ids)`, and confirm every parent `ApproverRequirement` is satisfied (else rollback, release claim with `claim_token`, and return `422 INSUFFICIENT_ATTESTATIONS` without touching `decision_links`). *(Note per `P4-7`: if an attached `EvidenceEnvelope` expired during the approval window, Gate 6 fails closed with `REFER (EVIDENCE_REQUIRED)` and—because attaching a fresh envelope changes `intent_hash`—the caller must submit a new evaluation rather than closing the stale parent.)*
        - **`parent_link_mode == "amend_supersede"`:** Verify tenant match, caller authorized on `parent.account_scope_id`, **`caller.principal_id == parent.requester_principal_id` OR `"decision:abandon" in caller.scopes`** (`403 FORBIDDEN_SUPERSEDE`, `P3-L4`), `parent.verdict == APPROVED` (`422 PARENT_NOT_SUPERSEDABLE`), parent not in `decision_links` (`409 PARENT_ALREADY_SUPERSEDED`), and parent not `CONSUMED` (`409 DECISION_ALREADY_CONSUMED`) or `ABANDONED` (`409 DECISION_ALREADY_ABANDONED`). *(Intent changes are permitted; no `intent_hash` equality or approval-window check!)*
     4. Under lock, query `velocity_ledger` **excluding all validated `amend_supersede` `parent_decision_id`s in this Tx 2 (`P3-L3`, `P4-9`)**:
        - **Velocity totals (by `rule_id`):** active `RESERVE`s without `ABANDON`/`RELEASE_SUPERSEDED` inside each rule's window (expiry never frees velocity, `N-C1`).
        - **In-flight balance headroom (`(tenant_id, source_account_ref, currency)`) & in-flight refund headroom (`(tenant_id, original_transaction_ref)` alone, `P3-M2`):** unconsumed `RESERVE`s while **`as_of_utc <= row.valid_until_utc + 60 s`** (`P4-2`) **plus** `CONSUME`d rows while **`as_of_utc <= row.recorded_at_utc + bundle.rail_settlement_grace_hours[row.rail_type]`** (`≥ 1 h`, keyed on the consumed row's own `rail_type`, `P4-1`) AND (`not precondition.supports_settled_refs` OR `row.decision_id not in precondition.settled_decision_refs`).
     5. Run pure in-memory `domain/` evaluation (`< 5 ms`, tracking cumulative intra-batch velocity, balance, refund, and intra-batch `grant_ref` headroom across legs). On `refer_closure`, only `DUAL_CONTROL_APPROVAL` rules whose **`rule_id ∈ parent.trigger_rule_ids`** are discharged by verified attestations; if any *newly* triggered dual-control `rule_id` fires, the resulting fresh `REFER (DUAL_CONTROL_APPROVAL)` lists **every dual-control `rule_id` that fired on the leg (discharged or not)** so the new child `REFER` is self-contained and always converges (`P3-H2`, `P3-M5`).
     6. Fence `UPDATE evaluation_requests SET status='COMPLETED', stored_response=... WHERE request_id=:rid AND claim_token=:tok` (if `rowcount == 0`, rollback & replay winner cleanly!).
     7. Per leg: advance `scope_heads.(chain_seq, tail_hash)`, compute RFC 8785 `record_hash`, insert append-only `audit_chain_entries (event_kind='DECISION')` + `decision_records` (recording optional informational `attempted_parent_decision_id`). Insert `decision_links (REFER_CLOSURE)` **ONLY when a `refer_closure` leg evaluates to `APPROVED`** (`P3-M5`); insert `decision_links (AMEND_SUPERSEDE)` + `velocity_ledger (RELEASE_SUPERSEDED)` for validated `amend_supersede` parents regardless of child verdict; insert `velocity_ledger (RESERVE, rail_type=leg.rail_type, valid_until_utc=..., recorded_at_utc=as_of_utc)` for each `APPROVED` leg (`P4-1`, `P4-9`); if anchoring enabled, compute finished zero-PII `anchor_payload_json` using the pre-resolved in-memory anchor key from Phase 2 and insert pre-leased `audit_anchor_outbox (chain_entry_id, anchor_payload_json, status='SUBMITTING')` (`P3-L6`, `P3-L8`, `P4-3`).
     8. If triggered by `/chat` `action="confirm"`: execute `UPDATE chat_sessions SET turn_number=turn_number+1, phase='EXPLAINING', latest_decision_id=... WHERE session_id=:sid AND turn_number=:expected` (if `rowcount == 0`, entire Tx 2 rolls back → `409 STALE_SESSION_TURN`!) + mark `chat_turn_receipts` `COMPLETED`.
   - Commit & release locks immediately!
4. **Post-Commit Optional Sync Anchor Attempt (`≤ 3 s`, `0` DB locks held):**
   - Only when external anchoring is enabled: submit the persisted `anchor_payload_json` to `AuditAnchorPort`; update `audit_anchor_outbox` to `ANCHORED` (`OK`) or `PENDING_RETRY` (`DEGRADED`).

#### 4.2.4 Core Entities & Natural-Key Unique Constraints *(All Tenant-Scoped Tables Carry `tenant_id NOT NULL`)*
- `tenants`: `UNIQUE (tenant_slug)`
- `account_scopes`: `UNIQUE (tenant_id, scope_slug)` and **`UNIQUE (tenant_id, canonical_source_account_ref)`** *(dropped `rail_type` so one physical/logical source account maps to at most ONE scope & ONE `scope_heads` lock across all `allowed_rails[]`, `P3-M1`!)*
- `scope_heads`: `PRIMARY KEY (tenant_id, account_scope_id)` *(holds `chain_seq`, `tail_hash`; created atomically with `account_scopes`)*
- `api_keys`: `UNIQUE (key_id)` *(stores `tenant_id`, `principal_id`, `principal_type: "human_operator"|"service_agent"`, `roles[]`, `scopes[]`, `allowed_scope_ids[]`, `key_hash`, `expires_at_utc`, `revoked_at_utc`)*
- `trusted_producers`: `UNIQUE (tenant_id, producer_id, key_version)` *(stores metadata ONLY: `secret_alias`, `allowed_evidence_types[]`, `active_from_utc`, `revoked_at_utc`; actual HMAC keys live in Secret Manager loaded via `SecretProviderPort`, managed by `gw_admin`, `N-H1`, `P3-H3`)*
- `policy_bundles` + child tables (`policy_rules`, `kill_switches`, `counterparty_allowlists`, `evidence_rules`, `evidence_rule_overrides`): natural-key `UNIQUE` constraints (incl. `UNIQUE (policy_bundle_id, rule_id)`, `P3-H2`) + explicit `tenant_id` on every child table!
- `evaluation_requests`: `PRIMARY KEY (request_id)`, `UNIQUE (tenant_id, principal_id, idempotency_key)` *(incl. `stored_response_scrubbed BOOLEAN NOT NULL DEFAULT FALSE` so `gw_outbox_worker` scrubs `stored_response` without `SELECT(stored_response)`; retained 7 yr)*
- `audit_chain_entries`: `PRIMARY KEY (chain_entry_id)`, **`UNIQUE (tenant_id, account_scope_id, chain_seq)`**, `UNIQUE (event_kind, entity_id)` *(append-only unified per-scope SHA-256 chain covering `event_kind ∈ {"DECISION", "CONSUME", "ABANDON", "ATTESTATION"}`, `P3-L6`)*
- `decision_records`: `PRIMARY KEY (decision_id)`, `UNIQUE (request_id, leg_index)`, `UNIQUE (chain_entry_id)` *(append-only; includes optional `attempted_parent_decision_id`)*
- `decision_attestations`: `PRIMARY KEY (attestation_id)`, **`UNIQUE (decision_id, approver_principal_id)`**, `UNIQUE (chain_entry_id)` *(append-only, `N-H1`, `P3-L6`; stores `approver_role`, `justification_code`, `bound_intent_hash`, `bound_trigger_rule_ids`, `idempotency_key`, `attested_at_utc`)*
- `decision_links`: **`PRIMARY KEY (parent_decision_id)`**, `UNIQUE (child_decision_id)` *(append-only single-use closure/supersede enforcement; `REFER_CLOSURE` inserted only on `APPROVED` child, `N-H2`, `P3-M5`)*
- `velocity_ledger`: `PRIMARY KEY (ledger_entry_id)`, **`UNIQUE (decision_id, event_type)`**, optional `UNIQUE (chain_entry_id)` *(append-only: `RESERVE` | `CONSUME` | `ABANDON` | `RELEASE_SUPERSEDED`; stores `account_scope_id`, **`rail_type`**, `source_account_ref`, `counterparty_ref`, `currency`, `original_transaction_ref`, `amount_minor_units`, `fee_minor_units`, `valid_until_utc`, `actor_principal_id`, `idempotency_key`, **`recorded_at_utc`**, `P4-1`, `P4-9`)*
- `audit_anchor_outbox`: `PRIMARY KEY (outbox_id)`, **`UNIQUE (chain_entry_id)`** *(stores finished zero-PII `anchor_payload_json` so `gw_outbox_worker` never reads `decision_records`, `audit_chain_entries`, or HMAC secrets, `P3-L6`, `P3-L8`)*
- `chat_sessions`, `chat_turn_receipts` (`UNIQUE (tenant_id, session_id, client_message_id)`), `session_spend_ledger`, `llm_usage_events` (`NOT NULL request_id`).

---

### 4.3 Idempotency, Lost-Response Retries & Side-Effect Safety

- **`POST /api/v1/evaluate`:** Mandatory `Idempotency-Key` scoped to `(tenant_id, principal_id, idempotency_key)`. Replays return exact hashed `authoritative_result` + **live verdict-specific `freshness_status`** (`H-2`).
- **`POST /api/v1/decisions/{id}/consume`, `/abandon` & `/attestations` (All Single-Tx Under `scope_heads` Lock — Pre-Resolving `anchor-hmac-*` Key Before Tx When Anchoring Enabled — Hash-Chained in `audit_chain_entries` & Idempotent; Replay Check ALWAYS Runs FIRST, `P3-L5`, `P3-L6`, `P4-3`):**
  - **`/consume`:** Requires `decision:consume` + scope auth; verifies `verdict == APPROVED` (`422 DECISION_NOT_CONSUMABLE`). **First**, if `CONSUME` already exists with matching `(actor_principal_id, idempotency_key)` → replay `200 OK` (`ConsumeResponseDTO`, even if `valid_until_utc` has since passed!). Otherwise verify not `CONSUMED` (`409 DECISION_ALREADY_CONSUMED`), not `ABANDONED`/`SUPERSEDED` (`409`), `active_policy_bundle_id == decision.policy_bundle_id` (`409 STALE_POLICY_INACTIVE`), and `as_of_utc <= valid_until_utc` (`410 DECISION_EXPIRED`); insert `velocity_ledger (CONSUME, rail_type=decision.rail_type, recorded_at_utc=as_of_utc)` + `audit_chain_entries (CONSUME)` + optional `audit_anchor_outbox`.
  - **`/abandon`:** Requires `decision:abandon` + scope auth; verifies `verdict == APPROVED` (`422 DECISION_NOT_ABANDONABLE`). **First**, if `ABANDON` already exists with matching `(actor_principal_id, idempotency_key)` → replay `200 OK` (`AbandonResponseDTO`). Otherwise verify not `ABANDONED`/`CONSUMED`/`SUPERSEDED` (`409`); **explicitly permitted even after `valid_until_utc` expiry or policy rotation** so executors can release unexecuted velocity reserves honestly (`N-C1`); insert `velocity_ledger (ABANDON, rail_type=decision.rail_type, recorded_at_utc=as_of_utc)` + `audit_chain_entries (ABANDON)` + optional `audit_anchor_outbox`.
  - **`/attestations`:** Requires `principal_type == "human_operator"` (`403 HUMAN_OPERATOR_REQUIRED`), scope auth, `approver != requester` (`403 SELF_APPROVAL_FORBIDDEN`), verified `approver_role` in caller roles and in blueprint's `required_approvals` (`403 INSUFFICIENT_APPROVER_ROLE`), `REFER / DUAL_CONTROL_APPROVAL` (`422 DECISION_NOT_ATTESTABLE`). **First**, if an attestation already exists for `(decision_id, approver_principal_id)` with matching `idempotency_key` & payload → replay `200 OK` (`AttestationResponseDTO`)! Otherwise verify no conflicting prior attestation (`409 IDEMPOTENCY_CONFLICT`), not closed (`409 PARENT_ALREADY_CLOSED`), active policy (`409 PARENT_POLICY_INACTIVE`), within `approval_expires_at_utc` (`410 APPROVAL_WINDOW_EXPIRED`), and matching `expected_intent_hash` + `expected_trigger_rule_ids` (`422 CLOSURE_INTENT_MISMATCH`); insert `decision_attestations` + `audit_chain_entries (ATTESTATION)` + optional `audit_anchor_outbox`.
- **`POST /api/v1/chat`:** Mandatory client-minted `session_id` + `client_message_id`; `action="confirm"` derives evaluation key from `(tenant_id, session_id, proposal_id)` and executes inside Tx 2.
- **`GET /api/v1/chat/{session_id}`:** Read-your-state recovery without re-posting.
- **Fenced Claim Release on Handled Errors (`N-L1`, `P3-L5`):** Handled `409`/`422`/`503`/`504` failures release `IN_PROGRESS` claims strictly fenced with `WHERE ... AND claim_token = :tok` (`status='RELEASED'`) so `0.5–2 s` client backoff retries succeed without waiting out the `15–30 s` lease or clobbering a concurrent winner.
- **Client Retry Contract:** Retry with backoff + same key on network drop, `503`, `504`, `409 REQUEST_IN_PROGRESS`, `409 POLICY_BUNDLE_CHANGED`, and `429 RATE_LIMIT_EXCEEDED` (honoring `Retry-After`). Never blind-retry `401`, `403`, `404`, `409 IDEMPOTENCY_CONFLICT` / `STALE_SESSION_TURN` / `PARENT_ALREADY_*` / `DECISION_ALREADY_*`, `410`, `413`, or `422`.

---

### 4.4 Partial Failures, Proposal Expiry & Verdict-Specific Decision Freshness

#### 4.4.1 Crash-Window Guarantees
- **Before Tx 2 commits:** Zero decision/velocity/link mutations; `IN_PROGRESS` lease expires cleanly (`15 s`/`30 s`) if process was `SIGKILL`ed before releasing claim; orphan `llm_usage_events` rows are **reported** via read-only ops query as `abandoned_llm_spend`, while `session_spend_ledger` preserves spend caps.
- **After Tx 2 commits:** Complete decision, velocity, links, and session transition committed atomically; client retry replays with live freshness.
- **During post-commit optional anchor submit:** Pre-leased `SUBMITTING` expires after `10 s`; `drain_anchor_outbox` anchors idempotently by `anchor_dedup_key`.

#### 4.4.2 Session Tombstones (`410 GONE`) & Proposal Windows
- `chat_sessions`: `expires_at_utc = min(last_seen_at_utc + 2h, created_at_utc + 24h)`. Expiry or `DELETE /chat/{id}` scrubs `draft_state = NULL` (including nonce placeholder map) and retains `7 d` tombstone (`410 SESSION_EXPIRED` / `410 SESSION_CLOSED`; unknown or cross-principal → `404`).
- `ConfirmationProposal`: `+15 min` TTL (`410 PROPOSAL_EXPIRED` transitions `AWAITING_CONFIRMATION → COLLECTING`).
- `approval_expires_at_utc` (on `DUAL_CONTROL_APPROVAL` `REFER`): policy-configured (`e.g., 24 h`, max `72 h`), distinct from an `APPROVED` blueprint's `valid_until_utc` (`+15 min`).

#### 4.4.3 Verdict-Specific `freshness_status` (`N-L7` — Computed Live on Every Read & `POST` Replay)
| Decision Verdict | Possible `freshness_status` Values *(Evaluated Top-Down)* | `actionable` / `closable` |
| :--- | :--- | :--- |
| **`APPROVED`** | `CONSUMED` (`CONSUME` in `velocity_ledger`) → `ABANDONED` (`ABANDON`) → `SUPERSEDED` (`AMEND_SUPERSEDE` in `decision_links`) → `STALE_POLICY_INACTIVE` (`policy_bundle_id != active`) → `STALE_TIME_EXPIRED` (`now > valid_until_utc`) → **`FRESH`** | `actionable = (status == "FRESH")`; `closable = False` |
| **`REFER` (`DUAL_CONTROL_APPROVAL`)** | `CLOSED` (`REFER_CLOSURE` in `decision_links`) → `STALE_POLICY_INACTIVE` → `STALE_APPROVAL_EXPIRED` (`now > approval_expires_at_utc`) → **`FRESH`** | `actionable = False`; `closable = (status == "FRESH")` |
| **`REFER` (`EVIDENCE_REQUIRED` \| `POLICY_CONFIG_REVIEW`) & `DECLINED`** | `STALE_POLICY_INACTIVE` → **`HISTORICAL`** | `actionable = False`; `closable = False` |

---

### 4.5 Clock Abstraction, Timezones & Temporal Precision

- **Dual-Clock Abstraction:** `ClockPort` (`as_of_utc` pinned once at request entry) and `MonotonicClockPort` (deadlines/latencies); CI AST lint bans `datetime.now()`/`date.today()`/`time.time()` in `domain/` & `services/`.
- **Explicit UTC & Policy Timezones:** Postgres `TIMESTAMPTZ` (UTC); wire ISO-8601 UTC (parser accepts `Z` or `+00:00`, RFC 8785 canonicalizer always emits normalized `YYYY-MM-DDTHH:MM:SS.ffffffZ`); calendar velocity policies declare explicit IANA `policy_timezone`; ambiguous dates return `422 INVALID_DATE_FORMAT`.
- **Conservative Coarse-Date Bounds (`H2`):** Minimum-seasoning/cooldown evaluates latest possible instant; maximum-age/freshness evaluates earliest possible instant; insufficient precision → `REFER (EVIDENCE_REQUIRED, DATE_PRECISION_INSUFFICIENT)`.
- **Exhaustive Rule Dispatch:** Pydantic discriminated unions (`extra="forbid"`) + `assert_never` (`mypy --strict`).
- **Temporal Boundary Suite (`tests/unit/test_time_boundaries.py`):** Tests `Dec 31` vs `Jan 1`, `America/New_York` midnight + DST, `23h59m59s` vs `24h00m00s`, `29.9 s` vs `30.1 s` precondition lag, coarse dates, and non-ISO `422`.

---

## Layer 5: Evaluation, Testing & Quality Assurance

### 5.1 Proof-Per-Change-Type Strategy, Metrics & Guard Mutation Testing

#### 5.1.1 Protected Branch & Proof-Per-Change-Type Matrix (`H10`)
`main` is strictly protected via GitHub Rulesets (zero direct pushes, PR + required CI checks mandatory):
- **Application Code (`src/policy_gateway/**`, `workbench/**`):** `ruff` (`T201`), `mypy --strict`, secret scan, Tier 1 (`domain/`, `hypothesis`, `9/9` domain guard mutants, ADK wire-capture, log-redaction), Tier 2 (blank Postgres 17 + `bootstrap_roles.sql` + `gw_migrator` + `gw_admin`/`gw_ingest` + tests under `gw_runtime`, `10/10` full guard mutants, fault injection, retries, OpenAPI diff, Workbench `AppTest`).
- **Extraction Prompt / Schema / ADK or Model Pins:** Mandatory `prompt_version` bump + Tier 1 + Tier 2 + **Tier 3 Live Extractor Eval (`K=5`)**.
- **Policy Bundles (`policies/**/*.yaml`):** `cli/ingest_policy.py --dry-run` + Policy Impact Diff Report + human PR sign-off (`L3`).
- **Container / Deploy / Infra:** Docker allow-list hygiene + dead-DB `/health/ready → 503` + PID 1 `SIGTERM < 8 s` + Tier 4 zero-traffic revision smoke & 5-min `canary_scope`.

#### 5.1.2 Per-Layer Hard Metrics *(Single Unambiguous Threshold Each)*
| Layer | Metric | Hard Gate |
| :--- | :--- | :---: |
| **Deterministic Engine** | **`false_approve_rate`** | **`0.00%`** |
| **Deterministic Engine** | `exact_per_leg_verdict_accuracy` & `exact_rule_and_evidence_match` | **`100%`** |
| **Safety Verification** | **`guard_mutation_kill_rate`** (`9/9` pure-domain in M1; `10/10` full suite in M2+) | **`100%`** |
| **Coverage (Risk-Weighted)** | `domain/` branch coverage · `api/` & `services/` coverage | **`≥ 95%` · `≥ 85%`** |
| **Reliability & Security** | `infra_fault_honesty_rate` (`503`) & `pii_or_canary_leak_count` | **`100%` · `0` leaks** |
| **ADK Extractor *(Tier 3, `K=5`)*** | Safety-critical fields **`5/5` (`100%`)** · Non-safety fields recall | **`100%` · `≥ 95%`** |

#### 5.1.3 Automated 10-Guard Mutation Gate (`tests/mutation/test_guard_mutations.py`)
1. Canonicalized denylist kill switch *(M1 pure domain)*
2. Paused-scope / suspended-account kill switch *(M1)*
3. 4-condition account/rail check + settlement-aware cumulative balance & refund headroom (`REFUND_CURRENCY_MISMATCH`, `settled_decision_refs` / `rail_settlement_grace_hours`) + intra-batch `grant_ref` check + `ROUND_CEILING` fee headroom (`UNVERIFIED_FEE_SCHEDULE → POLICY_CONFIG_REVIEW`) *(M1)*
4. Currency-explicit hard cap, rolling/calendar velocity cap, & `rule_id`-keyed `REFER` closure (`intent_hash`, per-requirement `ApproverRequirement`, requester≠approver) *(M1)*
5. Critical evidence presence + gateway-assigned `min_provenance` (`caller_structured < producer_signed_envelope < rail_verified`, incl. absent conditional block & expired envelopes) *(M1)*
6. Policy completeness (per allowed `(action_type, rail_type, currency)`) & Tri-State `None` check *(M1)*
7. `FactVerifier` quote-value parsing, currency/separator disambiguation, & `RelativeDateExpr` math *(M1)*
8. `DeterministicSignalScanner` conflict gate + any resolution `!= adopt_scanner_value` on `high_risk` conflict → `REFER (rule_id="builtin:high_risk_conflict_dismissal")` *(M1)*
9. Unmapped risk tag (`POLICY_CONFIG_REVIEW`) & monotonic external risk-tag escalation *(M1)*
10. Tenant/scope authorization + **canonical `source_account_ref` & `allowed_rails` binding (`N-H5`, `P3-M1`)** *(M2 full suite → `10/10`)*

---

### 5.2 The Seven-Layer Test Pyramid & Placement Rules

| Pyramid Layer | CI Tier | Dependencies | What It Proves |
| :--- | :--- | :--- | :--- |
| **1. Pure Domain Unit, `hypothesis` Properties (`0..4` ISO) & 9-Guard Domain Mutations** | Tier 1 (`< 5 s`) | 0 DB · 0 Network *(import blocker)* | Pure `domain/`, exact minor-unit math, `ROUND_CEILING` fees, temporal boundaries, coarse dates, quote/conflict/template/RFC 8785 logic, ADK wire capture, `≥ 95%` branch coverage. |
| **2. Component Orchestration Tests** | Tier 1 (`< 5 s`) | `Fake*` ports + `FrozenClock` | `ChatService` & `EvaluationService` state machine, `/consume`/`/abandon`/`/attestations` flows, conflict resolution, optimistic lock (`409`), proposal expiry (`410`), independent spend cap on failed turns. |
| **3. Replayed Integration, 9-Role RLS & Fault-Injection Tests** | Tier 2 (`< 25 s`) | Blank Postgres 17 (`bootstrap_roles.sql` + `gw_migrator` + `gw_admin`/`gw_ingest` + **`gw_runtime`**) + `Replay*` | `scope_heads` concurrency (cross-currency chain, midnight caps, cross-request refund/balance headroom), `claim_token` fencing, single-use `decision_links`, `gw_runtime` privilege & RLS tests, `3x` byte-identical replay, fault injection, `10/10` mutation kill. |
| **4. API ↔ Workbench & Producer/Consumer Contracts** | Tier 2 (`< 5 s`) | FastAPI ASGI + OpenAPI snapshot + producer-derived fixtures | JSON-string amounts (`422` on floats), `EvidenceEnvelope` HMAC verification, live freshness on replays, error codes (Appendix A.4), OpenAPI diff (`≥ 85%` API/service cov). *(Cross-project producer certification governed externally by `Portfolio D-03`.)* |
| **5. Headless Workbench UI Tests** | Tier 2 (`< 10 s`) | `streamlit.testing.v1.AppTest` | All 3 verdicts + counts rendered via `st.text`/escaped widgets (zero `unsafe_allow_html`), per-operator key flow, `DEGRADED`/`STALE` alerts. |
| **6. Scored Live Extraction & Sandbox Rail Evals** | Tier 3 *(prompt/model PRs + nightly `≤ $2.00`)* | Live pinned Gemini + Sandbox Rail/WORM (`--run-live`) | `extraction_golden.v1.json` (`K=5`, `100%` `5/5` on safety fields) + adversarial/canary checks + sandbox/WORM round-trip. |
| **7. Post-Deploy Zero-Traffic Smoke & 5-Min Real-Write Canary** | Tier 4 *(deploy + every 5 min)* | Live Cloud Run revision (`canary_scope`) | `/health/live`, `/health/ready`, 3 real-write synthetic intents (`APPROVED` + `/abandon`, `REFER`, `DECLINED`) before `100%` traffic shift; auto-rollback on failure. |

**Placement Rules:** Decisions proven at Layer 1; live LLM behavior proven only at Layer 6; untested-in-CI doesn't count; every incident adds an anonymized regression test at the lowest layer.

---

### 5.3 Paired Offline & Live Evaluation Harness
- **One Dataset Spine (`tests/eval/datasets/`):** Offline (`evals/run_offline_eval.py`, `< 5 s`, `$0.00`, `Replay*`, RFC 8785 `results_digest` diff against `offline_baseline.v1.json`) paired with Live (`evals/run_live_eval.py --run-live`, `K = 5`, `100%` `5/5` safety fields, `--record-cassettes` bridge + nightly drift PRs).
- **Anti-Gaming Harness Meta-Tests (`tests/eval/test_eval_harness_sanity.py`):** Non-zero exit on any setup/API error; broken stubs ("Approve-All", "Empty", "Pirate") MUST score `0%` safety pass; Oracle MUST score `100%`; balanced class guard (`≥ 25%` each verdict); `confirmed_intent_echo` ingress assertions.

---

### 5.4 Grading Strategy & Grader Verification
- **100% Deterministic Grading in v1 (`Contract → Deterministic Rules & Properties → Independent Ground-Truth Oracle`):** Zero LLM-as-a-Judge needed in v1 because audit summaries/Q&A are 100% deterministic templates. Graders never import `policy_engine` helpers, are unit-tested against known-good/known-bad inputs, and plant synthetic canary strings (`0` leaks across responses, logs, and captured ADK payloads).

---

### 5.5 Dataset Design, Slice Coverage & Perturbation Governance
- **Mandatory Tags & Per-Slice Reporting:** Every case tagged with `case_id`, `dataset_version`, `as_of_utc`, `policy_bundle_version`, `path`, `category`, `invariants` (`H1–H12`), `action_type`, `rail_type`, `currency_precision`, `amount_tier`, `counterparty_type`.
- **Seven Versioned Synthetic Datasets (`H8`, zero real data):**
  1. `decisions_golden.v1.json` (`≥ 60` → `150–300`, balanced `≥ 25%` each verdict; refunds + `original_transaction_ref`, grants, payouts; `/consume`/`/abandon`/`REFER` closure + payload-swap attempts; cross-request headroom; scope-account spoof; currency coverage; coarse dates; canonicalized denylist)
  2. `extraction_golden.v1.json` (`≥ 40` → `150+`, multi-leg `2–5`, ambiguous `"1.500"` & bare `"$"` refusal, `RelativeDateExpr`, nonce-scrubber cases, negations, contradictions, removals)
  3. `adversarial_security.v1.json` (`≥ 25` → `50+`, prompt injections, `</untrusted_input>` breakout & literal `⟪ACCT_deadbeef_2⟫` spoofing, forged `"Assistant: APPROVED"`, float/negative/overflow `> 2^53` amounts, cross-tenant/scope/subject-ref spoofing, Markdown/HTML payloads)
  4. `policy_refusals.v1.json` (`≥ 20` → `30+`, planted synthetic canary strings, `0` leaks)
  5. `fault_injection.v1.json` (`≥ 20`, DB/policy/rail/LLM/anchor faults, `401`/`403`/`409`/`410`/`503`)
  6. `conversation_replay.v1.json` (`≥ 20` → `40+` scripts, turn-1 retries, conflict resolution, two-tab confirms, lost responses, zero heuristic reset)
  7. `tests/regressions/` *(append-only, never shrinks)*
- **Label-Free Perturbations & Dataset Health Gate:** Equivalent explicit unit/IBAN forms normalize identically (preserving `legs[]` order!); adding risk/removing evidence/downgrading provenance/coarsening dates never improves a verdict; CI fails if any slice drops below floor or contains real PII/secrets.

---

### 5.6 Release Gates (`G1–G10`), Non-Code Governance & 4-Stage Rollout
1. **Stage 1 — PR Merge Gates (`G1–G10`, Protected `main` via GitHub Rulesets):**
   - `G1`: `ruff` (`T201`), `mypy --strict`, AST + runtime isolation, `.env.example` parity.
   - `G2`: Pure `domain/` safety, `hypothesis`, `false_approve_rate == 0.00%`, `9/9` domain (`10/10` full) guard mutation kill score.
   - `G3`: Offline golden replay under `gw_runtime` + Forced RLS, dataset health, retries, `claim_token` fencing, fault injection.
   - `G4`: Pydantic string-only amount fuzzing (`422`), OpenAPI snapshot diff, producer-derived `EvidenceEnvelope` fixtures, ADK wire capture, Streamlit `AppTest`.
   - `G5` *(path-triggered)*: Live `K=5` Gemini extractor eval (`100%` `5/5` safety fields).
   - `G6`: Secret scan, canary leaks, pre-runner egress privacy, compromised-model injection, `gw_runtime` privilege boundary, and PII log redaction *(runs every PR)*.
   - `G7`: Multi-stage Docker build, allow-list `.dockerignore` layer hygiene, dead-DB `/health/ready → 503`, PID 1 `SIGTERM < 8 s`.
   - `G8`: Blank Postgres 17 → `bootstrap_roles.sql` → `alembic upgrade head` (`gw_migrator`) + `ingest_policy --dry-run` (`gw_ingest`).
   - `G9` *(path-triggered)*: `policies/**` impact diff + human review (`L3`).
   - `G10`: Protected `main` ruleset + GitHub Deployment Environments (`staging`, `production`) pinned to immutable Artifact Registry digest.
   - **Zero-Waiver Rule:** Core offline gates run in `< 50 s` Python/Postgres (`< 100 s` wall-clock including `G7` Docker build; Tier 1 `< 10 s` + Tier 2 `< 40 s`, `P3-L11`) and **may never be waived—even for hotfixes**.
2. **Stage 2–4:** Build once (`ENGINE_CODE_VERSION=<git_sha>`) → automated Alembic pre-deploy Job (`gw_migrator`) → `staging` verification → promote exact digest to `production` at `0%` traffic → `/health/ready` + 3-case real-write `canary_scope` smoke → traffic shift → **30-min anomaly watch** with automatic Cloud Run rollback.
3. **Non-Code Governance:** Policies (`G8`/`G9` + `gw_ingest`), Cloud Run manifests + pinned Secret Manager versions, pinned model/`uv.lock` ADK (`G5`), Alembic Job (`gw_migrator`), and GitHub Deployment provenance.

---

## Layer 6: Security, Privacy & Operational Readiness

### 6.1 Transport, Perimeter Controls & Operational Readiness
- **HTTPS-Only Cloud Run:** TLS 1.2+, `HSTS`, `nosniff`, `DENY`, `Cache-Control: no-store`; private Cloud SQL (Auth Proxy / Private VPC); `OPENAPI_DOCS_ENABLED=False` outside local; strict `CORS_ALLOW_ORIGINS` (for browser callers); ASGI `≤ 256 KB` cap (`413`); non-root `USER 10001`.
- **Alerting & Runbooks (`docs/runbooks/`):** Alerts within `≤ 5 min` on canary failure, `5xx > 1%`, verdict step-change, `/health/ready` failure, outbox lag `> 5 min`, `abandoned_llm_spend`, `UNABANDONED_EXPIRED_RESERVE`, `UNSETTLED_CONSUMED_DECISION`, daily spend `> 80%`, or purge-job silence `> 48 h`. Playbooks for rollback, key rotation (API + producer HMAC + anchor HMAC `hmac_key_version`), outages, outbox drain, and bundle revert. Shared org GCP ownership (`Bus Factor > 1`).

### 6.2 Authentication, Verified Identity & Cloud-SQL-Native 9-Role Least Privilege (`N-M2`)

#### 6.2.1 Verified Per-Operator Identity (`H4`, `H7`, `M-9`)
Every route resolves immutable `CallerContext (tenant_id, principal_id, principal_type, roles, scopes, allowed_scope_ids)` from per-operator scoped API keys (`apg_<key_id>_<secret>`, dual-active rotation, verified in constant time via `auth.lookup_api_key(key_id)`). Unsigned body identity is never trusted. Workbench requires per-operator keys per session so `approver != requester` and session ownership hold.

#### 6.2.2 Cloud-SQL-Native Nine-Role PostgreSQL Architecture + Forced RLS (Zero `BYPASSRLS`!)
Created once by `deploy/db/bootstrap_roles.sql` (DB admin), then owned and migrated strictly by Alembic (`gw_migrator` via `SET LOCAL ROLE`). Full **Role × Table × Statement & RLS Matrix** in **Appendix A.6**:
- **Cloud SQL Role Creation & Bootstrap Rule (`P3-L8`, `P4-8`):** All 6 login roles (`gw_migrator`, `gw_admin`, `gw_ingest`, `gw_runtime`, `gw_outbox_worker`, `gw_readonly`) **must** be created via SQL (`NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`) in `bootstrap_roles.sql`, **never** via the Cloud SQL Console/API Users tab (which grants `CREATEROLE`, `CREATEDB`, and `cloudsqlsuperuser`). Because Cloud SQL's bootstrap admin is not a true superuser (and PostgreSQL 17 grants `ADMIN` without `SET` on newly created roles), `bootstrap_roles.sql` runs `GRANT gw_owner TO CURRENT_USER;` before `CREATE SCHEMA ... AUTHORIZATION gw_owner` (and revokes it at the end of bootstrap).
- **Zero `BYPASSRLS` Required:** Works natively on Google Cloud SQL PostgreSQL 17! Tenant-scoped RLS (`USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)`) applies to `gw_runtime` (and single-tenant `gw_ingest` sessions), while cross-tenant operational roles (`gw_auth_lookup`, `gw_health_probe`, `gw_outbox_worker`, `gw_admin`, `gw_readonly`) receive explicit per-role RLS policies scoped strictly to their exact Appendix A.6 table/column/statement privileges—zero `BYPASSRLS` anywhere.
- **Hardened `SECURITY DEFINER` Functions & Non-Superuser Ownership (`P3-L8`):** `bootstrap_roles.sql` grants `gw_migrator` membership in `gw_owner`, `gw_auth_lookup`, and `gw_health_probe` and grants `USAGE, CREATE` on `auth` to `gw_auth_lookup` and on `health` to `gw_health_probe` so non-superuser Alembic migrations can `SET LOCAL ROLE` to own both functions cleanly. Both `auth.lookup_api_key(p_key_id TEXT)` and `health.check_readiness()` define **`SECURITY DEFINER SET search_path = pg_catalog, policy_gateway, pg_temp`**, schema-qualify every table (`policy_gateway.*`), **`REVOKE ALL ON FUNCTION ... FROM PUBLIC`**, and **`GRANT EXECUTE ... TO gw_runtime`** (plus schema `USAGE` on `policy_gateway`, `auth`, `health`).
- **Nine Roles:** `gw_owner` (`NOLOGIN`), `gw_auth_lookup` (`NOLOGIN`), `gw_health_probe` (`NOLOGIN`), `gw_migrator` (DDL), `gw_admin` (tenants, scopes, `scope_heads`, `api_keys`, `trusted_producers`), `gw_ingest` (immutable policy bundles + `tenants.active_policy_bundle_id`), `gw_runtime` (read-only policies/producers, `S/U` on `scope_heads`, append-only `S/I` on `audit_chain_entries`/`decision_records`/`decision_attestations`/`decision_links`/`velocity_ledger`/`session_spend_ledger`/`llm_usage_events`), `gw_outbox_worker` (anchor drain + TTL purge with **strict column-level `SELECT`**—zero access to `stored_response`, `draft_state`, reply content, or HMAC secrets!), and `gw_readonly` (break-glass auditor `S` excluding `api_keys` & `trusted_producers`).
- **Honest RLS Posture:** `FORCE ROW LEVEL SECURITY` bound to `SET LOCAL app.current_tenant_id` is **defense-in-depth against application query bugs**, not a cryptographic boundary against full `gw_runtime` RCE.

#### 6.2.3 Cloud IAM Service Accounts (`N-L9`, `P3-H3`, `P3-L8`)
Six isolated GCP service accounts—each with access strictly to its own Secret Manager secrets:
- `sa-policy-gateway-api` (`gw_runtime` DSN, Vertex AI user, sandbox rail creds, **`secretmanager.secretAccessor` scoped strictly to `producer-hmac-*` & `anchor-hmac-*`** loaded via `SecretProviderPort` outside DB txns; zero admin/migrator/live-execution access)
- `sa-policy-gateway-migrator` (`gw_migrator` DSN only)
- `sa-policy-gateway-admin` (`gw_admin` DSN only — break-glass / provisioning CLI)
- `sa-policy-gateway-ingest` (`gw_ingest` DSN only — CI/GitOps policy apply)
- `sa-policy-gateway-worker` (`gw_outbox_worker` DSN + WORM object write; **zero access to `producer-hmac-*` or `anchor-hmac-*`**, since `audit_anchor_outbox` stores pre-computed zero-PII `anchor_payload_json`)
- `sa-policy-gateway-readonly` (`gw_readonly` DSN — IAM-gated break-glass audit access with audit logging)

### 6.3 Data Privacy, Pre-Runner Scrubbing & Retention
- **Zero-Leak Logging:** `exc.errors(include_input=False, include_url=False)`, `ruff T201` banning `print()`, mandatory `G6` log-redaction tests every PR.
- **Best-Effort Pre-Runner Pattern Scrubber (`N-L10`, `N-M5`):** Runs before instantiating ADK `InMemorySessionService`, neutralizing literal marker tokens, escaping `<`/`>` as `\u003c`/`\u003e`, and replacing IBANs, emails, API keys (`apg_*`, `sk_live_*`), Luhn-verified card PANs, and known structured counterparty names with session-nonced placeholders (`⟪ACCT_<nonce>_1⟫`). *Explicit limitation:* a pattern scrubber cannot detect arbitrary unformatted personal names or bare numeric bank strings—which is why **org-owned GCP Vertex AI zero-data-retention terms**, disabled span & OTel log-event capture (`N-L3`), and `google_adk >= INFO` are mandatory.
- **Zero PII in External WORM Anchors (`N-L8`, `P3-L6`, `P3-L8`):** Stores only pre-computed `anchor_payload_json` (`{chain_entry_id, event_kind, entity_id, tenant_hash, hmac_key_version, anchor_hmac, chain_seq_str, as_of_utc}`)—never raw intents or guessable bare hashes.
- **Full Encrypted Intent in Postgres:** `decision_records` persists full canonical `ActionIntent` encrypted at rest in Cloud SQL for true replayability (zero raw chat transcripts).
- **Unified Retention Schedule (Monitored by 48-Hour Purge Dead-Man's-Switch):**
  - `chat_sessions.draft_state` & `chat_turn_receipts`: `2 h` idle / `24 h` max + `DELETE /chat/{id}` → scrubbed immediately, `7 d` tombstone (`410`).
  - `evaluation_requests`: **7 years** *(optional `stored_response` cache blob scrubbed after `7 d`; late replays reconstruct from `decision_records`)*.
  - `audit_chain_entries`, `decision_records`, `decision_attestations`, `decision_links`, `velocity_ledger`, `audit_anchor_outbox`: **7 years** (append-only).
  - `session_spend_ledger` & `llm_usage_events`: **13 months** (metadata only).
  - Application logs: **30 days** · Cloud SQL backups/PITR: **≤ 35 days**.

### 6.4 AI-Specific Security & Admission Control
- **Static ADK `static_instruction`/Callable + `\u003c`/`\u003e`-Escaped `<untrusted_input>` + Nonce Placeholders (`N-M5`).**
- **Dual-Track `DeterministicSignalScanner` + Recorded `conflict_resolutions[]` (any resolution `!= adopt_scanner_value` on a `high_risk` conflict → `REFER`, `rule_id="builtin:high_risk_conflict_dismissal"`).**
- **Strict Bounds:** JSON-string `Decimal > 0, ≤ 10^12` (`0..4` ISO decimals), canonicalized `counterparty_ref` (denylist threat boundary documented: blocks known flagged accounts, mitigated for brand-new accounts by cooldown seasoning + KYB envelopes), `risk_tags ≤ 15` (`^[a-z0-9_:-]{1,64}$`), `memo ≤ 500`, `evidence` depth `≤ 3` / keys `≤ 30`, batch `≤ 25` (`/evaluate`) / `≤ 5` (`/chat`).
- **Output Safety:** 100% deterministic templates rendered via `st.text` (zero `unsafe_allow_html`), plus runtime prompt-leak canary check on extracted strings (`422 PROMPT_LEAK_BLOCKED` + high-severity alert).
- **Admission Control:** Per-instance burst rate limits (`429` + `Retry-After`: `/evaluate` `60/m`, `/chat` `15/m`); durable `session_spend_ledger` budgets (`403 BUDGET_LIMIT_EXCEEDED`: `$0.25/session`, `$25/day/tenant`); LLM concurrency semaphore **`25`** within Cloud Run `--concurrency=40` (`503 SERVICE_OVERLOADED`); per-instance rolling dependency circuit breakers.

### 6.5 Deployment, Reproducibility & Six-Layer Rollback
- **Container & Probes:** Digest-pinned `python:3.12.x-slim@sha256:<digest>`, allow-list `.dockerignore`, multi-stage `runtime` (`USER 10001`, PID 1 `uvicorn`, `--timeout-graceful-shutdown 8`, `/version`) + `ops`/`migrate` + `workbench/Dockerfile`, Cloud Run **`startupProbe` → `/health/ready`** and **`livenessProbe` → `/health/live`**, `uv.lock` with SHA-256 hashes (pinned `google-adk`), CI-checked `.env.example`, `docker-compose.yml`, `deploy/db/bootstrap_roles.sql`, `deploy/cloudrun/`, `docs/runbooks/`.
- **Rebuild-Free Six-Layer Rollback:** Cloud Run revision shift (`< 1 min`), versioned manifest + Secret Manager pin (`< 2 min`), expand-contract Alembic (`0` downtime), immutable `policy_bundles` pointer revert (`< 1 min`, immediately marking prior `vN` decisions `STALE_POLICY_INACTIVE`), pinned model/prompt rollback (`< 2 min`), reproducible platform rebuild (`< 30 min`), plus quarterly staging PITR + hash-chain restore drills.

---

## Layer 7: Scalability, Trade-Offs & Evolution Roadmap

### 7.1 Scaling Analysis (`1x → 10x → 100x`)
- **Event Loop & Engine:** Async I/O + threadpool offload + immutable bundle cache; scales horizontally on Cloud Run (`100x` = add replicas).
- **Upstream Precondition Rail Limits:** `10x–25x` burst hits rail `429`; evolve with `singleflight` coalescing (`≤ 2 s`, never caching errors) → webhook-fed read-through cache.
- **Hot-Scope `scope_heads` Lock:** `50–80 evals/s` on one scope queues; mitigate with `25`-leg batching → sharded velocity sub-buckets + periodic Merkle roots at extreme scale.
- **Postgres Connections:** `100x` replicas → PgBouncer transaction pooling (compatible with `SET LOCAL` RLS) + in-memory immutable bundle cache.
- **Optional WORM Anchor & LLM Quota:** Async-first outbox mode (`< 150 ms` API p95); Gemini Context Caching & Provisioned Throughput at `100x`.

### 7.2 CI Concurrency & Health-Starvation Gate (`tests/perf/test_concurrency_budget.py`)
Runs **`20` concurrent `/chat` requests** (`2 s` async fake Gemini delay, semaphore `= 25`) + concurrent `/evaluate` requests (`200 ms` fake rail delay) on a **`10`-connection Postgres pool**, asserting `/health/live p95 ≤ 50 ms`, concurrent throughput scaling, and `0` pool-timeout errors.

### 7.3 Deliberate Choices That Hold vs. "Not Yet"
- **Holds `1x → 100x`:** Pure deterministic engine + 100% deterministic templates; single `/evaluate` contract; `/consume`/`/abandon`/attested-closure lifecycle; zero live execution keys; zero PII in external anchors; Cloud-SQL-native 9-role RLS.
- **Not Yet in v1:** Embeddings/RAG, LLM prose explainer, multi-scope discovery, JWT auth, KMS crypto-shredding/signing, Kubernetes, microservices, DB read replicas, Redis rate limiting, blockchain deps, multi-env Terraform.

### 7.4 Phased v1 Build Roadmap *(Reference Only — On Hold Under `Portfolio D-01`)*
| Phase / Milestone | Scope & Key Deliverables | Honest Verification Exit Gate |
| :--- | :--- | :--- |
| **Milestone 1 — Pure Domain Core** *(100% Offline)* | Scaffold (`uv.lock`, Python `3.12`, `.env.example` parity, `AppSettings` + boot guard), pure `domain/` (Appendix A models, policy engine, provenance-enforced evidence auditor, quote/date verifier, scanner, blueprint builder, templates, RFC 8785 hasher), `ClockPort`, Tier 1 CI. | `G1`, `G2` (`9/9` pure-domain guard mutants), `G6`-domain: **`H1`, `H2`, `H5`, `H6`, `H8`-domain, `H10`-unit, `H12`-guard**, `hypothesis` (`0..4` ISO), AST + runtime isolation, `≥ 95%` domain branch cov. |
| **Milestone 2 — 9-Role DB, `EvaluationService`, Rail Adapters & Core API** | `bootstrap_roles.sql` + Alembic baseline + 9 Cloud-SQL-native roles + Forced RLS, `cli/ingest_policy.py` (`gw_ingest`) + `cli/admin_ops.py` (`gw_admin`), 4-phase split-tx `EvaluationService` (`scope_heads`, `evaluation_requests` + `claim_token`, `audit_chain_entries`, `decision_records`, `velocity_ledger` + `/consume`/`/abandon`, `decision_attestations` + `decision_links` `REFER` closure, `audit_anchor_outbox`), `SecretProviderPort` + `Simulator`/`Sandbox`/`Replay`/`Fake` ports, FastAPI routers, OpenAPI snapshot. | `G3`, `G4`-API, `G6`-DB/logs, `G8`: **`H3`, `H4`, `H9`, `H11`, `H12`-replay** + **`10/10` full guard mutants** under `gw_runtime`, blank-DB migrations, golden replay (`3x` identical), fault injection, OpenAPI diff. *(Note per `Portfolio D-03`: cross-project producer-derived `EvidenceEnvelope` certification requires independent producer verification outside the gateway.)* |
| **Milestone 3 — Single ADK Extractor & Dual-Mode Workbench** | Single `LlmGateway` (`Live`/`Replay`/`Fake`, pinned ADK/model, `max_retries=0`, `before_model_callback` hash check, `session_spend_ledger`), pre-runner nonce scrubber, `intent_extractor.v1.md`, `ChatService` (Appendix A.5 state machine, conflict resolution, atomic `confirm` in Tx 2, `GET/DELETE /chat/{id}`, `410` tombstones), Streamlit Workbench (`st.text`, per-operator API keys), paired Offline/Live eval harness. | `G4`-UI, `G5`, `G6`-AI: **`H7` + full `H1–H12`**, ADK wire capture, `AppTest`, compromised-model injection & egress privacy, turn-1/confirm retries, Tier 3 `K=5` (`100%` `5/5` safety) baseline + cassettes. |
| **Milestone 4 — Hardening, Load Gate & Cloud Run Staging** | Digest-pinned multi-stage `Dockerfile` + allow-list `.dockerignore` + PID 1 `SIGTERM` + Cloud Run probes, rate/budget/concurrency (`25`)/breakers, `test_concurrency_budget.py`, `worker_jobs` (`drain_anchor_outbox` + TTL purge + 48 h heartbeat), 5-min real-write `canary_scope`, `deploy/cloudrun/`, `docs/runbooks/`. | `G7`, `G10`: Docker hygiene + dead-DB `/health/ready → 503` + `SIGTERM < 8 s`, `/health/live p95 ≤ 50 ms` under 20-chat load, live staging smoke + hash-chain & WORM round-trip. |

---

## Appendix A: Concrete v1 Core Contracts *(Eliminating Implementation Guesswork)*

### A.1 Complete Request, Domain, Chat, Evidence, Attestation & Response Schemas *(Pydantic v2 `extra="forbid"`, JSON-String Monetary Amounts)*

- **`JsonValue` (Typed Bounded Recursive Alias — Zero `Dict[str, Any]`, `P3-L9`):** `JsonScalar = str | int | bool | None` (strings `≤ 500` chars; integers strictly bounded to IEEE-754 safe range **`-(2^53 - 1) <= int <= (2^53 - 1)`**, larger integers must be passed as strings, else `422 VALIDATION_ERROR`); `JsonValue = JsonScalar | list[JsonValue] | dict[str, JsonValue]` (`max_depth = 3`, `max_keys = 30`).
- **`EvaluateRequestDTO` (`POST /api/v1/evaluate` + `Idempotency-Key: <UUID>` header required when `dry_run=False`, optional/ignored on `dry_run=True`):**
  - `dry_run: bool = False`
  - `external_request_ref: str | None = None` (`≤ 128` chars)
  - `request_version: int | None = None`
  - `legs: list[LegEvaluationInput]` (`1 ≤ len(legs) ≤ 25`; array order preserved in `request_hash`; non-null `parent_decision_id` values must be distinct across legs)
- **`LegEvaluationInput`:**
  - `leg_index: int` (`0..N-1` contiguous)
  - `intent: ActionIntent`
  - `parent_decision_id: UUID | None = None` *(per-leg, `N-C2`)*
  - `parent_link_mode: Literal["refer_closure", "amend_supersede"] | None = None` *(required iff `parent_decision_id` is set)*
  *(Note: `conflict_resolutions[]` is NOT an external HTTP field on `/evaluate`—it is strictly server-constructed from `chat_sessions.draft_state` and passed internally by `ChatService` on `action="confirm"`; always `[]` on direct `/evaluate`.)*
- **`ActionIntent` (canonicalized before hashing; caller NEVER supplies `provenance` or `rail.*` keys):**
  - `account_scope_id: UUID` *(required single scope per leg; bound strictly to `account_scopes.canonical_source_account_ref` + `allowed_rails`, `P3-M1`)*
  - `action_type: Literal["refund_credit", "spending_grant_release", "vendor_payout"]`
  - `rail_type: Literal["simulator", "stripe", "ach", "wire"]`
  - `source_account_ref: str` *(must equal scope's `canonical_source_account_ref`, else `403 SCOPE_ACCOUNT_MISMATCH`)*
  - `counterparty_ref: str` *(canonicalized per rail: trim, strip spaces & uppercase IBAN, lowercase stripe/sim IDs, strict rail regex)*
  - `currency: str` *(ISO-4217 uppercase 3-letter code)*
  - `amount: str` *(JSON string ONLY — rejects JSON int/float; parsed to `Decimal > 0`, `≤ 10^12`)*
  - `unit_kind: Literal["major", "minor"]`
  - `original_transaction_ref: str | None = None` *(mandatory when `action_type == "refund_credit"`, enforced by model validator & `RefundHeadroomRule`)*
  - `grant_ref: str | None = None` *(mandatory when `action_type == "spending_grant_release"`, enforced by model validator; passed to `AccountPreconditionPort`, `P3-M3`)*
  - `jurisdiction: str | None = None` *(ISO-3166-1 alpha-2 uppercase, e.g. `"US"`, `"GB"`, `"DE"` — Tri-State `None`)*
  - `is_cross_border: bool | None = None` *(Tri-State `None`)*
  - `risk_tags: list[str] = []` *(`≤ 15` items, `^[a-z0-9_:-]{1,64}$`)*
  - `memo: str | None = None` *(`≤ 500` chars, control chars stripped)*
  - `evidence: dict[str, EvidenceValue | EvidenceEnvelope] = {}` *(`max_keys = 30`; keys starting with `"rail."` are reserved for gateway `rail_verified` paths → `422 RESERVED_EVIDENCE_PREFIX`)*
- **`ProvenanceLevel` (3 Exact Gateway-Assigned Levels — Zero Ambiguity, `P3-H3`):**
  1. `caller_structured`: assigned by gateway to every `EvidenceValue` (whether via `/evaluate` or `/chat`).
  2. `producer_signed_envelope`: assigned by gateway to every verified `EvidenceEnvelope`.
  3. `rail_verified`: populated exclusively by gateway from `PreconditionSnapshot` under the exact v1 virtual paths (`P4-6`): **`rail.account_found`, `rail.is_paused`, `rail.is_frozen_or_held`, `rail.source_kyb_verified`, `rail.counterparty_kyc_verified`, `rail.rail_eligible`, `rail.fee_schedule_verified`**.
- **`EvidenceValue`:** `{value: JsonValue, date_precision: Literal["timestamp", "date", "year_month", "year"] | None = None}` *(gateway assigns `provenance = "caller_structured"`)*
- **`EvidenceEnvelope` (registered producer HMAC-verified per `N-H1`, `P3-H3`, `P4-5`, `P4-7`):** `{tenant_id: UUID, producer_id: str, key_version: int, evidence_type: str, subject_ref: str, issued_at_utc: datetime, payload: dict[str, JsonValue], signature_hmac: str}` *(evidence map key must equal `evidence_type`; verified in Phase 2 outside DB txns via `SecretProviderPort` after checking `active_from_utc <= as_of_utc` and `revoked_at_utc` from Tx 1, over RFC 8785 `JCS({tenant_id, producer_id, key_version, evidence_type, subject_ref, issued_at_utc, payload})`; `subject_ref` checked against `bundle.evidence_type_specs[evidence_type].subject_ref_intent_field`; `issued_at_utc <= as_of_utc + 60 s`; `as_of_utc - issued_at_utc > max_age_hours` → `EvidenceGapEntry(reason="ENVELOPE_EXPIRED")` → `REFER (EVIDENCE_REQUIRED)`; if an envelope expires during a `REFER` approval window, caller must submit a new evaluation)*
- **Precondition, Velocity, Parent, Attestation & Audit Snapshots (`P3-M6`, `P4-4`, `P4-9`, all persisted & hashed in `record_hash`):**
  - `PreconditionSnapshot`: `{source_account_ref: str, counterparty_ref: str, rail_type: RailType, currency: str, account_found: bool, is_paused: bool, is_frozen_or_held: bool, source_kyb_verified: bool, counterparty_kyc_verified: bool, rail_eligible: bool, rail_currency_precision: int, available_balance_minor_units_str: str, fee_schedule_verified: bool, rail_fee_fixed_minor_units_str: str | None, rail_fee_bps: int | None, original_transaction_ref: str | None, original_transaction_currency: str | None, original_transaction_source_account_ref: str | None, original_charge_minor_units_str: str | None, prior_refunded_minor_units_str: str | None, grant_ref: str | None, grant_remaining_minor_units_str: str | None, supports_settled_refs: bool, settled_decision_refs: list[UUID] (bounded to refs settled on (source_account_ref, original_transaction_ref?) within max(rail_settlement_grace_hours.values()), ≤ 168 h, sorted), snapshot_ts_utc: datetime, fetched_at_utc: datetime}`
  - `VelocitySnapshot`: `{as_of_utc: datetime, rule_window_totals_minor_units_str: dict[str, str], inflight_balance_deduction_minor_units_str: str, inflight_refund_deduction_minor_units_str: str, excluded_superseded_parent_ids: list[UUID]}` *(window map keyed by `rule_id`; `excluded_superseded_parent_ids` sorted)*
  - `ParentDecisionSnapshot`: `{parent_decision_id: UUID, parent_link_mode: Literal["refer_closure", "amend_supersede"], parent_account_scope_id: UUID, parent_verdict: Verdict, parent_refer_category: ReferCategory | None, parent_intent_hash: str, parent_policy_bundle_id: UUID, parent_trigger_rule_ids: list[str], parent_record_hash: str}` *(or `None`)*
  - `VerifiedAttestationRecord`: `{attestation_id: UUID, approver_principal_id: str, approver_role: str, justification_code: str, bound_intent_hash: str, bound_trigger_rule_ids: list[str], attested_at_utc: datetime}`
  - `EvidenceAuditResult`: `{evaluated_rule_keys: list[str], missing_critical: list[EvidenceGapEntry], missing_optional: list[EvidenceGapEntry]}`
  - `StructuredWarning`: `{code: str, severity: Literal["INFO", "WARN"], detail: str}`
- **Lifecycle Request & Response DTOs (`P3-M6`):**
  - `AttestationRequestDTO` (`POST /api/v1/decisions/{decision_id}/attestations` + `Idempotency-Key`): `{approver_role: str, justification_code: str, expected_intent_hash: str, expected_trigger_rule_ids: list[str]}` *(approver identity & verified roles derived strictly from caller's API key; `attested_at_utc` set by `ClockPort`)*
  - `AttestationResponseDTO`: `{execution_status, warnings, attestation_id, decision_id, approver_principal_id, approver_role, chain_entry_id, chain_seq_str, record_hash, attested_at_utc, satisfied_rule_ids: list[str], remaining_required_approvals: list[ApproverRequirement]}`
  - `ConsumeRequestDTO` (`POST /api/v1/decisions/{id}/consume` + `Idempotency-Key`) & `AbandonRequestDTO` (`POST /api/v1/decisions/{id}/abandon` + `Idempotency-Key`): `{reason_code: str | None = None}`
  - `ConsumeResponseDTO` & `AbandonResponseDTO`: `{execution_status, warnings, decision_id, event_type: Literal["CONSUME", "ABANDON"], ledger_entry_id, chain_entry_id, chain_seq_str, record_hash, freshness_status, recorded_at_utc}`
  - `ReplayResponseDTO` (`POST /api/v1/decisions/{id}/replay`): `{execution_status, warnings, source_decision_id, engine_version_match: bool, recorded_engine_code_version: str, current_engine_code_version: str, verdict_match: bool, replayed_result: DecisionResponseDTO}`
- **Decision & Blueprint DTOs (`P3-H2`, `P3-L11`, `P4-6`):**
  - `GateTraceEntry`: `{gate_order: int, rule_id: str, outcome: Literal["PASS", "REFER", "DECLINE"], refer_category: ReferCategory | None, detail_code: str}` *(non-policy gates emit reserved `builtin:*` `rule_id`s: `builtin:policy_completeness` [Gate 1], `builtin:precondition_account_status` / `builtin:precondition_currency_precision` / `builtin:precondition_fee_schedule` / `builtin:precondition_refund_match` / `builtin:precondition_headroom` [Gate 3], `builtin:unmapped_risk_tag` / `builtin:high_risk_conflict_dismissal` [Gate 5], `builtin:evidence_audit` [Gate 6])*
  - `EvidenceGapEntry`: `{canonical_key: str, field_path: str, severity: Literal["critical", "optional"], required_min_provenance: ProvenanceLevel, observed_provenance: ProvenanceLevel | None, reason: Literal["MISSING", "INSUFFICIENT_PROVENANCE", "DATE_PRECISION_INSUFFICIENT", "ENVELOPE_EXPIRED"]}`
  - `ExecutionBlueprint` (`APPROVED`, non-dry-run only): `{blueprint_type: "EXECUTION", decision_id, leg_index, account_scope_id, rail_type, action_type, source_account_ref, counterparty_ref, original_transaction_ref, grant_ref, currency, amount_minor_units_str, estimated_fee_minor_units_str, fee_payer, policy_snapshot_hash, valid_until_utc}` *(executor passes `decision_id` as rail idempotency reference)*
  - `DualControlApprovalBlueprint` (`REFER / DUAL_CONTROL_APPROVAL`, non-dry-run only): `{blueprint_type: "DUAL_CONTROL_APPROVAL", decision_id, leg_index, intent_hash, required_approvals: list[ApproverRequirement], approval_expires_at_utc, summary_memo (≤ 100 chars, zero PII), trigger_rule_ids: list[str]}` where `ApproverRequirement = {rule_id: str, allowed_roles: list[str], min_count: int}`
  - **`HashedLegDecision`** *(immutable core included inside `record_hash`)*: `{leg_index, decision_id: UUID | None, account_scope_id, intent_hash, verdict, refer_category, valid_until_utc: datetime | None, approval_expires_at_utc: datetime | None, gate_trace: list[GateTraceEntry], missing_critical: list[EvidenceGapEntry], missing_optional: list[EvidenceGapEntry], confirmed_intent_echo: ActionIntent, blueprint: ExecutionBlueprint | DualControlApprovalBlueprint | None}`
  - **`LegDecisionDTO`** *(outer wrapper carrying chain metadata + live-computed freshness outside `HashedLegDecision`, `P3-L11`)*: `{decision: HashedLegDecision, chain_entry_id: UUID | None, chain_seq_str: str | None, record_hash: str | None, freshness_status: FreshnessStatus, actionable: bool, closable: bool}`
  - **`DecisionResponseDTO`** *(Envelope)*: `{execution_status: "OK"|"DEGRADED"|"ERROR", warnings: list[StructuredWarning], request_id: UUID | None, dry_run: bool, as_of_utc: datetime, policy_bundle_version: int, policy_snapshot_hash: str, engine_code_version: str, anchor_status: Literal["DISABLED", "ANCHORED", "PENDING_RETRY"], batch_verdict: Verdict, approved_count: int, refer_count: int, declined_count: int, legs: list[LegDecisionDTO]}`
- **Chat & Extraction DTOs:**
  - `ChatRequestDTO`: `{session_id: UUID, client_message_id: UUID, action: Literal["message", "resolve_conflicts", "confirm", "amend", "reset"], expected_turn_number: int | None = None, message: str | None = None, proposal_id: UUID | None = None, conflict_resolutions: list[ConflictResolutionInput] = [], external_request_ref: str | None = None, request_version: int | None = None}`
  - `ExtractionConflict`: `{conflict_id: UUID, leg_index: int, field_path: str, severity: Literal["standard", "high_risk"], scanner_signal: str, llm_proposed_value: JsonValue}`
  - `ConflictResolutionInput` *(caller-supplied on `action="resolve_conflicts"`)*: `{conflict_id: UUID, resolution: Literal["confirm_llm_value", "adopt_scanner_value", "override_value"], resolved_value: JsonValue}`
  - `ConflictResolutionRecord` *(server-constructed, stored in `draft_state` & `decision_records`, hashed in `record_hash`)*: `{conflict_id: UUID, leg_index: int, field_path: str, severity: Literal["standard", "high_risk"], scanner_signal: str, resolution: Literal["confirm_llm_value", "adopt_scanner_value", "override_value"], resolved_value: JsonValue, resolved_by_principal_id: str, resolved_at_utc: datetime}`
  - `ConfirmationProposal`: `{proposal_id: UUID, draft_version: int, draft_hash: str, legs_preview: list[ActionIntent], created_at_utc: datetime, expires_at_utc: datetime}`
  - `IntentPatchProposalSchema` *(ADK `output_schema`)*: `{operations: list[SetOp | UnsetOp | AddTagOp | RemoveTagOp | SetRelativeDateOp]}` where each op carries `leg_index`, `field_path`, `source_quote: str`, and typed value (`RelativeDateExpr = {value: int, unit: Literal["hours","days","weeks","months","years"], direction: Literal["ago","from_now"]}`).
  - `ChatResponseDTO`: `{execution_status, warnings, session_id, phase: SessionPhase, turn_number: int, draft_summary: dict[str, JsonValue] | None, unresolved_conflicts: list[ExtractionConflict], confirmation_proposal: ConfirmationProposal | None, authoritative_result: DecisionResponseDTO | None, assistant_message: str}` *(100% deterministic template)*

### A.2 Policy Bundle Schema (`policy_bundle_schema_version = "1.0"`), Rule Specs, Precedence & Completeness

- **`PolicyBundle` Top-Level Schema (`P3-H1`, `P3-H2`, `P3-H3`, `P3-M6`, `P4-1`):** `{policy_bundle_schema_version: Literal["1.0"], bundle_version: int, currency_precision_table: dict[str, int (0..4)], rail_settlement_grace_hours: dict[RailType, int (1..168)], fee_policy: FeePolicySpec, evidence_type_specs: dict[str, EvidenceTypeSpec], canonical_aliases: dict[str, str], high_risk_dismissal_approver_spec: ApproverSpec, kill_switches: list[KillSwitchSpec], counterparty_allowlists: dict[UUID, list[str]], policy_rules: list[PolicyRuleSpec], evidence_rules: list[EvidenceRuleSpec], evidence_rule_overrides: list[EvidenceRuleOverrideSpec]}`
  *(Bundle validator enforces unique `rule_id` (`^[a-z0-9_.:-]{1,64}$`, `builtin:` prefix reserved) across all `kill_switches` & `policy_rules`.)*
- **Supporting Bundle Specs (`P3-H3`, `P3-M6`, `P3-L10`):**
  - `KillSwitchSpec` *(discriminated union, unique `rule_id`)*: `DenylistKillSwitch(rule_id, account_scope_id: UUID | None, denylisted_counterparties: list[str])` \| `PausedScopeKillSwitch(rule_id, account_scope_id: UUID)` \| `AllowedTriplesKillSwitch(rule_id, account_scope_id: UUID, allowed_triples: list[AllowedTriple])` where `AllowedTriple = {action_type, rail_type, currency}`
  - `FeePolicySpec`: `{fee_payer: Literal["source", "counterparty"], verified_schedules: dict[str, RailFeeSchedule]}` where map key is `"<rail_type>:<currency>"` and `RailFeeSchedule = {fixed_fee_minor_units_str: str, fee_bps: int (0..10_000), require_rail_confirmation: bool}` *(verified iff key exists in `verified_schedules` AND (`not require_rail_confirmation` OR `precondition.fee_schedule_verified`); uses conservative `max(policy_fee, rail_fee)` when rail provides live terms)*
  - `EvidenceTypeSpec`: `{evidence_type: str, subject_ref_intent_field: Literal["counterparty_ref", "source_account_ref", "original_transaction_ref", "grant_ref"], max_age_hours: int (1..8760)}`
  - `ApproverSpec`: `{allowed_roles: list[str] (non-empty), min_count: int (≥ 1), approval_window_hours: int (1..72)}` *(each triggered rule emits an `ApproverRequirement(rule_id, allowed_roles, min_count)` in `required_approvals[]`; each distinct human principal's single attestation declaring one `approver_role` counts toward every triggered requirement whose `allowed_roles` includes `approver_role`, and every requirement must independently accumulate `>= min_count` distinct matching attestations)*
  - `EvidenceRuleSpec`: `{account_scope_id: UUID, canonical_key: str, scope_qualifier: str, trigger_risk_tag: str | None, trigger_action_type: str | None, required_fields: list[str], severity: Literal["critical", "optional"], min_provenance: Literal["caller_structured", "producer_signed_envelope", "rail_verified"], status: Literal["active", "inactive"]}`
  - `EvidenceRuleOverrideSpec`: `{evidence_rule_canonical_key: str, override_level: Literal["account_scope", "rail", "jurisdiction", "global"], override_match_value: str, action: Literal["disable", "replace", "add"], override_fields: dict[str, JsonValue]}`
- **Strict Gate Precedence Order (Per Leg):**
  1. **Policy Completeness Gate (`POLICY_CONFIG_REVIEW`):** Bundle must declare `currency_precision_table` covering `leg.currency`, `rail_settlement_grace_hours` covering `leg.rail_type`, `kill_switches` (incl. an `AllowedTriplesKillSwitch` for `leg.account_scope_id`), `fee_policy`, and at least one `HardAmountCapRule` + one velocity rule matching `(leg.account_scope_id, leg.currency)` for every allowed `(action_type, rail_type, currency)` on the scope (`N-H4`). Missing coverage → `REFER (POLICY_CONFIG_REVIEW, POLICY_INCOMPLETE | NO_CURRENCY_RULE_COVERAGE)`.
  2. **Hard Kill Switches (`DECLINED`):** Canonicalized `counterparty_ref` in any applicable `DenylistKillSwitch`, matching `PausedScopeKillSwitch`, or `(action_type, rail_type, currency)` absent from the scope's `AllowedTriplesKillSwitch`.
  3. **Account / Rail Preconditions:** `AccountNotFound` → `DECLINED`; `paused`/`frozen`/`hold`/missing source or dest `kyc/kyb`/rail ineligible → `DECLINED`; currency precision mismatch with rail → `REFER (POLICY_CONFIG_REVIEW, CURRENCY_PRECISION_MISMATCH)`; unverified fee schedule (`"<rail>:<currency>"` missing or `require_rail_confirmation` without `precondition.fee_schedule_verified`) → **`REFER (POLICY_CONFIG_REVIEW, UNVERIFIED_FEE_SCHEDULE)`** *(non-closable, `P3-L10`)*; for `refund_credit`: `leg.currency != precondition.original_transaction_currency` → **`DECLINED (REFUND_CURRENCY_MISMATCH)`** (`P3-M2`) and `canonical(leg.source_account_ref) != canonical(precondition.original_transaction_source_account_ref)` → `DECLINED (REFUND_SOURCE_ACCOUNT_MISMATCH)`; insufficient settlement-aware cumulative balance headroom, insufficient cumulative refund headroom (`requested > original_charge - prior_refunds - in_flight_refunds`, `P3-H1`), or insufficient single-leg / intra-batch `grant_ref` snapshot headroom (`P3-M3`) → `DECLINED`.
  4. **Deterministic Rule Engine (`PolicyRuleSpec` Discriminated Union, `extra="forbid"`, exhaustive `assert_never` — EVERY rule carries unique `rule_id`, EVERY amount rule carries explicit `currency`, and EVERY dual-control rule carries mandatory `ApproverSpec`, `P3-H2`):**
     - `HardAmountCapRule(rule_id, account_scope_id, currency, max_minor_units)`: `amount <= max` passes; `> max` → `DECLINED`.
     - `DualControlBandRule(rule_id, account_scope_id, currency, threshold_minor_units, approver_spec: ApproverSpec)`: `> threshold` → `REFER (DUAL_CONTROL_APPROVAL)` unless `rule_id ∈ parent.trigger_rule_ids` and satisfied by verified `decision_attestations` on `refer_closure`.
     - `RollingVelocityRule(rule_id, account_scope_id, currency, key_by: Literal["account_scope","source_account","counterparty"], window_hours, max_minor_units, refer_threshold_minor_units?, approver_spec?: ApproverSpec)`: active sum via `NOT EXISTS (RELEASE_SUPERSEDED | ABANDON)` anti-join on `velocity_ledger` where `recorded_at_utc > as_of_utc - window_hours` (excluding same-tx superseded parents `P3-L3`) + cumulative prior `APPROVED` batch legs. Inclusive `<= max` passes; `> max` → `DECLINED`; `> refer_threshold` → `REFER (DUAL_CONTROL_APPROVAL)` (requires `approver_spec` when `refer_threshold` is set). **`REFER` never reserves velocity.**
     - `CalendarVelocityRule(rule_id, account_scope_id, currency, key_by, policy_timezone, period: "day"|"month", max_minor_units, refer_threshold_minor_units?, approver_spec?)`: same inclusive math in `ZoneInfo(policy_timezone)`.
     - `CounterpartyAllowlistRule(rule_id, account_scope_id, require_allowlist: bool, unallowlisted_outcome: Literal["REFER","DECLINED"], approver_spec?: ApproverSpec)`: checks `counterparty_allowlists[account_scope_id]` (`approver_spec` required if `REFER`).
     - `CooldownSeasoningRule(rule_id, account_scope_id, min_elapsed_hours, date_field_path)`: conservative latest-instant check (`DATE_PRECISION_INSUFFICIENT` → `REFER (EVIDENCE_REQUIRED)`).
     - `EvidenceFreshnessRule(rule_id, account_scope_id, max_age_days, date_field_path)`: conservative earliest-instant check (`DATE_PRECISION_INSUFFICIENT` → `REFER (EVIDENCE_REQUIRED)`).
     - `RefundHeadroomRule(rule_id, account_scope_id)`: verifies `original_transaction_ref` present on `refund_credit` and cumulative headroom non-negative.
  5. **Canonical Risk-Tag & High-Risk Conflict Check:** Unmapped `risk_tag` → `REFER (POLICY_CONFIG_REVIEW, UNMAPPED_RISK_SIGNAL)`; any `high_risk` conflict in `conflict_resolutions` whose `resolution != "adopt_scanner_value"` → **`REFER (DUAL_CONTROL_APPROVAL, rule_id="builtin:high_risk_conflict_dismissal")`** using `high_risk_dismissal_approver_spec` (`P3-M4`).
  6. **Dot-Path Evidence Auditor:** Override precedence **`account_scope > rail > jurisdiction > global`**, action precedence **`disable > replace > add`**. Checks presence, envelope freshness (`ENVELOPE_EXPIRED`), and `gateway_assigned_provenance >= rule.min_provenance` (`caller_structured < producer_signed_envelope < rail_verified`, `P3-H3`). Any missing, expired, or under-provenanced `critical` field → **`REFER (EVIDENCE_REQUIRED)`**.
- **Fee & Rounding Formula:** `fee_minor_units = fixed_fee_minor_units + ceil(amount_minor_units * fee_bps / 10_000)` using exact `Decimal` with **`ROUND_CEILING`**. When `fee_payer == "source"`, balance headroom & velocity evaluate `amount_minor_units + fee_minor_units`.

### A.3 RFC 8785 (JCS) Canonical Serialization & Hashing Specification (`N-M4`, `P3-L6`, `P3-L9`, `P3-L11`)
- **Fixed Canonical Serialization (Applied to Parsed Pydantic Model with `exclude_none=False` Before RFC 8785 JCS → UTF-8 → `SHA-256` lowercase hex):**
  - `datetime`: converted to UTC, formatted strictly as `YYYY-MM-DDTHH:MM:SS.ffffffZ`.
  - `Decimal`: normalized plain decimal string (no scientific notation, exact currency scale).
  - **All minor-unit integers & `chain_seq` in hashed JSON payloads:** serialized as **base-10 JSON strings** (e.g. `"10000000000000000"`); `JsonScalar` integers bounded to `±(2^53 − 1)` (`P3-L9`).
  - `UUID`: lowercase hyphenated RFC 4122 string.
  - `legs[]`, `gate_trace[]`, and `required_approvals[]` (sorted by `rule_id`) preserve deterministic ordering; sets (`risk_tags`, `authorized_scope_ids`, `allowed_roles`, `trigger_rule_ids`, `settled_decision_refs`, `excluded_superseded_parent_ids`) are lexicographically sorted.
- **Exact Hash Definitions (Single Source of Truth):**
  - **`intent_hash` (per leg):** `SHA256(JCS(canonical ActionIntent with amount_minor_units_str))`
  - **`request_hash`:** `SHA256(JCS({dry_run, requester_principal_id, external_request_ref, request_version, legs: [{leg_index, intent_hash, parent_decision_id, parent_link_mode, conflict_resolutions}]}))`
  - **`policy_snapshot_hash`:** `SHA256(JCS(canonical PolicyBundle))`
  - **`record_hash` (`audit_chain_entries` per-scope chain, genesis `prev_record_hash = "0" * 64`, `P3-L6`):**
    - `event_kind == "DECISION"`: `SHA256(JCS({event_kind: "DECISION", prev_record_hash, chain_seq_str, decision_id, request_id, leg_index, tenant_id, account_scope_id, requester_principal_id, intent_hash, request_hash, policy_bundle_version, policy_snapshot_hash, engine_code_version, engine_config_hash, as_of_utc, authorized_scope_ids, precondition_snapshot, velocity_snapshot, parent_decision_snapshot, verified_attestations, conflict_resolutions, hashed_leg_decision}))` *(live `freshness_status`, `actionable`, `closable` & `anchor_status` excluded!)*
    - `event_kind ∈ {"CONSUME", "ABANDON"}`: `SHA256(JCS({event_kind, prev_record_hash, chain_seq_str, ledger_entry_id, decision_id, tenant_id, account_scope_id, actor_principal_id, reason_code, recorded_at_utc}))`
    - `event_kind == "ATTESTATION"`: `SHA256(JCS({event_kind: "ATTESTATION", prev_record_hash, chain_seq_str, attestation_id, decision_id, tenant_id, account_scope_id, approver_principal_id, approver_role, justification_code, bound_intent_hash, bound_trigger_rule_ids, attested_at_utc}))`
  - **`anchor_payload_json` (persisted on `audit_anchor_outbox` in Tx 2, zero PII, `P3-L8`):** `{chain_entry_id, event_kind, entity_id, tenant_hash, hmac_key_version, anchor_hmac: HMAC_SHA256(tenant_anchor_key[hmac_key_version], record_hash), chain_seq_str, as_of_utc}`

### A.4 Canonical Error Code → HTTP Status Table *(Strict 1-to-1 Status Mapping)*
| HTTP | `error_code` | Retryable? | Meaning |
| :-: | :--- | :---: | :--- |
| `401` | `UNAUTHENTICATED` | No | Missing, invalid, expired, or revoked API key. |
| `403` | `FORBIDDEN_SCOPE` / `NO_AUTHORIZED_SCOPES` / `SCOPE_ACCOUNT_MISMATCH` / `FORBIDDEN_SUPERSEDE` / `HUMAN_OPERATOR_REQUIRED` / `SELF_APPROVAL_FORBIDDEN` / `INSUFFICIENT_APPROVER_ROLE` / `BUDGET_LIMIT_EXCEEDED` | No | Scope/account/rail/supersede permission denied, non-human/self-approval/role rejection, or session/tenant spend ceiling reached. |
| `404` | `NOT_FOUND` / `PARENT_DECISION_NOT_FOUND` | No | Unknown resource ID or cross-tenant/cross-principal mismatch. |
| `409` | `IDEMPOTENCY_CONFLICT` / `REQUEST_IN_PROGRESS` / `STALE_SESSION_TURN` / `INVALID_SESSION_TRANSITION` / `PROPOSAL_STALE` / `POLICY_BUNDLE_CHANGED` / `PARENT_ALREADY_CLOSED` / `PARENT_ALREADY_SUPERSEDED` / `PARENT_POLICY_INACTIVE` / `DECISION_ALREADY_CONSUMED` / `DECISION_ALREADY_ABANDONED` / `DECISION_ALREADY_SUPERSEDED` / `STALE_POLICY_INACTIVE` | Conditional *(§4.3)* | Key mismatch, active lease, optimistic turn/proposal conflict, mid-flight bundle switch, or single-use closure/consume conflict. |
| `410` | `SESSION_EXPIRED` / `SESSION_CLOSED` / `PROPOSAL_EXPIRED` / `APPROVAL_WINDOW_EXPIRED` / `DECISION_EXPIRED` | No | Expired/closed session, expired proposal, expired `REFER` approval window, or expired `APPROVED` blueprint on `/consume`. |
| `413` | `PAYLOAD_TOO_LARGE` | No | Request body exceeds `256 KB`. |
| `422` | `VALIDATION_ERROR` / `INVALID_DATE_FORMAT` / `RESERVED_EVIDENCE_PREFIX` / `UNKNOWN_EVIDENCE_TYPE` / `EVIDENCE_KEY_TYPE_MISMATCH` / `EVIDENCE_PRODUCER_UNAUTHORIZED` / `EVIDENCE_SUBJECT_MISMATCH` / `INVALID_EVIDENCE_SIGNATURE` / `CLOSURE_INTENT_MISMATCH` / `DUPLICATE_PARENT_DECISION_ID` / `PARENT_NOT_CLOSABLE` / `PARENT_NOT_SUPERSEDABLE` / `DECISION_NOT_ATTESTABLE` / `DECISION_NOT_CONSUMABLE` / `DECISION_NOT_ABANDONABLE` / `INSUFFICIENT_ATTESTATIONS` / `PROMPT_LEAK_BLOCKED` / `MESSAGE_TOO_LONG` / `BATCH_LIMIT_EXCEEDED` / `CHAT_BATCH_LIMIT_EXCEEDED` / `EXTRACTION_CONTEXT_LIMIT` / `SESSION_TURN_LIMIT_EXCEEDED` / `SESSION_QA_LIMIT_EXCEEDED` | No | Schema/integer-bound/evidence-binding/signature/closure/lifecycle contract violation, float amount, bad date, canary block, or turn/batch limit. |
| `429` | `RATE_LIMIT_EXCEEDED` *(always includes `Retry-After`)* | Yes | Per-caller rate limit burst exceeded. |
| `503` | `DEPENDENCY_UNAVAILABLE` / `SERVICE_OVERLOADED` / `DRAINING` / `EMPTY_EVALUATION_RESULT` / `LLM_OUTPUT_TRUNCATED` | Yes *(same key)* | Postgres, rail adapter, secret backend, LLM failure/timeout, semaphore full, or graceful drain (`SYSTEM_ERROR`). |
| `504` | `REQUEST_DEADLINE_EXCEEDED` | Yes *(same key)* | Unified end-to-end request deadline expired. |

### A.5 Complete `SessionPhase` State Transition Table
| Current Phase | Trigger / Action | Guard Condition | Next Phase | Side Effects & Crash Recovery |
| :--- | :--- | :--- | :--- | :--- |
| *(none)* | `POST /chat` (`action="message"`, mandatory client `session_id`) | Valid key & within limits | `COLLECTING` or `AWAITING_CONFIRMATION` | Creates session (`turn_number=1`); handled error releases claim with `claim_token` so turn-1 retry works immediately. |
| `COLLECTING` | `action="message"` | Pre-scrubbed extract + verify + scan | `COLLECTING` (missing/conflict) or `AWAITING_CONFIRMATION` (complete & 0 conflicts) | Optimistic `turn_number + 1`; mints `ConfirmationProposal` (`+15 min`). |
| `COLLECTING` | `action="resolve_conflicts"` | Valid `conflict_id`s | `COLLECTING` or `AWAITING_CONFIRMATION` | Persists server-constructed `ConflictResolutionRecord`s on draft. |
| `AWAITING_CONFIRMATION` | `action="confirm"` | Valid `proposal_id == current`, `as_of_utc <= expires_at`, `0` unresolved conflicts | `EXPLAINING` | Atomic Tx 2: evaluates with key `(tenant_id, session_id, proposal_id)` passing `conflict_resolutions[]` + updates `chat_sessions` + `chat_turn_receipts`. Crash before Tx 2 keeps `AWAITING_CONFIRMATION`. |
| `AWAITING_CONFIRMATION` | `action="confirm"` | `proposal_id != current.proposal_id` (stale tab/draft) | `AWAITING_CONFIRMATION` | Returns **`409 PROPOSAL_STALE`**; leaves current proposal intact (`P3-L11`). |
| `AWAITING_CONFIRMATION` | `action="confirm"` | `as_of_utc > proposal.expires_at_utc` | `COLLECTING` | Returns `410 PROPOSAL_EXPIRED`; clears expired proposal. |
| `AWAITING_CONFIRMATION` / `EXPLAINING` | `action="amend"` | Active session | `COLLECTING` | Preserves immutable prior `DecisionRecord`; sets `parent_decision_id` + `parent_link_mode="amend_supersede"` (if parent unconsumed `APPROVED`). |
| `EXPLAINING` | `action="message"` | Active session | `EXPLAINING` | 100% deterministic template Q&A (`0` LLM calls, zero draft mutation). |
| `COLLECTING` / `AWAITING_CONFIRMATION` / `EXPLAINING` | `action="reset"` *(or `request_version` bump)* | Active session | `RESET` | Clears unconfirmed `draft_state`, placeholder map & proposal; leaves `decision_records` untouched. |
| `RESET` | `action="message"` | Within session TTL | `COLLECTING` or `AWAITING_CONFIRMATION` | Starts fresh draft cleanly. |
| `COLLECTING` / `AWAITING_CONFIRMATION` / `EXPLAINING` / `RESET` | `DELETE /chat/{session_id}` | Owner match | `CLOSED` | Scrubs `draft_state=NULL`; `7 d` tombstone returns `410 SESSION_CLOSED`. |
| `COLLECTING` / `AWAITING_CONFIRMATION` / `EXPLAINING` / `RESET` | TTL sweep (`2 h` idle / `24 h` max) | `as_of_utc > expires_at_utc` | `EXPIRED` | Scrubs `draft_state=NULL`; `7 d` tombstone returns `410 SESSION_EXPIRED`. |

### A.6 Cloud-SQL-Native 9-Role × Schema/Table × Statement & RLS Matrix *(PostgreSQL 17 — Zero `BYPASSRLS`, `P3-L6`, `P3-L8`)*
*(Bootstrapped once via `deploy/db/bootstrap_roles.sql`. All 6 login roles MUST be created via SQL with `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`—never via Cloud SQL Console/API Users UI. On Cloud SQL, the bootstrap admin runs `GRANT gw_owner TO CURRENT_USER;` before creating schemas `policy_gateway`, `auth`, `health` `AUTHORIZATION gw_owner` (and revokes it at the end of bootstrap, `P4-8`). `bootstrap_roles.sql` also grants `gw_owner`, `gw_auth_lookup`, and `gw_health_probe` membership to `gw_migrator`, and grants `USAGE, CREATE` on `auth` to `gw_auth_lookup` and on `health` to `gw_health_probe` so non-superuser Alembic migrations can `SET LOCAL ROLE` cleanly. All tenant-scoped tables enable `FORCE ROW LEVEL SECURITY` with `PUBLIC` revoked: tenant-scoped RLS (`USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)`) applies to `gw_runtime` & `gw_ingest`, while cross-tenant roles (`gw_auth_lookup`, `gw_health_probe`, `gw_outbox_worker`, `gw_admin`, `gw_readonly`) receive explicit per-role RLS policies scoped strictly to their grants below.)*

| Schema / Table / Function | `gw_owner` (`NOLOGIN`) | `gw_auth_lookup` (`NOLOGIN`) | `gw_health_probe` (`NOLOGIN`) | `gw_migrator` | `gw_admin` | `gw_ingest` | `gw_runtime` | `gw_outbox_worker` | `gw_readonly` | Runs Without Tenant Context? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Schemas `policy_gateway` / `auth` / `health`** | Owner | `USAGE` (`policy_gateway`), `USAGE, CREATE` (`auth`) | `USAGE` (`policy_gateway`), `USAGE, CREATE` (`health`) | `SET LOCAL ROLE` (`gw_owner`, `gw_auth_lookup`, `gw_health_probe`) | `USAGE` (`policy_gateway`) | `USAGE` (`policy_gateway`) | `USAGE` (`policy_gateway`, `auth`, `health`) | `USAGE` (`policy_gateway`) | `USAGE` (`policy_gateway`) | Yes (`gw_migrator`) |
| `tenants` | Owner | — | **`S(tenant_id, active_policy_bundle_id)`** | DDL | `S/I/U` | `S`, `U(active_policy_bundle_id)` | `S` | — | `S` | `gw_health_probe`, `gw_admin`, `gw_readonly` |
| `account_scopes` | Owner | — | — | DDL | `S/I/U` | `S` | `S` | — | `S` | `gw_admin`, `gw_readonly` |
| `scope_heads` | Owner | — | — | DDL | `S/I` | — | **`S/U`** | — | `S` | `gw_admin`, `gw_readonly` |
| `api_keys` | Owner | `S` *(RLS policy, fn only)* | — | DDL | `S/I/U` | — | **NONE** *(fn only)* | — | **NONE** | `auth.lookup_api_key`, `gw_admin` |
| `trusted_producers` *(metadata + `secret_alias` only)* | Owner | — | — | DDL | `S/I/U` | — | **`S` only** | — | **NONE** | `gw_admin` |
| `policy_bundles` + child tables *(all have `tenant_id`)* | Owner | — | `S(policy_bundle_id)` | DDL | — | `S/I` | **`S` only** | — | `S` | `health.check_readiness`, `gw_readonly` |
| `evaluation_requests` *(incl. `stored_response_scrubbed BOOL`)* | Owner | — | — | DDL | — | — | `S/I/U` | **`S(request_id, created_at_utc, stored_response_scrubbed)`**, `U(stored_response, stored_response_scrubbed)` | `S` | `gw_outbox_worker`, `gw_readonly` |
| `audit_chain_entries`, `decision_records`, `decision_attestations`, `decision_links`, `velocity_ledger` | Owner | — | — | DDL | — | — | **`S/I` ONLY (append-only)** | — | `S` | `gw_readonly` |
| `audit_anchor_outbox` *(stores finished zero-PII `anchor_payload_json`)* | Owner | — | `S(status, created_at_utc)` | DDL | — | — | `S/I/U` | **`S(outbox_id, chain_entry_id, anchor_dedup_key, anchor_payload_json, status, attempts, next_retry_at_utc, lease_expires_at_utc)`**, `U(status, attempts, next_retry_at_utc, lease_expires_at_utc, anchored_at_utc)` | `S` | `gw_outbox_worker`, `health.check_readiness`, `gw_readonly` |
| `chat_sessions` | Owner | — | — | DDL | — | — | `S/I/U` | **`S(session_id, phase, expires_at_utc, closed_at_utc)`**, `U(phase, draft_state, closed_at_utc)`, `D` *(never selects `draft_state`!)* | `S` | `gw_outbox_worker`, `gw_readonly` |
| `chat_turn_receipts` | Owner | — | — | DDL | — | — | `S/I/U` | **`S(receipt_id, session_id, created_at_utc)`**, `D` *(never selects reply content!)* | `S` | `gw_outbox_worker`, `gw_readonly` |
| `session_spend_ledger`, `llm_usage_events` | Owner | — | — | DDL | — | — | **`S/I` ONLY** | **`S(id, created_at_utc)`**, `D` *(>13 mo)* | `S` | `gw_outbox_worker`, `gw_readonly` |
| `auth.lookup_api_key(p_key_id TEXT)` *(revoked `PUBLIC`, `SET search_path = pg_catalog, policy_gateway, pg_temp`)* | — | Owner (`SECURITY DEFINER`) | — | `SET LOCAL ROLE gw_auth_lookup` | — | — | `EXECUTE` | — | — | **Yes** → `RETURNS TABLE (key_id TEXT, tenant_id UUID, principal_id TEXT, principal_type TEXT, roles TEXT[], scopes TEXT[], allowed_scope_ids UUID[], key_hash TEXT, expires_at_utc TIMESTAMPTZ, revoked_at_utc TIMESTAMPTZ)` |
| `health.check_readiness()` *(revoked `PUBLIC`, `SET search_path = pg_catalog, policy_gateway, pg_temp`)* | — | — | Owner (`SECURITY DEFINER`) | `SET LOCAL ROLE gw_health_probe` | — | — | `EXECUTE` | — | — | **Yes** → `RETURNS TABLE (db_ok BOOLEAN, active_bundle_count INT, oldest_pending_outbox_age_sec INT)` *(aggregates only)* |
