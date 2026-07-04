# Graph Roadmap

How KRAI's Markdown becomes a queryable knowledge graph, level by level. Positioning and non-negotiables: [README.md](README.md). Overall repo roadmap: `../ROADMAP.md`.

## Level 1 → 2: make the graph latent

No graph yet — just discipline that makes extraction mechanical later:

- Stable IDs everywhere (already specified: SPECIFICATION.md §3.5).
- Canonical entity registry in `entities.md` becomes real: every project/technology gets one spelling, aliases recorded.
- YAML frontmatter on weeklies and ADRs mirroring the schemas, so records parse without NLP.
- Tag hygiene at quarterly refinement.

**Test:** a script (or an assistant) can list every decision, its state, and its related entities *without* reading prose.

## Level 3: extract and store the graph

1. **Extraction.** Assistant-driven pass using `prompts/knowledge_graph_extraction_prompt.md`, constrained to `entities.md` types and `relationships.md` predicates, output conforming to `schemas/relationship.schema.json`. Human reviews the diff like any capture.
2. **Storage.** `graph/data/entities.jsonl` + `graph/data/relationships.jsonl` — plain text, diffable, committed. Regenerable from Markdown at any time; regeneration replacing hand-edits is the *intended* behavior.
3. **Incremental updates.** After each weekly capture, extract triples from just the new/changed files and append; full re-extraction quarterly to catch drift.

### Neo4j compatibility

JSONL maps directly onto property-graph form:

- Entities → nodes labeled by type: `(:Decision {id: "D-0007", state: "accepted", date: "2026-04-02"})`
- Relationships → typed edges: `(:Decision {id:"D-0007"})-[:SUPERSEDES {note: "..."}]->(:Decision {id:"D-0003"})`
- A ~50-line loader (Python + neo4j driver, or `LOAD CSV`/`apoc.load.json`) rebuilds the database from JSONL; the database is a cache, never a store.

Example query — *active decisions about Kafka*:

```cypher
MATCH (d:Decision)-[:USES_TECHNOLOGY]->(:Technology {id: "E-kafka"})
WHERE NOT (d)<-[:SUPERSEDES]-() AND d.state = "accepted"
RETURN d.id, d.decision
```

### RDF compatibility

The same JSONL serializes to Turtle under a small ontology (`krai:` namespace: classes per entity type, properties per predicate):

```turtle
@prefix krai: <https://krai.dev/ontology#> .
krai:D-0007 a krai:Decision ;
    krai:supersedes krai:D-0003 ;
    krai:usesTechnology krai:E-kafka ;
    krai:decidedIn krai:2026-W14 .
```

RDF buys SPARQL, standard tooling, and future interop (e.g. alignment with schema.org or PROV-O for provenance). Choose Neo4j *or* RDF for querying convenience — the JSONL remains the interchange format either way, so the choice is reversible.

## Level 4: GraphRAG and the reasoning layer

Retrieval becomes traversal + targeted reading:

1. **Query → entities.** Map the user's question to registry entities (string match first; embeddings as fallback).
2. **Neighborhood expansion.** Pull the k-hop subgraph around those entities, following high-value predicates first (`supersedes`, `conflicts-with`, `supports`), pruning by recency and state.
3. **Ground in Markdown.** Every triple carries its `source`; fetch those file sections — the model reads the authoritative prose, the graph only *chose* what to read.
4. **Answer with citations**, exactly per the skill's existing response patterns — Level 4 changes retrieval, not answer discipline.

Delivery: an MCP server (or equivalent tool interface) exposing `search_entities`, `expand`, and `get_sections`, so ChatGPT, Claude, Gemini, and local models all query the *same* memory. Contradiction checking becomes a mechanical pre-answer step: intersect the proposal's entities with `conflicts-with`/`supersedes` edges.

## What would prove each step worked

| Step | Proof |
|---|---|
| Level 2 | Mechanical parse of all records succeeds; zero alias collisions in registry |
| Level 3 | Graph regenerated from scratch matches committed JSONL; Kafka-style queries return correct decisions |
| Level 4 | "Have I solved this before?" answered with correct citations, no human file selection, across two different AI tools |

## Anti-goals

- No graph database as source of truth. Ever.
- No speculative edge extraction to make the graph look richer.
- No ontology astronautics: the predicate list grows only when a real query needs a predicate that doesn't exist.
