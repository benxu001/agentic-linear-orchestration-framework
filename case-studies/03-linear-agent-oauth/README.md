# Linear agent OAuth pattern

## The problem this solves

When a subagent writes to Linear (flipping status, posting a comment,
creating a follow-up issue), the write needs to be attributed to the
agent, not to the human operator. The default Linear MCP authenticates
as the operator - any write through the MCP shows up authored by the
human, which makes it hard to distinguish what the agent did from what
the operator did.

The fix: set up a dedicated Linear agent user via Linear's `actor=app`
OAuth flow. Writes go via direct GraphQL calls authenticated with the
agent's bearer token. Attribution shows the agent name in the activity
feed.

## What's in this case study

- [`setup.md`](setup.md) - the OAuth flow walkthrough, refresh-on-401
  policy, why reactive refresh over scheduled, and the four env vars
  you need.
- [`why-not-mcp.md`](why-not-mcp.md) - the attribution problem explained
  in more detail, plus when the MCP IS the right surface (reads).
- [`sample-curl-snippets.md`](sample-curl-snippets.md) - templates for
  the three write patterns you'll need: status flips, multiline
  comments (Python-escaped to avoid GraphQL syntax errors on newlines),
  and new-issue creation for out-of-scope follow-ups. All UUIDs
  redacted to `{...}` placeholders.

## When you actually need this

Only when you're using the framework as designed - the implementer's
step 5 + step 10 status flips and the "file a follow-up issue"
escape hatch in the orchestrator's brief are the load-bearing
consumers. If you're not using Linear or you don't mind agent writes
showing up under your name, skip this entirely - the framework's
shape works the same way, just with cosmetic attribution drift.

## What you don't need this for

- **Reads.** The MCP is fine for `get_issue`, `list_issues`,
  `list_projects`, etc. Reads don't carry author attribution.
- **One-off operator-driven writes.** If you (the human) are typing
  `gh issue create` or clicking around in the Linear UI, your own
  credentials are correct.
- **Triggering agent runs from outside.** Linear's webhooks /
  notifications are separate from the OAuth write path.
