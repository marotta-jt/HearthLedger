# Roadmap

This is the **high-level** plan: which phases exist, in what order, and what "done" means for each. It does not say how the work is split up, or where it stands right now. Those live in GitHub (see [Tracking](#tracking)).

## Sequence

```mermaid
flowchart LR
  P0["Phase 0<br/>Foundation"] --> P1["Phase 1<br/>Accounts &<br/>Net Worth"] --> P2["Phase 2<br/>Transactions"] --> P3["Phase 3<br/>Reporting"] --> P4["Phase 4<br/>Budgets"] --> P5["Phase 5<br/>Goals"] --> P6["Phase 6<br/>Forecasting"] --> P7["Phase 7<br/>AI &<br/>automation"]
```

**Building** in a phase starts only after the previous phase's Milestone is closed. A phase's design work (its architecture topics) and its breakdown into Issues may start while the previous phase is finishing, e.g. during Phase 1's real-use trial.

## Planning levels

| Level | What it is | Where it lives | When its detail is written |
|---|---|---|---|
| **Phase** | A major capability with exit criteria | This file (definition); a GitHub Milestone (state) | Now, in this file. Exit criteria are refined when the phase starts. |
| **Unit of work** | One deliverable within a phase | A GitHub Issue in the phase's Milestone, labelled with its Risk Tier | In the phase's **breakdown session** ([Stage 0](architecture/00-workflow.md#stage-0-breakdown-per-phase)), which turns the phase into Issues. It is held once the phase is next in line. |
| **Artifacts** | Intent, spec, plan for one unit of work | `docs/work/<issue#>-slug/` (High tier) or the Issue template's fields (Low tier) | **Just in time**, when that Issue is picked up ([workflow](architecture/00-workflow.md)) |

Nothing is specified further ahead than its level requires. A deferred item gets no detail until it is promoted into a phase.

## Tracking

Every kind of state has exactly one home, and it is in GitHub, not in a doc.

| State | Home | How it changes |
|---|---|---|
| Phase | Its GitHub Milestone (open or closed) | Closed by the PR that meets the phase's last exit criterion, which ticks the **Phase exit** checklist in the PR template. This step is manual; tying it to a reviewed PR is what keeps it from being forgotten. |
| Architecture topic | Its topic Issue (open, or closed = Designed) | Closed by the PR that merges the topic's doc (`Closes #N`) |
| Unit of work | Its Issue's Stage on the project board | Set automatically from merged artifacts (once the workflow tooling exists) |

## Phases and exit criteria

Exit criteria for later phases are drafts and get refined at phase start.

### Phase 0: Foundation

Make it possible to build features safely.

- Every architecture topic Issue in the Phase 0 Milestone is closed.
- The basic workflow tooling is working: Issue templates, a PR template with a Phase exit checklist, the project board, and automatic Stage updates. A test Issue has moved through every Stage automatically.
- A dev environment exists for Supabase and the Plaid sandbox.
- A **walking skeleton** runs end to end on Android and iOS: sign in → connect a Plaid sandbox institution → see one Account balance. Web ships in Phase 3 ([topic 4 A12](architecture/04-kmp-app-architecture.md#decisions)).
- CI builds Android and iOS and compiles shared code and the Compose UI for wasmJs, and the quality gates from topic 6 are required on `main`.

### Phase 1: Accounts & Net Worth

- Household, Members, Member Roles, Account Owners and Account Visibility work. Tests prove each visibility level is enforced.
- Linked and Manual Accounts of every Account Kind can be added, with Tax Treatment, Holdings and Investment Transactions.
- Daily Balance Snapshots feed Net Worth and its history, in both the Household View and the Member View.
- Investment Return is shown per Account and per group of Accounts.
- Closed Accounts and sync-failure alerts work.
- A production environment is live, and Plaid production access is approved (topic 8's production scope).
- Both Members have used it with their real Accounts for at least 2 consecutive weeks.

### Phase 2: Transactions

Order within the phase: the basics come first and Splits come after. The Monarch import must land before Phase 3, so reports start with years of data.

- Transactions sync with Categories, Spender, Pending Transactions, Overrides, Rules and Transfer matching.
- Splits work.
- The Monarch history import works, with no duplicates across the Import Cutover.

### Phase 3: Reporting

- Cash-flow Sankey and spending trend charts work, and they respect Account Visibility.
- The portfolio allocation snapshot shows Allocation Drift against the Target Allocation and the Rebalancing Band.
- The web app ships, with the features built so far ([topic 4 A12](architecture/04-kmp-app-architecture.md#decisions)).

### Phase 4: Budgets

- The monthly Budget works, with Category Budgets, Expected Income and Rollover.
- Balance-only Accounts contribute Category totals only.

### Phase 5: Goals

- Savings Goals and Debt Payoff Goals work, with Goal Allocations and Underfunded flags.

### Phase 6: Forecasting

- Cash Flow Forecasts work from confirmed Recurring Series.
- Net Worth Forecasts work under Scenarios, with Member Profiles, Contribution Schedules, Return Models, Glide Paths and Withdrawal Strategies.
- Two Scenarios can be compared side by side.

Not required to exit: Goal Forecasts and Spending Trend Forecasts. They may land in this phase or be deferred.

### Phase 7: AI & automation

The AI ships last, but the data-access seam it uses is designed early, in architecture topic 1.

- An MCP server is available. It acts as one Member, sees only what that Member can see, offers read tools, and can propose Suggestions.
- Suggestions can be accepted or rejected, with an audit trail.
- In-app chat and Digests are built on the same layer.
- The Asset Class Mix Refresh works: quarterly, from SEC N-PORT filings with fund-of-funds look-through, delivered as Suggestions. Until then, MVP ships built-in defaults for common Vanguard, Fidelity and Schwab funds, plus manual editing.

## Constraints

- Domain constraints (e.g. USD only) live in [domain-rules.md](domain-rules.md).
- **MVP alerts:** only Institution Connection sync failures, because silently stale data destroys trust.

## Deferred (post-MVP)

- **Per-Member transaction hiding** (stretch). A Member can hide a single transaction on an Account they can otherwise fully see, from specific other Members. Motivating case: a gift bought on the joint travel card, which carries most household spending. This is deferred because Account Visibility is per Account and toward the whole Household, while this needs a per-transaction, per-viewer rule.
- **Per-Member Account Visibility**: different visibility levels for different Members (e.g. future dependents).
- **Cost-basis lots** for investment tax reporting.
- **Per-Member Budgets**: MVP has one Household Budget, which can be filtered by Spender.
- **Budget style evolution**: MVP uses Category Budgets per month. It will later evolve in one direction, either flex (fixed bills plus one flexible pool) or zero-based. The choice is made once we've used it for real.
- **Pay-period budgets**: MVP uses calendar months only.
- **Personal (per-Member) Goals**, which would allow Goals funded by Private Accounts.
- **Rebalancing guidance beyond the snapshot**: first, directing new contributions to underweight Asset Classes; then specific tax-aware trades, delivered as AI Suggestions.
- **Automated valuation of Manual Accounts** (home, vehicle). MVP updates them by hand.
- **Additional alerts** (overspent budget, large transaction, low balance), likely generated by the AI layer.
- **Alert delivery beyond the app**, such as push notifications and email.
- **Detailed retirement tax modeling**: required minimum distributions, Roth conversions, tax brackets. MVP's simplification is in [domain-rules.md](domain-rules.md).
