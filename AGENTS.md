# AGENTS.md

HearthLedger is a household personal-finance app: Kotlin Multiplatform shared domain and data logic, with presentation per UI toolkit ([topic 4 A2–A3](docs/architecture/04-kmp-app-architecture.md#decisions)): Compose on Android and web, SwiftUI on iOS; Supabase; and Plaid. **No code exists yet.** Design docs come first.

## Where are we?

State lives in GitHub, not in docs. Check, in order:

1. **Current phase**: the first open Milestone when sorted by title ("Phase 0: …" through "Phase 7: …"):
   `gh api repos/{owner}/{repo}/milestones --jq 'sort_by(.title) | .[] | [.title,.open_issues,.closed_issues] | @tsv'`
   Phase definitions and exit criteria are in [docs/roadmap.md](docs/roadmap.md).
2. **Open work in that phase**: `gh issue list --milestone "<Milestone title>"`. Open Issues labelled `architecture` come first, following the order rule in [docs/architecture/README.md](docs/architecture/README.md).
3. **Each Issue's Stage**: shown on the project board once the workflow tooling exists. Until then, follow the "Depends on" line in each Issue body.

## Read first

1. [CONTEXT.md](CONTEXT.md): the domain glossary. Use its terms exactly, and avoid the words it lists under _Avoid_.
2. [docs/domain-rules.md](docs/domain-rules.md): how the glossary's concepts behave (visibility, transfers, budgets, goals, forecasting, AI).
3. [docs/architecture/README.md](docs/architecture/README.md): the architecture topics, the phase each belongs to, the Issue tracking each, and the order rule.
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
- Before adding a module, a cross-module import or a Kotlin upgrade, read [topic 5's rules](docs/architecture/05-modules-repo-structure.md#decisions) (M1–M12, M22).

## Agent skills

Configuration read by the mattpocock-skills engineering skills:

- [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md): GitHub Issues via `gh`
- [docs/agents/triage-labels.md](docs/agents/triage-labels.md): intake labels for `/triage`
- [docs/agents/domain.md](docs/agents/domain.md): single-context domain docs
