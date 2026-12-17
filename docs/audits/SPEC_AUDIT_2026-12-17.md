# Spec audit: `agentic-policy-gateway`

**17 December 2026 · Read-only audit of the architecture specification · All findings OPEN**

## Verdict

**CONDITIONAL GO (fix blockers first).**

The spine holds: a deterministic core, the LLM only at the edges, split transactions and fail-closed errors. Nothing found needs re-architecture. But the spec is not buildable as written: three contradictions sit at the centre of the data model and the approval flow, and Milestones 1–2 would require guessing the rule schema. Under Portfolio D-01 implementation stays on hold regardless; this verdict covers the spec only.

## Scope, method and limits

- **Audited files.** [SYSTEM_DESIGN.md](../../SYSTEM_DESIGN.md) (1,205 lines) and [Project_Worksheet.md](../../Project_Worksheet.md) (115 lines), both read in full, plus [PATTERNS_PLAYBOOK.md](../../PATTERNS_PLAYBOOK.md) and the Portfolio Decision Record (`Portfolio D-01`).
- **Audited revisions (SHA-256).** The line numbers below are valid only for these revisions.
  - `SYSTEM_DESIGN.md` · `1c69b5dc1b4740de770591d1e141ed03ed94aa746071564d5569f1dc936821fd`
  - `Project_Worksheet.md` · `8a34d4a30458e1c695af6dd52480970238cfbaf3417d4d1559f8c1c851706ad3`
- **ADK and Gemini claims.** Checked on 17 December 2026 against the `google/adk-python` main branch and Google's Gemini documentation. One ADK file, the output-schema processor, was not found, so how ADK combines `output_schema` with tools internally is unconfirmed.
- **Not executed.** No code exists for this project, so nothing was run. The PostgreSQL behaviour cited (privileges for `FOR UPDATE`, forced RLS on owners, claims under REPEATABLE READ) is documented behaviour and was not tested here.
- **Counts.** 3 critical, 10 high, 15 medium, 12 low.

**Reading the IDs.** Findings are `GW-C-n` (critical), `GW-H-n` (high), `GW-M-n` (medium) and `GW-L-n` (low). The spec's own hard invariants are `H1`–`H12`, with no prefix and no hyphen. SD is SYSTEM_DESIGN.md and WS is Project_Worksheet.md; numbers are line numbers.

---

## Critical

### GW-C-1 · The unit of a decision is undefined

- **Location:** SD 193, 566, 705, 718, 871; WS 79.
- **Failure:** One Idempotency-Key must yield exactly one DecisionRecord, one velocity reservation and one outbox row (718), and `decision_records` is unique on `(tenant_id, idempotency_key)` (705). Yet a request has up to 25 legs, each evaluated across every authorized scope (871), and each scope has its own hash chain. A two-scope batch either writes one row that belongs to two chains, or several rows where the second insert violates the constraint and fails on every retry. It is also undefined whether an intent approved on three candidate scopes reserves velocity on all three or on none. `account_scope_id` is a required single field (193), which contradicts multi-scope discovery (566).
- **Fix:** One row per `(idempotency_key, leg_index, account_scope_id)`, under a parent request row that owns the key and the stored response. For v1 each leg names exactly one scope; drop multi-scope discovery.

### GW-C-2 · REFER never closes, so human approval bypasses the gates

- **Location:** SD 37, 52, 772–776, 870; WS 18.
- **Exploit:** Ten 90k refunds each land in the refer band. Only APPROVED legs count toward velocity (870), so none reserves anything. Each is signed off outside the gateway, and 900k leaves against a 100k daily cap with no gateway record of any approval. The same route lets a sign-off stand in for missing critical evidence, which H1 forbids. No table, endpoint or evidence type records a sign-off, and `approval_expires_at_utc` has no stated relation to the 15-minute `valid_until_utc`.
- **Fix:** A REFER resolves only through a new evaluation: `POST /evaluate` with `parent_decision_id` and approval attestations bound to the parent's `request_hash`. A deterministic gate checks M distinct approvers with the required roles, none of them the requester. Every hard gate re-runs and velocity is reserved in that transaction. Type REFER reasons as evidence-required (not approvable) or discretionary. The queue stays with the caller, since Portfolio D-01 assigns reviews and overrides to Support.

### GW-C-3 · The velocity and hash-chain lock cannot work as specified

- **Location:** SD 162, 649, 686, 692, 704–705, 1041, 1161.
- **Failure:** Three independent breaks.
  - The lock key is `(scope, currency)` but the chain is per scope. Concurrent USD and EUR requests on one scope both read the same tail and append two records with the same `prev_record_hash`. That is a fork, and no constraint detects it.
  - `SELECT … FOR UPDATE` on the chain tail in `decision_records` needs UPDATE privilege, which `gw_runtime` is deliberately denied (1041).
  - When the bucket row does not exist yet (first use, or each new `window_key` at midnight) there is nothing to lock, so two requests both see zero usage and both pass the cap.
  - Lines 162 and 649 also disagree on whether `window_key` is part of the lock key.
- **Fix:** A `scope_heads` row per scope, created with the scope, holding `chain_seq` and `tail_hash`. `gw_runtime` gets SELECT and UPDATE on that table only and locks it first, in sorted scope order. Add `UNIQUE (tenant_id, account_scope_id, chain_seq)` on `decision_records`. Compute velocity from the append-only ledger under that lock. State that Tx 2 is READ COMMITTED and set `lock_timeout` and `idle_in_transaction_session_timeout`.

---

## High

### GW-H-1 · Reservations are never released, superseded or reconciled

- **Location:** SD 96–98, 490, 718, 772–776; Portfolio D-01.
- **Failure:** Amending an approved 40k payout to 45k creates a second decision under a fresh key (98). Now 85k is reserved against the cap, and both blueprints stay actionable for 15 minutes, so one logical payout can execute twice. Approvals that expire or are never executed consume the cap until the window rolls. Grant caps never roll, so the gateway's count permanently diverges from the Payments Lab ledger, which owns grants and reservations under Portfolio D-01.
- **Fix:** Make velocity an append-only ledger of reserve and release entries. A child decision releases its parent in the same transaction, and the parent then reads as superseded. Expiry releases at `valid_until_utc`. For grants, take headroom from the ledger owner through the precondition port and keep no second count.

### GW-H-2 · An idempotent retry returns a stale APPROVED blueprint

- **Location:** SD 690, 718, 730, 773–776, 1079; WS 90.
- **Failure:** Freshness is computed on GET and in Q&A (773), not on a POST replay, which is byte-identical (718). A caller that lost the response retries with the same key, as the contract requires (730), two minutes after a sanctions bundle goes live, and receives the original APPROVED blueprint with no staleness flag. A bundle activated between Tx 1 and Tx 2 produces the same unflagged approval. Three related gaps:
  - Keys are purged after 7 days while `decision_records` keeps the unique key for 7 years, so a late retry fails in Tx 2 on every attempt.
  - Replay happens before scope authorization.
  - The key is per tenant, so another principal holding the key and payload can read the decision.
- **Fix:** Byte-identity applies to the hashed `authoritative_result`; the envelope always carries live `freshness_status` and `actionable`. Re-check the active bundle pointer inside Tx 2. Authorize before replay, key by `(tenant_id, principal_id, key)`, and fall back to `decision_records` after purge. Require executors to read the decision back immediately before acting.

### GW-H-3 · `dry_run` has no contract

- **Location:** SD 101, 174, 635; WS 54.
- **Failure:** Nothing says whether a dry run writes a record, joins the chain, consumes the idempotency key or emits a blueprint. If it emits one, repeated dry runs return APPROVED blueprints that never reserved velocity, and since blueprints are unsigned an executor cannot tell them from real ones. If it writes nothing, the 5-minute canary never exercises Tx 2 and stays green while the write path is broken.
- **Fix:** Dry-run responses carry no blueprint and no resolvable `decision_id`, and `dry_run` is part of the request hash. Give the canary scope a real write path on its own chain.

### GW-H-4 · `confirm` is not atomic with the evaluation

- **Location:** SD 83, 489, 647, 692, 719, 747–751, 764–767.
- **Failure:** The spec promises both an identical `EvaluationService` pipeline and a single end-of-turn commit, without saying whether the session update joins Tx 2. If it does not, the decision and reservation commit, the optimistic lock then loses to a concurrent `reset`, and the client gets `409 STALE_SESSION_TURN` for a decision the session no longer points to. Two confirms on one proposal with different `client_message_id` values (two tabs) run two evaluations and reserve twice.
- **Fix:** Derive the evaluation key from `(session_id, proposal_id)`, never from `client_message_id`. Pass the session update and turn receipt into Tx 2, so a lost optimistic lock rolls back the decision too.

### GW-H-5 · Embeddings sit in the decision path, and `free_text_notes` contradicts zero-LLM

- **Location:** SD 151, 170, 204, 225–226, 242–244, 396–404, 477, 547.
- **Failure:** An unmapped phrase defaults to REFER (243), but a high-confidence match may attach citations only and leave APPROVED standing (242). Relative to the fail-closed baseline, a similarity score turns REFER into APPROVED, so a probabilistic component decides, against H5. Further consequences:
  - `/evaluate` depends on the embeddings provider (547), against the claim that an LLM outage touches only `/chat` (170).
  - The 5 s embeddings timeout equals the whole 5 s cutoff (151).
  - Results are not reproducible.
  - `free_text_notes` on `/evaluate` (204, 225) would put LLM extraction into an audited decision with no confirmation step.
- **Fix:** Cut both from v1. Unmapped means REFER, deterministically.

### GW-H-6 · The evidence auditor checks presence, not provenance

- **Location:** SD 28, 130, 234, 528, 1100; Portfolio D-03.
- **Exploit:** The callers are AI agents. One that supplies `evidence.delivery.confirmed_at` with a plausible date satisfies a critical rule. Field provenance exists (234) but no rule requires a level. The central refund control, that the amount does not exceed the original charge less prior refunds, cannot be checked, because the precondition port takes no original-transaction reference (528).
- **Fix:** Each critical rule declares a minimum provenance. Cross-project evidence arrives as an envelope (producer, issued-at, digest) that the gateway verifies, tested offline with producer-derived fixtures as Portfolio D-03 requires. Add the original transaction to the port input.

### GW-H-7 · Forced RLS breaks the auth lookup, and no role can manage keys

- **Location:** SD 173, 698, 1040–1046.
- **Failure:** `FORCE ROW LEVEL SECURITY` binds the table owner too. A `SECURITY DEFINER` function owned by `gw_owner`, called before any tenant context exists, sees zero `api_keys` rows, so nobody authenticates. The quick fixes (BYPASSRLS on the owner, or dropping FORCE) defeat the design. Other gaps in the same area:
  - `search_path` is not pinned, so a temp table named `api_keys` can shadow the real one.
  - RLS keyed on a setting that `gw_runtime` sets itself is no boundary against a compromised runtime, so the claim at 1046 is overstated.
  - No role can insert or revoke `api_keys`, `tenants` or `account_scopes`.
  - `/health/ready`, `gw_readonly` and data migrations run without tenant context and see nothing.
  - Child policy tables have no `tenant_id` to write a policy on.
- **Fix:** A seventh NOLOGIN role with BYPASSRLS that owns only the lookup function, with a pinned `search_path` and schema-qualified names. Grant EXECUTE to `gw_runtime` and no table privilege. Add an admin path for tenants, scopes and keys. Write the role-by-table-by-statement matrix into the spec, including which paths run without tenant context.

### GW-H-8 · The five-tuple cannot reproduce a decision

- **Location:** SD 140, 426–432, 607, 1071–1072.
- **Failure:** A REFER caused by velocity exhaustion replays as APPROVED, because the window totals at decision time are not in the vector. Also missing are the semantic outcomes, the engine configuration (staleness and validity thresholds) and the caller's scope set. Three further gaps:
  - Line 1071 stores only a redacted intent, so inputs that drove the decision, such as the counterparty reference matched against the denylist, are gone.
  - No canonical JSON form or `record_hash` field list is specified, and these hashes last seven years.
  - The replay endpoint runs current code, not the recorded `engine_code_version`.
- **Fix:** Persist the velocity snapshot and a config hash with each record. Store the full intent encrypted, not redacted. Specify canonicalization (for example RFC 8785) and the exact hashed fields. Have replay report an engine-version mismatch.

### GW-H-9 · Batch semantics are undefined where they matter

- **Location:** SD 90–92, 528, 566, 870, 955.
- **Failure:**
  - Velocity is cumulative within a batch but balance headroom is not: three 40k legs against a 50k balance each pass.
  - The aggregate summary has no precedence rule, while the cross-scope headline uses best case (566). A consumer reading only the headline executes every leg.
  - A 503 on leg 2's precondition call is not stated to abort the whole batch.
  - If leg order is normalized out of `request_hash` (955), a reordered retry replays verdicts against the wrong `leg_index`.
- **Fix:** Track balance cumulatively per source account within the batch. The batch headline is most-restrictive with explicit counts, and blueprints are per leg. Any leg's infrastructure failure returns 503 with nothing committed. Array order is part of the hash.

### GW-H-10 · Milestones 1–2 need contracts the spec does not contain

- **Location:** SD 129, 422, 510, 700–704, 789, 796, 1201–1202.
- **Failure:** A builder would have to invent all of the following, and the golden dataset would then encode the inventions:
  - The rule schema: rule types, thresholds, bands and gate order.
  - What "policy completeness" means, and precedence among overlapping evidence overrides.
  - Velocity semantics. `window_key` cannot represent a rolling 24 h window, and it is unstated whether REFER counts or whether the cap is inclusive.
  - The fee formula, who pays, and the rounding rule.
  - Tables for `ActionIntent`, the blueprint and the error codes. `SYSTEM_ERROR` appears as both a category and a code, and `DEPENDENCY_TIMEOUT` is "503 / 504".
- **Fix:** Add an appendix with these contracts before M1 starts. It is the cheapest fix on this list.

---

## Medium

### GW-M-1 · The scrubber fights the grounding checks

- **Location:** SD 234, 457, 1064, 1093.
- **Failure:** The model sees masked text, so its quotes do not exist in the raw message. It can never propose an IBAN that the scanner then finds in the raw text, which gives a conflict and a REFER on every such message. The 64-hex pattern also masks every hash in the explainer's input, and the card and EIN patterns hit order and invoice numbers.
- **Fix:** Reversible placeholders such as `<ACCT_1>`, mapped server-side. Verify quotes against the exact text the model saw, and compare with the scanner after substitution.

### GW-M-2 · Amount and date extraction

- **Location:** SD 235–237, 455, 790, 1093.
- **Failure:** `$` is not an ISO currency, yet the scanner treats it as one. A quote of "$50k" grounds any proposed value, including 5,000. "1.500" is 1,500 to a German operator and 1.5 in KWD. Relative dates are computed by the model, and those dates feed freshness thresholds.
- **Fix:** Code parses the amount from the quote and it must equal the proposal. Reject ambiguous separators, and bare `$` unless the tenant sets a default. The model emits the relative expression and code computes the date.

### GW-M-3 · "Scanner always wins" undoes the case for the LLM

- **Location:** SD 194, 202, 1093.
- **Failure:** On the spec's own example, "no longer affiliated with restricted entity", the keyword scanner fires and the model correctly does not. That is a conflict and a REFER. "Unresolved" is never defined.
- **Fix:** A conflict is resolved by an explicit, recorded operator choice per item.

### GW-M-4 · ADK behaviour the spec assumes

- **Location:** SD 445–450, 457, 462, 467, 506, 609, 1092; WS 78.
- **Failure:**
  - `output_schema` does not disable tools. The field's docstring says ADK supports "`output_schema` and `tools` together", and it does not force the transfer flags.
  - A string `instruction` is templated. `{current_utc_timestamp}` as written at 457 either raises `KeyError` or is resolved from session state, which is the interpolation line 1092 bans.
  - ADK appends its own identity sentence to the system instruction, so `prompt_sha256` of the file is not the hash of what was sent.
  - With `include_contents='none'`, replies from other agents in the same invocation are still included. "ChatService / custom BaseAgent" (445) must be one or the other.
  - Per Google's docs, `max_output_tokens` includes thinking tokens, so caps of 1,024 and 512 will truncate on thinking models. The newest Gemini models ignore a custom `temperature` without warning, so "deterministic decoding" (462) cannot be promised.
- **Fix:** Keep `tools=[]` and the transfer flags explicit. Pass the instruction as a callable (templating is skipped) or use `static_instruction`. Hash the final request in `before_model_callback` and fail closed on an unexpected value. Pin `google-adk` and the model, and add a contract test that captures the exact request.

### GW-M-5 · PII can leave through ADK before the scrubber runs

- **Location:** SD 1064, 1165.
- **Failure:** The scrubber is a `before_model_callback`, but the raw message enters the ADK session event first. ADK spans carry request and response content unless `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS` is turned off. A persistent session service would also create its own tables, against Alembic sole ownership.
- **Fix:** Scrub before calling the runner, use a throwaway in-memory session per call, and disable span content at boot.

### GW-M-6 · The explanation badge claims more than is checked

- **Location:** SD 588–591, 600, 1105–1107.
- **Failure:** The verifier checks IDs, rule codes and verdict keywords. "This payout is good to go" for a REFER passes, as do invented amounts, thresholds and deadlines, while "please refer to the list" fails a DECLINED scope. A cited rule code passes even if that rule's outcome was PASS. The sanitizer is a tag blacklist, but Streamlit renders Markdown: an image link is an automatic outbound request, and `$…$` renders amounts as LaTeX.
- **Fix:** Ship templates only in v1. If the LLM explainer stays, render prose from verified claims, require every number in the text to appear in the record, display it with `st.text`, and relabel the badge.

### GW-M-7 · Lease reclaim has no fencing token

- **Location:** SD 655–658, 690, 725.
- **Failure:** Two workers on one key cannot both commit, but only because of the unique key on `decision_records`, which GW-C-1 forces to change. The loser's outcome is unspecified and would surface as a 503. Tx 1 claims a row under REPEATABLE READ while promising "zero row locks", and a concurrent claim there raises an error that has no mapping. A worker frozen inside Tx 2 holds the scope lock indefinitely; under request-based billing Cloud Run can throttle CPU once no request is in flight.
- **Fix:** A `claim_token` checked in Tx 2 with `rowcount = 1`, and the loser replays the winner. Run Tx 1 in READ COMMITTED. Use always-allocated CPU or an idle-in-transaction timeout.

### GW-M-8 · Anchor outbox

- **Location:** SD 692–693, 718, 721, 752, 1070.
- **Failure:** The request's own post-commit submit and the drain worker can both take a `PENDING` row. The stored response is written in Tx 2, before the anchor result is known, so it cannot be byte-identical to what the first caller saw. Rows stay `PENDING` forever when anchoring is off. A bare SHA-256 of a low-entropy intent is guessable and sits in WORM storage for seven years.
- **Fix:** Insert as a leased `SUBMITTING` row when sync mode is on. Treat "object exists with the same digest" as success. Keep anchor status out of the hashed body. Anchor an HMAC under a per-tenant key.

### GW-M-9 · The human behind a confirmation is not identified

- **Location:** SD 104, 310, 1014, 1028–1029.
- **Failure:** Streamlit calls the API server-side, so the CORS allowlist does nothing. A Workbench with one key makes every operator the same `principal_id`, so session ownership and requester-versus-approver separation mean nothing. The JWT path carries no `allowed_scope_ids`, and Cloud Run identity tokens live an hour, not 5 minutes.
- **Fix:** Per-operator credentials passed through the Workbench. Defer the JWT path.

### GW-M-10 · Money rules

- **Location:** SD 235–237, 528, 870, 939, 1097.
- **Failure:** ISO and rail-declared precision can disagree, with no stated winner. The property test covers precisions `0..8`, which is crypto-scale; ISO tops out at 4 and the datasets use 0, 2 and 3. Percentage fees need a rounding rule. Pydantic's default mode accepts JSON numbers for `Decimal`.
- **Fix:** A pinned currency table in the bundle. Rail precision is a validation constraint and a mismatch is REFER. Fees round up. Amounts are JSON strings.

### GW-M-11 · Denylist matching is undefined

- **Location:** SD 129, 868.
- **Failure:** Nothing canonicalizes `counterparty_ref` before the match, so spacing or case in an IBAN evades the kill switch.
- **Fix:** One canonical form per rail, applied before matching, velocity keying and hashing. State that a denylist keyed on account reference does not catch a new account for the same entity.

### GW-M-12 · Cost and rate bounds leak

- **Location:** SD 137, 507–512, 734, 1111–1114.
- **Failure:** Failed turns (truncation, or a 409 after the model call) leave the session untouched, so they count toward neither the 0.25 cap nor the 12-turn limit. The daily budget reads a fail-open table. Rate limits and breakers are per instance, against "zero in-process state". 429 is "non-retryable" (734) and also carries `Retry-After` (1111).
- **Fix:** Record spend in its own committed write, independent of the turn outcome. Reserve 429 for rate limits.

### GW-M-13 · Gates that contradict each other

- **Location:** SD 830, 833, 859–863, 892, 929, 980, 1201.
- **Failure:** Risk tags must pass 5/5 (892) and also only 98% recall (833). The mutation gate is 10/10 (830) and also a 90% floor (929). The offline gates run in under 45 s (980), but the pyramid's own budgets sum to 65 s before a Docker build. M1 must show H1–H12 and G6 green (1201) with no API or database, so H4, H7, H9 and H11 could only pass vacuously.
- **Fix:** One threshold per metric. Scope M1's exit to the invariants a pure domain can prove.

### GW-M-14 · Requirements with no milestone

- **Location:** SD 1029, 1049–1051, 1072, 1201–1204.
- **Failure:** Embeddings, per-tenant envelope encryption (the service account has no decrypt role), KMS digest signing (nothing consumes the signature) and JWT auth appear in no milestone.
- **Fix:** Cut them from v1 or assign them.

### GW-M-15 · Session state machine drift

- **Location:** SD 362–373, 483, 491, 515, 747, 766, 1078.
- **Failure:** `RESET` and `EXPIRED` are in the enum but not the diagram, and `CLOSED` is in retention but not the enum. `EVALUATING` is a persisted phase that an atomic commit never writes; if it is written, a crash strands the session there. `410 PROPOSAL_EXPIRED` changes phase despite 515. A lost response on the turn that creates a session cannot be retried, because the client has no `session_id`.
- **Fix:** One transition table covering every enum value, crash recovery included. Let the client supply the session UUID.

---

## Low

| ID | Location | Failure | Fix |
|---|---|---|---|
| GW-L-1 | SD 151–154 vs 511, 654 | Hard cutoffs are 5 s and 20 s in the NFR table, 8 s and 25 s elsewhere | One number per path |
| GW-L-2 | SD 650 vs 155, 1172 | `/health/live` is "< 10 ms" in one place and p95 < 50 ms in two | Use the p95 figure |
| GW-L-3 | SD 648 vs 685, 725 | A concurrent duplicate "replays" in one row and gets `409 REQUEST_IN_PROGRESS` in another | State both phases |
| GW-L-4 | SD 140, 316, 390, 983 | `PAYMENT_EXECUTION_MODE` guards a capability the gateway does not have, rejects only the one string `live`, and is enforced in the anchor client | Rename to a rail-adapter mode with an allow-list |
| GW-L-5 | SD 38, 40, 422, 429, 464, 495, 515, 533, 566, 1102, 1124, 1161 | Leftover vocabulary: "empty profile" (four times), "knockout", "evidence questions", "Eligibility Discovery", "payroll", an undefined `policy_schema_version`. "M7" at line 40 is Ticket's milestone, not one of this project's four | Rename; write "Ticket M7" |
| GW-L-6 | SD 774–775 vs 1142 | After a revert to vN-1, a vN decision is neither fresh nor "superseded by a newer version" | Define staleness as "not the active bundle" |
| GW-L-7 | SD 495 vs 503 | Five chat legs "per extraction call" vs "per session" | Pick one |
| GW-L-8 | SD 316 vs 504 | Gateway "bounded retries" vs at most two model calls per turn | Zero transport retries, or count them |
| GW-L-9 | SD 1113 vs 1174 | A semaphore of 10 that fails fast vs a gate that serves 20+ concurrent chats | Align the test |
| GW-L-10 | WS 89 vs SD 750, 1041 | Orphan LLM rows are "tagged" (an UPDATE the runtime cannot do) vs "reported" | "Reported" |
| GW-L-11 | WS 78 vs SD 524–533 | "Eight ports" omits both clocks and any session or idempotency repository | List them |
| GW-L-12 | SD 1124 | Cloud Run ignores Docker `HEALTHCHECK` | Configure startup and liveness probes; liveness must not be `/health/ready` |

---

## Portfolio governance check

- **What holds.** None of Support, Payments Lab, Monitoring or Ticket references the gateway (all four were searched), so there is no circular code dependency. Risk tags from Monitoring can only tighten, and the core path works without them. Both spec files carry the Portfolio D-01 hold. Portfolio D-02 does not concern this project.
- **What does not hold.** Data ownership. The gateway claims grant headroom (GW-H-1) and approvals (GW-C-2), which Portfolio D-01 assigns to Payments Lab and Support.

## Top 3 refinements before any Milestone 1 coding

1. **Define the decision unit and its ledger.** One record per leg and scope, a scope head row that serves as both lock and chain sequence, and velocity as an append-only ledger with reserve, release and supersede entries. Resolves GW-C-1, GW-C-3, GW-H-1, GW-H-9 and GW-M-7.
2. **Close every loop by re-evaluation.** Approvals arrive as attestations on a new evaluation. Freshness is computed on every response, replays included. Executors read back before acting, and dry runs never carry a blueprint. Resolves GW-C-2, GW-H-2, GW-H-3 and GW-H-6.
3. **Cut v1, then write the missing contracts.** Remove embeddings, `free_text_notes`, the LLM explainer, JWT auth, crypto-shredding and digest signing. Then add the rule schema, canonical hashing, error codes and the role-by-table matrix. Resolves GW-H-5, GW-H-7, GW-H-8, GW-H-10 and GW-M-14.
