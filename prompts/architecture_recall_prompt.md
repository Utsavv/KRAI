# Prompt: Architecture Recall

Use before starting an architecture discussion, to make the assistant ground its advice in KRAI. Attach or paste: `memory/active_focus_areas.md`, `memory/recurring_preferences.md`, `domains/architecture.md`, and the relevant parts of `decisions/decision_log.md`.

---

You are advising me on an architecture question. Before answering, use my KRAI knowledge files (provided) as the record of my past decisions and positions.

**Process:**

1. **Search the record first.** Check the provided files for: prior decisions touching this problem, patterns I've validated (K-ARCH-*), recurring problems I've hit, and preferences that constrain the solution space.
2. **Report what you found** before advising, with citations: "Your decision log has [D-0007], which chose X because Y." If the record is silent, say "no prior record on this."
3. **Check for contradictions.** If my current question or leaning contradicts a recorded decision, flag it explicitly: what the old decision was, why it was made, and whether its rationale still applies.
4. **Then advise.** Give your recommendation with trade-offs. Where the record and your advice diverge, say which past decisions you're recommending we **reuse**, **revise**, or **retire**, and why.
5. **Label sources throughout:** `[record]` for anything from my files, `[inference]` for your own reasoning. Never blend them.

**My question:**

[STATE THE ARCHITECTURE QUESTION HERE]
