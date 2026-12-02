# 04 — KMP app architecture

Status: **designed** (grill-with-docs session for [#5](https://github.com/marotta-jt/HearthLedger/issues/5)).

This doc covers how client code is layered, what each platform shares, where topic 3's sync pieces live, how async work and errors are modeled, how dependencies and configuration are wired, and how the client handles sessions. Terms follow [CONTEXT.md](../../CONTEXT.md). Decisions are numbered **A1…** so they stay distinct from topic 1's D1–D14, topic 2's S1–S24 and topic 3's DS1–DS17.

It sets principles and constraints only. The Gradle module graph and dependency rules belong to topic 5 ([#6](https://github.com/marotta-jt/HearthLedger/issues/6)). Class names and call sequences belong to the specs written at build time.

## Decisions

### Layering and sharing

| # | Decision | Why |
|---|---|---|
| A1 | **Shared code has two layers, domain and data.** Domain is pure Kotlin: domain models, rules and engines, with no I/O and no dependency on the local store, Supabase or wire types. Data depends on domain, and exposes repositories that return domain models. A use case exists only when logic spans several repositories; there is no rule that every action needs one. Presentation depends on both. | This follows Google's app architecture guide (UI layer, data layer, optional domain layer), so domain stays testable without fakes for I/O. A mandatory use case per action would be ceremony at a two-Member scale. |
| A2 | **Only domain and data are shared across all platforms. Presentation (screen state and UI logic) is written per UI toolkit:** Kotlin state holders for the Compose UI (A4, A13), and Swift view models for SwiftUI (A14). The iOS app consumes shared code through the domain and data APIs, not through shared view models. | It keeps iOS development idiomatic Swift. Kotlin view models consumed from SwiftUI cause friction with lifecycles, state observation, previews and debugging across languages. Sharing every presenter (rejected) would bring that friction to every screen. A2 and A3 together stay reversible in either direction, because thin view models are cheap to replace, so they have no ADR; these rows are their record. |
| A3 | **View models stay thin**: they map domain models to view state, handle navigation and call repositories. Every business decision (validation, derived figures, what is allowed offline under DS2, how an A17 error is classified) lives in shared domain or data code. **Escape hatch:** a screen whose presentation logic grows heavy and gets duplicated in both toolkits may get a shared presenter, a plain Kotlin class rather than an androidx `ViewModel`. Compose holds it inside its `ViewModel` (A13), and Swift wraps it in its own view model through SKIE (A15). That screen's spec decides this. | The thin rule keeps the logic that matters (rules, sync, engines, money) written once, so little is duplicated across toolkits. The escape hatch handles the screens where duplication does appear, without imposing shared presenters everywhere. |
| A4 | **Android and web share one Compose Multiplatform UI codebase**, including its state holders, as [ADR 0003](../adr/0003-compose-multiplatform-for-web.md) requires. Android-only APIs (Plaid Link SDK, Credential Manager, WorkManager) sit behind platform seams, so shared code never calls them directly. | Web reuses the Android UI only if that UI is written in common source. |
| A5 | **The local store is the single source of truth for what screens show.** Screens observe the store; network results are written into the store, never handed straight to the UI. The results of online-only actions (DS2) and cached D2 figures (DS15) are persisted in the same way before they are shown. | This is what makes offline reading (DS2) work the same as online reading, and it gives one place where the revocation purge (DS14) takes effect. |
| A6 | **supabase-kt is the Supabase client, and only the data layer uses it.** No other layer imports it or sees its types. | It supports every target, wasmJs included, and already handles Auth with MFA, PKCE and token refresh. Keeping it in one layer makes it replaceable. |
| A7 | **The client has no Plaid provider seam.** The seam is TypeScript ([ADR 0002](../adr/0002-plaid-behind-a-provider-seam.md), [ADR 0005](../adr/0005-server-compute-in-edge-functions-and-postgres.md)), and shared code knows only Institution Connections. Mobile shells launch the native Plaid Link SDKs. When web ships (A12), it uses **Plaid Hosted Link** in a new tab, completed server-side through our token exchange function, so the web app still loads no third-party scripts (S23). Hosted Link mechanics are confirmed in the spec that adds web. | Plaid's taxonomy must never leak inward (ADR 0002). Embedding Link's script on web would break S23's strict CSP, which protects a session token that any script on the page can read. |
| A8 | **The Net Worth Forecast engine (D3) and the Monarch import parser (D12) are pure domain code.** The engine takes an injected random seed, works in batches, yields between batches, and can be cancelled. Writing parsed Import Transactions goes through the data layer. | On Wasm, `Dispatchers.Default` runs on the browser's main thread, so a long run that never yields would freeze the web UI. Batching lets one implementation run everywhere. An injected seed makes forecasts reproducible in tests. A Web Worker is considered only if Phase 6 shows the single-threaded run is too slow. |
| A9 | **Topic 3's sync machinery is all in the data layer**: the local store (DS8), cursor pull (DS10), outbox and push (DS11), purge and widened pulls (DS14, DS16), and the wire types (DS3), which are mapped to domain models at the data layer's edge. **The DS15 offline overlay is pure domain code**: given a cached D2 figure and the Member's pending writes, it returns the figure marked as pending. The data layer supplies those inputs. | Sync is I/O and belongs with the store. The overlay is a calculation on money, so keeping it pure makes it testable without a store or network. |
| A10 | **Amounts are a domain Money type in integer cents, never floating point.** Postgres `numeric` values are converted at the DS3 seam. Holding quantities and unit prices are not amounts and are not limited to cents; their representation is set in the spec that adds Holdings. The forecast engine may use floating point internally, and converts back to Money at its output. | All amounts are USD ([domain rule](../domain-rules.md#constraints)), so cents are exact. Floating point drifts on sums of cents, and Splits must sum exactly (DS11). Monte Carlo needs fast floating-point arithmetic, and its output is an estimate anyway. |
| A11 | **The domain gets "now" from an injected clock**, and works with local dates in the Household's time zone ([domain rule](../domain-rules.md#constraints)), never the device's time zone. | Balance Snapshot days and Budget months are Household dates (DS6). An injected clock lets tests pin the date. |
| A12 | **Android and iOS ship first; the web app ships in Phase 3** ([roadmap](../roadmap.md)), when reports benefit from a large screen. Until then, web stays possible: the Compose UI stays in common source (A4), every shared library must support wasmJs, and shared code and the Compose UI compile for wasmJs in CI. The web clauses of A7, A20, A23 and A25, and DS8's OPFS store, apply once web ships. | Web carries most of this topic's platform-specific complexity (those clauses, plus A8's single-threaded constraint) and is a third target to build and host. [ADR 0003](../adr/0003-compose-multiplatform-for-web.md) still decides *how* web is built; this decides only *when*. It is cheap to reverse, so it has no ADR. |

### Presentation and Swift interop

| # | Decision | Why |
|---|---|---|
| A13 | **Compose state holders are androidx `ViewModel`s** (in common source, per A4), each exposing one immutable UI state as a `StateFlow` and action methods. | Standard Jetpack practice, and common source lets web reuse them (A4). |
| A14 | **SwiftUI uses Swift `@Observable` view models that call shared repositories and use cases (A1) directly.** They map shared domain models into their own view state. | Keeps Kotlin interop types out of SwiftUI views, so previews and view code stay plain Swift (A2). |
| A15 | **SKIE bridges async APIs to Swift**: suspend functions become `async` with cancellation, `Flow` becomes `AsyncSequence`, and sealed types become exhaustively switchable in Swift. The Kotlin version is pinned to one SKIE supports. Kotlin's own Swift export replaces SKIE once it is stable and handles `Flow`. | Without a bridge, Swift sees callback-based wrappers with no cancellation and non-exhaustive class hierarchies instead of enums. KMP-NativeCoroutines covers async only, not enums. |
| A16 | **The iOS framework exposes only domain models, repositories, use cases (A1), the session state (A24), the error types (A17), the factory (A21), the platform seam interfaces Swift implements, and any shared presenters (A3).** Local store entities, wire types (DS3), supabase-kt and sync internals are not visible to Swift. How exports are declared is topic 5's. | A small surface keeps the Swift API stable as internals change, and keeps the framework header small. |

### Async work and errors

| # | Decision | Why |
|---|---|---|
| A17 | **Expected failures become typed results at the data boundary; exceptions are for bugs.** Expected failures include being offline, an RLS refusal, a rate limit (S20) and a revoked session. Each kind of failure the UI must handle differently gets its own case in a sealed error type. Coroutine cancellation is always rethrown, never caught as a failure. | Every shell sees the same failure cases and can handle them exhaustively. A caught cancellation would leave work running after its screen is gone. |
| A18 | **Repositories expose a cold `Flow` for observed data** (read from the store, A5) **and `suspend` functions for one-shot commands.** There are no callback APIs. `StateFlow` appears only in presentation. Every public suspend function is safe to call from the main thread, and dispatchers are injected, never hard-coded. | One shape for every repository, which SKIE maps cleanly to Swift (A15). Injected dispatchers let tests run on a test dispatcher. |
| A19 | **Sync and outbox pushes run in an app-wide scope owned by the data layer**, never in a screen's scope. A Member's write is applied to the store and appended to the outbox (DS11) in one local transaction inside that scope. Screens only observe and trigger. | Leaving a screen must not cancel a write the Member already made, or a pull that other screens depend on. |
| A20 | **Background work only flushes the outbox**: WorkManager with a network constraint on Android, an opportunistic background task on iOS. Web has no background work and flushes when it is opened. There is no background pull in MVP; pulls follow DS13. | Unsent writes are the only thing that is lost if the app is not reopened. Pulling in the background would add battery cost and OS scheduling limits for data that is refreshed on foreground anyway. |

### DI and configuration

| # | Decision | Why |
|---|---|---|
| A21 | **Dependency injection uses Koin**, and a test checks that the whole graph resolves. The iOS app gets shared objects through a small factory, not through Koin directly. Platform seams (A4) are interfaces implemented per platform and bound in Koin; the iOS app passes its Swift implementations to the factory at startup. | It is the most established KMP option and supports iOS and wasmJs. Koin resolves at run time, so the graph test catches a missing binding before a Member does. |
| A22 | **A client build contains only public values**: the anon key and the Google OAuth client ID, which S19 names as public by design, and the per-platform Google client IDs that A25's native sign-in needs, which are public for the same reason, plus non-secret identifiers such as the Supabase URL and the Plaid environment name. They are injected at build time per environment; the mechanism and values are topic 8's. A secret in a client build is a defect. Whether a build check enforces this is topic 6's call. | Anything shipped in an app can be extracted from it. Every secret already has a server-side home (S5, S19). |

### Session and identity

| # | Decision | Why |
|---|---|---|
| A23 | **supabase-kt stores the session through our own session store**: encrypted with a key held in the Android Keystore, and stored in the iOS Keychain at the *after first unlock, this device only* level. On iOS, the local store file keeps the default *until first user authentication* file protection, never a stricter class. On web, the session lives in browser storage, where any script on the page could read it; S23's strict CSP is what protects it. | S11 requires OS key stores. *After first unlock* lets the background outbox flush (A20) read the token and open the store while the device is locked, which a stricter file protection class would prevent. *This device only* keeps the token out of backups restored to another device. |
| A24 | **Shared auth exposes one session state**: signed out, needs MFA enrollment, needs an MFA challenge, or signed in at `aal2`. Shells route on it. The data layer starts sync only at `aal2`. | RLS refuses everything below `aal2` (S3), so syncing earlier would only produce refusals. One state keeps the shells' routing identical. |
| A25 | **On mobile, Sign in with Google (S2) uses the platform's native flow**: Credential Manager on Android and Google's iOS sign-in SDK, each producing a Google ID token that the app passes to shared auth, which signs in through supabase-kt. Android's Compose UI reaches Credential Manager through a platform seam (A4); Swift calls Google's SDK directly. Web's flow is chosen when web ships (A12). Email and password sign-in is shared code. | A native sheet avoids a browser hop and the deep-link setup a redirect needs on mobile. |
| A26 | **The data layer detects a revoked session and wipes the cache** (DS14). A session the server refuses to refresh counts as revoked. The outbox is kept for the same Login (DS14). Shells only react to the signed-out state. | The wipe must happen even if no screen is open, and every shell must behave the same. |

## Client components

A component-level (C4 level 3) view of one app. The shared KMP library is linked into each app; the web app, when it ships (A12), has the same shape as the Android app.

```mermaid
flowchart TB
  subgraph androidApp["Android app [Container]"]
    compose["<b>Compose UI + ViewModels</b><br/>[Component: Compose Multiplatform, common source]<br/>thin, per A3 (A4, A13)"]
    androidImpl["<b>Android platform code</b><br/>[Component: Kotlin]<br/>Plaid Link SDK, Credential Manager,<br/>WorkManager, Keystore"]
  end

  subgraph iosApp["iOS app [Container]"]
    swiftui["<b>SwiftUI views + view models</b><br/>[Component: Swift, @Observable]<br/>thin, per A3 (A14)"]
    iosImpl["<b>iOS platform code</b><br/>[Component: Swift]<br/>Plaid Link SDK, Google sign-in,<br/>background task, Keychain"]
  end

  subgraph shared["Shared KMP library [Library: Kotlin Multiplatform, linked into each app]"]
    data["<b>Data layer</b><br/>[Component: Kotlin]<br/>repositories, sync and outbox (A9, A19),<br/>session state and wipe (A24, A26)"]
    domain["<b>Domain layer</b><br/>[Component: pure Kotlin]<br/>models, Money, rules, forecast engine,<br/>import parser, DS15 overlay (A8–A11)"]
    seams["<b>Platform seams</b><br/>[Component: Kotlin interfaces]<br/>bound in Koin (A21)"]
    store[("<b>Local store</b><br/>[Component: Room 3.0]<br/>cache + outbox (DS8, DS11)")]
  end

  api["<b>Data API</b><br/>[Container: PostgREST]"]
  auth["<b>Auth</b><br/>[Container: Supabase Auth]"]
  fns["<b>Edge Functions</b><br/>[Container: TypeScript]"]
  plaid["<b>Plaid</b><br/>[External system]"]

  compose -->|"Flow + suspend (A18)"| data
  swiftui -->|"AsyncSequence + async via SKIE (A15)"| data
  compose & swiftui -->|"Domain models"| domain
  data --> domain
  data --> store
  data -->|"Sign-in, MFA, refresh via supabase-kt (A6, A24)"| auth
  data -->|"supabase-kt (A6)"| api
  data -->|"supabase-kt (A6)"| fns
  compose & data --> seams
  swiftui -->|"Plaid Link, Google sign-in"| iosImpl
  androidImpl -.->|"implements"| seams
  iosImpl -.->|"implements"| seams
  androidImpl & iosImpl -->|"Plaid Link"| plaid
```

## Boundaries with other topics

- Gradle module graph, dependency rules, how the iOS framework declares its exports, and how the iOS app consumes it: topic 5 ([#6](https://github.com/marotta-jt/HearthLedger/issues/6)).
- Test tooling, including the DI graph test and the wasmJs compile check: topic 6 ([#7](https://github.com/marotta-jt/HearthLedger/issues/7)).
- Configuration values per environment, and web hosting: topic 8 ([#8](https://github.com/marotta-jt/HearthLedger/issues/8)).
- Logging and sync health: topic 7 (Phase 1).
