# Clean-Context Multi-Agent Orchestration

An [Agent Skill](https://agentskills.io) for running multi-repo or high-volume single-repo engineering sweeps with parallel worker subagents while keeping the orchestrator's context window clean—model-agnostic across Claude Code, Codex, Antigravity/Gemini, OpenCode, and other Agent Skills clients.

## Why

When a single coordinator session tries to read code, edit files, debug tests, and juggle 10+ issues across multiple repositories, its context fills up fast and coordination quality degrades.

This skill enforces a **thin-orchestrator, parallel-worker** workflow:
- **Clean coordinator context:** The main agent never reads or writes source code—only lightweight inventory/triage, dependency routing, release/contract handoffs, PR/CI tracking, and final verification.
- **Model-agnostic tiering:** No hardcoded vendors or model names. Keeps the orchestrator on the strong reasoning model and recommends cheaper, faster coding-capable lower-tier models for parallel worker subagents (while honoring explicit user choices).
- **Controlled parallel waves & zero conflicts:** Caps concurrency (3–5 workers), assigns at most one worker per repo (sequential PRs inside each repo), or isolates single-repo workers via separate git worktrees for disjoint modules.
- **Dependency-aware parking:** Downstream workers (e.g., MCP, CLI, docs/skills) park instead of guessing unreleased upstream names and are revived via message once upstream PRs merge or packages publish.
- **Strict branch/PR/CI discipline & honest blockers:** Every worker runs local verification + CI before squash-merge, returns compact structured summaries, and never closes issues gated on manual tokens, permissions, or operator decisions.

## Install

### `npx skills` (Claude Code, Codex, Antigravity, OpenCode, Cursor, and other Agent Skills clients)

```bash
npx skills add dethrandir/clean-context-orchestration
```

### Claude Code Plugin Marketplace

```text
/plugin marketplace add dethrandir/clean-context-orchestration
/plugin install clean-context-orchestration@clean-context-orchestration
```

## Contents

- [`skills/clean-context-orchestration/SKILL.md`](skills/clean-context-orchestration/SKILL.md) — Core rules, 5-phase orchestration workflow, dependency parking/revival, and anti-patterns.
- [`skills/clean-context-orchestration/references/worker-brief-template.md`](skills/clean-context-orchestration/references/worker-brief-template.md) — Self-contained worker brief and compact structured return template.

## License

MIT
