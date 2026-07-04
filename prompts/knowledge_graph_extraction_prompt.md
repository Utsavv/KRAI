# Prompt: Knowledge Graph Extraction

Use at ROADMAP Level 3 to convert KRAI Markdown into graph triples. Provide the files to extract from, plus `graph/entities.md` and `graph/relationships.md` as the controlled vocabularies. Output is reviewed like any other AI draft before it enters `graph/data/`.

---

You are extracting a knowledge graph from my KRAI repository files. Convert the provided Markdown into entities and relationship triples.

**Entity rules:**

1. Extract entities of only these types (defined in `graph/entities.md`): decision, project, technology, pattern, lesson, person-role, domain, weekly-entry, idea.
2. Use existing IDs as node IDs where they exist (`D-0007`, `K-ARCH-001`, `2026-W03`). For entities without IDs (projects, technologies), use `E-<kebab-slug>` with the canonical spelling from `graph/entities.md`; list any entity you had to invent so I can canonicalize it.
3. One node per real-world thing — resolve aliases ("Postgres"/"PostgreSQL") to the canonical entity, never create both.

**Relationship rules:**

1. Use only the predicates defined in `graph/relationships.md` (e.g. `supersedes`, `relates-to`, `uses-technology`, `belongs-to-domain`, `learned-from`, `decided-in`, `conflicts-with`). If a needed predicate is missing, propose it in a separate "vocabulary proposals" section — do not use it yet.
2. Every triple must be traceable: include the source file and the ID or heading it came from.
3. Extract only relationships stated or directly implied by the text. Do not infer speculative links; precision beats recall here.

**Output format:** JSON Lines, one relationship object per line, conforming to `schemas/relationship.schema.json`:

```json
{"subject": "D-0007", "predicate": "supersedes", "object": "D-0003", "source": "decisions/decision_log.md#d-0007", "confidence": "stated"}
```

followed by a Markdown section listing: new entities found, vocabulary proposals, and anything ambiguous needing my review.

Files to extract from:

[PASTE OR ATTACH FILES HERE]
