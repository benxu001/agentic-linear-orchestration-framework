# orchestration

Coordination artifacts for the Linear-native Claude Code orchestration setup.
Files here are NOT auto-loaded into every session - the orchestrator
references them when its current task makes them relevant, and includes
"read X first" lines in subagent briefs when appropriate.

## Contents

- `policy.md` - the durable orchestration policy: session start
  runbook, auto-merge gate, spawn recipe for the implementer and
  reviewer subagents, issue tier model, hard rules, what NOT to do.
  Read top-to-bottom at the start of any orchestrator session.
- `decisions.md` - append-only log of cross-subagent / cross-issue
  decisions that should propagate between independent runs but don't
  belong in project canon or per-topic memory. Things like: "implementer
  for {ISSUE_ID_A} renamed `getToken()` to `getAccessToken()` to match the
  spec; consumer in {ISSUE_ID_B} should match the new name."

## When to use which surface

| Type of knowledge | Where it lives |
|---|---|
| Stable rule for how to act (workflow, conventions, hard rules) | `AGENTS.md` (project) or global agent instructions |
| Per-topic fact or decision that survives across sessions (e.g., "trigger uses a fallback username") | A new memory file under `memory/`, indexed from `MEMORY.md` and `RETRIEVAL.md` |
| Cross-subagent coordination for in-flight work that won't outlive the epic | `decisions.md` here |
| One-time brief for a single subagent run | The orchestrator's spawn prompt, not on disk |

## Conventions

- One markdown bullet per entry in `decisions.md`. Date-prefix the entry.
- Include the issue IDs involved so readers can find context.
- Keep entries terse - one sentence is the target. If the decision is
  load-bearing long-term, promote it to a memory file under `memory/`
  and link from `RETRIEVAL.md` instead, then prune the entry here.
- Prune entries once the affected work has landed and the decision is
  no longer relevant to in-flight work.

## Anti-patterns

- Don't use `decisions.md` as a status board. The tracker is the status board.
- Don't use it for one-off briefs. Pass those directly in the spawn
  prompt.
- Don't bulk-dump conversation context here. Subagents already get the
  canon stack; if they need more, the brief should name specific files.

## Post-run worktree cleanup (orchestrator responsibility)

When the orchestrator spawns an implementer with
`isolation: "worktree"`:

- **No-op runs auto-clean.** If the subagent makes no changes, the
  runtime removes the worktree before returning.
- **Change runs leave the worktree behind.** The agent's return result
  includes the worktree path and the branch name (the agent cannot
  remove its own worktree because its own cwd is inside it).

The orchestrator's cleanup checklist after a successful implementer run:

1. Receive the worktree path from the Agent tool result.
2. Record any non-obvious decisions in `decisions.md` if a downstream
   subagent will need them, or in a memory file for longer-term facts.
3. Decide retention:
   - Reviewer agent runs against the PR via `gh`, not against the
     worktree, so the worktree is no longer needed once the PR is open.
   - Cleanup: `git worktree remove <path>` (from the main repo).
   - If the run errored or you might re-spawn the implementer for a
     redo, keep the worktree until the redo lands.
4. Periodic safety net: `git worktree prune` removes any stale worktree
   ledger entries (no-op when clean). Cheap to run after a batch. A
   `SubagentStop` hook in `.claude/settings.json` runs this automatically.

Reviewer agents default to NO worktree - they operate via `gh pr diff`
and `gh pr view` from the main checkout, which is read-only. The
reviewer's agent file forbids it from mutating the main checkout (no
branch switching, no edits). If you have specific reason to re-run
lint or tsc against the PR branch from the reviewer (e.g., the
implementer aborted before verification), re-spawn the reviewer WITH
`isolation: "worktree"` so it can checkout safely without touching
your working tree. Default off.
