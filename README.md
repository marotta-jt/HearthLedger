# HearthLedger

A self-built household finance app, covering net worth, transactions, budgets, goals, forecasting and an AI layer, for individual and household views with per-account privacy.

- **Stack (planned):** Kotlin Multiplatform shared logic, Jetpack Compose (Android and web via Wasm), SwiftUI (iOS), Supabase (Postgres with row-level security), Plaid.
- **Process:** an AI-native development workflow adapted from Anthropic's AI-native SDLC playbook, where every stage leaves a versioned artifact and ends in a human checkpoint. See [docs/architecture/00-workflow.md](docs/architecture/00-workflow.md).

## Docs

| Doc | Purpose |
|---|---|
| [CONTEXT.md](CONTEXT.md) | Domain glossary |
| [docs/domain-rules.md](docs/domain-rules.md) | How domain concepts behave |
| [docs/roadmap.md](docs/roadmap.md) | Build order, constraints, deferred work |
| [docs/architecture/](docs/architecture/README.md) | Architecture topics and their status |
| [docs/adr/](docs/adr/) | Architecture decision records |
| [docs/research/](docs/research/) | Sourced research notes |
| [AGENTS.md](AGENTS.md) | Entry point for AI agents |

Status: design phase, no code yet.
