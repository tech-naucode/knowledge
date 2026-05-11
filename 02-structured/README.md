# Tier 02 · Structured

Processed knowledge with shape. Each artifact has type, version, and source
links back to `01-raw/`.

## Types

| Type | Purpose | Example file |
|---|---|---|
| `playbook` | Step-by-step "do this when X" guide | `playbook_first-enterprise-discovery-call_v1.md` |
| `framework` | Conceptual structure ("how to think about Y") | `framework_certainty-vs-effort_v2.md` |
| `case-study` | Specific engagement analyzed in depth | `case-study_lcnc-pivot-decision_v1.md` |
| `pattern` | Recurring observation across cases | `pattern_pricing-objection-handling_v1.md` |

## Naming

`{type}_{name-slug}_v{N}.md`

Examples:
- `playbook_lift-discovery-week-1_v3.md`
- `framework_engagement-pricing-by-certainty_v1.md`
- `case-study_woocommerce-plugin-pivot_v1.md`
- `pattern_solution-pitch-component-3-blocker_v2.md`

## Required frontmatter

```yaml
---
type: playbook | framework | case-study | pattern
name: <human-readable>
version: 1.0
created: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
sources:
  - 01-raw/<file>.md
  - 01-raw/<file>.md
sanitized: true | false   # must be true before any 03-ai-ready promotion
applies_to:
  - <operating-company-slug>
  - ...
---
```

## Versioning

- Bump version when content materially changes
- Keep prior versions accessible (don't delete; rename to `_vN.archived.md` or keep with explicit version label)
- AI-ready artifacts (Tier 03) reference specific version → version bumps trigger Tier 03 re-check

## Promotion criteria → 03-ai-ready

- Used by 2+ AI workers reliably across 3+ runs
- Has clear injection point in agent prompt template
- Sanitized (`sanitized: true` in frontmatter)
- Curator-approved (human checkpoint)

## Sanitization checklist

Before promoting to `03-ai-ready/`:

- [ ] No client names (use pseudonyms: "FinTech client A", "Manufacturing client B")
- [ ] No specific dollar amounts (use ranges: "$10K-50K", "AUD 100K+")
- [ ] No identifiable tech/project specifics if non-public
- [ ] No identifiable individuals
- [ ] Pattern preserved, identifiers removed
