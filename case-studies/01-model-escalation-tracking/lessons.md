# What the data taught us

Pulled from the originating project's first 35 subagent runs across 7
sessions. Specific to that project's stack (Next.js + Supabase) but the
patterns generalize.

## Sonnet 4.6 was sufficient for both roles

Across 17 implementer runs and 18 reviewer runs, zero needed Opus.
The five `revised` implementer outcomes were all caught by the reviewer
and resolved via the in-session orchestrator-fix pattern - never
required re-spawning at a higher model.

What this looks like in practice: the bugs Sonnet shipped were ones the
reviewer could name precisely (`replace .maybeSingle() with .limit(1)`,
`add a FOR UPDATE RLS policy mirroring the INSERT policy`). Sonnet got
the structure right; the reviewer caught the edge cases; the
orchestrator could apply a 2-line fix without needing to spin the
whole pipeline up again.

Pattern: when reviewer feedback is *mechanical*, Sonnet was the right
default. When feedback would have been *design-level* ("this approach
is wrong, rewrite"), the framework would point at Opus - but that
never came up in 35 runs.

## The cwd sentinel was the single highest-leverage fix

Sessions 1-4 had 3 working-tree leaks across reviewer + implementer
runs. The hardening (pre-flight step A: `cd $(git rev-parse
--show-toplevel)` then check git-dir contains `/worktrees/`) landed
mid-session 4. Sessions 5, 6, 7 (12 subsequent subagent runs total)
had zero leaks.

The leak failure mode is subtle: absolute paths from CLAUDE.md /
AGENTS.md bypass the worktree's cwd and write into the main checkout.
The implementer's git commit in the same shell then commits on the
main checkout's branch, not the worktree's branch. The PR ends up
correct but the operator's main checkout gets corrupted state.

If you take only one thing from this case study: add the cwd sentinel
to your implementer role file. The cost is 8 lines of shell at the
start of every run. The value is "no more data-corruption incidents
caused by parallel implementers."

## The auto-merge gate held

The originating project's auto-merge policy section 3 says: auto-merge
only when (1) issue label is auto-eligible, (2) implementer verdict was
ready-for-review, (3) reviewer verdict was ready-to-merge with 0
must-fix items, AND (4) main checkout is clean after the reviewer
returns.

In 35 runs, this gate fired correctly for every auto-eligible run. The
"main checkout clean" condition caught the session-1 reviewer leak
before the next merge, demonstrating the value of layered defense:
even though the reviewer violated its own role rule, the orchestrator's
post-spawn `git status` check refused to proceed until the leak was
discarded.

## Spec-violation and missed-regression as first-class outcomes

The decision to make these their own outcome types rather than notes
on the primary outcome paid off. By session 7 you could read the
header and see "spec-violations are concentrated in sessions 1-4, then
zero" - that's the hardening working. Without separate outcome tags,
that pattern would have been buried in note text.

The framework's role specs now include explicit "hard rules" sections
listing the things that would trip a spec-violation (`don't checkout
the PR branch in main`, `don't close your own issue`, etc.). Every
rule in those sections has a real entry behind it.

## What the log did NOT surface (yet)

- **Issue-type patterns where Sonnet might struggle but didn't here.**
  The originating project skewed toward CRUD routes and component
  implementations. Cross-cutting refactors, novel algorithmic work,
  and protocol implementations were rare. The model-fit conclusion is
  scoped to that distribution.
- **Long-context behavior.** All runs were under 10 files touched.
  Whether Sonnet stays consistent at 50+ files is untested by this
  data.
- **Multi-day issue patterns.** Every issue closed within a session.
  The framework hasn't been stressed against issues that span multiple
  orchestrator sessions.

If you adapt the framework, your distribution will differ - which is
exactly why per-run tracking is worth maintaining. Three or four runs
in, your own log header will tell you what your defaults should be.
