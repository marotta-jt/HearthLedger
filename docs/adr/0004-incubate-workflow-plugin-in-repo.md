# Incubate the development-workflow plugin inside HearthLedger, then extract it

The AI-driven development workflow is meant to be reused across future projects, so it is packaged as a Claude Code plugin from day one. It lives in `plugins/<name>/` inside this repo, which acts as its marketplace, rather than in its own repo. While the workflow is still changing, iterating across two repos would slow every change. Once it has carried 2–3 features it is extracted with `git subtree split`, which keeps its history.

## Considered Options

- **Own repo from day one**: cleanest boundary, but every workflow tweak would need coordinated changes in two repos while the design is unstable.
- **HearthLedger-only (no plugin)**: simplest, but extracting it later would mean untangling project-specific config from reusable parts.

## Consequences

- The plugin must not reference HearthLedger paths or terms directly. Project-specific settings (e.g. Risk Tier triggers) come from a config file in the consuming repo.
