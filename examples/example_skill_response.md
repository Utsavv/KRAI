# Example: Skill Response

> Fictional example of the `krai-memory-advisor` skill answering an explicit memory query ("have I solved this before?"), using response Pattern C + D from `skill/references/response_patterns.md`. Same fictional scenario as the other examples.

---

## User

Have I solved this before? We need reliable event publication from the billing service — events must not be lost if the service crashes after the DB commit.

## Assistant (krai-memory-advisor)

**Found in your KRAI:**

- [D-0002] (2026-02): for the *order* service you adopted the **transactional outbox pattern** for exactly this problem — "events must match committed state even across crashes." Alternatives you rejected: dual writes (lost events on crash — the failure you're describing) and CDC (ruled out then because the DB's replication slots were already at capacity). `[record]`
- K-ARCH-002 (`domains/architecture.md`): "Outbox over dual writes for reliable event publication from a transactional store" — recorded as validated in production since 2026-Q2. `[record]`
- [2026-W14] weekly: reaffirmed idempotent consumers regardless of broker guarantees; the outbox relay delivers at-least-once, so billing's consumers will need the same idempotency discipline. `[record]`

Nothing billing-specific in the log (searched decisions, `domains/architecture.md`, weeklies for `billing`, `outbox`, `dual-write`).

**Review of [D-0002] for reuse here:**

- Original context — service owning a SQL DB, publishing to Kafka: matches billing. `[record]` → still true for this case. `[inference]`
- One check before copying the design: the CDC rejection was environment-specific (replication-slot capacity in the *orders* DB). If billing runs on a different database, CDC is back on the table and worth a fresh look — don't inherit a rejection whose reason doesn't apply. `[inference]`

**Verdict: REUSE** — apply the outbox pattern per D-0002; reuse the order-service relay implementation if it's extractable. If you instead pick CDC because billing's DB differs, that's a *new* decision (different context, not a reversal) — log it as D-00XX referencing D-0002, not as a supersede. `[inference]`

---

📝 **KRAI candidate** (for your next capture):
→ `decisions/decision_log.md` — D-00XX: "Outbox pattern for billing event publication (reusing D-0002 design)" (ADR: no — reuse of an existing decided pattern)
