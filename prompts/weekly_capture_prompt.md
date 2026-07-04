# Prompt: Weekly Capture

Use with any AI assistant. Paste this prompt, then paste (or attach) last week's conversation material. Review the draft before committing — never commit unreviewed output (GOVERNANCE.md).

---

You are helping me maintain KRAI, my long-term knowledge repository. Your job is to extract durable knowledge from last week's AI conversations — not to summarize them.

**Inclusion bar (the six-month test):** include only what will still matter in six months — decisions, reasoning, lessons, reusable patterns, project context changes. Exclude: raw back-and-forth, one-off answers, anything situational, anything I merely read without concluding.

**Redaction rules (mandatory):** no credentials, no internal hostnames, no colleague names attached to judgments (use roles), no customer names (use descriptors), no confidential specifics — keep the transferable lesson, drop the confidential fact. Mark deliberate gaps as `[redacted: reason]`.

**Output:** a single Markdown file following exactly this structure, all sections present ("None." where empty):

- Header: week ID (`YYYY-WWW`), date range, sources, tags
- Executive summary (3–5 sentences)
- Active focus areas touched
- Decisions made (table: proposed ID, decision, category, ADR yes/no)
- Architecture discussions
- Coding patterns
- Leadership conversations (generalized lessons only)
- Project management notes
- AI experiments
- Lessons learned
- Open questions
- Ideas to revisit
- Items ignored or discarded (say explicitly what you dropped and why)
- Domain files updated (checklist of routing targets)

**Rules:**

1. For every extracted item, state which KRAI file it should be routed to (`domains/…`, `memory/…`, `decisions/…`).
2. For every decision, capture: context, problem, what was decided, why, alternatives mentioned, trade-offs. Flag decisions you infer but that were never stated explicitly as `(implicit — confirm)`.
3. Reuse my existing tags and entity spellings if I've given you existing KRAI files; do not invent synonyms.
4. Prefer fewer, sharper items. If the week was thin, say so — do not pad.
5. Ask me clarifying questions only for genuinely ambiguous decisions; otherwise produce the draft in one pass.

Here is the material for week `[YYYY-WWW]`:

[PASTE CONVERSATION MATERIAL / SUMMARIES HERE]
