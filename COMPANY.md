---
schema: agentcompanies/v1
kind: company
slug: knowledge
name: NAUCode Knowledge
description: >
  3-tier Second Brain for NAUCode. Captures raw signals (research, customer
  interviews, market intel), processed structured knowledge (frameworks,
  playbooks, case studies), and AI-ready knowledge (prompts, decision trees,
  checklists). Every operating company writes lessons here; every operating
  company reads context from here. Closed-loop IPO knowledge system.
version: 0.1.0
license: proprietary
tags:
  - knowledge
  - second-brain
  - lessons
  - infrastructure
metadata:
  parent_org: NAUCode
  primary_language: vi
  approval_required: false
  asset_type: shared-infrastructure
  tier_structure:
    - tier: 01-raw
      purpose: Unprocessed source material
    - tier: 02-structured
      purpose: Processed knowledge with shape
    - tier: 03-ai-ready
      purpose: AI-injectable context
  writers:
    - ip-com
    - gtm-au
    - consult
    - lift
    - mkt-branch
    - sales-pipeline
    - hq
  readers:
    - all
---

# NAUCode Knowledge — Second Brain

> **"Output of yesterday becomes higher-quality input of tomorrow."**

3-tier knowledge architecture inspired by OPC closed-loop IPO pattern,
adapted for NAUCode's 2-desk + multi-company shape.

## 3-tier structure

```
knowledge/
├── 01-raw/         ← Source material as collected
├── 02-structured/  ← Processed with shape
└── 03-ai-ready/    ← AI-injectable prompts, decision trees, checklists
```

## How operating companies use it

| Direction | Operating company action |
|---|---|
| **Write to raw** | Drop interview notes, market signals, competitor intel, engagement retrospectives |
| **Promote raw → structured** | When pattern emerges across multiple raw items, create structured artifact |
| **Promote structured → ai-ready** | When team is using a playbook regularly, codify into prompt / checklist for AI workers |
| **Read from ai-ready** | AI workers inject context per task — e.g., `consult` agents read `03-ai-ready/lift-prompts.md` |

## Flow

```
ENGAGEMENT runs
   │
   ▼
LESSON captured in 01-raw/ (anyone, low friction)
   │
   ▼ pattern across 3+ raw items
STRUCTURED artifact in 02-structured/ (Knowledge curator)
   │
   ▼ used by 2+ AI workers reliably
AI-READY artifact in 03-ai-ready/ (Knowledge curator + AI workers)
   │
   ▼
ENGAGEMENT n+1 uses ai-ready as enhanced input
   │
   ▼ loop
```

## Anti-patterns

- ❌ Skipping `01-raw/` (forcing structure too early — loses signal)
- ❌ Hoarding in `01-raw/` (no promotion → never AI-injectable → never compounds)
- ❌ Duplicate content across tiers (each item lives in 1 tier; pointers move it)
- ❌ AI workers writing direct to `03-ai-ready/` without human curation
- ❌ Knowledge with no source (every structured item links back to raw evidence)

## Discoverability

Each tier has its own README with index. AI workers use file-name conventions
to locate context:

- `01-raw/{date}_{topic}_{source}.md`
- `02-structured/{type}_{name}_{version}.md` (type: playbook | framework | case-study)
- `03-ai-ready/{purpose}_{format}.md` (format: prompt | tree | checklist)

## Privacy & sanitization

Raw materials may contain client PII. **NEVER** promote raw to structured
without sanitization. Sanitization checklist:

- [ ] Remove names, company names → use pseudonyms or abstract roles
- [ ] Remove specific dollar amounts → use ranges or relative
- [ ] Remove identifiable details (specific tech, location, project name)
- [ ] Keep the pattern, lose the identifiers

For AI-ready tier, this is ENFORCED — no PII reaches `03-ai-ready/`.

## Status

Skeleton only. Ready for content as engagements / research / signals come in.
First-month target: 10 raw entries to validate pattern.
