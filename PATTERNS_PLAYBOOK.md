# Production AI Implementation Patterns Playbook

> Concise, implementation-level patterns distilled from prior regulated-domain systems. Captures **deltas not already spelled out** in [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md)—kept strictly short, domain-agnostic, and reusable across future financial control-plane builds.

---

## 1. Single-Budget, Zero-Leak LLM Provider Adapter
*Problem solved:* Vendor SDK default retries silently multiply wall-clock latency past request budgets, and chained SDK exceptions (`__cause__` / `exc_info=True`) leak raw user prompts/PII into logs.

- **Disable SDK retries (`max_retries=0`):** Own the single total-time retry budget in one thin adapter wrapper (`total_timeout_seconds`, per-call `connect`/`read` timeouts, and a `minimum_retry_window_seconds` guard so a retry never starts with insufficient remaining budget).
- **Inject time primitives (`clock`, `sleep`, `jitter`):** Test retry/backoff decisions deterministically in milliseconds with zero wall-clock sleeps.
- **Two validation boundaries after structured output:** Treat `status != "completed"`, explicit `refusal`, `incomplete`, and `None` parsed payloads as typed failures (`ProviderRefused`, `ProviderOutputInvalid`), then re-validate against strict domain models before returning.
- **Zero SDK exception chaining or payload logging:** Always `raise ProviderError(...) from None`, never call `logger.exception` / `exc_info=True` on SDK errors, and log only `{failure_category, attempt, model_id}`.
- **Defensive metadata parsing:** Coerce malformed token usage counts (checking `isinstance(v, bool)` before `int` in Python) to `0` rather than failing an otherwise valid response over missing billing metadata.

## 2. PII-Safe HTTP Error Boundary
*Problem solved:* Framework defaults (`FastAPI` `RequestValidationError`, `ResponseValidationError`, bare `HTTPException`) echo raw user inputs into 422 responses or emit unstructured `text/plain` 500s.

- **Uniform machine-readable error envelope:** Emit `{"error": "<stable_code>", "message": "<diagnostic>"}` across **all** error handlers (`ApiError`, `HTTPException`, `RequestValidationError`, and `ResponseValidationError`).
- **Actionable vs. non-retryable error codes:** Separate codes a caller can programmatically recover from (e.g., payload/window too long) from terminal schema or contract violations.
- **Explicit internal contract defects:** Override `ResponseValidationError` so an outbound response-model mismatch returns a structured `500` with request correlation instead of an unstructured stack trace.

## 3. Canonical SHA-256 Revision-Bound Policy Approvals
*Delta over immutable policy bundles in `SYSTEM_DESIGN.md`:*

- **Hash-bind approvals to canonical JSON:** Compute a lowercase SHA-256 digest over canonicalized (`sort_keys=True`, compact separators) policy/rule bundles and bind every `APPROVE`/`REVOKE` record to `(target_id, target_revision_sha256)`.
- **Automatic staleness transition:** Derive state purely from revision hashes (`UNAPPROVED | APPROVED | REVOKED | STALE`): changing a single byte of a spend rule (e.g., `R1–R7`) automatically invalidates prior approvals as `STALE` with fail-closed evaluation.
- **Keep it lightweight:** Implement as a small pure-function verifier (~100 LOC) rather than a sprawling offline governance subsystem before shipping the live vertical slice.

## 4. Deterministic Gates Around High-Consequence Effects
*Delta over the idempotency leases and immutable decision records in `SYSTEM_DESIGN.md`:*

- **A deterministic gate decides whether the model may pick the consequential outcome:** A closed, LLM-free grammar plus an ordered decision table returns `APPLIES | NOT_APPLICABLE | UNKNOWN`. The model's choice of the high-consequence disposition is rejected unless that decision is `APPLIES`. Quoted, hypothetical, hedged, or ambiguously parsed input resolves to `UNKNOWN`, never to first match. Seal the decision and the exact model payload in one digest before the call; re-verify afterwards by recomputing from trusted registries, not from submitted hashes.
- **Reserve before dispatch; an unknown outcome is terminal:** For non-idempotent external effects, durably record the attempt (consuming its budget slot) before sending. "Outcome unknown" is a terminal state that is reconciled by a human or a read-back, never re-sent automatically. Lease reclaim-and-retry is safe only before any external effect has been attempted.
- **A hash chain proves consistency, not authenticity:** A stale writer that reopens the store can keep appending records that chain correctly. Take an exclusive single-writer lock before store initialization and release it on close.
- **Re-check stop conditions immediately before every effect:** A hard stop (opt-out, kill switch, human takeover) commits a durable suppression that bypasses the per-entity lock. The turn already in flight re-reads it before each effect and again after any deliberate delay; a failed re-read withholds the effect. Suppression reasons only upgrade, never downgrade.
- **Validate the receipt; keep effect status separate from notification status:** Success requires a positive acknowledgement, a non-blank ID, and echoed scope and time equal to the request. Require the echo to be present: comparing it only when the field exists lets an empty receipt pass. A failed confirmation message never erases or re-triggers the effect, and model text never asserts an effect on its own.

## 5. Ingress, Outbound & Runtime Boundary Hardening
*Additional implementation deltas not spelled out in `SYSTEM_DESIGN.md`:*

- **Refuse credential reuse across roles (`503`):** Assert at boot/ingress that distinct security roles (admin token, inbound/outbound webhook secrets, upstream API token) do not share identical secret values (`len(creds) == len(set(creds))`), preventing `.env` misconfiguration from collapsing privilege boundaries.
- **Reject conflicting identity aliases & lock down local bypasses:** When an ingress payload carries synonymous fields (e.g., top-level `entity_id` and nested `entity.id`) with differing values, reject (`422`) instead of silently picking one. Gate any local auth bypass behind multiple independent conditions (explicit opt-in flag AND `env in {dev, test}` AND `dry_run` AND live LLM disabled).
- **Run outbound safety post-substitution with clause-scoped negation:** Validate outbound text *after* template/placeholder resolution to catch unresolved markers (`{...}`, `[...]`) and reject unbacked external-effect assertions clause-by-clause (splitting on `but`/`however`/`although`) so a negated first clause never licenses an affirmative second clause.
- **Cross-check config artifacts against runtime env & reject ambiguous DST instants:** Reject a loaded mapping/policy artifact whose target scope (tenant/network/location) disagrees with runtime env settings, and run that check at startup. A check that runs only when the writer is first built on the request path, or that is skipped when the env value is unset, surfaces the mismatch mid-request. When converting local cutoff times to UTC, test round-trip equality across `fold in (0, 1)` and reject unless exactly one UTC instant exists (catches both DST gaps and overlaps).
- **Never run schema init or advisory locks in per-request constructors (defect observed, never fixed):** Keep DDL and `pg_advisory_xact_lock` strictly in migration/startup paths. A store whose constructor runs `CREATE TABLE IF NOT EXISTS` under a global advisory lock, and which is built several times per request, puts that lock on the hot path; against a small pool this is a likely contention point (inferred from the code, never measured).

