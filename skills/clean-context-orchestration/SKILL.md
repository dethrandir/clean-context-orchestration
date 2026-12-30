---
name: clean-context-orchestration
description: >-
  Orchestrate multi-repo or high-volume single-repo development sweeps using parallel
  worker subagents while keeping the coordinator's context window clean. Use when
  tackling many issues, features, or cross-repo parity updates that require strict
  branch/PR/CI discipline, dependency-aware waves, and cost-effective lower-tier
  worker models without hardcoding any vendor or model name.
---

# Clean-Context Multi-Agent Orchestration

Run large multi-repo or multi-task engineering sweeps as a **thin coordinator**:
keep your own context strictly for planning, dependency routing, PR tracking, and
verification—never for reading or writing source code.

## Core Rules

1. **Orchestrator stays out of code:** Never read source files, edit code, or debug
   implementation details in the main session. Restrict main-session commands to
   lightweight metadata checks (issue/PR queries, `git status -sb`, `git branch`,
   workflow triggers, merges). Delegate even deep read-only investigation to a subagent.
2. **Model-agnostic tiering (never hardcode models):**
   - This workflow works on any harness or provider (Claude, Codex, Gemini/Antigravity,
     OpenCode, etc.). Never hardcode vendor or model identifiers.
   - **Recommended default:** Keep the orchestrator on the user's primary reasoning
     model, and **use a cheaper, faster, coding-capable lower-tier model** for worker
     subagents to keep parallel waves economical and responsive.
   - Honor any worker model the user explicitly requests. Escalate a single worker to
     a stronger tier only if a task is architecturally risky or a cheaper worker stalls.
3. **Prefer subagents over top-level threads:** Launch workers as subagents in the
   current session so the user's chat list stays clean, unless the user explicitly asks
   for separate top-level threads or cross-provider delegation.
4. **Honest completion:** Never guess unreleased upstream APIs/names, never bypass CI
   or use unpublishable hacks (`file:` deps), and never close an issue whose manual or
   external step (secrets, DNS, package permissions, off-site credentials, destructive
   cleanup) is still pending.

## Workflow

### Phase 1: Lightweight Inventory & Triage

1. **Locate workspaces & check cleanliness:** List target repos, remotes, current
   branch, and dirty file counts (`git status --porcelain | wc -l`). Never clone
   external repos into a notes/vault directory.
2. **Fetch open work:** Gather open issues/PRs (titles, labels, brief snippets, comment
   counts).
3. **Stale triage first:** Check recent default-branch commits/specs for old issues that
   are already shipped. Close verified-done issues first (or confirm with the user if
   ownership/intent is ambiguous).
4. **Bucket by effort (XS -> XL):** Order work from smallest to largest effort and mark:
   - Upstream -> downstream dependencies (e.g., backend/types -> SDK -> MCP/CLI -> docs/skills).
   - External/manual blockers (live credentials, registry tokens, time-gated metrics).
   - **Consolidation opportunities:** Bundle related issues in the same repo (such as
     SDK API parity + CI drift checks) into 1–2 cohesive PRs instead of repetitive single-issue PRs.

### Phase 2: Controlled Parallel Waves & Isolation

1. **Cap concurrency:** Run **3–5 workers in parallel** per wave. Lower the cap (2–3)
   when multiple workers run heavy native builds (Rust, C++, JVM, Android) simultaneously
   to avoid RAM/CPU exhaustion.
2. **Guarantee zero workspace conflicts:**
   - **Multi-repo:** Assign **at most one worker per repository**. Inside its repo, the
     worker executes multiple PRs **sequentially** (`branch -> PR -> CI -> merge -> pull default -> next branch`)
     so lockfiles, generated OpenAPI schemas, and migrations never collide.
   - **Single-repo with many tasks:** Only parallelize workers across **separate git worktrees**
     (or isolated branch workspaces) when tasks touch disjoint modules/directories.
     Otherwise group into sequential PRs handled by one worker. Never point two workers
     at the same working directory.
3. **Park and revive dependent workers:** Start independent repos immediately. If a
   downstream worker hits an unmerged upstream dependency, have it stop cleanly without
   editing files; refill the concurrency slot with another independent repo. Once the
   upstream PR merges (or package publishes), **message the parked worker** with the
   exact merged contract/version rather than spawning a duplicate worker.

### Phase 3: Worker Brief & Branch/PR/CI Discipline

Use [references/worker-brief-template.md](./references/worker-brief-template.md) to craft
each self-contained worker brief. Every worker must follow:

1. **Strict boundary:** Operate only inside the assigned repo/worktree path.
2. **Clean base:** `git fetch origin`, checkout default branch, `git pull --ff-only`
   before creating each branch.
3. **Full requirement read:** Read every assigned issue and all its comments before coding.
4. **Branch & PR hygiene:** Create a focused branch (`feat/...`, `fix/...`, `ci/...`,
   `docs/...`), make clean commits, run full local verification (format, lint, typecheck,
   tests, build), and open a PR with `Closes #<N>` for every resolved issue.
5. **CI & merge:** Wait for CI to pass, fix any failure on the branch, squash-merge
   with branch deletion, and fast-forward local default branch before starting the next PR.
   - *Harness note:* If the harness forbids subagents from watching/polling PR checks,
     the worker stops after opening a verified PR and returns the PR URL + head SHA;
     the orchestrator watches CI, merges when green, and fast-forwards local default branch.
6. **Compact structured return:** Require workers to reply with only:
   - PR URLs, head SHAs, merge status, and closed issue numbers
   - Local & CI check pass counts
   - **Exact new/changed public APIs, CLI flags, tool names, or published versions**
     needed by downstream workers
   - Exact blockers or follow-up notes (no code dumps or long logs)

### Phase 4: Cross-Repo Contract & Release Relay

When upstream work changes shared types, schemas, or packages:
1. Have the upstream worker finish its code PRs, then open a clean version-bump PR and
   run the repo's official publish workflow (when credentials exist).
2. Relay the exact published version or merged tool/API signatures to downstream workers
   so they never guess names or pin unpublishable dependencies.
3. If the harness supports PR linking/watching, link every created PR as it lands and
   unwatch all PRs before final handback.

### Phase 5: Final Verification & Concise Handoff

1. **Re-query the tracker:** Confirm the exact before -> after open issue count and
   verify every remaining open issue is either out-of-scope or a documented blocker.
2. **Verify local state:** Confirm all touched repos are on the default branch with
   `dirty=0` (and remove temporary worktrees if any were created).
3. **Deliver a compact report:**
   - Headline scorecard (issues closed, PRs merged, packages published, ops verified)
   - Per-repo table (PR links, closed issues, final default-branch SHA)
   - Actionable blockers requiring user credentials/decisions
   - Minor follow-ups and remaining out-of-scope items

## Anti-Patterns

- Reading code files "just for a quick look" from the orchestrator session.
- Launching 8–12 heavy compilation workers at once and saturating memory.
- Running two workers in the same git checkout or overlapping branches without worktrees.
- Letting downstream docs/MCP/CLI workers invent unreleased upstream names instead of
  parking until upstream merges.
- Closing issues when a manual registry token, package permission, or ops decision is
  still pending.
- Hardcoding specific model or provider names into prompts or skill instructions.
