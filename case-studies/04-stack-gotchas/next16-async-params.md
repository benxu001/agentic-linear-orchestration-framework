# Next.js 16 made `cookies()`, `headers()`, `params`, `searchParams` async

## The trap

Next.js 16 (and the late 15 minor releases) changed `cookies()`,
`headers()`, route handler `params`, and page `searchParams` from
synchronous to asynchronous. Code from Next 14 and earlier that
worked fine before now silently returns a Promise where the consumer
expected a value:

```ts
// Pre-Next-16 (still in most pretraining data):
export async function GET(request: Request, { params }: { params: { id: string } }) {
  const id = params.id;  // string
  // ...
}

// Next 16+ (correct):
export async function GET(request: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;  // string after the await
  // ...
}
```

Similarly:

```ts
// Pre-Next-16
import { cookies, headers } from "next/headers";
const cookieStore = cookies();          // ReadonlyRequestCookies
const headersList = headers();          // Headers

// Next 16+
import { cookies, headers } from "next/headers";
const cookieStore = await cookies();    // ReadonlyRequestCookies
const headersList = await headers();    // Headers
```

## Why the obvious code looks correct

LLMs trained on Next 14/15 code (most pretraining data) reach for the
synchronous form by reflex. The synchronous call doesn't throw at
runtime in Next 16 - it just returns a Promise. If the consumer
destructures or property-accesses the Promise, you get `undefined`
silently, not an error. Tests that don't exercise the affected
path-parameter or cookie-read pass clean. The bug surfaces in
production as "this endpoint always returns 404" or "the session
cookie isn't being read."

`tsc` will catch this if the project's `@types/next` is up to date AND
the consumer doesn't `as any` past it. But in practice, the pattern of
"copy a route handler from elsewhere in the codebase" propagates the
synchronous form before tsc has a chance to flag it.

## The fix

- Mark consumers `async` and `await` `cookies()` / `headers()`.
- Type route handler `params` as `Promise<{...}>` and `await` it
  inside the handler.
- Type page `searchParams` as `Promise<{...}>` and `await` it inside
  the page component (server-component pages can be `async`).

If you're an agent writing in this codebase and unsure of the exact
behavior in the installed version, read `node_modules/next/dist/docs/`
for the documentation that shipped with the actual version - the
README in the package will tell you definitively.

## How this gets shipped accidentally

In the originating project, an implementer agent shipped a route
handler with the synchronous `params` pattern by reflex. The diff
passed code review (the change looked fine in isolation - the agent
returning a feature that "should" work). The bug only surfaced when
the operator hit the affected endpoint in dev: `params.id` was the
Promise, not the string, and the query against the DB silently
matched nothing.

The fix is mechanical (add `Promise<>` to the type, add `await`
inside) but the diagnostic time is non-trivial because the failure
mode is "no rows match" rather than a crash. That's the cost of
catching it post-merge.

## Hardening

In the framework's reviewer role spec, the "project conventions"
checklist names this case explicitly: "Next 16 async `cookies()` /
`headers()` / `params` / `searchParams`." A reviewer who sees a
synchronous form should treat it as a must-fix.

## Why this is in the case studies, not the framework

The Next.js 16 async transition is specific to that framework's
version. The general pattern - "framework had a breaking change that
postdates most LLM pretraining" - applies to lots of stacks (React
Server Components, Tailwind v4, the various ESM transitions, etc.).
The instinct to keep is: when an agent writes code that "should
work," verify it against the actually-installed version of the
framework, not against the version it expects.

Put the version-specific gotchas in your project's memory files. The
framework spec stays version-agnostic.
