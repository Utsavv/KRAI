# Candidate Entities

Entity types the KRAI graph will contain. At Level 1–2 these exist implicitly as IDs, tags, and consistently-spelled names in Markdown; at Level 3 they become nodes. This file doubles as the **canonical entity registry** from Level 2 onward — one spelling per entity, enforced at refinement time.

## Entity types

| Type | Node ID source | Exists today as | Example |
|---|---|---|---|
| `decision` | `D-####` | Decision log entries | `D-0007` |
| `adr` | `ADR-####` | Files in `decisions/adr/` | `ADR-0001` |
| `knowledge-item` | `K-<DOM>-###` | Pattern/lesson entries in domain files | `K-ARCH-002` |
| `weekly-entry` | `YYYY-WWW` | Files in `weekly/` | `2026-W14` |
| `domain` | `E-domain-<name>` | Files in `domains/` | `E-domain-architecture` |
| `project` | `E-<slug>` | "Related projects" fields, focus areas | `E-order-processing-redesign` |
| `technology` | `E-<slug>` | "Related technologies" fields, tags | `E-kafka` |
| `pattern` | usually a `knowledge-item` | Named patterns (outbox, saga…) | `K-ARCH-002` or `E-outbox-pattern` |
| `person-role` | `E-role-<slug>` | Generalized roles only — never named individuals (SECURITY_AND_PRIVACY.md §3) | `E-role-senior-platform-engineer` |
| `idea` | `E-idea-<slug>` | Entries in `memory/ideas_to_revisit.md` | `E-idea-embedding-search` |
| `tag` | the tag string itself | `tags:` fields | `event-driven` |

Notes:

- **Records vs. concepts.** Decisions, ADRs, knowledge items, and weeklies are *records* — their IDs already exist and are simply reused. Projects, technologies, roles, and ideas are *concepts* — they get `E-` IDs minted in this registry.
- **Tags vs. entities.** A tag describes; an entity participates. `event-driven` stays a tag; `kafka` is an entity because decisions point at it. Rule of thumb: if it appears in a "related …" field, it's an entity.
- **No people.** Individuals are never nodes. Roles may be, when a lesson genuinely attaches to a role.

## Canonical entity registry

Populated from Level 2 onward; every entry is the single allowed spelling. Aliases listed so extraction can resolve them.

| Entity ID | Type | Canonical name | Aliases |
|---|---|---|---|
| `E-krai` | project | KRAI | "the knowledge repo" |
| `E-git` | technology | Git | |
| `E-github` | technology | GitHub | |
| `E-markdown` | technology | Markdown | "md" |
| *(add as entities appear in real captures)* | | | |
