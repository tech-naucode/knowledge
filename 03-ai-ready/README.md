# Tier 03 · AI-Ready

Knowledge in formats AI workers can inject into prompts. **No PII. Curator-gated.**

## Formats

| Format | Purpose | File pattern |
|---|---|---|
| `prompt` | Reusable prompt segment, ready to inject | `prompt_*.md` |
| `tree` | Decision tree for AI to traverse | `tree_*.md` |
| `checklist` | Yes/no items for AI self-check | `checklist_*.md` |

## Naming

`{purpose}_{format}.md`

Examples:
- `discovery-call-questions_prompt.md`
- `lead-qualification_tree.md`
- `proposal-quality-self-check_checklist.md`
- `lift-stress-test-patterns_prompt.md`
- `brand-voice-pre-publish_checklist.md`

## Required frontmatter

```yaml
---
purpose: <what AI worker uses this for>
format: prompt | tree | checklist
sourced_from:
  - 02-structured/<file>.md
last_curator_review: YYYY-MM-DD
used_by:
  - <agent-slug-1>
  - <agent-slug-2>
version: 1.0
---
```

## Quality bar

Each artifact must:

- Be self-contained (don't require AI to look elsewhere)
- Be concrete (avoid "be thoughtful" — give a specific question to ask)
- Have explicit failure modes (when this doesn't apply)
- Be version-stable (don't rewrite weekly; revise quarterly or on lesson signal)

## Anti-patterns

- ❌ Copy-paste from `02-structured/` without compression — Tier 03 should be terser
- ❌ AI workers writing here directly — humans gate this tier
- ❌ Including specific case study content — generalize first
- ❌ Soft language ("consider", "perhaps") — AI workers need actionable directives

## How AI workers inject

Example pattern in agent AGENTS.md:

```yaml
metadata:
  knowledge_imports:
    - 03-ai-ready/discovery-call-questions_prompt.md
    - 03-ai-ready/lift-stress-test-patterns_prompt.md
```

Or inline reference in operating loop:
> Before drafting, read `knowledge/03-ai-ready/proposal-quality-self-check_checklist.md`
> and verify against every item.

## Curator review cadence

- Quarterly: full sweep of all `03-ai-ready/` artifacts
- On-signal: when an artifact's source `02-structured/` version bumps, re-validate
- On-failure: if a quality gate fails due to AI worker not catching something, audit the relevant `03-ai-ready/` artifact
