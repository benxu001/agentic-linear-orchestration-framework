# Stack-specific gotchas

## The pattern, not the gotchas

The originating project ran into a handful of subtle runtime failures
that passed `tsc`, looked correct in code review on the diff alone, and
even ran fine in local testing - until they hit specific conditions in
production. Each one got captured as a memory file, indexed in
`MEMORY.md`, with a routing keyword in `RETRIEVAL.md`.

This case study has four of them, anonymized only enough to preserve
the technical content (real package names, real error codes, real
file paths from the originating project). Your stack will be
different, but the *pattern* - notice the gotcha when it bites,
write it down with the why and the fix, index it - is what the case
study is actually showing.

## The four gotchas

| File | Stack | The trap |
|---|---|---|
| [`supabase-postgrest.md`](supabase-postgrest.md) | Supabase JS / PostgREST | `.maybeSingle()` returns `{ data: null, error: PGRST116 }` on 2+ matches, silently bypassing existence guards |
| [`next16-async-params.md`](next16-async-params.md) | Next.js 16 / App Router | `cookies()`, `headers()`, `params`, `searchParams` are now async; pre-N16 patterns silently fail |
| [`route-file-client-imports.md`](route-file-client-imports.md) | Next.js + Turbopack | Client components importing from `app/api/.../route.ts` break the dev build because `route.ts` transitively pulls in `next/headers` |
| [`oauth-username-fallback.md`](oauth-username-fallback.md) | Supabase Auth | First-time OAuth signups need a `handle_new_user` trigger fallback because `signInWithOAuth` can't forward custom fields |

## Why each one was worth capturing

Each gotcha fits one of three categories:

1. **Library SDK behavior that surprises a fluent reader.**
   `.maybeSingle()` is documented but the exact behavior on 2+ matches
   is easy to miss; the documented "error if multiple" gives no hint
   that the SDK encodes the error as `data: null`.

2. **Framework version drift.** Next.js 16's async transition for
   `cookies()` etc. happened between training cutoffs for most LLMs.
   Agents trained on Next 14/15 code will write the synchronous
   pattern by reflex.

3. **Cross-layer integration.** The OAuth username fallback isn't a
   bug in either Supabase Auth or the application - it's a load-
   bearing contract between them that has to be written down because
   neither side documents the other's expectation.

The shared property: a fluent senior engineer reviewing the diff
might still miss the bug, because the diff in isolation looks
correct. The gotcha only surfaces when you hold the surrounding
context.

That's exactly what memory files are for: holding the surrounding
context across sessions so the next agent (or you, three weeks from
now) doesn't have to rediscover it.

## How to add your own

When you find a runtime failure that passed static checks + review:

1. Create a memory file in your project's off-tree memory directory.
2. Frontmatter: `name`, `description`, `metadata: {type: project}`.
3. Body structure: the trap, why the obvious code looks correct, the
   fix, when the gotcha doesn't apply.
4. Add a one-line entry to `MEMORY.md`.
5. Add a routing-keyword row to `RETRIEVAL.md`.

The investment is ~10 minutes per gotcha. The payoff is "future
agents don't fall into the same pit." Over a multi-session project,
this compounds fast.
