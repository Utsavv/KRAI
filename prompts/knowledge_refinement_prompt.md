# Prompt: Knowledge Refinement (quarterly cleanup)

Use for the quarterly refinement pass (GOVERNANCE.md). Provide the files to be refined — typically one or two domain files at a time, plus the decision log and recent weekly files for cross-checking. Output is proposals; you review and apply as diffs.

---

You are helping me refine KRAI, my knowledge repository. The goal is a smaller, sharper corpus — not reorganization for its own sake. Analyze the provided files and propose specific edits.

**Look for, in priority order:**

1. **Duplicates.** Same knowledge recorded twice (within or across files). Propose a single merged entry keeping all source links; say exactly which lines are replaced.
2. **Contradictions.** Entries that can't both be true, or domain claims contradicted by a later decision. Don't pick a winner silently — present both with sources and recommend: supersede, update, or ask me.
3. **Stale content.** Claims tied to situations that have ended, technologies no longer in use, or "current state" sections that are no longer current. Propose deletion (Git is the archive) — flag anything you're unsure about instead of guessing.
4. **Promotion candidates.** Themes appearing in 3+ weekly files that deserve a domain pattern or memory entry; propose the consolidated entry with the weekly mentions collapsed into source links.
5. **Tag and entity hygiene.** Synonym tags (`k8s`/`kubernetes`), inconsistent entity spellings, tags used once. Propose the canonical form and the full find/replace list.
6. **Size violations.** Files over target (domains ~300 lines, memory ~150): identify the lowest-value content to cut.
7. **Missing outcomes.** Decisions whose `Actual outcome` is still `(pending)` past their review horizon — list them so I can fill them in.

**Output format:** one section per finding type, each finding as: file, location, problem, proposed edit (exact replacement text), confidence (high/needs-my-input). Do not rewrite whole files.

Files to refine:

[PASTE OR ATTACH FILES HERE]
