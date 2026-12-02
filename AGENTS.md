# AGENTS.md

HearthLedger is a household personal-finance app: Kotlin Multiplatform shared logic, native UI shells (Compose on Android and web, SwiftUI on iOS), Supabase, and Plaid. **No code exists yet.** The project is in its docs-first design phase.

## Where are we?

Check these first, in order:

1. **Current phase**: the lowest-numbered open GitHub Milestone (`gh api repos/{owner}/{repo}/milestones --jq '.[] | [.number,.title,.open_issues,.closed_issues] | @tsv'`). Phases and their exit criteria are defined in [docs/roadmap.md](docs/roadmap.md).
2. **Next architecture topic**: the lowest-numbered "Not started" topic for the current phase in [docs/architecture/README.md](docs/architecture/README.md). Every topic in a phase must be Designed before that phase's other work begins.
3. **Next unit of work**: the open Issues in the current Milestone, with their Stage on the project board.

If no Milestones exist yet, the project is in Phase 0 and the Milestones still need to be created from the roadmap.

## Read first

1. [CONTEXT.md](CONTEXT.md): the domain glossary. Use its terms exactly, and avoid the words it lists under _Avoid_.
2. [docs/domain-rules.md](docs/domain-rules.md): how the glossary's concepts behave (visibility, transfers, budgets, goals, forecasting, AI).
3. [docs/architecture/README.md](docs/architecture/README.md): the architecture topics, the phase each belongs to, and their status.
4. [docs/architecture/00-workflow.md](docs/architecture/00-workflow.md): how work flows here (stages, artifacts, Risk Tiers, checkpoints).
5. [docs/roadmap.md](docs/roadmap.md): phases, their exit criteria, planning levels (what gets specified when), constraints, and deferred items. Don't design deferred items into MVP, and don't specify work before its planning level calls for it.
6. [docs/adr/](docs/adr/): decisions already made. Don't relitigate them without a new ADR.

## Rules

- Design topics are settled through `mattpocock-skills:grill-with-docs` sessions: ask the frontier of decisions as numbered questions, each with a recommended answer, and write results to docs as they settle.
- `CONTEXT.md` is a glossary only: definitions of at most two sentences, each with an _Avoid_ list, and no implementation detail. Behavior goes in `docs/domain-rules.md`.
- Offer an ADR only when a decision is hard to reverse, surprising, and the result of a real trade-off.
- Diagrams are Mermaid (C4 levels for architecture).
- This repo is public. Never commit real financial data, credentials, or tokens; fixtures must be synthetic.
- Show the verifying command's output before claiming any work is done.
