# Candidate Relationships

The controlled predicate vocabulary for the KRAI graph, with sample triples. Machine format: `schemas/relationship.schema.json` (this list and the schema's `predicate` enum must stay in sync). New predicates enter by explicit proposal during extraction review — never ad hoc.

## Predicates

| Predicate | Subject → Object | Meaning | Exists today as |
|---|---|---|---|
| `supersedes` | decision → decision | Replaces an earlier decision | State field `superseded (→ D-XXXX)` |
| `conflicts-with` | decision/idea → decision | Cannot both hold | Contradiction warnings, refinement findings |
| `relates-to` | any → any | Generic association (use a sharper predicate when one fits) | "Related decisions", inline `[D-####]` links |
| `decided-in` | decision → weekly-entry | Week the decision was captured | "Weekly entry" field |
| `learned-from` | knowledge-item → weekly-entry/decision | Source of a lesson/pattern | Source links `[2026-W14]`, `[D-0007]` |
| `belongs-to-domain` | knowledge-item/decision → domain | Home domain | File location, category field |
| `uses-technology` | decision/project → technology | Technology involvement | "Related technologies" field |
| `part-of-project` | decision/knowledge-item → project | Project scope | "Related projects" field |
| `derived-from` | knowledge-item → knowledge-item | Refinement/generalization of earlier knowledge | Merge notes from refinement passes |
| `supports` | knowledge-item/decision → decision | Evidence or rationale for | "Why" field citations |
| `blocks` | decision/idea → decision/idea | Prevents progress on | Follow-up actions, open questions |
| `revisits` | weekly-entry → idea/decision | A week re-opened a parked item | "Ideas to revisit", carried open questions |

Direction is always subject→object as defined; inverse edges (`superseded-by`, …) are derived at query time, not stored.

## Sample triples

From this repo's real content:

```json
{"subject": "D-0001", "predicate": "decided-in",        "object": "2026-W01",              "source": "decisions/decision_log.md#d-0001", "confidence": "stated"}
{"subject": "D-0001", "predicate": "uses-technology",   "object": "E-git",                 "source": "decisions/decision_log.md#d-0001", "confidence": "stated"}
{"subject": "D-0001", "predicate": "part-of-project",   "object": "E-krai",                "source": "decisions/decision_log.md#d-0001", "confidence": "stated"}
{"subject": "K-ARCH-001", "predicate": "learned-from",  "object": "2026-W01",              "source": "domains/architecture.md",          "confidence": "stated"}
{"subject": "K-ARCH-001", "predicate": "belongs-to-domain", "object": "E-domain-architecture", "source": "domains/architecture.md",      "confidence": "stated"}
```

From the fictional example scenario (`examples/`), showing lifecycle edges:

```json
{"subject": "D-0007", "predicate": "supersedes",       "object": "D-0003",   "source": "examples/example_decision_log.md", "confidence": "stated", "note": "streaming replaced nightly batch after SLA tightened"}
{"subject": "D-0007", "predicate": "uses-technology",  "object": "E-kafka",  "source": "examples/example_decision_log.md", "confidence": "stated"}
{"subject": "K-ARCH-002", "predicate": "supports",     "object": "D-0007",   "source": "examples/example_skill_response.md", "confidence": "implied"}
```

## Query sketches these enable

- *Everything still in force about Kafka:* nodes reached via `uses-technology → E-kafka`, filtered to state ≠ superseded/retired.
- *Why is the architecture the way it is:* walk `supersedes` chains backward from current decisions, collecting `supports` and `learned-from` edges.
- *Contradiction check for a new idea:* match the idea's entities, then look for `conflicts-with` or `supersedes` paths into decisions it touches.
