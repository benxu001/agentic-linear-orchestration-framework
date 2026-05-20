# Limitations

Where this framework couples to specific tools, and what would need to change
to swap them out. Read this before deciding whether the framework is a fit -
or before forking it for a different tracker / harness.

## Tracker: Linear-native today

The implementer's step-5 and step-10 status flips talk directly to Linear's
GraphQL API. The reviewer's PR-to-issue resolution parses `Closes
{ISSUE_PREFIX}-N` from the PR body to look up the linked issue. The auto-merge
gate's tier model (section 5 of `policy.md`) uses Linear epic labels as
classification keys.

Swapping in GitHub Issues or Jira is a known-shaped adapter (~1 day per
adapter). The coupling points are:

- `framework/.claude/agents/linear-issue-implementer.md` step 5, 10
- `framework/.claude/agents/pr-reviewer.md` step 3
- `framework/.claude/orchestration/policy.md` section 5 (tier model)

The agent files would each grow a "tracker adapter" indirection (a small
shell function or pseudo-code block) rather than the inlined `curl` to
`api.linear.app`. The framework's *shape* would survive.

## Harness: Claude Code today

The framework targets Claude Code's `subagent_type` + `isolation: "worktree"`
spawn primitives. Specifically:

- `policy.md` section 4 ("Spawn recipe") uses the `Agent({...})` tool surface
  exposed by Claude Code.
- `linear-issue-implementer.md` pre-flight step A assumes worktree isolation
  and a `cd $(git rev-parse --show-toplevel)` cwd sentinel.
- `.claude/settings.json` uses Claude Code's `SubagentStop` hook for
  worktree cleanup.

Other harnesses with multi-agent spawn primitives + isolated working
directories could host the framework with adjustments to the spawn recipe
in `policy.md`. The role specs themselves are mostly harness-agnostic - they
describe a workflow, not an API.

## Scale: optimized for single-operator workflows

The auto-merge gate (`policy.md` section 3) assumes one human is driving the
orchestrator. Multi-operator coordination - two humans simultaneously
orchestrating, or operator + bot on the same repo - is not addressed.
`decisions.md` would need a locking convention; the tier model would need a
permissions overlay.

For a team of one, this is correct scope. For a team of N, it's a starting
point that needs collaboration primitives bolted on.

## Verification: lint / tsc / dev server, not CI

The framework ships with verification step (`linear-issue-implementer.md`
step 7) calling `npm run lint`, `npx tsc --noEmit`, and optional dev-server
checks. CI gating is operator-owned and intentionally out of the framework
scope - the framework doesn't know about your GitHub Actions, your test
suite, or your deploy pipeline.

If you want CI as a hard gate before auto-merge, the place to add it is the
auto-merge condition list in `policy.md` section 3.

## Cost: subagent spawns are not free

Each implementer spawn is a real LLM session: ~3-15 minutes of model time,
with associated API cost. The reviewer adds another. The framework's
auto-merge gate exists partly to make that cost amortize - a clean run goes
from spawn to merge without further human time, so the per-feature cost is
the spawn cost alone.

Section 4 of `policy.md` ("When to skip the spawn machinery") is explicit
guidance: foreground beats spawning for one-off tasks, mechanical work, or
anything where briefing costs more than the task. Read it before deciding
to orchestrate a small change.

## Failure modes the framework does NOT yet address

These are honest gaps, not deferred features:

- **Cross-cutting refactors that touch many files.** The implementer role
  explicitly aborts on changes that would touch 5+ files outside the
  issue's stated scope. There's no "rename across the codebase" specialist.
- **Design discussions.** The orchestrator-implementer-reviewer pipeline
  assumes the design is settled. For "should we use X or Y," foreground.
- **Novel domains the operator hasn't built before.** The auto-merge gate
  assumes you can judge a tier classification accurately. New territory
  defaults to operator-review-required.
- **Low-test-coverage codebases.** Without tests, "verification" reduces
  to lint + tsc + dev-server vibe-check. Real regressions can ship.
  (`case-studies/01-model-escalation-tracking/sample-entries.md` has a real
  `missed-regression` entry showing exactly this.)
