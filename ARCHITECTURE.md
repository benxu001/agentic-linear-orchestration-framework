# Architecture

How the framework is structured. Read this once after the README.

## Three knowledge layers

Knowledge in the framework is partitioned by *durability* and *write
discipline*. Each layer lives in a different place with a different
update rule.

### Canon - immutable rules

**Files:** `AGENTS.md`, `CLAUDE.md`, `RETRIEVAL.md`, the agent specs under
`.claude/agents/`, `.claude/orchestration/policy.md`, `.claude/orchestration/README.md`.

**Content:** workflow, PR standard, hard rules, role definitions, the
auto-merge gate.

**Update rule:** changes require explicit human review. The agent specs say
"never modify project canon" as a hard rule. Canon files are what new agents
and new sessions reliably load - they need to be stable.

### Memory - drift-prone facts

**Files:** `memory/*.md`, each one slug-named, indexed by `memory/MEMORY.md`.

**Content:** per-topic facts and gotchas that were true when written but
might decay (a library's quirk, a project setting, a non-obvious convention,
a workaround for a specific bug). Each file has YAML frontmatter (`name`,
`description`, `type`) and a brief body.

**Update rule:** agents can write memory when they learn something durable
about how the codebase or its dependencies behave. Memory files include a
`Why:` line and a `How to apply:` line so future readers can judge edge cases.
A memory that contradicts current observation should be updated, not
trusted as ground truth.

### Decisions - in-flight coordination

**File:** `.claude/orchestration/decisions.md`, append-only.

**Content:** one-line cross-subagent coordination notes. E.g., "implementer A
renamed `getToken()` to `getAccessToken()`; consumer B should match." Each
entry is dated and references the issue IDs it touches.

**Update rule:** the orchestrator writes entries when spawning parallel work
that needs shared context. Subagents read entries before starting if their
brief references decisions.md. Entries are pruned when the work they
coordinated lands.

## Three roles

The framework defines three working surfaces. Each has a different scope and
a different commit discipline.

### Orchestrator

The top-level session the operator is driving. The orchestrator:

- Picks issues from the tracker backlog.
- Spawns implementers and reviewers per the recipe in `policy.md` section 4.
- Tracks verdicts as they return.
- Applies the auto-merge gate (`policy.md` section 3) to decide whether to
  merge a clean PR without operator confirmation.
- Updates the model-escalation log after each subagent run.
- Coordinates merge order when parallel work shares infrastructure.

The orchestrator is the only surface that may write to `decisions.md`,
merge PRs, modify canon (with operator approval), or escalate model defaults.

### Implementer

A spawned subagent (worktree-isolated) that takes one issue and ships a PR.
The full role spec is in `framework/.claude/agents/linear-issue-implementer.md`.
Workflow summary:

1. Pre-flight (verify worktree cwd; load env).
2. Read the issue.
3. Load relevant context per RETRIEVAL.md.
4. Inspect current state.
5. Create a branch off fresh origin/main.
6. Flip Linear to In Progress.
7. Implement only the stated acceptance criteria.
8. Verify with the narrowest useful check.
9. Commit (stage by file).
10. Push and open PR.
11. Flip Linear to In Review.
12. Return a structured verdict.

Implementers run for 5-15 minutes. They never close their own issue, never
spawn further subagents, and never modify canon.

### Reviewer

A spawned subagent (no worktree, read-only) that takes one PR and returns a
three-bucket verdict. The full role spec is in
`framework/.claude/agents/pr-reviewer.md`. Workflow summary:

1. Get the PR via `gh pr view`.
2. Get the diff.
3. Find the linked issue.
4. Load relevant context.
5. Check each acceptance criterion against the diff.
6. Apply the PR Review Standard (security, abstractions, missing states,
   broken data flow, project conventions).
7. Return the structured verdict.

Reviewers run for 1-3 minutes. They never push commits, edit files, or run
mutating commands. The verdict format has three buckets: must fix before
merge, should fix soon (non-blocking), safe to merge.

## The auto-merge gate

The single highest-leverage piece of the framework. `policy.md` section 3
defines a binary classifier: given a returned reviewer verdict, the
orchestrator either auto-merges or asks the operator.

Auto-merge conditions (all required):

1. Issue's epic label is in the "auto-eligible" list.
2. Implementer verdict was `ready-for-review`.
3. Reviewer verdict was `ready-to-merge` with 0 must-fix items.
4. Main checkout `git status` is clean (catches reviewer-leak class of bug).

Operator-required (always):

- Page routes (UX taste calls).
- Polish work (responsive, loading, empty states).
- Canon changes.
- Live DB migration application.
- Anything the implementer or reviewer flagged as `needs-followup` /
  `aborted` / `needs-revision` / `blocked` outside the in-session fix path.

The tier model in `policy.md` section 5 maps issue shapes to one of these
two outcomes:

- **High tier**: single-file lib/route, clear specs, auto-merge OK.
- **Medium tier**: multi-route API surfaces, multi-component refactors,
  auto-merge if reviewer is clean.
- **Low tier**: page routes - operator review required.
- **Polish**: operator only.
- **Blocked**: waiting on external dependency, never auto-spawn.

## The flow

```
[operator] -> orchestrator picks issue -> spawn implementer (worktree)
                                              |
                                              v
                                       implementer pushes PR
                                              |
                                              v
                                       implementer returns verdict
                                              |
                                              v
                                       spawn reviewer (no worktree)
                                              |
                                              v
                                       reviewer returns verdict
                                              |
                                  +-----------+-----------+
                                  v                       v
                          auto-merge gate              operator review
                            satisfied?                 required by tier
                                  |                       |
                                  v                       v
                              squash-merge          ping operator
                                  |
                                  v
                       update model-escalation log
```

## Where things live

| Concern | File |
|---|---|
| Workflow + PR standard + hard rules | `framework/AGENTS.md` |
| Load policy (which files into context when) | `framework/RETRIEVAL.md` |
| Orchestrator policy + spawn recipe + auto-merge gate | `framework/.claude/orchestration/policy.md` |
| Implementer role | `framework/.claude/agents/linear-issue-implementer.md` |
| Reviewer role | `framework/.claude/agents/pr-reviewer.md` |
| Cross-subagent coordination | `framework/.claude/orchestration/decisions.md` |
| Subagent cleanup hook | `framework/.claude/settings.json` |
| Memory index | `framework/memory/MEMORY.md` |
| Worked examples + redacted incidents | `case-studies/` |

## Diagrams

Three Mermaid diagrams in `diagrams/` (render inline on GitHub):

- [`diagrams/architecture.md`](diagrams/architecture.md) - the three
  knowledge layers (canon / memory / decisions) and how they load.
- [`diagrams/workflow.md`](diagrams/workflow.md) - the
  orchestrator -> implementer -> reviewer -> merge sequence with the
  classifier-block + in-session-fix branches.
- [`diagrams/auto-merge-gate.md`](diagrams/auto-merge-gate.md) - the
  decision flow that section 3 of `policy.md` encodes.
