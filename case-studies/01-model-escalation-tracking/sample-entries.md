# Sample entries (anonymized)

Five representative entries from the originating project's
model-escalation log, with issue IDs replaced by `OPS-N` placeholders.
Commit SHAs are kept (the originating repo is public). Each entry shows
the level of detail a useful run record carries.

## A clean run

```
- 2026-05-19 | OPS-21 | linear-issue-implementer | sonnet-4.6 | clean |
  First parallel orchestration trial; Spotify client credentials auth
  (`lib/spotify.ts`); reviewer 0 must-fix + 2 should-fix-soon (rolled
  into OPS-50); PR #10 merged at 260c2ef.
```

What's worth keeping:

- Trial context ("first parallel orchestration trial") so future
  readers know this was an early run.
- File path so you can grep your way to the diff if needed.
- Reviewer's headline finding inline.
- Follow-up issue ID so the should-fix-soon items don't get lost.
- Merge sha for git archeology.

## A revised run with in-session orchestrator fix

```
- 2026-05-19 | OPS-19 | linear-issue-implementer | sonnet-4.6 | revised |
  Session 3, 3-parallel batch. Login page (`src/app/login/page.tsx`) +
  added `errorRedirect` param to existing `src/app/auth/callback/route.ts`.
  Reviewer flagged 1 must-fix (open redirect: `new URL(value, origin)`
  accepts absolute URLs unsanitized; both `errorRedirect` and pre-existing
  `next` were vulnerable). Orchestrator (not a subagent) applied a 12-line
  `safeRelativePath` helper fix in-session via worktree at `6281e1a`
  rather than re-spawning the implementer - the fix was mechanical and the
  implementer had already cleaned up. PR #16 squash-merged at 77afe8f.
```

What's worth keeping:

- The exact bug ("open redirect" + the call pattern that allowed it).
- Why the orchestrator chose in-session fix over re-spawn (mechanical;
  implementer already cleaned up). This is the pattern from
  `case-studies/02-orchestrator-in-session-fix/`.
- Both shas: the in-session fix sha (`6281e1a`) AND the squash-merge
  sha (`77afe8f`), so you can find either.

## A spec-violation entry co-existing with a clean primary outcome

```
- 2026-05-19 | OPS-21 | pr-reviewer | sonnet-4.6 | spec-violation |
  Reviewer correctly returned `ready-to-merge` but ALSO leaked the PR
  branch's `src/lib/spotify.ts` content into the main checkout's
  working tree, violating the explicit "do NOT checkout the PR branch
  in the main checkout" rule in pr-reviewer.md. Caught when `git pull`
  failed after merge. Resolution was a no-op (leaked content was
  identical to merged content), but the spec violation is the kind of
  thing that could cause real harm if the operator had uncommitted
  work in the main checkout when it happened.
```

What's worth keeping:

- The outcome is `spec-violation`, not "clean" - even though the
  review verdict was correct, the agent broke a hard rule in its role
  file. That's a separate first-class outcome.
- The "could have been worse" framing so a future reader understands
  the severity even though this specific instance was harmless.
- Pointer to where the hardening note lives (the spawn-pattern memory).

## A missed-regression entry surfacing AFTER merge

```
- 2026-05-19 | OPS-20 | pr-reviewer | sonnet-4.6 | missed-regression |
  Returned `ready-to-merge` but missed that the PR added
  `src/middleware.ts` next to the pre-existing `src/proxy.ts`. Next.js
  16 deprecated `middleware` for `proxy` and refuses to start when both
  files are present. The diff was inspected in isolation (the new file
  looked correct) without checking whether the routing convention
  already existed elsewhere. PR Review Standard names "broken data
  flow" - a non-loading dev server qualifies. Heuristic for future
  reviewers: when a PR adds a top-level convention file
  (`middleware.ts`, `proxy.ts`, `instrumentation.ts`, root `layout.tsx`),
  `ls src/` to confirm no sibling fights with it.
```

What's worth keeping:

- The bug shape: "look fine in isolation, broken in context."
- The heuristic the reviewer should add to future runs (this gets
  promoted to the role spec or a memory file once you see it twice).
- Why the rule was missed: review was diff-only, not whole-context.

## A clean refactor run (Sonnet handling typed code well)

```
- 2026-05-20 | OPS-52 | linear-issue-implementer | sonnet-4.6 | clean |
  Single-issue batch (DX roll-up). 6 mechanical fixes across
  `ArtistSearch.tsx` (spinner-flicker debounce, error guard, no-results
  sentinel), `SetCard.tsx` (venue max-width), new `src/lib/ratingColors.ts`
  (palette extracted, byte-identical, both consumers import), and one
  API route (typed cast collapsed to type intersection). 5 files,
  31 ins / 50 del. PR #25 squash-merged at 6512ab6. No working-tree
  leak. Sonnet handled refactor-with-typing-discipline cleanly.
```

What's worth keeping:

- The observation in the closing sentence: Sonnet was fine for
  multi-file refactor with TypeScript discipline. This kind of comment
  is what tells the rolling totals "this role is well-fit at this
  model" without needing to escalate.
- Confirmation that the hardened cwd sentinel held ("No working-tree
  leak").

## What you'd see in the rolling totals

After the originating project's session 7 (35 total runs), the header
read approximately:

```
Runs: 35 total (17 implementer + 18 reviewer); 0 Opus escalations.

Implementer outcomes (17): 12 clean + 5 revised (each fixed via the
in-session orchestrator pattern, no re-spawns).
Co-occurring spec-violations: 2 (both session 4: a proxy/middleware
collision and a working-tree leak). Sessions 5-7 implementer runs (6
total) had ZERO leaks - the cwd sentinel hardening continues to hold.

Reviewer outcomes (18): 17 clean + 1 spec-violation (session 1 working-
tree leak; hardening held across the next 16 runs) + 1 missed-
regression (proxy.ts collision not caught at review time).

Default model: Sonnet 4.6 for both roles. No pattern yet that warrants
escalating to Opus.
```

The two takeaways from that snapshot:

1. **Sonnet is fit for both roles at this project's scale.** 29 of 35
   runs were clean by their primary outcome; the 5 revised runs were
   all real issues caught by the reviewer and resolved cheaply.
2. **The hardenings work.** Spec violations and missed-regressions
   were concentrated in the first two sessions; after the cwd sentinel
   landed in session 4, sessions 5-7 had zero further leaks.

This is the kind of inference the log is for. Without it you're
guessing.
