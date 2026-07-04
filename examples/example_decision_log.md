# Example: Decision Log Entry

> Fictional but realistic decision entry as it would appear in `decisions/decision_log.md`, including a later-filled outcome and a superseding decision — the lifecycle most real logs are missing. Field semantics: `skill/references/decision_log_schema.md`.

---

### D-0007 — Use Kafka as the event backbone for order processing

- **Date:** 2026-04-02
- **Category:** architecture
- **State:** accepted
- **Context:** Order-processing redesign moved to an event-driven model ([D-0002]). Design phase complete except broker selection; team has no production Kafka experience but two engineers keen to build it.
- **Problem:** Which message broker carries order events: Kafka or the cloud provider's native queue?
- **Decision:** Kafka, managed service to start. Scope: order-processing events only — not a mandate for other teams' queues.
- **Why:** Replayability is a hard requirement for reprocessing after downstream bugs; consumer groups map cleanly to the three planned consumers; ecosystem tooling (schema registry, connectors) removes work we'd otherwise build.
- **Alternatives considered:**
  1. **Provider-native queue** — simpler ops, but 14-day retention cap kills replay, and deep lock-in. Rejected on retention.
  2. **Postgres-as-queue (SKIP LOCKED)** — fine at current volume, already understood; rejected because fan-out to multiple consumers gets ugly and we'd migrate again within a year.
  3. **Do nothing (keep synchronous calls)** — the coupling problem that started the redesign; not acceptable.
- **Trade-offs:** Real operational complexity; a new technology on the team's learning budget this year (spends the novelty budget — consistent with [K-ARCH-001-style] deliberate novelty spending).
- **Risks accepted:** Team inexperience → mitigated by managed service and starting with one topic. Cost uncertainty at 10x volume → review at outcome checkpoint.
- **Expected outcome:** Order events flowing through Kafka in production by end of Q2; at least one real replay-based reprocessing performed successfully by Q3.
- **Actual outcome:** *(filled 2026-07)* In production since June. Replay used twice — once for a pricing bug, once for a consumer redeploy; both painless. Managed-service cost 20% over estimate; acceptable. Verdict: confirmed.
- **Follow-up actions:** ~~Managed vs. self-hosted analysis~~ (done → stayed managed) · Schema-registry conventions doc (open)
- **Related projects:** order-processing-redesign
- **Related technologies:** kafka, schema-registry
- **Tags:** event-driven, messaging, broker-selection
- **Weekly entry:** [2026-W14]

---

### D-0003 — Nightly batch sync for inventory counts *(superseded example)*

- **Date:** 2025-09-10
- **Category:** architecture
- **State:** superseded (→ D-0007)
- **Decision:** Sync inventory counts to the storefront via nightly batch job.
- **Why (then):** Real-time infra didn't exist; batch met the freshness SLA at the time.
- **Superseded because:** Freshness SLA tightened to minutes in 2026-Q1; D-0007's event backbone made streaming the cheaper path. Original entry unchanged — this note and the state change are the only edits, per SPECIFICATION.md §7.
