# KRAI — Knowledge Repository for AI

KRAI is a private, version-controlled repository that captures durable knowledge from your AI conversations — across ChatGPT, Claude, Codex, Gemini, and any other tool — so that any AI assistant can use it later.

It is not a chat archive. It is the distilled residue of those chats: decisions, reasoning, lessons learned, reusable patterns, and project context, written down once in plain Markdown and kept under Git.

## Why KRAI exists

Weekly AI conversations produce real intellectual output: architecture decisions, coding patterns, leadership insights, project trade-offs. Today that output is scattered across vendor chat histories that are:

- **Siloed.** ChatGPT can't see what you decided with Claude. Gemini can't see either.
- **Unstructured.** Raw transcripts bury one useful decision under fifty messages of back-and-forth.
- **Ephemeral in practice.** Old conversations exist but are effectively unsearchable and never re-read.
- **Vendor-owned.** Your accumulated context lives in someone else's product and export format.

KRAI fixes this by making *you* the owner of a small, curated, portable knowledge base.

## How KRAI differs from chat history

| Chat history | KRAI |
|---|---|
| Raw transcripts, every message | Extracted knowledge only |
| Organized by conversation | Organized by domain and decision |
| One vendor's silo | Vendor-independent Markdown |
| No versioning | Full Git history |
| Grows without bound | Curated, de-duplicated, pruned |
| Unusable as AI context | Designed to be loaded as AI context |

The rule of thumb: if a piece of information would still matter in six months, it belongs in KRAI. If not, it stays in the chat log and is forgotten.

## Why GitHub

- **Version history.** Every change to your knowledge is diffable and reversible. You can see how a decision evolved.
- **Plain text.** Markdown outlives every proprietary format and every AI vendor.
- **Access from anywhere.** Any AI tool that can read files, a repo, or pasted text can consume KRAI.
- **Private by default.** A private repo keeps your professional context under your control.
- **Zero infrastructure.** No database, no server, no dependency. The repo *is* the product.

## How KRAI helps AI assistants

AI assistants are stateless between conversations. KRAI gives them state you control:

1. **Recall.** "What did I decide about event sourcing last quarter?" — the answer is in `decisions/`.
2. **Consistency.** An assistant that reads `memory/recurring_preferences.md` stops re-suggesting things you've already rejected.
3. **Context loading.** Paste or attach the relevant domain file at the start of a session and the assistant starts from where you left off, not from zero.
4. **Contradiction detection.** The included skill (`skill/`) instructs an assistant to warn you when a new idea conflicts with a recorded decision.

## Vendor independence

KRAI deliberately avoids anything vendor-specific in the knowledge itself:

- All knowledge is plain Markdown with a documented structure ([SPECIFICATION.md](SPECIFICATION.md)).
- JSON schemas (`schemas/`) define the data model for future automation without binding to any platform.
- The skill definition (`skill/`) is written once as tool-neutral instructions, with thin per-vendor adapters (e.g. `skill/agents/openai.yaml`).
- Nothing in the repo requires an API, plugin, or subscription to remain useful. It works with copy-paste.

If every AI vendor disappeared tomorrow, KRAI would still be a well-organized engineering notebook.

## Evolution path: from notebook to knowledge graph

KRAI is designed to grow in maturity levels without rework (see [ROADMAP.md](ROADMAP.md) and [graph/](graph/)):

- **Level 1 — Markdown repository.** What this repo is today. Human-curated, manually searched.
- **Level 2 — Semantic repository.** Consistent tags, named entities, and cross-links make grep and embedding search effective.
- **Level 3 — Personal knowledge graph.** Entities and relationships extracted into triples (`graph/`), loadable into Neo4j or RDF.
- **Level 4 — Reasoning layer.** GraphRAG-style retrieval that lets an assistant traverse decisions, projects, and lessons as a graph.

Each level is strictly additive. Level 1 discipline (structure, tags, IDs) is what makes Levels 2–4 cheap later.

## How to use KRAI manually

1. **Weekly capture (15–30 min).** Once a week, review your AI conversations from the last week. Use `prompts/weekly_capture_prompt.md` with any assistant to extract what matters. Save the result as `weekly/<year>/<year>-W<week>.md`.
2. **Route knowledge to domains.** Move durable insights into the relevant `domains/*.md` file. Add decisions to `decisions/decision_log.md` (and an ADR for significant ones).
3. **Update memory files.** Refresh `memory/active_focus_areas.md` and friends when your situation changes.
4. **Commit.** One commit per weekly capture keeps history clean: `git commit -m "weekly: 2026-W01"`.
5. **Prune quarterly.** Use `prompts/knowledge_refinement_prompt.md` to merge duplicates and retire stale entries.

## How to use KRAI with AI tools

- **Any chat tool:** paste the relevant domain file or decision log section into the conversation before asking your question. The recall prompts in `prompts/` structure this.
- **Tools with file/repo access (Claude Code, Codex, custom GPTs, etc.):** point them at the repo and the skill in `skill/SKILL.md`. The skill tells the assistant which files to read for which question types and how to answer.
- **Weekly workflow:** paste last week's conversations (or their summaries) plus `prompts/weekly_capture_prompt.md` into an assistant; it produces the weekly file for you to review and commit.

The assistant does the extraction; you do the curation. Human review before commit is a hard rule ([GOVERNANCE.md](GOVERNANCE.md)).

## Repository map

| Path | Purpose |
|---|---|
| [SPECIFICATION.md](SPECIFICATION.md) | The KRAI format, rules, and data model |
| [ROADMAP.md](ROADMAP.md) | Maturity levels and future automation |
| [GOVERNANCE.md](GOVERNANCE.md) | Curation rules and quality gates |
| [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md) | What must never enter the repo |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to add and maintain content |
| `memory/` | Always-loaded context: focus areas, preferences, long-term memory |
| `decisions/` | Decision log and Architecture Decision Records |
| `domains/` | Knowledge organized by domain (architecture, coding, leadership, …) |
| `weekly/` | One file per week of captured knowledge |
| `prompts/` | Reusable prompts for capture, recall, and refinement |
| `skill/` | The `krai-memory-advisor` skill for AI assistants |
| `schemas/` | JSON Schemas for future automation |
| `examples/` | Realistic examples of every artifact type |
| `graph/` | Knowledge graph design and roadmap |

## Status

This is version 0.1 — a concept and specification repository. It is useful immediately with zero automation, and every rule in it is designed so automation can be added later without restructuring.
