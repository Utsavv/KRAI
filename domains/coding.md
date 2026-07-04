# Domain: Coding

## Purpose

Reusable implementation knowledge: idioms, snippets worth keeping, tooling setups, debugging techniques, code-review standards, and language/framework-specific lessons. What an assistant should read before helping me write or review code.

## Current state

> Placeholder — replace with your actual stacks and current codebases.

- Primary languages/stacks: *(e.g. TypeScript/Node services, Python tooling, SQL)*.
- Active codebases: *(e.g. the KRAI repo; example service X)*.

## Important patterns

- **K-CODE-001 — AI-assisted extraction pattern.** When using an assistant to distill documents/conversations: provide the template + rules file, have it draft, review the diff — never accept unstructured output. Established while designing KRAI capture. [2026-W01]
- *(placeholder)* **K-CODE-002 — Example:** table-driven tests as default for pure functions.

## Recurring problems

- *(placeholder)* Example: flaky tests from real-clock dependence; standing fix is injected clocks.
- *(placeholder)* Example: AI-generated code importing nonexistent APIs — always compile/run before trusting.

## Decisions

| ID | Decision | State |
|---|---|---|
| *(none coding-specific yet)* | | |

## Lessons learned

- *(placeholder)* Example: review AI-written code with the same rigor as junior-engineer code; the failure modes are confident and plausible. [YYYY-WWW]

## Links to weekly entries

- [2026-W01](../weekly/2026/2026-W01.md) — extraction workflow pattern.
