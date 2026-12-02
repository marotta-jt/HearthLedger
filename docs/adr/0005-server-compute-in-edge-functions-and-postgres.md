# Server-side compute in Supabase Edge Functions and Postgres, not a Kotlin service

HearthLedger's client logic is Kotlin Multiplatform, so a Kotlin server would look like the natural choice. We chose not to have one. Server-side work runs in Supabase Edge Functions (TypeScript on Deno) for anything that calls out to another system, such as Plaid token exchange, webhooks and sync. It runs in Postgres (SQL functions, views, pg_cron) for data work such as aggregates across Account Visibility and Balance Snapshots. Work that needs heavy CPU, such as Monte Carlo forecasting, runs on the client in shared Kotlin.

## Considered Options

- **Kotlin (Ktor) service** hosted alongside Supabase: domain types could be shared with the clients. It costs a second host, a second deploy pipeline and a second auth path, and it would sit between the clients and the RLS that ADR 0001 relies on.
- **Hybrid: Edge Functions for Plaid, plus a Kotlin service for forecasting**: rejected, because forecasting runs on the clients, so no server-side CPU-heavy work remains.

## Consequences

- Domain enums and shapes exist in both Kotlin and TypeScript. The Postgres schema is the contract between them, and types are generated from it wherever possible, not written by hand.
- The Plaid provider seam (ADR 0002) is implemented in TypeScript.
- Edge Function limits (CPU time per invocation, wall-clock time) shape the design. Long jobs must be resumable, and CPU-heavy work stays off the server.
- Adding a Kotlin service later requires a new ADR.
