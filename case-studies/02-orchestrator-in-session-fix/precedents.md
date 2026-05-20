# Precedents

Four anonymized incidents from the originating project where the
in-session fix pattern was applied. Each one shows: what the reviewer
flagged, why in-session was the right call, what the fix actually was.

Issue IDs replaced with `OPS-N` placeholders. Commit SHAs kept.

## OPS-A: WCAG contrast (oldest, before the recipe was formalized)

**Reviewer flagged**: lime/yellow rating buttons (values 6 and 7) had
WCAG contrast issues against the surrounding card background. Flagged
as should-fix-soon, not must-fix, but the orchestrator decided to
apply the fix anyway since the change was visible-on-load and the
implementer had already cleaned up.

**Why in-session**: 8-line fix (add a `darkText` class on ratings 6/7,
switch to `text-gray-900` when selected). Pure CSS adjustment, no
reasoning required. Re-spawn cost would have been 4-5x the fix cost.

**Fix**: pushed `de599e7` to the PR branch. Squash-merged.

**What this taught**: the pattern works even for should-fix-soon items,
not just must-fix. The trigger for "do it in-session vs. let it slide
or re-spawn" is mechanical-ness, not severity tier.

## OPS-B: Open redirect (recipe formalized here)

**Reviewer flagged**: 1 must-fix. The implementer added an
`errorRedirect` parameter to an existing `auth/callback/route.ts`. The
existing code (and the new parameter) both used `new URL(value,
origin)` to construct the redirect destination, which accepts absolute
URLs unsanitized. This is a real open-redirect vulnerability - any
unauthenticated user could craft a `?errorRedirect=https://evil.com`
link.

**Why in-session**: the fix is a small helper (`safeRelativePath`)
that returns a path string only if it starts with `/` and isn't `//`.
12 lines total. The implementer's plan-and-edit cycle wouldn't have
added value over the orchestrator writing the helper directly.

**Fix**: added the helper, replaced both callsites, pushed `6281e1a`
to the PR branch. Squash-merged.

**What this taught**: this was the run where the recipe got
formalized. The /tmp worktree + symlinked node_modules + lint + tsc
verification flow proved out, and subsequent fixes followed the same
shape.

## OPS-C: Two PostgREST type-discipline fixes

**Reviewer flagged**: 2 must-fix on a stats route file. (1) `uniqueVenues`
used `new Set(filter(...).map(...))` which is fragile - if a future edit
removes the filter, the Set would collapse multiple null venues into
one entry, silently double-counting. (2) `as unknown as { ... }`
double-cast on PostgREST embedded artists masks future schema drift -
if the underlying join shape changes, the cast keeps tsc happy while
runtime breaks.

**Why in-session**: both fixes are mechanical. (1) `flatMap` with an
inline guard. (2) declare row interfaces + use `.returns<T>()` on the
query builder. Neither needs design reasoning; the reviewer's verdict
names the exact substitution.

**Fix**: pushed `19474bd` to PR branch. Squash-merged.

**What this taught**: two must-fix items are still in-scope for the
pattern as long as both are mechanical. The rubric is about
mechanical-ness, not count. If both items had been "redesign this
flow," even one would have triggered a re-spawn.

## OPS-D: `.maybeSingle()` silent bypass on a duplicate guard

**Reviewer flagged**: 1 must-fix on a friendship-request route. The
implementer wrote a guard against reverse-direction duplicate requests
(A->B pending AND B->A pending coexisting). The guard used
`.maybeSingle()` and `if (existing)`. The trap: `.maybeSingle()`
returns `{ data: null, error: PGRST116 }` when 2+ rows match, which is
exactly the case the guard was meant to fire on. The guard silently
bypassed when it was supposed to fire.

This is genuinely subtle - it passes tsc, looks correct in a code
review, and even passes manual testing when only zero or one matching
row exists. The bug only surfaces in production when two requests
have actually been created.

**Why in-session**: the fix is a one-line substitution - swap
`.maybeSingle()` for `.limit(1)` and check `existing.length > 0`. The
reviewer named the exact replacement; the implementer's wider
reasoning wasn't needed.

**Fix**: pushed `4b7c5f3` to PR branch. Squash-merged at `d732103`.

**What this taught**: the in-session fix path is well-suited to "SDK
gotcha" class bugs where the reviewer caught a subtle library
behavior. These bugs are exactly the kind that make the reviewer role
worth running - and exactly the kind where re-spawning the implementer
adds no value because the implementer didn't have the SDK knowledge
to begin with.

The fix itself also got promoted to a memory file
(`supabase-postgrest-gotchas.md`) so future implementers and reviewers
know the trap exists. That promotion is itself a pattern: when an
in-session fix involves library behavior, the rule should land in
memory, not just in the PR.
