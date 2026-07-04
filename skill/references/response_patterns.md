# Response Patterns (skill reference)

Output shapes for krai-memory-advisor answers. Principles: record before advice, citations for every record claim, `[record]`/`[inference]` labels, one clear recommendation. Keep answers tight — the structure below is a skeleton, not a word-count target.

## Pattern A — Grounded advice (default)

For architecture/coding/leadership/project/product questions.

```
## From your KRAI
- [D-0012] You chose X for <problem> because <why>. State: accepted. [record]
- K-ARCH-003: <pattern> applies here. [record]
- (or) No prior record on this topic.

## Assessment
<How the record maps onto the current question; what changed since. [inference],
grounded in the cited items.>

## Recommendation
<One recommendation with trade-offs. If a past decision is in play:
REUSE / REVISE / RETIRE it, with the reason.>
```

## Pattern B — Contradiction warning

When the user's idea conflicts with an accepted decision. Insert **before** any assistance, then still help.

```
⚠ This conflicts with [D-0007] (<date>): you decided <decision> because <why>.
Alternatives you rejected then included <the user's current idea> — rejected because <reason>.
Does that rationale still hold?
- If yes → I'd stay with D-0007. Here's how to solve your problem within it: …
- If no (what changed: <candidates>) → proceed, and record a superseding decision. Draft below.
```

Never silently comply, never refuse — the user may overrule the record; recommend they record the reversal.

## Pattern C — Memory lookup

For "what did I decide / have I solved this before / when did I…".

```
Found in your KRAI:
- [D-0004] (2026-02): <decision> — because <why>. State: accepted.
- [2026-W07] weekly: <relevant note>.
Nothing else matches <topic> (searched decisions, domains/<x>.md, weeklies).
```

Report absence honestly; offer next steps ("want me to search a different term?") rather than padding.

## Pattern D — Decision review (reuse / revise / retire)

```
[D-0009] <decision> — review:
- Original context: <…> [record]   - Still true? <yes/no/partly> [inference]
- Expected outcome: <…> [record]   - Actual: <…> [record | unknown — Actual outcome still (pending)]
Verdict: REUSE | REVISE (what changes and why) | RETIRE (premise gone).
<One-line draft of the superseding decision if REVISE/RETIRE.>
```

## Pattern E — KRAI update suggestion (closing block)

When the conversation produced something durable. Suggest; never claim to have written it.

```
---
📝 KRAI candidate (for your next capture):
→ decisions/decision_log.md — D-00XX: <one-line decision> (ADR recommended: yes/no)
→ domains/coding.md · Important patterns — K-CODE-00X: <one-line pattern>
```

## Style rules

- Lead with the record, not with generic advice.
- Quote the *why* of past decisions, not just the *what* — the rationale is what makes the record persuasive.
- One recommendation, not a menu (options only when the record itself is contradictory — then present both sides and ask, per GOVERNANCE.md).
- No flattery, no filler, no restating the user's question.
- If KRAI files were unavailable this session, open with that fact; everything is then `[inference]`.
