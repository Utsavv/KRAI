# Example: Architecture Recall

> Fictional end-to-end example of `prompts/architecture_recall_prompt.md` in use: the user's question, and the grounded answer an assistant should produce. Continues the fictional order-processing scenario from the other examples.

---

## User

*(after attaching `memory/recurring_preferences.md`, `memory/active_focus_areas.md`, `domains/architecture.md`, `decisions/decision_log.md`)*

We're adding a notifications service that needs to react to order status changes. I'm thinking of having it poll the orders database every 30 seconds — simple, no new moving parts. Sound reasonable?

## Assistant

**From your KRAI**

- [D-0007] (2026-04): you chose Kafka as the event backbone for order processing, specifically so downstream consumers could react to order events without coupling to the orders database. State: accepted; outcome recorded as confirmed — replay used successfully twice. `[record]`
- [D-0002] (2026-02): the redesign's stated goal was removing point-to-point coupling on the orders DB. `[record]`
- `domains/architecture.md`, recurring problems: "new consumers reaching directly into service-owned databases" is listed as a pattern you keep having to unwind. `[record]`

**⚠ Contradiction check**

Polling the orders database is the pattern D-0002/D-0007 exist to eliminate: it couples the notifications service to the orders schema and adds a second reader to a DB you decided should have one owner. Your rationale then — schema autonomy and fan-out via consumer groups — applies squarely to this case. Does anything about notifications make that rationale not hold? `[inference from the cited records]`

**Recommendation — reuse D-0007**

Make notifications a Kafka consumer of the existing order-events topic:

- Fan-out is exactly what your consumer-group setup was built for; no new infrastructure. `[record: D-0007 rationale]`
- 30-second polling gives worse latency than the consumer, not better simplicity — the consumer boilerplate already exists in your two production consumers. `[inference]`
- If the concern is "notifications shouldn't need the full event firehose", filter in the consumer; a dedicated filtered topic is premature at one consumer. `[inference]`

Polling would be defensible only if notifications had to read data that never appears on the topic — in which case the gap belongs in the event schema, not in a DB dependency. `[inference]`

---

📝 **KRAI candidate** (if you proceed): `domains/architecture.md` · Recurring problems — "First instinct for new consumers is still DB polling; standing answer is the order-events topic [D-0007]."
