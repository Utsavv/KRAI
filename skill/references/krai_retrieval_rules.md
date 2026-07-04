# KRAI Retrieval Rules

How to find the right knowledge for a question with minimal context load. Load only what the question type needs; the repository map is in `repository_structure.md`.

## Always load (small, always relevant)

- `memory/recurring_preferences.md` — constraints on every answer.
- `memory/active_focus_areas.md` — what "current project" means.

## Question type → files

| Question type | Load, in order |
|---|---|
| Architecture advice | `domains/architecture.md` → `decisions/decision_log.md` index → matching ADRs |
| Coding help | `domains/coding.md` → decision log index (category: coding/tooling) |
| Leadership advice | `domains/leadership.md` |
| Project planning | `domains/project_management.md` → `memory/active_focus_areas.md` (already loaded) |
| Product/business | `domains/business_ideas.md` → `memory/ideas_to_revisit.md` |
| AI/tooling workflow | `domains/ai_experiments.md` |
| "What did I decide about X?" | `decisions/decision_log.md` index → the specific ADR |
| "Have I solved this before?" | Matching domain file → decision log → grep `weekly/` for the topic |
| "What am I working on?" / status | `memory/active_focus_areas.md` + most recent `weekly/` file |
| "When did I…?" / timeline | `weekly/` files (grep by topic, read matching weeks) |
| Background/context about the user | `memory/long_term_memory.md` |

Questions spanning types (e.g. "plan the migration project" = architecture + project): load both, domain files first.

## Search strategy within files

1. **Decision lookup:** scan the index table in `decision_log.md` first (one line per decision); open the full entry/ADR only for hits. Match on the decision column, tags, and related-technologies.
2. **Domain lookup:** headings are stable per template — check `Important patterns`, `Recurring problems`, and `Lessons learned` sections first; `Current state` for freshness.
3. **Match on:** tags (lowercase-kebab), technology names, project names. Spellings are consistent repo-wide (SPECIFICATION.md §12) — exact match is expected to work; if it doesn't, try the obvious canonical form (e.g. `postgresql` for "Postgres") before concluding absence.
4. **Follow links one hop:** a domain entry cites `[D-0007]` or `[2026-W03]` — resolve those references when the rationale or timing matters to the answer. Don't crawl further than one hop unless needed.

## Freshness and precedence

- `domains/` and `memory/` are *currently true* (living documents). `weekly/` and `decisions/` are *history*.
- On conflict: newer accepted decision > older one (check `superseded` state); domain claim > weekly claim; anything the user says right now > the repo (but note the discrepancy so they can update KRAI).
- A decision marked `superseded` or `retired` is context, not guidance — always follow the forward link to its replacement.

## When retrieval finds nothing

Say "no prior record on this" explicitly and answer from general knowledge, fully labeled `[inference]`. Absence of a record is a useful fact — never paper over it, and never invent a plausible-sounding past decision.

## Context budget

Prefer sections over whole files where the tooling allows. Typical full load for one question should be ≤ ~5 files. Loading the entire repository is a smell — if you need everything, the question is probably "summarize my KRAI", which is its own task.
