# Architecture Specification Audit Trail (`v1.0 → v1.4 GO`)

> **Final Verdict:** **`GO`** on **v1.4** (`17 December 2026`, read-only AI review by Claude)  
> **Locked Audited Hashes (SHA-256):**
> - [`SYSTEM_DESIGN.md`](../../SYSTEM_DESIGN.md) — `2d25344d9128f319ae967cde70de03e1011e0c37dda445a88104c66864321ab2`
> - [`Project_Worksheet.md`](../../Project_Worksheet.md) — `e0bca2eb9bd0c7e513931f9b62b28abe3e61b88b48b3c59cbaff3995b01be3ab`

Before writing any application code, the specification (drafted with Gemini) went through **five read-only adversarial review passes by Claude (an AI model)** on `17 December 2026`: **four full reads** (`v1.0–v1.3`) and a **final targeted check** of the edited blocks (`v1.4`). Nothing was executed; PostgreSQL 17, Google Cloud SQL, Google ADK, and Gemini API behavior was verified against official documentation.

> **Historical Line-Number Note:** Passes 1–4 cite line numbers valid only for their respective audited revisions (`v1.0–v1.3`, not committed separately); clicking their `SYSTEM_DESIGN.md` / `Project_Worksheet.md` links opens the locked `v1.4` files currently in this repository.

---

## Audit Progression Scorecard

| Pass | Spec Rev | Audit Report | Earlier Findings | New Findings | Verdict |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **1** | `v1.0` | [SPEC_AUDIT_2026-12-17.md](./SPEC_AUDIT_2026-12-17.md) | — | 40 (`3` Critical, `10` High, `15` Medium, `12` Low) | `CONDITIONAL GO` |
| **2** | `v1.1` | [SPEC_AUDIT_2026-12-17_v1.1.md](./SPEC_AUDIT_2026-12-17_v1.1.md) | 35 closed, 5 partial | 22 (`2` Critical, `5` High, `5` Medium, `10` Low) | `CONDITIONAL GO` |
| **3** | `v1.2` | [SPEC_AUDIT_2026-12-17_v1.2.md](./SPEC_AUDIT_2026-12-17_v1.2.md) | 21 closed, 1 partial | 20 (`0` Critical, `3` High, `6` Medium, `11` Low) | `CONDITIONAL GO` |
| **4** | `v1.3` | [SPEC_AUDIT_2026-12-17_v1.3.md](./SPEC_AUDIT_2026-12-17_v1.3.md) | 18 closed, 2 partial | 9 (`2` Blocking, `7` Non-blocking) | `CONDITIONAL GO` |
| **5** | **`v1.4`** | [**SPEC_AUDIT_2026-12-17_v1.4.md**](./SPEC_AUDIT_2026-12-17_v1.4.md) | **10 closed (100%)** | **0 blockers** *(3 non-blocking notes)* | **`GO`** |

---

## Representative Failure Classes Caught Before Coding

1. **Velocity Cap 15-Minute Expiry Bypass & Post-`/consume` Settlement Race (`N-C1`, `P3-H1`, `P4-1`, `P4-2`):** Eliminated expired-reserve velocity resets via explicit `/consume` & `/abandon` lifecycle, per-row `rail_type` settlement grace windows (`≥ 1 h`) + rail `settled_decision_refs`, and a `+60 s` unconsumed headroom margin eliminating clock/lock boundary races.
2. **Child Payload Swap & Unapproved Sibling-Rule Discharge on `REFER` Closure (`GW-C-2`, `N-C2`, `P3-H2`, `P3-M5`):** Enforced per-leg RFC 8785 `intent_hash` equality, unique bundle `rule_id`s, authenticated per-operator human attestations, single-use `decision_links` written strictly on `APPROVED`, and complete dual-control listing on fresh `REFER`s.
3. **PostgreSQL 17 / Cloud SQL Forced RLS & Non-Superuser Migration Pitfalls (`GW-C-3`, `GW-H-7`, `N-M2`, `P3-L8`, `P4-8`):** Replaced `BYPASSRLS` (unverified on Cloud SQL) with explicit per-role RLS policies, pinned `search_path = pg_catalog, policy_gateway, pg_temp` with `PUBLIC` revoked, added `GRANT gw_owner TO CURRENT_USER;` for Cloud SQL bootstrap, isolated `gw_outbox_worker` to column-level `SELECT` via `stored_response_scrubbed`, and unified per-scope hash chaining in `audit_chain_entries`.
4. **LLM / ADK Boundary Hardening (`GW-H-5`, `GW-M-4`, `GW-M-5`, `GW-M-6`, `N-M5`, `P3-M4`):** Removed embeddings and LLM prose from v1 completely, switched to pre-runner session-nonced scrubbing (`⟪ACCT_<8hex>_1⟫`) + `\u003c`/`\u003e` delimiter escaping, disabled both ADK span & OTel content capture, enforced `before_model_callback` final-prompt hash verification, and closed the `override_value` high-risk scanner bypass.
5. **RFC 8785 Precision & Evidence Provenance Spoofing (`N-H1`, `N-M4`, `P3-H3`, `P3-L9`):** Serialized all minor-unit integers & `chain_seq` as base-10 JSON strings, bounded `JsonScalar` integers to `±(2^53 − 1)`, enforced gateway-only 3-level provenance (`caller_structured < producer_signed_envelope < rail_verified`), and moved Secret Manager HMAC verification into Phase 2 with zero DB connections held.

---

## Verify Hash Provenance Locally

```bash
sha256sum SYSTEM_DESIGN.md Project_Worksheet.md
```

Compare against the exact locked digests recorded in [SPEC_AUDIT_2026-12-17_v1.4.md](./SPEC_AUDIT_2026-12-17_v1.4.md).
