# Prompt: Decision Extraction

Use when a conversation (or a weekly draft) contains decisions that need to be turned into proper decision-log entries and, where warranted, ADRs.

---

You are helping me maintain the decision log of KRAI, my knowledge repository. From the material below, extract every genuine decision — a choice made between alternatives — and format each as a decision record.

**What counts as a decision:** a committed choice ("we will use X", "I've decided to stop Y"). Not a decision: options discussed without commitment (list those separately as open questions), aspirations, or advice I received but didn't adopt.

**For each decision, produce:**

- **Decision ID:** next free `D-<NNNN>` (I'll tell you the last used ID, or mark as `D-XXXX`)
- **Date** (when decided, best known)
- **Category:** architecture | coding | tooling | process | leadership | product
- **Context:** the situation that forced the choice
- **Problem:** the specific question answered
- **Decision:** what was chosen, active voice, with scope
- **Why:** the actual stated rationale — do not invent a better one than I gave
- **Alternatives considered:** each with the reason it lost; include "do nothing" if it was implicitly rejected
- **Trade-offs:** what this knowingly gives up
- **Risks accepted:** with mitigations if stated
- **Expected outcome:** something checkable, with a horizon
- **Actual outcome:** `(pending)`
- **Follow-up actions**
- **Related projects / related technologies**
- **Tags:** lowercase-kebab, reusing my existing vocabulary
- **Weekly entry link**

**Also output:**

1. **ADR recommendation** per decision: does it meet the ADR bar (hard to reverse, cross-project, or will be questioned later)? Yes/no with one-line reason.
2. **Conflict check:** if I've given you my existing decision log, flag any new decision that contradicts or should supersede an existing one.
3. **Uncertainty labels:** anything you inferred rather than found stated gets `(inferred — confirm)`.

Material:

[PASTE CONVERSATION OR WEEKLY DRAFT HERE]

Last used decision ID: D-____
