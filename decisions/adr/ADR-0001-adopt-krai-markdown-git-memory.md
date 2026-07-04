# ADR-0001: Adopt KRAI — Markdown + Git as the AI memory layer

- **Decision ID:** D-0001
- **Date:** 2026-01-02
- **State:** accepted
- **Category:** tooling
- **Tags:** knowledge-management, ai-memory, tooling
- **Weekly entry:** [2026-W01](../../weekly/2026/2026-W01.md)

## Context

I use several AI tools every week — ChatGPT, Claude, Codex, Gemini — for architecture design, coding, leadership thinking, and project planning. Those conversations regularly produce real decisions and lessons. Each vendor keeps its own chat history; none can see the others; none is structured for reuse. Every new session starts from zero, and I have caught myself re-deriving conclusions I had already reached months earlier in a different tool.

## Problem

Where should durable knowledge from AI conversations live so that (a) I own it, (b) any assistant can use it, and (c) it stays useful for years?

## Decision

We will maintain KRAI: a private GitHub repository of curated Markdown, with a weekly capture cadence, a decision log with stable IDs, per-domain living documents, and small always-current memory files — governed by SPECIFICATION.md. Raw transcripts are explicitly out of scope; only extracted knowledge is stored.

## Rationale

- Plain Markdown is readable by every AI tool and every human, forever; no format has better survival odds.
- Git provides versioning, diff-based review of AI-drafted content, and a full audit trail at zero infrastructure cost.
- Weekly curation keeps the corpus small enough to load directly as context, which makes the repo useful *before* any search tooling exists.
- The structure (stable IDs, tags, consistent entities) is deliberately graph-ready, so later levels (ROADMAP.md) are additive rather than a rewrite.

## Alternatives considered

1. **Notion / Obsidian / similar PKM tools** — good editors, but proprietary or sync-dependent storage, weaker review workflow than Git diffs, and another platform dependency. Rejected: violates plain-text-first.
2. **Vendor memory features (ChatGPT memory, Claude projects, Gemini context)** — zero effort, but siloed per vendor, opaque, non-portable, and not reviewable. Rejected: recreates the lock-in KRAI exists to remove.
3. **Vector DB + RAG pipeline from day one** — attractive technically, but there is no corpus yet to index, and infrastructure would outpace content. Rejected as premature; kept on the roadmap as Level 2–4.
4. **Do nothing** — the status quo silently loses compounding knowledge. Rejected: the cost is invisible but real.

## Trade-offs

- ~30 minutes of manual work weekly, indefinitely.
- No semantic search at Level 1; retrieval is reading and grep.
- Single-owner curation is a bottleneck — accepted, because unreviewed content is worse than slow content.

## Risks accepted

- **Habit lapse.** Mitigation: small time budget, one-commit workflow, skipped weeks are recorded rather than back-filled.
- **Confidential data creep.** Mitigation: mandatory redaction rules in SECURITY_AND_PRIVACY.md, private repo, gitignored `local/`.

## Expected outcome

Within one quarter: 10+ weekly files, 10+ logged decisions, and at least one real instance where an assistant reading KRAI changed or improved an answer. If capture takes >30 min/week after a month, the bar for extraction is raised.

## Actual outcome

*(pending — review 2026-Q2)*

## Follow-up actions

- [ ] Four consecutive weekly captures
- [ ] First monthly outcome-review pass
- [ ] Reassess time budget after week 4

## Related

- **Projects:** krai
- **Technologies:** git, markdown, github
- **Decisions:** —
