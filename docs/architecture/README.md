# Architecture track

These topics are formalized through `mattpocock-skills:grill-with-docs` sessions. Each one becomes its own document in this folder, and ADRs go in `docs/adr/` (see the ADR rule in [AGENTS.md](../../AGENTS.md)).

Diagrams are **Mermaid** using the **C4** levels (context → container → component), so they render on GitHub and stay readable and editable by agents. Polished visuals may be produced from the Mermaid source, but the Mermaid is the source of truth.

Guiding principle: these docs are the project's "business" layer. They are what lets a human or an AI agent go from intent, to code, to workflow without re-deriving context.

| # | Topic | Covers | Phase | Status |
|---|-------|--------|-------|--------|
| 0 | AI-driven development workflow | The end-to-end SDLC run by agents, based on Anthropic's AI-native SDLC playbook: stages, entry/exit criteria per stage and how they're tracked, context engineering (CLAUDE.md/AGENTS.md, skills, docs as source of truth), which skill is canonical for each stage, and a visualization of the workflow | 0 | Designed ([doc](00-workflow.md)) |
| 1 | System architecture | C4 context and containers: clients, Supabase, Plaid, where compute runs (Edge Functions vs a Kotlin service for sync and forecasting), and the AI/MCP layer between data and workflows | 0 | Not started |
| 2 | Security & threat model | Auth, Plaid token storage, secrets, RLS policy testing, device data at rest, public-repo hygiene, supply-chain risk of third-party Claude Code plugins (they can ship hooks and scripts) | 0 | Not started |
| 3 | Data & offline-first sync | Schema ownership, migrations, local store, sync and conflict rules, Balance Snapshot jobs | 0 | Not started |
| 4 | KMP app architecture | Layering, async work modeling and standardization, DI and configuration | 0 | Not started |
| 5 | Modules & repo structure | Gradle module graph, feature vs core modules, dependency rules | 0 | Not started |
| 6 | Testing, CI & quality gates | Test pyramid, Plaid sandbox, ktlint, detekt, coverage, required checks | 0 | Not started |
| 7 | Observability & telemetry | Logging, metrics, tracing, crash reporting, sync health | 1 | Not started |
| 8 | Environments & release | dev/staging/prod for Supabase and Plaid, app distribution, web hosting | 0 | Not started |
| 9 | UI design system | Shared design tokens across Compose and SwiftUI | 1 | Not started |
| 10 | AI governance (product) | What the in-product AI can see, what it can only suggest, and what it may never do; acting as a Member; Suggestion audit trail; MCP tool surface; model-agnostic integration | 7 | Not started |

**Phase** is the [roadmap](../roadmap.md) phase that needs the topic designed. A topic must be Designed before that phase's other work begins. The next topic to work on is the lowest-numbered "Not started" topic in the current phase. Topic 8 is in Phase 0 because the walking skeleton already needs dev environments for Supabase and Plaid sandbox.

## Repo constraints

Hosted on GitHub as a **public** repo, with CI on GitHub Actions. The data-hygiene rule lives in [AGENTS.md](../../AGENTS.md).
