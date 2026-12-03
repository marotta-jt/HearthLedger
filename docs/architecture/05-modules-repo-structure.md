# 05 — Modules & repo structure

Status: **designed** (grill-with-docs session for [#6](https://github.com/marotta-jt/HearthLedger/issues/6)).

This doc covers how the Gradle build is split into modules, which module may depend on which and how that is enforced, what each module compiles for, how the iOS app consumes shared code, where non-Gradle code lives, and how build logic is shared. Terms follow [CONTEXT.md](../../CONTEXT.md). Decisions are numbered **M1…** so they stay distinct from topic 1's D1–D14, topic 2's S1–S24, topic 3's DS1–DS17 and topic 4's A1–A26.

It sets principles and constraints only. Modules and directories are named only where the structure itself is the decision. CI checks and test tooling belong to topic 6 ([#7](https://github.com/marotta-jt/HearthLedger/issues/7)); environments and configuration values belong to topic 8 ([#8](https://github.com/marotta-jt/HearthLedger/issues/8)).

## Decisions

### Module graph

| # | Decision | Why |
|---|---|---|
| M1 | **Each feature is one Gradle module, with topic 4's layers as packages inside it** (domain, data, UI). A feature module is created when the phase that builds it starts. | One folder holds everything an agent needs for one capability, which matches the vertical slices in the [workflow](00-workflow.md#stage-0-breakdown-per-phase) and keeps the module count low. Three modules per feature were rejected: they triple build configuration and scatter one capability across folders, for layer rules that M3 and M7 enforce in other ways. Cheap to reverse (a feature can be split later), so no ADR. |
| M2 | **Modules form three tiers, and depend only downward**: app shells and the iOS umbrella framework (M13), then features, then core. The only sideways edges are an `:impl` depending on its own `:api`, a feature depending on another feature's `:api`, and an `:api` depending on another `:api` (M4). **Core is four modules**: `core/domain` (Money, clock, Household dates, IDs, the A17 error types, the A24 session state), `core/data` (supabase-kt, session handling, the local store and sync), `core/wire` (M9) and `core/ui` (theme and shared Compose components). `core/data` and `core/ui` depend on `core/domain`, and `core/data` on `core/wire`. The Android and web shells depend on every feature, and on `core/data` and `core/ui`. | Splitting core by layer lets the module graph enforce what one module could not: `core/domain` stays pure (M8), and only `core/data` sees supabase-kt and Room (M7). No ADR: moving code between core modules is a refactor, not a migration. |
| M3 | **A feature module's Compose UI, including its ViewModels (A13), lives in a `ui` source set shared only by Android and `wasmJs`.** Domain and data packages live in `commonMain`. The `ui` source set is the common source that A4 and A13 mean: shared by Android and web. | iOS never compiles or links Compose (A2). `ui` depends on `commonMain` and never the reverse, so the compiler stops data code from calling UI code. No ADR: it follows directly from A2. |
| M4 | **Code that no feature owns goes to core** (Money, dates, IDs, the Household View and Member View, session). **Code a feature owns stays in it**, however many features use it. When another feature first needs it, the owner splits into `:api` (domain models and capability interfaces such as repositories and use cases, no implementations, no UI) and `:impl`. An `:api` module depends only on `core/domain` and other `:api` modules. An `:impl` module, or an unsplit feature, may depend on other features' `:api` modules, never on another `:impl`. Moving between features' screens is composed in the shells. | Deciding by ownership keeps core small and gives each glossary concept one home; "shared by several features" would pull Transactions and Categories into core as soon as Budgets needs them. Depending only on `:api` keeps implementations isolated and makes `:api` pure by construction (M8). Gradle rejects cycles, so no feature order needs declaring. No ADR: a split is local to one feature and can be undone. |
| M5 | **The local store and sync live in `core/data`**: the Room database with every entity and DAO, cursor pull (DS10), the outbox and push (DS11), and the revocation purge and widened pulls (DS14, DS16). Feature data packages read and write through `core/data`'s DAO and entity types; Room itself stays an `implementation` dependency of `core/data` (M7), so features cannot open the database or build their own queries. | Room needs one database class that lists every table at compile time, and pull, push and purge work across every table. Spreading entities across features would need a registration scheme and scatter the purge. No ADR: Room's single database class left no real alternative, and the store is a cache (DS8), so moving entities later is a refactor with no data migration. |
| M6 | **Features follow the glossary's sections**: people, accounts (including Institution Connections), investments (Holdings and portfolio allocation), net-worth (Balance Snapshots), transactions, budgets, goals, forecasting and suggestions, plus `auth` for the sign-in UI over `core/data`'s session. The Net Worth Forecast engine (A8) lives in forecasting's domain package, and the Monarch import parser (D12) in transactions'. Phase 0's walking skeleton needs only `auth` and `accounts`. Concepts not listed here, such as Phase 3's reports and Phase 7's Digests, are placed in that phase's breakdown. | Modules follow the [CONTEXT.md](../../CONTEXT.md) sections, so an Issue's concepts point straight to a module. `auth` (sign-in, not a glossary concept) and `suggestions` (the AI section) are the two names not taken from a glossary term. No ADR: naming that follows the glossary. |

### Dependency rules

| # | Decision | Why |
|---|---|---|
| M7 | **Dependency rules are enforced first by the module graph and source sets.** Only `core/data` depends on supabase-kt and Room. Feature data packages reach the server and the store only through `core/data`'s API (DAO and entity types, sync, and a typed call API for online-only RPCs and Edge Functions), which exposes no supabase-kt types. Core and feature modules use Kotlin's explicit API mode. **These rules need a lint check**, because a feature's layers share a module: a feature's domain package imports only M8's allowlist, `core/domain`, and `:api` modules; its UI code does not import `core/wire` or `core/data`'s DAO and entity types, so screens read the store only through repositories (A5, A18); store and wire mapping code, and the constructors of repositories and use cases, stay `internal`, because a public constructor would put `core/data` types in the Swift header (M14). Topic 6 builds the check. | A rule the compiler enforces cannot drift. Keeping supabase-kt and Room in one core module makes A6 and A9 hold without reviewing imports. Explicit API mode makes every public declaration a deliberate choice, which keeps A16's Swift surface small. No ADR: this enforces A6 and A9, which are already recorded. |
| M8 | **`core/domain` depends only on the Kotlin standard library, `kotlinx-coroutines-core` and `kotlinx-datetime`,** enforced by its module graph, and exposes the two kotlinx libraries as `api` dependencies because its types and `:api` interfaces may use `Flow` and dates. `:api` modules (M4) follow the same allowlist, since they depend only on `core/domain` and on each other. Feature domain packages follow the same allowlist through M7's lint check. Adding a library amends this row. | A1 requires pure domain code. A8's engine needs coroutines to yield and be cancelled, and A11 needs local dates; nothing else in domain needs a library. Dispatchers are still injected, never hard-coded (A18). No ADR: it restates A1 as a dependency list. |
| M9 | **Generated Kotlin wire types (DS3) live in `core/wire`, which holds only generated code.** `core/data` and feature modules depend on it as `implementation`; only data packages use it (M7). | Keeps generated and hand-written code apart, so DS3's drift check compares one directory. Wire types stay invisible to Swift and to the shells (A9, A16). No ADR: it places DS3's output. |
| M10 | **Use cases (A1) and repositories are implemented in data packages** (in `:impl` once a feature is split). Domain packages hold models, rules and engines, with no repository interfaces. A repository or use case gets an interface when it is exposed through an `:api` (M4), where the interface lives, or when its spec wants one for test fakes. | A1 says when a use case exists but not where it lives. Google's guide puts use cases in an optional domain layer; here A1's domain has no I/O, and a use case calls repositories, so it is implemented with them in data. Domain stays free of I/O-shaped interfaces it does not need. No ADR: moving a use case is a refactor. |
| M11 | **A platform seam interface (A4, A21) lives with the layer that calls it**: UI seams (Plaid Link launch, Credential Manager) in the `ui` source set, data seams (the session store's key storage, A23; scheduling the outbox flush, A20) in data packages or `core/data`. Implementations live in the platform source sets (`androidMain`, `iosMain`, `wasmJsMain`) where Kotlin can reach the API. Until web ships, a web implementation may be a stub that reports the capability as unavailable, so the web shell's Koin graph still resolves (M18). A seam gets a Swift implementation, passed to the factory (A21), only when its API cannot be reached from Kotlin, and its interface must then live in an exported module (M14) so Swift can see it. Where SwiftUI calls a native SDK itself (Google sign-in, Plaid Link; A7, A25), there is no seam. | A seam stays next to its only caller, so no module exists just to hold interfaces. Kotlin implementations in `iosMain` need no wiring from Swift. No ADR: placement only. |
| M12 | **Each core or feature module (or `:impl`) that has bindings declares its own Koin module. Only the composition roots assemble them and start Koin**: the Android and web shells, and the iOS factory (M13). That is also where each `:api` is bound to its `:impl` (M4). A Koin module declaration is public so the roots can reach it, and marked hidden from Objective-C so it never appears in the Swift header (A16, A21). | Each module owns its bindings, and only the root sees all of them. A21's graph test then covers every `:api` binding. No ADR: standard Koin practice. |

### iOS framework

| # | Decision | Why |
|---|---|---|
| M13 | **One umbrella module produces the only framework the iOS app links.** SKIE (A15) is applied there and nowhere else, and the A21 factory lives there. | Kotlin/Native needs a single framework per app: two would each carry their own runtime and their own copies of shared types. SKIE configures that one framework. No ADR: Kotlin/Native leaves no real alternative. |
| M14 | **The umbrella exports `core/domain`, every `:api` module and every unsplit feature**, and links `:impl` modules, `core/data` and `core/wire` without exporting them. Inside an exported module, `internal` keeps data internals out of the Swift header, as M7's lint check enforces; Swift gets repositories and use cases from the factory (A21). Koin module declarations are hidden from the header (M12). | Exports are not transitive, so supabase-kt, Room and wire types never reach Swift, and modules that are not exported keep dead-code elimination. The result is A16's surface, without a hand-kept list of classes. No ADR: it implements A16. |
| M15 | **The iOS app consumes the framework through a local Swift package** whose Xcode scheme pre-action runs Gradle's framework build. A prebuilt XCFramework and a Run Script build phase were rejected. SKIE is applied inside that Gradle build (M13), so it does not depend on how Xcode triggers it. A failed Kotlin build must fail the Xcode build, never link a stale framework. Xcode may ignore a failed pre-action, so the walking skeleton must show this holds (for example, a build-phase check that the framework is fresh); if it cannot, the app switches to a Run Script build phase. | Every Xcode build picks up Kotlin changes, with no manual rebuild step (as a prebuilt XCFramework needs) and no project-file workarounds such as turning off user script sandboxing (as a Run Script phase needs). A prebuilt XCFramework suits a separate iOS team or a distributed binary, and neither applies. Cheap to reverse, so no ADR. |
| M16 | **The Swift app is one app target, with Swift folders named after the Kotlin features** (M6). There are no per-feature Swift packages. | Matching names let an agent find both halves of a capability. Per-feature packages would add a second module graph to maintain for thin view models (A3). The app can be split later if it grows. No ADR: cheap to reverse. |

### Targets

| # | Decision | Why |
|---|---|---|
| M17 | **Core and feature modules compile for Android, `iosArm64`, `iosSimulatorArm64` and `wasmJs`.** Whether `core/domain` also gets a host target for fast tests is topic 6's call. **Compose code compiles for Android and `wasmJs` only**: `core/ui` and each feature's `ui` source set (M3), never iOS (A2). There is no `iosX64` target. | A12 requires shared code and the Compose UI to compile for wasmJs from Phase 0. Intel Mac simulators are not used, and each extra native target adds build time. No ADR: it implements A12. |
| M18 | **A minimal web app module exists from Phase 0.** It links a `wasmJs` executable that starts the Compose UI, and it is built but never deployed until web ships in Phase 3 (A12). | Linking an executable catches problems a library compile cannot, such as a library with no `wasmJs` artifact or a Koin graph that fails at startup. It costs one small module. No ADR: removable at any time. |

### Repo layout

| # | Decision | Why |
|---|---|---|
| M19 | **The Gradle root is the repo root.** `supabase/` follows the Supabase CLI's layout (`migrations/`, `functions/`), and the generated TypeScript types (DS3) live in the Edge Functions' shared folder under it. `iosApp/` holds the Xcode project. The workflow plugin lives in `plugins/<name>/` ([ADR 0004](../adr/0004-incubate-workflow-plugin-in-repo.md)), and docs stay in `docs/`. There is no catch-all scripts folder: a tool lives next to what it serves. | Each tool finds its files where its own defaults expect them, so no path configuration is needed. A catch-all folder hides who owns a script. No ADR: it follows each tool's defaults. |
| M20 | **The Kotlin wire-type generator (DS3) is a JVM Gradle module next to `core/wire`**, run by a Gradle task against the migrated database. It is never shipped in an app and is not part of `build-logic/`. | It is a tool with its own code and tests, so it lives next to what it serves (M19). Keeping it out of `build-logic/` means a generator change does not invalidate every module's build configuration. No ADR: placement only. |

### Build conventions

| # | Decision | Why |
|---|---|---|
| M21 | **Shared build logic lives in an included `build-logic/` build of convention plugins** (core or feature module, Compose UI, Android app, web app, iOS umbrella framework, JVM tool), **with one version catalog** (`gradle/libs.versions.toml`). A module's build file declares only what differs from its convention. | Targets (M17), source sets (M3), explicit API mode (M7) and compiler settings are set once, so a new module cannot silently miss one. No ADR: standard Gradle practice. |
| M22 | **Kotlin, SKIE, KSP and the Compose compiler are pinned in the version catalog and upgraded together**, holding to A15's SKIE-supported Kotlin pin. How upgrades are proposed is topic 6's. | SKIE hooks into the Kotlin compiler, so a new Kotlin release breaks it until SKIE ships support. Moving the four together keeps the build from landing on a mix that does not compile. No ADR: it applies A15 to the build. |

## Module graph

A component-level (C4 level 3) view of the Gradle modules. `accounts` stands for any unsplit feature, and `transactions` and `budgets` show a split feature and a feature that uses it (M4); neither exists until its phase. Every arrow points downward, except a feature's edge to an `:api` (M2, M4).

```mermaid
flowchart TB
  subgraph shells["App shells and iOS framework"]
    android["<b>Android app</b><br/>[Module]<br/>Koin root (M12)"]
    web["<b>Web app</b><br/>[Module: wasmJs, not deployed until Phase 3]<br/>Koin root (M12, M18)"]
    umbrella["<b>iOS umbrella framework</b><br/>[Module]<br/>SKIE, factory, Koin root (M13)"]
  end

  iosApp["<b>iOS app</b><br/>[Xcode project: SwiftUI]<br/>local Swift package (M15)"]

  subgraph features["Features (M1, M6)"]
    accounts["<b>accounts</b><br/>[Module: unsplit feature]<br/>domain + data in commonMain,<br/>ui source set (M3)"]
    budgets["<b>budgets</b><br/>[Module: unsplit feature]"]
    txApi["<b>transactions:api</b><br/>[Module]<br/>models + interfaces (M4)"]
    txImpl["<b>transactions:impl</b><br/>[Module]"]
  end

  subgraph core["Core (M2)"]
    coreUi["<b>core/ui</b><br/>[Module: Android + wasmJs]"]
    coreData["<b>core/data</b><br/>[Module]<br/>supabase-kt, Room, sync (M5, M7)"]
    coreWire["<b>core/wire</b><br/>[Module: generated (M9)]"]
    coreDomain["<b>core/domain</b><br/>[Module: pure (M8)]"]
  end

  iosApp -->|"links"| umbrella
  android & web --> accounts & budgets & txImpl
  android & web --> coreUi & coreData
  umbrella -->|"export (M14)"| accounts & budgets & txApi & coreDomain
  umbrella -->|"link only (M14)"| txImpl & coreData & coreWire
  budgets --> txApi
  txImpl --> txApi
  txApi --> coreDomain
  accounts & budgets & txImpl --> coreDomain & coreData & coreWire
  accounts & budgets & txImpl -->|"ui source set only (M3)"| coreUi
  coreUi --> coreDomain
  coreData --> coreDomain & coreWire
```

## Boundaries with other topics

- CI checks and test tooling, including M7's lint check, DS3's drift check, the A21 graph test, whether `core/domain` gets a host test target (M17), and how dependency upgrades are proposed (M22): topic 6 ([#7](https://github.com/marotta-jt/HearthLedger/issues/7)).
- Configuration values per environment: topic 8 ([#8](https://github.com/marotta-jt/HearthLedger/issues/8)).
- Shared design tokens across Compose and SwiftUI: topic 9 (Phase 1).
