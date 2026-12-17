# Spec re-audit: `Agentic-Policy-Gateway` v1.2 (Pass 3, final GO-check)

**17 December 2026 · Read-only re-audit of v1.2 · Follows [SPEC_AUDIT_2026-12-17_v1.1.md](SPEC_AUDIT_2026-12-17_v1.1.md) and [SPEC_AUDIT_2026-12-17.md](SPEC_AUDIT_2026-12-17.md)**

This report supersedes the statuses in the second audit. The second audit stays as the record of v1.1; its line numbers refer to v1.1 only.

## Verdict

**CONDITIONAL GO.**

v1.2 closes 21 of the 22 Audit #2 findings and partially closes one (N-H3). Both criticals are closed and no new critical was found. The mechanisms added in v1.2 leave 3 high, 6 medium and 11 low findings.

**Exact blockers for GO:** P3-H1, P3-H2, P3-H3, P3-M1, P3-M2, P3-M3 and P3-M4. Each is a contract decision of a few lines.

Under Portfolio D-01 implementation stays on hold regardless; this verdict covers the soundness of the specification only.

## Scope, method and limits

- **Audited files.** [SYSTEM_DESIGN.md](../../SYSTEM_DESIGN.md) (953 lines) and [Project_Worksheet.md](../../Project_Worksheet.md) (111 lines), both read in full.
- **Audited revisions (SHA-256).** The line numbers below are valid only for these revisions.
  - `SYSTEM_DESIGN.md` · `aa36d3ceaecc397121d10f78e7abf055cdff6458fe2004196c08b51f0a320583`
  - `Project_Worksheet.md` · `8f44943be3fd9b2476717f11f7ee19aaa0e82a504a24ae5a7a6d392f9453b554`
- **Which v1.2.** The design was first saved as v1.2 at 14:17 (949 lines) and edited again at 14:21. This pass covers the 14:21 state only.
- **Read-only.** Neither spec file was changed by the audit. Both hashes were identical at 14:23, 14:24 and 14:40, and again at 16:30 when this report was saved. During the audit itself no file was created; this report was written afterwards, on request.
- **Not executed.** No code or database exists for this project, so nothing was run.
- **PostgreSQL 17 and Cloud SQL.** Checked on 17 December 2026 against the official documentation. The points relied on are listed under P3-L8 and in section 3.
- **ADK and Gemini.** Carried over from the second audit, not re-checked.
- **Citations.** 113 line citations were checked mechanically against the audited revision, with no mismatch.
- **Worksheet.** One drift, at WS 16 (see P3-M3 and P3-L11). Otherwise it repeats the design with no numeric drift, so every finding below applies to it too.
- **Counts.** Audit #2 findings: 21 closed, 1 partially closed, 0 open. New: 0 critical, 3 high, 6 medium, 11 low.

**Reading the IDs.** Audit #2 findings keep their `N-` IDs. Findings raised here are `P3-H` (high), `P3-M` (medium) and `P3-L` (low). The spec's own hard invariants are `H1`–`H12`, with no prefix. Plain numbers are line numbers in SYSTEM_DESIGN.md v1.2; `WS` is Project_Worksheet.md.

## Where the new findings come from

Five of the new findings trace back to fixes proposed in the second audit that were worded too tersely. v1.2 followed that wording, and the gap came with it. This is the same pattern the second audit recorded about the first.

| Audit #2 fix | What it left unsaid | Result in v1.2 |
|---|---|---|
| N-H3: headroom "minus active unconsumed reserves" | What covers a consumed approval until the rail shows it | P3-H1 |
| N-M3: "Bind attestations to `trigger_rule_codes`" | That a code must identify one rule | P3-H2 |
| N-H2: "single use with a unique link row" | When the row is written | P3-M5 |
| N-C1: an expired reserve "keeps counting" | That this should apply to velocity only | P3-L1 |
| N-M2: "Add `S` to both worker cells" | Which columns | P3-L8 |

For that reason each fix below states what it depends on.

---

## 1. Closure of the 22 Audit #2 findings

| ID | Status | Where v1.2 addresses it | What is left |
|---|---|---|---|
| N-C1 velocity caps last 15 minutes | CLOSED | Expiry no longer frees capacity (134). `/consume` and `/abandon` run under the scope lock (38, 605–606). Only unconsumed parents are superseded (574, 578). Totals use an anti-join (575, 882) | P3-L1 |
| N-C2 child can ask for something else | CLOSED | `parent_decision_id` is per leg (831). The child must match the parent's `intent_hash` (574, 900). Attestations bind decision, intent hash and trigger codes (44, 593). Duplicate parents in a batch are rejected (566) | — |
| N-H1 nobody identifiable signs | CLOSED | Approvers use their own key (44, 607). The gateway assigns provenance (834, 849). Producers are registered (589, 945). The trust boundary is stated (48–50) | The assignment rules themselves: P3-H3 |
| N-H2 parent closed more than once | CLOSED | The parent scope joins the sorted lock set (573). State checks run under the lock (574). Single use by primary key (594). Codes are mapped (533, 912). `attested_at_utc` is set by the server (851) | P3-M5 |
| N-H3 headroom ignores in-flight approvals | PARTIALLY CLOSED | Reserves carry source account and original transaction (595) and are deducted under the lock, across legs (575–576) | The original exploit still works once the first approval is consumed: P3-H1 |
| N-H4 caps without currency or bucket | CLOSED | Every amount rule carries `currency`, and velocity rules carry `key_by` (879–883). Completeness is checked per allowed action, rail and currency (876) | — |
| N-H5 account and rail not tied to scope | CLOSED | The leg's rail and source account must equal the scope's (127, 563, 835–838). Guard mutation 10 covers it (677) | P3-M1 |
| N-M1 approver, requester, override outside the chain | CLOSED | Requester, attestations, parent snapshot and conflict resolutions are in the record and in `record_hash` (394–402, 903). Dismissal now triggers REFER (228, 888) | P3-M4 |
| N-M2 role matrix cannot be applied | CLOSED | No `BYPASSRLS` (753). Bootstrap sits outside Alembic (298, 752). Worker and probe cells are fixed (941, 947, 951). `PUBLIC` is revoked and `pg_temp` is last (754, 952–953) | P3-L8 |
| N-M3 REFER categories and approver requirements | CLOSED | Third category (39, 876, 888). Approver spec on every rule that can emit dual control (870–871, 881–884). Precedence defined (503). The fee case is no longer approvable by sign-off (124, 878) | P3-H2, P3-L10 |
| N-M4 Appendix A gaps | CLOSED | All eight listed items: schemas (853–866, 873), `jurisdiction` (844), allowlist (870), canonical forms and one `record_hash` (893–903), string integers (896), closure codes (912–915), blueprint field (855) | Further gaps of the same kind: P3-M6 |
| N-M5 forgeable marker tokens | CLOSED | Angle brackets escaped, marker-like text neutralized, nonce tokens, session-stable map (217–219, 429) | — |
| N-L1 | CLOSED | Claims are released on handled failure (479, 489, 610) | P3-L5 |
| N-L2 | CLOSED | Dry runs get a lock-free read and a structured log (570) | — |
| N-L3 | CLOSED | Second variable and logger level are in the boot guard (368–369, 422) | — |
| N-L4 | CLOSED | 4,096 is the default, with `thinking_level` where supported (425, 457) | — |
| N-L5 | CLOSED | Session IDs are client-minted everywhere (130, 442). `RESET` reaches `CLOSED` and `EXPIRED` (345, 349) | — |
| N-L6 | CLOSED | Accepted and documented (156, 534) | One note under P3-L11 |
| N-L7 | CLOSED | Freshness is defined per verdict (627–632) | — |
| N-L8 | CLOSED | `hmac_key_version` is in the anchor (482, 770, 904) | — |
| N-L9 | CLOSED | Readonly excludes the key tables (755). Six service accounts are named (759–765) | — |
| N-L10 | CLOSED | All six drifts are fixed (133, 811, 868–870, 850, 843 and 887, 769) | — |

---

## 2. New findings

## Critical

None.

## High

### P3-H1 · A consumed approval stops counting against balance and refund headroom before the rail shows it

- **Where:** 575, 160, 98.
- **Why:** In-flight deductions cover unconsumed reserves, plus consumed ones only while `consumed_at_utc > precondition_snapshot_ts_utc`. `/consume` is called before the money moves. So there is a period in which the approval is consumed, the snapshot is newer, and the rail has not yet recorded the payment.
- **Scenario:** A charge of 100. A refund of 80 is approved at 10:00:00 and consumed at 10:00:02, and the executor's call reaches the rail at 10:00:04. A second refund of 80 is evaluated against a snapshot stamped 10:00:03. The first is no longer deducted and the rail still shows zero refunded, so the second is APPROVED: 160 on a 100 charge. On rails that post late, such as ACH or wire, the window lasts hours.
- **Fix:** Keep deducting a consumed approval until the rail snapshot proves it includes it. The executor passes `decision_id` as the rail's idempotency reference, and the port returns the references its figures already include. Where a rail cannot report references, deduct for a per-rail grace period declared in the bundle.
- **Depends on:** the snapshot schema gaining that field (P3-M6), and the executor obligation being written down (P3-L7). The grace-period fallback is only as good as the period chosen; it must be at least the rail's worst posting delay.

### P3-H2 · Rules have no identifier, so a closure can discharge a rule nobody approved

- **Where:** 576, 880–884, 856, 871.
- **Why:** `required_approvals`, `trigger_rule_codes`, the attestation binding and the closure discharge are all keyed by `rule_code`. No `PolicyRuleSpec` variant has a code or an ID. Every code in the text names a kind of outcome, not one rule.
- **Scenario:** A scope has two `RollingVelocityRule`s. One is per counterparty and needs 1 `ops_lead` above its refer threshold. The other is per scope and needs 2 `finance_director`s. A leg crosses the first, returns REFER, and an ops lead attests. Before closure, other payouts push the scope total over the second threshold. At closure the second rule fires with a code already in `parent.trigger_rule_codes`, so it is discharged and the leg is APPROVED without the directors. Line 576's own example of a new rule is "increased velocity".
- **Fix:** Give every rule a mandatory `rule_id`, unique within the bundle, validated at ingest and covered by `policy_snapshot_hash`. Key the four items above on it.
- **Depends on:** the closure running against the same bundle version the parent was evaluated on, or on rule IDs being stable across bundle versions. State which.

### P3-H3 · The gateway assigns provenance, but the rules for assigning it are missing

- **Where:** 850, 50, 564, 589, 848–849, 873, 889, 760.
- **Why:**
  - **Subject and age.** Line 50 says the gateway verifies subject binding and freshness. No line says what `subject_ref` must equal or how old `issued_at_utc` may be.
  - **Type.** The evidence key is free text. Nothing ties it to the envelope's `evidence_type`, although producers are registered per type.
  - **Two levels.** No rule assigns `operator_confirmed` or `rail_verified`. If chat confirmation grants the first, `/chat` does not require a human key, unlike `/attestations` (607). Closure also runs on `/evaluate`, where the same evidence would drop to `caller_structured`.
  - **Key storage.** Line 589 stores a "hash/ref". An HMAC cannot be verified with a hash of its key. A reference needs Secret Manager access that 760 does not grant, and a network call inside Tx 1 (564).
- **Scenario:** Support signs a delivery confirmation for order A. A prompt-injected agent attaches it to a 5,000 refund on order B. The signature verifies and the critical evidence check passes at `producer_signed_envelope`.
- **Fix:**
  - Per evidence type, declare in the bundle which intent field `subject_ref` must equal and the maximum age.
  - Require the evidence key to equal `evidence_type`, and add `tenant_id` to the signed fields.
  - State the assignment rule for the other two levels, or remove them from v1.
  - Say where the HMAC key lives and grant exactly that.
- **Depends on:** producers actually putting the order or transaction reference in `subject_ref`. That is a producer obligation and belongs in the trust boundary at 48–50.

## Medium

### P3-M1 · One account reachable on two rails gets two scopes and two locks

- **Where:** 586, 532, 878.
- **Why:** The key is `(tenant_id, rail_type, canonical_source_account_ref)`. The comment on the same line says one account maps to one scope, which the key does not enforce for an account registered on ACH and on wire.
- **Scenario:** The balance is 10,000. Two 8,000 payouts arrive together, one per scope. Each locks its own `scope_heads` row, neither sees the other's reserve, and both are APPROVED. Refunds on one original transaction can split the same way.
- **Fix:** Drop `rail_type` from the key, or add every scope sharing the leg's source account to the sorted lock set.
- **Depends on:** both scopes using the same canonical reference for the account. State that, because neither option works without it.

### P3-M2 · A refund is not tied to the currency of the original charge

- **Where:** 878, 575, 843.
- **Why:** In-flight refunds are keyed by `(original_transaction_ref, currency)` and headroom compares minor units. No rule requires the leg's currency to equal the charge's.
- **Scenario:** A charge of 100.00 USD has an 80 USD refund in flight. A second refund of 80 EUR on the same transaction finds no in-flight EUR entry, and 8,000 minor units passes against a 10,000-unit charge in another currency.
- **Fix:** Return DECLINED with a new code unless the leg's currency equals the original transaction's. Key in-flight refunds on `original_transaction_ref` alone.
- **Depends on:** the precondition snapshot carrying the original charge's currency (P3-M6). The new code needs a row in A.4.

### P3-M3 · Grant headroom is called cumulative, but nothing accumulates it

- **Where:** 124, 670 against 575, 878; 56; 836–848; WS 16.
- **Why:** H1 and guard mutation 3 promise cumulative grant headroom. The in-flight query deducts balance and refunds only. Neither the intent nor the port input has a field that names the grant. Line 56 rightly forbids a grant counter.
- **Scenario:** Two legs in one batch each release 600 from a grant with 1,000 left. Both read 1,000 from the port and both are APPROVED.
- **Fix:** Stay inside Portfolio D-01. Remove "grant" from the cumulative claims at 124, 670 and WS 16, and state in §1.1 that concurrent releases are bounded by the Payments Lab reservation at execution. Add a grant reference to the intent and the port input so the port can answer per grant.
- **Depends on:** the Payments Lab ledger really refusing the second release at execution. That is an assumption about another system and must be written as one. The fix must not add a grant counter to the gateway.

### P3-M4 · The high-risk dismissal guard covers one of the two ways to dismiss

- **Where:** 228, 227, 862, 888, 833.
- **Why:** The REFER triggers on `confirm_llm_value`. `override_value` accepts any value.
- **Scenario:** The scanner flags a restricted-entity mention. The operator picks `override_value` and types the harmless value. No REFER follows, so one operator has dismissed the signal, which line 228 says cannot happen. The same operator can also post the intent to `/evaluate`, where no conflict record exists (833).
- **Fix:** Treat any resolution other than `adopt_scanner_value` on a `high_risk` conflict as a dismissal. Say in §1.1 that the guard protects the chat flow against extraction error and is not a control over an operator who uses `/evaluate`.
- **Depends on:** nothing else. The second sentence is a statement of scope, not a mechanism.

### P3-M5 · A closure that does not end APPROVED still uses up the parent

- **Where:** 578, 574, 576, 631.
- **Why:** Step 3 takes care not to consume the link on `422`. Step 7 inserts the link for any closure leg, whatever its verdict.
- **Failure:**
  - **New rule.** The child is a fresh REFER listing the new rule. Closing that child discharges only the child's codes, so the original rule fires again as "new". The chain never converges.
  - **Transient decline.** A velocity cap that is full today burns approvals that had up to 72 hours left.
- **Fix:** Choose one and state it.
  - Write the `REFER_CLOSURE` link only when the child leg is APPROVED. The parent stays closable, and the link and the reserve are still written once, under the lock.
  - Or keep single use and have the fresh REFER list every dual-control rule that fired, discharged or not.
- **Depends on:** the first option needs the non-approved child to be stored without a link, so the audit trail must still show the failed attempt. The second needs P3-H2's `rule_id`.

### P3-M6 · Appendix A names types the gates depend on and never defines them

- **Where:** 870, 876–878, 903, 858, 852, 404.
- **Missing:**
  - **`KillSwitchSpec`.** It must hold the denylist and pause flags. The allowed `(action_type, rail_type, currency)` set that 876 and 877 both read has no field anywhere.
  - **`FeePolicySpec`.** `fee_payer`, the fee parameters, and what makes a fee schedule "verified" (878).
  - **Precondition snapshot.** The gates read balance, original charge, prior refunds, original source account and snapshot time from it, and it is hashed (903).
  - **Hashed but undefined (903).** `velocity_snapshot`, `parent_decision_snapshot`, `verified_attestations`, `evidence_audit`.
  - **Responses.** `StructuredWarning` (858), the bodies returned by `/consume`, `/abandon` and `/attestations` (852), and a field for `engine_version_match` (404).
- **Fix:** Add them to A.1 and A.2.
- **Note:** The two snapshots were already undefined in v1.1 and were not listed under N-M4.

## Low

| ID | Lines | Issue | Fix |
|---|---|---|---|
| P3-L1 | 575, 605–606, 744 | A reserve that expired without consume or abandon is deducted from balance and refund headroom with no end, although it can no longer be consumed. One crashed executor blocks the rest of a refund | End that deduction at `valid_until_utc` plus the rail grace from P3-H1, or alert on such reserves. Velocity keeps counting it, as now |
| P3-L2 | 574 | One sentence applies every parent check to both modes, including intent equality and the approval window. Read literally, an amendment may not change the intent | Two check lists, one per mode |
| P3-L3 | 575, 578 | Amend reads totals while the parent's reserve is still active. Amending 8,000 to 9,000 under a 10,000 cap is DECLINED at 17,000, and the parent is released anyway | Exclude reserves of parents superseded in the same transaction |
| P3-L4 | 574, 578, 606 | Amend releases the parent whatever the child's verdict and needs only scope access. Any principal on the scope can void another's approval without `decision:abandon` | Require the parent's requester or `decision:abandon` |
| P3-L5 | 605, 489, 531 | `/consume` lists its state checks before its replay rule. A retry after `valid_until_utc` gets `410` for a decision already consumed, which cannot be abandoned. The claim release at 489 also lacks the token that 531 uses | Check for the caller's own earlier `CONSUME` first. Release with `claim_token` |
| P3-L6 | 36, 595, 903 | `CONSUME`, `ABANDON` and attestations on parents never closed are append-only by grant, but outside the hash chain and the anchor | Chain them under the scope lock they already hold |
| P3-L7 | 38, 48–50 | The trust boundary lists producers only. Velocity now depends on the executor consuming before it moves money and abandoning only if nothing moved | Add the executor's obligations to §1.1: consume before moving money, move only on `200`, abandon only if nothing moved |
| P3-L8 | 752–755, 940, 947–953, 764, 749 | A.6 leaves out five details, listed below | Add them |
| P3-L9 | 822, 896 | `JsonValue` integers are unbounded. Above 2^53 two different evidence values can canonicalize alike and share an `intent_hash` | Bound them to ±(2^53 − 1) or carry them as strings |
| P3-L10 | 503, 871, 878 | Whether one attestation may count toward two rules is not stated. `UNVERIFIED_FEE_SCHEDULE` is `EVIDENCE_REQUIRED`, but no evidence item resolves it | State the counting rule. Name the evidence or move the code to `POLICY_CONFIG_REVIEW` |
| P3-L11 | several | Small drifts, listed below | Tidy |

The details behind P3-L8:

- **Function ownership (752–754, 940, 952–953).** In PostgreSQL 17 a role without superuser can change a function's owner only if it can `SET ROLE` to the new owner and that owner has `CREATE` on the function's schema. The matrix grants neither to the two NOLOGIN owner roles, so the baseline migration fails for both definer functions as written.
- **Schema `USAGE`.** It is not listed for any role, including `gw_runtime` on the two function schemas.
- **Worker read access (755 against 947, 950, 951).** Line 755 promises `S` on filtered columns. The matrix grants whole-table `S`, so the worker can read stored responses and drafts of every tenant.
- **Outbox payload (764, 948).** The worker can read neither `decision_records` nor the anchor key, so the outbox row must carry the finished payload. Nothing says so.
- **Function results and Cloud SQL (749, 952).** The two functions' return columns are unspecified. The six login roles must be created with SQL, because roles made through Cloud SQL user management become members of `cloudsqlsuperuser` and receive `CREATEROLE` and `CREATEDB`.

The drifts behind P3-L11:

- Line 713 still names the old `<ACCT_2>` token; the live form is the nonce form (218).
- Tier 2 is "< 35 s" (517), but its three layers add up to 40 s (687–689). The per-PR total is also "< 35 s" (734), while the five offline layers add up to 50 s.
- Line 50 says "digest integrity"; the envelope no longer has a digest field (850).
- `PROPOSAL_STALE` is defined at 912 and never used.
- The bundle re-check (572) runs before a lock wait of up to 2 s (573), so the window is wider than the "boundary-millisecond" of 156 and 534. Re-check after taking the lock.
- Live freshness is "outside" the hashed result (231, 493), yet A.1 nests it inside each leg (857).
- WS 16 reads as if in-flight reserves are deducted from grant headroom. This is the only worksheet drift found.

---

## 3. What was attacked and held

- **Velocity lifecycle.** No path reopens the 15-minute reset. Consume, abandon and supersede exclude each other under one lock, and `UNIQUE (decision_id, event_type)` blocks a second release. Nothing releases capacity after consumption.
- **REFER closure.** No way was found to change the payload, because the intent hash covers every leg field. A closed parent cannot be reused. Self-approval, approval with a service key and approval from another tenant are all rejected. `422 INSUFFICIENT_ATTESTATIONS` leaves the link unused, as stated.
- **Roles under forced RLS.** Every runtime, worker, admin, ingest and probe statement that was traced has the grants it needs. The PostgreSQL 17 behaviour this rests on, as documented:
  - A policy with a `TO` clause applies to the named roles only, and a table with RLS enabled and no applicable policy denies by default. No special role attribute is needed.
  - Table owners are subject to policies only under `FORCE ROW LEVEL SECURITY`, which the spec sets.
  - A policy with only `USING` uses the same expression for `WITH CHECK`. `UPDATE` policies also govern `SELECT … FOR UPDATE` and `FOR SHARE`.
  - Unique, primary-key and foreign-key checks bypass row security, so the constraints at 584–597 hold across tenants.
  - A `SECURITY DEFINER` function runs with its owner's privileges, new functions are executable by `PUBLIC` until revoked, and `pg_temp` belongs last in `search_path`. The spec does all three (754, 952–953).
  - On Cloud SQL the `postgres` user has `CREATEROLE`, `CREATEDB` and `LOGIN` but not `SUPERUSER`, which is enough for `bootstrap_roles.sql` apart from the ownership point in P3-L8.
- **Hashes and errors.** The definitions in A.3 agree with 394–402 and 578. Every HTTP error code used in the text appears in A.4.

## Portfolio governance check

- **Holds.** The Portfolio D-01 hold is stated at line 5 and WS 5. Portfolio D-03 is respected at 52, 688 and 812.
- **To watch.** `decision_attestations` makes the gateway a second record of human approvals, while Portfolio D-01 names Support as the owner of reviews. Line 43 leaves queues and review screens with Support; the spec should also say which record is authoritative.
- **P3-M3.** Its fix must stay inside D-01: the Payments Lab ledger owns grants and reservations, so the gateway gets no grant counter.

## What turns this into GO

1. **Blockers.** P3-H1, P3-H2, P3-H3, P3-M1, P3-M2, P3-M3 and P3-M4.
2. **Same edit, not blocking.** P3-M5 and P3-M6.
3. **Any time.** P3-L1 to P3-L11.

A fourth pass should be limited to the lines these fixes touch, with the same question asked of each fix: what does it depend on, and what happens when that fails.
