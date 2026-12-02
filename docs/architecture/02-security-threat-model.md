# 02 — Security & threat model

Status: **designed** (grill-with-docs session for [#3](https://github.com/marotta-jt/HearthLedger/issues/3)).

This doc says what HearthLedger defends against, how Members sign in, where secrets live, how every RLS bypass from [topic 1's D14](01-system-architecture.md#decisions) is constrained and tested, and what the repo and its tooling must never leak. Terms follow [CONTEXT.md](../../CONTEXT.md). Decisions here are numbered **S1…** to keep them apart from topic 1's D1–D14.

## Threat actors

In priority order:

| # | Actor | Example | Main defenses |
|---|---|---|---|
| T1 | **Another Member** of the same Household | Reads a Private Account's Transactions through the Data API | RLS ([ADR 0001](../adr/0001-supabase-with-rls-enforced-visibility.md)), elevated-function checklist (S7), RLS tests (S9) |
| T2 | **Lost or stolen device** | Someone holds an unlocked or powered-off phone | OS encryption and keystores (S11), session revocation (S10) |
| T3 | **Outside attacker** using the public API and anon key | Enumerates tables, calls RPCs, forges webhooks | Self-registration off (S4), MFA (S3), RLS, webhook verification (S8) |
| T4 | **Leak through the public repo** | A committed `.env`, a real statement in a fixture | Repo hygiene (S12) |
| T5 | **Compromised dev machine, agent, or plugin** | A plugin update ships a hook that exfiltrates secrets | Plugin pinning and review (S13), no production secrets in CI or agents |

Out of scope: insiders at Supabase or Plaid, and nation-state attackers.

## Decisions

| # | Decision | Why |
|---|---|---|
| S1 | The threat actors above are in scope, in that priority order. | T1 is the threat unique to this product: the domain's per-Member privacy is worthless if another Member can read around it. |
| S2 | **Logins use Sign in with Google as the primary method and email + password as a fallback.** Sign in with Apple is added only if topic 8 distributes the iOS app through the App Store (guideline 4.8). | Google is the least friction for both Members. A second method avoids lockout if the Google identity is lost. TestFlight or ad-hoc distribution is not subject to guideline 4.8. |
| S3 | **TOTP MFA is required for every sign-in method.** RLS policies require a fully verified session (`aal2`), so a session that has passed only the first factor reads and writes nothing. | One rule, enforced in the database rather than in client code. Supabase cannot see whether a Google identity uses 2-step verification, so trusting it would leave an unverifiable gap. Long-lived refresh tokens make the prompt rare. |
| S4 | **Self-registration is off.** The founding Admin is created by a one-time bootstrap script. Every other Member joins through an **Invite**, following the [Invite rule](../domain-rules.md#people--roles). Sending an Invite and accepting one are both RLS bypasses (register below). A Google sign-in attaches only to a Login with the same verified email. | With self-registration off, Supabase also refuses a first-time Google sign-in from anyone not invited, so the Household cannot be joined by finding the app. Sending an Invite needs the service-role key to create the Login, and accepting one creates a Member row that the not-yet-Member cannot write under RLS. |
| S5 | **Plaid access tokens are stored in Supabase Vault**, referenced from a schema the Data API does not expose. Only job-only bypass functions (S7) read or write them, for the Plaid calls that need one: token exchange, sync, token rotation, and Institution Connection removal. Edge Functions receive a token only from such a function and never read Vault directly. The Plaid client ID and secret exist only as Edge Function secrets, never in Postgres, clients, or the repo. | Vault keeps tokens encrypted at rest and in backups. A token is useless without the Plaid secret, and the two never sit in the same store, so a database leak alone yields nothing usable. Rejected: encrypting tokens in the app with a key in Edge Function secrets (a second key to manage, for a split that already exists), and a plain column in an unexposed schema (plaintext in backups). |
| S6 | **Every Edge Function that holds the service-role key uses it only for Supabase Auth admin calls and to call narrow `SECURITY DEFINER` functions.** This covers jobs with no Member signed in and Admin actions alike. Edge Functions never read or write tables directly. A CI check rejects direct table access from Edge Function code. | Every privileged write runs through SQL that is migrated, reviewed and tested in one place. A separate Postgres role per job was rejected: the service-role key is injected into Edge Functions anyway, so the extra roles add connection strings without removing the master key. |
| S7 | **Every elevated function follows one checklist.** All: `SET search_path = ''`; listed in the bypass register below. **Member-callable** functions: `EXECUTE` granted to `authenticated` only; the caller identified only by `auth.uid()`, never by a parameter; a fully verified session (`aal2`) required; Household membership, Member Role, and Account Visibility checked explicitly; rate limits (S20) enforced inside the function. **Pre-Member** functions (only accepting an Invite): `EXECUTE` granted to `authenticated` only; `aal2` required; the caller's verified email must match an open Invite, in place of the Household-membership check. **Job-only** functions (for example syncs, token storage, reads and rotation, Plaid removal, Balance Snapshot fill, Asset Class Mix Refresh): `EXECUTE` revoked from `public`, `anon`, and `authenticated`, so only the service role or `pg_cron` can call them. **Trigger** functions: callable by no client role, only fired by Postgres. Every authorization and rate-limit check lives in Postgres, never only in an Edge Function in front of it. CI compares the register, by function name, with the `SECURITY DEFINER` functions in the database and the Edge Functions that create a service-role client, and fails on any difference. | These are the standard ways a `SECURITY DEFINER` function leaks: search-path hijacking, calls from roles that should never reach it, and trusting a caller-supplied identity. A Member-callable function is reachable directly through the Data API, so a check that lives only in an Edge Function can be skipped. An allowlist checked by CI keeps the register honest. |
| S8 | **The sync endpoint accepts only verified callers.** Plaid webhooks must carry a valid `Plaid-Verification` JWT no older than 5 minutes. A webhook's payload is only a hint: the function re-fetches from Plaid and never writes payload data. The `pg_net` fallback (topic 1 D10) authenticates with a shared secret kept in Vault. | The webhook endpoint must be reachable without a Member JWT, so it would otherwise be callable by anyone. Treating the payload as a hint means a forged but verified-looking webhook can at worst trigger a sync. |
| S9 | **RLS tests must prove**: (1) a matrix covering every table × Account Visibility level × caller (Owner, non-Owner in the same Household, Admin and Standard Member, Member of another Household, anon, signed in without `aal2`) × operation; (2) for every entry in the bypass register, a negative test; for Member-callable and Pre-Member entries, that a session without `aal2` is refused, that S20 limits hold when Postgres is called directly, and that calling the in-database step of a multi-step bypass on its own has no partial effect; (2a) on Member rows, an update of any column other than the Member Role is refused; (3) CI fails if any table in an exposed schema has RLS disabled, if an unregistered `SECURITY DEFINER` function or service-role Edge Function exists, or if a table's RLS policies are not covered by the matrix in (1) ([topic 3 DS5](03-data-offline-sync.md#decisions)); (4) Transactions in a Balance-only Account are unreachable through every API path, including D2 aggregates. Topic 6 picks the tooling. | These are the properties [ADR 0001](../adr/0001-supabase-with-rls-enforced-visibility.md) depends on. Checks (3) catch the commonest regression, a new table or function that never got a policy. |
| S10 | **Revoked access reaches devices on their next sync.** When an Account's visibility tightens, or a Member is removed, data the device's Member can no longer see is purged from its local cache on its next sync. A removed Member's sessions are revoked immediately (S16). Data on a device that stays offline until then is an accepted risk. Topic 3 implements the purge. | [ADR 0001](../adr/0001-supabase-with-rls-enforced-visibility.md) promises each cache holds only what its Member may see. That is only true if it holds for revocations as well as additions. |
| S11 | **Device data at rest relies on the OS.** Android file-based encryption and iOS Data Protection protect the local store. Session tokens live in the Android Keystore and the iOS Keychain. Web keeps its cache in browser storage and clears it on sign-out. No app-level database encryption (e.g. SQLCipher) and no app lock in MVP. | OS encryption already covers a locked or powered-off device (T2). App-level encryption would need a key stored on the same device, so it adds little against T2 while costing performance and a native dependency on every platform. |
| S12 | **Public-repo hygiene**: GitHub secret scanning and push protection (already on); gitleaks in CI; Dependabot alerts on; `.scratch/` gitignored; Plaid sandbox keys treated as secrets; fixtures generated synthetically, never redacted from real data. | Push protection only knows provider patterns. gitleaks adds generic checks, and redacted real data tends to leak through the fields nobody thought to redact. |
| S13 | **Third-party Claude Code plugins are pinned and reviewed**: each is pinned to a commit SHA in `.claude/settings.json`; only listed marketplaces are allowed; the hooks and scripts diff is read before every upgrade; CI agents run with restricted permissions and hold no production secrets. | Plugins can ship hooks and scripts that run with the developer's rights (T5). This makes concrete the pinning rule in [00-workflow.md](00-workflow.md#packaging-for-reuse). |
| S14 | **OAuth for the Phase 7 MCP server (topic 1 D8)** is constrained now and specified in topic 10: OAuth 2.1 with PKCE through Supabase Auth's OAuth server; an explicit consent screen per Member; short-lived access tokens; each Member can list and revoke the clients they have authorized. The S3 `aal2` requirement applies to the issued tokens. | These constraints keep the MCP path from becoming the weak entrance to the same RLS. Client registration and tool scopes depend on topic 10's tool surface. |
| S15 | **Lost MFA device**: each Member enrolls TOTP on two devices. The last resort is a repo-owner runbook step in the Supabase dashboard. There is no in-app MFA reset. | An Admin "reset MFA" function would be another bypass and the easiest social-engineering target in the system. |
| S16 | **Removing a Member** is an Admin-only bypass (register below) that applies the [removal rules](../domain-rules.md#people--roles). The removed Member's Institution Connections are removed at Plaid (`/item/remove`) before their data and tokens are deleted, and all the removed Member's sessions are revoked. Any remaining Account (Joint, or reassigned to another Member) that synced through one of those Institution Connections keeps its history and shows a sync-failure alert (topic 1 D6) until one of its Owners reconnects it. | A removed Member must lose access everywhere at once (S10), and Plaid must stop pulling data for an Institution Connection nobody in the Household owns. Removing at Plaid first means a failure part-way leaves a retryable state rather than orphaned Institution Connections at Plaid. |
| S17 | **Deleting the Household** is an Admin-only bypass (register below) that requires a typed confirmation and a fresh TOTP check. Every Institution Connection is removed at Plaid first, then all Household data and Logins are hard-deleted. There is no soft delete, and no record of the deletion survives in the Household. | Deletion must be complete to mean anything for financial data, and irreversibility justifies the step-up check. Plaid-first ordering is the same as S16. |
| S18 | **Sessions** use Supabase defaults: 1-hour access JWTs and rotating refresh tokens with reuse detection. No idle timeout. Changing a password or MFA factor revokes every session of that Login; removing a Member revokes theirs (S16). | Defaults are well tested. MFA (S3) and OS-level device protection (S11) cover what an idle timeout would. |
| S19 | **Secrets are inventoried** in the table below, each with where it lives and how it is rotated. On a suspected leak, the Plaid secret is rotated and access tokens are rotated with `/item/access_token/invalidate` (a registered bypass). Values per environment belong to topic 8. | A secret nobody listed is a secret nobody rotates. |
| S20 | **Rate limits**: on-demand sync at most once per Institution Connection per 5 minutes; token exchanges at most 10 per Member per day; Invites at most 5 per Household per day. Each is enforced inside the Member-callable function, per S7. | Caps Plaid cost and abuse of the Member-callable functions that reach external systems. |
| S21 | **Security events**: an append-only `security_events` table records Invites sent and accepted, Member removals, Member Role changes, token exchanges, and MFA changes. Syncs are not recorded here (topic 7), and Household deletion leaves no event because nothing in the Household survives it (S17). Events are written only by the bypass functions that perform the action and by registered triggers; clients cannot insert events. Invites, removals, and Member Role changes are readable by every Member. Token exchanges and MFA changes are readable only by the Member they concern. A Household-readable event carries only the acting Member, the affected Member, the action, and the time: never Account, institution, or amount details. | An audit trail for the actions that change who can see what. A token-exchange event visible to the Household would reveal that a Member made an Institution Connection even when every Account behind it is Private (T1). |
| S22 | **Logs and crash reports never contain** tokens, secrets, JWTs, or Transaction descriptions, merchants, or amounts. They carry IDs instead. Topic 7 enforces this. | Log and crash services are third parties outside RLS. |
| S23 | **API surface is minimal**: the Data API exposes only the `public` schema; `pg_graphql` is disabled; the web app ships a strict CSP and loads no third-party scripts. | On web the session token is readable by any script on the page, so script injection is session theft. |
| S24 | **Member Role changes go through RLS, not a bypass**, under the [Member Role rule](../domain-rules.md#people--roles). The policy allows updating only the Member Role column; every other column on Member rows (such as the Login or Household a Member belongs to) is changed only by registered bypasses. The last-Admin rule, for both demotion and removal, is enforced by a trigger that locks the Household's Admin rows, not by a policy alone. Only the event a role change records (S21) is written through a bypass. | An Admin can already see the rows a role change touches, so no elevated function is needed. A policy checks each row on its own, so two Admins demoting each other at once could both pass and leave no Admin. Without the column restriction, an Admin could repoint another Member's Login to their own and read that Member's Private Accounts (T1). |

## Secrets

| Secret | Lives in | Never in | Rotation |
|---|---|---|---|
| Plaid client ID + secret | Edge Function secrets | Postgres, clients, repo, CI logs | Rotate in the Plaid dashboard, update the Edge Function secret |
| Plaid access tokens | Vault (S5) | Clients, logs, Edge Function storage | `/item/access_token/invalidate`, then the token-rotation bypass stores the new token |
| Supabase service-role key | Edge Function secrets (injected) | Clients, repo, CI | Rotate API keys in the Supabase dashboard |
| `pg_net` fallback secret (S8) | Vault and Edge Function secrets | Clients, repo | Replace in both, then redeploy |
| Google OAuth client secret (S2) | Supabase Auth provider config | Clients, repo | Rotate in Google Cloud, update Supabase Auth |
| CI tokens | GitHub Actions secrets, dev environment only | Repo, agent sessions | Revoke and reissue |

The Supabase anon key and the Google OAuth client ID are public by design and are not secrets.

## RLS bypass register

Every place RLS is bypassed, extending [topic 1's D14](01-system-architecture.md#decisions). Anything not listed here goes through RLS. S7 and S9 apply to every row. **Function names are added to each row by the work that builds it**, and from then on CI checks them (S7). This doc fixes what each bypass may do, not its call sequence.

| Bypass | Caller | Kind (S7) | Constraint | Must be tested that… |
|---|---|---|---|---|
| Webhook sync (D10, D11) | Plaid, through an Edge Function | Job-only | Verified `Plaid-Verification` JWT; payload is only a hint (S8) | Unsigned, stale or forged webhooks write nothing; a sync writes only to the Institution Connection it names |
| Daily fallback sync (D10) | `pg_cron` via `pg_net`, through an Edge Function | Job-only | Shared secret from Vault (S8) | A call without the secret is rejected |
| Nightly Balance Snapshot fill (D5) | `pg_cron` | Job-only | Writes only today's Balance Snapshot at the last known balance | It creates no other rows and changes no existing Balance Snapshot; a Member cannot call it |
| Asset Class Mix Refresh (D13, Phase 7) | Scheduled job, host chosen in Phase 7 | Job-only | Writes Suggestions only | It cannot write an Asset Class Mix directly |
| Plaid token exchange (D10) | Member, through an Edge Function | Member-callable, plus job-only token storage | Creates an Institution Connection owned by the caller; token stored in Vault (S5); S20 limit | The new Institution Connection is owned by `auth.uid()`; no Member can read a token or call the storage function; the S20 limit holds |
| On-demand sync (D10) | Member, through an Edge Function | Member-callable request, then job-only sync | Caller must own the Institution Connection; S20 limit | A Member cannot sync another Member's Institution Connection, nor exceed the limit by calling Postgres directly |
| Token rotation (S19) | Repo owner, following the runbook | Job-only | Replaces one token in Vault after `/item/access_token/invalidate` | No Member can call it |
| Cross-visibility aggregates (D2) | Member, or the AI acting for one | Member-callable | Returns only figures the caller's visibility allows (Category totals for Balance-only) | Private Accounts contribute nothing; Balance-only Accounts contribute totals only |
| Accept / reject a Suggestion (D9) | Member | Member-callable | Caller must be allowed to make the change; audit row written in the same transaction | A Member cannot accept a change outside their visibility; no path changes status without an audit row |
| Send an Invite (S4) | Admin, through an Edge Function | Member-callable check, then a service-role Auth call | Caller must be an Admin; Invite bound to one email address; S20 limit | A Standard Member cannot invite; the S20 limit holds; the check step alone creates no Login |
| Accept an Invite (S4) | The invited Login, before it is a Member | Pre-Member | Creates the Member row only for a Login whose verified email matches an open Invite | An Invite cannot be accepted by another email or twice |
| Remove a Member (S16) | Admin, through an Edge Function | Member-callable check, job-only Plaid removal, service-role session revocation | Caller must be an Admin; [removal rules](../domain-rules.md#people--roles); Plaid removal before deletion | A Standard Member cannot remove anyone; afterwards the removed Member has no sessions and no Plaid tokens; the check step alone deletes nothing |
| Delete the Household (S17) | Admin, through an Edge Function | Member-callable check, job-only Plaid removal, service-role Login deletion | Caller must be an Admin with a fresh TOTP check; Plaid removal before deletion | It fails without the step-up check; afterwards no row or token for the Household remains; the check step alone deletes nothing |
| `security_events` triggers (S21) | Postgres, on Member Role changes and Supabase Auth MFA factor changes | Trigger | Insert one event with only S21's fields | A client insert into `security_events` is refused; each role or MFA change writes exactly one event |
| Scheduled Digests (Phase 7) | — | — | Designed in topic 10, which adds the row | — |

## Trust boundaries

A container-level (C4 level 2) view of where each control sits, with Postgres opened up to show the pieces this topic constrains.

```mermaid
flowchart LR
  subgraph device["Member's device (S10, S11)"]
    app["<b>App + local cache</b><br/>[Container: KMP]<br/>only what this Member may see"]
    keys["<b>Keystore / Keychain</b><br/>[OS]<br/>session tokens"]
  end

  subgraph supabase["Supabase"]
    auth["<b>Auth</b><br/>[Container]<br/>Google or password + TOTP (S2, S3)<br/>self-registration off (S4)"]
    api["<b>Data API</b><br/>[Container: PostgREST]<br/>RLS, aal2 required"]
    fns["<b>Edge Functions</b><br/>[Container: TypeScript]<br/>Plaid secret, service-role key"]
    subgraph pg["Postgres [Container]"]
      definer["<b>SECURITY DEFINER functions</b><br/>[SQL]<br/>bypass register (S6, S7)"]
      cron["<b>pg_cron</b><br/>[Scheduler]"]
      vault[("<b>Vault</b><br/>[Encrypted store]<br/>Plaid tokens, pg_net secret (S5, S8)")]
    end
  end

  plaid["<b>Plaid</b><br/>[External system]"]

  app -->|"Member JWT"| auth
  app -->|"Member JWT (aal2)"| api
  app -->|"Member JWT (aal2)"| fns
  api --> definer
  fns -->|"Member JWT or service role,<br/>functions only"| definer
  cron -->|"Snapshot fill"| definer
  cron -->|"pg_net + Vault secret (S8)"| fns
  definer --> vault
  plaid -->|"Signed webhook (S8)"| fns
  fns -->|"Plaid secret + token"| plaid
  fns -->|"service role, Auth admin (S6)"| auth
```

## Boundaries with other topics

- RLS test tooling and the CI checks' implementation: topic 6 ([#7](https://github.com/marotta-jt/HearthLedger/issues/7)).
- The local store, sync, and how the revocation purge works: topic 3 ([#4](https://github.com/marotta-jt/HearthLedger/issues/4)).
- iOS distribution (which decides Sign in with Apple), secrets per environment: topic 8 ([#8](https://github.com/marotta-jt/HearthLedger/issues/8)).
- MCP client registration, tool scopes, Digests: topic 10 (Phase 7).
