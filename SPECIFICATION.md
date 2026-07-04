# KRAI Specification

Version: 0.1
Status: Draft
Applies to: this repository and any repository claiming KRAI compatibility.

This document defines KRAI as a format: the data model, folder conventions, and rules that make a KRAI repository predictable for humans and machines. Normative words: **MUST**, **SHOULD**, **MAY**.

---

## 1. Purpose

KRAI stores *durable knowledge extracted from AI conversations* in a form that is:

1. Readable and maintainable by a human with no tooling.
2. Loadable as context by any AI assistant.
3. Version-controlled, diffable, and portable.
4. Structured enough to support future semantic search and graph extraction.

KRAI is explicitly **not** a conversation archive, a note-taking app, or a second brain for everything. It captures the subset of AI-conversation output that has long-term value.

## 2. Design principles

1. **Curation over collection.** Less content, higher signal. Every entry must pass the six-month test: *would this still matter in six months?*
2. **Plain text first.** Markdown + JSON Schema only. No binary formats, no databases, no required tooling.
3. **Human in the loop.** AI may draft; a human MUST review before commit.
4. **Vendor neutrality.** No knowledge file may depend on a specific AI vendor to be interpretable.
5. **Stable addresses.** Decisions, weekly entries, and knowledge items have stable IDs so they can be referenced forever.
6. **Additive evolution.** Higher maturity levels (tags → entities → graph) extend the format; they never break Level 1 files.
7. **Context efficiency.** Files are sized and structured so an assistant can load only what a question needs.

## 3. Data model

KRAI defines four core record types. JSON Schemas live in `schemas/`.

### 3.1 Weekly summary (`schemas/weekly_summary.schema.json`)

One record per calendar week. Captures what was discussed, decided, and learned. Weekly files are **append-only history**: once committed, they are corrected only for errors, never rewritten to change the past.

### 3.2 Decision (`schemas/decision.schema.json`)

A choice that was made, with context, alternatives, and rationale. Decisions have lifecycle states: `proposed → accepted → (superseded | retired)`. Significant decisions additionally get an ADR in `decisions/adr/`.

### 3.3 Knowledge item (`schemas/knowledge_item.schema.json`)

An atomic unit of durable knowledge: a pattern, a lesson, a preference, a fact about a project. Knowledge items live inside domain files as structured sections; the schema exists so they can later be extracted automatically.

### 3.4 Relationship (`schemas/relationship.schema.json`)

A typed link between two records (`decision D-0007 supersedes D-0003`, `lesson L relates-to project P`). At Level 1–2 relationships are expressed as Markdown links and tags; the schema defines their future graph form.

### 3.5 Identifiers

| Record | ID format | Example |
|---|---|---|
| Weekly summary | `<YYYY>-W<WW>` (ISO week) | `2026-W01` |
| Decision | `D-<NNNN>` (zero-padded, monotonic) | `D-0012` |
| ADR | `ADR-<NNNN>` (matches decision number when derived from one) | `ADR-0012` |
| Knowledge item | `K-<domain-prefix>-<NNN>` | `K-ARCH-004` |
| Entity (Level 3) | `E-<slug>` | `E-payments-service` |

IDs MUST never be reused, even after retirement.

## 4. Folder conventions

| Folder | Content | Rules |
|---|---|---|
| `memory/` | Small, always-current context files | Kept short (each ≤ ~150 lines); rewritten in place; history lives in Git |
| `decisions/` | `decision_log.md` (index of all decisions) + `adr/` (one file per significant decision) | Log rows are one-line summaries; detail lives in ADRs |
| `domains/` | One file per knowledge domain | Rewritten in place as knowledge evolves; every claim links to its source week or decision |
| `weekly/<YYYY>/` | One file per week | Append-only after commit |
| `prompts/` | Reusable prompt templates | Vendor-neutral wording |
| `skill/` | Assistant skill definition | Instructions + per-vendor adapters |
| `schemas/` | JSON Schemas | Draft 2020-12 |
| `examples/` | Filled-in samples of each artifact | Generic content only |
| `graph/` | Graph design docs | No live data until Level 3 |

New domains MAY be added as new files in `domains/`; they SHOULD be registered in `skill/references/repository_structure.md`.

## 5. File naming conventions

- All lowercase, words separated by underscores: `personal_productivity.md`.
- Weekly files: `weekly/<YYYY>/<YYYY>-W<WW>.md` with zero-padded ISO week (`2026-W01.md`, `2026-W41.md`).
- ADRs: `decisions/adr/ADR-<NNNN>-<short-kebab-slug>.md` (`ADR-0001-adopt-krai.md`).
- Schemas: `<record_type>.schema.json`.
- No spaces, no dates other than the formats above, no version suffixes in filenames (Git is the version).

## 6. Weekly capture rules

1. Capture happens once per week, covering the previous ISO week. Late capture is fine; skipped weeks are recorded as a one-line file noting the skip.
2. Input is the week's AI conversations across all tools, plus anything notable outside AI chats that the author wants recorded.
3. The weekly file MUST use the template structure (see `weekly/` and `examples/example_weekly_summary.md`): executive summary, decisions, per-category notes, lessons, open questions, ideas, discarded items, and links to updated domain files.
4. Every decision listed in a weekly file MUST also be added to `decisions/decision_log.md` with the next free ID.
5. Durable insights MUST be routed into the relevant `domains/*.md` file in the same commit — the weekly file is the record of *when*, the domain file is the record of *what is currently true*.
6. The **"items to ignore or discard"** section is mandatory: writing down what was deliberately dropped prevents re-extraction of the same noise later.
7. One Git commit per weekly capture, message format: `weekly: <YYYY>-W<WW>`.

## 7. Decision log rules

1. `decisions/decision_log.md` is the single index of all decisions, ordered by ID, one table row each.
2. Every decision record captures: ID, date, category, context, problem, decision, rationale, alternatives considered, trade-offs, risks accepted, expected outcome, actual outcome (filled in later), follow-up actions, related projects, related technologies, tags, and links to the weekly entry where it originated.
3. **Significant** decisions (hard to reverse, cross-project impact, or likely to be questioned later) MUST get a full ADR in `decisions/adr/`. Minor decisions MAY live only in the log.
4. Decisions are never edited to say something different. To change course: add a new decision that **supersedes** the old one, mark the old one `superseded` with a forward link.
5. `Actual outcome` SHOULD be revisited when known — a decision log without outcomes is half a decision log.

## 8. Knowledge classification rules

Route each extracted item to exactly one primary home:

| It is a… | Goes to |
|---|---|
| Choice made between alternatives | `decisions/` |
| How-to, pattern, or technique | The matching `domains/*.md` |
| Preference or working style | `memory/recurring_preferences.md` |
| Currently-active project/theme | `memory/active_focus_areas.md` |
| Stable fact about the author's context | `memory/long_term_memory.md` |
| Idea not yet actionable | `memory/ideas_to_revisit.md` |
| Time-stamped narrative of the week | `weekly/` only |

An item MAY be *linked from* multiple places but MUST live in one. If an item fits no domain, either add a domain or discard the item — "misc" files are prohibited.

## 9. Update rules

- `memory/` and `domains/` files are **living documents**: edit in place, keep them current, rely on Git for history.
- `weekly/` and `decisions/` entries are **records**: append, don't rewrite (except typo/error fixes).
- Every substantive claim in a living document SHOULD carry a source link: the weekly entry (`[2026-W01]`) or decision (`[D-0004]`) it came from.
- When a living-document claim stops being true, delete or rewrite it in place and mention the change in the current week's file.

## 10. Retention rules

- Weekly files: kept forever (they are small and append-only).
- Decisions: kept forever; state moves to `superseded` or `retired`, entries are never deleted.
- Domain content: pruned actively. Stale content is deleted, not archived — Git history *is* the archive.
- Ideas in `ideas_to_revisit.md`: reviewed quarterly; each idea is promoted, kept with a note, or deleted.
- Target sizes: domain files ≤ ~300 lines, memory files ≤ ~150 lines. Exceeding the target is the trigger for a refinement pass (`prompts/knowledge_refinement_prompt.md`).

## 11. De-duplication rules

1. Before adding a knowledge item, search the target domain file and the decision log for an existing entry (grep by tag, technology name, or project name).
2. If a duplicate exists: **merge into the existing entry** and add the new week as an additional source link. Do not create a second entry.
3. If a new item contradicts an existing one, do not silently overwrite: either record a superseding decision, or update the entry and note the reversal in the weekly file.
4. Recurring themes appearing in 3+ weekly files SHOULD be promoted to a domain pattern or a `memory/` entry, with the weekly mentions collapsed into source links.

## 12. Search and retrieval rules

Retrieval at Level 1–2 is deliberately low-tech and MUST remain possible without tooling:

1. **Question → entry point** mapping (full rules in `skill/references/krai_retrieval_rules.md`):
   - "What did I decide…" → `decisions/decision_log.md`, then the ADR.
   - "How do I usually…" → matching `domains/*.md`.
   - "What am I working on…" → `memory/active_focus_areas.md`.
   - "When did I…" → grep `weekly/`.
2. Tags are the search index. Tags MUST be lowercase-kebab-case, drawn preferentially from the existing tag vocabulary (grep for `tags:` before inventing a tag).
3. Entity names (projects, systems, technologies) MUST be spelled consistently everywhere — consistent naming is what makes grep, embeddings, and graph extraction all work.
4. Files MUST keep their template headings so section-level retrieval works (an assistant can load only "## Decisions" from a weekly file).

## 13. Future graph compatibility

The following Level 1 disciplines exist specifically so Levels 3–4 (see `graph/graph_roadmap.md`) require no restructuring:

- Stable IDs (§3.5) become graph node IDs.
- Tags and consistently-spelled entity names become entities.
- "Related projects / related technologies / supersedes" fields become typed edges.
- The relationship schema (`schemas/relationship.schema.json`) defines the triple format extraction will target.

A KRAI repository that follows this specification can be compiled into a graph mechanically; one that doesn't must be cleaned up first. Follow the spec.

## 14. Compliance summary (checklist)

A repository is KRAI-compliant when:

- [ ] Folder layout matches §4 (extra folders allowed, missing core folders not).
- [ ] All weekly files use ISO-week naming and the weekly template sections.
- [ ] All decisions appear in `decision_log.md` with stable IDs and required fields.
- [ ] Living documents carry source links to weeks/decisions.
- [ ] No secrets, credentials, or restricted data anywhere (see SECURITY_AND_PRIVACY.md).
- [ ] Every commit touching knowledge was human-reviewed.
