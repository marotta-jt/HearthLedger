# Plaid as the data aggregator, behind a provider seam

We chose Plaid for its institution coverage and investment holdings data, which net-worth and portfolio tracking depend on. All aggregator access goes through our own provider interface so another aggregator (e.g. SimpleFIN Bridge, cheaper but daily-only and with no holdings) can be added without touching the domain model.

## Consequences

- Data is "near-real-time": refreshed by webhook-driven syncs and on-demand refresh, not live.
- Plaid's own type/subtype taxonomy is mapped into our Account Kind / Account Subtype at the seam, never leaked inward.
