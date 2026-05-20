# `.maybeSingle()` silently returns `null` when 2+ rows match

## The trap

`.maybeSingle()` is documented as "return one row or null - error if
multiple match." The "error if multiple" half is real, but the way
it's surfaced is easy to miss. When the query matches 2+ rows, the
response is `{ data: null, error: { code: "PGRST116", ... } }`.

If your code destructures just `data`:

```ts
const { data: existing } = await supabase
  .from("friendships")
  .select("id")
  .or(`and(user_id.eq.${a},friend_id.eq.${b}),and(user_id.eq.${b},friend_id.eq.${a})`)
  .maybeSingle();

if (existing) {
  return new Response("conflict", { status: 409 });
}
```

then `existing` is `null` in the 2+-row case, the `if` fires false,
and the code proceeds as if no rows existed - which is the exact case
your guard was trying to catch.

This trap is especially nasty for "does any matching row exist?" or
"is there an existing reverse-direction duplicate?" guards, because
those are precisely the queries where 2+ matches are a real
possibility and the silent bypass undoes the protection.

## Why the obvious code looks correct

- The SDK's TypeScript types say `data` can be `null`, so the `null`
  case looks like the "0 rows" case.
- The `if (existing)` check is the canonical pattern for "did we find
  anything?"
- Reading the diff in isolation, there's nothing visibly wrong - this
  is exactly what existence checks look like elsewhere in the codebase.
- A unit test with 0 or 1 matching row passes. The bug only surfaces
  with 2+, which is the case the guard was meant to prevent.

## The fix

Use `.limit(1)` instead. It returns an array (truncated to one row)
regardless of how many match:

```ts
const { data: existing } = await supabase
  .from("friendships")
  .select("id")
  .or(`and(...),and(...)`)
  .limit(1);

if (existing && existing.length > 0) {
  return new Response("conflict", { status: 409 });
}
```

`.limit(1)`:
- 0 rows -> `data: []` -> `existing.length === 0` -> proceeds (correct)
- 1 row  -> `data: [row]` -> `existing.length === 1` -> 409 (correct)
- 2+ rows -> still `data: [row]` (truncated) -> `existing.length === 1`
  -> 409 (correct)

## When `.maybeSingle()` is still fine

Lookups where 2+ matches are genuinely impossible at the schema level
(e.g., a `select` constrained to a single primary key, or a column
with a unique constraint that's already enforced). For "does this
collide with anything?" queries the multi-match case is the whole
point, so use `.limit(1)`.

Also fine: `.single()` if you actually want an error on 0 OR 2+
matches and you're prepared to read `error.code` to distinguish them.
But that's more ceremony than most existence-check sites need.

## How this got caught

The pr-reviewer subagent caught it on a friendship-request duplicate
guard. The reviewer's must-fix verdict named the exact SDK behavior
and the canonical fix; the orchestrator applied the `.limit(1)` swap
in-session via the /tmp worktree pattern (see
`case-studies/02-orchestrator-in-session-fix/precedents.md` OPS-D).

The fix took ~90 seconds end to end. Without the reviewer, the bug
would have shipped to production and only surfaced when two
real friend requests crossed paths - which on a personal-scale app
might be weeks.

## Pattern for similar SDK gotchas

The general shape of "library returns `null` to encode an error" is
worth scanning your project for. Cases to watch:

- Anything documented as "returns X or null" where the error case is
  also `null` (encoded in a sibling field).
- Anything returning a discriminated union where one branch happens
  to look truthy and another looks falsy under destructuring.
- Anything where the SDK's TypeScript types don't distinguish "no
  data" from "data unavailable due to error."

When you find one, write it up as a memory file like this one. The
next implementer will thank you.
