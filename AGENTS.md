# AGENTS.md

HearthLedger is a household personal-finance app: Kotlin Multiplatform shared logic, native UI shells (Compose on Android and web, SwiftUI on iOS), Supabase, and Plaid. **No code exists yet.** The project is in its docs-first design phase.

## Read first

1. [CONTEXT.md](CONTEXT.md): the domain glossary. Use its terms exactly, and avoid the words it lists under _Avoid_.
2. [docs/architecture/README.md](docs/architecture/README.md): the architecture topics in order, with their status. The first topic whose status is "Not started" is the next one to work on.
3. [docs/architecture/00-workflow.md](docs/architecture/00-workflow.md): how work flows here (stages, artifacts, Risk Tiers, checkpoints).
4. [docs/roadmap.md](docs/roadmap.md): build order, constraints, and deferred items. Don't design deferred items into MVP.
5. [docs/adr/](docs/adr/): decisions already made. Don't relitigate them without a new ADR.

## Rules

- Design topics are settled through grill-with-docs sessions: ask the frontier of decisions as numbered questions, each with a recommended answer, and write results to docs as they settle.
- `CONTEXT.md` is a glossary only, with no implementation detail.
- Offer an ADR only when a decision is hard to reverse, surprising, and the result of a real trade-off.
- Diagrams are Mermaid (C4 levels for architecture).
- This repo is public. Never commit real financial data, credentials, or tokens; fixtures must be synthetic.
- Show the verifying command's output before claiming any work is done.
