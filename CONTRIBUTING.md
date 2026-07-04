# Contributing to KRAI

KRAI is a single-owner repository, so "contributing" mostly means *future you* (and AI assistants drafting on your behalf) adding content without degrading it. These are the working instructions. The binding rules live in [SPECIFICATION.md](SPECIFICATION.md) and [GOVERNANCE.md](GOVERNANCE.md); this file is the practical how-to.

## The weekly capture workflow

1. **Gather.** Skim last week's AI conversations (all tools). Optionally export/paste them into an assistant session — raw exports go under `local/` (gitignored), never committed.
2. **Extract.** Run `prompts/weekly_capture_prompt.md` against the material. The assistant drafts the weekly file.
3. **Review and redact.** Apply the GOVERNANCE.md review checklist and the SECURITY_AND_PRIVACY.md redaction rules. Edit until every line is something you'd stand behind.
4. **Save** as `weekly/<YYYY>/<YYYY>-W<WW>.md` (copy the structure from the latest weekly file or `examples/example_weekly_summary.md`).
5. **Route.** In the same sitting:
   - New decisions → next `D-<NNNN>` row in `decisions/decision_log.md`; significant ones get an ADR (copy `decisions/adr/ADR-0000-template.md`).
   - Durable insights → the matching `domains/*.md` file, with a `[<YYYY>-W<WW>]` source link.
   - Changed circumstances → update `memory/` files in place.
6. **Commit and push.**
   ```
   git add -A
   git commit -m "weekly: 2026-W07"
   git push
   ```

Time budget: 15–30 minutes. If it regularly takes longer, you are extracting too much — raise the bar, not the time.

## Adding a decision mid-week

Don't wait for the weekly if a decision is fresh:

1. Add the row to `decisions/decision_log.md` with the next free ID.
2. If significant, create the ADR now while the alternatives are still in your head.
3. Reference the decision from the weekly file when the week is captured.

## Adding or changing a domain

- New recurring theme with no home → create `domains/<name>.md` using the section structure of the existing domain files, and register it in `skill/references/repository_structure.md`.
- A domain that stays empty for a quarter → delete it (Git remembers).
- Never create a "misc" or "other" domain.

## Working with AI assistants on this repo

- Give the assistant `SPECIFICATION.md` and the relevant template/example before asking it to draft.
- Assistants draft; you commit. Never let a tool auto-commit knowledge content.
- If an assistant proposes a structural change (new sections, new conventions), that's a spec change — handle it via the GOVERNANCE.md change process, not inline.

## Style

- Direct, factual, first person where natural ("I decided…", "We chose…").
- Short sections and bullet lists over prose walls; these files are AI context, and tokens are a budget.
- Lowercase-kebab-case tags; reuse existing tags (grep `tags:` first).
- Consistent entity spellings everywhere — pick one name per project/technology and stick to it.
- Links between files are relative Markdown links; links to IDs use the bracket convention `[D-0004]`, `[2026-W01]`.

## Checklist before every commit

- [ ] Human-reviewed, not raw AI output
- [ ] No secrets, no personal data, redactions applied
- [ ] Decisions logged with IDs; weekly sections complete
- [ ] Domain/memory files updated and source-linked
- [ ] Names and tags consistent with existing content
- [ ] Boring, conventional commit message
