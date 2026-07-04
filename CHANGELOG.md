# Changelog

All notable changes to the KRAI specification, templates, and structure are recorded here. Knowledge-content changes (weekly captures, decisions, domain updates) are tracked by Git history, not by this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions refer to the KRAI specification version.

## [0.1.0] - 2026-07-04

### Added

- Initial repository concept and structure.
- `README.md`, `SPECIFICATION.md` v0.1, `ROADMAP.md` (maturity levels 1–4), `GOVERNANCE.md`, `SECURITY_AND_PRIVACY.md`, `CONTRIBUTING.md`.
- `memory/` living context files: long-term memory, active focus areas, recurring preferences, ideas to revisit.
- `decisions/` decision log index, ADR template, and example ADR.
- `domains/` files: architecture, coding, leadership, project management, AI experiments, business ideas, learning log, personal productivity.
- `weekly/` structure with 2026 folder and W01 starter file.
- `prompts/` templates: weekly capture, decision extraction, architecture recall, coding recall, leadership reflection, knowledge refinement, knowledge graph extraction.
- `skill/` — `krai-memory-advisor` skill: SKILL.md, OpenAI agent adapter, and reference docs (retrieval rules, decision schema, repository structure, response patterns).
- `schemas/` JSON Schemas (draft 2020-12): weekly summary, decision, knowledge item, relationship.
- `examples/` — weekly summary, decision log entry, architecture recall, skill response.
- `graph/` — knowledge graph concept: entities, relationships, and roadmap.
- `.gitignore` excluding `local/`, raw conversation exports, env files, and editor noise.
