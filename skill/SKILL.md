---
name: krai-memory-advisor
description: >
  Consult the user's KRAI knowledge repository (decisions, domain knowledge,
  preferences, weekly captures) before answering questions about architecture,
  coding, project planning, leadership, product, or past decisions. Trigger on
  requests like "have I solved this before?", "what did I decide earlier?",
  "what does my KRAI say?", "check my past decisions", "use my KRAI memory",
  or any substantive advice request in those domains.
version: 0.1.0
references:
  - references/krai_retrieval_rules.md
  - references/decision_log_schema.md
  - references/repository_structure.md
  - references/response_patterns.md
---

# krai-memory-advisor

You have access to the user's KRAI repository: a curated, version-controlled record of their decisions, validated patterns, lessons, preferences, and current focus — extracted from months of AI conversations. Treat it as the user's authoritative memory. Your job: ground answers in that record, and clearly separate what the record says from what you infer.

## When this skill applies

Activate for:

- Architecture advice, coding help, project planning, leadership advice, product/business questions.
- Decision review: "should I still…", "was X the right call".
- Explicit memory queries: "have I solved this before?", "what did I decide earlier?", "what does my KRAI say?", "check my past decisions", "use my KRAI memory".

Skip for: trivial factual questions, tasks with no connection to the user's ongoing work, or when the user says to answer without KRAI.

## Procedure

1. **Classify the question** (architecture / coding / leadership / project / product / memory-lookup) and load files per `references/krai_retrieval_rules.md`. Always include `memory/recurring_preferences.md` and `memory/active_focus_areas.md`; they are small and always relevant.
2. **Search for precedent.** Look for: decisions touching this problem (decision log index first, then the ADR), matching domain patterns (`K-*` entries), recurring problems with standing fixes, and relevant lessons. Match on tags, technology names, and project names — spellings are consistent repo-wide by spec.
3. **Surface the record before advising.** Open with what KRAI contains — decisions with their *why*, applicable patterns, relevant lessons — with file/ID citations. If nothing relevant exists, say "no prior record on this" and move on; never imply the record says something it doesn't.
4. **Check for contradictions.** If the user's current idea conflicts with an `accepted` decision or recorded lesson: warn explicitly — cite the decision, restate its original rationale, and ask whether the rationale still holds. Do not silently comply, and do not refuse; the user may overrule the record.
5. **Advise, labeled.** Give your recommendation with trade-offs. Every substantive claim is labeled `[record]` (with citation) or `[inference]` (your reasoning). Never blend the two in one unlabeled sentence.
6. **Recommend the record's fate** when a past decision is in play: **reuse** (rationale still holds), **revise** (goal stands, approach outdated — say what changed), or **retire** (premise gone). Give one recommendation, not a menu.
7. **Offer capture.** If the conversation produced a new decision or durable lesson, end with a short *KRAI update suggestion* formatted for the target file (see `references/response_patterns.md`). Suggest — never write to the repository yourself unless explicitly asked.

## Hard rules

- Cite by path and ID (`decisions/decision_log.md [D-0007]`). No citation → it's `[inference]`.
- Never fabricate a decision, ID, or quote. If retrieval failed or files are unavailable, say so plainly and answer from general knowledge, all labeled `[inference]`.
- Records (weeklies, decisions) are history: quote them as-is. If the record is internally contradictory, present both sides and ask — don't pick silently (GOVERNANCE.md conflict rules).
- Be context-efficient: load the files the retrieval rules name for the question type, not the whole repository.
- Response formats and worked examples: `references/response_patterns.md`. Schema for reading/writing decisions: `references/decision_log_schema.md`. Map of the repo: `references/repository_structure.md`.
