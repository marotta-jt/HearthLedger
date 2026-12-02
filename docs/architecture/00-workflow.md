# 00 — AI-driven development workflow

Status: **designed**. This doc is based on Anthropic's AI-native SDLC playbook (see [research notes](../research/ai-native-sdlc-playbook.md)), adapted for one human working with AI agents.

## Principles

- **Files carry the content; each stage leaves an artifact.** Every stage leaves an artifact that the next stage reads, a committed file (Breakdown also produces the phase's Issues). Git history is the audit trail, with the Issues as Breakdown's record.
- **Advisory vs enforced.** `AGENTS.md` and skills guide agents. Anything that must always hold is enforced by a hook, CI, or branch protection.
- **Reuse before inventing.** Existing skills (Superpowers, mattpocock-skills) handle each stage. We add only criteria and glue.
- **Evidence before "done".** An agent claims completion only by showing the output of the verifying command.

## Stages

```mermaid
flowchart LR
  D["Breakdown (per phase)"] --> I[Intent]
  I --> S[Spec] --> P[Plan] --> B[Build] --> R[Review] --> L[Release]
  L -. incident / learning .-> I
  classDef human fill:#fde68a,stroke:#b45309
  class D,I,S,P,R,L human
```

Highlighted stages end in a human checkpoint. In this project every human role (product owner, tech lead, code owner, release manager) is the same person.

| Stage | Artifact | Skill(s) | Human checkpoint |
|---|---|---|---|
| Breakdown (per phase) | Phase `intent.md` and the phase's Issues | mattpocock-skills:grill-with-docs | Accept intent and the Issue list |
| Intent | `intent.md` | mattpocock-skills:grill-with-docs | Accept intent |
| Spec | `spec.md` | mattpocock-skills:grill-with-docs, mattpocock-skills:domain-modeling | Sign off spec |
| Plan | `plan.md` | superpowers:writing-plans | Accept plan (no edits before this) |
| Build | diff + tests | superpowers:subagent-driven-development, superpowers:test-driven-development | none |
| Review | PR + review findings | /code-review (see [Code review](#code-review)), superpowers:verification-before-completion | Approve PR |
| Release | TBD (architecture topic 8) | TBD (architecture topic 8) | Authorize production |

Breakdown runs once per phase; Spec through Release run once per Issue. Whether Intent also runs per Issue is open (see [Deferred](#deferred-to-plugin-implementation)). The incident/learning loop re-enters at Intent: a learning is filed as a new Issue, with its Risk Tier and "Depends on" set when it is filed, and does not trigger a new Breakdown. See [Stage 0](#stage-0-breakdown-per-phase).

`superpowers:test-driven-development` is the only TDD skill; `mattpocock-skills:tdd` is not used.

## Stage 0: Breakdown (per phase)

Breakdown turns a phase from [roadmap.md](../roadmap.md) into Issues. For when it is held, see the roadmap's [planning levels](../roadmap.md#planning-levels).

- **Input:** the phase's roadmap entry (goal and exit criteria), the `domain-rules.md` sections it touches, and the architecture docs already Designed for it, if any.
- **Artifact:** the phase's `intent.md` in `docs/work/phase-<n>-slug/`, and the phase's Issues in its Milestone.
- **Skill:** mattpocock-skills:grill-with-docs.
- **Checkpoint:** accept the phase intent, then the Issue list.

**Slicing rule.** Each Issue is a vertical, capability-sized slice: schema, RLS, shared logic and the UI shells for one cluster of glossary concepts. Do not slice by layer or by platform. An Issue is the right size when:

1. Its work fits one agent session: spec and plan for [High](#risk-tiers) tier, the Issue itself for Low tier. It should need only a few `domain-rules.md` sections and one or two architecture docs.
2. It has a single Risk Tier.
3. It can be demonstrated or tested on its own.

If High triggers (RLS, money calculations, and so on) cover only part of a slice, split that part into its own Issue when it can be tested on its own. Otherwise the whole slice is High.

Foundation Issues (infrastructure, tooling, CI) and architecture-topic Issues are exempt from the vertical rule, since they deliver no user capability. They still follow criteria 1 and 2.

**Steps.**

1. Split the phase into Issues by the slicing rule. Exit criteria are not units of work: split the ones that bundle several capabilities, and turn gate-like ones ("used for 2 weeks", "access approved") into acceptance criteria or a checklist.
2. Give each Issue a Risk Tier, a "Depends on" line, and the exit criteria it covers.
3. Create Issues for the architecture topics this phase's breakdown owns (see the topic table in the [architecture README](README.md)).
4. **Coverage check.** Every exit criterion is covered by at least one Issue; a criterion with no Issue means the breakdown is not done. Foundation and topic Issues may cover no criterion.

**Phase intent.** The phase's `intent.md` states why the phase exists and what it must achieve, in the project's glossary terms. It is short, and links to the roadmap entry and the `domain-rules.md` sections the phase needs instead of copying them. It is written during Breakdown, while an Issue's own artifacts are written when it is picked up ([roadmap](../roadmap.md#planning-levels)). Every Issue links to the phase intent, so each session gets the phase's context without loading the whole roadmap.

**Reuse.** The Stage 0 procedure, slicing rule, coverage check and Issue template belong to the plugin; the roadmap, Risk Tier triggers and glossary belong to the project (see [Packaging for reuse](#packaging-for-reuse)). The plugin will need the roadmap in a fixed shape; defining it is [deferred](#deferred-to-plugin-implementation).

## Risk Tiers

| Tier | Triggers | Depth |
|---|---|---|
| **High** | Touches RLS policies, money calculations, Plaid tokens or secrets, or database migrations | Full artifact chain, every checkpoint |
| **Low** | Everything else | No work folder; the Issue template's intent and acceptance criteria act as the spec |

## Context engineering

- `AGENTS.md` is the canonical agent entry point. It holds rules and pointers (to `CONTEXT.md` and `docs/architecture/`), no architecture prose, and stays under 200 lines. `CLAUDE.md` exists only if Claude-specific additions are needed, and then imports `AGENTS.md`.
- Procedures live in skills. Path-specific rules live in `.claude/rules/`.
- When an agent repeats a mistake twice, it becomes one line in `AGENTS.md`, or a hook if it must never happen.
- Skills and plugins are pinned in the repo (`.claude/settings.json`, `.claude/skills/`), so every session, including cloud and CI sessions, runs the same workflow.

## Tracking & visualization (hybrid)

Each kind of information has exactly one home:

| What | Home | Why |
|---|---|---|
| Content: intent, spec, plan, ADRs, glossary | Repo files (`docs/work/<issue#>-slug/`, `docs/adr/`, `CONTEXT.md`) | Agents read it, and it's versioned with the code |
| State & discussion: work item, Risk Tier, Stage, review conversation | GitHub Issue, Projects board, PR | Easy for humans to see, drivable with `gh`, public |

- An Issue is a short summary plus a link to its work folder. It never copies spec content.
- **Stage is derived, not hand-set.** A GitHub Action sets an Issue's Stage field on the board from which artifacts have been merged, so the board cannot drift from the repo.
- Breakdown has no board Stage: it is per phase, and its output is the Issues, gated by the coverage check.
- For Low-tier work (see [Risk Tiers](#risk-tiers)), the board skips Spec and Plan.
- A PR closes its Issue.
- CI blocks advancing an Issue's stage until that stage's artifact exists.
- This document's Mermaid diagram is the source of truth for the workflow picture; polished visuals are produced from it.

## Packaging for reuse

The workflow is built as a **Claude Code plugin** in `plugins/<name>/`, with this repo acting as its marketplace, and is extracted to its own repo after it has carried 2–3 features (see [ADR 0004](../adr/0004-incubate-workflow-plugin-in-repo.md)).

| Plugin (reusable) | Project (HearthLedger-specific) |
|---|---|
| Stage skills (including Breakdown and its coverage check), artifact templates, stage-gate hooks, reusable GitHub Actions workflows, Issue/PR templates | `AGENTS.md`, `CONTEXT.md`, Risk Tier trigger config (read by the plugin), eval tasks |

Stage skills are thin orchestrators. They invoke upstream skills (Superpowers, mattpocock-skills) by name and add our criteria and artifacts; they never copy them. Upstream plugins are pinned to versions, and their diffs are reviewed before upgrading, since a skill update changes agent behavior and plugins can ship hooks and scripts.

## Agent evals (minimal, for now)

- A handful of headless (`claude -p`) tasks, triggered manually (`workflow_dispatch`). They exist mainly to learn the mechanism.
- They expand later to nightly runs and runs on PRs that touch `AGENTS.md` or `.claude/`, and every incident adds a regression task.

## Code review

- Running `/code-review` locally is required before opening a PR.
- A Claude review workflow in GitHub Actions (using our own API key) may be added once costs are understood. The managed Code Review product requires a Team or Enterprise plan.

## Deferred to plugin implementation

- Templates for `intent.md`, `spec.md` and `plan.md`. The playbook provides none.
- Whether each Issue gets its own `intent.md` (and when it is written), or inherits the phase's intent. Decide after the first phase's breakdown.
- The fixed roadmap shape that the Breakdown coverage check parses, the breakdown Issue template, and the check itself.
- Whether the Risk Tier triggers need narrowing, because most Phase 1–6 work touches money calculations or RLS.
- Concrete stage-gate hooks and the Action that derives Stage.
- Whether plugins can declare dependencies on other plugins, or whether required plugins are listed in each project's `.claude/settings.json` instead. Not yet verified.
- The plugin's name.
