# Architecture track

These topics are formalized through `mattpocock-skills:grill-with-docs` sessions. Each one becomes its own document in this folder, and ADRs go in `docs/adr/` (see the ADR rule in [AGENTS.md](../../AGENTS.md)).

Diagrams are **Mermaid** using the **C4** levels (context → container → component), so they render on GitHub and stay readable and editable by agents. Polished visuals may be produced from the Mermaid source, but the Mermaid is the source of truth.

Guiding principle: these docs are the project's "business" layer. They are what lets a human or an AI agent go from intent, to code, to workflow without re-deriving context.

| # | Topic | Covers | Phase | Tracked by |
|---|-------|--------|-------|------------|
| 0 | AI-driven development workflow | The end-to-end SDLC run by agents, based on Anthropic's AI-native SDLC playbook: stages, entry/exit criteria per stage and how they're tracked, context engineering (CLAUDE.md/AGENTS.md, skills, docs as source of truth), which skill is canonical for each stage, and a visualization of the workflow | 0 | Designed before topic Issues existed ([doc](00-workflow.md)) |
| 1 | System architecture | C4 context and containers: clients, Supabase, Plaid, where compute runs (Edge Functions vs a Kotlin service for sync and forecasting), and the AI/MCP data-access seam (designed now, even though the AI ships in Phase 7) | 0 | [#2](https://github.com/marotta-jt/HearthLedger/issues/2) |
| 2 | Security & threat model | Auth, Plaid token storage, secrets, RLS policy testing, device data at rest, public-repo hygiene, supply-chain risk of third-party Claude Code plugins (they can ship hooks and scripts) | 0 | [#3](https://github.com/marotta-jt/HearthLedger/issues/3) |
| 3 | Data & offline-first sync | Schema ownership, migrations, local store, sync and conflict rules, Balance Snapshot jobs | 0 | [#4](https://github.com/marotta-jt/HearthLedger/issues/4) |
| 4 | KMP app architecture | Layering, async work modeling and standardization, DI and configuration | 0 | [#5](https://github.com/marotta-jt/HearthLedger/issues/5) |
| 5 | Modules & repo structure | Gradle module graph, feature vs core modules, dependency rules | 0 | [#6](https://github.com/marotta-jt/HearthLedger/issues/6) |
| 6 | Testing, CI & quality gates | Test pyramid, Plaid sandbox, ktlint, detekt, coverage, required checks | 0 | [#7](https://github.com/marotta-jt/HearthLedger/issues/7) |
| 7 | Observability & telemetry | Logging, metrics, tracing, crash reporting, sync health | 1 | Issue created in Phase 1 breakdown |
| 8 | Environments & release | **Phase 0:** dev environment for Supabase and the Plaid sandbox. **Phase 1:** production environment, Plaid production approval, app distribution. Web hosting is needed when web ships in Phase 3 ([topic 4 A12](04-kmp-app-architecture.md#decisions)); its Issue is created in the Phase 3 breakdown | 0 (dev), 1 (prod) | [#8](https://github.com/marotta-jt/HearthLedger/issues/8) (dev); prod Issue created in Phase 1 breakdown |
| 9 | UI design system | Shared design tokens across Compose and SwiftUI | 1 | Issue created in Phase 1 breakdown |
| 10 | AI governance (product) | What the in-product AI can see, what it can only suggest, and what it may never do; acting as a Member; Suggestion audit trail; MCP tool surface; model-agnostic integration | 7 | Issue created in Phase 7 breakdown |

## Rules

- **Phase** is the [roadmap](../roadmap.md) phase that needs the topic designed.
- **A topic is Designed when its Issue is closed.** The PR that merges the topic's doc closes it (`Closes #N`). There is no status column here, so the Issue is the only record.
- **Order:** within the current phase, design topics lowest number first. Every topic in a phase must be Designed before that phase's building work begins.
- **Split scope:** a topic whose scope spans two phases (topic 8) gets one Issue per phase and one doc, which is extended in the later phase.

## Repo constraints

Hosted on GitHub as a **public** repo, with CI on GitHub Actions. The data-hygiene rule lives in [AGENTS.md](../../AGENTS.md).
