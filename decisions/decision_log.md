# Decision Log

Single index of all decisions, ordered by ID. Rules: SPECIFICATION.md §7. IDs are permanent and never reused. Significant decisions link to a full ADR in `adr/`; minor ones are fully described here.

States: `proposed` · `accepted` · `superseded (→ D-XXXX)` · `retired`

## Index

| ID | Date | Category | Decision | State | ADR | Week |
|---|---|---|---|---|---|---|
| D-0001 | 2026-01-02 | tooling | Adopt KRAI: Markdown + Git as the long-term memory layer for AI conversations | accepted | [ADR-0001](adr/ADR-0001-adopt-krai-markdown-git-memory.md) | [2026-W01](../weekly/2026/2026-W01.md) |

## Entries

Full record for each decision. Field meanings: `skill/references/decision_log_schema.md`.

---

### D-0001 — Adopt KRAI: Markdown + Git as the AI memory layer

- **Date:** 2026-01-02
- **Category:** tooling
- **State:** accepted
- **Context:** Weekly AI usage across ChatGPT, Claude, Codex, and Gemini produces valuable decisions and lessons that are lost in per-vendor chat histories.
- **Problem:** No durable, vendor-independent store of extracted knowledge exists; every new AI session starts from zero context.
- **Decision:** Maintain a private Git repository of curated Markdown (KRAI) with weekly capture, a decision log, and domain files, per SPECIFICATION.md.
- **Why:** Plain text is portable and future-proof; Git gives history and diff review; curation keeps the corpus small enough to load as AI context; works with zero automation from day one.
- **Alternatives considered:** Notion/Obsidian vault (proprietary or sync-dependent, weaker review workflow); vendor memory features (siloed, opaque, not portable); do nothing (status quo loss); full RAG/vector-DB build (premature — no corpus yet).
- **Trade-offs:** Manual weekly effort (~30 min); no semantic search initially; single-owner curation is a bottleneck by design.
- **Risks accepted:** Habit may lapse (mitigated by small time budget); confidential-data leakage risk (mitigated by SECURITY_AND_PRIVACY.md rules).
- **Expected outcome:** Within a quarter, any assistant can answer "what did I decide about X and why" from the repo.
- **Actual outcome:** *(pending — review 2026-Q2)*
- **Follow-up actions:** Complete 4 consecutive weekly captures; then reassess time budget.
- **Related projects:** krai
- **Related technologies:** git, markdown, github
- **Tags:** knowledge-management, ai-memory, tooling
- **Weekly entry:** [2026-W01](../weekly/2026/2026-W01.md)
