# 01 — System architecture

Status: **designed** (grill-with-docs session for [#2](https://github.com/marotta-jt/HearthLedger/issues/2)).

This doc places HearthLedger's parts: who uses it, which systems it talks to, which deployable pieces exist, where each kind of computation runs, and the data-access seam the AI will use in Phase 7. Terms follow [CONTEXT.md](../../CONTEXT.md).

## Decisions

| # | Decision | Why |
|---|---|---|
| D1 | Server-side code runs in **Supabase Edge Functions (TypeScript/Deno) and Postgres (SQL, pg_cron)**. There is no Kotlin server. See [ADR 0005](../adr/0005-server-compute-in-edge-functions-and-postgres.md). | Plaid needs a server only for secrets, token exchange and webhooks. A separate Kotlin service would add a second host, deploy pipeline and auth path for a two-person app. |
| D2 | **Derived figures that cross Account Visibility are computed in Postgres** (views and RPC functions): Net Worth, Category totals, Budget remaining, and similar. Every reader (the apps now, the Phase 7 MCP server and Digests later) gets the same results. | Balance-only Accounts must contribute Category totals without exposing their Transactions. RLS filters rows, so it cannot hand out an aggregate of rows the viewer may not see. Only a server-side function can do that. A single implementation also keeps every consumer's numbers identical. |
| D3 | **Net Worth Forecasts (Monte Carlo) run on the client**, in a shared KMP module. | Edge Functions are capped at roughly 2 s of CPU per invocation, which is too little for thousands of paths over decades. Every client, Wasm included, runs this comfortably, and its inputs are already visibility-filtered. |
| D4 | **The AI acts with the Member's own Supabase identity** (their JWT), through the same RLS-protected API as the apps. It never uses the service role. Its only writes are Suggestion rows. | This enforces "sees only what that Member can see" with the RLS that [ADR 0001](../adr/0001-supabase-with-rls-enforced-visibility.md) already relies on, instead of re-implementing filtering in AI code. |
| D5 | **Balance Snapshots are produced in Postgres**: each sync upserts the Account's Balance Snapshot for today, and a nightly pg_cron job fills in today's Balance Snapshot, at the last known balance, for Accounts with no update that day. Details belong to topic 3. | This is pure data work, so it needs no network round trip or function invocation. |
| D6 | **Sync-failure alerts are in-app only** in MVP (shown on the affected Account and Institution Connection). Other channels are [deferred](../roadmap.md#deferred-post-mvp). | Push and email each add an external system and threat-model surface. Revisit if a stale connection goes unnoticed during Phase 1's real-use trial. |
| D7 | **Clients save each Net Worth Forecast's result to Postgres**, stamped with when it ran. A saved result is readable only by the Member who ran it, and by the AI acting for that Member. Its shape is specified in Phase 6. | The Phase 7 AI can read forecasts without running them, and a stale result shows its date. A result can reflect Private Accounts that other Members cannot see ([domain rules](../domain-rules.md#forecasting)). |
| D8 | **The MCP server is a remote MCP server hosted as an Edge Function** (Streamable HTTP). A Member signs in through OAuth against Supabase Auth, which yields the Member JWT that D4 requires. | No long-lived token sits on a Member's machine, and Phase 7's in-app chat and Digests can reuse the same host. The tool surface is topic 10's. |
| D9 | **Accepting or rejecting a Suggestion goes through Postgres functions (`accept_suggestion`, `reject_suggestion`) that a Member calls.** In one transaction, accepting checks that the calling Member may make the change, applies it, and writes the audit record; rejecting writes the audit record. Members cannot change a Suggestion's status or audit records any other way. | Atomic, the same for every client, and the audit trail cannot be skipped. The functions run with elevated rights, so they are listed in D14. |
| D10 | **Plaid sync is triggered three ways**: Plaid webhooks, on-demand sync from a client, and a daily pg_cron fallback that calls the sync function through `pg_net`. The fallback is scheduled ahead of the nightly Balance Snapshot fill. | Missed webhooks happen, and silently stale data is the one failure MVP alerts on. The fallback also makes a fresh balance likely for each day's Balance Snapshot; sync is asynchronous (D11), so this is not guaranteed. It extends the two triggers in [ADR 0002](../adr/0002-plaid-behind-a-provider-seam.md). |
| D11 | **Sync is resumable**: one invocation per Institution Connection, saving Plaid's `/transactions/sync` cursor after every page, and re-queuing itself when near the Edge Function time limit. | A first history pull can exceed one invocation's wall-clock limit. |
| D12 | **The Monarch history import (Phase 2) is parsed on the client** in shared KMP. Postgres enforces the Import Cutover and rejects duplicates. Its mechanics are specified in Phase 2. | Parsing is CPU-bound and the client has no CPU cap. The rule that must always hold (no duplicates across the Import Cutover) stays in Postgres, as in D2. |
| D13 | **The Asset Class Mix Refresh (Phase 7) is not the AI and acts for no Member.** Who may accept its Suggestions is a [domain rule](../domain-rules.md#ai--suggestions). Its host is chosen in Phase 7; large N-PORT filings and fund-of-funds look-through likely exceed Edge Function limits. | Nothing before Phase 7 depends on the host. Only who may accept its Suggestions had to be settled now, because it affects the Suggestion model and D9. |
| D14 | **RLS is bypassed only in the places listed here.** (1) Writes made with no Member signed in: webhook and daily fallback syncs (D10, D11), the nightly Balance Snapshot fill (D5), and the Asset Class Mix Refresh writing its Suggestions (D13). (2) Elevated functions a Member calls, which check the caller's visibility themselves: Plaid token exchange and on-demand sync (D10), the aggregates that cross Account Visibility (D2, which the AI also calls when acting for a Member), and accepting or rejecting a Suggestion (D9). (3) Planned for Phase 7: scheduled Digests, which act for one Member with no session; topic 10 designs this and adds it to this list. Every other read and write goes through RLS, including saved forecast results (D7). Topic 2 constrains and tests every item. **The authoritative list is now topic 2's [RLS bypass register](02-security-threat-model.md#rls-bypass-register)**, which adds Member Invites, Member removal and Household deletion; new bypasses are added there, not here. | Naming every exception keeps "RLS enforces visibility" an honest claim everywhere else. |

Supabase Realtime (push from the server to clients) is not in the container diagram. Whether clients use it is topic 3's call, as part of the client sync model.

### Postgres computation: guardrails

Putting logic in the database is common in finance and ERP systems (reporting views, materialized views, stored procedures). Its usual failure is untested, unversioned SQL. To avoid that here:

- Postgres holds **read models and invariants** (aggregates, visibility, Balance Snapshots, Suggestion acceptance), not workflows that call other systems. Workflows live in Edge Functions.
- All SQL ships through migrations and is tested in the database. Topic 6 sets the tooling and the coverage bar.
- Shared Kotlin may re-derive a figure for offline display, but the Postgres result is authoritative when online (reconciliation rules are in topic 3).

## Context (C4 level 1)

```mermaid
flowchart TB
  member["<b>Member</b><br/>[Person]<br/>Tracks the Household's finances"]
  ai["<b>AI client</b><br/>[External system, Phase 7]<br/>e.g. Claude, acting for one Member over MCP"]
  hl["<b>HearthLedger</b><br/>[Software system]<br/>Net Worth, Transactions, Budgets,<br/>Goals and Forecasts for one Household"]
  plaid["<b>Plaid</b><br/>[External system]<br/>Aggregator: accounts, balances,<br/>transactions, holdings"]
  fi["<b>Financial institutions</b><br/>[External systems]"]
  sec["<b>SEC EDGAR</b><br/>[External system, Phase 7]<br/>N-PORT fund holdings"]

  member -->|"Uses (Android, iOS, web)"| hl
  member -->|"Asks questions, reviews Suggestions"| ai
  ai -->|"Reads data, proposes Suggestions (MCP)"| hl
  hl -->|"Makes Institution Connections, fetches data"| plaid
  plaid -->|"Webhooks"| hl
  plaid --> fi
  hl -.->|"Quarterly Asset Class Mix Refresh"| sec
```

## Containers (C4 level 2)

```mermaid
flowchart TB
  member["<b>Member</b><br/>[Person]"]

  subgraph clients["Clients (shared KMP logic: domain, data, forecasting)"]
    android["<b>Android app</b><br/>[Kotlin, Jetpack Compose]"]
    ios["<b>iOS app</b><br/>[SwiftUI + KMP framework]"]
    web["<b>Web app</b><br/>[Compose Multiplatform, Wasm]"]
  end

  subgraph supabase["Supabase"]
    auth["<b>Auth</b><br/>Logins, JWTs,<br/>OAuth for MCP (Phase 7)"]
    api["<b>Data API</b><br/>[PostgREST]<br/>Tables, views, RPCs"]
    db[("<b>Postgres</b><br/>RLS visibility, aggregates (D2),<br/>Balance Snapshots (D5), Suggestion accept/reject (D9),<br/>pg_cron + pg_net (D10)")]
    fnPlaid["<b>Plaid functions</b><br/>[Edge Functions, TypeScript]<br/>Link token, token exchange,<br/>webhook, resumable sync (D11)"]
    fnMcp["<b>MCP server</b><br/>[Edge Function, TypeScript, Phase 7]<br/>Acts with the Member's JWT (D4)"]
  end

  plaid["<b>Plaid</b><br/>[External]"]
  ai["<b>AI client</b><br/>[External, Phase 7]"]

  member --> android & ios & web
  android & ios & web -->|"Sign in"| auth
  android & ios & web -->|"Read/write as the Member (HTTPS)"| api
  android & ios & web -->|"Connect, on-demand sync (HTTPS, Member JWT)"| fnPlaid
  android & ios & web -->|"Plaid Link SDK"| plaid
  api --> db
  fnPlaid -->|"Plaid API"| plaid
  plaid -->|"Webhooks"| fnPlaid
  fnPlaid -->|"Writes Accounts, balances, Transactions"| db
  db -->|"Daily fallback sync (pg_net)"| fnPlaid
  ai -->|"MCP over HTTPS, OAuth"| fnMcp
  fnMcp -->|"Same API, same RLS"| api
```

The Plaid functions' writes to Postgres are one of the RLS bypasses listed in D14.

## Boundaries with other topics

- Plaid token storage, secrets and RLS policy testing: topic 2 ([#3](https://github.com/marotta-jt/HearthLedger/issues/3)).
- Schema ownership, migrations, the local store, the client write path, sync conflicts, and Balance Snapshot job details: topic 3 ([#4](https://github.com/marotta-jt/HearthLedger/issues/4)).
- Environments and web hosting: topic 8 ([#8](https://github.com/marotta-jt/HearthLedger/issues/8)).
- The AI's tool surface and governance: topic 10 (Phase 7).
