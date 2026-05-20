# Model escalation tracking

## Why per-run tracking matters

The orchestrator (the human-driven session at the top) does not see a
spawned subagent's turn-by-turn reasoning, intermediate tool calls, or
token usage. Detection of "this agent struggled" is post-hoc, via the
reviewer's verdict and the operator's PR review. Without a log, you
never accumulate evidence and the model defaults stay set by guesswork
- "Sonnet feels fine for this" - which is exactly the failure mode
this pattern exists to replace.

The log gives you:

- Outcome data per (agent role, model) pair over time.
- A signal for when to escalate a role's default to a stronger model.
- A record of failure modes that should roll into the canon or memory
  (spec violations, missed regressions).
- Calibration: 3 entries isn't statistical proof, but 3+ clean entries
  in a row means the model is fine for that role; 3+ revised /
  reverted / escalated entries means raise the default.

## What's in this case study

- [`schema.md`](schema.md) - the log schema, outcome enum, and how to
  use the data.
- [`sample-entries.md`](sample-entries.md) - five representative entries
  from the originating project's log, anonymized to `OPS-N` placeholders
  but otherwise verbatim. They show the level of detail each entry
  carries and how spec-violations / missed-regressions co-exist with
  primary outcomes.
- [`lessons.md`](lessons.md) - what the originating project's rolling
  totals taught about which roles fit Sonnet, where Opus was needed,
  and what failure-mode patterns the log surfaced before they became
  systemic.

## Where this lives in the framework

The model-escalation log itself is a memory file (off-tree, indexed in
`MEMORY.md`). It belongs in memory because it's drift-prone fact data
that accumulates session over session. New entries get appended after
every subagent run; rolling totals in the header get updated when you
notice a pattern.

Skip a session if you want, but don't skip a run - appending the entry
costs ~5 seconds and the calibration value compounds.
