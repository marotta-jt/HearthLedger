# Domain Docs

How the engineering skills should consume this repo's domain documentation.

## Layout: single-context

```
/
├── CONTEXT.md          ← glossary (terms only)
└── docs/
    ├── domain-rules.md ← how the glossary's concepts behave
    └── adr/            ← decisions, e.g. 0001-supabase-with-rls-enforced-visibility.md
```

There is no `CONTEXT-MAP.md`; this repo has one domain context.

## Before exploring

Read the files listed under "Read first" in [AGENTS.md](../../AGENTS.md), including the ADRs that touch the area you're working in. That list, and its rules on glossary vocabulary and not relitigating ADRs, are the source of truth; this file does not repeat them.

## Flag ADR conflicts

If your output contradicts an existing ADR, say so explicitly rather than silently overriding it, for example:

> _Contradicts ADR 0001 (RLS-enforced visibility), but worth reopening because…_

New terms and decisions are recorded through `mattpocock-skills:grill-with-docs` / `mattpocock-skills:domain-modeling`, as the AGENTS.md rules describe.
