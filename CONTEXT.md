# HearthLedger

A personal finance app for a single household: it tracks net worth, transactions, budgets, goals and forecasts across the financial accounts of every member, with per-member privacy.

This file defines terms only. Behavioral rules that use these terms live in [docs/domain-rules.md](docs/domain-rules.md).

## Language

### People

**Household**:
The group of people whose finances are tracked together; the top-level boundary of all data.
_Avoid_: Family, team, workspace

**Member**:
A person belonging to a Household.
_Avoid_: User, customer, person

**Login**:
The identity a Member signs in to HearthLedger with. It proves who the Member is but is not the Member.
_Avoid_: User, account, profile

**Invite**:
An Admin's offer for one person, identified by email address, to join the Household as a Member.
_Avoid_: Invitation link, referral, sign-up

**Member Role**:
A Member's authority over the Household itself: **Admin** (may invite and remove Members, change Member Roles, and delete the Household) or **Standard** (may not).
_Avoid_: Permission, access level

### Accounts

**Account**:
A single financial account (checking, credit card, 401k, mortgage, home, etc.) whose balance contributes to Net Worth.
_Avoid_: Bank account (too narrow), wallet

**Account Owner**:
A Member who owns an Account. An Account with more than one Owner is a **Joint Account**.
_Avoid_: Holder, primary

**Account Kind**:
The top-level classification of an Account: Cash, Investment, Credit, Loan, Property, or Other.
_Avoid_: Category (reserved for transactions), type

**Account Subtype**:
The specific product within an Account Kind, e.g. Checking, Savings, 401k, Roth IRA, Traditional IRA, HSA, Brokerage, Mortgage.
_Avoid_: Type

**Linked Account**:
An Account whose data comes from a financial institution through an Institution Connection.
_Avoid_: Connected account, synced account

**Manual Account**:
An Account whose balance and transactions are entered by hand, e.g. a home or a car.
_Avoid_: Offline account, custom account

**Account Visibility**:
How much of an Account its non-Owners can see: **Private** (nothing), **Balance-only** (balances and category totals, never transactions), or **Full** (everything).
_Avoid_: Sharing, permissions

**Institution Connection**:
A Member's authorized link to one financial institution, made with that Member's institution credentials, through which one or more Linked Accounts arrive.
_Avoid_: Item, link, integration, login

**Tax Treatment**:
How an Account's money is taxed: Taxable, Pre-tax, Roth, or HSA. It is an attribute of the Account in its own right, separate from the Account Subtype.
_Avoid_: Account type, tax status

**Closed Account**:
An Account that no longer exists at its institution but whose history is kept.
_Avoid_: Deleted, archived, inactive

### Investments

**Holding**:
A quantity of one security held in an Investment Account at a point in time, with its market value.
_Avoid_: Position, asset

**Investment Transaction**:
An event that changes an Investment Account's holdings or cash: buy, sell, dividend, contribution, withdrawal, or fee.
_Avoid_: Trade, activity

**Investment Return**:
The time-weighted return of one or more Investment Accounts over a period: performance measured independently of when money was contributed or withdrawn.
_Avoid_: Gain, growth, performance (unqualified)

### Portfolio allocation

**Asset Class**:
One of a fixed set of investment categories: US Stock, International Stock, Bonds, Cash, Other.
_Avoid_: Sector, fund type

**Asset Class Mix**:
A Household-wide record of the percentage of one security that falls into each Asset Class, looking through blended funds (e.g. a 2055 target-date fund ≈ 54% US Stock / 36% International Stock / 10% Bonds).
_Avoid_: Composition, breakdown

**Asset Class Mix Refresh**:
The periodic update of Asset Class Mixes from public fund holdings filings.
_Avoid_: Fund data update, refresh job

**Target Allocation**:
The desired percentage per Asset Class across the Household's included Investment Accounts, treated as one portfolio.
_Avoid_: Model portfolio, target mix

**Allocation Drift**:
How far the current allocation is from the Target Allocation, per Asset Class.
_Avoid_: Deviation, imbalance

**Rebalancing Band**:
The threshold of Allocation Drift beyond which an Asset Class calls for rebalancing.
_Avoid_: Tolerance, trigger

### Views

**Household View**:
Everything the viewing Member is allowed to see across the whole Household.
_Avoid_: Family view, shared view

**Member View**:
The finances of one Member: the Accounts they own (Joint Accounts included) and the Transactions where they are the Spender.
_Avoid_: Personal view, individual view, my view

### Net worth

**Net Worth**:
The sum of all asset Account balances minus all liability Account balances at a point in time.
_Avoid_: Wealth, total balance

**Balance Snapshot**:
An Account's balance as of one day; the unit Net Worth history is built from.
_Avoid_: Balance history entry, data point

### Transactions

**Transaction**:
A single movement of money in or out of a non-investment Account.
_Avoid_: Charge, payment, entry

**Pending Transaction**:
A Transaction the institution has reported but not yet posted.
_Avoid_: Authorization, unposted

**Spender**:
The Member a Transaction is attributed to, which may differ from the Account Owner (e.g. either Owner of a Joint Account).
_Avoid_: Cardholder, owner, payer

**Category Group**:
A Household-wide group of Categories with one kind: Income, Expense, or Transfer.
_Avoid_: Parent category, section

**Category**:
A Household-wide label within a Category Group that a Transaction or Split is assigned to.
_Avoid_: Tag, type

**Transfer**:
A Transaction that moves money between two Accounts in the same Household, including credit card payments; it is neither spending nor income.
_Avoid_: Internal transaction, move

**Override**:
A Member's value for a Transaction field (category, merchant name, Spender, notes) that takes precedence over the aggregator's original value.
_Avoid_: Edit, correction

**Rule**:
A Household-wide instruction that sets Overrides on Transactions matching a condition, e.g. merchant contains "DELTA" → Category Travel.
_Avoid_: Automation, filter

**Split**:
A portion of one Transaction's amount assigned to its own Category.
_Avoid_: Sub-transaction, line item

**Transaction Source**:
Where a Transaction came from: **Aggregator** (an Institution Connection), **Manual** (entered by a Member), or **Import** (a one-time history import, e.g. from Monarch).
_Avoid_: Origin, provider

**Import Cutover**:
The per-Account date separating imported history (before it) from aggregator data (from it onward).
_Avoid_: Merge date, dedupe window

### Budgets

**Budget**:
The Household's single month-by-month spending and income target, made of Category Budgets and Expected Income.
_Avoid_: Plan, envelope

**Category Budget**:
The amount set for one Category in one month of the Budget.
_Avoid_: Envelope, allocation, limit

**Rollover**:
A per-Category setting that carries a month's unspent or overspent amount into the next month's Category Budget.
_Avoid_: Carryover, carry-forward

**Expected Income**:
The income the Budget anticipates in a month.
_Avoid_: Projected income, salary

### Goals

**Goal**:
A target amount the Household is working toward, e.g. "Emergency fund: $30k".
_Avoid_: Target, savings bucket

**Savings Goal**:
A Goal to accumulate a target amount, optionally by a target date.
_Avoid_: Sinking fund, savings target

**Debt Payoff Goal**:
A Goal to bring a Loan or Credit Account's balance to zero, optionally by a target date.
_Avoid_: Debt goal, payoff target

**Goal Allocation**:
An earmarked amount of one Account's balance assigned to a Goal.
_Avoid_: Contribution, envelope, earmark

**Underfunded**:
The state of a Goal whose Goal Allocations exceed what the funding Accounts' balances can currently cover.
_Avoid_: Short, at risk

### Forecasting

**Forecast**:
An estimate of future money. Its kinds are the **Cash Flow Forecast** (next 1–3 months), **Net Worth Forecast** (long-range, under a Scenario), **Goal Forecast** (completion dates), and **Spending Trend Forecast**.
_Avoid_: Projection, prediction

**Recurring Series**:
A set of Transactions that repeat on a schedule, such as rent, subscriptions or paychecks.
_Avoid_: Subscription, bill, recurring transaction

**Scenario**:
A named, Household-level set of assumptions a Net Worth Forecast runs under, made to be compared with other Scenarios.
_Avoid_: Plan, simulation, what-if

**Member Profile**:
The per-Member facts a Scenario needs: birthdate, retirement age, and life expectancy.
_Avoid_: Demographics, persona

**Contribution Schedule**:
How much a Member puts into one Account over time within a Scenario, as a sequence of Contribution Phases.
_Avoid_: Contribution plan, savings plan

**Contribution Phase**:
One stretch of a Contribution Schedule, bounded by a Member's age or a calendar date, with an amount that is fixed or **IRS Max** (the legal annual limit, including catch-up contributions).
_Avoid_: Period, stage

**Return Model**:
The method a Net Worth Forecast uses to generate market returns: **Historical Bootstrap**, **Parametric**, or **Deterministic**.
_Avoid_: Market model, return assumption

**Glide Path**:
A schedule within a Scenario that shifts its Target Allocation toward Bonds as Members age.
_Avoid_: Derisking schedule

**Withdrawal Strategy**:
How a Scenario draws money in retirement: constant inflation-adjusted spending, or a fixed percentage of the portfolio (e.g. the 4% rule).
_Avoid_: Drawdown plan, decumulation

### AI

**Suggestion**:
A proposed change (e.g. re-categorize Transactions, create a Rule, update an Asset Class Mix) that has no effect until a Member accepts it. It comes from the AI acting for a Member, or from the Asset Class Mix Refresh.
_Avoid_: Recommendation, action, insight

**Digest**:
A periodic summary of the Household's finances prepared for one Member, containing only what that Member can see.
_Avoid_: Newsletter, recap, summary email
