# Example: Weekly Summary

> Fictional but realistic filled-in weekly file (template: `weekly/TEMPLATE.md`). IDs and projects here are illustrative and do not exist in this repo's decision log.

---

# 2026-W14

- **Week:** 2026-W14
- **Date range:** 2026-03-30 – 2026-04-05
- **Sources:** Claude (order-service design, 3 sessions), ChatGPT (team topics, hiring), Codex (migration scripts)
- **Tags:** event-driven, kafka, hiring, migrations

## Executive summary

Heavy architecture week. Settled the message broker question for the order-processing redesign after two sessions comparing Kafka against the cloud provider's native queue — chose Kafka, mostly for replay and ecosystem, accepting the ops burden. Separately, a hiring conversation produced a reusable interview-calibration lesson. Migration scripting with Codex surfaced a data-quality problem that changes the cutover plan.

## Active focus areas

- **Order-processing redesign** — broker decision closes the design phase; implementation planning next.
- **Senior hire for platform team** — loop calibrated; no other change.

## Decisions made

| ID | Decision | Category | ADR? |
|---|---|---|---|
| D-0007 | Use Kafka as the event backbone for order processing | architecture | yes — ADR-0007 |
| D-0008 | Cut over via dual-run with reconciliation, not big-bang | process | no |

## Architecture discussions

- Kafka vs. provider-native queue: decisive factors were replayability for reprocessing and consumer-group semantics; cost model was close to a wash at our volume. Rejected provider queue mainly for lock-in and 14-day retention limit. → decision D-0007, `domains/architecture.md` current state updated.
- Revisited exactly-once discussion: reaffirmed idempotent consumers regardless of broker guarantees (existing K-ARCH-002 held up — no change needed).

## Coding patterns

- Codex-generated migration scripts: generator produced correct SQL but silently assumed UTC timestamps; standing rule added — every generated migration gets a timezone assertion test. → `domains/coding.md` (new K-CODE-005).

## Leadership conversations

- Interview calibration: two interviewers scored the same candidate two levels apart; root cause was no shared rubric for "system design depth". Lesson: calibrate rubrics *before* the loop starts, with one worked example per level. → `domains/leadership.md`.

## Project management notes

- Dual-run cutover (D-0008) adds ~3 weeks but converts an unbounded risk into a bounded cost; stakeholders accepted the date change when framed that way. Framing pattern worth reusing. → `domains/project_management.md`.

## AI experiments

- Three-session pattern on Claude (context → options → decision) markedly better than one long session for architecture decisions; the model stays focused and the middle session's options table becomes the ADR's alternatives section nearly verbatim. → `domains/ai_experiments.md`.

## Lessons learned

- Data quality problems discovered during migration scripting (nulls in `legacy_order.region`) mean the source system was lying about its constraints — audit constraints before planning cutovers. → `domains/architecture.md` recurring problems.

## Open questions

- Managed Kafka vs. self-hosted — deferred to implementation planning (W15/W16); cost data still needed.
- Carried from W13: retention policy for order events — still open, now depends on D-0007's replay design.

## Ideas to revisit

- Auto-generate the ADR alternatives section from the options-table session transcript. → `memory/ideas_to_revisit.md`.

## Items ignored or discarded

- Broker benchmark numbers from vendor blogs quoted in the sessions — unverified, stale within months.
- Codex session debugging a one-off CSV export — situational, no durable pattern.
- Model-comparison chatter (which assistant "felt smarter") — no conclusion, no value.

## Domain files updated

- [x] `domains/architecture.md` — current state (broker decided), recurring problems (constraint audits)
- [x] `domains/coding.md` — K-CODE-005 timezone assertion rule
- [x] `domains/leadership.md` — interview rubric calibration lesson
- [x] `domains/project_management.md` — bounded-cost framing pattern
- [x] `domains/ai_experiments.md` — three-session decision pattern
- [x] `memory/ideas_to_revisit.md` — ADR generation idea
