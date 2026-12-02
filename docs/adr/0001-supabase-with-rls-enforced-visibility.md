# Supabase backend, with Account Visibility enforced by row-level security

The aggregator needs a server to hold secrets and receive webhooks, and Members must not see each other's Private data. We chose Supabase (Postgres) and enforce Account Visibility with row-level security policies, so clients only ever receive rows the signed-in Member may see.

## Considered Options

- **Own Ktor server**: more control, but we would hand-write authorization that Postgres RLS gives us declaratively.
- **Local-first with peer sync**: privacy would rely on client code, so one client bug could leak a Private Account.

## Consequences

- Offline caches on a device only hold data that device's Member is allowed to see; there is no client-side filtering of a full household dataset.
- Visibility logic lives in SQL policies and must be tested there, not only in shared Kotlin code.
