# Repository Structure (skill reference)

Map of a KRAI repository for retrieval. Authoritative spec: SPECIFICATION.md.

## Layout

```
krai/
├── README.md                  # human intro — rarely needed for answering
├── SPECIFICATION.md           # format rules; consult for authoring questions
├── ROADMAP.md | GOVERNANCE.md | SECURITY_AND_PRIVACY.md | CONTRIBUTING.md | CHANGELOG.md
│
├── memory/                    # LIVING — small, always-current context
│   ├── long_term_memory.md        # stable facts about the user
│   ├── active_focus_areas.md      # current projects/themes (3–7)
│   ├── recurring_preferences.md   # standing preferences & anti-preferences
│   └── ideas_to_revisit.md        # parked ideas
│
├── decisions/                 # RECORD — append-only history
│   ├── decision_log.md            # index table + full entries, D-#### IDs
│   └── adr/                       # one ADR per significant decision
│
├── domains/                   # LIVING — knowledge by domain, K-* pattern IDs
│   ├── architecture.md  coding.md  leadership.md  project_management.md
│   ├── ai_experiments.md  business_ideas.md  learning_log.md
│   └── personal_productivity.md
│   # New domains may exist beyond this list — treat any domains/*.md as valid.
│
├── weekly/<YYYY>/<YYYY>-W<WW>.md   # RECORD — one file per week
│   └── TEMPLATE.md
│
├── prompts/                   # reusable prompts for capture/recall/refinement
├── skill/                     # this skill
├── schemas/                   # JSON Schemas of the data model
├── examples/                  # filled samples of each artifact type
└── graph/                     # knowledge-graph design (Levels 3–4)
```

## Reading rules

- **LIVING files** (`memory/`, `domains/`) state what is *currently true*; trust them over older records on conflict.
- **RECORD files** (`decisions/`, `weekly/`) are history; quote as-is, never treat a superseded entry as current guidance.
- Domain files share a fixed heading set: Purpose, Current state, Important patterns, Recurring problems, Decisions, Lessons learned, Links to weekly entries.
- Weekly files share the template in `weekly/TEMPLATE.md`; the `Decisions made` table and `Lessons learned` are usually the highest-value sections.

## ID and link conventions

- `D-####` decision · `ADR-####` its long form · `K-<DOMAIN>-###` pattern/knowledge item · `YYYY-WWW` weekly entry · `E-<slug>` graph entity.
- Bracket references like `[D-0004]`, `[2026-W01]` are citations to those records.
- Tags are lowercase-kebab; entity spellings are consistent repo-wide by spec.

## Placeholders

A young KRAI contains entries marked `(placeholder)` or "example" — illustrative structure, not real knowledge. Never cite placeholder content as the user's actual record.
