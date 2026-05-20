---
name: spec-docs-are-frozen
description: "Numbered plan docs in the repo root are the original frozen plan, not live truth. Trust live state (code, migrations, env, tracker) when they conflict."
metadata:
  node_type: memory
  type: project
---

If your project has numbered planning docs (`00_OVERVIEW.md`,
`01_DATA_MODEL.md`, `02_FEATURES.md`, etc., or whatever your spec docs are
named), they are a **frozen original plan** written up front - not a living
spec.

**Why:** They're a snapshot of original intent. They don't auto-update when
scope, env vars, schema, or build order changes during implementation. They
will drift from current truth in places, and that drift is normal.

**How to apply:**

- Live source of truth: actual code, database migrations, `.env.example`,
  `README.md`, tracker issue state.
- Use a numbered doc for "what was the original plan for X" context when
  the topic comes up. Don't treat it as the current contract.
- If a numbered doc disagrees with current state, **do not "fix" current
  state to match the doc.** The doc is the stale one. Either leave it
  (historical record) or update the doc if the divergence is load-bearing.
- Same principle applies to design docs, RFCs, and architecture diagrams
  written before implementation started. The code is the spec; the spec is
  a sketch.

**Known drift section (append as you find more):**

- (List specific places where a frozen doc disagrees with current truth, so
  the next reader doesn't waste time trying to reconcile.)
