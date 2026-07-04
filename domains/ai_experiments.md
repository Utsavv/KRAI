# Domain: AI Experiments

## Purpose

What I have tried with AI tools and models: workflows, prompting techniques, tool comparisons, failure modes, and integration experiments. This domain moves fast — prune aggressively; a six-month-old model comparison is usually stale.

## Current state

> Placeholder — replace with the tools actually in rotation.

- In weekly use: ChatGPT, Claude, Codex, Gemini; KRAI is the cross-tool memory layer. [2026-W01]
- Current experiment: the KRAI weekly-capture workflow itself — measuring whether extraction stays under 30 min.

## Important patterns

- **K-AI-001 — Template-constrained extraction.** Giving a model the target template plus explicit inclusion/exclusion rules produces reviewable drafts; freeform "summarize this" does not. [2026-W01]
- **K-AI-002 — Record-vs-inference separation.** Instructing assistants to label what comes from provided context vs. their own suggestion materially improves trust; baked into `skill/references/response_patterns.md`. [2026-W01]
- *(placeholder)* **K-AI-003 — Example:** long-context dumping beats RAG below ~50 documents.

## Recurring problems

- *(placeholder)* Example: assistants confidently citing "my earlier decision" that doesn't exist — mitigated by requiring file-path citations.

## Decisions

| ID | Decision | State |
|---|---|---|
| [D-0001](../decisions/decision_log.md) | KRAI as vendor-neutral memory layer | accepted |

## Lessons learned

- Vendor memory features don't compound across tools; portable context does — the founding observation of KRAI. [2026-W01]

## Links to weekly entries

- [2026-W01](../weekly/2026/2026-W01.md)
