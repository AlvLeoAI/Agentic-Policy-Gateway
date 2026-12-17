# Spec audit: `Agentic-Policy-Gateway` v1.4 (final GO check)

**17 December 2026 · Read-only targeted verification of v1.4 · Follows [SPEC_AUDIT_2026-12-17_v1.3.md](SPEC_AUDIT_2026-12-17_v1.3.md), [SPEC_AUDIT_2026-12-17_v1.2.md](SPEC_AUDIT_2026-12-17_v1.2.md), [SPEC_AUDIT_2026-12-17_v1.1.md](SPEC_AUDIT_2026-12-17_v1.1.md) and [SPEC_AUDIT_2026-12-17.md](SPEC_AUDIT_2026-12-17.md)**

This report supersedes the statuses in the fourth audit. The fourth audit stays as the record of v1.3. The line count did not change between v1.3 and v1.4, but its citations are tied to the v1.3 hashes.

## Verdict

**GO.**

Both Pass-4 blockers are closed, and so are the P3-M5 remainder and P4-3 to P4-9. No new contradiction was found in the edited lines. The specification is sound to lock as the `MAINTAIN` design reference.

Under Portfolio D-01 implementation stays on hold; this verdict covers the soundness of the specification only.

## Scope, method and limits

- **Audited files.** [SYSTEM_DESIGN.md](../../SYSTEM_DESIGN.md) (990 lines) and [Project_Worksheet.md](../../Project_Worksheet.md) (111 lines). Both headers say v1.4.
- **Audited revisions (SHA-256).** The verdict and the line numbers below are valid only for these revisions.
  - `SYSTEM_DESIGN.md` · `2d25344d9128f319ae967cde70de03e1011e0c37dda445a88104c66864321ab2`
  - `Project_Worksheet.md` · `e0bca2eb9bd0c7e513931f9b62b28abe3e61b88b48b3c59cbaff3995b01be3ab`
- **Method: exact diff.** The v1.3 text audited in Pass 4 was rebuilt from that pass's reads; its hash matched the v1.3 hashes in the fourth report. It was then diffed against the files on disk. 25 blocks changed in the design and 4 in the worksheet. Every other line is byte-identical to v1.3.
- **What this check is.** A verification of the edited lines, plus a search of both files for wording the edits should have replaced. The unchanged lines were last read in full in Pass 4, and those results carry over because the lines did not change.
- **Read-only.** Neither spec file was changed by the check. Both hashes were identical at 18:25 and 18:28 during the check, and again at 18:30 just before this report was saved. During the check no file was created in the project folder; this report was written afterwards, on request.
- **Not executed.** No code or database exists for this project, so nothing was run. The PostgreSQL 17 point behind P4-8 was checked against the official documentation in Pass 4.
- **Citations.** 59 line citations were checked mechanically during the check and 13 more for this report. One check string misquoted line 586 and was re-checked against the line itself. No citation was wrong.
- **Counts.** Ten items checked, ten closed. Three small leftovers, none blocking.

**Reading the IDs.** `P4-` items and the P3-M5 remainder come from the fourth audit. Plain numbers are line numbers in SYSTEM_DESIGN.md v1.4; `WS` is Project_Worksheet.md.

---

## 1. Closure of the Pass-4 items

| ID | Status | Evidence in v1.4 |
|---|---|---|
| P4-1 grace of 0 | CLOSED | Minimum is 1: `int (1..168)` (898). The ledger stores `rail_type` and `recorded_at_utc`, written on RESERVE, CONSUME and ABANDON (604, 586, 614–615). Consumed headroom uses the row's own rail and time (162, 583; 136; WS 19, 86) |
| P4-2 consume after expiry was assumed | CLOSED | Unconsumed reserves are deducted while `as_of_utc <= row.valid_until_utc + 60 s` (136, 162, 583; WS 19, 86). `/consume` still stops at `valid_until_utc` (614) |
| P3-M5 remainder | CLOSED | A fresh REFER lists every dual-control `rule_id` that fired on the leg, discharged or not (584; WS 86) |
| P4-3 secret cache miss | CLOSED | Envelope verification and key fetches moved to Phase 2 with no DB connection held (569–571, 488, 296). The anchor key is resolved before Tx 2 and before the lifecycle transactions (571, 586, 613). A miss fetches; an outage returns a retryable `503` (488) |
| P4-4 unbounded settled references | CLOSED | `settled_decision_refs` is bounded to the account or transaction within the longest grace, at most 168 h (479, 572, 867) |
| P4-5 producer key revocation | CLOSED | `active_from_utc` and `revoked_at_utc` are read in Tx 1 and checked before the signature (567, 571, 865) |
| P4-6 built-in gate IDs and `rail.*` paths | CLOSED | Nine `builtin:*` IDs cover gates 1, 3, 5 and 6 (880). Seven exact `rail.*` paths, all matching snapshot fields (863) |
| P4-7 envelope expiring inside the approval window | CLOSED | Note on closure: the caller must start a new evaluation (579, 865) |
| P4-8 bootstrap on Cloud SQL | CLOSED | `GRANT gw_owner TO CURRENT_USER;` before the schemas are created, revoked at the end (762, 972) |
| P4-9 four drifts | CLOSED | "Paused scope or disallowed triple" (126, WS 28). Uniqueness attached to `account_scopes` (136, 160). `excluded_superseded_parent_ids` as a sorted list (868, 581, 930). `recorded_at_utc` everywhere, including 914, with no `consumed_at_utc` left |

### Why the two blockers are closed

- **P4-1.** With a minimum of 1 hour, the Pass 3 scenario no longer works on any rail: a refund consumed at 10:00:02 is still deducted when a second refund is evaluated on a snapshot from 10:00:03. The grace is looked up by the consumed row's own rail, which the row now stores, so a wire payout keeps its wire grace when the next leg is on ACH.
- **P4-2.** For a later evaluation to ignore an unconsumed reserve, it must enter more than 60 s after `valid_until_utc`. A `/consume` that passed its own expiry check entered before `valid_until_utc` and finishes within its 5 s deadline (150, 464, 541). So the consume row is committed before that evaluation starts, and the reserve is then deducted as consumed. This holds while instance clocks agree to within about 55 s.

### Checked for side effects of the edits

- **Replay before verification.** Envelopes are now verified after the idempotency claim. A replay returns the stored result of a request with the same `request_hash`, which covers the envelopes, so nothing unverified is returned.
- **Claims.** A `422` or `503` in Phase 2 releases the claim with its token before the rail is called (571).
- **Settled references.** A reference missing from the bounded list only keeps a decision deducted. That is the safe direction.
- **Fresh REFER.** Listing discharged rules adds requirements and never removes one.
- **Bootstrap grant.** PostgreSQL 17 lets a role with ADMIN on a role grant that role to itself with SET, which is what `CREATE SCHEMA … AUTHORIZATION` needs.

---

## 2. Leftovers, none blocking

| # | Lines | Issue | Fix |
|---|---|---|---|
| 1 | 162, 583, 908, 898 | The formula looks up the grace of the consumed row's rail, but the completeness gate only requires the evaluating leg's rail. If a later bundle drops a rail whose rows are still inside their grace, the lookup is undefined. It fails closed under H2 and H3 | One clause: the table must cover every `RailType` |
| 2 | 299, 488 | Line 299 still says "startup/TTL-cached"; line 488 no longer has a startup load | Align the wording |
| 3 | 571 | No error code is named for a revoked or inactive producer key. It is a `422` either way | Name the code |

Leftover 1 comes from the fourth audit: its P4-1 fix said it depended on nothing new. It depends on the grace table covering every rail that has rows in the ledger.

---

## 3. The five checks of 17 December 2026

| Spec | Report | Earlier findings | New | Verdict |
|---|---|---|---|---|
| v1.0 | [SPEC_AUDIT_2026-12-17.md](SPEC_AUDIT_2026-12-17.md) | — | 40 (`GW-`) | CONDITIONAL GO |
| v1.1 | [SPEC_AUDIT_2026-12-17_v1.1.md](SPEC_AUDIT_2026-12-17_v1.1.md) | 35 closed, 5 partial | 2 critical, 5 high, 5 medium, 10 low (`N-`) | CONDITIONAL GO |
| v1.2 | [SPEC_AUDIT_2026-12-17_v1.2.md](SPEC_AUDIT_2026-12-17_v1.2.md) | 21 closed, 1 partial | 3 high, 6 medium, 11 low (`P3-`) | CONDITIONAL GO |
| v1.3 | [SPEC_AUDIT_2026-12-17_v1.3.md](SPEC_AUDIT_2026-12-17_v1.3.md) | 18 closed, 2 partial | 2 blocking, 7 non-blocking (`P4-`) | CONDITIONAL GO |
| v1.4 | this report | 10 closed | 3 leftovers, none blocking | GO |

In each re-audit several new findings came from fix wording in the audit before it, adopted literally. Anyone changing the spec after this point should apply the same test to each change: what does it depend on, and what happens when that fails.

## What this GO covers

- **Covers.** The internal soundness of the two specification files at the hashes above: no known path to a false approval, no known contradiction, and no contract that cannot be built as written.
- **Does not cover.** Any implementation, since none exists. Behaviour of Google ADK, Gemini, PostgreSQL or Cloud SQL beyond what the documentation states. The other portfolio projects the spec names as counterparts, which Portfolio D-03 keeps offline.
- **Ends when.** Either spec file changes. A new hash means a revision this report does not cover.

## Portfolio governance check

- **Holds.** The Portfolio D-01 hold is stated at line 5 and WS 5. Portfolio D-03 is respected at 54, 697 and 822.
- **Status wording.** Line 3 already called the document "Locked" in v1.3. With this verdict that label is accurate for v1.4.
