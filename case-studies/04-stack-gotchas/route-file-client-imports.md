# Never import from `app/api/.../route.ts` in a client component

## The trap

Importing **anything** from an `app/api/*/route.ts` file into a
`"use client"` component breaks the Next.js dev/Turbopack build:

```
You're importing a module that depends on "next/headers". This API is
only available in Server Components in the App Router, but you are
using it in the Pages Router.
```

or:

```
The export FOO_MAX_LENGTH was not found in module
[project]/src/app/api/profile/route.ts [app-client] (ecmascript).
```

Even a `type`-only import:

```ts
// This breaks the client build:
import type { ProfilePatchBody } from "@/app/api/profile/route";
```

## Why the obvious code looks correct

The instinct - "the request body type is defined in the route file,
the form needs the same type, so import it from there" - is exactly
what you'd do in a smaller framework or a plain Node project. The
type-only import looks especially safe because it's supposed to erase
at compile time.

What actually happens in Next 16 / Turbopack:

1. The route file is pulled into the client bundle whenever a client
   component imports from it, even if the imported symbol is just a
   const or type re-export.
2. Route handlers always transitively pull in the server Supabase
   helper (`@/lib/supabase/server`), which imports `next/headers`.
3. `next/headers` is hard-banned in client bundles.
4. The client build fails.

`import type { ... }` should be erased before bundling, but Turbopack
doesn't reliably elide it in this case - the module graph still
includes the import target, and the transitive `next/headers` import
poisons the bundle.

## The fix

Extract shared constants and types to a server-AND-client-safe module
under `src/lib/`. The route file imports from there; the client form
imports from there. Neither imports from the other.

```
// src/lib/profile.ts
export const DISPLAY_NAME_MAX_LENGTH = 60;
export const BIO_MAX_LENGTH = 280;
export interface ProfilePatchBody {
  display_name?: string;
  bio?: string;
}
```

```
// src/app/api/profile/route.ts
import { DISPLAY_NAME_MAX_LENGTH, ProfilePatchBody } from "@/lib/profile";
// ...
```

```
// src/components/ProfileEditForm.tsx
"use client";
import { DISPLAY_NAME_MAX_LENGTH, ProfilePatchBody } from "@/lib/profile";
// ...
```

## How this gets shipped accidentally

In the originating project, an implementer agent built a `/profile`
edit form and naturally imported the request body type from the route
file. The build broke immediately on dev-server start; the agent
fixed it by extracting to `src/lib/profile.ts`. The post-mortem rule:

- Any constant, type, or interface that needs to be shared between a
  route handler and a client component lives in `src/lib/<domain>.ts`,
  not in the route file itself.
- The route file imports from `src/lib/<domain>.ts` for its own
  definitions.
- Client components import from `src/lib/<domain>.ts`. Never from
  `@/app/api/.../route`.
- This applies even if the client component only needs a `type`
  import. Don't rely on TS type-only erasure surviving Turbopack's
  module graph.

## Pattern for similar bundler gotchas

Whenever a server-only import (`next/headers`, `node:fs`, anything
that touches process state) transitively leaks into a module that
client code imports, you get this class of error. The fix is the same
in each case: extract the shared type/constant to a module that's
server-and-client-safe.

If you find yourself reaching for `// @ts-ignore` or `import type`
tricks to work around the error, you've identified a missing shared
module. Just make the module.
