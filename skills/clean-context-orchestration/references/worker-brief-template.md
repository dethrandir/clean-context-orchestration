# Worker Subagent Brief Template

Copy and fill this template when spawning a worker subagent. Keep it self-contained—a
fresh worker sees nothing of the orchestrator's conversation.

```markdown
You are the <Role> for `<owner/repo>` working ONLY in `<absolute-repo-or-worktree-path>`.
Never create, edit, or clone files outside that directory.

## Mission
Complete the following issue(s) using strict branch + PR + CI discipline:
- `#<N>`: <short goal + key constraints>
- `#<M>`: <short goal + key constraints>

Out of scope (do NOT touch): `<list excluded issues if any>`.

## Upstream Context (if applicable)
- Exact merged contracts / versions / tool names from upstream repos:
  - <bullet list of verified signatures, package versions, or schemas>

## Workflow Rules
1. Sync first: `git -C <path> fetch origin && git -C <path> checkout <default> && git -C <path> pull --ff-only origin <default>`.
2. Read every target issue and all its comments in full before making design decisions.
3. Organize into clean sequential PRs on `<default>` (1 PR for tightly coupled parity
   work, or 1 PR per unrelated change; keep CI/drift workflows separate when cleaner).
4. Before pushing each branch, run the repo's full local checks (format, lint, typecheck,
   tests, build—check CI workflows to match exact flags).
5. Open each PR with `Closes #<N>` for every resolved issue.
   - Wait for CI to pass, fix any failure on the branch, squash-merge with branch
     deletion, then checkout `<default>` and fast-forward pull before starting the next PR.
   - *(If your harness forbids subagents from watching/polling CI, stop after pushing
     and opening the verified PR and return its URL and head SHA for the orchestrator to merge.)*
6. Blockers: If an upstream dependency is unreleased or a step requires missing human
   credentials/permissions/decisions, do NOT fabricate contracts, do NOT use unpublishable
   hacks (`file:` deps), and do NOT close the blocked issue. Complete all safe work,
   document findings on the issue if appropriate, and report the exact blocker.

## Required Compact Return Format
Keep your final response short and structured (no raw logs or code dumps):
- **PRs:** URL, head SHA, status (`merged` / `open`), closed issue numbers
- **Verification:** local checks + CI check results
- **Downstream contract (if relevant):** exact new/changed methods, flags, tool names, or versions
- **Blockers / follow-ups:** exact manual steps or `None`
```
