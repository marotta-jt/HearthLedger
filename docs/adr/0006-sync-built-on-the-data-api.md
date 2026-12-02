# Offline sync is built on the Data API under RLS, not on a sync engine

HearthLedger is offline-first: each device keeps a local cache and queues plain RLS writes while offline. Sync engines such as PowerSync and ElectricSQL exist for exactly this. We chose not to use one. Clients pull changes and push queued writes through the Supabase Data API (PostgREST), as the signed-in Member, under the same RLS that [ADR 0001](0001-supabase-with-rls-enforced-visibility.md) relies on.

## Considered Options

- **PowerSync**: mature offline SQLite sync with a Supabase integration. It decides which rows each device receives with its own sync streams, not RLS, so Account Visibility would be implemented and tested twice. It adds a service that holds a replica of all financial data, and its Kotlin web (wasmJs) support was experimental when this was decided.
- **ElectricSQL**: no Kotlin client, and authorization sits in a proxy we would write, outside RLS.
- **Build on the Data API** (chosen): one visibility implementation, no new data processor. The cost is our own cursor, outbox, conflict and purge logic, which a two-Member Household keeps small.

## Consequences

- Revocation needs an explicit purge: each pull returns the Accounts the Member can see, and the client deletes what is no longer in that set (topic 2's S10, topic 3's DS14).
- Pull cursors are server-assigned and must never skip a late-committing transaction.
- Adopting a sync engine later requires a new ADR, and must show how it keeps RLS the only visibility implementation.
