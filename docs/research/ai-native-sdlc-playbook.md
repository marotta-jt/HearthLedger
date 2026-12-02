# Research: Anthropic's AI-native SDLC playbook

Input for architecture track topic 0 (AI-driven development workflow, see `docs/architecture/README.md`).
Researched 2026-12-02. Every claim in sections 1 to 6 is sourced. Section 7 is interpretation.

## Sources

| Key | Source | URL |
|---|---|---|
| **PB** | *The AI-native SDLC playbook* (Louis Claxton, claude.com, 2026-08-21) | https://claude.com/resources/articles/the-ai-native-sdlc-playbook |
| **BP** | Claude Code docs: Best practices (`anthropic.com/engineering/claude-code-best-practices` now 308-redirects here) | https://code.claude.com/docs/en/best-practices |
| **CE** | Anthropic Engineering: Effective context engineering for AI agents | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents |
| **MEM** | Claude Code docs: How Claude remembers your project (CLAUDE.md, AGENTS.md, rules) | https://code.claude.com/docs/en/memory |
| **SK** | Claude Code docs: Skills | https://code.claude.com/docs/en/skills |
| **SA** | Claude Code docs: Subagents | https://code.claude.com/docs/en/sub-agents |
| **HK** | Claude Code docs: Hooks guide | https://code.claude.com/docs/en/hooks-guide |
| **GHA** | Claude Code docs: GitHub Actions | https://code.claude.com/docs/en/github-actions |
| **CR** | Claude Code docs: Code Review | https://code.claude.com/docs/en/code-review |
| **VL** | claude.com: Building verification loops in Claude Code with skills | https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills |

Citation format is `[KEY § section]`, using the source's own section headings. The playbook was reachable and read in full. Not read: the playbook PDF download and the linked "How Anthropic secures its AI-native SDLC" article.

---

## 0. Core model (summary)

- **A loop, not a line.** The playbook keeps the six classic stages (Plan, Design, Build, Test, Deploy, Maintain). AI works inside each stage, handoffs are automated, and Maintain feeds back into Plan. [PB § What is an AI-native SDLC?]
- **The artifact chain is the backbone.** Each stage commits a versioned artifact that the next stage reads: `intent.md` → `spec.md` → `plan.md` → diff + tests → PR + review findings → incident record → new `intent.md`. The commit chain is also the audit trail. [PB § What is an AI-native SDLC?]
- **Humans stay accountable for judgment calls.** The closing line is "The loop keeps running. Human judgement stays above it." [PB § Closing thoughts]
- **Plays.** Each stage contains "plays". Each play covers what changes, getting started (prerequisites), implementation steps, governance, and measurement. The plays form a prerequisite graph, so you can adopt them in a different order. [PB § Plays]
- **Maturity path.** You start by prompting each step by hand. You end with a loop where "each accepted artifact fires the next gate" and humans review only flagged items. [PB § Plays; § Maintenance and closing the loop]
- **Why it matters.** Code is no longer the bottleneck. The bottleneck has moved to human-speed steps (planning, review, test, deploy), and periodic governance committees become the cost. [PB § Code is no longer the bottleneck]

## Lifecycle diagram (as described by PB)

```mermaid
flowchart TD
    trig([Trigger: person, ticket, incident alert]) --> P
    subgraph P[1 Plan]
      P1[Brainstorm with Claude] --> P2[Generate intent.md from template]
    end
    P2 --> G1{Product owner accepts?<br/>recorded as merge / closed review}
    G1 -- reject --> X1([closed])
    G1 -- accept --> D
    subgraph D[2 Design]
      D1[Claude drafts spec.md<br/>constrained by policy skills,<br/>flags concerns] --> D2[Resolve concerns with policy owners]
    end
    D2 --> G2{Product owner signs off<br/>+ tech lead if higher risk}
    G2 --> B
    subgraph B[3 Build]
      B1[Plan mode: read-only,<br/>iterate plan.md] --> G3{Engineer accepts plan<br/>tech lead/architect if higher risk}
      G3 --> B2[Implement: CLAUDE.md, skills,<br/>hooks as guardrails, worktrees,<br/>subagents; auto mode when mature]
    end
    B2 --> T
    subgraph T[4 Test]
      T1[Self-verification loop:<br/>tests/build/screenshot diff,<br/>evidence in transcript] --> T2[CI checks + continuous evals<br/>gate config changes]
    end
    T2 --> DP
    subgraph DP[5 Deploy]
      DP1[AI PR review per REVIEW.md<br/>findings never approve/block] --> G4{Code owner approves<br/>via branch protection}
      G4 --> DP2[CI/CD via PRs; hooks as approval gates;<br/>dev free / staging partial / prod needs release manager]
    end
    DP2 --> M
    subgraph M[6 Maintain]
      M1[Deterministic detection<br/>bands.yaml 1σ log / 2σ diagnose / 3σ propose] --> M2[Headless Claude diagnoses;<br/>confidence gate]
      M3[Recurring security scans] --> M2
      M2 --> M4[Small fix: PR<br/>Larger: new intent.md<br/>Every fixed incident: new eval]
    end
    M4 -- new intent.md --> G1
    M4 -- regression eval --> T2
```

---

## 1. Stages and what happens in each

| Stage | Traditional → AI-native shift | What happens | Source |
|---|---|---|---|
| **1 Plan** | Committee-written requirements → Claude synthesizes pain points into `intent.md` | An idea is captured once, in the originator's own terms, as a version-controlled `intent.md`. Entry can be a person, a ticket, or an incident alert. Steps: describe the problem, brainstorm with Claude until it is concrete, generate from the template (the template can be a skill), correct, commit. Non-engineers use claude.ai or Cowork with a version-control connector. | [PB § What is an AI-native SDLC?; § Stage 1 Plan] |
| **2 Design** | Analyst spec → one agent session guided by skills, versioned in git | Requirements and design happen in one session. Claude turns the accepted `intent.md` into `spec.md`, constrained by org skills for brand, security, compliance, and UX, and flags areas of concern. For front-end work, an optional Claude Design (beta) mockup is exported to Claude Code. This is later automated as a command triggered when an intent is merged; it opens a `spec.md` PR. | [PB § Stage 2 Design] |
| **3 Build** | Handwritten code → generated code + tests with `CLAUDE.md` and skills | Rule: nothing is implemented without an accepted plan. Plan mode is the default start. Institutional knowledge becomes agent-readable files, and guardrails run as code (hooks). Parallel sessions run in worktrees. Auto mode is used once the guardrails are mature. | [PB § Stage 3 Build; § Claude Code plan mode as the default starting point; § Claude Code on auto mode] |
| **4 Test** | QA gates at boundaries → continuous evals | Claude verifies its own work before a human sees it. Agent configuration is gated by an eval suite in CI. | [PB § Give Claude a feedback loop; § Continuous evals in CI] |
| **5 Deploy** | Line-by-line human review → layered agentic review, with humans on critical code and hooks as gates | AI reviews PRs against `REVIEW.md`, and code owners still approve. Hooks act as approval gates. CI/CD integration is phased in, with autonomy tiered by environment. | [PB § AI in the PR review loop; § Hooks as approval gates; § CI/CD integration and deployment] |
| **6 Maintain** | Humans watch production → agents monitor and feed back as `intent.md` | Triggers (band breach, ticket, channel message, schedule) invoke Claude headlessly. Output re-enters the loop as `intent.md` or a PR. Also covers recurring security scans and Claude on-call in Slack (Claude Tag). | [PB § Maintenance and closing the loop; § Recurring codebase scans; § Claude on call with Claude Tag] |

## 2. Entry/exit criteria, gates, and tracking

**What PB does and doesn't define.** PB has no formal entry/exit criteria lists. The closest equivalents are:
- **Entry:** each play's *Prerequisites* list, plus the upstream accepted artifact.
- **Exit:** committing the stage's artifact, plus a recorded human acceptance. [PB § Plays; per-stage "Getting started" and "Governance" subsections]

| Stage | Entry (prerequisites) | Exit / gate | How acceptance is recorded | Source |
|---|---|---|---|---|
| Plan | None. Needs an agreed template and an intent home (an `intent/` folder in the product repo, or a dedicated repo) | Product owner accepts or rejects | Merge of the artifact, or the closed review; git history of the intent home | [PB § Stage 1 Plan] |
| Design | Accepted `intent.md`; policies encoded as skills | Product owner signs off; a tech lead joins for higher-risk work; flagged concerns resolved with policy owners; a human decides whether to start plan mode | `spec.md` committed beside `intent.md`; spec, prompt, and skill versions logged | [PB § Stage 2 Design] |
| Build: plan | `intent.md`/`spec.md` (`CLAUDE.md` helps) | Plan detailed enough that a new engineer could implement from it alone. Engineer approves routine plans; tech lead or architect approves higher-risk ones. Claude cannot edit files until the plan is accepted. | `plan.md` committed, with its revisions and the name of the accepter logged. `plan.md` is updated in the same commit when implementation diverges ("consider a hook" to enforce this; none is specified). | [PB § Claude Code plan mode as the default starting point] |
| Build: auto mode | Tuned `CLAUDE.md`, policy skills, blocking hooks, runnable test suite | Used only for routine, tightly specified, well-tested, small-blast-radius work | Review shifts to artifacts after longer runs | [PB § Claude Code on auto mode] |
| Test: feedback loop | None | Verification is part of "done". Checks are single commands that exit non-zero on failure. Bug fixes: a failing test is committed first, then fixed without editing it (a hook blocks test edits). | Literal command output, build logs, and screenshot diffs in the transcript and the PR check run; code owner approves | [PB § Give Claude a feedback loop] |
| Test: evals | `CLAUDE.md` + feedback loop | Pass-rate threshold is a merge check for changes to `CLAUDE.md`, skills, or hooks (PB gives no number) | CI run logs; config owner approves | [PB § Continuous evals in CI] |
| Deploy: PR review | Updated `CLAUDE.md`, skills, defined subagents | Branch protection requires a code owner; AI findings neither approve nor block | PR history | [PB § AI in the PR review loop] |
| Deploy: gates | None | Hooks allow, ask, or block (change sign-off, release authorization, protected paths). A block explains how to get approval. | Allow/block decisions logged with timestamps | [PB § Hooks as approval gates] |
| Deploy: CI/CD | PR review loop + gate hooks | Agent opens PRs and never pushes directly; prod needs a release manager | Each run acts under the agent's own identity | [PB § CI/CD integration and deployment] |
| Maintain | `intent.md` format, PR review, hooks, rollback path | A confidence gate between stages (deterministic check or adversarial reviewing agent) decides whether to continue or escalate | Invocations, findings, and triage logged; dismissals need reasons; service owner approves | [PB § Maintenance and closing the loop; § Recurring codebase scans] |

**Supporting guidance on gates (Claude Code docs).**
- **Two kinds of instruction.** Non-deterministic instructions (prompt, `CLAUDE.md`, skills) are applied by the model's judgment. Deterministic ones (hooks, deny rules, managed settings, tests, CI, branch protection) are enforced by the harness every time. "Who has the last word" is branch protection or a person approving the merge. [BP § Deterministic and non-deterministic instructions]
- **Ways to define "done", from soft to hard:**
  - in the prompt;
  - `/goal <condition>`, which a separate model checks after every turn;
  - a `Stop` hook that exits 2 to send Claude back to work (capped at 8 consecutive blocks);
  - review by a fresh-context reviewer (`/code-review`).

  In every case, ask for evidence (the command and its output). [BP § Give Claude a check to run; § Enforce the check with a Stop hook]
- **Review against the spec** with a subagent prompt that tells it to "skip style". A reviewer asked to find problems always finds something. [BP § Review against your spec]
- **Five pre-flight questions for unattended runs:**
  1. Does it know what done looks like?
  2. Can it check its own work?
  3. What is it allowed to touch?
  4. What stops it (turn or budget caps)?
  5. Where does the result go, and who signs off?

  [BP § Let Claude run without you]

## 3. Context engineering

**Principles** [CE]
- Context is a finite "attention budget". Recall degrades as context grows ("context rot"). Aim for the smallest set of high-signal tokens. [CE § Context Rot and the Attention Budget]
- Write system prompts at the "right altitude": neither brittle if-else rules nor vague guidance. Organize them in sections. Start minimal and add instructions in response to observed failures. [CE § System Prompt Altitude]
- Prefer a few canonical examples over long lists of edge-case rules. Keep tools minimal and non-overlapping. [CE § Examples; § Tools]
- **Just-in-time retrieval:** keep lightweight references (paths, links) and load content on demand. Folder structure and naming act as metadata. Progressive disclosure. [CE § Just-in-Time Retrieval]
- **Long-horizon work:** compaction; structured note-taking (persistent notes such as a NOTES.md or to-do list outside the context window); subagents that return condensed summaries. [CE § Long-Horizon Techniques]

**Artifact chain as context** [PB]

| Artifact | Contents per PB | Source |
|---|---|---|
| `intent.md` | Header with author and status, then Problem, Proposed outcome, Affected users and systems, Constraints, Open questions (an example template, not a fixed schema) | [PB § Stage 1 Plan] |
| `spec.md` | No template given. Must be ready to hand to engineering, flag areas of concern, and carry forward open questions | [PB § Stage 2 Design] |
| `plan.md` | Link to the source intent, then Files that change, Order of work, Risks, Proof (tests) | [PB § Claude Code plan mode as the default starting point] |
| `REVIEW.md` | Owned by the tech lead. Defines review passes (bugs, security, compliance against `spec.md`/`plan.md`), severity definitions, and nit caps | [PB § AI in the PR review loop] |
| `bands.yaml` | Version-controlled detection tiers | [PB § Maintenance and closing the loop] |
| Lessons file | Version-controlled post-mortems written by Claude | [PB § Claude on call with Claude Tag] |

- **Source of truth.** Name one source of truth per artifact: the repo, a legacy tool written back to via MCP, or, as a minimum bar, cross-linked IDs and SHAs. The repo-as-source option is called one of the cleanest for engineering-led orgs. [PB § Sidebar: Legacy systems and the source of truth]

**CLAUDE.md / AGENTS.md**
- **PB's view.** Short (under a page) and version-controlled. Contains commands, conventions, architecture, and known mistakes. Generate it with `/init`, then trim. Add a correction when Claude makes the same mistake twice. [PB § The CLAUDE.md]
- **What to write.** Only write what Claude can't find by reading the repo, or would waste time rediscovering. Test each line by asking whether Claude could find it in the code and whether it would actually look. [BP § Tell Claude what it can't see]
- **Tension with PB:** BP lists "Describe your architecture and file layout in CLAUDE.md" as outdated advice, because Claude reads the repo itself. [BP § What you can stop doing]
- **Size.** Target under 200 lines per file. Imports don't reduce context cost. Move path-specific rules to `.claude/rules/*.md` with a `paths:` filter. Put personal preferences in a gitignored `CLAUDE.local.md`. Run `/doctor prompt-audit` to find stale or contradictory instructions. [MEM § Write effective instructions; § Organize rules with .claude/rules/; BP § Keep CLAUDE.md short]
- **When to add.** Add a line when Claude repeats a mistake, when review catches something Claude should have known, when you retype the same correction, or when a new teammate would need the context. [MEM § When to add to CLAUDE.md]
- **AGENTS.md.** Claude Code reads `AGENTS.md` when no `CLAUDE.md` exists. Otherwise, put `@AGENTS.md` in `CLAUDE.md` to share one file across tools. [MEM § AGENTS.md; § Share one file with other coding tools]
- **Emphasis doesn't fix ignored lines.** If a line keeps being ignored, don't add IMPORTANT. Either the file is too long or the rule belongs in a hook. [BP § Keep CLAUDE.md short; § Deterministic and non-deterministic instructions]

**Specs before builds.** Have Claude interview you until it could write the spec, then write `SPEC.md`. Start a fresh session to build from it, so the build begins with clean context and a written definition of done. [BP § Brainstorm with Claude first]

## 4. Human-in-the-loop and autonomy

**Named human checkpoints** [PB, per stage]
1. Product owner accepts `intent.md`.
2. Product owner signs off `spec.md` (plus a tech lead for higher-risk work). A human decides whether to start planning.
3. Engineer accepts `plan.md` (tech lead or architect for higher-risk work).
4. Code owner approves the PR via branch protection.
5. Release manager authorizes production.
6. Service owner or on-call triages maintenance findings and approves runbooks in advance.
7. Policy owners sign off changes to skills; the config owner approves eval-gated config changes.

**Autonomy levels**
- **Edit autonomy:** plan mode (read-only) → normal → auto mode (no per-edit prompts) once guardrails mature. [PB § Claude Code plan mode…; § Claude Code on auto mode]
- **Environment tiers:**
  - dev: agent deploys freely;
  - staging: in between;
  - prod: agent prepares, release manager authorizes.

  Rollback should be rehearsed in staging as a single command. [PB § CI/CD integration and deployment]
- **CI adoption phases:**
  1. Read-only judgment steps (triage, summaries, changelog).
  2. Write steps as PRs behind branch protection.
  3. Sandboxed execution with short-lived scoped tokens and no default prod credentials.

  [PB § CI/CD integration and deployment]
- **Maintain severity tiers (`bands.yaml`):** 1σ logs only; 2σ diagnoses read-only; 3σ proposes a PR or runs a pre-approved runbook. Detection is deterministic (rolling mean, Western Electric rules), with no model involved. [PB § Maintenance and closing the loop]
- **Parallelism:** start with 2 to 3 worktree sessions and add more only while review keeps up. [PB § Parallel sessions and subagents]
- **Unattended runs:** a person approves the result at the end. Protect `main` with a branch rule that scheduled tasks can't bypass. Watch the first few runs. [BP § Let Claude run without you; § Start runs on a schedule or an event]

## 5. Recommended artifacts and tooling

| Mechanism | Role in PB | Key facts | Source |
|---|---|---|---|
| Plan mode | Default start of Build; read-only until the plan is accepted | — | [PB § Claude Code plan mode…] |
| `CLAUDE.md` | Agent onboarding: commands, conventions, recurring mistakes | Loaded in every session | [PB § The CLAUDE.md; MEM] |
| Skills | Institutional knowledge that must be applied consistently (policies, templates). **Advisory**: pair with a hook or PR check when the policy must always hold. Test that the skill triggers. | `.claude/skills/<name>/SKILL.md`. Only the description loads until the skill is invoked; keep it under 500 lines. `disable-model-invocation: true` for side-effecting workflows. `context: fork` runs it in a subagent. Supporting files load on demand. | [PB § Skills as institutional knowledge; SK; BP § Put team procedures in skills] |
| Hooks | Build-time guardrails (protected paths, formatter/linter after edits, keep credentials out of diffs; keep them fast and file-scoped) and approval gates (allow/ask/block). Heavy checks belong at commit or PR. | Configured in `.claude/settings.json`. Events include PreToolUse, PostToolUse, Stop, SessionStart. Exit 2 blocks. Prompt-based and agent-based hooks exist for checks that need judgment. | [PB § Hooks as build-time guardrails; § Hooks as approval gates; HK] |
| Subagents | Defined in `.claude/agents/` with tool limits; examples: simplifier, verifier, researcher | Own context window; frontmatter covers `tools`, `model`, `permissionMode`, `isolation: worktree`, `skills`. A fresh reviewer helps because it hasn't seen the author's reasoning; delegating the same task doesn't improve the answer. | [PB § Parallel sessions and subagents; SA; BP § What you can stop doing] |
| Worktrees | Parallel sessions (`claude --worktree <name>`) | `.worktreeinclude` copies gitignored files into each worktree | [PB § Parallel sessions…; BP § Run sessions in parallel] |
| Headless `claude -p` | Evals in CI; Maintain triggers | Use `--allowedTools`, `--permission-mode dontAsk`, `--max-turns`, and `--output-format json` | [PB § Continuous evals in CI; BP § Run Claude from a script] |
| claude-code-action | AI in your own CI: `@claude` mentions, or automation mode with a `prompt` (can be `/skill-name`); runs on a schedule | On public repos, GitHub withholds secrets from fork-PR runs. Scheduled workflows are disabled after 60 days without activity. Never commit keys; grant minimal permissions. | [PB § AI in the PR review loop; GHA] |
| Managed Code Review + `REVIEW.md` | Managed PR review | Team/Enterprise plans only. Its check run never fails, and it neither approves nor blocks on its own. `/code-review` locally works on any plan. | [CR] |
| Evals | 20 to 50 real tasks (prompt + acceptance checks). Run nightly and on any PR touching `CLAUDE.md` or `.claude/**` (example `agent-evals.yml` loops `claude -p` over `evals/*.json`, then `./evals/check.sh`). Every incident adds a regression eval. | — | [PB § Continuous evals in CI] |
| Verification-loop skills | Encode the manual checks you keep repeating as skills: standalone, embedded in a producing skill, chained, or run on every PR. Hold off on PR-wide gates while the chain is still changing. | — | [VL] |
| `/schedule`, `/loop` | Recurring or cloud runs | — | [BP § Start runs on a schedule or an event] |
| Enterprise-only items | Not applicable to us: managed settings, Claude Security scans (Enterprise), Claude Tag (Slack beta), Cowork / Claude Design | — | [PB § Hooks as approval gates; § Recurring codebase scans; § Claude on call with Claude Tag] |

## 6. Metrics PB recommends

PB gives a leading and a lagging metric for most plays. It gives no numeric targets except the following:
- the eval suite size (20 to 50 tasks);
- policy-citing review findings should approach zero;
- start with 2 to 3 parallel sessions.

| Stage / play | Leading | Lagging |
|---|---|---|
| Plan | Time from first conversation to committed `intent.md` | Intent acceptance ("survival") rate; edits to `intent.md` after the spec exists |
| Design | `intent.md` commit → `spec.md` commit time | Count of `spec.md` commits after the first `plan.md` (spec churn) |
| Plan mode | First-pass merge share; plan-to-merge time | Rework cycles; diff-to-plan match |
| CLAUDE.md | Repeated mistakes | New member's time to first merged PR |
| Skills | Time from policy approval to skill merge | PR findings that cite a policy (→ 0) |
| Parallel sessions | Concurrent sessions per engineer with review quality held | Merged changes per engineer per week, alongside rework rate |
| Feedback loop | First-pass CI success of agent changes | Review time; change failure rate |
| Evals | Eval pass rate over time; incident → eval time | Regressions caught in CI vs. in production |
| PR review | Time to first review; share of comments resolved without human edits | Defects caught pre-merge vs. escaped |
| Approval gates | Wait time per gate | Gate violations reaching production |
| CI/CD | Pipeline failures triaged without paging | DORA metrics |
| Maintain | Breach → `intent.md` time | Findings that become merged fixes; repeat incidents |
| Scans | Repos on schedule; finding → PR latency | Scan finds vs. production/external finds; findings-per-scan trend |

Sources: each play's "Measurement" subsection [PB § Stage 1 Plan through § Recurring codebase scans].

## Gaps and vague areas in the sources

- **No formal criteria.** PB gives no entry/exit checklists, only prerequisites and sign-offs. It gives no eval pass-rate threshold, no confidence-gate threshold, and no `spec.md` template. The hooks that enforce `plan.md` sync and test protection are suggested but not specified.
- **Built for organizations.** PB is aimed at enterprises with distinct roles (product owner, tech lead, policy owner, release manager). It says nothing directly about solo developers.
- **Visualization.** PB includes a prerequisite dependency graph, but gives no guidance on visualizing or tracking progress through the lifecycle.
- **CLAUDE.md content.** PB says to include architecture; BP says not to describe architecture or layout Claude can read. Resolve this in the design session.
- **Not read.** The playbook PDF and the linked Anthropic secure-SDLC article. Neither was needed for the claims above.

---

## 7. Implications for HearthLedger (INTERPRETATION, not sourced)

This section is my interpretation. It assumes a solo developer working with agents, a public GitHub repo, and a need for tracked criteria at every step and an end-to-end visualization.

1. **One person holds every role.** The PB checkpoints collapse onto you. To keep the separation meaningful, make the *reviewer* differ from the *author*: a fresh-context subagent, `/code-review`, or a second session [BP] checks each artifact before you approve it. Keep human approval at the PB points that matter most: intent accept, spec sign-off, plan accept, PR merge, and prod release.
2. **The repo is the source of truth, and the artifact chain is the tracker.** A possible layout:
   - `docs/work/<slug>/intent.md`, `spec.md`, `plan.md` (or one `intent/` folder);
   - a GitHub issue per intent, with a checklist of stage exit criteria;
   - PRs linked to it.

   Acceptance is the merge of each artifact's PR, as PB records it. This gives tracked criteria without new tooling.
3. **Encode exit criteria deterministically where they must hold:**
   - required status checks (build, ktlint/detekt, tests, RLS policy tests, secret scanning) and branch protection on `main`;
   - a `Stop` hook running the fast checks;
   - a PreToolUse hook protecting `supabase/migrations/`, secrets, and committed fixtures (synthetic only).

   Use skills for the advisory parts: an intent template, a spec template that applies the domain language in CONTEXT.md, and ADR authoring.
4. **Map existing docs to PB artifacts.**
   - `CONTEXT.md` and `docs/adr/` are the "policy and institutional knowledge" layer that Design and plan mode read.
   - Keep `CLAUDE.md` (or `AGENTS.md` plus an `@AGENTS.md` import) under 200 lines, and have it point to these docs rather than restating them [MEM, BP].
5. **Public repo caveats.**
   - claude-code-action secrets don't reach fork PRs [GHA], so AI review only runs on same-repo branches.
   - Managed Code Review requires Team/Enterprise [CR]; local `/code-review` or a review workflow in Actions are the fallback.
   - Never commit Plaid or Supabase keys; give workflows minimal permissions.
6. **Start small and mature in stages.** Begin with manual prompting through intent → spec → plan → PR. Add an evals folder once `CLAUDE.md` and skills start to change often. Automate intent-merge → spec PR only after the templates are stable, following PB's maturity path.
7. **Visualization.** The Mermaid diagram above is a candidate for `docs/architecture/0-*.md`. For per-item progress, a GitHub Project board whose columns are the six stages (with items moved on artifact merge) mirrors PB's loop. A Mermaid diagram generated from the artifact folder state is another option.
8. **Metrics worth tracking solo (cheap from git and GitHub):**
   - intent → spec → plan → merge lead times;
   - first-pass CI success of agent PRs;
   - rework cycles (`plan.md` and `spec.md` commits after build starts);
   - repeated-mistake additions to `CLAUDE.md`;
   - escaped defects.

   DORA is optional until there is a real deploy cadence.
