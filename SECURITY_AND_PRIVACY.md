# Security and Privacy

KRAI concentrates months of professional context into one place. That is its value and its risk. This document is the mandatory checklist for keeping it safe. When in doubt, leave it out — knowledge can be re-added later; a leak cannot be undone.

## 1. Keep the repository private

- The repo MUST be private. Verify: repository → Settings → visibility.
- Do not add collaborators casually; every collaborator can clone everything, forever.
- Disable forking for the repo if the hosting plan allows it.
- Never mirror KRAI to a second remote (backup services, other hosts) without confirming that remote is private too.
- Treat any tool you grant repo access (CI, AI integrations, apps) as a collaborator: it reads everything. Grant read-only, single-repo scope where possible.

## 2. Never commit secrets

Absolutely prohibited, no exceptions:

- API keys, tokens, passwords, private keys, connection strings.
- Internal URLs that embed credentials or signed parameters.
- `.env` files or exported shell history.

Rules:

- Refer to systems generically: "the payments DB", not its hostname and port.
- If a conversation snippet contains a credential, the credential is redacted at extraction time — it never enters a working copy of this repo.
- If a secret is ever committed: rotate the secret immediately. Rewriting Git history is cleanup, not remediation — assume the secret is burned.
- Recommended: a pre-commit secret scanner (e.g. gitleaks) once any automation exists (see ROADMAP.md backlog).

## 3. No raw personal data

KRAI stores *your professional knowledge*, not data about people.

- No names of colleagues attached to negative assessments. Use roles: "a senior engineer on the platform team".
- No third-party personal data (emails, phone numbers, addresses, HR matters, health, compensation).
- Leadership lessons are recorded as generalized lessons ("escalating in writing before a 1:1 damaged trust"), never as dossiers on individuals.

## 4. Handle employer-confidential content carefully

This is the highest practical risk: your AI conversations are full of work context.

- **Default posture:** record the *transferable lesson*, not the confidential specifics. "Chose an outbox pattern over dual writes for order events" is knowledge; internal system names, unreleased product plans, revenue figures, customer names, and incident details are confidential facts.
- Check your employment/IP agreement before storing work-derived content in a personal repo at all. If unclear, keep work-domain knowledge abstract and generic.
- Never paste from documents marked confidential/restricted.
- Customer or partner names: replace with descriptors ("a large retail client").
- If a project is secret, its *existence* may be confidential — don't record it, even obliquely.

## 5. Redaction rules at capture time

Redact during weekly extraction, before anything is written to a file:

| Found in conversation | Write in KRAI |
|---|---|
| Credential/token | *(never written; rotate if it was live)* |
| Internal hostname/IP | Generic: "the internal CI host" |
| Colleague name + judgment | Role only |
| Customer/partner name | Descriptor |
| Financial/legal specifics | Omit, or the abstract lesson only |
| Unreleased plans | Omit until public |

Mark deliberate redactions inline as `[redacted: reason]` so future-you knows the gap is intentional, not an omission.

## 6. .gitignore and local-only material

The repo ships with a `.gitignore` that excludes:

- `local/` — a directory for anything useful locally but never committable: raw conversation exports, scratch notes, un-redacted drafts.
- Raw export formats (`*.json` conversation dumps, `conversations/`), `.env*`, common editor/OS noise.

Workflow rule: raw conversation exports go to `local/` (or outside the repo entirely), the extracted-and-redacted weekly file is the only thing committed. Never `git add -f` anything under `local/`.

## 7. Avoid accidental publication

- Before every push, you should know the answer to "is this remote the private KRAI repo?" — configure exactly one remote.
- Never copy KRAI content into public places (blog drafts, gists, public issue trackers, conference slides) without a deliberate redaction pass.
- When giving an AI tool the repo, prefer tools that don't retain or train on your data; check the vendor's data-use settings (e.g. disable training on API/chat data where offered).
- Periodically (quarterly, with the refinement pass) re-verify repo visibility and the collaborator/integration list.

## 8. If something leaks

1. Rotate any exposed credentials immediately.
2. Make the repo private again / delete the public copy; contact the host's support to purge caches if needed.
3. Assess what was exposed using Git history — this is one reason KRAI keeps everything in Git.
4. Notify affected parties (employer, individuals) as honesty and any legal obligations require.
5. Record the incident and the corrective rule change in `decisions/` — a leak is a decision-forcing event.
