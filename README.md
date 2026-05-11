# Knowledge — NAUCode Second Brain

Open `COMPANY.md` for full spec.

## Quick rules

1. **Capture is cheap; structure is expensive.** Drop into `01-raw/` first, always.
2. **Promote on pattern, not on intent.** Wait until 3+ raw items show the same pattern before creating a structured artifact.
3. **Sanitize before promoting.** PII does NOT cross the raw → structured boundary.
4. **Every structured item links back to its raw sources.** No orphan knowledge.

## Naming

- Raw: `01-raw/{YYYY-MM-DD}_{topic-slug}_{source-slug}.md`
  Example: `01-raw/2026-05-11_certainty-engine-feedback_techcorp-cto.md`
- Structured: `02-structured/{type}_{name}_{vN}.md`
  Types: `playbook`, `framework`, `case-study`, `pattern`
- AI-ready: `03-ai-ready/{purpose}_{format}.md`
  Formats: `prompt`, `tree` (decision tree), `checklist`

## Owners

Knowledge has no single owner. Operating companies write; Knowledge curator
(an AI worker — TODO) does periodic promotion + sanitization sweeps. Humans
approve `02 → 03` promotions only.
