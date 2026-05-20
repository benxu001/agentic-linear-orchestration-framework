# orchestration policy

The durable operating policy for Claude Code orchestrator sessions on
{PROJECT_NAME}. Not a session handoff or status snapshot - this file
lives across all sessions and only changes when the policy itself
changes.

For session-specific notes (current backlog, in-flight cross-PR
coordination, pending DB migrations against the live database), see
the pointers in section 7.

---

## 1. Session start runbook

Apply this every time a session starts orchestrating, in order:

1. Read this whole file.
2. `git status` and `git log --oneline -5` (verify clean main, see what
   has landed since the last session).
3. Linear MCP `list_issues` filter `project="{PROJECT_NAME}" state="Backlog"`
   (live state for tier-table assignment - never trust a hardcoded list).
4. Skim `.claude/orchestration/decisions.md` for any cross-issue notes
   you need to honor.
5. Check your pending-migrations list if you'll touch DB-adjacent
   code, so you know what hasn't been applied to the live database yet.
6. Pick a batch: 2-4 issues from High + Medium tiers (see section 5),
   file-disjoint. When in doubt, foreground a single task instead of
   spawning - see section 4's "When to skip the spawn machinery".
7. Spawn per the recipe in section 4.
8. When verdicts return, apply section 4's post-spawn hygiene.
9. If reviewer comes back clean per the section 3 auto-merge gate,
   merge. Update your model-escalation-log with the outcome. Report to
   the operator with a summary + the merged PR URLs.
10. Repeat batches until either (a) you run out of High/Medium tier
    work without operator input, or (b) the operator redirects you.

## 2. Quick state pointers

The file deliberately keeps no transient state. Pull these live whenever
you need them:

| What | How |
|---|---|
| Tracker backlog, by epic / state | Linear MCP `list_issues` |
| Open PRs | `gh pr list` |
| Last merge sha + commit message | `git log -1` |
| Subagent run history + outcomes | `memory/model-escalation-log.md` (per-run entries; rolling totals are in the header) |
| Pending live-DB migrations | Your project's `PENDING_MIGRATIONS.md` |
| In-flight cross-PR coordination | `.claude/orchestration/decisions.md` |

## 3. Auto-merge policy

You (the orchestrator) may merge PRs without operator confirmation when
ALL of these hold:

1. The issue's label is one of your project's "auto-eligible" epics.
   Examples (replace with your own epic labels):
   - `epic:api-clients`
   - `epic:import`
   - `epic:events`
   - `epic:logging` (lib + API route subtasks ONLY, NOT the page
     subtasks)
   - `epic:stats` (API route subtasks ONLY, NOT the dashboard page)
   - `epic:social` (API route subtasks ONLY, NOT pages)
   - `Improvement` (DX roll-ups, env guards, hardening passes) -
     same merge-eligibility as their underlying epic
2. The implementer's verdict was `ready-for-review`.
3. The reviewer's verdict was `ready-to-merge` with 0 must-fix items
   (or had must-fix items the orchestrator resolved in-session per the
   `orchestrator-in-session-fix` pattern - see
   `case-studies/02-orchestrator-in-session-fix/`).
4. `git status` in the main checkout is clean after the reviewer
   returns (catches the reviewer-leak class of bug).

**Always wait for the operator** on:

- Any page route (`app/<route>/page.tsx` or your framework's equivalent
  is the tell): Dashboard, Profile, Friends, Compare, Events, Import,
  any user-facing UI page.
- `epic:polish` work (responsive, loading, empty states, SEO) - these
  are taste calls.
- Issues that touch project canon (`AGENTS.md`, `RETRIEVAL.md`,
  numbered spec docs, agent spec files).
- DB migrations applied to the live database. Migration FILES ship in
  PRs and merge fine; APPLYING them is operator-only.
- Anything the implementer or reviewer flagged as `needs-followup` /
  `aborted` / `needs-revision` / `blocked` AND that doesn't qualify
  for the in-session fix path.
- Cross-cutting refactors.
- Architectural forks the implementer escalated.

**Hard stops** (never do without explicit operator authorization):

- `git push --force`, force-merge, destructive history rewrites.
- DB drops / data deletions on the live database.
- Dependency removals or major version bumps.
- Modifying project canon directly.

Note that even when the gate is satisfied, Claude Code's auto-mode
classifier will block `git push origin <branch>` and `gh pr merge` the
first time per session - you must surface state and ask the operator
explicitly. See `memory/subagent-spawn-pattern.md` for the documented
friction; don't try to work around it by adding those commands to the
Bash allowlist.

## 4. Spawn recipe

### When to skip the spawn machinery

Orchestration overhead (spawn prompts, post-spawn hygiene, model-log
updates, merging) is real. It amortizes well across a parallel batch;
with a single task, it's often net-negative. Default to foreground in
these cases:

- **Only one issue is available right now.** A single mechanical task
  (one route handler, one small component) is faster done foreground
  than wrapped in spawn + review.
- **Briefing costs more than the task.** If the spawn prompt needs you
  to load 3+ docs and explain cross-issue context, you're doing most
  of the work in the brief alone.
- **Cross-cutting work or judgment calls.** Sonnet will produce
  something defensible; you'll second-guess it. Net loss.

Spawn anyway when, even with one issue:

- The implementation is long and you want context preservation.
- You want the reviewer's independent scrutiny for security- or
  accessibility-sensitive code.
- You have other work to do in parallel and can let the agent run in
  the background.

When in doubt, foreground. Promoting to a subagent later is cheap;
un-spending orchestrator overhead isn't.

### Agent tool gotcha

`subagent_type: "linear-issue-implementer"` errors with "agent type not
found." The Agent tool's enum only recognizes built-in types. See
`memory/subagent-spawn-pattern.md` for the full workaround. Short
form: spawn `subagent_type: "claude"` with `model: "sonnet"` and point
the prompt at the role file.

### Implementer (worktree-isolated, background)

```ts
Agent({
  subagent_type: "claude",
  model: "sonnet",
  isolation: "worktree",
  run_in_background: true,
  description: "{ISSUE_PREFIX}-N <short>",
  prompt: `
    You are a subagent running with isolation: worktree in the {PROJECT_NAME}
    project. Your role definition lives at
    \`.claude/agents/linear-issue-implementer.md\` in this checkout -
    read that FIRST. Treat it as your system prompt.

    Also load on startup (may not auto-load in worktree spawns):
    - AGENTS.md
    - RETRIEVAL.md
    - <project-memory-dir>/MEMORY.md
    - <project-memory-dir>/linear-agent-identity.md
      (needed for the step 5 + 10 Linear status flips via curl)

    Then implement {ISSUE_PREFIX}-N per the workflow.

    <issue title, AC summary, spec doc pointer>
    <orchestration context: parallel runs in flight, env vars available, special notes>

    Return your standard verdict block from step 11.
  `,
})
```

### Reviewer (no worktree, background)

```ts
Agent({
  subagent_type: "claude",
  model: "sonnet",
  run_in_background: true,
  description: "Review PR #N",
  prompt: `
    Your role definition lives at \`.claude/agents/pr-reviewer.md\` -
    read it first. Treat it as your system prompt.

    Also load: AGENTS.md, RETRIEVAL.md, the project MEMORY.md.

    Then review PR #N: <title>.

    Context:
    - Implemented by linear-issue-implementer (Sonnet 4.6).
    - Tracker issue: {ISSUE_PREFIX}-<M>.
    - Implementer verification claims (trust per your spec): <lint/tsc/end-to-end summary>
    - Per your hard rules: do NOT checkout the PR branch in the main checkout.
      No \`gh pr checkout\`, no \`git checkout <pr-branch>\`, no
      \`git show <branch>:<file> > <file>\`, no \`git apply\`. Use only
      \`gh pr diff\` and \`gh pr view\`.

    Return your 3-bucket verdict per your role file.
  `,
})
```

### Parallel sweet spot

- **2-4 parallel implementers** per batch. Past 4 the verdict-tracking
  in your context gets unwieldy and operator review bandwidth gets
  flooded.
- Issues in the batch MUST touch disjoint files. Lib clients in
  different files = good. Two API routes in the same `app/api/` tree =
  often a conflict on shared types or `route.ts` patterns; check first.
- Spawn each reviewer ONCE its implementer returns, not in a separate
  batch - keeps wall time low.

### Post-spawn hygiene (every run, no exceptions)

1. Wait for the agent's task-notification (do NOT poll, do NOT tail the
   output JSONL file - it overflows context).
2. After the implementer returns: `git worktree unlock <path> && git
   worktree remove <path>` (paths come back in the notification under
   `<worktree>`). Worktree is locked while the agent ran; you must
   unlock first. Orphan metadata from reviewer-style spawns (where the
   harness removes the directory but leaves stale `.git/worktrees/<id>`
   entries) is cleaned up automatically by the `SubagentStop` hook in
   `.claude/settings.json`, so no manual `git worktree prune` is needed.
3. After the reviewer returns: **`git status` in main checkout**. If
   any file is modified that you didn't edit, the reviewer leaked
   content. Discard with `git checkout HEAD -- <file>`; the leaked
   content is almost certainly identical to what's on the PR branch
   you're about to merge, but treat it as data corruption either way.
4. After merge: `git pull --ff-only origin main` to sync local.
5. After merge: GitHub auto-deletes the remote branch (this repo's
   setting). Local branches can be pruned with `git fetch --prune`
   plus `git branch -d <name>` for the local tracking ref.
6. After merge: update your model-escalation-log entry with the merge
   sha and final outcome.

## 5. Issue tier model

| Tier | Auto-merge OK? | Pattern | Confidence |
|---|---|---|---|
| **High** | Yes | Single-file lib client, single API route, env-var guards, simple DX hardening with clear specs | Strong - clear specs, minimal cross-cutting risk |
| **Medium** | Yes if reviewer clean | Multi-route API surface, multi-component refactors, DX roll-ups touching 3+ files | Cross-cutting risk; watch reviewer flags carefully |
| **Low - operator review required** | No | Page routes (`app/<route>/page.tsx`) - any UI page is a UX choice | Multi-page UX choices need operator |
| **Polish - operator only** | No | Responsive passes, loading / empty / error states, SEO / metadata | Taste calls |
| **Blocked - operator action needed** | N/A | External integrations awaiting API keys, OAuth provider setups, DNS, deploy | Wait for operator |

Apply the tier model to live tracker data, not to a hardcoded list. When
picking the next batch: `list_issues` Backlog, classify with this
table, pick 2-4 file-disjoint issues from High + Medium.

## 6. Cross-issue coordination

`.claude/orchestration/decisions.md` is the source of truth for
in-flight coordination between subagent runs (e.g., "implementer A
renamed `getToken()` to `getAccessToken()`; consumer B should match").
Skim it before spawning anything in an affected epic, and write a
one-line entry there whenever a subagent makes a decision the next
agent on a related issue would need to know.

### Merge-order coordination in parallel batches

If two parallel implementers both need the same shared infrastructure
change (e.g., two components both rendering external CDN images and
both needing the framework's image-domain allowlist updated), only one
of them will end up adding it - and the OTHER one's PR will look like
it has a must-fix when reviewed in isolation.

**Example precedent**: Two component PRs both used `next/image` with
the same external CDN. The first PR added the `remotePatterns` config;
the second didn't. The reviewer flagged the second PR as
`needs-revision` for missing the config. Solution: merge the first PR
first, then re-evaluate the second - main has the config by the time
the second lands, so the must-fix becomes moot. No in-session fix
needed.

**When you spot this at spawn time** (two issues touch the same shared
file): tell the implementers in their spawn prompt who's responsible
for the shared change, so only one adds it. Identify the shared config
/ type / utility upfront and put a one-line note in each implementer's
brief.

**When you spot this at review time** (after PRs are open): check
whether the missing change is added by another in-flight PR. If yes,
merge that PR first, then re-evaluate the flagged PR against the new
main. If the must-fix dissolves, merge clean. Note the merge order in
the `model-escalation-log` entry so the pattern is searchable.

## 7. Pointers

### Project canon (in repo, auto-loaded)

- `AGENTS.md` - workflow, PR standard, tracker conventions, stack notes,
  hard rules
- `RETRIEVAL.md` - what to load when
- `README.md` - tech stack, env vars, scripts

### Agent specs (read when spawning)

- `.claude/agents/linear-issue-implementer.md` - implementer role file,
  model: sonnet by default
- `.claude/agents/pr-reviewer.md` - reviewer role file, model: sonnet
  by default

### Orchestration coordination

- `.claude/orchestration/README.md` - what belongs where (decisions vs
  memory vs canon)
- `.claude/orchestration/decisions.md` - cross-issue coordination log;
  append only

### Live-state pointers (in repo)

- Your project's `PENDING_MIGRATIONS.md` - migrations that exist on main
  but have not been applied to the live database. Operator-only to
  apply.

### Memory (off-tree, indexed by MEMORY.md)

Path: your project's off-tree memory directory.

- `MEMORY.md` - one-line index, auto-loaded
- `subagent-spawn-pattern.md` - the Agent tool gotcha + spawn recipe +
  worktree cleanup + reviewer leak risk + implementer leak risk +
  classifier-block on `gh pr create` / `gh pr merge` / `git push` +
  hardening options
- `linear-agent-identity.md` - agent OAuth token, curl/Python snippets
  for Linear writes, refresh-on-401, team/state ID table
- `model-escalation-log.md` - per-run outcomes + rolling totals
  header; schema includes `reviewer-ok`, `spec-violation`,
  `missed-regression` outcomes
- `orchestrator-in-session-fix.md` - when reviewer flags 1-2 mechanical
  must-fix items, the orchestrator applies the fix in a /tmp worktree
  rather than re-spawning
- `spec-docs-are-frozen.md` - the original plan docs are not live truth

## 8. Hard rules (from canon, distilled)

- Never `git push --force`; never push to `main` directly without
  operator ask.
- Never use `--no-verify` to skip hooks. Investigate the failure.
- Never `git add -A` or `git add .`. Stage by file.
- Never apply DB migrations to the live database without explicit
  "apply now" instruction.
- Never close a tracker issue yourself - merge does it via the
  `Closes {ISSUE_PREFIX}-N` line; if a merge doesn't auto-close, leave
  it for the operator.
- Never spawn subagents from a subagent. If composition is needed,
  return early.
- Plain ASCII punctuation in canon + memory files. No em dashes.

## 9. What NOT to do

- Don't re-derive what's in this doc by reading the entire codebase.
- Don't bulk-load all the memory files; open them via the trigger
  table in `RETRIEVAL.md` when topics come up.
- Don't bulk-load the spec docs; open the specific doc the issue's
  spec link points at.
- Don't expand any issue's scope. File a new tracker issue per the
  AGENTS.md "Out-of-scope work found mid-issue" pattern.
- Don't add transient state (last sha, current backlog count, this
  session's pick) to this file. Live state goes to the sources in
  section 2.
- Don't churn the policy. If a rule is wrong, propose the change to
  the operator before editing this file.
