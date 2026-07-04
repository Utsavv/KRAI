# Decision Log Schema (skill reference)

How to read decision records in `decisions/`, and how to format a decision the user asks you to draft. Machine-readable version: `schemas/decision.schema.json`. Authoring rules: SPECIFICATION.md §7.

## Structure

- `decisions/decision_log.md` = index table (one row per decision) + full entries below it.
- `decisions/adr/ADR-<NNNN>-<slug>.md` = long-form record for significant decisions; the ADR number matches the decision number.
- IDs `D-<NNNN>` are permanent and monotonic; the highest existing ID + 1 is the next free ID.

## Fields and how to use them

| Field | Meaning | Use when advising |
|---|---|---|
| Decision ID | Stable reference `D-<NNNN>` | Cite it: `[D-0007]` |
| Date | When decided | Age matters: old decision + changed context → candidate for revise |
| Category | architecture, coding, tooling, process, leadership, product | Retrieval filter |
| Context | Situation that forced the choice | Judge whether context still holds — the key input for reuse/revise/retire |
| Problem | The question answered | Match against the user's current question |
| Decision | What was chosen, with scope | Check scope before claiming it applies |
| Why | Actual rationale | Quote when warning about contradictions — the *why* persuades, not the *what* |
| Alternatives considered | Options that lost + reasons | If user proposes a rejected alternative: surface the original rejection reason, ask if it still applies |
| Trade-offs | What was knowingly given up | Current pain listed here = anticipated, not a failure |
| Risks accepted | Known risks + mitigations | Risk materialized → expected; risk not listed → genuinely new information |
| Expected outcome | Checkable prediction + horizon | Compare with reality when reviewing a decision |
| Actual outcome | Filled in later; `(pending)` until known | `(pending)` past horizon → gently prompt the user to fill it in |
| Follow-up actions | Checklist | Unfinished items are fair to surface |
| Related projects / technologies | Entity links | Retrieval matching; future graph edges |
| Tags | lowercase-kebab | Retrieval matching |
| Weekly entry | Origin week link | Timeline questions |

## States

`proposed` → `accepted` → `superseded (→ D-XXXX)` | `retired`

- **accepted** — in force; contradicting it triggers the contradiction warning.
- **superseded** — replaced; follow the arrow to the current decision. Cite only as history.
- **retired** — premise gone, no replacement. Not guidance.
- Records are never rewritten: a change of course = a *new* decision that supersedes the old one. If the user asks you to "update" a decision to say something different, propose a superseding decision instead.

## Drafting a decision for the user

Produce all fields above, in order, with: next free ID; `Actual outcome: (pending)`; at least one real alternative and one trade-off (a decision without alternatives is a description — push back if the user gives none); tags reused from the existing vocabulary; an `(inferred — confirm)` label on anything the user didn't explicitly state. Recommend an ADR when the decision is hard to reverse, crosses projects, or will be questioned later.
