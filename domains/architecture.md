# Domain: Architecture

## Purpose

Durable knowledge about system design: styles, patterns that worked or failed, integration approaches, non-functional trade-offs, and the architectural decisions behind them. This file is what an assistant should read before giving me architecture advice.

## Current state

> Snapshot of my current architectural landscape and positions. Rewritten in place as things change; placeholder content below.

- Establishing KRAI itself as the memory layer for design discussions. [2026-W01]
- Example: order-processing redesign in flight — event-driven with outbox pattern decided, broker choice open. [D-0002 placeholder]

## Important patterns

Patterns I have validated or committed to, with source links.

- **K-ARCH-001 — Curation over collection for knowledge systems.** Store extracted conclusions, not raw streams; applies to logs, analytics, and KRAI alike. [2026-W01] [D-0001]
- *(placeholder)* **K-ARCH-002 — Outbox over dual writes** for reliable event publication from a transactional store. [example]

## Recurring problems

Problems that keep reappearing across projects — an assistant should check these before proposing solutions.

- *(placeholder)* Distributed transactions re-emerging in new designs; standing answer is sagas/idempotency, not 2PC.
- *(placeholder)* Premature microservice splits driven by team enthusiasm rather than coupling analysis.

## Decisions

Architecture-relevant decisions, newest first. Full records in `../decisions/decision_log.md`.

| ID | Decision | State |
|---|---|---|
| [D-0001](../decisions/decision_log.md) | KRAI: Markdown + Git as AI memory layer | accepted |

## Lessons learned

- *(placeholder)* Example: exactly-once delivery promises from brokers do not remove the need for idempotent consumers — validated the hard way. [YYYY-WWW]

## Links to weekly entries

- [2026-W01](../weekly/2026/2026-W01.md) — KRAI bootstrap; curation-over-collection principle established.
