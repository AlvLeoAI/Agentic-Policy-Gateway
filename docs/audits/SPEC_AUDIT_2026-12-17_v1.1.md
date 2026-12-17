# Spec re-audit: `agentic-policy-gateway` v1.1

**17 December 2026 · Read-only re-audit of the Audit Remediation Revision (v1.1) · Follows [SPEC_AUDIT_2026-12-17.md](SPEC_AUDIT_2026-12-17.md)**

This report supersedes the statuses in the first audit. The first audit stays as the record of v1.0; its line numbers refer to v1.0 only.

## Verdict

**CONDITIONAL GO (fix blockers first).**

v1.1 closes 35 of the 40 earlier findings and partly closes the other 5. None is fully open. The new velocity ledger and REFER-closure mechanisms introduce 2 critical and 5 high findings, so the spec is not ready to be called "Locked". Under Portfolio D-01 implementation stays on hold regardless; this verdict covers the spec only.

## Scope, method and limits

- **Audited files.** [SYSTEM_DESIGN.md](../../SYSTEM_DESIGN.md) (1,274 lines) and [Project_Worksheet.md](../../Project_Worksheet.md) (111 lines), both read in full.
- **Audited revisions (SHA-256).** The line numbers below are valid only for these revisions.
  - `SYSTEM_DESIGN.md` · `b0bbd8729274748a67fbfdb6ffd4c6296fbea2e6d928daaf70ddbf7a7db50367`
  - `Project_Worksheet.md` · `38c7f3afe7d003451fc9e5f584920497e5b63de1faa71e6bd978341c24e9231c`
- **Read-only.** Neither spec file was changed by the audit; both hashes were re-checked afterwards.
- **Not executed.** No code or database exists for this project, so nothing was run. The PostgreSQL points rest on the PostgreSQL 17 documentation.
- **ADK.** Checked on 17 December 2026 against `google/adk-python` main, not against a pinned version. The spec's v1.1 ADK claims hold there: `before_model_callback` sees the final system instruction including the identity sentence, `static_instruction` is not templated, and `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false` disables span content.
- **Cloud SQL.** Whether a `BYPASSRLS` role can be created there is not stated on the Cloud SQL users-and-roles page as read on this date.
- **Worksheet.** It repeats the design's mechanisms with no numeric drift, so every finding below applies to it too.
- **Counts.** Earlier findings: 35 closed, 5 partially closed, 0 open. Remaining or new: 2 critical, 5 high, 5 medium, 10 low.

**Reading the IDs.** Earlier findings keep their `GW-` IDs from the first audit. Findings raised here are `N-C` (critical), `N-H` (high), `N-M` (medium) and `N-L` (low). The spec's own hard invariants are `H1`–`H12`, with no prefix and no hyphen. Plain numbers are line numbers in SYSTEM_DESIGN.md v1.1; `WS` is Project_Worksheet.md.

## Where the new findings come from

Five of the new findings trace back to fixes proposed in the first audit that were worded too tersely. v1.1 followed that wording, and the gap came with it.

| First-audit fix | What it left unsaid | Result in v1.1 |
|---|---|---|
| GW-H-1: "Expiry releases at `valid_until_utc`" | What happens to an approval that was executed | N-C1 |
| GW-C-2: attestations "bound to the parent's `request_hash`" | That the child must ask for the same thing as the parent | N-C2 |
| GW-H-6: an envelope with a "digest" that the gateway verifies | That a digest is not a signature | N-H1 |
| GW-H-7: a NOLOGIN role "with BYPASSRLS" | Who may create such a role, and whether the target platform allows it | N-M2 |
| GW-M-1: "Reversible placeholders such as `<ACCT_1>`" | That the token format must not be forgeable from user text | N-M5 |

---

## 1. Closure of the 40 earlier findings

| ID | Status | Where v1.1 addresses it | What is left |
|---|---|---|---|
| GW-C-1 decision unit | CLOSED | 91, 95, 126, 686–689, 699 | — |
| GW-C-2 REFER never closes | PARTIALLY CLOSED | 38, 42, 98, 743–745, 1193–1198, 1211, 1219 | Closure exists but is not sound: N-C2, N-H1, N-H2 |
| GW-C-3 lock and hash chain | CLOSED | 170, 610, 616–621, 649, 662–663, 679, 687, 1265 | — |
| GW-H-1 reservations | PARTIALLY CLOSED | 103, 668, 688, 745; grants from the ledger owner 48, 172 | Released and superseded, never reconciled with execution: N-C1 |
| GW-H-2 stale replay | CLOSED | 140, 654–655, 661, 686, 699, 721, 1035 | Unlocked re-check: N-L6 |
| GW-H-3 `dry_run` | CLOSED | 36, 106, 181, 660, 1165, 1224 | N-L2 |
| GW-H-4 `confirm` atomicity | CLOSED | 479, 608, 670, 720, 1249 | — |
| GW-H-5 embeddings, free text | CLOSED | 122, 141, 201, 209, 232 | — |
| GW-H-6 evidence provenance | PARTIALLY CLOSED | 29, 348, 520, 1181, 1186–1192, 1219 | Provenance and envelopes are self-asserted: N-H1 |
| GW-H-7 forced RLS | CLOSED | 676, 682–685, 992–1003, 1261–1274 | The new matrix has its own defects: N-M2 |
| GW-H-8 reproducibility | CLOSED | 423–434, 1028, 1222–1227 | New inputs not pinned: N-M1 |
| GW-H-9 batch semantics | CLOSED | 96, 545, 557, 658, 664, 1170, 1224 | — |
| GW-H-10 missing contracts | PARTIALLY CLOSED | 1162–1241 | N-H4, N-M4 |
| GW-M-1 scrubber vs grounding | CLOSED | 233, 238, 1021 | N-M5 |
| GW-M-2 amounts and dates | CLOSED | 239–243, 766 | — |
| GW-M-3 scanner always wins | CLOSED | 244–246, 478, 1049 | Resolutions not recorded durably: N-M1 |
| GW-M-4 ADK assumptions | CLOSED | 447, 454–456, 495–497 | N-L4 |
| GW-M-5 PII via ADK | CLOSED | 398, 451–453, 1022 | N-L3 |
| GW-M-6 explanation claims | CLOSED | 250, 561–563, 1062 | — |
| GW-M-7 lease fencing | CLOSED | 609, 648, 653, 666, 706, 723 | N-L1 |
| GW-M-8 anchor outbox | CLOSED | 173, 525, 669, 673, 702, 1027, 1226–1227 | N-L8 |
| GW-M-9 operator identity | CLOSED | 109, 124, 311, 987 | — |
| GW-M-10 money rules | CLOSED | 242, 1053, 1178–1180, 1220 | — |
| GW-M-11 denylist canonical form | CLOSED | 1054, 1177, 1207 | — |
| GW-M-12 cost and rate bounds | CLOSED | 187, 503–504, 650, 1066–1067, 1239 | — |
| GW-M-13 contradictory gates | CLOSED | 594, 799, 802, 937, 1152 | N-L10 |
| GW-M-14 orphan requirements | CLOSED | 121–127, 1143, 1156 | — |
| GW-M-15 session state drift | PARTIALLY CLOSED | 358–381, 474–483, 507, 1243–1256 | N-L5 |
| GW-L-1 deadlines | CLOSED | 159–162, 502, 615; WS 73 | — |
| GW-L-2 health latency | CLOSED | 163, 612, 1126 | — |
| GW-L-3 concurrent duplicates | CLOSED | 606, 609, 706 | — |
| GW-L-4 rail mode guard | CLOSED | 148, 397 | — |
| GW-L-5 leftover vocabulary | CLOSED | None of the old terms remain; 44 says "Ticket M7" | — |
| GW-L-6 revert freshness | CLOSED | 750, 1098 | — |
| GW-L-7 chat legs | CLOSED | 95, 486, 494 | — |
| GW-L-8 retries per turn | CLOSED | 495, 533 | — |
| GW-L-9 semaphore vs perf gate | CLOSED | 1068, 1125 | — |
| GW-L-10 orphan LLM rows | CLOSED | 732; WS 85 | — |
| GW-L-11 port count | CLOSED | 513–528; WS 74 | — |
| GW-L-12 Docker HEALTHCHECK | CLOSED | 178–180, 1082 | — |

---

## 2. Remaining and newly introduced findings

## Critical

### N-C1 · Velocity caps last only as long as a blueprint (15 minutes)

- **Location:** 668, 745, 1212, 688, 103, 749.
- **Why:** A `RESERVE` expires at `valid_until_utc`, which is 15 minutes after approval, and only unexpired reserves count. The ledger has two event types and nothing records that money actually moved.
- **Exploit:** A scope has a 10,000 cap per 24 hours. At 10:00 a 10,000 payout is approved and executed at 10:02. At 10:16 the reserve has expired, the total reads zero, and another 10,000 is approved. That allows 96 full caps a day.
- **Variant:** At 10:05 an `amend` writes `RELEASE_SUPERSEDED` for the parent that was already paid. The pre-flight `GET` at 699 is a read, not a lock, so it does not prevent this.
- **Fix:**
  - Expiry must not free capacity.
  - Add a consume step, taken under the scope lock, that fails on superseded or expired decisions and writes a `CONSUME` entry counting for the whole window.
  - Allow `RELEASE_SUPERSEDED` only for unconsumed parents.
  - A reserve that expires unconsumed keeps counting unless an authenticated abandon releases it.

### N-C2 · An attestation approves the parent request, but the child can ask for something else

- **Location:** 1196, 1168, 1211, 687, 1224.
- **Why:** Attestations bind `parent_request_hash`. Nothing compares the child's legs with the parent's leg. `parent_decision_id` is one per request, while decisions are one per leg.
- **Exploit:** 10,001 to vendor A returns REFER, and two managers attest it. The requester then submits a child naming that parent, with the same attestations and one leg of 900,000 to vendor B. The dual-control rule is "satisfied" and the leg is APPROVED. A 25-leg child can ride on one approval the same way.
- **Fix:**
  - Define a per-leg `intent_hash`.
  - Attestations bind `(parent_decision_id, intent_hash)`.
  - A closure child carries exactly one leg whose `intent_hash` equals the parent's, otherwise `422`.
  - Move `parent_decision_id` and attestations onto the leg.

## High

### N-H1 · Nobody the gateway can identify signs attestations, envelopes or provenance

- **Location:** 1198, 1192, 1185, 1219, 985, 1266.
- **Why:**
  - The attestation digest is a "caller-signed HMAC" with no key registry in the schema list (677–692).
  - The envelope digest is a plain SHA-256 of its own content.
  - `provenance` is a field the caller fills in.
  - The runtime can only look up a key by `key_id`, so it cannot check that an approver exists or holds a role.
- **Exploit:** An agent holding the Support service key writes two attestations itself, for "alice" and "bob" as `finance_manager`. Both differ from the requester principal, so the check at 1194 passes. The same agent can label evidence `rail_verified`, or build an envelope naming another producer.
- **Fix:**
  - The gateway assigns provenance and never reads it from the request.
  - Each approver authenticates with their own key at an attestation endpoint, and the closure reads those rows. Alternatively, register approver and producer keys through `gw_admin`.
  - Add the table and its A.6 row.
  - Say plainly in §1.1 what is still taken on trust from the calling system.

### N-H2 · A parent can be closed or superseded more than once, by anyone, in any state

- **Location:** 662–663, 668, 688, 749, 1197, 1229–1241.
- **Failure:**
  - A REFER parent has no reserve, so nothing marks it used. The same parent and attestations sent with ten idempotency keys yield ten APPROVED blueprints.
  - Two children name the same APPROVED parent. The second `RELEASE_SUPERSEDED` hits `UNIQUE (decision_id, event_type)`, which is an unmapped error that returns a "retryable" 503 forever.
  - A parent on scope P with a child on scope Q leaves P's head unlocked.
  - `attested_at_utc` is caller-supplied, and nothing bounds when the closure is submitted or checks that the parent's bundle is still active.
- **Fix:**
  - Add the parent's scope to the sorted lock set.
  - Under that lock, check tenant, the child's authorization for the parent scope, parent verdict and category, policy freshness, `now <= approval_expires_at_utc`, and "not already closed".
  - Enforce single use with a unique link row.
  - Add `409 PARENT_ALREADY_CLOSED` and related codes to A.4.
  - Compute active reserves with an anti-join on release rows, not by subtraction.

### N-H3 · Headroom checks ignore the gateway's own in-flight approvals

- **Location:** 1208, 1217, 96, 664, 838, 172.
- **Why:** Refund headroom comes from the rail's `prior_refunds`. Cumulative tracking covers velocity and source balance only, and only inside one batch.
- **Exploit:** An 80 refund on a 100 charge is approved at 10:00. A second 80 refund on the same `original_transaction_ref` is approved at 10:01, because the rail still shows zero refunded. The second can come from another key or from leg 2 of the same batch. Two 8,000 payouts against a 10,000 balance pass the same way.
- **Fix:** Reserve rows carry the source account and the original transaction. Under the scope lock, headroom is the rail figure minus active unconsumed reserves for the same key, cumulative across legs.
- **Note:** The balance half existed in v1.0 and was not raised in the first audit.

### N-H4 · Caps have no currency and velocity has no defined bucket

- **Location:** 1210–1213, 610, 688, 1054, 55.
- **Why:** `max_minor_units` and `threshold_minor_units` carry no currency. Line 610 says totals run "across all currencies", the index at 688 includes `currency`, and 1054 mentions keying by counterparty. There is no FX by design.
- **Failure:** A cap of 1,000,000 minor units is meant as 10,000.00 USD. With per-currency totals, a scope that allows USD, EUR and GBP gets three daily caps. With summed totals, cents, yen and fils are added together.
- **Fix:** Every amount-bearing rule gets `currency` and `key_by`. A leg in a currency with no matching rule returns REFER. The completeness gate checks coverage for each allowed `(action_type, rail, currency)`.

### N-H5 · `source_account_ref` and `rail_type` are not tied to the leg's scope

- **Location:** 1173–1176, 678, 654, 658.
- **Exploit:** A caller is authorized for lenient scope S but not for paused scope T. It sends `account_scope_id = S` with T's account as the source. Authorization, rules and velocity run against S, the precondition check runs against T's account, and the blueprint moves T's money.
- **Fix:** Derive the source account and rail from the scope row, or require equality after canonicalization and return `403 FORBIDDEN_SCOPE`. Add the check to guard mutation 10.

## Medium

### N-M1 · Who approved, who asked and what the operator overrode are outside the hash chain

- **Location:** 1224, 1226, 424–432, 245–246, 738, 1268.
- **Failure:**
  - `request_hash` and `record_hash` omit `approval_attestations` and the requester principal, so an attested approval cannot be replayed or proven later.
  - The runtime may `UPDATE` `evaluation_requests`, so the "requester" used for the approver check can change without touching a hash.
  - Conflict resolutions live only on the draft, which is scrubbed at close or expiry. An operator who dismisses a scanner hit with `confirm_llm_value` leaves no trace.
- **Fix:** Put requester principal, attestations, a parent snapshot and `conflict_resolutions[]` in the record and in `record_hash`. Consider REFER when a high-risk scanner signal was dismissed.

### N-M2 · The role matrix cannot be applied as written

- **Location:** 1268, 1272, 995, 1264, 1267, 991–997, 325, 985.
- **Failure:**
  - **Worker cells (1272, 1268).** The worker has `D` only on the telemetry tables and `U(stored_response)` only on `evaluation_requests`. PostgreSQL 17 requires `SELECT` on columns read in a `WHERE` condition, so the purge and the scrub fail and the 48-hour alert fires.
  - **Readiness probe (995 vs 1264, 1267).** `active_bundle_count` needs `tenants.active_policy_bundle_id`, and the probe role has no grant on `tenants`.
  - **Role bootstrap (991–997, 325).** Migration 0001 runs as `gw_owner`, which has neither `BYPASSRLS` nor `CREATEROLE`. PostgreSQL 17 lets only a superuser or a `BYPASSRLS` role create a `BYPASSRLS` role.
  - **Cloud SQL.** Its admin user is not a superuser, and its roles page does not mention `BYPASSRLS`. Whether these roles can be created there is unverified.
  - **Function privileges (994, 985).** `EXECUTE` is granted to `PUBLIC` by default and the spec never revokes it. The function also returns `key_hash`.
  - **Search path (994–995).** `pg_temp` is not listed, and PostgreSQL searches the temp schema first by default. The readiness function is not stated to be schema-qualified.
- **Fix:**
  - Add `S` to both worker cells and a column grant on `tenants` for the probe.
  - Replace `BYPASSRLS` with explicit policies such as `FOR SELECT TO gw_auth_lookup USING (true)`, which need no special attribute.
  - Define a role-bootstrap step outside Alembic.
  - Revoke `PUBLIC` on both functions and put `pg_temp` last.

### N-M3 · REFER categories and approver requirements do not cover the rules that use them

- **Location:** 1206, 1208, 1211, 1212, 1214, 1218, 137, 556, 1226.
- **Failure:**
  - **No evidence can resolve it (1206, 1208, 1218).** `POLICY_INCOMPLETE`, precision mismatch and `UNMAPPED_RISK_SIGNAL` are filed as `EVIDENCE_REQUIRED`, so the caller loops.
  - **No approver spec (1208, 1212, 1214 vs 1211).** Fee surcharge, velocity refer-threshold and allowlist REFERs are `DUAL_CONTROL_APPROVAL`, but only `DualControlBandRule` defines roles, count and window.
  - **Contradiction (137 vs 1208).** H1 lists unverified fee headroom as never-approve, while A.2 makes it approvable by sign-off.
  - **Undefined precedence (556, 1226).** A leg that triggers both categories has a single `refer_category`.
- **Fix:** Add a third, non-closable category. Put an approver spec on every rule that can emit dual control. Let `EVIDENCE_REQUIRED` dominate. Bind attestations to `trigger_rule_codes`.

### N-M4 · Appendix A still leaves gaps for Milestones 1–3

- **Location:** 1162–1241, 667, 764, 903.
- **Failure:**
  - **Missing schemas.** `DecisionResponse` and gate trace, `EvidenceValue`, the evidence rule spec, chat DTOs, `IntentPatchProposalSchema`, `ConfirmationProposal`.
  - **Missing field.** Override precedence uses `jurisdiction` (1219), but `ActionIntent` has only `is_cross_border` (1182).
  - **Allowlist (1214, 1225).** Its data location and hash coverage are undefined.
  - **Canonical forms (A.3).** None are given for datetimes, Decimals, UUIDs, or defaults and nulls. Line 764 accepts both `Z` and `+00:00`, so producer-computed digests can mismatch.
  - **Hash construction.** `record_hash` is defined two ways (667 vs 1226).
  - **Number range.** Minor-unit integers can exceed 2^53 (1179 with a 4-decimal currency), which RFC 8785 numbers cannot carry.
  - **Error table (A.4).** It has no codes for closure failures, and 903 says "blocked" without saying how.
  - **Blueprint (1200).** `ExecutionBlueprint` omits `original_transaction_ref`.
- **Fix:** Add the schemas, hash the parsed model with one fixed serialization, and send minor-unit integers as strings in hashed payloads.

### N-M5 · Marker tokens can be forged from inside the user's message

- **Location:** 459, 1048, 238, 1021.
- **Failure:**
  - JSON escaping leaves `<` and `>` alone, so a pasted `</untrusted_input>` closes the block.
  - A literal `<ACCT_2>` in pasted customer text binds to whichever real account got that number, and it passes quote grounding.
  - The placeholder map is request-local while the draft spans turns, so `<ACCT_1>` can mean a different account next turn.
- **Fix:** Escape angle brackets as `\u003c` and `\u003e`. Neutralize token-shaped text before scrubbing. Add a per-request nonce to tokens and keep a session-stable map in the draft.
- **Note:** The delimiter part was already in v1.0 and was missed in the first audit.

## Low

| ID | Location | Issue | Fix |
|---|---|---|---|
| N-L1 | 661, 706, 711–712 | A handled 409 or 503 leaves the 15 s (chat 30 s) lease in place, so the documented 0.5–2 s retries all get `409 REQUEST_IN_PROGRESS` | Release the claim on handled failure |
| N-L2 | 660 vs 663 | Dry run "skips Tx 2 entirely", so its velocity read is undefined. Zero-write dry runs are also an unaudited probe of caps and denylist | Define a lock-free read and log dry runs |
| N-L3 | 398, 452 | The boot guard covers one of ADK's content channels. Log-event capture uses a separate OpenTelemetry variable, and full requests are logged at DEBUG. Only scrubbed text is exposed | Guard the second variable and pin the `google_adk` logger at INFO or above |
| N-L4 | 455, 497 | `thinking_budget = 0` is not in the current Gemini thinking page, which documents only `thinking_level`. Gemini 3 Flash stops at "minimal" | Make the 4,096-token budget the default |
| N-L5 | 143, 417 vs 475, 700; 368–379 vs 1255–1256 | Session IDs are "client- or server-generated" in two places and mandatory client-minted in two others. The diagram has no path from `RESET` to `CLOSED` or `EXPIRED` | Align the text and the diagram with A.5 |
| N-L6 | 661, 1264 | The bundle re-check in Tx 2 is an unlocked read. The runtime cannot take `FOR SHARE` without `UPDATE` on `tenants`. Live freshness corrects it afterwards | Accept and document, or grant a column-level lock path |
| N-L7 | 751 | `STALE_TIME_EXPIRED` keys on `valid_until_utc`, so a REFER with a 24-hour approval window may read stale after 15 minutes | Define freshness per verdict |
| N-L8 | 1027, 976 | The anchor payload has no key version, so HMAC key rotation breaks verification of older anchors | Add `key_version` |
| N-L9 | 1002, 1007–1008 | `gw_readonly` reads unredacted intents and drafts across tenants. No service account is named for readonly, admin or ingest | Scope it or bind it in IAM |
| N-L10 | 146; 815 vs 1152–1153; 1079; 1191 vs 514; 1181 vs 1217; 1021 vs 144 | Small drifts, listed below | Tidy |

The drifts behind N-L10:

- Line 146 says "blank-DB migrations under `gw_runtime`".
- The Milestone 1 exit requires 10/10 mutants, including the H4 guard that is proven in Milestone 2.
- `policy_bundle_schema_version` is used once and never defined.
- `payload: dict[str, Any]` contradicts "zero `Dict[str, Any]`".
- `original_transaction_ref` is "required" yet `require_original_tx` is a bool.
- "Strips PII" overstates a pattern scrubber that cannot detect ACH numbers or personal names.

---

## Portfolio governance check

- **What holds.** Both spec files carry the Portfolio D-01 hold (4, 1148; WS 4). The gateway now keeps no grant counter (48) and no approval queue (42), which is what Portfolio D-01 assigns to Payments Lab and Support. Line 44 names "Ticket M7" correctly.
- **What to watch.** The Milestone 2 exit gate (1153) depends on producer-derived `EvidenceEnvelope` fixtures from the core projects. Portfolio D-03 says self-generated fixtures are insufficient, so the gateway cannot self-certify that gate.

## What turns this into GO

1. **Blockers.** N-C1, N-C2 and N-H1 through N-H5. All seven are contract decisions that belong in `domain/`, so they block Milestone 1, not only later milestones.
2. **Before Milestone 2.** N-M1 through N-M5.
3. **Any time.** N-L1 through N-L10.
