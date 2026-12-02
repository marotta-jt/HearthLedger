# HearthLedger

A personal finance app for a single household: it tracks net worth, transactions, budgets, goals and forecasts across the financial accounts of every member, with per-member privacy.

## Language

### People

**Household**:
The group of people whose finances are tracked together; the top-level boundary of all data.
_Avoid_: Family, team, workspace

**Member**:
A person belonging to a Household.
_Avoid_: User, customer, person

**Login**:
The authentication identity a Member signs in with. A Login is not a Member; it only proves who the Member is.
_Avoid_: User, account, profile

**Member Role**:
A Member's authority over the Household itself: **Admin** (may invite and remove Members and delete the Household) or **Member** (may not).
_Avoid_: Permission, access level

### Accounts

**Account**:
A single financial account (checking, credit card, 401k, mortgage, home, etc.) whose balance contributes to net worth.
_Avoid_: Bank account (too narrow), wallet

**Account Owner**:
A Member who owns an Account. An Account has one or more Owners; an Account with several is a **Joint Account**.
_Avoid_: Holder, primary

**Account Kind**:
The top-level classification of an Account: Cash, Investment, Credit, Loan, Property, or Other.
_Avoid_: Category (reserved for transactions), type

**Account Subtype**:
The specific product within an Account Kind, e.g. Checking, Savings, 401k, Roth IRA, Traditional IRA, HSA, Brokerage, Mortgage.
_Avoid_: Type

**Linked Account**:
An Account whose data arrives from a financial institution through the data aggregator.

**Manual Account**:
An Account whose balance and transactions are entered by hand, e.g. a home or a car.

**Account Visibility**:
How much of an Account non-Owners in the Household can see, set once per Account by any of its Owners. Owners always see everything.
- **Private**: the Account does not exist for non-Owners, not even in net worth.
- **Balance-only**: non-Owners see the Account and its balances, and its spending counts toward household budgets and reports only as category totals; they never see its transactions.
- **Full**: non-Owners see everything.
_Avoid_: Sharing, permissions

**Institution Connection**:
One Login at a financial institution, made through the aggregator, that brings in one or more Linked Accounts. It is owned by the Member whose credentials it uses, and the Accounts it discovers default to that Member as Owner.
_Avoid_: Item, link, integration

**Tax Treatment**:
How an Account's money is taxed: Taxable, Pre-tax, Roth, or HSA. It is set per Account and defaults from the Account Subtype, but it is independent of the Subtype.
_Avoid_: Account type, tax status

### Investments

**Holding**:
A quantity of one security held in an Investment Account at a point in time, with its market value.
_Avoid_: Position, asset

**Investment Transaction**:
An event that changes an Investment Account's holdings or cash: buy, sell, dividend, contribution, withdrawal, fee.
_Avoid_: Trade, activity

**Investment Return**:
The time-weighted return of an Investment Account or group of Accounts over a period. It measures performance independently of when money was contributed or withdrawn.
_Avoid_: Gain, growth, performance (unqualified)

### Portfolio allocation

**Asset Class**:
One of a fixed set of investment categories: US Stock, International Stock, Bonds, Cash, Other.
_Avoid_: Sector, fund type

**Asset Class Mix**:
The percentage of a security that falls into each Asset Class, looking through blended funds (e.g. a 2055 target-date fund ≈ 54% US Stock / 36% International Stock / 10% Bonds). It changes over time and records its source (Default, SEC filing, or Manual) and the date it was last known to be correct. Manual always wins; refreshed values arrive as Suggestions.
_Avoid_: Composition, breakdown

**Target Allocation**:
The Household's desired percentage per Asset Class across all included Investment Accounts, treated as one portfolio. An Account can be excluded (e.g. an HSA used for spending). Balance-only Accounts count only as Asset Class totals.
_Avoid_: Model portfolio, target mix

**Allocation Drift**:
How far the current allocation is from the Target Allocation, per Asset Class.

**Rebalancing Band**:
The Household-configurable threshold beyond which drift calls for rebalancing. It defaults to the 5/25 rule: off by 5 percentage points absolute, or by 25% of the class's own target, whichever comes first. It can be overridden per Asset Class.
_Avoid_: Tolerance, trigger

### Views

**Household View**:
Everything the viewing Member is allowed to see across the whole Household, as limited by Account Visibility.
_Avoid_: Family view, shared view

**Member View**:
The finances of one Member: the Accounts they own, with Joint Accounts included at full value and labelled as joint, plus transactions where they are the Spender.
_Avoid_: Personal view, individual view, my view

### Net worth

**Net Worth**:
The sum of all asset Account balances minus all liability Account balances at a point in time. All amounts are in USD.

**Balance Snapshot**:
An Account's balance on a given day, recorded daily (and backfilled from Import). Net worth history is computed from Balance Snapshots.
_Avoid_: Balance history entry, data point

**Closed Account**:
An Account that no longer exists at its institution. It is hidden from current views, but its history is kept so past Net Worth stays correct.
_Avoid_: Deleted, archived, inactive

### Transactions

**Transaction**:
A single movement of money in or out of a non-investment Account.
_Avoid_: Charge, payment, entry

**Spender**:
The Member a Transaction is attributed to. It is optional, and is filled in from the authorized-user card number when the aggregator provides it, otherwise by hand or by a Rule. It is distinct from Account Owner: on a Joint Account each Transaction can have one Spender.
_Avoid_: Cardholder, owner, payer

**Category Group**:
A named group of Categories with one kind: Income, Expense, or Transfer. Category Groups are shared by the whole Household.

**Category**:
A Household-wide label within a Category Group that a Transaction (or Split) is assigned to. The aggregator's suggested category is only the starting value.
_Avoid_: Tag, type

**Transfer**:
A Transaction that moves money between two Accounts in the same Household, including credit card payments. Transfers are excluded from spending and income. Matched pairs are detected automatically and can be confirmed or corrected; if one side is in an Account the viewer cannot see, the visible side shows as a Transfer with no counterpart.
_Avoid_: Internal transaction, move

**Override**:
A Member's edit to a Transaction field (category, merchant name, Spender, notes). It is stored alongside the aggregator's original value and always shown in its place, so it survives re-syncs.
_Avoid_: Edit, correction

**Rule**:
A Household-wide instruction that sets Overrides on Transactions matching a condition, e.g. merchant contains "DELTA" → Category Travel. Rules apply to new Transactions automatically and to past ones only when a Member applies them explicitly.
_Avoid_: Automation, filter

**Split**:
A portion of one Transaction's amount assigned to its own Category. A split Transaction counts toward budgets and reports only through its Splits.
_Avoid_: Sub-transaction, line item

**Pending Transaction**:
A Transaction the institution has reported but not yet posted. It counts in budgets and reports, visibly marked, and is replaced by its posted Transaction when that arrives. Whether pending Transactions appear depends on the institution.
_Avoid_: Authorization, unposted

**Transaction Source**:
Where a Transaction came from: **Aggregator** (a Linked Account sync), **Manual** (entered by a Member), or **Import** (a one-time history import, e.g. from Monarch).
_Avoid_: Origin, provider

**Import Cutover**:
The per-Account date that separates imported history from aggregator data: Import data is kept only before it, and aggregator data owns everything from it onward. It defaults to the date of the Account's earliest aggregator Transaction, which prevents duplicates.
_Avoid_: Merge date, dedupe window

### Budgets

**Budget**:
The single Household plan of expected income and per-Category spending for each calendar month.
_Avoid_: Plan, envelope

**Category Budget**:
The amount planned for one Category in one month of the Budget, compared against that Category's actual Transactions and Splits.
_Avoid_: Envelope, allocation, limit

**Rollover**:
An opt-in, per-Category setting that carries a month's unspent or overspent amount into the next month's Category Budget.
_Avoid_: Carryover, carry-forward

**Expected Income**:
The income the Budget plans for in a month, compared against actual Income-category Transactions to show what is left to budget.
_Avoid_: Projected income, salary

### Goals

**Goal**:
A target amount the Household is working toward, e.g. "Emergency fund: $30k", whose progress is the sum of its Goal Allocations.
_Avoid_: Target, savings bucket

**Goal Allocation**:
An earmarked amount of one Account's balance assigned to a Goal. One Account can fund several Goals, and one Goal can be funded by several Accounts. Only Accounts with Balance-only or Full visibility can fund a Goal.
_Avoid_: Contribution, envelope, earmark

**Savings Goal**:
A Goal to accumulate a target amount, optionally by a target date.

**Debt Payoff Goal**:
A Goal to bring a Loan or Credit Account's balance to zero, optionally by a target date.

**Underfunded**:
The state of a Goal whose Goal Allocations exceed what the funding Accounts' balances can currently cover, e.g. after a market drop. It is flagged for a Member to resolve and is never fixed automatically.

### Forecasting

**Forecast**:
A projection of future money. There are four kinds: **Cash Flow Forecast** (the next 1–3 months, from Recurring Series), **Net Worth Forecast** (long-range, Monte Carlo under a Scenario), **Goal Forecast** (projected completion dates), and **Spending Trend Forecast** (statistical time-series).
_Avoid_: Projection, prediction

**Recurring Series**:
A set of Transactions that repeat on a schedule (rent, subscriptions, paychecks). Series are detected automatically and feed Cash Flow Forecasts once a Member confirms them.
_Avoid_: Subscription, bill, recurring transaction

**Scenario**:
A named, Household-level set of assumptions a Net Worth Forecast runs under, such as returns, inflation, each Member's contributions and retirement plans. Scenarios exist to be compared side by side; there is always a default Scenario.
_Avoid_: Plan, simulation, what-if

**Member Profile**:
The per-Member facts a Scenario needs: birthdate, retirement age, and life expectancy.

**Contribution Plan**:
How much a Member puts into one Account over time within a Scenario, expressed as a sequence of Contribution Phases.

**Contribution Phase**:
One stretch of a Contribution Plan, bounded by a Member's age or a calendar date, with an amount that is either fixed or **IRS Max** (the legal annual limit for that Account Subtype in that year, including catch-up contributions).
_Avoid_: Period, stage

**Return Model**:
How a Net Worth Forecast generates market returns: **Historical Bootstrap** (default; resamples multi-year blocks of real past returns), **Parametric** (draws from a fitted distribution), or **Deterministic** (one fixed rate).

**Glide Path**:
An optional schedule within a Scenario that shifts the Target Allocation toward Bonds as Members age.

**Withdrawal Strategy**:
How a Scenario draws money in retirement: constant inflation-adjusted spending, or a fixed percentage of the portfolio (e.g. the 4% rule). Pre-tax balances are reduced by one flat effective tax rate per Scenario.

### AI

**Suggestion**:
A proposed change (e.g. re-categorize Transactions, create a Rule, adjust a Category Budget) made by the AI on behalf of the Member it is acting for. It has no effect until a Member accepts it. The AI never changes data directly and only sees what that Member can see.
_Avoid_: Recommendation, action, insight
