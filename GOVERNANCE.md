# KRAI Governance

KRAI is a personal repository, but it still needs rules — the failure mode of personal knowledge bases is not vandalism, it is entropy: duplicates, stale claims, unreviewed AI output, and growth without curation. These rules exist to prevent that.

## Roles

- **Owner (curator).** The person whose knowledge this is. Final authority on every merge. There is exactly one.
- **AI assistants.** Draft producers. They extract, summarize, and propose; they never have commit authority over knowledge content without owner review.

## The prime rule: human review before commit

AI-drafted content (weekly summaries, decision entries, domain updates) MUST be read and edited by the owner before it is committed. The review checklist:

1. Is every claim actually true, and stated the way *I* would state it?
2. Does it pass the six-month test (durable, not situational)?
3. Are decisions recorded with real rationale, not post-hoc rationalization?
4. Is anything confidential, personal, or secret present? (See SECURITY_AND_PRIVACY.md — this check is mandatory.)
5. Are IDs, tags, and entity names consistent with existing content?

Anything that fails review is fixed or dropped, never committed "to clean up later".

## Quality gates for content

- **Weekly files:** must contain all template sections, including "items to ignore or discard". An empty section says "none" explicitly.
- **Decisions:** no decision without a stated problem, at least one alternative considered, and at least one trade-off. A decision with no alternatives is a description, not a decision.
- **Domain files:** every substantive claim carries a source link (`[2026-W03]`, `[D-0007]`). Unsourced claims are candidates for deletion during refinement.
- **Memory files:** must stay within size targets (SPECIFICATION.md §10). Exceeding size triggers a refinement pass, not a bigger file.

## Change management

- **Branching:** direct commits to the default branch are fine for routine capture. Use a branch + self-review (read the diff on GitHub) for structural changes: new domains, template changes, spec changes.
- **Commit messages:** conventional and boring — `weekly: 2026-W07`, `decision: D-0013 adopt postgres for krai index`, `domains: prune stale architecture patterns`, `spec: clarify dedup rules`.
- **Spec changes:** any change to SPECIFICATION.md, the templates, or the schemas gets its own commit, a CHANGELOG.md entry, and — if it changes how existing files must look — a note on whether old files are migrated or grandfathered.
- **Superseding, not rewriting:** records (weeklies, decisions) are never edited to change the past. New knowledge supersedes old knowledge with an explicit link.

## Recurring maintenance

| Cadence | Task |
|---|---|
| Weekly | Capture, route, commit (SPECIFICATION.md §6) |
| Monthly | Fill in `actual outcome` on decisions where the outcome is now known |
| Quarterly | Refinement pass with `prompts/knowledge_refinement_prompt.md`: dedupe, prune, merge tags, review `ideas_to_revisit.md` |
| Yearly | Re-read SPECIFICATION.md against actual practice; update whichever one is wrong |

Skipping maintenance is allowed; pretending it happened is not. If a quarter's refinement was skipped, the next one is just bigger.

## Conflict resolution

When new information contradicts recorded knowledge, precedence is:

1. A newer *reviewed decision* beats an older one (record via supersede).
2. A domain-file claim beats a weekly-file claim (domain files are "currently true"; weeklies are historical).
3. When an assistant reports a contradiction it cannot resolve, it must present both versions to the owner rather than pick one — this rule is mirrored in the skill (`skill/references/response_patterns.md`).

## Amendments to governance

This file changes by the same process as the spec: dedicated commit + CHANGELOG entry. If a rule is repeatedly ignored in practice, either start following it or change it — a governance file that doesn't match reality is worse than none.
