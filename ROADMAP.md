# KRAI Roadmap

KRAI grows in maturity levels. Each level is strictly additive: nothing built at a lower level is thrown away, and the repo is fully useful at every level. Do not skip levels — the discipline of the lower level is the raw material of the higher one.

## Level 1 — Markdown knowledge repository (current)

**Goal:** a curated, version-controlled knowledge base maintained by hand.

- Weekly capture using `prompts/weekly_capture_prompt.md`.
- Decision log and ADRs with stable IDs.
- Domain files as living documents.
- Retrieval by reading, grep, and the `krai-memory-advisor` skill.

**Exit criteria:** 8–12 consecutive weekly captures committed; decision log has 10+ entries with outcomes starting to be filled in; the skill has been used to answer real questions.

## Level 2 — Semantic repository

**Goal:** make retrieval precise without changing authoring.

- Enforce the tag vocabulary: periodic pass to merge synonym tags (`k8s` vs `kubernetes`).
- Add YAML frontmatter to weekly files and ADRs mirroring the JSON schemas (id, date, tags, entities), enabling mechanical parsing.
- Canonical entity list: start `graph/entities.md` as a real registry (projects, systems, people-roles, technologies) with one canonical spelling each.
- Optional: local embedding index (e.g. a small script + SQLite/FAISS) built from file sections for semantic search. Rebuildable at any time from Markdown — the index is disposable, the Markdown is the source of truth.

**Exit criteria:** every file parses mechanically; entity spellings are consistent repo-wide; "find everything about X" works reliably via grep or embeddings.

## Level 3 — Personal knowledge graph

**Goal:** knowledge as entities and relationships, not just documents.

- Extraction pass (assistant-driven, human-reviewed) converts decisions, domain patterns, and memory facts into triples per `schemas/relationship.schema.json`.
- Triples stored as JSONL in `graph/data/` (plain text, diffable, in-repo).
- Load scripts for Neo4j (Cypher) and/or RDF (Turtle) generated from the JSONL — targets described in `graph/graph_roadmap.md`.
- Graph answers structural questions: "which decisions touched the payments service?", "what lessons connect to project X?"

**Exit criteria:** graph regenerable from Markdown by a repeatable process; at least decisions, projects, and technologies exist as typed nodes with edges.

## Level 4 — Reasoning layer for AI assistants

**Goal:** assistants retrieve by traversal, not just file loading.

- GraphRAG-style retrieval: a question is mapped to entities, the graph neighborhood is expanded, and only that subgraph plus the backing Markdown sections are given to the model.
- The `krai-memory-advisor` skill gains a retrieval tool (MCP server or equivalent) instead of "read these files" instructions.
- Contradiction detection becomes mechanical: new proposals are checked against `supersedes`/`conflicts-with` edges before answering.
- Multi-assistant consistency: every tool (ChatGPT, Claude, Gemini) hits the same retrieval layer, so all assistants share one memory.

**Exit criteria:** an assistant answers "have I solved this before?" with graph-backed citations without a human choosing which files to load.

## Automation backlog (any level, as needed)

Ordered by value-to-effort; none is required for KRAI to function.

1. **Weekly capture helper** — script that opens a pre-named weekly file from the template and reminds about un-logged decisions. (Trivial, do first.)
2. **CI validation** — GitHub Action that checks file naming, required sections, unique decision IDs, and schema-valid frontmatter on every push.
3. **Secret/PII scanner** — pre-commit hook (e.g. gitleaks + a denylist) enforcing SECURITY_AND_PRIVACY.md.
4. **Tag & entity linter** — flags new tags/entities not in the registry.
5. **Embedding index builder** — Level 2 semantic search.
6. **Graph extractor** — Level 3 Markdown→JSONL pipeline with human review of the diff.
7. **Retrieval server** — Level 4 MCP server exposing search + graph traversal to any compatible assistant.

## Non-goals

- KRAI will not become a general note-taking system, task manager, or journal.
- KRAI will not store raw transcripts, embeddings, or any derived index as the source of truth — Markdown in Git is always the source of truth.
- KRAI will not require a hosted service. Anything hosted must be optional and reconstructible from the repo.
