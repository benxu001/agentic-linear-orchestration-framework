# Schema

## Rolling totals (update on every entry append)

A header summarizing the cumulative state. Example shape:

```
As of YYYY-MM-DD, end of session N:

- Runs: M total (X implementer + Y reviewer); Z Opus escalations.
- Implementer outcomes (X): A clean + B revised + ...
- Reviewer outcomes (Y): C clean + D spec-violation + E missed-regression.
- Default model: Sonnet 4.6 for both roles. No pattern yet that
  warrants escalating to Opus.
```

Keeping the rolling totals in the header means a quick scan answers
"is the current default model working?" without parsing every entry.

## Entry format

Each entry is one bullet:

```
- YYYY-MM-DD | {ISSUE_PREFIX}-N | <agent name> | <model> | <outcome> | <one-line note>
```

The note carries the file paths, the reviewer's headline finding, the
merge sha (post-merge), and anything else the next reader would want to
know without opening the PR.

## Outcomes enum

- `clean` - PR landed, reviewer ok, operator merged without revision
  request.
- `reviewer-ok` - pr-reviewer cleared with no must-fix items; operator
  merge pending. Promote to `clean` once merged, or add a new
  `revised`/`reverted` entry if the operator requests changes later.
- `revised` - reviewer flagged must-fix items; implementer redo (or
  in-session orchestrator fix per
  `case-studies/02-orchestrator-in-session-fix/`) succeeded.
- `reverted` - operator rejected; redo at higher model needed.
- `escalated` - aborted at first model; redone from scratch at Opus.
- `human-took-over` - subagent returned early, operator finished it in
  foreground.
- `spec-violation` - subagent did what was asked but broke a hard rule
  in its role file (e.g., the pr-reviewer working-tree leak). Logged
  separately from outcome quality - a `spec-violation` entry can
  co-exist with `clean` or `reviewer-ok` for the same run.
- `missed-regression` - subagent's work compiled, passed static checks,
  and looked correct in isolation, but introduced a runtime regression
  discovered post-merge. Applies to both implementer (shipped the bug)
  and reviewer (didn't catch it). Co-exists with the original outcome -
  don't rewrite the merge entry.

`spec-violation` and `missed-regression` are deliberately first-class
outcomes rather than notes on the primary outcome - they're patterns
worth surfacing in the rolling totals so you can spot whether they're
rising.

## How to use this

- **Append an entry** after every subagent run, before context-switching
  to the next issue. One line, takes 5 seconds.
- **Read after every 5-10 runs.** If a (agent, model) pair has 3+ clean
  entries in a row, the model is fine for that role. If it accumulates
  `revised` / `escalated` / `reverted` entries, raise the default
  model in `.claude/agents/<agent>.md` frontmatter.
- **Per-task escalation** when the reviewer flags a struggled run:
  re-spawn the same agent role at Opus for the redo. Tag the new entry
  so the pattern is visible.
- **Issue-type pattern detection**: if a specific epic or issue shape
  is consistently judgment-heavy regardless of model, add it to the
  `DO NOT USE for:` block of `.claude/agents/linear-issue-implementer.md`
  so the orchestrator stops delegating that pattern automatically.

## Calibration tips

- 3 entries is not statistical proof, just a heuristic. Trust your own
  read of the work if it contradicts the log.
- `clean` doesn't require zero comments from the reviewer - it means
  no must-fix items.
- A single bad run on a normally-clean agent is more likely "weird
  issue" than "model gap." Two in a row on similar issue types is a
  real signal.
- Don't churn the agent file with model changes after every run. Wait
  for the pattern to be obvious.
