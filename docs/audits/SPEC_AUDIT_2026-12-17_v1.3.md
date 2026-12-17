# Spec re-audit: `Agentic-Policy-Gateway` v1.3 (Pass 4, verification)

**17 December 2026 · Read-only verification of v1.3 · Follows [SPEC_AUDIT_2026-12-17_v1.2.md](SPEC_AUDIT_2026-12-17_v1.2.md), [SPEC_AUDIT_2026-12-17_v1.1.md](SPEC_AUDIT_2026-12-17_v1.1.md) and [SPEC_AUDIT_2026-12-17.md](SPEC_AUDIT_2026-12-17.md)**

This report supersedes the statuses in the third audit. The third audit stays as the record of v1.2; its line numbers refer to v1.2 only.

## Verdict

**CONDITIONAL GO.**

v1.3 closes 18 of the 20 Pass-3 findings and partially closes two (P3-H1, P3-M5). None is open, and the Portfolio D-01 watch item is closed.

**Exact blockers for GO:** two, both in the same headroom rule (lines 162 and 583), each a one-line edit.

- **P4-1.** `rail_settlement_grace_hours` may be 0, which switches off the deduction that closes P3-H1.
- **P4-2.** An approval can still be consumed after a later evaluation has stopped counting it.

Everything else in this report is non-blocking. Under Portfolio D-01 implementation stays on hold regardless; this verdict covers the soundness of the specification only.

## Scope, method and limits

- **Audited files.** [SYSTEM_DESIGN.md](../../SYSTEM_DESIGN.md) (990 lines) and [Project_Worksheet.md](../../Project_Worksheet.md) (111 lines), both read in full.
- **Audited revisions (SHA-256).** The line numbers below are valid only for these revisions.
  - `SYSTEM_DESIGN.md` · `a986194040e34be80d6cf30efabf2cd66ceff41776347b9e02bf964298e5a32b`
  - `Project_Worksheet.md` · `71cba0dbd4386982dd54292c181608e28f1d83a65afbb2c6a35ec61118ddde19`
- **Read-only.** Neither spec file was changed by the audit. Both hashes were identical at 17:22 and 17:35, and again at 18:14 when this report was saved. During the audit itself no file was created; this report was written afterwards, on request.
- **Not executed.** No code or database exists for this project, so nothing was run.
- **PostgreSQL 17 and Cloud SQL.** Nine points were checked on 17 December 2026 against the official documentation; all pages loaded. They are listed in section 3.
- **ADK and Gemini.** Carried over from the second audit, not re-checked.
- **Citations.** 153 line citations were checked mechanically against the audited revisions, with no mismatch.
- **Worksheet.** It repeats the design with no drift of its own, so every item below applies to it too. WS 28 shares one wording drift with the design (P4-9).
- **Counts.** Pass-3 findings: 18 closed, 2 partially closed, 0 open. D-01 watch item: closed. New: 2 blocking, 7 non-blocking.

**Reading the IDs.** Pass-3 findings keep their `P3-` IDs. Items raised here are `P4-`. The spec's own hard invariants are `H1`–`H12`, with no prefix. Plain numbers are line numbers in SYSTEM_DESIGN.md v1.3; `WS` is Project_Worksheet.md.

## Where three of these come from

Three items trace back to fix wording of mine in the third audit. This is the third report in a row to record that pattern, so each fix below states what it depends on.

| Pass 3 fix | What it left unsaid | Result in v1.3 |
|---|---|---|
| P3-H1: "a per-rail grace period declared in the bundle" | A lower bound, and whose rail | P4-1 |
| P3-L1: end at `valid_until_utc` "plus the rail grace" | Why the margin mattered; v1.3 dropped it | P4-2 |
| P3-M5: option 1, "the parent stays closable" | What the fresh REFER must list | P3-M5 remainder |

---

## 1. Closure of the 20 Pass-3 findings and the D-01 watch item

| ID | Status | Where v1.3 addresses it | What is left |
|---|---|---|---|
| P3-H1 consumed approval stops counting too early | PARTIALLY CLOSED | Consumed approvals stay deducted until the rail lists `decision_id` as settled or the per-rail grace ends (162, 583). The executor passes `decision_id` as the rail reference (38, 51). Port and snapshot carry the settled references (479, 867). Grace is in the bundle and the completeness gate (898, 908) | Closed for a grace of 1 hour or more. The schema also allows 0: P4-1 |
| P3-H2 rules have no identifier | CLOSED | Unique `rule_id` on every rule and kill switch, checked at ingest and in the database (899, 911, 598). Approvals, attestations and discharge are keyed on it (44, 584, 883, 913). Closure requires the parent's bundle to be the active one (579) | — |
| P3-H3 provenance assignment rules | CLOSED | Subject and age per evidence type (903, 865). Key must equal type, and `tenant_id` is signed (568). Three levels, each with an assignment rule (860–863, 859). Keys in Secret Manager with a matching grant (488, 597, 770) | P4-3, P4-5 |
| P3-M1 one account, two scopes | CLOSED | `rail_type` dropped from the key: one account, one scope, one lock (594). Rail checked against `allowed_rails` (566, 129, 686) | Interacts with P4-1 |
| P3-M2 refund currency | CLOSED | DECLINED when the currency differs from the original charge (910, 867). In-flight refunds keyed on the transaction alone (583) | — |
| P3-M3 grant headroom | CLOSED | "Grant" removed from the cumulative claims (126, WS 16). Cross-request bound assigned to Payments Lab, no gateway counter (58). `grant_ref` in intent and port (854, 479) | — |
| P3-M4 dismissal guard | CLOSED | Any resolution other than `adopt_scanner_value` is a dismissal (230, 920, 684). The guard's scope is stated (52) | — |
| P3-M5 failed closure uses up the parent | PARTIALLY CLOSED | Link written only when the closure leg is APPROVED (46, 586, 603). `422` leaves it untouched (579). Failed attempts are recorded (601) | What the fresh REFER lists is not stated (584). Not blocking; see section 2 |
| P3-M6 undefined types | CLOSED | `KillSwitchSpec` with the allowed-triples set (901). `FeePolicySpec` (902). Snapshots and `StructuredWarning` (866–872). Lifecycle and replay DTOs (874–878, 406) | P4-4, P4-6 |
| P3-L1 | CLOSED | Unconsumed reserves stop counting against balance and refund headroom at `valid_until_utc` (162, 583). Alert added (753) | The fix opens a boundary race: P4-2 |
| P3-L2 | CLOSED | Two check lists, one per mode (579–580) | — |
| P3-L3 | CLOSED | Parents superseded in the same transaction are excluded (581, 914) | — |
| P3-L4 | CLOSED | Requester or `decision:abandon` required (580, 945) | — |
| P3-L5 | CLOSED | Replay check runs first, also after expiry (613–614). Release fenced with `claim_token` (481, 492, 619) | — |
| P3-L6 | CLOSED | `CONSUME`, `ABANDON` and `ATTESTATION` are chain entries with their own hash definitions (36, 600, 935–938) | — |
| P3-L7 | CLOSED | Three executor obligations in §1.1 (51) | — |
| P3-L8 | CLOSED | Ownership grants and schema `USAGE` (764, 972, 976). Column-level worker grants (983–988). Finished outbox payload (605). Return columns and SQL-only role creation (989–990, 762) | P4-8 |
| P3-L9 | CLOSED | Integers bounded to ±(2^53 − 1) (832, 928) | — |
| P3-L10 | CLOSED | Counting rule stated (506, 904). Fee case moved to `POLICY_CONFIG_REVIEW` (39, 910) | — |
| P3-L11 | CLOSED | All seven drifts: token (722), timings (520, 743), wording (49), `PROPOSAL_STALE` used (962), re-check under lock (577), freshness outside the hashed core (884–885), WS 16 | — |
| Portfolio D-01 watch item | CLOSED | Support is the system of record; `decision_attestations` is a gateway-local receipt (43, 57, WS 18) | — |

---

## 2. New regressions

## Blocking

### P4-1 · A grace of 0 switches off the deduction that closes P3-H1

- **Where:** 898, 162, 583, 604, 594.
- **Why:** A consumed approval is deducted only while `as_of_utc <= consumed_at_utc + grace` and the rail has not listed it as settled. The grace therefore caps the deduction even on rails that report settled references. The schema allows `0..168` hours, and at 0 a consumed approval is never deducted. Zero is the natural choice for a rail that settles instantly, such as the simulator.
- **Scenario:** Simulator grace is 0. A charge of 100. A refund of 80 is consumed at 10:00:02 and the executor's call reaches the rail at 10:00:04. A second refund of 80 is evaluated on a snapshot from 10:00:03. The first is not deducted and the rail shows nothing refunded, so the second is APPROVED. This is the Pass 3 scenario, unchanged.
- **Same sentence, second gap:** `[rail_type]` does not say whose rail. A scope now spans several rails (594), and ledger rows do not store the rail (604). If the evaluating leg's rail is used, a consumed wire payout stops counting after the ACH grace.
- **Fix:** Make the minimum 1. State that the grace is that of the rail the consumed decision was approved on, and store `rail_type` on the ledger row.
- **Depends on:** nothing new. The cost is extra declines for up to an hour on a rail that settles instantly but cannot report references. The existing dependency still holds: the grace must be at least the rail's worst posting delay.

### P4-2 · An approval can be consumed after a later evaluation has stopped counting it

- **Where:** 583, 162, 614, 486, 647.
- **Why:** Both checks compare `valid_until_utc` with `as_of_utc`, which each request fixes at entry, before it waits for a connection or the lock (up to 2 s each: 150, 542). So the order in which two requests take the lock can differ from the order of their clocks.
- **Scenario:** D1 is a refund of 80 on a 100 charge, valid until T.
  - At T − 0.05 s `/consume` for D1 enters and waits 0.4 s for a pooled connection.
  - At T + 0.01 s a second refund of 80 enters. Under the lock it finds D1 unconsumed and, on its own clock, expired. It does not deduct D1 and is APPROVED.
  - At T + 0.35 s `/consume` takes the lock. Its own clock still reads before T, so it succeeds.
  - Both approvals are executable: 160 on a 100 charge.
- **How narrow:** It needs a consume in the last moments of validity and a stall longer than the other request's rail call. It is still a false approval, which H11 rules out. Velocity is not affected, because expiry never frees velocity.
- **Fix:** Keep deducting an unconsumed reserve until `valid_until_utc` plus a fixed margin, for example 60 s. `/consume` stays as it is.
- **Depends on:** the margin being longer than the 5 s `/consume` deadline plus the largest clock difference between instances. The spec already assumes 60 s of clock tolerance for envelopes (568). An instance whose clock is wrong by more than the margin defeats it.
- **Alternative:** take both comparisons from one database timestamp read after the lock. That removes the clock assumption but adds a second time source beside `ClockPort` (647).

## Not blocking

| ID | Lines | Issue | Fix |
|---|---|---|---|
| P4-3 | 488, 567–568, 586, 763 | `SecretProviderPort` has no cache-miss path. The alias is read inside Tx 1, and a fetch inside a transaction is forbidden (550). The startup load cannot list producers, because the runtime role sees one tenant at a time | Say what a miss does: end the transaction, fetch and start again, or return a retryable `503`. Resolve the anchor key before Tx 2 |
| P4-4 | 479, 866–867 | `settled_decision_refs` has no scope or bound. The port is not told which decisions matter, and the list is stored and hashed in every record | Limit it to references settled within the longest grace for that account or transaction. A reference missing from the list only keeps a decision deducted, which is the safe direction |
| P4-5 | 568, 597, 488 | The envelope checks do not include the producer key's `revoked_at_utc`, while keys stay cached | Add the check, from the row read in Tx 1 |
| P4-6 | 880, 899, 863 | `GateTraceEntry.rule_id` is mandatory, but the completeness, precondition, risk-tag and evidence gates have no ID; only one `builtin:` ID is defined. The `rail.*` paths are given by example only | List both |
| P4-7 | 865, 579, 634, 932 | An envelope that expires inside the approval window makes the parent unclosable, because a fresh envelope changes `intent_hash`. It fails closed | State that the caller must start a new evaluation |
| P4-8 | 972, 300 | On Cloud SQL the bootstrap admin is not a superuser. PostgreSQL 17 gives it ADMIN but not SET on the roles it creates, and creating a schema owned by `gw_owner` needs SET | One self-grant line in the bootstrap |
| P4-9 | several | Four small drifts, listed below | Tidy |

The drifts behind P4-9:

- Line 126 and WS 28 say "paused scope/rail"; the kill-switch union has no rail pause (901).
- Lines 136 and 160 attach `UNIQUE (tenant_id, canonical_source_account_ref)` to `scope_heads`; it belongs to `account_scopes` (594–595).
- `VelocitySnapshot` records one excluded parent (868), while every amend parent in the transaction is excluded (581).
- The ledger column is `consumed_at_utc` (604); the hash and the DTO call it `recorded_at_utc` (877, 937).

### The P3-M5 remainder

- **What is fixed:** A closure that does not end APPROVED no longer uses up the parent, so a transient decline no longer burns approvals.
- **What is left:** When a second rule fires during closure, the child is a fresh REFER. Line 584 does not say whether it also lists the rule that was discharged. If it lists only the new rule, closing the parent re-fires the new rule and closing the child re-fires the old one, for as long as both fire. The only way out is a new evaluation with no parent, and the spec does not say so.
- **Fix:** One sentence: the fresh REFER lists every dual-control rule that fired on the leg, discharged or not.
- **Depends on:** the first rule's approvers attesting again on the new decision. That cost is the price of keeping one parent per closure leg.

---

## 3. What was checked in the v1.3 additions and held

- **`rule_id`.** The two-rule scenario from Pass 3 now returns a fresh REFER. The built-in dismissal rule is enforced at closure through the parent's requirements (579), although it does not fire again on `/evaluate`.
- **Provenance.** The cross-order envelope from Pass 3 is now rejected with `EVIDENCE_SUBJECT_MISMATCH`. `operator_confirmed` is gone from both files. Every verification failure rejects the request; none downgrades the provenance level.
- **`HashedLegDecision` and `LegDecisionDTO`.** Consistent with A.3: live fields and `anchor_status` are outside `record_hash` (936).
- **`audit_chain_entries` and `stored_response_scrubbed`.** Every statement traced for the runtime and the worker has its grants.
- **Refunds across scopes.** A refund must come from the original source account (910), and one account now has one scope (594), so two refunds on one transaction always meet under the same lock.
- **A.6 on PostgreSQL 17.** The documentation confirms the points the matrix rests on:
  - `UPDATE` can be granted per column, and `SELECT` is needed only on the columns read in the `WHERE` condition. The same holds for `DELETE`.
  - `SELECT … FOR UPDATE` needs `UPDATE` on at least one column of the table.
  - A `NOINHERIT` member can still `SET ROLE`; the SET option on a membership defaults to true.
  - A function is owned by the role that creates it, new functions are executable by `PUBLIC` until revoked, and `pg_temp` belongs last in `search_path`.
  - When an `UPDATE` or `DELETE` reads column values, `SELECT` policies apply in addition to its own.
  - On Cloud SQL the `postgres` user has `CREATEROLE`, `CREATEDB` and `LOGIN` but not `SUPERUSER`, and users created through Cloud SQL join `cloudsqlsuperuser` with the same attributes.
- **Error codes.** Every code used with an HTTP status in the text appears in A.4.
- **Leftovers.** No remaining `rule_code`, `trigger_rule_codes`, `operator_confirmed`, "digest integrity", old `<ACCT_` token, "< 35 s" or v1.2 label in either file.

## Portfolio governance check

- **Holds.** The Portfolio D-01 hold is stated at line 5 and WS 5. Portfolio D-03 is respected at 54, 697 and 822.
- **Watch item closed.** Line 43 names Support as the system of record for reviews and describes `decision_attestations` as a gateway-local receipt.
- **Grants.** Line 58 keeps the grant ledger with Payments Lab and gives the gateway no counter.

## What turns this into GO

1. **Blockers.** P4-1 and P4-2. They touch lines 162, 583, 604 and 898.
2. **Same edit, not blocking.** The P3-M5 remainder.
3. **Any time.** P4-3 to P4-9.

A check of the lines the two blockers touch is enough for GO; a full fifth pass is not needed for them.
