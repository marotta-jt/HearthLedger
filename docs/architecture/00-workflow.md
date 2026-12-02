# 00 — AI-driven development workflow

Status: **designed**. This doc is based on Anthropic's AI-native SDLC playbook (see [research notes](../research/ai-native-sdlc-playbook.md)), adapted for one human working with AI agents.

## Principles

- **Files carry the content; each stage leaves an artifact.** Every stage commits a file that the next stage reads, and git history is the audit trail.
- **Advisory vs enforced.** `AGENTS.md` and skills guide agents. Anything that must always hold is enforced by a hook, CI, or branch protection.
- **Reuse before inventing.** Existing skills (Superpowers, mattpocock-skills) handle each stage. We add only criteria and glue.
- **Evidence before "done".** An agent claims completion only by showing the output of the verifying command.

## Stages

```mermaid
flowchart LR
  I[Intent] --> S[Spec] --> P[Plan] --> B[Build] --> R[Review] --> L[Release]
  L -. incident / learning .-> I
  classDef human fill:#fde68a,stroke:#b45309
  class I,S,P,R,L human
```

Highlighted stages end in a human checkpoint. In this project every human role (product owner, tech lead, code owner, release manager) is the same person.

| Stage | Artifact | Skill(s) | Human checkpoint |
|---|---|---|---|
| Intent | `intent.md` | mattpocock-skills:grill-with-docs | Accept intent |
| Spec | `spec.md` | mattpocock-skills:grill-with-docs, mattpocock-skills:domain-modeling | Sign off spec |
| Plan | `plan.md` | superpowers:writing-plans | Accept plan (no edits before this) |
| Build | diff + tests | superpowers:subagent-driven-development, superpowers:test-driven-development | none |
| Review | PR + review findings | /code-review (see [Code review](#code-review)), superpowers:verification-before-completion | Approve PR |
| Release | TBD (architecture topic 8) | TBD (architecture topic 8) | Authorize production |

`superpowers:test-driven-development` is the only TDD skill; `mattpocock-skills:tdd` is not used.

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
- **Stage is derived, not hand-set.** A GitHub Action sets the board's Stage field from which artifacts have been merged, so the board cannot drift from the repo.
- For Low-tier work (see [Risk Tiers](#risk-tiers)), the board skips Spec and Plan.
- A PR closes its Issue.
- CI blocks advancing a stage until that stage's artifact exists.
- This document's Mermaid diagram is the source of truth for the workflow picture; polished visuals are produced from it.

## Packaging for reuse

The workflow is built as a **Claude Code plugin** in `plugins/<name>/`, with this repo acting as its marketplace, and is extracted to its own repo after it has carried 2–3 features (see [ADR 0004](../adr/0004-incubate-workflow-plugin-in-repo.md)).

| Plugin (reusable) | Project (HearthLedger-specific) |
|---|---|
| Stage skills, artifact templates, stage-gate hooks, reusable GitHub Actions workflows, Issue/PR templates | `AGENTS.md`, `CONTEXT.md`, Risk Tier trigger config (read by the plugin), eval tasks |

Stage skills are thin orchestrators. They invoke upstream skills (Superpowers, mattpocock-skills) by name and add our criteria and artifacts; they never copy them. Upstream plugins are pinned to versions, and their diffs are reviewed before upgrading, since a skill update changes agent behavior and plugins can ship hooks and scripts.

## Agent evals (minimal, for now)

- A handful of headless (`claude -p`) tasks, triggered manually (`workflow_dispatch`). They exist mainly to learn the mechanism.
- They expand later to nightly runs and runs on PRs that touch `AGENTS.md` or `.claude/`, and every incident adds a regression task.

## Code review

- Running `/code-review` locally is required before opening a PR.
- A Claude review workflow in GitHub Actions (using our own API key) may be added once costs are understood. The managed Code Review product requires a Team or Enterprise plan.

## Deferred to plugin implementation

- Templates for `intent.md`, `spec.md` and `plan.md`. The playbook provides none.
- Concrete stage-gate hooks and the Action that derives Stage.
- Whether plugins can declare dependencies on other plugins, or whether required plugins are listed in each project's `.claude/settings.json` instead. Not yet verified.
- The plugin's name.
