# KRAI Knowledge Graph

KRAI is **not** a knowledge graph today, and does not pretend to be. It is a Markdown repository (Level 1) whose authoring discipline — stable IDs, controlled tags, consistent entity names, typed cross-references — is deliberately chosen so that a graph can be *compiled from it* later without restructuring anything.

This folder holds the graph design, not graph data:

| File | Content |
|---|---|
| [entities.md](entities.md) | Candidate entity types and the (future) canonical entity registry |
| [relationships.md](relationships.md) | Candidate predicates, with sample triples |
| [graph_roadmap.md](graph_roadmap.md) | How Levels 2–4 get built: extraction, storage, Neo4j/RDF targets, GraphRAG |

## The idea in one paragraph

Every KRAI record already has a stable ID (`D-0007`, `K-ARCH-002`, `2026-W14`) and already names its relations in structured fields ("supersedes", "related technologies", "weekly entry"). A graph is those IDs as **nodes** and those fields as **typed edges**. The extraction step (see `prompts/knowledge_graph_extraction_prompt.md` and `schemas/relationship.schema.json`) makes the implicit explicit — it adds no new knowledge, only new addressability.

## Why bother

Documents answer "what did I write about X". Graphs answer structural questions documents can't:

- Which decisions touched the payments project, and which of them are still in force?
- What chain of decisions led to the current architecture — and which lesson triggered each supersession?
- What does my current proposal transitively conflict with?

These are exactly the questions the `krai-memory-advisor` skill answers slowly by reading files at Level 1, and could answer precisely by traversal at Level 4.

## Ground rules (apply at every level)

1. **Markdown is the source of truth.** Graph data is a derived, regenerable artifact — never edited by hand, never the primary store.
2. **Human-reviewed extraction.** Triples enter `graph/data/` (Level 3, JSONL) through the same review-the-diff workflow as everything else.
3. **Controlled vocabulary.** Only entity types from `entities.md` and predicates from `relationships.md`; vocabulary grows by explicit proposal, not by extraction drift.
4. **Precision over recall.** A small correct graph beats a large speculative one; `confidence: implied` is the ceiling, speculation is prohibited.
