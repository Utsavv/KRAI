# Ideas to Revisit

Parking lot for ideas that are interesting but not actionable now. Reviewed quarterly (GOVERNANCE.md): each idea is **promoted** (to a focus area, decision, or domain entry), **kept** (with the review date bumped and a reason), or **deleted**. An idea kept three reviews in a row without action should probably be deleted.

Format per idea: what it is, why it might matter, what would trigger acting on it.

Last reviewed: 2026-W01

## Ideas

### Embedding-based search over KRAI

- **What:** Local script that embeds file sections and answers "find everything related to X" semantically.
- **Why it matters:** Grep breaks down once the repo passes a few hundred entries.
- **Trigger:** Retrieval misses start happening in practice, or repo exceeds ~50 weekly files. See ROADMAP.md Level 2.
- Added: 2026-W01

### CI validation of KRAI structure

- **What:** GitHub Action validating file names, required sections, unique decision IDs, schema-valid frontmatter.
- **Why it matters:** Catches drift before it compounds; makes the spec self-enforcing.
- **Trigger:** First time a malformed file is discovered weeks after commit.
- Added: 2026-W01

### (Placeholder) Example parked idea

- **What:** e.g. Internal tech-radar generated from `domains/` content.
- **Why it matters:** e.g. Would make technology positions shareable with the team.
- **Trigger:** e.g. Third time someone asks what the team's position on a technology is.
- Added: 2026-W01

## Graveyard (optional)

One-liners for deliberately killed ideas, so they aren't re-proposed:

- *(none yet)*
