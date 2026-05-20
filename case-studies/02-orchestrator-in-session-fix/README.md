# Orchestrator in-session fix pattern

## The decision rubric

When the pr-reviewer flags 1-2 mechanical must-fix items on an
otherwise-clean PR, the orchestrator applies the fix in a /tmp worktree
rather than re-spawning the implementer.

Why: spawn cost is real (3-5 minutes of implementer wakeup + load +
plan + edit + commit + push + tracker flip + return, plus orchestrator
overhead writing the spawn prompt and consuming the verdict). A
mechanical 2-line fix takes the orchestrator ~60-90 seconds end to end,
with full attribution preserved.

## When to use this pattern

Trigger: a pr-reviewer returns `needs-revision` with 1-2 must-fix
items that ALL match these traits:

- **Mechanical.** A single Edit or two; no design decisions.
- **Well-defined by the reviewer.** The fix is named in the verdict
  ("replace `filter+map` with `flatMap`", "add `i.scdn.co` to
  `remotePatterns`"); the orchestrator doesn't need to invent it.
- **Implementer already cleaned up.** The implementer returned
  `ready-for-review` and pushed the PR. There's nothing in flight that
  a redo would conflict with.

## Anti-pattern (re-spawn instead)

- 3+ must-fix items, especially if they touch multiple files.
- The fix requires reading several files or understanding the wider
  feature flow.
- The reviewer's must-fix is "this approach is wrong, rewrite" rather
  than "this specific line is wrong, change it to X".
- The PR is in an epic the orchestrator can't auto-merge (page tier);
  in that case the operator is reviewing anyway, so the spawn cost is
  cleaner attribution.

## Why the spawn cost is justified when the work is NOT mechanical

The implementer's plan-and-edit cycle catches subtleties the
orchestrator might miss when the work involves design reasoning. When
the work IS mechanical (a `Set` -> `flatMap` substitution, a missing
RLS policy mirror, a type-coercion swap), the implementer's full
spin-up adds no value over the orchestrator just making the edit.

## What's in this case study

- [`pattern.md`](pattern.md) - the bash recipe for the /tmp worktree +
  symlinked-node_modules + commit + push + squash-merge flow. Generic;
  works on any Next.js / Node project with a slow `npm install`.
- [`precedents.md`](precedents.md) - four anonymized incidents showing
  the rubric applied in practice. Each one: what the reviewer flagged,
  why in-session was the right call, what the fix actually was.

## What to record after

In the model-escalation-log entry for the implementer's run:

- Use outcome `revised` (the must-fix was real and resolved).
- Note in the entry that the fix was orchestrator-applied, not a
  re-spawn. Include the new commit sha (e.g., `pushed 19474bd to PR
  branch`).
- The implementer's run gets `revised` rather than `clean` because the
  shipped code DID need fixing - the orchestrator's labor doesn't
  erase that.
