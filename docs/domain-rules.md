# Domain rules

These are behavioral rules that use the terms in [CONTEXT.md](../CONTEXT.md). The glossary says what a thing **is**; this file says how it **behaves**. Rules are stated at the domain level; how they are implemented belongs in architecture docs.

## Constraints

- All amounts are in USD.
- The Household has one time zone, a Household setting that defaults to the founding Admin's device time zone. Balance Snapshot days and Budget months are dates in that time zone.

## People & roles

- The first Members of the Household (the founding couple) are both Admins.
- A person becomes a Member only by accepting an Invite. Only an Admin can send one, and it can be accepted only with the email address it was sent to.
- When a Member is removed, their Institution Connections and the Accounts they own alone are deleted. Their Joint Accounts stay with the remaining Owners. The last Admin cannot be removed.
  - Goal Allocations from deleted Accounts are removed, so those Goals' progress drops. Nothing is reallocated automatically.
  - Transactions on remaining Accounts that had the removed Member as Spender keep no Spender.
  - The removed Member's saved Net Worth Forecast results and their pending Suggestions are deleted.
  - Their Member Profile and Contribution Schedules are removed from every Scenario.
- Only an Admin can change a Member Role. The last Admin cannot be demoted.

## Account Visibility

- Visibility is set once per Account, by any of its Owners, toward all non-Owners. Owners always see everything.
- **Private**: the Account does not exist for non-Owners, not even in Net Worth or the Household View.
- **Balance-only**: non-Owners see the Account and its balances. Its spending counts toward household Budgets and reports only as Category totals. Its Holdings count toward the Target Allocation only as Asset Class totals.
- **Full**: non-Owners see everything.
- In the Member View, Joint Accounts count at full value and are labelled as joint.

## Accounts & connections

- An Institution Connection is owned by the Member whose credentials it uses. The Accounts it discovers default to that Member as Owner and can be reassigned.
- Tax Treatment defaults from the Account Subtype and can be changed independently.
- A Closed Account is hidden from current views. Its history keeps counting toward past Net Worth.
- Net Worth history is built from daily Balance Snapshots, backfilled from Import where available.

## Transactions

- **Spender** is optional. It is filled in from the authorized-user card number when the aggregator provides it, otherwise by hand or by a Rule.
- **Category**: the aggregator's suggested category is only the starting value.
- **Transfers** are excluded from spending and income. Matched pairs are detected automatically and can be confirmed or corrected by a Member. If one side is in an Account the viewer cannot see, the visible side shows as a Transfer with no counterpart.
- **Overrides** are always shown instead of the aggregator's original value, and survive re-syncs. The original value is kept.
- **Rules** apply to new Transactions automatically, and to past Transactions only when a Member applies them explicitly.
- A split Transaction counts toward Budgets and reports only through its Splits. Each Split counts toward its own Category Budget.
- **Pending Transactions** count in Budgets and reports, visibly marked. Each is replaced by its posted Transaction when that arrives. Whether pending Transactions appear depends on the institution.
  - Overrides on a Pending Transaction carry over to its posted Transaction. Splits carry over only if the amount is unchanged; otherwise they are dropped and the Transaction is flagged for a Member to resolve.
- **Import Cutover** defaults to the date of the Account's earliest aggregator Transaction, which prevents duplicate imported and aggregated history.
  - Until an Account has imported history, its Import Cutover moves earlier whenever older aggregator history arrives. Once it has imported history, the cutover is fixed, and aggregator history dated before it is not kept.

## Budgets

- There is one Budget per Household, in calendar months. It can be filtered by Spender.
- Rollover is off by default and enabled per Category.
- Expected Income is compared with actual Income-category Transactions to show what is left to budget.

## Goals

- A Goal's progress is the sum of its Goal Allocations.
- One Account can fund several Goals, and one Goal can be funded by several Accounts.
- Only Accounts with Balance-only or Full visibility can fund a Goal.
- An Underfunded Goal is flagged for a Member to resolve. Nothing is reallocated automatically.

## Portfolio allocation

- An Investment Account can be excluded from the Target Allocation (e.g. an HSA used for spending).
- The Rebalancing Band is configurable per Household. It defaults to the 5/25 rule: drift beyond 5 percentage points absolute, or 25% of the class's own target, whichever comes first. It can be overridden per Asset Class.
- An Asset Class Mix records its source (Default, Manual, or a later automated refresh) and the date it was last known correct. A Manual mix always wins over other sources.

## Forecasting

- A Recurring Series feeds Cash Flow Forecasts only once a Member confirms it.
- There is always a default Scenario.
- A Net Worth Forecast's returns come from the Scenario's Target Allocation (following its Glide Path, if any), run through the Scenario's Return Model.
- **Return Models**:
  - Historical Bootstrap (default): resamples multi-year blocks of real past returns.
  - Parametric: draws from a fitted distribution.
  - Deterministic: one fixed rate.
- A Withdrawal Strategy reduces pre-tax balances by one flat effective tax rate per Scenario.
- A saved Net Worth Forecast result is visible only to the Member who ran it, because it may reflect Private Accounts that other Members cannot see.

## AI & Suggestions

- The AI acts on behalf of one Member and sees only what that Member can see.
- The AI never changes data directly. Every change is a Suggestion that a Member must accept.
- The Asset Class Mix Refresh also changes nothing directly. It only proposes Suggestions, which any Member may accept or reject, because Asset Class Mixes are Household-wide.
